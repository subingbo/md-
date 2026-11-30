# SSE 大数据流式内存优化：从源码到底层与 JMC 实战全问答复习笔记

> **用途**：汇总我们在复盘讨论中一步步推演打通的 **13 个核心追问**，涵盖 **Spring MVC 分发 → Jackson 序列化 → JDK 21 字符串与编码底层 → JVM/G1 指标辨析 → JMC 界面实战看图**，可直接作为面试前终极复习手册。

---

## 一、 全局链路与工程背景

### Q1：这次优化到底改了什么？整条链路从数据库到浏览器是怎么走的？
- **三个“没变”**：`SseEmitter` 没换、业务 `VO`（及里面的原始 `geoJson` 字符串）没删、JSON 序列化和网络 `UTF-8` 编码照常进行（新旧方案最终发到网线上的 `74.35 MiB` UTF-8 字节流 **100% 一模一样**）。
- **唯一改动**：把传给 `SseEmitter.event().name(name).data(?, APPLICATION_JSON)` 的参数，从提前 `writeValueAsString(payload)` 生成的 **`String`**，改成了直接传 **`payload`（业务 VO 对象）**。

```mermaid
flowchart TD
    A["阶段 A：读库（新旧完全相同，约 109 MiB）<br/>KingbaseES ST_AsGeoJSON -> KBStream 读字节 -> decode 成 char[] -> 压缩成 Latin-1 String geoJson -> 装入 VO"] --> B{"阶段 B：调用 emitter.send(event().data(?, APPLICATION_JSON))"}
    B -->|"旧写法：先 writeValueAsString 转 String"| Old1["Jackson 内部拼完整 String：<br/>TextBuffer(char[]) -> StringBuilder(Latin-1) -> inflate(UTF-16) -> toString 拷贝"]
    Old1 --> Old2["Spring 命中 StringHttpMessageConverter：<br/>String.getBytes(UTF_8) 先按 3 倍预开数组再 copyOf 截短"]
    B -->|"新写法：直接传 VO 对象"| New1["Spring 命中 MappingJackson2HttpMessageConverter：<br/>UTF8JsonGenerator 用约 8 KB 缓冲边序列化边刷入响应流"]
    Old2 --> C["阶段 C：网络与渲染（新旧完全相同）<br/>Servlet OutputStream -> Tomcat OutputBuffer -> Socket -> 浏览器按 UTF-8 解码渲染"]
    New1 --> C
```

---

### Q2：面试官问“当初为什么要多此一举先转成完整 `String`？”怎么回答不显得蠢？
1. **常规文本习惯与自定义 `ObjectMapper`**：SSE 标准规范定义 `data:` 后面是文本行，且工程里常通过显式调用项目定制的 `ObjectMapper.writeValueAsString()` 来确保日期格式、`null` 处理等序列化配置生效，很少有人意识到传 `String` 进 `SseEmitter` 后会被 `StringHttpMessageConverter` 截胡二次转码。
2. **数据量演进导致“量变引起质变”**：早期小范围框选只有几十～几百 KB，临时数组在年轻代 TLAB 内分配并毫秒级回收，监控毫无感知；直到业务演进到大范围详规空间评估（单次响应约 `78 MB` / `74.35 MiB`），大数组直接越过 G1 的 `512 KiB` 巨型对象门槛，才把这条链路的 10 倍内存放大引爆出来。

---

## 二、 Spring MVC 消息转换器（`HttpMessageConverter`）机制

### Q3：`.data(参数, APPLICATION_JSON)` 传入不同参数到底在匹配什么？
Spring MVC 内部维护了一排按顺序站队的 **`HttpMessageConverter`（消息转换器）**，发送数据时会依次调用 `converter.canWrite(Java类型, MediaType)` 询问谁能处理：
1. **排在前面的 1 号工：`StringHttpMessageConverter`**
   - **它根本不懂 JSON**，它的匹配规则是：**只要参数类型是 `String.class`，任何 `MediaType`（包括 `APPLICATION_JSON`）都直接抢单截胡**！
   - 它的写出方式是调 `StreamUtils.copy` → `String.getBytes(UTF-8)`，把前面已经拼好的巨型 JSON `String` 整包再转一次 `byte[]`。
2. **排在后面的 2 号工：`MappingJackson2HttpMessageConverter`（父类 `AbstractJackson2HttpMessageConverter`）**
   - 当你传自定义业务对象 `BoxStreamLayerEventVO` 时，1 号工发现不是 `String` 自动跳过，顺位交给 2 号工。
   - 父类 `AbstractJackson2HttpMessageConverter.writeInternal` 直接在 HTTP `OutputStream` 上创建 Jackson 的 **`UTF8JsonGenerator`**，用复用的 `~8 KB` 小数组边遍历字段边写出 UTF-8 字节。

---

### Q4：为什么不把 `StringHttpMessageConverter` 直接废除？新写法里它还有生效吗？
1. **为什么不能废除（为什么需要多种转换器）**：
   - Web 接口返回值五花八门（策略模式分工）：很多接口（如健康检查、微信支付回调要求原样返回纯文本 `"SUCCESS"`）若废除 `String` 转换器交给 Jackson，会被硬套双引号变成 `"\"SUCCESS\""` 导致报错；而图片/文件二进制流则完全不能做字符编码。
   - 就算把 `StringHttpMessageConverter` 改成流式写出，旧写法前面调 `writeValueAsString` 造大 `String` 本身也已经白花了近 `500 MiB`。
2. **新写法里它依然在按“碎片”分别生效**：
   `SseEmitter.event().name("layer").data(payload, APPLICATION_JSON)` 内部会把单次事件拆成 **3 个独立碎片** 循环写出，每块各自匹配转换器：
   - 第 1 块 `"event:layer\ndata:"`（`String`）→ 走 `StringHttpMessageConverter`（十几字节）；
   - 第 2 块 `payload`（`VO` 对象）→ **单独切到 `MappingJackson2HttpMessageConverter` 流式写出**（几十 MiB 主体数据零整包拷贝）；
   - 第 3 块 `"\n\n"`（`String`）→ 走 `StringHttpMessageConverter`（2 字节）。

---

## 三、 字符编码与 JDK 21 / Jackson 源码算术账本

### Q5：什么是 `Latin-1` 字符和 `非 Latin-1` 字符？
- **`Latin-1` 字符（编号 `0 ~ 255`）**：英文键盘能敲出的字母、数字、英文标点（`{ } [ ] : , " .`）及少量西欧字符，共 256 个，刚好 **1 字节** 装下。
- **`非 Latin-1` 字符（编号 `> 255`）**：**所有汉字、中文标点、日韩文、Emoji 表情**，1 个字节根本装不下。

---

### Q6：为什么同一个汉字在 Java `String` 里占 2 字节，发到网上却变 3 字节？程序和浏览器怎么认出汉字？
**Java 内存层** 与 **网络传输层** 是两套完全独立的编码规则：
1. **Java `String` 内部（含中文时用 `UTF-16` → 2 字节）**：
   常用汉字（如 `'公'`，编号 `20844`，共 16 个二进制位）直接原样存进 2 个字节（16 位），因为全员定长 2 字节，不需要加暗号位。
2. **网络传输（通用 `UTF-8` → 英文 1 字节，汉字 3 字节）**：
   - 网络本身只传 `0/1`，不认字。**发送端**按字符在 Unicode 表里的整数编号比大小：`≤ 127`（英文数字）编成 **1 字节**（`0xxxxxxx`）；落在 `2048 ~ 65535`（所有常用汉字都在此区间）一律编成 **3 字节**（`1110xxxx 10xxxxxx 10xxxxxx`）。
   - 因为拆出的 3 个字节开头总共扣掉了 **8 位放“接头暗号”**（`1110` + `10` + `10`），`16 位汉字编号 + 8 位暗号 = 24 位 = 3 字节`。
   - **接收端（浏览器）** 只需数首字节最前面有几个连续的 `1`（`0` 开头读 1 字节，`1110` 开头连读 3 字节拼回汉字），就能准确还原。因 GeoJSON 里 99% 是英文数字坐标，网上用 `UTF-8` 比 `UTF-16` 省近一半流量。

---

### Q7：哪怕数字 `'1'` 只要 1 字节，混入汉字后真的每个数字都要强行补 `0` 占 2 字节吗？为什么新写法不怕找不到字符位置？
1. **是的（“陪葬补 `0`”）**：
   在 Java 21 的 `String` / `StringBuilder` 中，一旦混入哪怕 1 个非 Latin-1 字符（如汉字），触发 `inflate()` 后，整串几千万个英文坐标数字每个都会补一个 `0x00` 空字节强行凑满 **2 字节**。这是为了保证 `String` 这本“放在内存里随时备查的字典”在调用 `str.charAt(i)` 随机取第 N 个字时，能直接读 `value[i * 2]` 实现 **`O(1)` 一步到位**。
2. **为什么新写法不怕找不到位置**：
   新写法 `UTF8JsonGenerator` 对着 `OutputStream` 是**单向流水线广播**，从头到尾顺着吐一遍字节发走就完事，后端和前端都绝不会回头去“随机跳查第 5000 万个字”，因此完全不需要定长补 `0` 对齐，汉字写 3 字节、坐标数字老老实实写 1 字节。

---

### Q8：我的代码没写 `StringBuilder`，那 `792 MiB` 是哪几步源码 `new` 出来的？

你的两行旧代码在框架底层触发了 **6 次大数组分配**（总响应 `77,963,820 bytes ≈ 74.35 MiB`，约 7600 万字符，按 `1 MiB = 1,048,576 bytes` 换算基数约 `72.8 MiB`）：

| 步骤 | 谁调的 → 最底层谁 `new` 的数组（JFR 真实栈帧） | 每字符开销 | JFR 实测分配（占比） |
| :--- | :--- | :--- | :--- |
| **1. 攒字符段** | `writeValueAsString` → `SegmentedStringWriter.write` → `TextBuffer.expand` → **`TextBuffer.carr`**（一段接一段开新 `char[]`，旧段不复制） | `2 B` | **`135.0 MiB` `char[]`** |
| **2. 建单字节缓冲** | `writeValueAsString` → `TextBuffer.contentsAsString` → `StringBuilder.<init>` → **`AbstractStringBuilder.<init>`**（乐观按 Latin-1 开数组） | `1 B` | **`72.8 MiB` `byte[]`** (`10.2%`) |
| **3. 遇非Latin-1膨胀** | `contentsAsString` → `StringBuilder.append` → `inflate` → **`StringUTF16.newBytesFor`**（废掉单字节数组，翻倍重开 UTF-16 数组） | `2 B` | **`145.7 MiB` `byte[]`** (`20.4%`) |
| **4. 拷贝给 String** | `contentsAsString` → `StringBuilder.toString` → `String.<init>` → **`Arrays.copyOfRange`**（`String` 不可变，不能共用数组，再拷贝一份） | `2 B` | **`145.7 MiB` `byte[]`** (`20.4%`) |
| **5. UTF-8 三倍预开** | `emitter.send` → `StringHttpMessageConverter` → `String.getBytes` → **`String.encodeUTF8_UTF16`**（怕全是汉字，按最坏 `字符数 × 3` 预开数组） | `3 B` | **`218.9 MiB` `byte[]`** (`30.7%`) |
| **6. 裁剪实际长度** | `String.getBytes` 编码完成后调 **`Arrays.copyOf`** 截成实际有效 UTF-8 长度 | `≈1 B` | **`74.5 MiB` `byte[]`** (`10.4%`) |
| **旧方案额外合计** | **每发出 1 字节有效数据，中间额外分配约 `11 字节` 巨型数组！** | **`≈11 B`** | **`≈792.6 MiB`** |

> [!TIP]
> **源码生僻词速查**：`<init>` = `new` 构造方法；`SegmentedStringWriter` / `TextBuffer` = Jackson 活页草稿本；`carr` = `char array` 造新纸；`contentsAsString` = 把所有草稿段拼成 `String`（内部偷偷 `new StringBuilder`）；`inflate` = 从 1 字节吹胀成 2 字节。

---

## 四、 JVM 参数、三组内存指标与 MAT / JFR 排障

### Q9：`-XX:` 参数是什么意思？Docker 容器里怎么抓现场证据？
- **JVM 参数三级分类**：`-` 标准参数（`-jar`）；`-X` 扩展参数（`-Xms` 初始堆、`-Xmx` 最大堆、`-Xss` 栈大小）；`-XX:` 高级控制与诊断参数（`+` 开 / `-` 关，如 `-XX:+HeapDumpOnOutOfMemoryError`；`k=v` 赋值，如 `-XX:HeapDumpPath=...`）。
- **容器实操两个绝活**：
  1. **MAT 抓未回收垃圾**：宿主机 `docker top` 找真实 Java PID（避开 `docker inspect` 的 shell PID），用 `jattach` 执行 `GC.heap_dump -all=true`（不跑前置 Full GC），并在 MAT 中勾选 **`Keep unreachable objects` 删旧索引重解析**，才能看到那 `384 MB` 刚用完不可达的临时数组（否则 MAT 默认只展示 `95.3 MB` 存活对象）。
  2. **JDK 21 抓精确大数组分配**：`settings=profile` 默认关闭了 TLAB 外精确事件，必须手动追加 **`+jdk.ObjectAllocationOutsideTLAB#enabled=true`**。

---

### Q10：`795.5 MiB`、`424 MB`、`293.5 MB` 三个数字为什么不一样？
三个指标维度完全不同，切勿混算：
1. **JFR 累计分配差（`905.7 → 110.2 MiB`，差 `795.5 MiB`）**：整次请求从头到尾累计 `new` 出的大数组总流量（新方案剩下的 `~109 MiB` 是两边共有的 Kingbase 读库解码基线）。
2. **Heap Used 峰值差（`679 → 255 MB`，差 `424 MB`）**：监控采样到的堆占用最高水位差。因为容器 G1 Region 为 `1 MiB`，超过 `512 KiB` 的数组属于 **Humongous 巨型对象**，直接进巨型 Region（不走 TLAB）；虽然事件发完数组即变为不可达垃圾（非内存泄漏），且 G1 支持在 Young GC 时通过 Eager Reclaim 回收无引用巨型数组，但在**两次 GC 之间的时间窗口内连续高频分配大数组**，仍会有几百 MB 同时驻留堆中推高峰值。
3. **MAT 快照差（堆读数 `510 → 195 MB`，两类数组差 `293.5 MB`）**：抓拍快照那一瞬间恰好还没被 GC 回收掉的驻留子集。（注：Histogram 中 `String` 行只统计 `24 B` 对象壳的 **Shallow Heap 浅堆**，其底层内容算在 `byte[]` 行里。）

---

## 五、 JMC（JDK Mission Control）界面看图实战

### Q11：JMC 堆栈跟踪里什么时候是“简单罗列”，什么时候才是“真实调用顺序”？
在箭头朝上（`↑`，自底向上 Bottom-up）模式下：
- **每行左边是小分叉图标 `t`（未点开状态）**：各行之间**没有先后调用关系**，只是把全系统所有“直接 `new` 出该对象的方法”并列罗列出来（右侧百分比全部相加 = `100%`）。
- **点进/展开某一行后（左边变成一串连续 `↑`）**：这才是**真实的调用顺序**，**从下往上顺着箭头读**——最底下是 `Thread.run()` 和你的业务方法（如 `BoxStreamSseSupport.send`），最顶上那一行是最终执行 `new` 的 JDK/框架底层方法。
- **为什么需要二三十层调用栈**：因为直接 `new` 数组的往往是 `Arrays.copyOf` 等 JDK 公共方法，只有顺着栈往下追到业务类，才知道该改自己哪一行代码。

---

### Q12：堆栈跟踪里的“淡黄色背景”和“灰色箭头”代表什么？
- **淡黄色背景**：只是 JMC 用来防看串行的**分组/斑马纹交替底色**，不代表报错或性能警告，也**不是“可点击”的意思**；真正可展开/折叠看左侧的 **`>` / `v` 小三角**。
- **灰色箭头**：提示该帧往下存在多条调用来源分支，JMC 在默认分支预览模式下只自动接上了占比最高的那一条。

---

### Q13：右上角 `Samples`、`Allocation Size`、`Sample Weight` 怎么选？为什么 `Sample Weight` 行数反而更多？
1. **三者含义**：
   - **`Samples`**：只数事件发生次数，不论数组大小（易被高频小对象误导）。
   - **`Allocation Size`（精确字节数）**：统计 `ObjectAllocationOutsideTLAB` 的逐笔真实字节数，查大数组对账选它最准。
   - **`Sample Weight`（抽样估算权重）**：统计 `ObjectAllocationSample`（默认每秒最多抽 300 条）。单次抽样会把两次抽样间累积分配的字节数记在刚好触发采样的那个栈帧头上（单条可能“张冠李戴”，但靠大数定律汇总后整体占比依然准确）。
2. **既然有精确的 `Allocation Size`，为什么还需要 `Sample Weight`？为什么它行数更多？**
   - **补盲区 + 保性能**：`OutsideTLAB`（`Allocation Size`）**只看得见 TLAB 外的超大对象**（全服务只有 17 个方法触发），若遇到循环 `new` 1 亿个 32 字节小对象打爆 Young GC，它在 `OutsideTLAB` 里是 **0 行盲区**；而对小对象做逐笔精确记录又会把线上 CPU 和磁盘打爆。
   - **`Sample Weight` 覆盖 TLAB 内外所有大小对象**且开销低于 1%，因此会把日志、Nacos、Redisson 等全服务创建小 `byte[]` 的几百个方法全部抽出来，显示的行数自然比只看超大对象的 17 行多得多。

---

## 六、 考前 30 秒脱稿口述卡

> “我们在城市详规分析的 `SseEmitter` 大框评估接口中，单次请求要分图层流式推送约 **74.4 MiB（78 MB）** 的 GeoJSON 空间结果，早期大框查询堆峰值高达 **679 MB** 甚至触发 OOM。
>
> 我通过 `docker top` 配合 `jattach` 抓取未前置 GC（`-all=true`）的堆快照并在 MAT 开启保留不可达对象，发现堆积了近 400 MB 待回收的 `byte[]` 和 `char[]`；随后在 JDK 21 下手动开启默认关闭的 `jdk.ObjectAllocationOutsideTLAB` 录制 JFR 精确分配栈做对照。
>
> 定位发现：旧代码为显式使用定制 `ObjectMapper`，先调 `writeValueAsString` 生成完整 `String` 再传给 `.data(json, APPLICATION_JSON)`。这不仅让 Jackson 内部经历 `TextBuffer` 缓冲（135 MiB `char[]`）及 `StringBuilder` 遇非 Latin-1 字符从 1 字节膨胀到 2 字节并拷贝（合计约 364 MiB `byte[]`），还因参数类型是 `String` 被排在前面的 `StringHttpMessageConverter` 截胡，调用 `String.getBytes(UTF-8)` 按 3 倍最坏容量预分配再裁剪（合计约 293 MiB `byte[]`）——每发 1 字节有效数据额外分配约 11 字节，单次请求多分配约 **795 MiB** 的 G1 巨型数组，在两次 GC 间叠加推高了堆峰值。
>
> 随后我将代码改为直接把业务 VO 传给 `.data(payload, APPLICATION_JSON)`，让 Spring 命中 Jackson 转换器，由 `UTF8JsonGenerator` 用约 8 KB 缓冲边序列化边写响应流。实测 TLAB 外大数组分配从 **905.7 MiB 降至 110.2 MiB**（仅剩约 109 MiB 的 Kingbase 读库解码固定基线），堆峰值从 **679 MB 降至 255 MB**，网络输出字节完全不变。”
