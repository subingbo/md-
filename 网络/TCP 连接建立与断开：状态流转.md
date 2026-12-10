# TCP 连接建立与断开：状态流转

## 一、三次握手（建立连接）

假设客户端主动连接，服务端处于监听状态。

### 状态流转

| 阶段 | 客户端      | 服务端       | 报文                 |
| ---- | ----------- | ------------ | -------------------- |
| 初始 | CLOSED      | LISTEN       | —                    |
| ①    | SYN-SENT    | LISTEN       | 客户端发送 SYN       |
| ②    | SYN-SENT    | SYN-RECEIVED | 服务端发送 SYN + ACK |
| ③    | ESTABLISHED | SYN-RECEIVED | 客户端发送 ACK       |
| 完成 | ESTABLISHED | ESTABLISHED  | 服务端收到 ACK       |

### 流程图

```
客户端                         服务端

CLOSED                         LISTEN
   |                              |
   | -------- SYN --------------> |
   |                              |
SYN-SENT                   SYN-RECEIVED
   |                              |
   | <------ SYN + ACK ---------- |
   |                              |
ESTABLISHED                      |
   |                              |
   | -------- ACK --------------> |
   |                              |
   |                         ESTABLISHED
```

**关键点：**

- 客户端发送 SYN 后进入 SYN-SENT。
- 服务端收到 SYN 后进入 SYN-RECEIVED。
- 客户端收到 SYN + ACK 后进入 ESTABLISHED。
- 服务端收到最后的 ACK 后进入 ESTABLISHED。

## 二、四次挥手（断开连接）

假设客户端主动关闭连接。

### 状态流转

| 阶段 | 客户端      | 服务端      | 报文                     |
| ---- | ----------- | ----------- | ------------------------ |
| 初始 | ESTABLISHED | ESTABLISHED | —                        |
| ①    | FIN-WAIT-1  | ESTABLISHED | 客户端发送 FIN           |
| ②    | FIN-WAIT-1  | CLOSE-WAIT  | 服务端收到 FIN           |
| ③    | FIN-WAIT-2  | CLOSE-WAIT  | 客户端收到 ACK           |
| ④    | FIN-WAIT-2  | LAST-ACK    | 服务端发送 FIN           |
| ⑤    | TIME-WAIT   | LAST-ACK    | 客户端收到 FIN，发送 ACK |
| ⑥    | TIME-WAIT   | CLOSED      | 服务端收到 ACK           |
| 完成 | CLOSED      | CLOSED      | 客户端等待 2MSL          |

### 流程图

```
客户端                         服务端

ESTABLISHED                 ESTABLISHED
    |                            |
    | -------- FIN ------------> |
    |                            |
FIN-WAIT-1                  CLOSE-WAIT
    |                            |
    | <-------- ACK ------------ |
    |                            |
FIN-WAIT-2                  CLOSE-WAIT
    |                            |
    |                            | 应用程序处理剩余工作
    |                            |
    | <-------- FIN ------------ |
    |                            |
TIME-WAIT                   LAST-ACK
    |                            |
    | -------- ACK ------------> |
    |                            |
TIME-WAIT                    CLOSED
    |
    | 等待 2MSL
    |
CLOSED
```

**关键点：**

- FIN：表示自己不再发送数据，不代表不能接收数据。
- CLOSE-WAIT：收到对方 FIN，等待本地应用程序关闭连接。
- FIN-WAIT-2：自己的 FIN 已经得到确认，等待对方 FIN。
- LAST-ACK：已经发送自己的 FIN，等待最后的 ACK。
- TIME-WAIT：等待 2MSL，确保连接可靠关闭。

## 三、TIME-WAIT 为什么存在？

主动关闭连接的一方进入 TIME-WAIT，主要有两个目的：

### 1. 保证可靠关闭

最后一个 ACK 可能丢失。

```
客户端                         服务端

   ACK --------X（丢失）

                                LAST-ACK
                                    |
                                超时重传 FIN
                                    |
   收到 FIN                       |
   重新发送 ACK ------------------->
```

TIME-WAIT 保留连接状态，使客户端能够识别重传的 FIN 并重新回复 ACK。

### 2. 防止旧报文干扰新连接

TCP 使用四元组标识连接：

```
源 IP + 源端口 + 目标 IP + 目标端口
```

如果立即使用相同四元组建立新连接，旧连接的延迟报文可能干扰新连接。

TIME-WAIT 等待 2MSL，让旧报文有足够时间从网络中消失。

### 3. Socket 已关闭，为什么还能发送 ACK？

因为应用层 Socket 关闭 ≠ 内核 TCP 状态立即销毁。

```
Java socket.close()
        |
        v
关闭文件描述符
        |
        v
释放普通 Socket 资源
        |
        v
内核保留 TIME-WAIT 控制块
        |
        v
收到重传 FIN
        |
        v
内核 TCP 协议栈自动回复 ACK
        |
        v
2MSL 超时
        |
        v
彻底清理 TIME-WAIT 状态
```

Linux 使用专门的 `inet_timewait_sock` 结构维护 TIME-WAIT 状态。

它保留处理连接收尾所需的信息，而不是原来的完整 Socket。

## 四、TCP 常见状态速查表

| 状态         | 含义                                 |
| ------------ | ------------------------------------ |
| CLOSED       | 连接关闭                             |
| LISTEN       | 服务端监听连接                       |
| SYN-SENT     | 已发送 SYN，等待 SYN + ACK           |
| SYN-RECEIVED | 已收到 SYN，等待 ACK                 |
| ESTABLISHED  | 连接建立，可以双向通信               |
| FIN-WAIT-1   | 已发送 FIN，等待确认或对端 FIN       |
| FIN-WAIT-2   | 自己的 FIN 已确认，等待对端 FIN      |
| CLOSE-WAIT   | 收到对端 FIN，等待本地应用关闭       |
| LAST-ACK     | 已发送 FIN，等待最后 ACK             |
| TIME-WAIT    | 等待 2MSL，处理连接收尾              |
| CLOSING      | 双方同时关闭，等待对方确认自己的 FIN |

## 五、面试重点总结

| 问题                           | 核心答案                                            |
| ------------------------------ | --------------------------------------------------- |
| 为什么三次握手？               | 双方确认发送和接收能力，完成初始序列号同步          |
| 为什么四次挥手？               | TCP 全双工，两个方向需要分别关闭                    |
| 为什么有 CLOSE-WAIT？          | 等待本地应用程序处理完毕并关闭                      |
| 为什么有 TIME-WAIT？           | 可靠关闭 + 防止旧报文干扰新连接                     |
| TIME-WAIT 能提前关闭吗？       | 正常状态机等待 2MSL，内核特定机制可以安全复用或回收 |
| Socket 关闭后为什么还能 ACK？  | 内核仍保留 TIME-WAIT 控制块                         |
| TIME-WAIT 是否占用 Java 线程？ | 不需要线程一直等待                                  |

**最重要的理解：**

1. TCP 状态由客户端和服务端分别维护，不是同时变化。
2. TCP 是全双工协议，两个方向可以独立关闭。
3. 应用层 Socket 关闭，不代表内核 TCP 状态立即消失。
4. TIME-WAIT 是内核维护的连接收尾状态。