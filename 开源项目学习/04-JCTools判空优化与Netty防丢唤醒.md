# JCTools 的 isEmpty() 为什么值得优化？Netty 又怎样避免丢失唤醒？

**先分清两件事。** [JCTools PR #447](https://github.com/JCTools/JCTools/pull/447) 降低了链式数组队列判空时的计算成本。Netty 是使用这类队列的下游实例，自己负责协调入队与休眠。PR 保留了旧的并发读序和判空语义，未改 Netty 的唤醒协议。

## 一、既然能直接 poll，为什么还要判空？

想象一个线程同时负责网络 I/O 和别人提交的任务。此时没有网络事件，但队列里已经有一个 Runnable。如果线程直接阻塞等网络，它就可能让这个任务白等。

| 线程此刻要做什么 | 该用什么 | 会发生什么 |
| --- | --- | --- |
| 决定能否放心等 I/O | `isEmpty()` | 读两个索引，不拿走任务 |
| 真正取出并执行任务 | `poll()` | 非空时读取元素、清槽、推进消费索引 |
| 只想看看队首是谁 | `peek()` | 要访问元素槽，可能等待生产者发布 |

**消费前不必先判空。** 如果目标就是消费，直接处理 `poll()` 的返回值。JCTools 这类队列的 `offer()` 和 `poll()` 都不需要先调用公开的 `isEmpty()`。后者有自己的空槽判断。

### Netty 真在哪里用？

以 Netty 4.1.118.Final 的默认 NIO 配置为例。`NioEventLoop` 创建任务队列时会走 `PlatformDependent.newMpscQueue(...)`。无界配置可选 `MpscUnboundedArrayQueue` 或 Atomic 变体，有界配置可选分块队列，也允许自定义工厂。

1. `run()` 先把 `hasTasks()` 传给选择策略。这里会检查主队列，必要时还会检查尾任务队列 `tailTasks`。
2. 默认策略发现有任务，调用 `selectNow()` 非阻塞检查网络事件，随后进入 I/O 和任务处理阶段。
3. 没有任务时，先公布等待期限，再查一次队列。若仍为空，才根据截止时间选择无限等待、限时等待或立即返回。

**阻塞为了节约空闲 CPU。** 没有“每隔几毫秒才能读一次队列”的规定。`selectNow()` 检查的是 I/O 就绪状态，`poll()` 取的是 Java 队列里的任务。

源码定位 · [NioEventLoop.run](https://github.com/netty/netty/blob/netty-4.1.118.Final/transport/src/main/java/io/netty/channel/nio/NioEventLoop.java#L505-L535) · [默认策略](https://github.com/netty/netty/blob/netty-4.1.118.Final/transport/src/main/java/io/netty/channel/DefaultSelectStrategy.java#L29-L31) · [主队列](https://github.com/netty/netty/blob/netty-4.1.118.Final/common/src/main/java/io/netty/util/concurrent/SingleThreadEventExecutor.java#L328-L331) · [尾队列](https://github.com/netty/netty/blob/netty-4.1.118.Final/transport/src/main/java/io/netty/channel/SingleThreadEventLoop.java#L139-L141) · [队列工厂](https://github.com/netty/netty/blob/netty-4.1.118.Final/common/src/main/java/io/netty/util/internal/PlatformDependent.java#L1035-L1051)

## 二、先搞清楚，判的是哪个“空”？

`BaseMpscLinkedArrayQueue` 是多生产者、单消费者队列。`pIndex` 和 `cIndex` 是跨数组延续的逻辑进度，和当前数组的物理下标要分开看。

- 正常生产、消费各前进 2。消费索引始终为偶数，生产索引的最低位留给扩容。
- 数组槽可循环复用，所以扩容边界会变。旧数组末尾额外的槽存下一块的引用，`JUMP` 写在本次切换的普通槽。消费者遇到它就换数组，沿用同一个逻辑索引去取元素。只向前消费，单向链接够用。
- 例如 4 个环形槽加 1 个链接槽，正常物理槽号为 `(index >>> 1) & 3`。逻辑索引 6 对应槽 3，8 又回到槽 0。看到槽号 3 本身，无法判断该不该换数组。

### 为什么差 1 仍然算空？

生产者拿到扩容权后，消费者可能刚好取完旧元素。此时 `c = 6`，生产索引从 6 变成 7。多出来的 1 只表示有人正在扩容。新数组若分配失败，生产者还能将 7 回滚成 6。

| c | p | p − c | 此时的含义 | isEmpty() |
| ---: | ---: | ---: | --- | --- |
| 6 | 6 | 0 | 追平了 | true |
| 6 | 7 | 1 | 追平了，扩容中 | true |
| 6 | 8 | 2 | 至少有一个逻辑位置待消费 | false |
| 6 | 9 | 3 | 还有一个位置待消费，同时正在扩容 | false |

**扩容标志和元素发布是两个问题。** 普通入队可以先 CAS 占位，再写元素。扩容路径则先写新元素和链接，再发布偶数生产索引，最后写旧槽的 `JUMP`。这两条路径都可能让消费者先看到进度，再看到槽里的内容。

因此，同一个消费者刚读到非空，立刻 `poll()` 也可能短暂自旋。严格版 `poll()` 发现槽为 null 且索引显示有位置待消费，会等发布。`relaxedPoll()` 允许更早返回 null。不能把一次非空解释成“一定能立刻拿到对象”。

源码定位 · [扩容失败回滚与发布顺序](https://github.com/JCTools/JCTools/blob/9a2fcb5497086c7ec2e48e6663f44ac6e75f5a6d/jctools-core/src/main/java/org/jctools/queues/BaseMpscLinkedArrayQueue.java#L732-L776) · [严格 poll](https://github.com/JCTools/JCTools/blob/9a2fcb5497086c7ec2e48e6663f44ac6e75f5a6d/jctools-core/src/main/java/org/jctools/queues/BaseMpscLinkedArrayQueue.java#L292-L329) · [Issue #355](https://github.com/JCTools/JCTools/issues/355)

## 三、先读谁真的有区别吗？

用三个角色来演示。生产者放任务，唯一消费者取任务，观察线程只判空。观察线程在两次读取之间被暂停。

| 时刻 | 发生的事 | 真实 p | 真实 c | 队列 |
| --- | --- | ---: | ---: | --- |
| T1 | 起初只有 A | 2 | 0 | A |
| T2 | 观察线程读第一个索引 | 2 | 0 | A |
| T3 | 生产者放 B | 4 | 0 | A、B |
| T4 | 消费者取 A | 4 | 2 | B |
| T5 | 观察线程读第二个索引 | 4 | 2 | B |

- **先读 p**，拼出旧 p = 2、新 c = 2，返回空。但从 T1 到 T5 队列从未空过。
- **先读 c**，拼出旧 c = 0、新 p = 4，返回非空。即使这两个数不能代表返回时的准确长度，判空方向是对的。

为什么能排除上面这种假空？忽略跨越极大索引距离的情况，假设第一次读 c 时就有至少一个逻辑位置待消费，彼时 p 至少比 c 多 2。之后即使消费继续，观察线程手里的旧 c 也不会跟着变。后读的 p 即使发生扩容回滚，也只去掉标志位，不会撤销那一个完整位置。

**两个容易混淆的边界**

1. 如果在第二次读取之后才入队，返回 true 时队列可能已经有数据。判空结果过期了。这和“整个调用期间都有数据却判空”不同。
2. 如果是 EventLoop 这个唯一消费者自己在判断，其他线程不能同时替它消费 A。上表解释通用观察者的读序。EventLoop 更关心的竞态是**判完空到真正睡着之间，谁负责新来的任务**。

看到非空时队列可能已经被唯一消费者清空，这通常只会让旁观者多做一次检查。看到空也不会自动导致假死。后果要看调用方有没有重查、唤醒与超时机制。

## 四、Netty 怎么堵住判空后入队的窗口？

### 先看一个会出问题的顺序

1. EventLoop 看到队列空，此时还对外显示 `AWAKE`。
2. 外部线程提交任务，看到 EventLoop 醒着，跳过唤醒。
3. EventLoop 才宣布准备睡，直接进入 `select()`。若没有其他事件，任务就可能一直等。

**即使第 1 步的判空完全准确，这个问题仍会发生。** 所以要在宣布准备睡之后重新检查。

### 真实协议的精简代码

以已启动的 EventLoop 和需要立即唤醒的普通外部任务为例。省略任务拒绝、关闭和调度逻辑。`AWAKE = -1L`，`NONE = Long.MAX_VALUE` 表示没有定时任务截止点。

```java
// EventLoop，进入 SELECT 分支后
nextWakeupNanos.set(deadline);               // C1 公布等待意图
try {
    if (!hasTasks()) {                      // C2 再查队列
        select(deadline);
    }
} finally {
    nextWakeupNanos.lazySet(AWAKE);          // 退出等待阶段
}

// 外部线程，正常提交成功且需要立即唤醒
addTask(task);                              // P1 先入队
if (nextWakeupNanos.getAndSet(AWAKE) != AWAKE) { // P2 读旧值并复位
    selector.wakeup();
}
```

| 任务何时到达 | 哪一步处理 | 结果 |
| --- | --- | --- |
| 第一次判空后，C1 前已完成入队和唤醒检查 | C2 看到任务 | 即使生产者没唤醒，也不进入阻塞 |
| C1 后，C2 前 | C2 能观察到已入队的任务，P2 也可能发出唤醒 | 两道措施可能同时生效 |
| C2 已判空，尚未调用 select | P2 发出唤醒 | 下一次阻塞选择立即返回 |
| 已经阻塞 | P2 发出唤醒 | 正在进行的选择返回 |

`getAndSet` 返回旧状态，首个看到等待状态的提交者把它改回 `AWAKE` 并负责唤醒。其他提交者可以合并通知。**任务数量由队列保存，唤醒信号只需让线程回来检查队列。**

### 为什么提前调用 wakeup 也有效？

JDK 约定当前没有选择操作时，唤醒会作用于下一次选择。多次调用可以合并，中间的 `selectNow()` 可以消耗待处理的唤醒。Linux 上 OpenJDK 21 的 `EPollSelectorImpl` 用注册在 epoll 上的 `eventfd` 实现通知。Netty 原生 `EpollEventLoop` 则直接操作自己的 eventfd，两套实现不要混用。

### 面试追问：两边会不会都看见旧值？

把普通 CAS 入队简化成单个生产者、一次等待、没有其他线程改状态的模型。令 P1 指成功推进生产索引的 CAS，C2 指二次检查中读取生产索引的那一步。假定任务还未消费。

- EventLoop 先公布再检查，要求 `C1 < C2`。外部线程先入队再检查，要求 `P1 < P2`。
- 如果 C2 没看到推进，就需要 `C2 < P1`。如果 P2 仍读到最初的 AWAKE，就需要 `P2 < C1`。
- 合起来是 `C1 < C2 < P1 < P2 < C1`，无法排成一致的同步顺序。

这可以用 Dekker 式“先写后读”理解。上面的反证只解释简化模型，完整实现还涉及扩容、多个生产者和通知合并。Java 层看 volatile 和原子操作的内存语义，具体机器屏障由 JVM 和架构决定。退出等待时的 `lazySet` 主要用于减少冗余唤醒，不能照搬到 C1，也不能任意把索引降级为普通读。

版本对照 · [4.1.43 的 wakenUp](https://github.com/netty/netty/blob/netty-4.1.43.Final/transport/src/main/java/io/netty/channel/nio/NioEventLoop.java#L126) · [4.1.44 的 nextWakeupNanos](https://github.com/netty/netty/blob/netty-4.1.44.Final/transport/src/main/java/io/netty/channel/nio/NioEventLoop.java#L127) · [execute 条件](https://github.com/netty/netty/blob/netty-4.1.118.Final/common/src/main/java/io/netty/util/concurrent/SingleThreadEventExecutor.java#L834-L859) · [wakeup 实现](https://github.com/netty/netty/blob/netty-4.1.118.Final/transport/src/main/java/io/netty/channel/nio/NioEventLoop.java#L859-L863)

规范与实现 · [Selector.wakeup](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/channels/Selector.html#wakeup()) · [JLS 17.4.4](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html#jls-17.4.4) · [JDK Linux Selector](https://github.com/openjdk/jdk21u/blob/master/src/java.base/linux/classes/sun/nio/ch/EPollSelectorImpl.java#L253-L271) · [Netty 原生 epoll](https://github.com/netty/netty/blob/netty-4.1.118.Final/transport-classes-epoll/src/main/java/io/netty/channel/epoll/EpollEventLoop.java#L188-L197)

## 五、回到我的 PR，到底省了什么？

[Issue #403](https://github.com/JCTools/JCTools/issues/403) 关注的是处理扩容标志后引入的计算开销。旧表达式按 Java 从左到右求值，**原本就先读 c，再读 p**。

```java
// 旧版
return (lvConsumerIndex() - lvProducerIndex()) / 2 == 0;

// 我的掩码方案，清除 p 的最低位
final long c = lvConsumerIndex();
final long p = lvProducerIndex();
return c == (p & ~1L);

// 最终合入版，维护者 nitsanw 在分支上改写，我复测
final long cIndex = lvConsumerIndex();
final long pIndex = lvProducerIndex();
return pIndex - cIndex < 2;
```

### 为什么不用右移代替除法？

| x = c − p | Java 的 x / 2 | x >> 1 | 队列状态 |
| ---: | ---: | ---: | --- |
| 0 | 0 | 0 | 空 |
| −1 | 0 | −1 | 仅有扩容位，右移会判错 |
| −2 | −1 | −1 | 非空 |
| −3 | −1 | −2 | 非空，数值仍有差异 |

Java 整数除法向零截断，算术右移对负奇数向下取整。实测 C2 已经去掉了 `idiv`，但要保留舍入修正。以下是旧路径的指令含义，省略寄存器和装载指令。

```java
long x = c - p;                   // sub
long sign = x >>> 63;             // shr 63，负数得 1，否则得 0
long quotient = (x + sign) >> 1;  // add，再 sar 1
return quotient == 0;
```

例如 x = −1，先加 1 再右移得到 0。真正要回答的问题只是“差值够不够一个元素”，无需算出整个商。掩码版的热区观察到 `and`、`cmp`。不能据此声称所有 CPU 都恰好执行两个微操作或固定花两周期。

### 为什么换成小于 2，连 long 回绕也成立？

设两个采样值之间的完整逻辑步数为 n，扩容位为 r。合法进度下，`p − c = 2n + r`，其中 n ≥ 0，r 只能为 0 或 1。n 可以包含已经预留但尚未发布的槽位。

- n = 0 时差值是 0 或 1，掩码判等和差值小于 2 都成立。
- n ≥ 1 时差值至少为 2。旧版计算相反方向的差，除以 2 后也不会等于 0。
- Java long 按低 64 位保留减法结果。前提是读到的前向距离小于 2⁶³ 个索引单位，包括两次读取之间的推进量。不能把这个公式套到任意两个 long 上。

| 测试输入 | Java 中的 p − c | 期望 |
| --- | ---: | --- |
| c = −2，p = −1 | 1 | 空 |
| c = MIN_VALUE，p = MIN_VALUE + 1 | 1 | 空 |
| c = MAX_VALUE − 1，p = MIN_VALUE | 2 | 非空 |
| c = MAX_VALUE − 1，p = MIN_VALUE + 1 | 3 | 非空 |

跨界后 p 的有符号数值可能比 c 小，因此不能先用 `p < c` 判断谁落后。反例也能解释读序的重要性，假设乱取 c = 4、p = 2，差值 −2 也小于 2，掩码却判非空。两种写法的等价性依赖队列保证的进度关系。

### 零点几纳秒，到底怎样排除噪声？

**第一轮用于筛选方案。** 同一个 JMH 方法内循环 256 次，正反两种执行顺序，每种状态共 6 个独立 fork。下表为均摊 ns/call，误差是按 fork 均值计算的 95% 置信区间。

| 早期循环基准 | 稳态空 | 稳态非空 |
| --- | ---: | ---: |
| 旧版有符号除法 | 0.4087 ± 0.0370 | 0.3877 ± 0.0239 |
| 清最低位后判等 | 0.2234 ± 0.0062 | 0.2264 ± 0.0167 |
| 均值降幅 | 约 45% | 约 42% |

手写循环会改变内联、展开和指令重叠，均摊值不等于独立调用延迟。评审后去掉手写循环，让 JMH 负责重复调用并消费结果。

**第二轮用于选择合入写法。** Windows 11、i7-14650HX、Temurin 21.0.10，固定到同一 P 核，3 个 fork，每个 5 轮预热、5 轮测量。下表摘自 [最终复测评论](https://github.com/JCTools/JCTools/pull/447#issuecomment-8154124299)，单位 ns/op，队列为 MpscUnboundedArrayQueue。

| 单次调用基准 | 差值版 | 掩码版 |
| --- | ---: | ---: |
| 空队列 | 0.549 ± 0.013 | 0.515 ± 0.015 |
| 非空队列 | 0.523 ± 0.005 | 0.524 ± 0.017 |
| 未改动的空基线 | 0.389 ± 0.017 | 0.367 ± 0.012 |
| 未改动的非空基线 | 0.379 ± 0.017 | 0.355 ± 0.010 |

**怎么看表？** 空队列差约 6.6%，但未改动的空基线也差约 6%。基线是简单 volatile 字段比较，不是旧版除法。非空结果几乎相同，现有证据不足以断言某个候选更快。两轮测量方式不同，禁止跨表相减。

- **正确性**覆盖 6 个基础实现、18 个具体队列。手写模板同步生成 5 个变体。差值版在复测提交上通过 216 项专项测试。`size()`、`poll()`、`peek()` 未改。
- **机器码**用 WSL 的 perfasm 软件 cpu-clock 采样和 Windows C2 反汇编解释指令变化。软件采样无法提供硬件周期计数。
- **测量边界**固定核心和多 fork 可以降低噪声，仍有睿频、温度及同核干扰。若要给出合入版相对旧版的准确降幅，还要用修订后的同一基准直接比较这两版。Netty 整体吞吐和尾延迟需要另外压测。

## 六、面试时怎么讲

> 我优化了 JCTools 链式数组队列的判空热路径。生产索引最低位用来标记扩容，所以差 1 也可能是空。旧实现用有符号除法处理这个边界，我通过 C2 汇编确认它仍需要负数舍入修正。我用位掩码消除这部分计算，补了负索引、扩容和回绕测试。维护者提出差值小于 2 的写法，我按评审意见修改 JMH 并复测，两个候选表现接近，最终合入了差值版。

**被追问下游价值时**，用 Netty 的阻塞前检查举例。只讲减少高频判断的计算成本。不要说自己修复了 Netty 的丢唤醒，也不要把早期掩码版的降幅写成最终版或 Netty 的收益。

复核入口 · [PR 与初版数据](https://github.com/JCTools/JCTools/pull/447) · [实际合入代码](https://github.com/JCTools/JCTools/blob/9a2fcb5497086c7ec2e48e6663f44ac6e75f5a6d/jctools-core/src/main/java/org/jctools/queues/BaseMpscLinkedArrayQueue.java#L212-L222) · [JMH 源码](https://github.com/JCTools/JCTools/blob/9a2fcb5497086c7ec2e48e6663f44ac6e75f5a6d/jctools-benchmarks/src/main/java/org/jctools/jmh/queues/LinkedArrayQueueIsEmptyBenchmark.java)
