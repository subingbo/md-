# Linux I/O 多路复用与 epoll 完整笔记

> 目标：从 Linux 内核对象、数据结构和完整执行流程三个层面，建立一套不混淆的 epoll 心智模型。
>
> 本文讨论的是通用原理。Linux 内核不同版本的字段名和并发优化细节可能变化，理解时应以当前内核源码为准。

---

## 1. 先记住结论

1. `fd` 只是当前进程 fd 表中的一个整数索引，不是 socket 本身。
2. 对 socket fd 而言，核心引用链可以概括为：`fd -> struct file -> struct socket -> struct sock`。
3. `epoll_create1()` 创建一个 epoll 实例；内核中的核心对象是 `struct eventpoll`，返回给用户态的仍是一个 fd。
4. `epoll_ctl(ADD)` 为一条监听关系创建 `struct epitem`，并把它放入 `eventpoll.rbr` 管理。
5. **每个 `epitem` 内部都包含并保存一份注册时传入的 `struct epoll_event event`。**
6. `epitem.event.events` 保存监听事件掩码与模式标志，`epitem.event.data` 保存用户自定义数据。
7. `eventpoll.rdllist` 中保存的是**已经进入就绪集合的 `epitem` 节点**，不是 fd、socket 实体、网络数据，也不是一条条独立的事件消息。
8. `epitem.event` 是注册配置；`epoll_wait()` 返回的 `events` 是当次检查得到的实际就绪结果。二者不能混为一谈。
9. epoll 只告诉程序“哪些监听项现在可能可以进行 I/O”；真正的数据仍在 socket 的 TCP 收发缓冲区中，必须通过 `read/recv` 或 `write/send` 处理。
10. epoll 并非“所有操作都是 O(1)”：监听项查找和维护通常涉及红黑树，`epoll_ctl` 一般按 O(log n) 理解；`epoll_wait` 的主要工作量与返回的就绪项数量及复制成本有关。

---

## 2. 三组最容易混淆的概念

### 2.1 fd、file 与 socket

```text
用户态整数 fd
    │ 作为下标
    ▼
当前进程的 fd 表
    │ 保存 struct file *
    ▼
struct file                  ← 一个打开文件描述（open file description）的内核表示
    │ socket 文件的 private_data
    ▼
struct socket                ← 通用 socket 层对象
    │ sk
    ▼
struct sock / tcp_sock       ← 网络协议栈对象，包含 TCP 状态、队列和缓冲区等
```

严格地说：

- `fd`：当前进程中的非负整数，只在该进程的 fd 表语境下有意义。
- `struct file`：内核的打开文件对象；普通文件、管道、socket、epoll 实例都可以通过它被 fd 引用。
- `struct socket`：BSD Socket 层的通用对象。
- `struct sock`：协议栈内部对象；TCP 还会使用 `struct tcp_sock` 扩展 TCP 特有状态。
- 多个 fd 可能通过 `dup()`、`fork()` 等方式引用同一个打开文件描述。

因此，口语中的“监听一个 fd”实际表示：通过 fd 找到目标 `struct file`，让 epoll 建立对该打开文件对象的监听关系。

### 2.2 epoll fd 与 eventpoll

`epoll_create1()` 的返回值也是 fd：

```text
epfd
  │ 查询当前进程 fd 表
  ▼
struct file（anon_inode: eventpoll）
  │ private_data
  ▼
struct eventpoll
```

所以：

- `epfd` 是用户态句柄；
- `struct eventpoll` 才是内核中的 epoll 实例；
- `close(epfd)` 最终会释放对该 epoll 实例的引用，满足释放条件后清理其监听项。

### 2.3 注册事件与实际就绪事件

假设用户注册：

```c
struct epoll_event ev = {
    .events = EPOLLIN | EPOLLET,
    .data.ptr = connection,
};
epoll_ctl(epfd, EPOLL_CTL_ADD, sockfd, &ev);
```

这里有两类完全不同的信息：

| 信息 | 保存或产生位置 | 含义 |
|---|---|---|
| 注册关注事件 | `epitem.event.events` | 用户希望监听什么，以及 LT、ET、ONESHOT 等模式配置 |
| 注册用户数据 | `epitem.event.data` | 用户希望事件返回时原样带回的标识，如 fd、指针或 `u64` |
| 当前真实就绪状态 | 目标文件的 `poll` 实现动态计算 | 此刻是否可读、可写、挂断或出错 |
| 本次返回事件 | `epoll_wait()` 输出数组元素的 `events` | 实际就绪状态按注册掩码和内核规则过滤后的结果 |

`epitem.event.events` 不是一条条发生过的事件记录；它是持久的监听配置。实际就绪状态需要根据目标对象当前状态计算。

---

## 3. 整个 epoll 系统中有哪些对象

### 3.1 对象总表

| 层次 | 对象 | 主要作用 | 是否保存网络数据 |
|---|---|---|---|
| 用户态 | 进程 fd 表的索引 `fd` | 定位当前进程 fd 表中的一个槽位 | 否 |
| 内核 VFS 层 | `struct file` | 表示打开文件对象，连接文件操作与具体子系统 | 否 |
| Socket 层 | `struct socket` | 通用 socket 接口对象 | 否 |
| 协议栈层 | `struct sock` / `struct tcp_sock` | 保存协议状态、收发队列、缓冲区管理信息 | 是，数据位于相关队列和缓冲区中 |
| Socket 通知层 | Socket 等待队列 | 保存等待该 socket 状态变化的等待项和回调入口 | 否 |
| epoll 实例 | `struct eventpoll` | 管理监听集合、就绪集合以及等待 `epoll_wait` 的任务 | 否 |
| epoll 监听项 | `struct epitem` | 表示 eventpoll 对一个目标 file/fd 组合的一条监听关系 | 否 |
| 监听集合 | `eventpoll.rbr` | 用红黑树组织和查找 `epitem` | 否 |
| 就绪集合 | `eventpoll.rdllist` | 链接已经就绪的 `epitem` | 否 |
| epoll 等待者 | `eventpoll.wq` 等等待队列 | 让没有可返回事件的 `epoll_wait` 调用睡眠并被唤醒 | 否 |
| 用户态结果区 | `struct epoll_event events[]` | 接收 `epoll_wait` 返回的就绪结果 | 否 |

### 3.2 全景关系图

```mermaid
flowchart TB
    P[用户进程] --> FDT[进程 fd 表]
    FDT -->|sockfd| FILE1[struct file: socket]
    FILE1 --> SOCKET[struct socket]
    SOCKET --> SOCK[struct sock / tcp_sock]
    SOCK --> RX[TCP 接收队列与接收缓冲区]
    SOCK --> TX[TCP 发送队列与发送缓冲区]
    FILE1 --> SWQ[Socket 等待队列]

    FDT -->|epfd| FILE2[struct file: eventpoll]
    FILE2 --> EP[struct eventpoll]
    EP --> RBR[rbr: 监听集合]
    EP --> RDL[rdllist: 就绪集合]
    EP --> EPWQ[epoll_wait 等待队列]

    RBR --> EPI[struct epitem]
    EPI --> EV[epitem.event]
    EV --> MASK[events: 监听掩码与模式]
    EV --> DATA[data: 用户数据]
    EPI -.等待项和回调注册.-> SWQ
    EPI -.就绪时链接.-> RDL
    EPWQ -.唤醒.-> WAIT[epoll_wait]
    WAIT --> OUT[用户态 epoll_event 数组]
    P -->|read/recv| RX
    P -->|write/send| TX
```

### 3.3 一张更强调所有权的结构图

```text
eventpoll（一个 epoll 实例）
├── rbr：监听集合
│   ├── epitem A
│   │   ├── 目标：file A + 注册时的 fd 信息
│   │   ├── event.events：EPOLLIN | EPOLLET
│   │   ├── event.data：用户数据 A
│   │   └── 与目标等待队列关联的等待项/回调
│   ├── epitem B
│   │   ├── 目标：file B + 注册时的 fd 信息
│   │   ├── event.events：EPOLLIN | EPOLLOUT
│   │   ├── event.data：用户数据 B
│   │   └── 与目标等待队列关联的等待项/回调
│   └── ...
├── rdllist：就绪链表
│   ├── 指向/链接“已就绪的 epitem B”
│   ├── 指向/链接“已就绪的 epitem A”
│   └── 同一个 epitem 通常不会因为多次唤醒而无限重复入链
└── wq：等待 epoll 结果的任务队列
    └── 没有可返回事件时睡眠的 epoll_wait 调用
```

---

## 4. `struct epitem`：一条监听关系的核心节点

### 4.1 `epitem` 不是 socket，也不是事件消息

一个 `epitem` 表示：

> 某个 `eventpoll` 实例，正在按照某份 `epoll_event` 配置，监听某个目标 file/fd 组合。

它通常同时承担三类关联：

1. 作为红黑树节点存在于 `eventpoll.rbr`；
2. 就绪时通过链表节点链接进 `eventpoll.rdllist`；
3. 通过等待项与目标文件的等待队列关联，使目标状态变化时能够触发 `ep_poll_callback`。

### 4.2 必须明确：注册的 `struct epoll_event event` 存在 `epitem` 里面

下面是用于理解的简化结构，不是要求逐字段对应某个具体内核版本：

```c
struct epitem {
    struct rb_node rbn;             // 位于 eventpoll.rbr 中
    struct list_head rdllink;       // 就绪时链接到 eventpoll.rdllist
    struct eventpoll *ep;           // 所属 epoll 实例
    struct epoll_filefd ffd;        // 目标 struct file * 与 fd 信息
    struct epoll_event event;       // ★ 注册配置保存在这里
    /* 等待队列关联、引用计数和并发控制等其他字段 */
};
```

其中最关键的是：

```text
epitem
└── event：注册时传入的 struct epoll_event 副本
    ├── events：EPOLLIN、EPOLLOUT、EPOLLET、EPOLLONESHOT 等
    └── data：data.fd、data.ptr、data.u32 或 data.u64 形式的用户数据
```

用户态 UAPI 可概念化为：

```c
typedef union epoll_data {
    void     *ptr;
    int       fd;
    uint32_t  u32;
    uint64_t  u64;
} epoll_data_t;

struct epoll_event {
    uint32_t     events;
    epoll_data_t data;
};
```

注意：

- `data` 是 union，同一时刻应按照一种约定解释，不能认为四个成员分别保存四份独立数据。
- 内核会保存用户传入的整个 `epoll_event` 配置。
- `EPOLL_CTL_MOD` 会更新对应 `epitem.event`。
- 返回事件中的 `data` 来自注册配置，内核不会自动把目标 fd 填进去；只有程序注册时写入 `data.fd = fd`，返回时才能按 fd 解释。

### 4.3 为什么既要保存 file，又要保留 fd 信息

epoll 的监听键不能简单理解成“只有整数 fd”。fd 可能被关闭并复用，而不同 fd 也可能引用同一个打开文件描述。更准确的用户态心智模型是：监听项与目标 `struct file` 以及注册时的 fd 身份共同相关。

这解释了两个现象：

- `dup()` 得到的新 fd 可以作为另一条监听项加入同一个 epoll，并使用不同掩码或 `data`。
- 只关闭某一个重复 fd，不一定立即移除对底层打开文件描述的全部 epoll 监听；稳妥做法是在生命周期复杂时显式执行 `EPOLL_CTL_DEL`，再关闭相关 fd。

---

## 5. rbr 与 rdllist 分别保存什么

### 5.1 红黑树 `rbr`：监听集合

`eventpoll.rbr` 管理该 epoll 实例的所有监听项：

- 元素是 `epitem`；
- 主要用于 `ADD` 时检查是否已经注册，以及 `MOD`、`DEL` 时定位监听项；
- 插入、查找、删除通常按 O(log n) 理解；
- 它是长期存在的兴趣列表，不代表所有节点都已就绪。

### 5.2 就绪链表 `rdllist`：就绪的 epitem 集合

`eventpoll.rdllist` 中保存的是：

> **当前已被标记为就绪、等待 epoll 扫描或返回的 `epitem` 节点。**

下面四种说法都是错误的：

| 错误说法 | 为什么错误 |
|---|---|
| rdllist 保存 fd | fd 只是整数；链表链接的是 epitem 的链表节点 |
| rdllist 保存 socket 实体 | socket 仍由 Socket/协议栈对象管理，epitem 只引用目标对象 |
| rdllist 保存网络数据 | 网络数据仍在 TCP 接收/发送相关缓冲区中 |
| 每次数据到达都创建一条独立事件消息放入 rdllist | epoll 管理的是监听项的就绪状态，不是通用消息队列；同一 epitem 的多次唤醒可以合并 |

可以把它理解为“哪些监听项值得检查和返回”的集合，而不能理解成“发生过的所有事件历史”。

### 5.3 同一个 epitem 为什么不必重复入链

一个 epitem 已经在 rdllist 中时，再次发生唤醒通常不需要再插入同一节点。等程序执行 `epoll_wait()` 时，内核会重新查询目标对象当前的就绪状态，因此多次数据到达可以合并为“这个监听项仍然可读”。

这也是 epoll 不保证按网络包数量返回事件的原因：

- 两个 TCP 报文可能只表现为一次 `EPOLLIN`；
- 一次 `EPOLLIN` 后可能读出多条应用层消息；
- TCP 是字节流，epoll 不理解应用层消息边界。

---

## 6. TCP 的可读与可写：两个独立方向

### 6.1 TCP 是全双工的

同一个 TCP socket 同时有接收方向和发送方向：

```text
远端数据 ──> 本机 TCP 接收队列/缓冲区 ──> recv/read ──> 用户程序
用户程序 ──> send/write ──> 本机 TCP 发送队列/缓冲区 ──> 网络/远端
```

两个方向相互独立：

- 接收缓冲区有数据，通常意味着可读；
- 发送缓冲区有足够空间，通常意味着可写；
- socket 可以同时返回 `EPOLLIN | EPOLLOUT`。

### 6.2 什么时候可读

对 TCP socket，以下情况可能表现为读方向就绪：

- 接收队列已有可供用户读取的数据；
- 对端有序关闭写方向，读取可得到 EOF，即 `read/recv` 返回 `0`；
- 发生错误、复位、挂断等需要用户处理的状态；
- 监听 socket 的 accept 队列存在已完成连接，可执行 `accept`。

“可读”不只等于“有普通数据”。程序必须检查 `read/recv/accept` 的实际返回值。

### 6.3 什么时候可写

通常当发送方向有足够空间，可以接受新的用户数据时，socket 会表现为可写。需要注意：

- 可写不等于数据已经到达对端；
- 可写只表示本次 `write/send` 有机会立即接收一部分数据；
- 非阻塞写仍可能只写入部分字节；
- 大多数已连接 TCP socket 在大部分时间都是可写的，若始终监听 `EPOLLOUT`，事件循环可能频繁被唤醒。

常用策略是：只有当应用仍有未发送完的数据时才打开 `EPOLLOUT`，写空后用 `EPOLL_CTL_MOD` 取消它。

### 6.4 epoll 不存数据

```text
epoll：保存监听关系 + 管理就绪 epitem
TCP：保存真正的收发数据和协议状态
应用：收到 epoll 通知后，用 read/recv/write/send 操作 TCP socket
```

---

## 7. 完整流程一：`epoll_create1()`

用户调用：

```c
int epfd = epoll_create1(EPOLL_CLOEXEC);
```

可概括为：

1. 内核创建并初始化 `struct eventpoll`。
2. 初始化监听集合 `rbr`、就绪链表 `rdllist`、等待队列和必要锁。
3. 创建一个匿名 inode 对应的 `struct file`，其私有数据关联该 `eventpoll`。
4. 在当前进程 fd 表中分配一个 fd，指向该 `struct file`。
5. 将这个整数作为 `epfd` 返回用户态。

此时 epoll 实例尚未监听任何目标 fd。

---

## 8. 完整流程二：`epoll_ctl(ADD)` 注册监听

用户调用：

```c
struct epoll_event ev = {
    .events = EPOLLIN | EPOLLET,
    .data.fd = sockfd,
};
epoll_ctl(epfd, EPOLL_CTL_ADD, sockfd, &ev);
```

### 8.1 内核中的主要步骤

1. 根据 `epfd` 找到 epoll 的 `struct file` 和 `struct eventpoll`。
2. 根据 `sockfd` 找到目标 `struct file`。
3. 检查参数、循环嵌套和重复注册等约束。
4. 分配并初始化一个 `struct epitem`。
5. **把用户传入的 `struct epoll_event` 复制到 `epitem.event`。**
6. 把目标 file/fd 身份记录到该 epitem。
7. 把 epitem 插入 `eventpoll.rbr`。
8. 调用目标文件的 `poll` 查询接口，既查询当前就绪状态，也借助 `poll_wait` 注册等待关系。
9. 如果目标此刻已经就绪，将 epitem 放入 `rdllist`，必要时唤醒正在等待的任务。

### 8.2 `poll_wait` 到底做什么

`poll_wait` 不是让 `epoll_ctl` 在那里阻塞。它的核心作用是：

> 在目标文件的 `poll` 实现枚举其等待队列时，让 epoll 把自己的等待项挂到这些等待队列上，并将唤醒函数设置为 `ep_poll_callback`。

对 socket 而言，调用链可概括为：

```text
epoll_ctl(ADD)
  └─ ep_insert
      └─ 查询目标 file 的 poll 状态
          └─ socket 的 poll 实现
              └─ poll_wait(..., Socket 等待队列, ...)
                  └─ epoll 的 queue_proc
                      ├─ 创建/记录等待项
                      └─ 将 ep_poll_callback 关联到目标等待队列
```

一个目标文件的 `poll` 实现可能登记一个或多个等待队列，因此不能把所有文件都机械地理解成“只有一个固定等待队列”。

### 8.3 为什么 ADD 时还要立即检查一次状态

注册回调只能捕获之后的唤醒。如果目标在注册时已经可读或可写，只注册回调而不检查就可能错过已有状态。因此 ADD 过程中会查询当前状态；若已经就绪，epitem 会直接进入就绪集合。

---

## 9. `EPOLL_CTL_MOD` 与 `EPOLL_CTL_DEL`

### 9.1 MOD

`EPOLL_CTL_MOD` 用于修改已有监听项：

```c
ev.events = EPOLLIN | EPOLLOUT | EPOLLET;
ev.data.ptr = connection;
epoll_ctl(epfd, EPOLL_CTL_MOD, sockfd, &ev);
```

核心含义：

- 在 rbr 中找到对应 epitem；
- 更新 `epitem.event`，包括 `events` 与 `data`；
- 重新检查当前就绪状态；
- 可用于重新武装 `EPOLLONESHOT`。

### 9.2 DEL

`EPOLL_CTL_DEL` 的主要工作包括：

- 找到对应 epitem；
- 解除它与目标等待队列的关联；
- 从 `rbr` 删除；
- 如果它正在就绪链表中，也移除相应链接；
- 在引用和并发条件允许时释放 epitem。

删除过程需要与并发发生的唤醒、扫描和关闭协调，所以真实内核代码会比上述概念流程复杂。

---

## 10. 完整流程三：网络数据到达后如何变成 epoll 就绪通知

### 10.1 不要说“网卡直接调用 `ep_poll_callback`”

更严谨的链路是：

1. 网卡收到帧，通过中断、NAPI 等机制驱动内核处理收包。
2. 网络协议栈依次处理链路层、IP、TCP。
3. TCP 根据连接信息找到对应 socket，将有效载荷排入该连接的接收相关队列/缓冲区并更新状态。
4. 协议栈在适当位置唤醒 socket 的等待队列。
5. 因为 epoll 注册时已把等待项挂在该等待队列上，等待项的唤醒函数 `ep_poll_callback` 得以执行。

所以：

> 网卡负责产生输入，网络协议栈更新 socket 状态并唤醒等待队列；`ep_poll_callback` 是等待队列唤醒链路的一部分，不是网卡驱动直接调用的通用接口。

### 10.2 `ep_poll_callback` 的概念工作

回调的职责可概括为：

1. 找到对应 `epitem` 与所属 `eventpoll`。
2. 根据唤醒携带的事件提示和 `epitem.event.events` 判断该唤醒是否相关。
3. 如果 epitem 尚未在就绪集合中，把它链接到 `eventpoll.rdllist`。
4. 唤醒睡在 `eventpoll` 等待队列上的 `epoll_wait()`。
5. 若该 epoll 实例本身又被其他 poll/epoll 监听，还可能通知对应等待者。

这里是“把监听项标为值得检查”，不是把 TCP 数据复制进 epoll。

### 10.3 就绪链路图

```mermaid
sequenceDiagram
    participant NIC as 网卡/NAPI
    participant TCP as IP/TCP 协议栈
    participant SK as socket 状态与接收缓冲区
    participant SWQ as Socket 等待队列
    participant CB as ep_poll_callback
    participant RDL as eventpoll.rdllist
    participant EWQ as eventpoll 等待队列
    participant W as epoll_wait

    NIC->>TCP: 交付收到的数据包
    TCP->>SK: 更新连接状态并把数据排入接收方向
    TCP->>SWQ: 唤醒相关等待者
    SWQ->>CB: 执行已注册的回调
    CB->>RDL: 将对应 epitem 加入就绪集合（若尚未在其中）
    CB->>EWQ: 唤醒等待 epoll 结果的任务
    EWQ->>W: epoll_wait 继续运行
```

---

## 11. 完整流程四：`epoll_wait()` 如何返回事件

用户调用：

```c
struct epoll_event events[128];
int n = epoll_wait(epfd, events, 128, timeout_ms);
```

### 11.1 没有就绪项时

- `timeout == 0`：立即返回 `0`。
- `timeout > 0`：最多等待指定时间。
- `timeout == -1`：一直等待，直到有事件或被信号中断。
- 等待期间，当前任务挂到 eventpoll 的等待队列并睡眠，不会持续忙轮询整个监听集合。

### 11.2 有就绪项时

概念流程如下：

1. 从就绪集合取得待处理的 epitem。
2. 再次调用目标文件的 `poll` 查询逻辑，检查**当前实际就绪状态**。
3. 将实际结果与 `epitem.event.events` 注册掩码结合，并处理 `EPOLLERR`、`EPOLLHUP` 等规则。
4. 构造返回给用户态的 `struct epoll_event`：
   - `events`：本次实际可报告的就绪位；
   - `data`：来自 `epitem.event.data` 的用户数据。
5. 复制到用户提供的 `events[]`，最多复制 `maxevents` 项。
6. 根据 LT、ET、ONESHOT 和当前状态决定该 epitem 后续是否继续留在或重新进入就绪集合。

并发实现中，内核可能使用临时链表、溢出链表或其他机制，协调扫描期间新发生的回调；这些是版本相关的实现细节，不改变上述心智模型。

### 11.3 返回结果与注册配置的对应关系

假设注册：

```text
epitem.event.events = EPOLLIN | EPOLLOUT | EPOLLET
epitem.event.data   = connection_ptr
```

某次实际状态只有读方向就绪，则用户态可能收到：

```text
events[i].events = EPOLLIN
events[i].data   = connection_ptr
```

不会因为注册了 `EPOLLOUT` 就每次都返回 `EPOLLOUT`。注册掩码回答“我关心什么”，返回掩码回答“这一次实际报告什么”。

### 11.4 返回事件可能在处理前发生变化

就绪是状态快照，不是资源预留。多线程或其他消费者可能在当前线程处理前读走数据，因此即使收到 `EPOLLIN`，非阻塞 `read/recv` 仍可能得到 `EAGAIN`。正确程序必须把系统调用返回值作为最终事实。

---

## 12. 完整流程五：`read/recv` 才真正读取数据

事件循环的典型逻辑：

```c
for (;;) {
    int n = epoll_wait(epfd, events, MAX_EVENTS, -1);
    if (n < 0) {
        if (errno == EINTR) continue;
        /* 处理错误 */
        break;
    }

    for (int i = 0; i < n; ++i) {
        Connection *c = events[i].data.ptr;
        uint32_t ready = events[i].events;

        if (ready & (EPOLLERR | EPOLLHUP)) {
            /* 查询 SO_ERROR，完成清理；具体策略取决于协议和状态 */
        }

        if (ready & EPOLLIN) {
            /* 调用 accept/read/recv，从 socket 取数据 */
        }

        if (ready & EPOLLOUT) {
            /* 调用 connect 完成检查或继续 write/send */
        }
    }
}
```

核心关系：

```text
epoll_wait 返回 epitem 对应的就绪结果
               │
               ▼
应用根据 data 找到连接对象
               │
               ▼
read/recv/write/send 操作 socket
               │
               ▼
真正消费或生产 TCP 缓冲区中的数据
```

---

## 13. LT 与 ET

### 13.1 LT：Level Triggered，水平触发

LT 是默认模式。

只要目标仍满足就绪条件，后续 `epoll_wait()` 还可以继续返回该监听项。例如接收缓冲区仍有数据而程序只读了一部分，下一轮仍可得到 `EPOLLIN`。

优点：

- 编程模型较宽容；
- 一次没有处理完，后续仍有机会被提醒。

代价：

- 如果程序长期不消费就绪条件，可能反复收到相同通知；
- 始终监听通常可写的 socket 会造成高频 `EPOLLOUT`。

### 13.2 ET：Edge Triggered，边沿触发

ET 关注就绪状态的变化。收到通知后，如果没有把当前能处理的工作处理到不能继续，后续可能不会因为状态仍保持就绪而再次提醒。

因此 ET 通常必须满足：

1. fd 设为非阻塞；
2. 收到可读后循环 `read/recv/accept`；
3. 直到返回 `-1` 且 `errno` 为 `EAGAIN` 或 `EWOULDBLOCK`；
4. 收到可写后循环发送，直到待发送数据清空或得到 `EAGAIN`；
5. 正确处理部分读、部分写、EOF 与真实错误。

典型 ET 读循环：

```c
for (;;) {
    ssize_t n = recv(fd, buf, sizeof(buf), 0);
    if (n > 0) {
        consume(buf, (size_t)n);
        continue;
    }
    if (n == 0) {
        /* 对端有序关闭写方向 */
        close_connection(fd);
        break;
    }
    if (errno == EINTR) {
        continue;
    }
    if (errno == EAGAIN || errno == EWOULDBLOCK) {
        /* 当前已经读空，等待下一次状态变化 */
        break;
    }
    /* 真实错误 */
    close_connection(fd);
    break;
}
```

### 13.3 LT/ET 对比

| 维度 | LT | ET |
|---|---|---|
| 默认模式 | 是 | 否，需要 `EPOLLET` |
| 通知语义 | 条件保持就绪时可重复通知 | 主要在就绪状态变化时通知 |
| 是否强烈要求非阻塞 | 推荐 | 是，实践中必须配合 |
| 单次是否必须处理到 EAGAIN | 不强制，但推荐充分处理 | 必须，否则可能长期收不到新通知 |
| 编程难度 | 较低 | 较高 |
| 常见问题 | 未消费条件导致重复唤醒 | 没有读空/写到 EAGAIN，造成“事件丢失”的表象 |

---

## 14. 非阻塞、EAGAIN 与部分读写

### 14.1 为什么事件循环要用非阻塞 fd

epoll 的优势是一个线程管理多个连接。如果某次 `read`、`write`、`accept` 意外阻塞，整个事件循环就无法处理其他已就绪连接。因此监听 socket、已连接 socket 通常都设置 `O_NONBLOCK`。

### 14.2 `EAGAIN` 不是故障

对非阻塞 I/O：

- `read/recv` 返回 `-1` 且 `errno == EAGAIN/EWOULDBLOCK`：当前没有更多数据；
- `write/send` 返回 `-1` 且为该错误：当前发送方向暂时没有空间；
- `accept` 返回该错误：当前已完成连接队列暂时取空。

在 ET 模式下，EAGAIN 常常正是“一轮处理完成”的停止条件。

### 14.3 部分写必须保存剩余数据

`send(fd, buf, len, ...)` 可能返回 `0 < n < len`。应用必须保存 `buf[n..len)`，随后监听 `EPOLLOUT`，继续发送；全部写完后取消 `EPOLLOUT`。

---

## 15. 其他重要事件和模式

| 标志 | 作用 | 使用要点 |
|---|---|---|
| `EPOLLIN` | 读方向就绪 | 包括普通数据、EOF 或与读相关的状态变化，仍需看实际系统调用结果 |
| `EPOLLOUT` | 写方向就绪 | 常态下可能持续成立，应按需打开 |
| `EPOLLRDHUP` | 流式 socket 对端关闭写方向或半关闭 | 有助于更直接感知半关闭，但仍应处理 `read == 0` |
| `EPOLLERR` | 错误状态 | 即使未显式注册也可能被报告；可用 `getsockopt(SO_ERROR)` 获取错误 |
| `EPOLLHUP` | 挂断状态 | 即使未显式注册也可能被报告；不要因此跳过仍可读取的数据 |
| `EPOLLET` | 边沿触发 | 配合非阻塞，并处理到 EAGAIN |
| `EPOLLONESHOT` | 一次返回后暂时禁用该监听项 | 处理完成后用 `EPOLL_CTL_MOD` 重新武装 |
| `EPOLLEXCLUSIVE` | 减少多个 epoll 等待同一目标时的惊群 | 适用范围和可组合标志受内核规则限制，应查对应版本手册 |

---

## 16. select、poll 与 epoll 的正确比较

### 16.1 对比表

| 维度 | select | poll | epoll |
|---|---|---|---|
| 用户态传参 | 多组 `fd_set` 位图 | `pollfd[]` 数组 | `epfd` 加已在内核注册的监听集合 |
| 每次等待是否重传全部监听集合 | 是 | 是 | 否，通常通过 `epoll_ctl` 增量维护 |
| 内核查找就绪项的典型方式 | 扫描传入范围 | 扫描整个数组 | 从就绪集合取得候选项，并重新确认状态 |
| 返回后用户如何找就绪项 | 扫描被改写的位图 | 扫描 `pollfd[].revents` | 直接遍历返回的 `epoll_event[]` |
| fd 数量限制 | 常受 `FD_SETSIZE` 限制 | 无固定 `FD_SETSIZE` 位图限制，但受系统资源限制 | 无固定 `FD_SETSIZE` 位图限制，但受系统资源和 epoll 限制 |
| 监听集合维护 | 每轮重新提供 | 每轮重新提供 | 内核持久保存于 epoll 实例 |
| 触发模式 | 水平语义 | 水平语义 | 支持 LT、ET、ONESHOT 等 |
| 大量 fd、少量活跃时 | 扫描成本明显 | 扫描成本明显 | 通常更适合，等待处理主要围绕就绪项 |
| 编程复杂度 | 低 | 低到中 | 中到高，特别是 ET 与连接生命周期管理 |
| 跨平台性 | 较好 | 较好 | Linux 专有 |

### 16.2 不能把 epoll 简化成“绝对 O(1)”

更准确的复杂度描述：

- `epoll_ctl(ADD/MOD/DEL)`：需要定位和维护监听项，红黑树操作通常按 O(log n) 理解。
- 状态变化回调：主要针对发生变化的目标，不需要每轮线性扫描全部监听 fd，但仍有锁、链表、缓存一致性和唤醒成本。
- `epoll_wait()`：与可返回的就绪项数量、重新检查状态、复制到用户态的数量有关；不能说与任何规模都无关。
- 当大量 fd 同时活跃时，处理成本自然随就绪事件数量增长。
- 性能还受到系统调用频率、惊群、锁竞争、缓存局部性、业务处理时长等因素影响。

### 16.3 epoll 的核心优势

epoll 的优势不是魔法常数复杂度，而是：

1. 监听集合驻留内核，可增量修改；
2. 目标状态变化时通过等待队列回调进入就绪集合；
3. 等待时通常围绕就绪候选项工作，避免每轮扫描大量不活跃 fd；
4. 直接向用户返回就绪结果数组。

---

## 17. 从系统调用到对象的完整总流程

```text
一、创建 epoll
epoll_create1
  └─ 创建 eventpoll
      └─ 通过 struct file 放入进程 fd 表，返回 epfd

二、注册 socket
epoll_ctl(ADD, sockfd, &ev)
  ├─ sockfd -> struct file -> struct socket -> struct sock
  ├─ 创建 epitem
  ├─ epitem.event = ev                 ★ 保存 events 与 data
  ├─ epitem 插入 eventpoll.rbr
  ├─ 调用 socket poll 查询当前状态
  └─ poll_wait 将 ep_poll_callback 关联到 Socket 等待队列

三、数据到达
网卡/NAPI -> IP/TCP -> socket 接收方向有数据
  └─ 唤醒 Socket 等待队列
      └─ ep_poll_callback
          ├─ 对应 epitem 加入 rdllist（如果尚未加入）
          └─ 唤醒 eventpoll 的等待队列

四、返回事件
epoll_wait 被唤醒
  ├─ 从 rdllist 取得 epitem
  ├─ 重新调用目标 poll 检查真实就绪状态
  ├─ 用 epitem.event.events 过滤/解释结果
  ├─ 返回项.events = 本次实际就绪位
  └─ 返回项.data   = epitem.event.data

五、真正 I/O
应用根据返回项处理
  ├─ read/recv/accept：消费接收方向或连接队列
  └─ write/send：向发送方向提交数据
```

---

## 18. Netty 中的 NIO 与 Native Epoll

### 18.1 Java NIO Transport

Netty 的 NIO 传输基于 Java NIO `Selector`、`ServerSocketChannel`、`SocketChannel` 等抽象：

- 代码跨平台；
- 在 Linux 上，JDK 的 Selector 实现通常会使用 epoll，但这是 JDK 实现细节；
- Netty 面对的是 `SelectionKey` 和 Java Channel，不直接暴露内核 `epitem`。

常见类型包括：

```text
NioEventLoopGroup
NioServerSocketChannel
NioSocketChannel
```

### 18.2 Native Epoll Transport

Netty Native Epoll 直接面向 Linux epoll 能力，常见类型包括：

```text
EpollEventLoopGroup
EpollServerSocketChannel
EpollSocketChannel
```

特点：

- 仅适用于 Linux，并依赖相应原生传输库；
- 可以使用一些 Linux 特有能力和 socket 选项；
- 减少部分 Java NIO 抽象带来的限制；
- 是否更快取决于负载、JDK、Netty 版本和配置，不能一概而论。

### 18.3 与 epoll 心智模型的对应

| Netty 概念 | epoll/操作系统层面的近似对应 |
|---|---|
| EventLoop | 调用等待机制并串行处理事件的一条事件循环线程 |
| Channel | 对 socket fd 和连接状态的面向对象封装 |
| SelectionKey / Native 事件数据 | 把就绪事件映射回 Channel 的标识与关注集合 |
| interestOps | 注册关注的读、写、连接、接收等操作 |
| readyOps | 某次选择返回的实际就绪操作 |
| Pipeline | 就绪后执行的应用层处理链，不属于 epoll 内核结构 |

其中 `interestOps` 与 `readyOps` 的区分，和本文“注册关注事件”与“实际返回事件”的区分非常相似。

---

## 19. 常见误区纠正

### 误区 1：fd 就是 socket

错误。fd 是当前进程 fd 表的索引；socket 是内核对象。关系是 `fd -> file -> socket -> sock`。

### 误区 2：epoll_create1 返回 eventpoll 指针

错误。它返回整数 epfd；内核通过 fd 对应的 `struct file` 关联 `struct eventpoll`。

### 误区 3：事件不在 epitem 中

表述不完整。**注册用的 `struct epoll_event event` 明确保存在 epitem 中**，其中有监听掩码和用户数据；但当前实际就绪状态由目标对象动态产生，不是事件历史记录。

### 误区 4：epitem.event 里保存的就是 epoll_wait 每次返回的实际事件

错误。`epitem.event` 保存注册配置；`epoll_wait` 返回的 `events` 是当次重新检查后的实际结果，`data` 则来自注册配置。

### 误区 5：rdllist 里装的是 fd

错误。rdllist 链接的是已经就绪的 epitem 节点。

### 误区 6：rdllist 里装的是网络数据或每个网络包

错误。TCP 数据在 socket 的接收相关队列/缓冲区中；rdllist 只表明某条监听关系需要被检查。同一 epitem 的多次唤醒可以合并。

### 误区 7：网卡收到包后直接调用 ep_poll_callback

错误。中间经过网卡驱动/NAPI、网络协议栈、socket 状态更新和 Socket 等待队列唤醒，回调才会被执行。

### 误区 8：收到 EPOLLIN 就一定能读到正数长度数据

错误。也可能读到 EOF、错误，或者因并发消费得到 EAGAIN。应以 `read/recv` 返回值为准。

### 误区 9：收到 EPOLLOUT 表示数据已发送到对端

错误。通常只表示本地发送方向当前能接收一些数据。

### 误区 10：ET 比 LT 天然更快

错误。ET 可能减少重复通知，但复杂度和错误风险更高。是否更快取决于事件模型、批处理、连接活跃度和实现质量。

### 误区 11：epoll 所有操作都是 O(1)

错误。`epoll_ctl` 涉及监听集合查找和维护，通常按 O(log n) 理解；等待与返回成本也随实际就绪项数量变化。

### 误区 12：只要使用 epoll，程序就不会阻塞

错误。目标 fd 若仍是阻塞模式，或业务处理、锁、磁盘、DNS 等操作阻塞，事件循环仍会卡住。

---

## 20. 调试与排错清单

### 20.1 有事件但读不到数据

- 是否是 EOF：`read/recv == 0`？
- 是否被其他线程先读走？
- 是否返回 `EAGAIN`，这在非阻塞并发场景中可能正常？
- 是否仅收到 `EPOLLERR/EPOLLHUP/EPOLLRDHUP`？
- 是否把 `events[i].data` 按错误的 union 成员解释？

### 20.2 ET 模式“再也收不到事件”

- 是否把 fd 设置为非阻塞？
- 收到 `EPOLLIN` 后是否循环读到 EAGAIN？
- 监听 socket 是否循环 accept 到 EAGAIN？
- 使用 `EPOLLONESHOT` 后是否通过 MOD 重新武装？
- 是否误把部分读取当作“已经读空”？

### 20.3 CPU 100%

- 是否长期监听始终可写的 `EPOLLOUT`？
- 是否某个 LT 就绪条件一直没有被消费？
- `epoll_wait` 的 timeout 是否错误地设为 `0` 形成忙轮询？
- 错误或挂断连接是否未从 epoll 删除并关闭？
- 业务循环是否在 EAGAIN 后仍继续无条件重试？

### 20.4 fd 复用导致连接错乱

- 是否把 fd 作为永久唯一连接 ID？
- 关闭前是否正确 DEL 并清理连接对象？
- 返回事件中的 `data.ptr` 是否已经指向释放对象？
- 多线程下连接对象是否有安全的生命周期和引用管理？

---

## 21. 建议的 Linux 源码阅读路线

源码字段和函数会随版本调整，建议先固定一个内核版本，再按下面路线阅读。

### 21.1 epoll 主线

文件：`fs/eventpoll.c`

建议关注：

1. `struct eventpoll`：epoll 实例的整体结构。
2. `struct epitem`：监听项，重点找其中的 `struct epoll_event event`。
3. 创建入口：`epoll_create1` 对应的内核实现与 eventpoll 初始化。
4. 控制入口：`epoll_ctl` 对应实现。
5. `ep_insert`：ADD 如何创建 epitem、加入 rbr、注册回调并初查就绪状态。
6. `ep_modify`：MOD 如何更新 `epitem.event` 并复查状态。
7. `ep_remove`：DEL 或文件释放时如何解除关联。
8. `ep_ptable_queue_proc`：如何借助 poll table 把等待项挂到目标等待队列。
9. `ep_poll_callback`：目标等待队列唤醒后如何把 epitem 放入就绪集合并唤醒等待者。
10. `ep_poll`、发送事件相关函数：如何等待、扫描、复查并复制结果到用户态。

### 21.2 fd 与 VFS 主线

建议关注：

- `include/linux/fdtable.h`：fd 表相关结构。
- `include/linux/fs.h`：`struct file` 和文件操作。
- `fs/file.c`：fd 安装、查找和关闭相关逻辑。
- 匿名 inode 相关实现：epoll fd 如何获得一个 `struct file`。

### 21.3 Socket 与 TCP 主线

建议关注：

- `include/linux/net.h`：`struct socket`。
- `include/net/sock.h`：`struct sock`、等待队列和唤醒相关结构。
- `net/socket.c`：Socket 文件操作和 poll 入口。
- `net/ipv4/tcp.c`：TCP poll 状态判断、收发和状态机相关代码。
- TCP 接收路径：理解数据如何进入连接的接收队列并触发数据就绪通知。

### 21.4 带着问题读源码

阅读时依次回答：

1. `epitem.event` 在哪里赋值？
2. `event.events` 在回调过滤和返回复查中如何使用？
3. `event.data` 在哪里被复制回用户态？
4. epitem 什么时候插入 rbr？
5. epitem 什么时候进入或离开 rdllist？
6. 如何避免同一 epitem 无限重复入链？
7. 扫描 rdllist 时发生新的 callback，内核如何避免丢失？
8. LT 为什么可能重新进入就绪集合？
9. ET 和 ONESHOT 在哪里改变后续行为？
10. 目标 file 关闭时，epitem 如何被清理？

---

## 22. 一页复习版

```text
【对象】
fd 是进程 fd 表索引
socket fd -> struct file -> struct socket -> struct sock/tcp_sock
epfd      -> struct file -> struct eventpoll

【监听】
每次 EPOLL_CTL_ADD 建立一个 epitem
epitem 位于 eventpoll.rbr
epitem 内部保存 struct epoll_event event
event.events = 注册监听掩码与模式
event.data   = 用户自定义返回数据

【回调】
socket poll_wait 把 epoll 等待项挂到 Socket 等待队列
协议栈更新 socket 状态后唤醒等待队列
ep_poll_callback 把对应 epitem 加入 rdllist

【就绪集合】
rdllist 保存已就绪的 epitem
不保存 fd 整数
不保存 socket 实体
不保存 TCP 数据
不保存每次数据到达的独立消息

【返回】
epoll_wait 从 rdllist 取候选 epitem
重新检查目标当前状态
返回.events = 本次实际就绪结果
返回.data   = epitem.event.data

【真正 I/O】
read/recv 从 TCP 接收方向取数据
write/send 向 TCP 发送方向提交数据
epoll 本身不搬运业务数据

【模式】
LT：条件仍成立可继续通知
ET：通常只在状态变化时通知，必须非阻塞并处理到 EAGAIN

【复杂度】
epoll_ctl 通常包含 O(log n) 的监听集合操作
epoll_wait 主要与实际就绪和返回项数量相关
不要说 epoll 所有操作都是 O(1)
```

---

## 23. 最终心智模型

epoll 可以概括成三层：

1. **监听层**：`eventpoll.rbr` 持久管理所有 epitem；每个 epitem 内明确保存注册的 `struct epoll_event event`。
2. **通知层**：目标文件等待队列发生唤醒时，`ep_poll_callback` 将对应 epitem 放入 `rdllist`，并唤醒 `epoll_wait`。
3. **I/O 层**：`epoll_wait` 复查状态并返回实际就绪结果；应用再通过 socket 系统调用处理 TCP 收发缓冲区中的数据。

一句话总结：

> **epitem 保存“监听谁、关心什么、返回什么用户数据”；rdllist 保存“哪些 epitem 现在值得检查”；TCP 缓冲区保存“真正的数据”。**

---

## 24. 参考手册

- `man 2 epoll_create1`
- `man 2 epoll_ctl`
- `man 2 epoll_wait`
- `man 7 epoll`
- Linux 内核源码：`fs/eventpoll.c`
- Linux 内核源码：`net/socket.c`
- Linux 内核源码：`net/ipv4/tcp.c`

