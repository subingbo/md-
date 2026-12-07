# SSE 与 JVM 字符串底层：我的思考与破惑路径笔记

> **怎么看这份笔记**：这不是一本冷冰冰的教科书，而是**完全按我当时一步步追问、卡壳、反驳、最后恍然大悟的真实顺序**整理出来的。以后忘了或者卡壳时，顺着“我的第一直觉 → 到底卡在哪 → 破局点”看一遍，就能立刻把整条链路接上。

---

## 第一关：为什么要留着 Spring 那个“低效”的字符串转换器？

### 我的第一直觉 / 疑问
> “很奇怪啊，既然 `StringHttpMessageConverter` 内部这么低效，那我干脆全删了，全部都用 Jackson 消息转换器不就好了？大不了格式不对让前端再转一下。”

### 破局点：协议层不由前端业务代码说了算
1. **浏览器原生协议栈不听前端的话**：SSE 的 `event:layer\ndata:` 和末尾 `\n\n` 是 W3C 协议控制符，由浏览器底层解析器硬编码识别。`SseEmitter` 发一次事件其实是**拆成 3 个碎片**分别找转换器：
   * `"event:layer\ndata:"`（`String`）→ 必须靠 `StringHttpMessageConverter` 原样吐纯文本；
   * `payload`（VO 对象）→ 交给 Jackson 流式写 JSON；
   * `"\n\n"`（`String`）→ 必须靠 `StringHttpMessageConverter` 原样吐换行。
   * 如果全塞给 Jackson，控制符会被套上双引号变成 `"\"event:layer\\ndata:\""`，SSE 直接瘫痪。
2. **第三方回调与二进制流**：微信回调要原样返回纯文本 `SUCCESS`（加引号就报错），图片/文件要原样吐字节（进 Jackson 会被 Base64 膨胀 33%）。

---

## 第二关：发数据时到底是谁在选转换器？是拦截器吗？

### 我的疑问
> “协议字段确实不能靠改前端。那发数据的时候是什么逻辑？是 Spring 自己做了拦截器去匹配转换器吗？”

### 破局点：不是拦截器，是提前绑在 `SseEmitter` 上的 `for` 循环
* **为什么不是拦截器**：`HandlerInterceptor` 只卡在 Controller 执行前后；而 `emitter.send()` 是 Controller 早就 `return` 之后，由后台线程异步调用的。
* **真实逻辑**：Controller 返回 `SseEmitter` 时，Spring 的 `ResponseBodyEmitterReturnValueHandler` 会把全局注册好的 `HttpMessageConverter` 列表**提前绑定**到 `SseEmitter` 身上。
* 每次 `send()` 拆出 3 个碎片后，就跑一个朴素的 `for` 循环，按顺序问 `converter.canWrite(类型, MediaType)`，**谁排在前面且先返回 `true`，谁就立刻抢单写流并 `return`**。
* 旧代码传了 `String`，排在前面的 `StringHttpMessageConverter` 一看是 `String.class` 直接截胡，后面的 Jackson 根本没机会出场。

---

## 第三关：有点乱，到底谁在造垃圾？谁该背“低效”的锅？

### 我最卡壳的地方
> “`StringHttpMessageConverter` 中间创建这么多多余的字符串，为什么还不算低效？先把转换器编码、转成 JSON 这些开销分开来，现在有点乱，感觉有地方没接上。”

### 破局点：我之前把两口锅混在了一起！
把 JFR 实测多出来的 **约 792.6 MiB** 彻底切开，看清到底是谁干的：

| 阶段 | 干了什么事 | 旧方案（拆成两段，硬攒整包） | 新方案（两段合体，8 KB 流水线） |
| :--- | :--- | :--- | :--- |
| **1. 读库建 VO** | 查库解码装进 VO | **约 109 MB**（固定基线） | **约 109 MB**（完全不变） |
| **2. 转成 JSON** | 遍历 VO、加引号转义 | **自己调 `writeValueAsString()` 干的**<br>为了拼完整 `String`，烧掉 **约 499 MB（占 63%）** | **交给 Jackson 转换器**<br>和下面第 3 步合体 |
| **3. UTF-8 编码写流** | 字符变字节发上网 | **`StringHttpMessageConverter` 干的**<br>调 `getBytes(UTF-8)` 烧掉 **约 293 MB（占 37%）** | **同一个 `UTF8JsonGenerator`**<br>复用约 **8 KB** 小数组，大数组分配 **≈ 0 MB** |

**瞬间理顺的两个认知**：
1. **“造一堆多余字符串”的锅（63%）不在 `StringHttpMessageConverter`，而在旧代码提前调的 `writeValueAsString()`**。
2. **CPU 开销 vs 内存分配开销**：新方案不是“内存开销小了一点”，而是 **CPU 序列化/编码照常做，但堆内存大数组分配直接从 `O(N)`（795 MB）降到了 `O(1)`（≈ 0 MB）**。

---

## 第四关：核心死结——为什么 `StringHttpMessageConverter` 非要开 3 倍数组，而 Jackson 不需要？

### 我最疑惑的地方
> “主要是没搞懂为什么 `StringHttpMessageConverter` 一定要搞 3 倍的数组，而 Jackson 不需要？为什么它不学 `UTF8JsonGenerator` 用 8 KB 流式写，或者直接接受流呢？”

### 破局点：一个是“必须交整包数组”，一个是“对着水管倒水”
1. **为什么非要开 3 倍数组（防溢出）**：
   * `StringHttpMessageConverter` 底层调的是 JDK 的 `String.getBytes(UTF-8)`，它的契约是**必须一次性返回一个完整 `byte[]`**。
   * Java 数组 `new` 出来长度就定死了，不能自动扩容。UTF-16 里每个 `char` 转 UTF-8 **最多占 3 字节**（常用汉字 3 字节）。JDK 不想先白扫一遍数汉字，就按最坏情况“全员汉字”直接开 **`字符数 × 3`** 的数组兜底防止溢出（218.9 MiB），编完发现 99% 是英文没装满，再 `Arrays.copyOf` 截短（74.5 MiB）。
2. **为什么 Jackson 不需要开 3 倍**：
   * Jackson 拿到的是 HTTP 的 **`OutputStream`（一根水管）**，不需要交整包数组。
   * 它拿一个复用的 **8 KB 小水桶**，只要桶里剩的空位够装最坏单个字符（4 字节）就行，满了就倒进水管、下标归零继续用，永远不需要猜总长度。
3. **为什么 `StringHttpMessageConverter` 不改用 8 KB 流式写（历史反转）**：
   * Spring **早期真用过** `OutputStreamWriter`（8 KB 缓冲）流式写！但后来在压测中发现，它 99% 处理的都是 `"OK"`、`SSE 控制头` 这种十几字节的短文本，每次新建 8 KB 缓冲反而成了高并发 GC 瓶颈，官方专门改成了直接 `getBytes()`。
   * 它天生就是给**短文本**设计的；接受“流”的活，Spring 早就分给了 `ResourceHttpMessageConverter` 和 `StreamingResponseBody`。

---

## 第五关：实战延伸——数据库查出来就是一个大 `String` 怎么传？什么是“转义”？

### 我的疑问
> “如果我从数据库里面查到的就是一个大的字符串，我怎么传给前端？还有老提到的‘转义’到底是什么意思，什么阶段会转义？”

### 破局点：绕开裸 `String`，看清转义只发生在序列化
1. **数据库查出大 `String` 的三种传法（铁律：别直接传裸 `String` 给 Spring）**：
   * **装在 VO 里（如 `LayerVO.geoJson`）**：直接传 VO。Jackson 读到 VO 里的超大 `String` 字段时，会切片拷进小缓冲逐段写出，**不会**调 `getBytes()`。
   * **必须直接发裸大 `String`**：普通 HTTP 接口用 `StreamingResponseBody` + **`BufferedWriter` 包 `OutputStreamWriter`** 按 8 KB 切片写；SSE 发合法 JSON 字符串，套一层极轻外壳 `record RawJson(@JsonValue @JsonRawValue String content) {}` 骗过 `StringHttpMessageConverter` 走 Jackson 流式写。
   * **极致方案**：后端不需要改内容时，直接用 JDBC `ResultSet.getBinaryStream()` 拿原始 UTF-8 字节流透传，连读库解码的 ~109 MB 都省了。
2. **什么是转义 & 何时发生**：
   * JSON 字符串用双引号 `"` 包裹，而 `geoJson` 文本里自己就带双引号（`{"type":"Point"}`），不处理会砸烂外层 JSON 语法，必须在内部 `"` 前加 `\` 变成 `\"`。
   * **只发生在 Jackson 序列化阶段**（数据库查询和 `StringHttpMessageConverter` 都不干这事）。如果字段本身已是合法 JSON，加 `@JsonRawValue` 可跳过转义直接输出嵌套对象（需前端去掉第二次 `JSON.parse()`）。

---

## 第六关：最大误会解开——谁在查中文？为什么不一路 UTF-8？

### 我最晕的地方
> “给消息转换器时它真的会扫有没有中文吗？既然已经是 UTF-16 了为什么还要转 UTF-8，为什么不一路都用 UTF-8？还有，检查中文、膨胀 UTF-16 不是 Java 内部 `new String` 自己干的吗，为什么在笔记里挂在 Jackson 方法下面？Jackson 到底是外来包还是 Spring 的？”

### 破局点：按包名分清“谁是谁”，一切严丝合缝
1. **转换器不扫中文，JDK 只看 1 字节标签**：`StringHttpMessageConverter` 根本不管内容；JDK 的 `encodeUTF8()` 也不是现场扫描找中文，而是看一眼 `String` 身上早贴好的 `coder` 标签——贴着 `UTF16` 就直接进 3 倍预分配分支。
2. **最大误会解开：检查中文和膨胀 UTF-16 全是 JDK 自己干的！**
   * **Jackson 是外来第三方包（`com.fasterxml.jackson.*`）**，Spring 只写了 `MappingJackson2HttpMessageConverter` 当转接头。
   * JFR 里它挂在 `TextBuffer.contentsAsString()` 上面，只是因为 **Jackson 为了拼 `String`，调用了 JDK 的 `java.lang.StringBuilder.append()`**。真正检查字符 > 255、触发 `inflate()` 膨胀成 UTF-16 的，全是 **Java 底层（`java.lang`）**。
3. **为什么不“一路 UTF-8”**：
   * **网络锁死 UTF-8**：省近一半带宽、无大小端字节序问题、SSE/JSON 协议强制要求。
   * **Java 内存锁死定长（Latin-1 / UTF-16）**：1995 年定下的 `charAt(i)` 契约要求 **`O(1)` 随机下标访问**。UTF-8 是变长编码，随机取第 N 个字会退化成 `O(N)` 扫描。（后来的 Go/Rust 没有历史包袱，选择了原生 UTF-8，代价是放弃按字符下标 `O(1)` 访问。）

---

## 第七关：终极闭环——纯英文省内存、`O(1)` 访问与 `StringBuilder` 膨胀

### 我的最后追问
> “纯英文不需要 UTF-16，那随机访问 `O(1)` 的规定不就废了吗？为什么还要专门加一个 `coder` 标志位，不能直接看字节编码吗？动态字符串先存英文、后来加了一个中文，是不是会新开一个数组？”

### 破局点：同串绝不混搭 + 字节歧义 + `inflate()` 现场
1. **为什么纯英文用 1 字节，依然能保住 `O(1)`**：
   * Java 9 Compact Strings 的底线是：**允许不同字符串宽度不同，但同一个字符串内部绝对定长、绝不混搭**。
   * 整串全英文就统一 1 字节步长（`value[i]`），只要混进 1 个中文就全员补 `0` 统一 2 字节步长（`value[i * 2]`），`O(1)` 公式永远有效。
2. **为什么必须加 1 字节 `coder` 标志位**：
   * **只看裸字节在数学上分不清**：比如 `[0x2D, 0x4E]`，按 Latin-1 是两个字符 `"-N"`，按 UTF-16 小端序是一个汉字 `'中'`，没标签 JVM 根本猜不出来。
   * **几乎“白嫖”内存**：64 位 JVM 对象按 8 字节对齐，`String` 原先 20 字节本来就要补 4 字节空洞凑满 24 字节，塞进 1 字节 `coder` 零额外堆开销。
3. **动态字符串（`StringBuilder`）先英文后加中文，确实会新开数组！**
   * 起步乐观按 Latin-1 开 1 字节数组（JFR 中 **72.8 MiB**）；
   * 一旦追加到第一个中文字符，立刻触发 `inflate()`：**新开 2 倍大的数组（145.7 MiB）**，把前面所有英文补 `0` 搬过去，翻转 `coder = UTF16`，旧数组当场废弃成垃圾；
   * 最后 `toString()` 因 `String` 不可变，再拷贝 **145.7 MiB** 给最终 `String` 并贴上 `UTF16` 标签——直接引爆了后面 `StringHttpMessageConverter` 的 3 倍预分配。