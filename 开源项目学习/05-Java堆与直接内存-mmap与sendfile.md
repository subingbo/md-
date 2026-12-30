# Java 堆、直接内存、mmap 与 sendfile 复习笔记(感觉直接内存可以作为被我主动管理的mmap)

**先问数据要去哪。** 把文件原样发给客户端，重点是让字节少经过应用。扫描日志只留下错误码，重点是少搬无用字段。若最终要构建很多 Java 对象，还要控制对象数量和存活时间。

本文以 **Linux 常规文件、OpenJDK 21 NIO、普通 TCP** 为主。涉及正式版 FFM 时标注 JDK 22+。拷贝次数用来解释一条具体路径，不能直接当成性能排名。

## 一、它们分别解决什么问题？

| 方案 | Java 入口 | 应用看到什么 | 谁负责释放或推进 |
| --- | --- | --- | --- |
| 堆缓冲 | `byte[]`、`ByteBuffer.allocate` | Java 堆中的字节 | GC 回收不可达对象 |
| 直接缓冲 | `ByteBuffer.allocateDirect` | 堆中的缓冲对象，指向堆外字节 | JDK 通常用 Cleaner，框架池化时另有归还规则 |
| 文件映射 | `FileChannel.map` | 一段能按偏移访问文件的虚拟地址 | 传统映射随可达性清理，支持的可关闭 Arena 可显式解除映射 |
| 文件传输 | `FileChannel.transferTo` | 偏移、待发长度、实际传输量 | 调用者推进进度，JDK 和 OS 选择路径 |

堆与直接缓冲回答“应用的缓冲放在哪”，文件映射回答“能否直接访问文件页”，sendfile 回答“能否让内核把文件送到目标”。**映射得到的 MappedByteBuffer 也是 direct buffer。** 看到 `isDirect() == true` 不能推断它由 allocateDirect 创建。

### 三个都叫 direct 的概念

| 名词 | 改变的环节 | 仍可能存在的开销 |
| --- | --- | --- |
| `allocateDirect()` | 用可供原生 I/O 访问的用户态缓冲，常可省去 JDK 的堆内外中转 | 通常仍经过 Page Cache，仍有内核与用户缓冲之间的复制 |
| Linux `O_DIRECT` | 打开文件时请求直接 I/O，尽量绕开文件数据的 Page Cache | 文件系统支持、地址、偏移和长度对齐等要求，仍要处理短读写 |
| `sendfile()` | 将文件数据转到另一个描述符，应用无需接收整段负载 | 通常仍经过 Page Cache，是否零 CPU 负载拷贝取决于实际路径 |

**判断题**　`FileChannel.open(path, READ)` 再 `read(directBuf)`，会自动绕过 Page Cache 吗？不会。分配缓冲和打开文件是两次独立决策。`O_DIRECT` 本身也不提供同步持久化保证。

## 二、同一份文件发到网卡，数据到底搬了几次？

假定一段数据可一次读完、一次写完。文件走普通缓冲 I/O，发送端无需用户态 TLS、压缩或改写。只数**整段有效载荷的 CPU 拷贝**，不计描述符、包头、对象分配和协议处理。

### 1. 堆缓冲为什么可能多两次？

在 OpenJDK 21 的常见 `FileChannel.read(heapBuf)` 和 `SocketChannel.write(heapBuf)` 路径中，`IOUtil` 会借用临时直接缓冲。

| 步骤 | 数据从哪里到哪里 | 为什么要搬 |
| --- | --- | --- |
| ① | Page Cache → 临时直接缓冲 | 系统调用把文件内容读到用户空间 |
| ② | 临时直接缓冲 → 堆内 byte[] | 把结果交给调用方传入的堆缓冲 |
| ③ | 堆内 byte[] → 临时直接缓冲 | 交给原生写入路径 |
| ④ | 临时直接缓冲 → 内核发送缓冲 | 普通 socket 写入 |

可移动对象不适合直接长期暴露地址。这里采用临时缓冲是 JDK 的实现选择，不能推导出操作系统永远不能访问堆地址，也不能把 4 次套给所有 Java 流、JNI 或所有 JVM。复用 byte[] 可以减少分配，这条路径里的 ②③ 仍在。

### 2. 换掉缓冲或传输方式，会少哪一步？

| 路径 | 读文件阶段 | 网络发送阶段 | 典型 CPU 负载拷贝 |
| --- | --- | --- | ---: |
| 堆 ByteBuffer | Page Cache → 临时直接缓冲 → 堆 | 堆 → 临时直接缓冲 → 发送缓冲 | 4 |
| 直接 ByteBuffer | Page Cache → 直接缓冲 | 直接缓冲 → 发送缓冲 | 2 |
| 文件 mmap + 普通 write | 用户地址映射文件缓存页 | 映射页 → 发送缓冲 | 1 |
| sendfile 支持页引用转发 | 内核取得文件页 | 发送路径引用页片段，网卡读取 | 理想为 0 |

- **直接缓冲**省掉 ②③。用户空间依然存放一份数据，普通读还可能在 Page Cache 中留一份。
- **文件映射**省掉独立的读入副本。进程有自己的页表，页表项可以指向同一文件缓存物理页。普通 socket 写仍可能复制出一份发送数据。
- **sendfile** 在支持页引用及分散聚集 DMA 的链路上，可让内核用页引用、偏移和长度组织发送。回退或协议栈限制可能引入复制。CPU 仍要提交 I/O、处理协议和维护元数据。

### 3. 别把复制、系统调用和线程切换混在一起

| 面试问题 | 准确回答 |
| --- | --- |
| 零拷贝是不是数据不动？ | 冷文件可能需要存储设备 DMA 读入，网卡还要读取待发数据。热文件可省去磁盘读取。DMA 次数也受分段和硬件影响。 |
| read + write 一共切几次？ | 简化为两次系统调用，通常有 4 次用户态与内核态边界穿越。每次调用都可能仍由同一线程执行。 |
| sendfile 呢？ | 一次成功传完的系统调用通常跨越边界 2 次。短传、重试和 Java 回退路径会改变总数。 |
| mmap 固定切 4 次吗？ | 建立和解除映射可跨多次访问摊销，另有缺页和 write，不能固定计数。 |
| 什么时候才叫线程上下文切换？ | 调度器让另一个线程运行。例如等磁盘时当前线程被挂起。单纯进入内核并不意味着换了线程。 |

源码 · [IOUtil 写入](https://github.com/openjdk/jdk21u/blob/master/src/java.base/share/classes/sun/nio/ch/IOUtil.java#L80-L112) · [IOUtil 读取](https://github.com/openjdk/jdk21u/blob/master/src/java.base/share/classes/sun/nio/ch/IOUtil.java#L285-L317) · [Linux sendfile](https://man7.org/linux/man-pages/man2/sendfile.2.html) · [Linux O_DIRECT](https://man7.org/linux/man-pages/man2/open.2.html)

## 三、如果要解析、计算、转 String，怎么选？

### 案例 A：扫描 1 GiB 日志，只有约 1% 的记录要保留

如果记录等长，命中的原始内容约 10 MiB。扫描仍然需要检查约 1 GiB 数据，但可以只把约 10 MiB 命中内容送去解码，实际对象占用还取决于字符编码和对象结构。

1. 用一个可复用的缓冲分块读，或对合适的文件建立只读映射。
2. 先按字节定位换行和目标字段。在编码、转义规则允许时，直接比较 ASCII 标志或解析数字。
3. 只把命中字段解码成 String、构造 POJO。分块时保留跨块的半行和不完整字符，必要时使用增量 CharsetDecoder。

```java
// 独立示例：按绝对偏移读包头，假设完整包头已到达、采用大端序
ByteBuffer buf = input.order(ByteOrder.BIG_ENDIAN);
int start = buf.position();
if (buf.remaining() >= 8) {
    int magic = buf.getInt(start);
    int length = buf.getInt(start + 4);
    if (length < 0 || length > MAX_BODY) throw new IllegalArgumentException();
    // 再判断正文是否收齐。至此无需把整包复制到 byte[] 或转 String。
}
```

`getInt(index)` 不推进 position。`slice()` 和 `duplicate()` 可以共享底层字节，但会创建视图对象。小切片长期存活可能拖住整个大缓冲，池化缓冲还要遵守所有权和释放约定。**少拷贝不等于零分配。**

### 案例 B：最终要把全文变成 String

普通 String 需要自己可用的字符表示。UTF-8 解码可能包含转换和额外分配，无法统一规定为“一次复制”。如果先把整个直接缓冲拷到 byte[]，再把所有字节解码，之前省下的成本可能又回来了。小文件全文读取先用 `Files.readString` 建立基线。

**和 SSE 优化的联系**　先生成完整 JSON String，再转成 UTF-8，即使网络分批发送，完整字符串也已经分配。直接让序列化器写 UTF-8 输出流可以降低大对象峰值。还要看框架是否再次缓冲、慢客户端是否造成待发数据堆积。这个收益来自取消中间表示，不能归功于 sendfile。

## 四、mmap 既然少一次复制，为什么有时还更慢？

`map()` 先建立虚拟地址区间，映射 10 GiB 文件不等于立即占用 10 GiB 物理内存。第一次访问一个位置时，CPU 要先完成地址翻译。

| 当前状态 | 接下来发生什么 | 是否需要文件读取 I/O |
| --- | --- | --- |
| TLB 命中、权限有效 | 直接得到物理地址，再访问缓存或内存 | 不需要 |
| TLB 未命中，页表项有效 | 典型 x86 上硬件遍历页表并填入 TLB | 不需要，也未必陷入内核 |
| 页表未建立，文件页已在内存 | 通常是次缺页，内核建立映射 | 通常不需要 |
| 文件页缺失且需要存储读取 | 可能发生主缺页并等待 I/O | 需要，可能伴随调度 |

**两个缓存不要混。** TLB 缓存地址翻译，CPU Cache 缓存数据，Page Cache 缓存文件内容。文件页很热，也可能因为进程刚建立映射而发生次缺页。常见 x86 Cache Line 为 64 B，普通页常见 4 KiB，一页可含 64 条这样的缓存行。

- **一次性顺序扫描**可以先试复用较大块的 read。比如 1 GiB 以 256 KiB 为一块，读满时约 4096 次数据读取。按 4 KiB 页计算有 262144 页，但预读和批量建映射会改变缺页次数，不能直接说会缺页 262144 次。
- **长期高频随机访问**若热点驻留、映射复用，很多读取只需内存访问。内存压力、工作集变化和回收仍可能带来缺页。
- **预热**可以用 `MappedByteBuffer.load()` 或按需访问，把部分开销提前。它无法保证页永久驻留。`mlock` 有权限和资源限制，解除映射可能涉及跨核 TLB 失效。大页覆盖范围更大，不能据此推导性能或缺页数提升 512 倍。

资料 · [Linux mmap](https://man7.org/linux/man-pages/man2/mmap.2.html) · [缺页与调度统计](https://man7.org/linux/man-pages/man2/getrusage.2.html) · [MappedByteBuffer](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/MappedByteBuffer.html)

## 五、直接内存能散着读吗？数据库为什么还要自己管缓存？

**能。** 先分清散的是文件位置、应用缓冲区，还是底层物理页。

| 想实现的操作 | 做法 | 限制 |
| --- | --- | --- |
| 读文件第 7 页，再读第 100 页 | `channel.read(buf, offset)` 指定文件偏移 | 分别指定地址，处理实际读到的长度 |
| 把顺序到达的包头和包体分开放 | `read(ByteBuffer[])` 分散读 | 一次读取可能只填了半个包头 |
| 发送分开的头和正文，避免先拼大数组 | `write(ByteBuffer[])` 聚集写 | 按各缓冲的 position 续写，不保证一次写完 |
| 一个大块拆成小块反复使用 | 内存池或切片 | 虚拟地址连续也不要求物理页连续 |

`readv` 解决“同一段顺序数据放进哪些缓冲”。读两个任意、不连续的文件偏移是另一个问题。[Linux readv / writev](https://man7.org/linux/man-pages/man2/readv.2.html)

### 用 3 个缓存槽理解两层映射

假设数据库已有三个槽，分别放文件页 A、B、C。现在要读 D，策略决定淘汰 B。若 B 是脏页，还要满足日志和刷盘约束才能复用。

- **应用层**把 D 读入原来放 B 的槽 1，更新“文件 ID、页号 → 槽号”的索引。槽 1 的虚拟地址可以保持不变，里面的数据换了。
- **操作系统层**仍负责该虚拟地址到物理页的映射。固定槽位不能保证无缺页、无换出、无 TLB 未命中。
- **文件映射**让应用按文件偏移访问，由 OS 管理文件页驻留。应用可给出预读等提示，但通常不能像自建池那样逐页指定牺牲谁。

自建 Buffer Pool 的价值在于控制淘汰、预读、脏页调度和恢复顺序。只有满足文件系统条件时，才进一步考虑 `O_DIRECT` 减少双重缓存。数据库的 WAL 仍要自己保证日志先于相关数据页持久化。

## 六、谁回收？进程崩溃后还在吗？

| 资源 | 容量与回收 | 进程退出后 |
| --- | --- | --- |
| Java 堆 | 主要看 `-Xmx`。G1 等 GC 管理对象，byte[] 内容无需逐字节当引用扫描 | 未持久化的业务状态丢失 |
| 普通直接缓冲 | OpenJDK 的 allocateDirect 通常受 `MaxDirectMemorySize` 限制，不能用它代表全部堆外内存 | OS 回收进程资源，不承诺物理内存立即清零 |
| 普通文件映射 | OpenJDK 21 的该映射路径单独统计，传统单次容量上限 `Integer.MAX_VALUE` 字节。受地址空间、映射数和内存压力约束 | 文件仍可存在。共享写入、私有写入和落盘是三件事 |
| transferTo | 维护源文件、通道和传输进度，回退路径仍可能分配缓冲 | 不能从本地返回值推断对端业务已处理 |

**堆很空，为什么 direct 仍会 OOM？** 堆内只需一个小对象就能引用很大的堆外空间。对象仍可达、池保留过多或 Cleaner 处理跟不上，都可能耗尽额度。清理并不要求发生 Full GC。OpenJDK 21 的 `Bits.reserveMemory` 在分配压力下可能请求 GC。禁止显式 GC 会影响这条路径，但不能据此直接判定泄漏。

**关闭文件，为什么还可能删不掉？** 传统映射的生命周期独立于 FileChannel。关闭通道不会立刻解除映射，Windows 等环境可能仍限制删除。JDK 22+ 可用支持该重载的 FileChannel 和可关闭的 Arena 管理生命周期，也能用 long 偏移访问大映射。

```java
// JDK 22+，假定 ch 已打开，文件非空，且访问期间文件大小稳定
try (Arena arena = Arena.ofConfined()) {
    MemorySegment data = ch.map(FileChannel.MapMode.READ_ONLY, 0, ch.size(), arena);
    byte first = data.get(ValueLayout.JAVA_BYTE, 0L);
} // 关闭 arena 后解除这段映射，不能再访问 data
```

**写进内存就算保存了吗？**

- `READ_ONLY` 不允许写。`PRIVATE` 修改走写时复制，不会写回原文件。`READ_WRITE` 可修改文件对应的缓存页，进程退出后 OS 仍可能继续回写。
- 对本地共享可写映射，在要求持久化的边界调用 `MappedByteBuffer.force()` 并处理失败。多条记录的一致性、崩溃恢复仍需协议。不要把 Java 写入返回、OS 收到数据、设备完成写入混成一次确认。
- 映射期间不要随意截断文件。Linux 原生访问越界页可能触发 SIGBUS。Java 对失效映射只约定可能在访问当时或稍后抛出未指定异常，不能断言 JVM 必崩，也不能只准备捕获 IOException。

源码与规范 · [Bits](https://github.com/openjdk/jdk21u/blob/master/src/java.base/share/classes/java/nio/Bits.java#L109-L170) · [直接缓冲清理](https://github.com/openjdk/jdk21u/blob/master/src/java.base/share/classes/java/nio/Direct-X-Buffer.java.template#L107-L138) · [JDK 22 文件映射](https://docs.oracle.com/en/java/javase/22/docs/api/java.base/java/nio/channels/FileChannel.html#map(java.nio.channels.FileChannel.MapMode,long,long,java.lang.foreign.Arena))

## 七、为什么 transferTo 也得写循环？

`transferTo(position, count, target)` 只返回本次实际传输的字节数，可能少于请求量，甚至返回 0。它不推进源 FileChannel 的当前位置。Linux 的单次 sendfile 最多传输 `0x7ffff000` 字节，Java 层也可能分段或换用其他实现。

```java
// 非阻塞 SocketChannel。pos、end 为每个连接保存的状态，end 为排他上界。
// 每轮设置发送预算，避免一个大文件长时间占用 EventLoop。
long budget = 1L << 20;
while (pos < end && budget > 0) {
    long n = file.transferTo(pos, Math.min(end - pos, budget), socket);
    if (n == 0) {
        if (file.size() < end) throw new EOFException("源文件已截短");
        // 暂停本轮。若是发送背压，关注 OP_WRITE 后续传。
        // 连续无进展时检查通道、超时或换用缓冲传输。
        break;
    }
    pos += n;
    budget -= n;
}
// pos == end 时完成并取消写兴趣。仅预算用尽时安排下一轮。
```

这是控制流示意，省略了注册事件、超时和异常关闭。socket 可写也不保证冷文件读取不会阻塞。实际部署还要注意以下边界。

- **调用路径**　OpenJDK 21 可以尝试内核直传，也可能走映射或普通缓冲回退。应用层 TLS、动态压缩、改写正文时，通常需要让数据进入对应处理链。内核 TLS 需要单独核对环境支持。
- **文件一致性**　使用零拷贝发送时要保证相关源区间在接收端消费前保持不变。常用做法是发送不可变文件版本，更新时切换到新文件。
- **缓存压力**　超大冷文件流可能挤占其他热点页。先测目标负载，再评估缓存提示或专用 I/O 路径。

源码 · [Java FileChannel.transferTo](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/channels/FileChannel.html#transferTo(long,long,java.nio.channels.WritableByteChannel)) · [JDK 回退顺序](https://github.com/openjdk/jdk21u/blob/master/src/java.base/share/classes/sun/nio/ch/FileChannelImpl.java#L744-L786) · [Linux 原生实现](https://github.com/openjdk/jdk21u/blob/master/src/java.base/linux/native/libnio/ch/FileDispatcherImpl.c#L87-L121)

## 八、面试怎么选，线上怎么验证？

| 业务目标 | 优先试什么 | 主要看什么 |
| --- | --- | --- |
| 小文件全量转对象 | 普通堆读取 | 解码、分配量、代码复杂度 |
| 大文件一次顺序扫描 | 复用缓冲分块读，比较堆和直接缓冲 | 吞吐、CPU、申请和回收成本 |
| 反复按偏移查热点索引 | 只读 mmap，复用映射 | 冷启动、主次缺页、p99 |
| 高频小块追加 | 批量 write 和映射追加做同条件对照 | 相同刷盘策略下的吞吐和尾延迟 |
| 必须掌控缓存和刷盘顺序 | 自建缓存池，评估直接 I/O | 命中率、写放大、恢复正确性 |
| 网络收包和协议解析 | 复用或池化的直接缓冲 | 堆外占用、归还和背压 |
| 静态文件原样发送 | transferTo | 是否走直传、短写、慢客户端、TLS |

**最小验证方案**　同一文件、同一处理结果，冷读和热读分开。先预热 JVM，再交替运行两种方案。记录吞吐、p99、CPU、分配率与 GC。Linux 可用 `strace -f -c` 单独确认系统调用，用 `perf stat` 看缺页和上下文切换。跟踪工具本身会扰动计时，诊断和正式测速分开做。

内存排查看堆、[BufferPoolMXBean](https://docs.oracle.com/en/java/javase/21/docs/api/java.management/java/lang/management/BufferPoolMXBean.html) 的 direct / mapped、进程 RSS 和文件页驻留。映射容量不等于驻留量，不能直接把几个数字相加当成真实物理占用。

> **30 秒复述**　我先看业务是否需要碰字节。原样发文件先考虑 transferTo，需要解析就选可复用缓冲或文件映射。直接缓冲主要省 JDK 的堆内外中转，文件映射可以省去把文件页复制进独立用户缓冲的步骤，sendfile 在条件合适时还能省去发送侧负载复制。最后看冷、热工作集、访问模式和持久化要求，用实测决定。
