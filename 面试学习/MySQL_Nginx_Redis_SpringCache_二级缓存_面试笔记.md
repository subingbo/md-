# MySQL 多机部署、Nginx 双机、Redis 与 Spring Cache 面试笔记

> 整理来源：ChatGPT 对话《多机MySQL部署复制》（conversationId：`6b0aedd9-49ac-83e8-8021-4902c5698cd2`）及当前任务要求。  
> 整理日期：2026-11-29。  
> 适用方向：Java / Spring Boot 后端面试复习、项目方案梳理。  
> 重要说明：本笔记没有读取或核对具体业务项目源码。对话中明确讨论过的 Spring Cache、`afterCommit()`、Caffeine 等内容标为“对话确认”；MySQL、Nginx、Redis 部署代码属于“典型实现”，需要按实际版本、网络和安全规范调整。

---

## 0. 阅读约定与结论速览

### 0.1 三种标记

| 标记 | 含义 |
|---|---|
| **【对话确认】** | 当前对话中明确讨论过的原理或代码语义 |
| **【典型实现】** | 常见生产方案或示例，不代表项目已经实现 |
| **【待源码核对】** | 面试时不能直接说“项目中用了”，需先检查仓库、配置或线上架构 |

### 0.2 一张图串起全部组件

```mermaid
flowchart LR
    U[客户端] --> VIP[VIP / 云负载均衡]
    VIP --> N1[Nginx A]
    VIP --> N2[Nginx B]
    N1 --> A1[应用实例 1]
    N1 --> A2[应用实例 2]
    N2 --> A1
    N2 --> A2
    A1 --> L11[Caffeine L1]
    A2 --> L12[Caffeine L1]
    A1 --> R[(Redis: L2 / Session)]
    A2 --> R
    A1 --> M[(MySQL Source)]
    A2 --> M
    M -->|binlog / relay log| S[(MySQL Replica)]
    R -->|Pub/Sub 失效通知| L11
    R -->|Pub/Sub 失效通知| L12
```

核心结论：

1. MySQL 主从复制解决的是数据复制和读扩展，不自动等于故障切换，也不能代替备份。
2. 两台 Nginx 后面挂多台应用只能消除应用单点；两台 Nginx 前面还需要 VIP、云负载均衡或 DNS/GSLB 才能消除入口单点。
3. 多个应用实例不能各自只用本机 Session；应使用 Redis 共享 Session，或使用真正的无状态 JWT。
4. Spring Cache 的 `value` / `cacheNames` 是缓存区域名，`key` 是区域内条目的键；动态参数一般写在 `key` 的 SpEL 中。
5. `transactionAware()` 只影响经过该 `CacheManager` 的 `put`、`evict`、`clear` 等操作，不会自动管理 `RedisTemplate`、Caffeine 或 Pub/Sub。
6. Cache Aside 的常见写路径是“更新数据库，事务提交后删除缓存”，但它不是 MySQL 与 Redis 的分布式原子事务，仍需 TTL、监控、重试或 Outbox/CDC 兜底。
7. Caffeine 是每个 JVM 独有的 L1；Redis 是所有实例共享的 L2。删除 Redis 后还需让所有 JVM 删除各自的 Caffeine，Pub/Sub 可用于通知，但消息最多投递一次，不能作为强一致保证。

---

## 1. 多机部署先分清四个问题

### 1.1 高可用、负载均衡、读写分离、缓存不是一回事

| 目标 | 常见组件 | 主要解决什么 | 不自动解决什么 |
|---|---|---|---|
| 入口高可用 | 双 Nginx + Keepalived/VIP、云 LB | 一台入口故障后仍可访问 | 应用内部状态共享 |
| 应用负载均衡 | Nginx upstream、云 LB | 请求分摊到多个应用实例 | 数据库故障切换 |
| 数据复制 | MySQL Source/Replica | 数据副本、读扩展、灾备基础 | 零延迟、自动选主、备份 |
| 登录态共享 | Spring Session + Redis | 多实例读取同一 Session | Redis 自身高可用 |
| 分布式缓存 | Redis | 跨实例共享缓存 | JVM 本地缓存同步 |
| 本地缓存 | Caffeine | 极低延迟、降低 Redis 压力 | 跨实例一致性 |

面试中不要把“部署了主从”直接说成“数据库高可用”。如果没有代理层、选主、故障检测、数据完整性检查和应用重连流程，它只是复制拓扑。

### 1.2 推荐的请求路径

```text
客户端
  -> VIP / 云负载均衡
  -> Nginx A 或 Nginx B
  -> 任一 Spring Boot 实例
  -> Caffeine（L1）
  -> Redis（L2 / Session）
  -> MySQL Source 或 Replica
```

---

## 2. MySQL 多机部署与主从复制

> **【典型实现】** 以下以 MySQL 8.x、两台 Linux 机器、GTID 复制为例。IP、端口、账号、证书、目录和启动方式必须按实际环境调整。

### 2.1 主从复制原理

主库在事务提交过程中把变更持久化到 binlog。副本的接收线程从主库拉取 binlog，写入本地 relay log；副本的应用线程再重放 relay log，把变更应用到本地数据。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant M as MySQL Source
    participant B as Source binlog
    participant R as Replica relay log
    participant S as Replica SQL/applier
    C->>M: INSERT / UPDATE / DELETE
    M->>B: 记录事务事件
    M-->>C: 事务提交成功
    B-->>R: 副本拉取事件
    R-->>S: 重放事务
    S->>S: 更新副本数据
```

默认复制通常是异步的，所以主库返回成功时，副本可能还没有应用完该事务。这就是“刚写完立即读从库，可能读到旧值”的根源。

### 2.2 GTID 与文件位点

- 文件位点复制使用 `binlog-file + position` 标识进度。
- GTID 为每个事务分配全局事务标识，副本可用自动定位，日常切换和恢复更方便。
- GTID 让定位更容易，但不等于没有延迟，也不等于自动故障切换。

### 2.3 主库配置示例

`/etc/mysql/mysql.conf.d/mysqld.cnf` 或实际 MySQL 配置文件：

```ini
[mysqld]
server_id = 1
bind_address = 0.0.0.0

# MySQL 8 通常默认启用 binlog，这里显式命名便于运维
log_bin = mysql-bin
binlog_format = ROW

gtid_mode = ON
enforce_gtid_consistency = ON

# 强化事务与 binlog 持久性，代价是更多 fsync
innodb_flush_log_at_trx_commit = 1
sync_binlog = 1

# 建议配合容量规划设置保留周期
binlog_expire_logs_seconds = 604800
```

重启 MySQL 后检查：

```sql
SHOW VARIABLES WHERE Variable_name IN (
  'server_id',
  'log_bin',
  'binlog_format',
  'gtid_mode',
  'enforce_gtid_consistency'
);
```

创建最小权限复制账号。示例网段只是占位：

```sql
CREATE USER 'repl'@'10.0.0.%'
IDENTIFIED BY '请替换为高强度密码';

GRANT REPLICATION SLAVE ON *.*
TO 'repl'@'10.0.0.%';
```

生产环境还应限制防火墙来源、启用 TLS、轮换凭证，不能直接向公网暴露 3306。

### 2.4 副本配置示例

```ini
[mysqld]
server_id = 2
bind_address = 0.0.0.0

log_bin = mysql-bin
binlog_format = ROW
gtid_mode = ON
enforce_gtid_consistency = ON

relay_log = relay-bin
relay_log_recovery = ON
log_replica_updates = ON

# 防止普通业务账号误写；高权限账号仍需严格控制
read_only = ON
super_read_only = ON
```

副本需要先拥有与主库一致的基线数据。新空库可以在建库前完成复制配置；已有生产库应使用经过验证的物理备份、Clone 或一致性逻辑备份流程。不要在未验证 GTID 集合和数据基线的情况下直接执行复制命令。

配置复制通道：

```sql
CHANGE REPLICATION SOURCE TO
  SOURCE_HOST = '10.0.0.11',
  SOURCE_PORT = 3306,
  SOURCE_USER = 'repl',
  SOURCE_PASSWORD = '请替换为高强度密码',
  SOURCE_AUTO_POSITION = 1,
  GET_SOURCE_PUBLIC_KEY = 1;

START REPLICA;
SHOW REPLICA STATUS\G
```

`GET_SOURCE_PUBLIC_KEY=1` 只是在特定认证和未使用安全连接时帮助获取 RSA 公钥；生产更推荐正确配置 TLS，并按实际认证插件调整。

### 2.5 验收与监控

重点关注：

```text
Replica_IO_Running: Yes
Replica_SQL_Running: Yes
Last_IO_Error: 空
Last_SQL_Error: 空
Seconds_Behind_Source: 仅供参考
```

不能只盯 `Seconds_Behind_Source`。还应监控：

- 复制线程状态、最近错误和重试；
- GTID 集合差异或 relay log 堆积；
- 副本应用速率、磁盘 I/O、CPU、长事务；
- 业务侧“写后读”错误率；
- 主从数据校验结果。

### 2.6 应用读写分离

典型路由规则：

```text
INSERT / UPDATE / DELETE                    -> Source
普通、允许短暂旧数据的查询                  -> Replica
支付结果、权限变更、刚写后的详情等强一致查询 -> Source
事务内先写后读                              -> Source
```

`@Transactional(readOnly = true)` 只是事务只读提示，不会天然把请求路由到副本。若项目使用动态数据源，需要通过路由数据源、数据库代理或中间件实现，并检查事务传播导致的路由固定问题。

### 2.7 主从延迟怎么处理

常见原因：大事务、无索引更新、DDL、主库并发高而副本回放慢、副本硬件较弱、网络抖动。

常见策略：

1. 关键写后读强制走主库。
2. 给用户会话设置短期“读主”标记，实现 read-your-writes。
3. 拆小大事务，优化慢 SQL，避免一次修改海量行。
4. 使用并行复制并提升副本硬件能力。
5. 监控延迟，延迟超阈值时从读池摘除副本。
6. 对必须等待的场景，基于 GTID/位点等待副本追平，但要设置超时。

### 2.8 高频误区

- **“副本就是备份”**：错误。误删、错误 DDL 也会复制到副本；仍需独立备份和恢复演练。
- **“主从一定一致”**：错误。异步复制存在时间窗口，还可能因错误停止。
- **“有副本就能自动切主”**：错误。复制、选主、入口切换、客户端重连是不同环节。
- **“所有查询都走从库”**：错误。强一致和写后读场景通常要走主库。

---

## 3. Nginx 双机负载均衡

> **【典型实现】** 两台 Nginx 同时代理同一组应用实例；入口通过 Keepalived/VIP 或云负载均衡实现高可用。

### 3.1 单纯部署两台 Nginx 还不够

如果用户只访问固定的 Nginx A，A 挂了以后 Nginx B 不会自动接管。常见入口方案：

- 同一二层网络：Keepalived + VRRP 漂移 VIP；
- 云环境：云负载均衡把流量发给两台 Nginx；
- 跨地域：DNS/GSLB，但需考虑 DNS 缓存和健康检查延迟。

### 3.2 两台 Nginx 使用相同 upstream 配置

```nginx
upstream backend_cluster {
    # 默认轮询；也可按需求评估 least_conn 或 hash
    server 10.0.1.21:8080 max_fails=3 fail_timeout=10s;
    server 10.0.1.22:8080 max_fails=3 fail_timeout=10s;

    keepalive 64;
}

server {
    listen 80;
    server_name api.example.com;

    location / {
        proxy_http_version 1.1;
        proxy_set_header Connection "";

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_connect_timeout 3s;
        proxy_send_timeout 30s;
        proxy_read_timeout 30s;

        proxy_pass http://backend_cluster;
    }
}
```

说明：

- `max_fails` + `fail_timeout` 是开源 Nginx 的被动故障判断，不等同于持续主动探活。
- 不要随意让非幂等 POST 在失败后自动重试，否则可能重复下单；重试策略必须结合幂等设计。
- 应用提供 `/actuator/health/readiness` 等就绪接口时，可由外部负载均衡或编排平台执行主动健康检查。

### 3.3 Keepalived 思路示例

Nginx A：

```conf
vrrp_instance VI_1 {
    state MASTER
    interface eth0
    virtual_router_id 51
    priority 120
    advert_int 1

    authentication {
        auth_type PASS
        auth_pass 替换为环境内凭证
    }

    virtual_ipaddress {
        10.0.1.100/24
    }
}
```

Nginx B 使用相同 `virtual_router_id`，但设置 `state BACKUP`、较低 `priority`。生产还要增加 Nginx 进程/端口检查脚本、抢占策略、网络设备对 VRRP 的支持验证，以及脑裂演练。

### 3.4 为什么负载均衡后登录会“随机掉线”

若 Session 只存在应用实例 1 的内存里：

```text
请求 1 -> 应用 1 -> 登录成功，Session 在应用 1
请求 2 -> 应用 2 -> 找不到 Session，被认为未登录
```

粘性会话只能暂时掩盖问题，还会造成负载倾斜，实例故障时 Session 仍丢失。更稳妥的做法是共享 Session 或采用无状态令牌。

---

## 4. Redis 共享登录态

### 4.1 方案一：Spring Session + Redis

适合传统 Session 登录。浏览器仍保存 Session ID Cookie，真正的 Session 数据保存在 Redis，任意应用实例都能读取。

Maven 依赖由项目的 Spring Boot BOM 管理版本：

```xml
<dependency>
    <groupId>org.springframework.session</groupId>
    <artifactId>spring-session-data-redis</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```

配置示例：

```yaml
spring:
  data:
    redis:
      host: 10.0.2.10
      port: 6379
      password: ${REDIS_PASSWORD}
      timeout: 2s
  session:
    store-type: redis
    timeout: 30m
    redis:
      namespace: interview:session

server:
  servlet:
    session:
      cookie:
        name: SESSION
        http-only: true
        secure: true
        same-site: lax
```

注意：

- 所有应用实例必须连接同一套 Redis/Redis 集群，并使用兼容的 Session 序列化方式。
- HTTPS 环境应使用 `Secure` Cookie；跨站点场景需重新评估 `SameSite` 和 CSRF 防护。
- Redis 也要有持久化、复制/哨兵/集群、容量、过期和监控方案。

### 4.2 方案二：JWT

JWT 如果只依赖签名校验，可以做到应用实例无状态。所有实例应使用相同对称密钥，或共享同一公钥验证由私钥签发的令牌。

但以下需求会重新引入 Redis 等服务端状态：

- 主动退出后立即失效；
- 封禁用户或设备；
- Refresh Token 轮换；
- 防重放和单点登录限制。

此时建议用 JWT 的 `jti` 或 Token 哈希作为 Redis Key，不要直接暴露完整 Token。Redis 中的失效记录 TTL 可以设置为令牌剩余有效期。

### 4.3 面试一句话

> 多实例下不能依赖单机内存保存登录态。我会根据系统模型选择 Spring Session + Redis 或无状态 JWT；如果 JWT 需要注销和风控，再用 Redis 保存 `jti`、黑名单或 Refresh Token 状态。同时保证 Redis 自身高可用，而不是只把单点从应用转移到 Redis。

---

## 5. Spring Cache 的定位与调用链

> **【对话确认】** Spring Cache 是缓存抽象，不是具体缓存产品。`RedisCacheManager`、`CaffeineCacheManager` 等负责提供具体实现。

```mermaid
flowchart LR
    C[调用方] --> P[Spring AOP 代理]
    P --> I[CacheInterceptor]
    I --> CM[CacheManager]
    CM --> Cache[RedisCache / CaffeineCache]
    I --> M[目标方法]
```

必须满足：

1. 启用缓存，例如 `@EnableCaching`。
2. 方法通过 Spring 代理调用；同一个 Bean 内部用 `this.xxx()` 自调用通常绕过代理。
3. `CacheManager`、序列化、TTL 和 Key 规则配置正确。
4. 缓存对象适合序列化，并考虑类结构升级兼容性。

### 5.1 三个主要注解

| 注解 | 方法是否执行 | 缓存行为 | 常见场景 |
|---|---|---|---|
| `@Cacheable` | 命中时不执行，未命中时执行 | 把返回值写入缓存 | 查询 |
| `@CachePut` | 总是执行 | 把返回值更新到缓存 | 明确的写后刷新 |
| `@CacheEvict` | 默认执行成功后处理 | 删除一个键或整个区域 | 更新、删除后失效 |

不建议无条件把 `@Cacheable` 和 `@CachePut` 放在同一方法上，因为一个倾向于跳过方法，另一个要求总是执行。

### 5.2 RedisCacheManager 示例

```java
package com.example.cache;

import java.time.Duration;

import org.springframework.cache.CacheManager;
import org.springframework.cache.annotation.EnableCaching;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.cache.RedisCacheConfiguration;
import org.springframework.data.redis.cache.RedisCacheManager;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.serializer.RedisSerializationContext;
import org.springframework.data.redis.serializer.RedisSerializer;

@Configuration
@EnableCaching
public class CacheConfig {

    @Bean
    public CacheManager cacheManager(
            RedisConnectionFactory connectionFactory) {

        RedisCacheConfiguration defaults =
                RedisCacheConfiguration.defaultCacheConfig()
                        .entryTtl(Duration.ofMinutes(30))
                        .disableCachingNullValues()
                        .serializeValuesWith(
                                RedisSerializationContext.SerializationPair
                                        .fromSerializer(RedisSerializer.json()));

        return RedisCacheManager.builder(connectionFactory)
                .cacheDefaults(defaults)
                .transactionAware()
                .build();
    }
}
```

不同 Spring Data Redis 版本的 JSON 序列化 API 可能不同，应以项目锁定版本为准。生产还要考虑白名单反序列化、类型兼容和缓存数据升级策略。

---

## 6. `@Cacheable`、`@CacheEvict` 与 SpEL

### 6.1 `value` 为什么常写成一个词

`value` 是 `cacheNames` 的别名，表示缓存区域名，并没有“只能一个单词”的限制：

```java
@Cacheable(value = "site", key = "#token")
```

```java
@Cacheable(value = "site:token", key = "#token")
```

```java
@Cacheable(value = "site:user:login:info", key = "#token")
```

这些区域名都可以使用。只是实践中通常把区域名设计成稳定的业务分类，把动态参数放在 `key` 中。

默认 Redis Key 前缀规则通常是：

```text
cacheName::entryKey
```

| `value/cacheNames` | `key` 表达式 | token/id | 典型最终 Redis Key |
|---|---|---|---|
| `site` | `#id` | `1001` | `site::1001` |
| `site` | `#token` | `abc123` | `site::abc123` |
| `site` | `'token:' + #token` | `abc123` | `site::token:abc123` |
| `site` | `#token + ':' + #id` | `abc123, 1001` | `site::abc123:1001` |
| `site:token` | `#id` | `1001` | `site:token::1001` |

区域名可以配置自定义前缀，所以最终物理 Key 仍应以项目配置为准。

### 6.2 为什么动态内容写在 `key`

- `cacheNames/value` 负责选择缓存区域，通常是静态配置。
- `key` 是 SpEL，负责根据方法参数定位条目。
- 若缓存区域也需要动态选择，应实现 `CacheResolver`，而不是把 `#token` 塞进普通字符串区域名。

完整示例：

```java
@Cacheable(
    cacheNames = "site",
    key = "'token:' + #token + ':id:' + #id",
    condition = "#id != null",
    unless = "#result == null"
)
public Site getSite(String token, Long id) {
    return siteRepository.findById(id).orElse(null);
}
```

- `condition` 在方法执行前判断是否参与缓存。
- `unless` 在方法执行后判断是否拒绝缓存返回值。
- `#result` 只在允许访问返回值的阶段可用。
- 若编译产物没有参数名元数据，可使用 `#p0`、`#a0` 或 `#root.args[0]`。

### 6.3 删除时必须使用完全相同的区域和 Key 算法

```java
@CacheEvict(
    cacheNames = "site",
    key = "'token:' + #token + ':id:' + #id"
)
public void updateSite(String token, Long id, String name) {
    siteRepository.updateName(id, name);
}
```

如果查询写入 `site::token:abc:id:1`，更新却删除 `site::1`，旧条目不会被删除。

### 6.4 常见参数

```java
@CacheEvict(cacheNames = "site", key = "#id")
```

默认在方法成功返回后触发删除。

```java
@CacheEvict(cacheNames = "site", allEntries = true)
```

删除整个缓存区域，此时 `key` 没有意义。大 Key 空间下应评估清理实现和 Redis 阻塞风险。

```java
@CacheEvict(cacheNames = "site", key = "#id", beforeInvocation = true)
```

`beforeInvocation = true` 表示缓存拦截器在目标方法之前发起失效；即使目标方法之后抛异常，缓存操作也已经被调用。但如果底层又包了事务感知装饰器，普通 `evict()` 的实际执行仍可能被延迟到提交后。因此不要把这两个选项混用后简单理解成“必定立即删除”或“回滚也必定删除”，应按实际 Cache 实现验证时序。

---

## 7. `afterCommit()`：事务提交后的回调

> **【对话确认】** `afterCommit()` 是 Spring 事务生命周期回调，不是业务代码立即调用的方法，也默认不是异步任务。

### 7.1 为什么需要它

错误时序：

```text
1. UPDATE 数据库，但事务未提交
2. 删除缓存
3. 其他线程缓存未命中，读到数据库旧值
4. 旧值重新写回缓存
5. 原事务提交
```

把失效操作放在事务成功提交后，可避免“数据库还没提交就先删缓存”的一类竞态。

### 7.2 手动注册回调

```java
package com.example.tx;

import org.springframework.transaction.support.TransactionSynchronization;
import org.springframework.transaction.support.TransactionSynchronizationManager;

public final class AfterCommit {

    private AfterCommit() {
    }

    public static void run(Runnable action) {
        if (TransactionSynchronizationManager.isActualTransactionActive()
                && TransactionSynchronizationManager.isSynchronizationActive()) {

            TransactionSynchronizationManager.registerSynchronization(
                    new TransactionSynchronization() {
                        @Override
                        public void afterCommit() {
                            action.run();
                        }
                    });
        } else {
            action.run();
        }
    }
}
```

业务代码：

```java
@Transactional
public void updateSite(Long id, String name) {
    int affected = siteRepository.updateName(id, name);
    if (affected != 1) {
        throw new IllegalStateException("site not found: " + id);
    }

    AfterCommit.run(() -> siteCacheInvalidator.invalidate(id));
}
```

注意：

- `afterCommit()` 抛异常时，数据库已经提交，无法再回滚数据库。
- 回调中执行远程 I/O 可能拉长请求时间。
- 删除缓存、发消息失败需要记录指标和日志，并考虑重试、Outbox 或 CDC。
- 也可使用 `@TransactionalEventListener(phase = AFTER_COMMIT)` 解耦，但异步与可靠投递仍需单独设计。

---

## 8. `transactionAware()` 到底做了什么

> **【对话确认并校正边界】** `RedisCacheManager.builder(...).transactionAware()` 会用事务感知装饰器包装缓存。存在 Spring 管理的事务同步时，常规 `put`、`evict`、`clear` 在成功提交后的阶段真正执行。

### 8.1 典型业务代码

```java
@Transactional
@CacheEvict(cacheNames = "site", key = "#id")
public void updateSite(Long id, String name) {
    siteRepository.updateName(id, name);
}
```

典型时序：

```text
开启数据库事务
  -> 执行 UPDATE
  -> @CacheEvict 发起 Cache.evict(id)
  -> 事务感知装饰器登记提交后动作
  -> MySQL 成功提交
  -> 真正删除 Redis 缓存
```

若事务回滚，提交后动作不会执行。

### 8.2 原理性简化代码

```java
public void evict(Object key) {
    if (TransactionSynchronizationManager.isSynchronizationActive()) {
        TransactionSynchronizationManager.registerSynchronization(
                new TransactionSynchronization() {
                    @Override
                    public void afterCommit() {
                        targetCache.evict(key);
                    }
                });
    } else {
        targetCache.evict(key);
    }
}
```

这是原理示意，不是逐行复制的源码。

### 8.3 哪些操作不受它管理

| 操作 | 是否由该 `CacheManager` 的事务感知机制延迟 |
|---|---|
| `@CacheEvict` 最终调用的常规 `Cache.evict()` | 是 |
| `@CachePut` 最终调用的常规 `Cache.put()` | 是 |
| `Cache.clear()` | 是 |
| `RedisTemplate.delete()` | 否 |
| `StringRedisTemplate.convertAndSend()` | 否 |
| `Caffeine Cache.invalidate()` | 否 |
| `putIfAbsent()`、`evictIfPresent()` 等要求立即结果的操作 | 不能按相同方式延迟 |

### 8.4 是否可以完全不用手写 `afterCommit()`

分情况：

- **只有 Spring Cache 管理的单层 Redis 缓存**：通常可以使用 `@CacheEvict` + `transactionAware()`，不再手写相同的删除回调。
- **直接使用 `RedisTemplate`**：仍需自己控制提交后时机。
- **Caffeine + Redis 二级缓存**：Caffeine 失效和 Pub/Sub 发布不受 `transactionAware()` 管理，仍需提交后编排。

### 8.5 它没有解决什么

- 不提供 MySQL 与 Redis 的 XA 原子事务。
- 数据库提交后 Redis 删除仍可能失败。
- 并发读可能在删除之后把旧快照回填缓存。
- 在同一事务中发起延迟 `evict` 后再次读缓存，提交前仍可能看见旧缓存。
- 自调用绕过 Spring 代理时，`@Transactional` 或缓存注解可能根本不生效。

---

## 9. Cache Aside 一致性

### 9.1 读路径

```text
1. 读缓存
2. 命中：返回
3. 未命中：读数据库
4. 写入缓存并设置 TTL
5. 返回
```

### 9.2 写路径为什么通常是“更新数据库，再删缓存”

```text
1. 更新数据库
2. 数据库事务成功提交
3. 删除缓存
```

相比“更新数据库后直接更新缓存”，删除缓存有几个优点：

- 下次读取时按最新数据库状态重建；
- 避免同一实体存在多个缓存视图时漏算派生值；
- 并发写入时减少旧写覆盖新缓存的机会。

### 9.3 仍然存在的经典竞态

```mermaid
sequenceDiagram
    participant R as 读线程
    participant DB as MySQL
    participant W as 写线程
    participant C as Redis
    R->>C: 缓存未命中
    R->>DB: 读取旧值 100
    W->>DB: 更新为 200 并提交
    W->>C: 删除缓存
    R->>C: 把旧值 100 写回
```

所以“提交后删缓存”是工程上常用的最终一致方案，不是数学上的强一致。

### 9.4 兜底手段

按业务一致性要求逐级选择：

1. 所有缓存都设置合理 TTL。
2. 删除失败进入重试队列，并暴露指标告警。
3. 热点 Key 使用互斥重建或逻辑过期。
4. 延迟双删可缩短某些竞态窗口，但延迟时间难确定，不能作为唯一保证。
5. 数据库 Outbox + 消息队列，或基于 binlog 的 CDC，可靠驱动缓存失效。
6. 缓存值带数据库版本号，拒绝旧版本覆盖新版本。
7. 极强一致场景直接读数据库或使用更严格的串行化方案，而不是强行让旁路缓存承担强一致。

### 9.5 主从复制会进一步放大问题

若缓存失效后从副本重建，而副本尚未追上主库，旧值会重新进入缓存。因此缓存回源路由也要设计：

- 关键实体从主库回源；
- 写后的一段时间内从主库读；
- 检测副本延迟，超阈值时停止用副本重建缓存；
- 缓存值附带版本或更新时间，防止旧版本覆盖。

---

## 10. Caffeine + Redis 二级缓存

> **【对话确认】** Caffeine 是单个 JVM 的本地缓存；`localCache.invalidate(id)` 是 Caffeine `Cache` 的方法，只删除当前实例的条目，不会删除 Redis，也不会删除其他应用实例的本地缓存。

### 10.1 读取代码中的 `key` 就是 `id`

```java
public Site getSite(Long id) {
    return localCache.get(
            id,
            key -> redisSiteReader.getSite(key)
    );
}
```

调用 `getSite(1001L)` 时，Lambda 参数 `key` 就是 `1001L`。变量名没有特殊含义，以下写法等价：

```java
return localCache.get(id, k -> redisSiteReader.getSite(k));
```

```java
return localCache.get(id, redisSiteReader::getSite);
```

Caffeine 的 `get(key, mappingFunction)` 会在未命中时计算并尝试原子写入，适合合并当前 JVM 内同一 Key 的并发加载。

### 10.2 常用 API

| 方法 | 作用 |
|---|---|
| `getIfPresent(key)` | 只读本地缓存，未命中返回 `null` |
| `get(key, function)` | 未命中时加载并回填 |
| `put(key, value)` | 写入或覆盖 |
| `invalidate(key)` | 删除一个 Key |
| `invalidateAll()` | 清空本地缓存 |
| `estimatedSize()` | 返回估算条目数 |

### 10.3 本地缓存配置

```java
package com.example.site;

import java.time.Duration;

import com.github.benmanes.caffeine.cache.Cache;
import com.github.benmanes.caffeine.cache.Caffeine;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class SiteLocalCacheConfig {

    @Bean
    public Cache<Long, Site> siteLocalCache() {
        return Caffeine.newBuilder()
                .maximumSize(10_000)
                .expireAfterWrite(Duration.ofMinutes(5))
                .recordStats()
                .build();
    }
}
```

`maximumSize` 防止内存无限增长；本地 TTL 应根据可接受的陈旧时间设置，通常比 Redis TTL 短。

### 10.4 L2 读取 Bean

把 `@Cacheable` 放到另一个 Spring Bean，避免同类自调用绕过代理：

```java
package com.example.site;

import lombok.RequiredArgsConstructor;
import org.springframework.cache.annotation.Cacheable;
import org.springframework.stereotype.Service;

@Service
@RequiredArgsConstructor
public class SiteRedisReader {

    public static final String CACHE_NAME = "site";

    private final SiteRepository siteRepository;

    @Cacheable(
        cacheNames = CACHE_NAME,
        key = "#id",
        unless = "#result == null"
    )
    public Site getSite(Long id) {
        return siteRepository.findById(id).orElse(null);
    }
}
```

### 10.5 L1 -> L2 -> DB 查询门面

```java
package com.example.site;

import com.github.benmanes.caffeine.cache.Cache;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;

@Service
@RequiredArgsConstructor
public class SiteQueryService {

    private final Cache<Long, Site> siteLocalCache;
    private final SiteRedisReader siteRedisReader;

    public Site getSite(Long id) {
        if (id == null || id <= 0) {
            throw new IllegalArgumentException("invalid site id");
        }
        return siteLocalCache.get(id, siteRedisReader::getSite);
    }
}
```

链路：

```text
请求 -> Caffeine 命中 -> 返回
              未命中
              -> Spring Cache / Redis 命中 -> 回填 Caffeine -> 返回
                                      未命中
                                      -> MySQL -> 写 Redis -> 写 Caffeine -> 返回
```

如果数据库不存在该记录，上例不会把 `null` 放入 Redis，Caffeine 也不会保存 `null`，因此恶意查询仍可能穿透；第 12 章给出处理方式。

---

## 11. 二级缓存写路径与 Pub/Sub 监听

### 11.1 为什么单靠 `@CacheEvict` 不够

`@CacheEvict` 可以删除共享 Redis，但每台应用实例仍有自己的 Caffeine：

```text
应用 1 Caffeine: site 1001 = 旧值
应用 2 Caffeine: site 1001 = 旧值
Redis:            site 1001 = 已删除
```

应用 1/2 若继续命中 L1，就不会访问 Redis。因此必须广播 L1 失效事件，或接受很短的 L1 TTL。

### 11.2 一个清晰的手动编排方案

对二级缓存，推荐把提交后操作集中到一个失效器中，按顺序执行：

```text
数据库提交成功
  -> 删除 Redis L2
  -> 删除当前 JVM 的 Caffeine L1
  -> 发布失效消息
  -> 其他 JVM 收到消息后删除自己的 L1
```

这里直接使用 `StringRedisTemplate`，因此不要误以为 `transactionAware()` 会处理它；事务时机由 `AfterCommit.run(...)` 显式保证。

事件模型：

```java
package com.example.site;

public record SiteCacheInvalidationEvent(Long siteId) {
}
```

失效器：

```java
package com.example.site;

import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.github.benmanes.caffeine.cache.Cache;
import lombok.RequiredArgsConstructor;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.stereotype.Component;

@Component
@RequiredArgsConstructor
public class SiteCacheInvalidator {

    public static final String CHANNEL = "cache:invalidation:site";

    private final Cache<Long, Site> siteLocalCache;
    private final StringRedisTemplate stringRedisTemplate;
    private final ObjectMapper objectMapper;

    public void invalidate(Long siteId) {
        String redisKey = SiteRedisReader.CACHE_NAME + "::" + siteId;

        // 先删除共享 L2，避免其他节点收到通知后又从旧 L2 回填 L1。
        stringRedisTemplate.delete(redisKey);
        siteLocalCache.invalidate(siteId);

        try {
            String message = objectMapper.writeValueAsString(
                    new SiteCacheInvalidationEvent(siteId));
            stringRedisTemplate.convertAndSend(CHANNEL, message);
        } catch (JsonProcessingException ex) {
            throw new IllegalStateException("serialize cache event failed", ex);
        }
    }
}
```

这里假设 Spring Data Redis 使用默认 `cacheName::key` 前缀，且 `StringRedisTemplate` 使用字符串 Key 序列化。若项目自定义了前缀或 Key 序列化，必须统一封装 Key 生成规则，不能手写不同格式。

写服务：

```java
package com.example.site;

import com.example.tx.AfterCommit;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@RequiredArgsConstructor
public class SiteCommandService {

    private final SiteRepository siteRepository;
    private final SiteCacheInvalidator siteCacheInvalidator;

    @Transactional
    public void updateSite(Long id, String name) {
        int affected = siteRepository.updateName(id, name);
        if (affected != 1) {
            throw new IllegalStateException("site not found: " + id);
        }

        AfterCommit.run(() -> siteCacheInvalidator.invalidate(id));
    }
}
```

### 11.3 Redis 监听容器

```java
package com.example.site;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.listener.ChannelTopic;
import org.springframework.data.redis.listener.RedisMessageListenerContainer;

@Configuration
public class SiteCacheMessageConfig {

    @Bean
    public RedisMessageListenerContainer redisMessageListenerContainer(
            RedisConnectionFactory connectionFactory,
            SiteCacheInvalidationListener listener) {

        RedisMessageListenerContainer container =
                new RedisMessageListenerContainer();
        container.setConnectionFactory(connectionFactory);
        container.addMessageListener(
                listener,
                new ChannelTopic(SiteCacheInvalidator.CHANNEL));
        return container;
    }
}
```

监听器：

```java
package com.example.site;

import java.nio.charset.StandardCharsets;

import com.fasterxml.jackson.databind.ObjectMapper;
import com.github.benmanes.caffeine.cache.Cache;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.data.redis.connection.Message;
import org.springframework.data.redis.connection.MessageListener;
import org.springframework.stereotype.Component;

@Slf4j
@Component
@RequiredArgsConstructor
public class SiteCacheInvalidationListener implements MessageListener {

    private final Cache<Long, Site> siteLocalCache;
    private final ObjectMapper objectMapper;

    @Override
    public void onMessage(Message message, byte[] pattern) {
        try {
            String json = new String(
                    message.getBody(), StandardCharsets.UTF_8);
            SiteCacheInvalidationEvent event = objectMapper.readValue(
                    json, SiteCacheInvalidationEvent.class);
            siteLocalCache.invalidate(event.siteId());
        } catch (Exception ex) {
            log.error("handle site cache invalidation failed", ex);
        }
    }
}
```

失效操作天然幂等，同一消息处理多次也没有问题。

### 11.4 Pub/Sub 的可靠性边界

Redis Pub/Sub 是最多一次投递：订阅者断线或处理失败时，消息不会自动补发。因此必须至少有以下兜底：

- Caffeine 设置较短 TTL 和容量上限；
- Redis L2 也设置 TTL；
- 监听失败、连接断开有日志和指标；
- 需要可靠投递时改用 Redis Streams、消息队列或数据库 Outbox；
- 对强一致数据不要依赖本地缓存。

### 11.5 二级缓存还有两个并发窗口

1. 一个线程正在加载旧值，另一个线程刚执行 `invalidate`，前者之后仍可能把旧值写回 L1。
2. Pub/Sub 通知到达前，其他节点仍可能短暂命中旧 L1。

解决方法包括版本号、按 Key 串行化加载/失效、极短 L1 TTL，或对强一致查询绕过 L1。方案复杂度应与业务损失匹配。

---

## 12. 缓存穿透、击穿、雪崩

### 12.1 缓存穿透

定义：查询的数据既不在缓存，也不在数据库，请求反复落到数据库。

常见原因：恶意随机 ID、参数越界、已删除数据被高频查询。

治理：

1. 接口层校验参数、鉴权和限流。
2. 缓存空值或特殊占位符，并设置较短 TTL。
3. 使用 Bloom Filter 预判“一定不存在”；注意它可能误判存在，但不会把真实存在判断为不存在。
4. 删除数据时同步维护过滤器策略，或使用可删除过滤结构。

空值缓存不能直接使用上例的 `unless = "#result == null"`；需要用包装对象表达“存在/不存在”，或手动写入短 TTL 占位符。

### 12.2 缓存击穿

定义：一个热点 Key 过期或被删除，大量并发同时回源数据库。

治理：

- 单机内用 Caffeine `get(key, loader)` 合并同 Key 加载；
- 多实例使用按 Key 的分布式互斥锁，并设置租约、唯一令牌和安全解锁；
- 逻辑过期：先返回旧值，由一个线程异步刷新；
- 热点预热、提前刷新、合理永不过期加后台更新；
- 限流、降级和请求合并。

`@Cacheable(sync = true)` 可提示缓存提供者同步同 Key 加载，但能力取决于实现，而且只能解决使用同一缓存实现看到的并发，不能想当然地等价于跨 JVM 分布式锁。

### 12.3 缓存雪崩

定义：大量 Key 同时过期，或 Redis 整体不可用，海量请求一起进入数据库。

治理：

1. TTL 加随机抖动，避免同一时间集中失效。
2. 热点数据分批预热。
3. Redis 部署高可用并监控内存、延迟、连接和复制。
4. 应用侧限流、熔断、降级、隔离数据库连接池。
5. 使用 Caffeine 等 L1 缓冲，但要接受一致性代价。
6. 设计 Redis 故障演练，确认数据库不会被瞬时流量压垮。

### 12.4 对比记忆

| 问题 | 核心画面 | 关键词 |
|---|---|---|
| 穿透 | 查一个永远不存在的数据 | 空值、Bloom、参数校验 |
| 击穿 | 一个热点 Key 突然失效 | 互斥、单飞、逻辑过期 |
| 雪崩 | 大批 Key 或整个 Redis 同时失效 | TTL 抖动、HA、限流降级 |

---

## 13. 一套完整的更新时序

### 13.1 只使用 Spring Cache + Redis

```text
@Transactional + @CacheEvict
  -> UPDATE MySQL
  -> transactionAware 登记 Redis 删除
  -> COMMIT
  -> 删除 Redis
```

适用：没有 Caffeine、没有额外发布动作，能够接受最终一致。

### 13.2 Caffeine + Redis + Pub/Sub

```text
@Transactional
  -> UPDATE MySQL
  -> 登记 afterCommit
  -> COMMIT
  -> 删除 Redis L2
  -> 删除当前节点 Caffeine L1
  -> 发布失效事件
  -> 其他节点删除各自 L1
```

适用：高频读取、可接受短暂最终一致，并有 TTL 与失败兜底。

不要在同一个写方法里既用 `@CacheEvict`，又手动删除同一个 Redis Key，却没有明确说明顺序和目的。重复删除虽常常无害，却会让提交后回调顺序、监控和故障排查变得混乱。

---

## 14. 面试追问与参考回答

### 14.1 MySQL

**Q1：主从复制完整链路是什么？**  
A：主库把事务变更写入 binlog；副本接收线程拉取事件写入 relay log；副本应用线程重放事件更新存储引擎。默认通常异步，所以可能存在复制延迟。

**Q2：GTID 的价值是什么？**  
A：用全局事务标识代替手工维护文件位点，副本可自动判断缺少哪些事务，简化复制配置和切换；它不消除延迟，也不负责自动选主。

**Q3：为什么刚写完从库读不到？**  
A：主库提交成功与副本应用完成不是同一时刻。强一致的写后读应走主库，或等待副本追平并设置超时。

**Q4：主从复制能代替备份吗？**  
A：不能。误删和错误 DDL 也会复制过去，还需要独立备份、时间点恢复和恢复演练。

**Q5：如何处理主从延迟？**  
A：先优化大事务、慢 SQL 和副本资源，再按业务把关键读路由主库；监控复制进度，延迟过高就摘除副本，必要时按 GTID 等待。

### 14.2 Nginx 与登录态

**Q6：两台 Nginx 为什么还会有单点？**  
A：如果客户端只知道其中一个固定 IP，另一台不会自动接管。前面还需要 VIP、云 LB 或其他入口切换机制。

**Q7：负载均衡后 Session 怎么处理？**  
A：不要只依赖实例内存。可用 Spring Session + Redis 共享 Session，或使用无状态 JWT；如果 JWT 要支持主动注销，再用 Redis 保存 `jti` 或黑名单状态。

**Q8：为什么不推荐只用粘性会话？**  
A：它会造成负载倾斜，实例故障时本机 Session 仍丢失，而且扩缩容和发布更复杂，只适合作为特定场景的补充。

### 14.3 Spring Cache

**Q9：`value` 和 `key` 有什么区别？**  
A：`value/cacheNames` 选择缓存区域，通常是稳定分类；`key` 定位区域内条目，并支持基于参数的 SpEL。默认 Redis Key 常见形式是 `cacheName::key`。

**Q10：`value` 只能写一个词吗？**  
A：不能这么说。它可以是较长字符串，也可以包含冒号；只是动态参数通常应写在 `key` 中。一个注解还可以声明多个缓存区域。

**Q11：`@Cacheable` 的调用链是什么？**  
A：调用先经过 Spring AOP 的缓存拦截器，计算缓存区域和 Key；命中直接返回，未命中才执行目标方法并回填。类内自调用常会绕过代理。

**Q12：`@CacheEvict` 默认何时执行？**  
A：默认在方法正常完成后发起失效；这不天然等于数据库事务已成功提交。配合事务感知 CacheManager 才能把常规删除推迟到成功提交后。

### 14.4 事务与一致性

**Q13：`afterCommit()` 是异步吗？**  
A：不是。它是事务成功提交后的生命周期回调，默认仍在当前线程执行。要异步需显式配置异步执行，并单独保证可靠性。

**Q14：用了 `transactionAware()` 就完全不需要 `afterCommit()` 吗？**  
A：只有当动作全部通过该 Spring Cache 管理器完成时通常不需要。直接 `RedisTemplate`、Caffeine 失效和 Pub/Sub 发布不受它管理，二级缓存仍需编排。

**Q15：`transactionAware()` 能保证 MySQL 和 Redis 原子一致吗？**  
A：不能。它只调整缓存操作时机。数据库已提交后 Redis 仍可能失败，需要 TTL、重试、监控，要求更高时用 Outbox/CDC 等可靠事件机制。

**Q16：为什么更新数据库后删除缓存，而不是更新缓存？**  
A：删除让下次读按数据库真值重建，减少派生字段遗漏和并发写覆盖风险；但它仍是最终一致方案。

### 14.5 Caffeine + Redis

**Q17：`localCache.get(id, key -> ...)` 里的 `key` 是什么？**  
A：就是传入的 `id`。Lambda 参数名可以改成 `k`，也可以写成方法引用。

**Q18：`localCache.invalidate(id)` 会删除 Redis 吗？**  
A：不会，只删除当前 JVM 的 Caffeine。Redis 和其他 JVM 的本地缓存需要单独失效。

**Q19：为什么需要 Pub/Sub？**  
A：共享 Redis 被删后，其他 JVM 的 L1 仍可能是旧值。广播失效事件可让各节点删除本地 Key。

**Q20：Pub/Sub 丢消息怎么办？**  
A：Pub/Sub 是最多一次投递，所以 L1 必须有短 TTL；监听要监控。要求可靠时改用 Streams、消息队列或 Outbox，而不是声称 Pub/Sub 强一致。

**Q21：二级缓存读取顺序是什么？**  
A：先 L1 Caffeine，再 L2 Redis，最后数据库；底层命中后逐级向上回填。

### 14.6 三大缓存问题

**Q22：穿透、击穿、雪崩如何区分？**  
A：穿透是不存在的数据持续打数据库；击穿是一个热点 Key 失效；雪崩是大批 Key 或整个缓存同时失效。分别侧重空值/Bloom、互斥/逻辑过期、TTL 抖动/高可用/限流降级。

---

## 15. 项目表述模板：避免把方案说成已实现

如果没有核对源码，面试中可以这样回答：

> 当前能确认的核心方案是多实例共享 Redis，并使用 Spring Cache 管理缓存。对于 `transactionAware()`、Caffeine 二级缓存和 Pub/Sub 失效，我掌握其实现方式和一致性边界；但是否在该项目中完整落地，需要以实际配置和源码为准。我不会把设计方案直接说成线上已经实现。

核对清单：

- [ ] 是否有 `.transactionAware()`？实际注入的是不是这个 `CacheManager`？
- [ ] 写方法是否真的通过 Spring 代理进入 `@Transactional`？
- [ ] 是否存在类内自调用导致注解失效？
- [ ] Redis Key 前缀、序列化器、TTL 分别是什么？
- [ ] 是否真的有 Caffeine Bean，容量和 TTL 是多少？
- [ ] 是否真的注册了 Pub/Sub 监听容器？
- [ ] 删除顺序、发布顺序和失败重试在哪里实现？
- [ ] MySQL 是否真有副本，应用是否真做读写路由？
- [ ] Nginx 前是否有 VIP 或云 LB？
- [ ] Session 是 Redis 共享还是 JWT？

---

## 附录 A：原子符号链接发布

> **【典型实现】** 本附录对应对话较早内容的独立主题。适用于 Linux 上用版本目录 + `current` 符号链接发布静态站点或应用包。

### A.1 目录结构

```text
/srv/myapp/
├── releases/
│   ├── 20261129-120000/
│   └── 20261129-130000/
├── current -> /srv/myapp/releases/20261129-120000
└── shared/
```

不要原地覆盖 `current` 指向目录中的文件，否则用户可能在发布过程中读到新旧文件混合状态。

### A.2 同目录临时链接 + 原子重命名

```bash
set -euo pipefail

app_root=/srv/myapp
release_id=20261129-130000
release_dir="$app_root/releases/$release_id"
current_link="$app_root/current"
next_link="$app_root/.current-$release_id"

test -d "$release_dir"
test ! -e "$next_link"

ln -s "$release_dir" "$next_link"
mv -Tf "$next_link" "$current_link"
```

关键点：

- 临时链接和 `current` 放在同一文件系统、同一目录，再用 GNU `mv -T` 替换。
- 重命名切换是原子的；观察者看到旧链接或新链接，不会看到半个链接。
- 发布前先完成上传、权限、校验、配置检查和健康检查。
- 对 Java 服务，切换包后通常还要执行优雅重启或滚动发布；符号链接本身不会让已运行 JVM 自动加载新包。

### A.3 回滚

回滚不是覆盖文件，而是把 `current` 原子切回上一版本：

```bash
set -euo pipefail

app_root=/srv/myapp
rollback_release=/srv/myapp/releases/20261129-120000
rollback_link="$app_root/.rollback-current"

test -d "$rollback_release"
test ! -e "$rollback_link"

ln -s "$rollback_release" "$rollback_link"
mv -Tf "$rollback_link" "$app_root/current"
```

发布目录应不可变；数据库迁移必须向前/向后兼容，否则代码链接回滚成功也可能因数据库结构不兼容而失败。

### A.4 Nginx 静态资源注意事项

```nginx
server {
    listen 80;
    server_name static.example.com;
    root /srv/myapp/current;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

切换链接通常不需要重载 Nginx，但长期下载、打开的文件描述符和应用层缓存可能继续使用旧版本。静态资源最好使用内容哈希文件名，并让 HTML 与资源发布策略配套。

---

## 附录 B：复习用速记卡

```text
MySQL 复制：binlog -> relay log -> apply；默认异步，有延迟。
Nginx 双机：两台 Nginx 前还要 VIP/云 LB，后端状态必须共享。
共享登录态：Spring Session + Redis，或无状态 JWT。
Spring Cache：value 是区域，key 是条目；动态参数放 SpEL key。
afterCommit：提交成功后的同步回调，不是异步。
transactionAware：延迟 Cache put/evict/clear；不管 RedisTemplate/Caffeine/PubSub。
Cache Aside：读缓存，miss 读库回填；写库提交后删缓存。
二级缓存：Caffeine L1 -> Redis L2 -> DB。
跨节点失效：删 L2 + 本机 L1 + 广播其他 L1；Pub/Sub 会丢消息，TTL 兜底。
穿透：查不存在；击穿：热点 Key；雪崩：大面积失效。
```

---

## 参考资料

以下用于校正概念边界；具体项目仍以锁定版本文档和源码为准。

1. Spring Framework：Declarative Annotation-based Caching  
   <https://docs.spring.io/spring-framework/reference/integration/cache/annotations.html>
2. Spring Framework：`TransactionAwareCacheDecorator` API  
   <https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/cache/transaction/TransactionAwareCacheDecorator.html>
3. Spring Data Redis：Redis Cache  
   <https://docs.spring.io/spring-data/redis/reference/redis/redis-cache.html>
4. MySQL 8.4 Reference Manual：Replication  
   <https://dev.mysql.com/doc/refman/8.4/en/replication.html>
5. MySQL 8.4 Reference Manual：GTID  
   <https://dev.mysql.com/doc/refman/8.4/en/replication-gtids.html>
6. Nginx：HTTP Proxy Module  
   <https://nginx.org/en/docs/http/ngx_http_proxy_module.html>
7. Caffeine Wiki：Population / Eviction  
   <https://github.com/ben-manes/caffeine/wiki/Population>  
   <https://github.com/ben-manes/caffeine/wiki/Eviction>
8. Redis：Pub/Sub delivery semantics  
   <https://redis.io/docs/latest/develop/pubsub/>

