# Reactor Mono / Flux 与 CompletableFuture 学习笔记

## 一、核心概念：Mono、Flux、CompletableFuture

### 1. CompletableFuture

表示一次异步计算的结果。

```
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> {
        return "Hello";
    });

future.thenApply(value -> value + " World")
      .thenAccept(System.out::println);
```

执行过程：

```
调用 supplyAsync()
       |
       v
提交异步任务，开始执行
       |
       v
任务产生结果
       |
       v
thenApply() 转换结果
       |
       v
thenAccept() 消费结果
```

特点：

- `supplyAsync()`：提交任务时就开始执行。
- `thenApply()`：拿到结果后转换。
- `thenCompose()`：拿到结果后继续执行另一个异步任务。
- 代表一次计算的结果，完成后状态确定。
- 失败后不能直接重新执行同一个 Future，需要重新创建任务。

注意：`new CompletableFuture<>()` 只是创建一个尚未完成的 Future，并不会自动执行任务。

### 2. Mono

Reactor 中的响应式数据发布者（Publisher）。

表示一个可能产生 0 或 1 个数据元素的异步数据流程。

```
Mono<String> mono = Mono.fromSupplier(() -> {
    return "Hello";
});

Mono<String> result = mono.map(value -> value + " World");

result.subscribe(System.out::println);
```

执行过程：

```
创建 Mono
   |
   v
构建 map 操作
   |
   v
subscribe()
   |
   v
订阅向上游传播
   |
   v
到达数据源，触发执行
   |
   v
数据向下游传播
   |
   v
输出结果
```

特点：

- 通常采用懒执行。
- 通过订阅启动冷数据源。
- 支持重新订阅。
- 支持 retry、timeout、cancel。
- 与 Flux 使用相同的 Reactive Streams 协议。

注意：不是所有 Mono 都懒加载。例如 `Mono.just(expensiveCall())` 中，方法调用在创建 Mono 时就已经执行。`Mono.fromSupplier()` 则会在订阅时调用 Supplier。

### 3. Flux

表示一个可能产生 0 到 N 个数据元素的响应式数据流。

```
Flux<Integer> flux = Flux.just(1, 2, 3, 4, 5)
    .map(n -> n * 2);

flux.subscribe(System.out::println);
```

区别：

| 类型              | 数据数量               | 典型场景                    |
| ----------------- | ---------------------- | --------------------------- |
| Mono              | 0 或 1                 | HTTP 请求结果、单条记录     |
| Flux              | 0 到 N                 | 文件流、数据库多条记录、SSE |
| CompletableFuture | 一个最终计算结果或异常 | 异步任务                    |

## 二、Mono 与 CompletableFuture 的对应关系

| CompletableFuture | Reactor Mono           | 作用                   |
| ----------------- | ---------------------- | ---------------------- |
| thenApply()       | map()                  | 获取结果并转换         |
| thenCompose()     | flatMap()              | 获取结果并继续异步操作 |
| thenAccept()      | subscribe() 中的消费者 | 消费结果               |
| exceptionally()   | onErrorResume()        | 异常恢复               |
| 自己重新创建任务  | retry()                | 失败重试               |
| orTimeout()       | timeout()              | 超时控制               |

### 1. map 和 flatMap 的区别

普通转换：

```
Mono<String> result = Mono.just(10)
    .map(n -> "数字：" + n);
```

`map()`：输入普通数据，输出普通数据。

异步转换：

```
Mono<Order> result = getUserMono()
    .flatMap(user -> getOrderMono(user.getId()));
```

`flatMap()`：输入普通数据，返回另一个 Mono，并将内部 Mono 展开。

对应 CompletableFuture：

```
getUserIdFuture()
    .thenCompose(id -> getOrderByIdFuture(id));
```

记忆：

- map = 转换数据。
- flatMap = 转换并展开异步数据源。

### 2. retry 为什么能够重新执行？

```
Mono<String> result = webClient.get()
    .uri("https://example.com")
    .retrieve()
    .bodyToMono(String.class)
    .retry(3);
```

执行过程：

```
第一次请求
    |
    v
发生错误
    |
    v
retry 重新订阅上游
    |
    v
第二次请求
    |
    v
发生错误
    |
    v
再次重新订阅
    |
    v
第三次请求
    |
    v
再次重新订阅
    |
    v
第四次请求（最后一次尝试）
```

`retry(3)` 表示最多重试 3 次，总共最多请求 4 次。

为什么可以重新执行？

因为 WebClient 通常返回冷 Publisher，每次重新订阅都可以重新发起 HTTP 请求。

注意：

1. retry 不会启动第一次请求。
2. retry 必须依赖初始订阅。
3. 重新订阅不保证所有上游操作都能重新执行。
4. 如果包装的是已经启动的 CompletableFuture，重新订阅不一定会重新执行原任务。
5. POST 请求重试需要考虑重复提交问题。

CompletableFuture 也可以实现重试，但需要保存任务创建逻辑，并在失败后重新创建 Future。

## 三、Publisher、Subscriber、Subscription

这是 Reactive Streams 的核心组成。

| 名称         | 作用                     |
| ------------ | ------------------------ |
| Publisher    | 发布数据                 |
| Subscriber   | 接收数据                 |
| Subscription | 管理订阅、请求数量和取消 |

### 1. 它们之间的关系

```
Publisher
    |
    | subscribe(Subscriber)
    v
Subscriber
    |
    | onSubscribe(Subscription)
    v
Subscription
    |
    | request(n)
    v
Publisher 开始按需求提供数据
    |
    | onNext(data)
    v
Subscriber 接收数据
    |
    +---- onComplete()
    |
    +---- onError(error)
```

### 2. 两个传播方向

| 信号       | 方向        | 作用         |
| ---------- | ----------- | ------------ |
| subscribe  | 下游 → 上游 | 建立订阅关系 |
| request(n) | 下游 → 上游 | 请求数据     |
| cancel     | 下游 → 上游 | 取消订阅     |
| onNext     | 上游 → 下游 | 传递数据     |
| onComplete | 上游 → 下游 | 通知完成     |
| onError    | 上游 → 下游 | 通知异常     |

特别注意：

**订阅信号向上游传播，数据和结果信号向下游传播。**

`subscribe()` 会启动订阅过程，但不意味着它本身就是 HTTP 请求。

## 四、Source Publisher 与 Operator Publisher

之前的一个核心疑惑：

> 订阅信号沿着链路向上游传播，直到到达数据源。数据源是什么？

答案：数据源通常指 Source Publisher，即源发布者。

### 1. 两种 Publisher

| 类型               | 作用                            | 示例                                               |
| ------------------ | ------------------------------- | -------------------------------------------------- |
| Source Publisher   | 提供原始数据或启动数据获取      | Mono.just()、Mono.fromSupplier()、WebClient 请求源 |
| Operator Publisher | 对上游 Publisher 进行包装和处理 | map()、filter()、flatMap()                         |

注意：两者都属于 Publisher，并不是只有数据源才是 Publisher。

### 2. 示例

```
Mono<Integer> mono = Mono.just(10)
    .map(n -> n * 2)
    .filter(n -> n > 10);
```

对应关系：

```
Mono.just(10)
      |
      v
    map()
      |
      v
   filter()
      |
      v
  Subscriber
```

- `Mono.just(10)`：Source Publisher。
- `map()`：Operator Publisher。
- `filter()`：Operator Publisher。
- `subscribe()`：启动订阅。

## 五、WebClient 完整执行过程

这是本阶段最重要的代码链路。

```
Mono<String> result = webClient.get()
    .uri("https://example.com")
    .retrieve()
    .bodyToMono(String.class)
    .map(String::toUpperCase)
    .retry(3);
```

### 1. 每一步究竟做什么？

| 方法            | 作用                        | 是否直接发送请求     |
| --------------- | --------------------------- | -------------------- |
| webClient.get() | 创建 GET 请求配置           | 否                   |
| uri()           | 设置请求地址                | 否                   |
| retrieve()      | 构建响应处理流程            | 否                   |
| bodyToMono()    | 定义响应体如何解码成 String | 否                   |
| map()           | 定义数据转换逻辑            | 否                   |
| retry(3)        | 定义错误重试策略            | 否                   |
| subscribe()     | 启动订阅                    | 是，触发冷数据源执行 |

### 2. bodyToMono 为什么不需要 subscribe？

这是一个容易混淆的地方。

```
.bodyToMono(String.class)
```

它不是在主动等待 HTTP 响应。

它是在定义：

> 等 HTTP 响应到达后，把响应体解码成 String，再交给下游。

可以粗略理解为：

```
Mono<String> bodyMono =
    responseMono.flatMap(response -> {
        return decodeResponseBody(response, String.class);
    });
```

这只是帮助理解的伪代码，不是 WebClient 的真实源码。

所以：

**bodyToMono 是构建响应处理流程，不是启动订阅。**

### 3. 完整执行顺序

构建阶段：

```
get()
  |
uri()
  |
retrieve()
  |
bodyToMono()
  |
map()
  |
retry()
  |
得到 Mono
```

此时通常还没有发出 HTTP 请求。

订阅阶段：

```
subscribe()
    |
    v
Subscriber 订阅下游 Publisher
    |
    v
订阅信号向上游传播
    |
    v
到达 WebClient 请求 Publisher
    |
    v
触发 HTTP 请求
```

响应阶段：

```
HTTP 响应到达
    |
    v
bodyToMono 解码响应体
    |
    v
map 转换
    |
    v
Subscriber 接收结果
    |
    v
onComplete()
```

注意：`subscribe()` 会启动订阅，但具体网络 I/O 和响应处理可能由其他线程异步完成，不会因为 subscribe 就阻塞等待整个 HTTP 请求。

## 六、EventLoop、Reactor、Netty、epoll 的关系

之前的核心疑惑：

> Mono 是不是就是发一个请求，然后阻塞等待结果？EventLoop 又在哪里？

需要区分四个层次：

| 层次           | 名称            | 作用                     |
| -------------- | --------------- | ------------------------ |
| 响应式抽象     | Mono / Flux     | 描述数据如何流动和组合   |
| 响应式运行体系 | Reactor         | 订阅、信号传播、调度     |
| 网络 I/O       | Netty EventLoop | 处理 Socket I/O 事件     |
| 操作系统       | Linux epoll     | 通知哪些 Socket 已经就绪 |

完整链路：

```
Java 业务代码
     |
     v
Mono / Flux
     |
     v
subscribe()
     |
     v
Reactor
     |
     v
Reactor Netty
     |
     v
Netty EventLoop
     |
     v
Linux epoll
     |
     v
Socket 就绪事件
     |
     v
EventLoop 处理网络 I/O
     |
     v
响应进入 Mono / Flux
     |
     v
继续向下游传递
```

### 重要认识

1. Mono 不等于 EventLoop。
2. EventLoop 通常由 Reactor Netty 自动管理，不需要自己创建和操作。
3. Linux epoll 是底层 I/O 多路复用机制。
4. Mono 不保证所有操作都在 EventLoop 上执行。
5. 不要在 EventLoop 上执行耗时阻塞任务。

线程切换示例：

```
.publishOn(Schedulers.parallel())
```

切换下游操作的执行调度。

```
.subscribeOn(Schedulers.boundedElastic())
```

指定订阅源相关操作的调度器，常用于包装阻塞式操作。

它们是调度机制，不是直接开启 epoll。

## 七、为什么 Controller 中不能随意 subscribe()？

这是非常重要的工程实践。

### 1. 错误写法

```
@GetMapping("/example")
public void example() {

    webClient.get()
        .uri("https://example.com")
        .retrieve()
        .bodyToMono(String.class)
        .subscribe();
}
```

### 2. 实际发生了什么？

```
浏览器请求 /example
       |
       v
Spring 调用 Controller
       |
       v
调用 subscribe()
       |
       +------------------------+
       |                        |
       v                        v
Controller 返回 void        WebClient 发起请求
       |                        |
       v                        | 等待外部响应
浏览器收到空响应                |
                                v
                           收到外部响应
```

核心问题：

**浏览器的 HTTP 请求已经结束，但 WebClient 的异步任务可能仍然在执行。**

### 3. 具体后果

#### 问题一：浏览器提前收到响应

外部服务器需要 5 秒返回。

但是 Controller 很快就返回了。

浏览器不需要等待外部请求完成，通常就会收到一个空的 HTTP 200 响应。

#### 问题二：异常无法正常传递

外部请求发生错误：

```
WebClient
    |
    v
onError()
    |
    v
独立订阅收到异常
```

此时 Controller 已经返回，异常无法再改变已经发出的 HTTP 响应。

如果没有提供错误消费者，异常会成为未处理错误。

#### 问题三：浏览器断开连接不一定取消外部请求

因为手动 subscribe() 创建了独立订阅。

Spring 不再通过 Controller 返回的 Publisher 管理这个订阅。

浏览器断开连接时，不会自动取消这个独立订阅。

#### 问题四：资源管理困难

大量请求可能产生大量脱离当前 HTTP 请求生命周期的后台任务。

带来：

- 外部连接占用。
- 内存占用。
- 并发压力。
- 异常处理困难。
- 任务取消困难。

### 4. 正确写法

```
@GetMapping("/example")
public Mono<String> example() {

    return webClient.get()
        .uri("https://example.com")
        .retrieve()
        .bodyToMono(String.class)
        .map(String::toUpperCase)
        .retry(3);
}
```

执行过程：

```
浏览器请求
    |
    v
Spring 调用 Controller
    |
    v
Controller 返回 Mono
    |
    v
Spring WebFlux 订阅 Mono
    |
    v
WebClient 发起请求
    |
    v
收到响应并转换
    |
    v
Spring 返回结果给浏览器
```

这里不需要自己调用 subscribe()。

### 5. 为什么 Spring 能替我们订阅？

因为 Spring WebFlux 能识别 Controller 返回的响应式类型。

它负责：

- 订阅返回的 Publisher。
- 接收异步结果。
- 将结果写入 HTTP 响应。
- 处理异常。
- 管理当前响应对应的订阅生命周期。

注意：客户端取消时，可以向上游传播取消信号，但不保证远程服务器停止执行。

## 八、三种 subscribe 使用场景

| 场景                      | 谁负责订阅                         |
| ------------------------- | ---------------------------------- |
| 普通 Java 独立程序        | 通常自己调用 subscribe()           |
| Spring WebFlux Controller | Spring 自动订阅                    |
| Reactor 单元测试          | 通常由 StepVerifier 等测试工具订阅 |
| 独立后台异步任务          | 通常自己负责订阅和生命周期管理     |

特别注意：

不要在 Controller 中手动订阅，然后又期待 Spring 帮你管理这个任务。

### 什么时候可以自己 subscribe()？

确实需要创建独立后台任务时，可以自己订阅。

但需要考虑：

- 异常处理。
- Disposable 取消管理。
- 并发限制。
- 任务生命周期。
- 应用关闭时的资源清理。

如果任务不能丢失，还需要考虑消息队列、持久化任务等可靠机制。

## 九、最重要的总结

### 1. 四个关键方法

| 方法        | 含义               |
| ----------- | ------------------ |
| subscribe() | 启动订阅           |
| retry()     | 失败后重新订阅上游 |
| cancel()    | 取消当前订阅       |
| request(n)  | 请求 n 个数据元素  |

### 2. 三个传播方向

```
订阅信号：下游 → 上游

数据结果：上游 → 下游

取消信号：下游 → 上游
```

### 3. 三个核心角色

```
Mono / Flux
负责描述数据如何流动。

Reactor
负责响应式订阅、信号传播和调度。

Netty EventLoop
负责底层网络 I/O 事件处理。
```

### 4. 最重要的工程原则

**在 Spring WebFlux 中，尽量让 Mono / Flux 沿着业务调用链一直返回，直到交给框架订阅。**

```
Controller
    |
    v
Service
    |
    v
Repository / WebClient
    |
    v
Mono / Flux
```

不要在中间业务层随意 subscribe()，否则容易切断原本统一管理的响应式调用链。

## 十、面试回答

**问：Mono 和 CompletableFuture 有什么区别？**

答：

CompletableFuture 主要表示一次异步计算的结果，通常在任务提交时开始执行，通过 thenApply、thenCompose 等方法组合后续任务。

Mono 是 Reactor 中的响应式 Publisher，表示一个可能产生 0 或 1 个元素的数据流程。对于冷数据源，它通常在订阅时才开始执行。

Mono 还支持 Reactive Streams 协议，可以通过 cancel 传播取消信号，通过 retry 重新订阅上游，并与 Flux 统一处理数据流和背压。

**问：Spring WebFlux 为什么不建议在 Controller 中手动 subscribe？**

答：

因为 Spring WebFlux 可以自动订阅 Controller 返回的 Mono 或 Flux，并负责管理异步结果与 HTTP 响应之间的生命周期。

如果在 Controller 内部手动 subscribe，就会创建独立订阅，使异步任务脱离当前 HTTP 请求的生命周期，导致异常无法正常传递、客户端取消无法自动传播，以及任务管理困难。

因此通常应该直接返回 Mono 或 Flux，由 Spring WebFlux 负责订阅和响应处理。

## 十一、本阶段需要彻底掌握的知识

- 

  CompletableFuture 与 Mono 的区别。

- 

  map 与 flatMap 的区别。

- 

  Publisher、Subscriber、Subscription 的关系。

- 

  Source Publisher 与 Operator Publisher 的区别。

- 

  subscribe 如何触发冷数据源。

- 

  为什么 bodyToMono 不需要自己 subscribe。

- 

  subscribe、request、onNext 的传播方向。

- 

  retry 为什么能够重新订阅。

- 

  Mono、Reactor、Netty EventLoop、epoll 的层次关系。

- 

  Spring WebFlux 为什么可以自动订阅。

- 

  为什么不能随意在 Controller 中手动 subscribe()。

**下一阶段：从真实 WebClient 请求出发，追踪 subscribe → Reactor Netty → EventLoop → epoll → Socket → HTTP 响应 → onNext 的完整源码调用链。**