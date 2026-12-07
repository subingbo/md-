# Spring MVC 消息转换器、Jackson 流式编码与 Java 21 字符串底层深挖笔记

> **定位**：作为《SSE 大数据流式输出与 JVM 内存优化复盘》的底层原理补充篇，系统梳理本轮追问中打通的 7 个核心机制——覆盖 **Spring MVC 转换器路由分工 → `StringHttpMessageConverter` 的设计权衡 → Jackson `UTF8JsonGenerator` 8 KB 流式写出 → 数据库大字符串处理与 JSON 转义 → JDK 21 `String` 编码与 `StringBuilder` 膨胀原理**。

---

## 1. 核心架构分工：为什么不能全删 Spring 转换器、统统交给 Jackson？

日常写 JSON 业务接口，确实应该直接返回 POJO/VO 让 Jackson 转换器流式写出，但 **Spring 绝对不能废除其他消息转换器**：

1. **协议层控制符无法靠改前端协同**：
   - 浏览器原生的网络协议栈（如 `EventSource` 的解析器）按 W3C 标准硬编码解析 SSE 帧格式。
   - `SseEmitter.event().name("layer").data(payload, APPLICATION_JSON)` 发送时，底层会把单次事件拆成 **3 个独立碎片**分别匹配转换器：
     - 第 1 片：`"event:layer\ndata:"`（`String` / `text/plain`）→ 必须由 `StringHttpMessageConverter` 原样写出；
     - 第 2 片：`payload`（VO 对象 / `application/json`）→ 由 `MappingJackson2HttpMessageConverter` 流式写出；
     - 第 3 片：`"\n\n"`（`String` / `text/plain`）→ 必须由 `StringHttpMessageConverter` 原样写出。
   - 若把纯文本控制符硬交给 Jackson，会被套上双引号变成 `"\"event:layer\\ndata:\""`，协议直接解析失败。
2. **第三方回调与非 JSON 响应**：
   - 微信/支付宝回调要求原样返回纯文本 `SUCCESS`（进 Jackson 会变成 `"\"SUCCESS\""` 导致报错重试）；
   - 文件下载、图片等二进制流需走 `ResourceHttpMessageConverter` / `ByteArrayHttpMessageConverter` 直接吐字节，进 Jackson 会被强制 Base64 编码导致体积膨胀 33% 且无法直接渲染。
3. **把已经拼好的 JSON `String` 交给 Jackson 更糟**：
   - 前置 `writeValueAsString()` 已经花掉了约 **499 MiB**（63% 的额外分配），换转换器救不回来；
   - Jackson 收到 `String` 会当成普通字符串值做**二次转义**（外层套引号、内层全加反斜杠），前端得 `JSON.parse()` 两次。

---

## 2. 发送时的匹配逻辑：不是拦截器，是提前绑定的 `for` 循环

`SseEmitter.send()` 通常在 Controller 返回之后由后台线程异步触发，此时 `HandlerInterceptor`（拦截器）早已执行完毕。真正的匹配流程分三步：

1. **绑定转换器**：Controller 返回 `SseEmitter` 时，`ResponseBodyEmitterReturnValueHandler` 开启 Servlet 异步模式挂起连接，把全局注册的 `HttpMessageConverter` 列表和 HTTP 输出流打包成 `HttpMessageConvertingHandler` 绑定到 `SseEmitter` 上。
2. **事件拆片**：每次调用 `emitter.send(...)`，将事件拆成上述 3 个 `DataWithMediaType` 碎片。
3. **顺序匹配写出**：对每个碎片跑一个朴素的 `for` 循环，按注册顺序依次询问 `converter.canWrite(data.getClass(), mediaType)`，**谁先返回 `true` 就立刻写出并 `return`**。

> **旧代码被截胡的原因**：`StringHttpMessageConverter` 排在 Jackson 前面，且只要参数类型是 `String.class`，无论 `MediaType` 是什么都会抢单返回 `true`。提前把 VO 转成 `String` 后，第 2 片被它直接截胡，Jackson 转换器根本没机会出场。

---

## 3. 把开销切干净：读库、转 JSON、UTF-8 编码三段对账

不管新旧方案，数据从数据库到浏览器都必须做 **3 件事**。旧方案的致命问题是把第 2 步和第 3 步硬拆开，并在每步都强行造出一份“整包巨型数组”；新方案把第 2、3 步合并成了 8 KB 小缓冲流水线：

```text
【旧方案：拆成两段，每段硬攒整包大数组】
[1. 读库建 VO] ──> [2. 业务调 writeValueAsString] ──> [3. Spring String转换器] ──> HTTP流
  (约 109 MB)       转 JSON + 拼完整 String             UTF-8 编码 + 拼完整 byte[]
                    代价：约 499 MB 大数组               代价：约 293 MB 大数组

【新方案：2+3 合体，8 KB 小桶边转边编边发】
[1. 读库建 VO] ──> [2+3 合并：Jackson 转换器 (UTF8JsonGenerator)] ──────────────> HTTP流
  (约 109 MB)       边转 JSON、边编 UTF-8、边刷进 HTTP 流
                    代价：仅复用约 8 KB 小数组（大数组分配 ≈ 0 MB）
```

**CPU 开销 vs 堆内存分配开销**：
- **CPU 计算**：遍历 VO、JSON 引号转义、UTF-8 位运算编码一步没省，只是省掉了几百 MB 内存拷贝和 GC 消耗。
- **堆内存分配**：从 `O(N)` 降到 `O(1)`。JFR 实测新方案的 **110.2 MB** 中约 **109 MB** 是读库固定基线，序列化与编码本身的大数组分配几乎归零（总计从 **905.7 MB → 110.2 MB**，堆峰值从 **679 MB → 255 MB**）。

---

## 4. 为什么 `StringHttpMessageConverter` 要开 3 倍数组，而 Jackson 不需要？

### 4.1 3 倍数组的真相：JDK `String.getBytes(UTF-8)` 防止溢出
- Java 的 `byte[]` 一旦 `new` 出来长度定死，不能自动扩容。
- `StringHttpMessageConverter` 本身**不查有没有中文**，只是调用 `str.getBytes(UTF_8)`。
- JDK 进到 `String.encodeUTF8()` 后，只看一眼 `String` 对象自带的 1 字节 `coder` 标签：
  - 若 `coder == LATIN1` 且为纯 ASCII（`0~127`）：与 UTF-8 字节 100% 一致，直接 **1 倍拷贝**；
  - 若 `coder == UTF16`（含中文）：进入 `encodeUTF8_UTF16`。UTF-16 每个 `char` 单元转 UTF-8 最多占 **3 字节**（常用汉字 3 字节；Emoji 占 2 个 `char` 变 4 字节，平均 2 字节同样不超过 3）。JDK 为了避免先扫一遍算长度，第一行直接按最坏上限开 **`字符数 × 3`** 的数组防止溢出（约 **218.9 MiB**）；编完发现 99% 是英文数字没装满，再调 `Arrays.copyOf` 截短拷贝出实际长度（约 **74.5 MiB**）。

### 4.2 为什么 `StringHttpMessageConverter` 不改成 8 KB 流式写？
1. **历史反转**：Spring 早期用 `OutputStreamWriter`（8 KB 缓冲）分块写流，但在高并发短文本压测（如 `"OK"`、`"Hello, World!"`、SSE 控制头）中，每次新建 8 KB 缓冲反而成了分配和 GC 瓶颈，官方专门优化成了直接 `str.getBytes(charset)`。
2. **架构条件不同**：
   - **Jackson（外来第三方包 `com.fasterxml.jackson.*`）**：通过 `BufferRecycler` 池化复用约 8 KB 缓冲，且只写 UTF-8 JSON，能绕开 JDK `CharsetEncoder` 手写位运算原地编码；面对 `OutputStream`，只需保证 8 KB 桶里剩余空位够装单个字符（4 字节），满则刷流归零，从头到尾 `O(1)` 内存。
   - **Spring `StringHttpMessageConverter`**：是轻量级薄封装，需通用支持任意 `Charset`，且普通 HTTP 响应还需计算 `Content-Length`。它本来就是为几十字节到几 KB 的短文本设计的，而非 74 MB 巨型字符串。

---

## 5. 数据库查出超大字符串怎么传？以及什么是 JSON 转义？

### 5.1 超大 `String` 的三种正确传法（核心：避开 `StringHttpMessageConverter`）
1. **已装在 VO 里（如 `LayerVO.geoJson`）**：直接传 VO 给 Spring / `SseEmitter`。Jackson 处理 VO 里的超大 `String` 字段时，会切片拷进小缓冲逐段写出，**不会**调 `getBytes()`。
2. **裸大 `String` 直接返回**：
   - 普通 HTTP 接口：返回 `StreamingResponseBody`，套 **`BufferedWriter` + `OutputStreamWriter`**（必须套 `BufferedWriter`，否则裸调 `OutputStreamWriter.write(大String)` 仍会整串拷贝）按 8 KB 切片刷流。
   - SSE 发原生合法 JSON：包一层轻量包装类 `record RawJson(@JsonValue @JsonRawValue String content) {}`，绕开 `StringHttpMessageConverter` 让 Jackson 原样流式写出。
3. **极致优化（不建 `String`）**：若后端无需修改文本，绕开 `String` 映射，直接用 JDBC `ResultSet.getBinaryStream()` 拿原始 UTF-8 字节流，配合 `StreamingResponseBody` 用 8 KB `byte[]` 透传到 HTTP 输出流，连读库解码的 ~109 MB 也能省掉。

### 5.2 什么是转义？在哪个阶段发生？
- **含义**：JSON 字符串值由双引号 `"` 包裹，如果字符串内容（如 `geoJson` 文本 `{"type":"Point"}`）本身带有 `"`、`\` 或换行，直接拼入会破坏外层 JSON 语法，必须在特殊字符前加 `\` 保护（如 `\"`、`\\`）。
- **发生阶段**：**仅发生在 Jackson 序列化阶段**（旧方案在 `writeValueAsString` 写 `TextBuffer` 时；新方案在 `UTF8JsonGenerator` 写 8 KB 缓冲时）。数据库查询和 `StringHttpMessageConverter` 都不做转义。
- **跳过多余转义**：若字段本身已是合法 JSON，可在 VO 字段加 `@JsonRawValue` 直接输出嵌套 JSON 对象，省掉转义体积、CPU 和前端第二次 `JSON.parse()`（需前端同步适配）。

---

## 6. Java 21 `String` 与 `StringBuilder` 底层揭秘

### 6.1 归属澄清：检查中文、膨胀 UTF-16 全是 JDK 干的
JFR 调用栈中，`TextBuffer.contentsAsString()` 只是 Jackson 调用了标准库的 `StringBuilder.append()` 和 `toString()`。真正执行“检查字符 > 255 → 触发 `inflate()` → 开 145.7 MiB UTF-16 数组 → `toString()` 再拷贝 145.7 MiB”的，全是 **`java.lang`（JDK 底层）**。

### 6.2 为什么 Java 不像 Go / Rust 那样“一路 UTF-8”？
- **网络锁死 UTF-8**：省流量（英文 1 字节，GeoJSON 比 UTF-16 省近一半带宽）、无大小端字节序问题、W3C SSE 与 RFC 8259 JSON 协议强制要求。
- **Java 内存锁死定长（Latin-1 / UTF-16）**：1995 年定下的 `charAt(i)`、`length()` 契约要求 **`O(1)` 随机下标访问**。UTF-8 是变长编码，随机取第 N 个字会退化成 `O(N)` 扫描；Go/Rust 没有历史包袱，选择原生 UTF-8 并放弃了按字符下标 `O(1)` 随机访问。

### 6.3 Compact Strings 如何同时做到“纯英文省一半内存”+“`O(1)` 随机访问”？
Java 9 起引入 Compact Strings，规则是：**允许不同字符串宽度不同，但同一个字符串内部绝对定长、绝不混搭**。
- `String` 内部用 `byte[] value` + 1 字节 `coder` 标志位（`LATIN1 = 0`，`UTF16 = 1`）。
- **为什么必须加 `coder` 标志位**：
  1. 只看裸字节在数学上无法区分编码（例如 `[0x2D, 0x4E]` 按 Latin-1 是 `"-N"`，按 UTF-16 小端序是 `'中'`）；
  2. 看一眼 1 字节 `coder` 就能用 `value[index]` 或 `value[index * 2]` 实现 `O(1)` 访问，且 `length()` 只需 `value.length >> coder`；
  3. 64 位 JVM 对象按 8 字节对齐，`String` 原先 20 字节本来就要补 4 字节空洞凑满 24 字节，塞进 1 字节 `coder` **零额外堆内存开销**。

### 6.4 动态字符串（`StringBuilder`）先英文后加中文会发生什么？
会触发 **`inflate()` 膨胀**：
1. 起步默认 `coder = LATIN1`，按 1 字节/字符开 `byte[]`（JFR 中为 **72.8 MiB**）。
2. 一旦追加到第一个中文字符（`> 255`），JDK 立刻按 2 倍容量 `new` 出新 `byte[]`（**145.7 MiB**），把前面所有英文字符逐个补 `0x00` 拷进新数组，翻转 `coder = UTF16`，旧数组直接废弃成垃圾。
3. 最终 `toString()` 因 `String` 不可变，再拷贝出 **145.7 MiB** 给新 `String` 对象，并永久贴上 `UTF16` 标签——随后流向 `StringHttpMessageConverter` 时，精准引爆了 `getBytes(UTF-8)` 的 **3 倍预分配**。