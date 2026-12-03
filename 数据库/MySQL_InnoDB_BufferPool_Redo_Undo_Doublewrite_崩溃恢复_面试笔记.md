# MySQL InnoDB：Buffer Pool、Redo Log、Undo Log、Doublewrite Buffer 与崩溃恢复

> 面向 Java 后端面试复习。本文以《150道 MySQL+Redis 面试题—小林 coding v2.0》中 Doublewrite 小节和相关 UPDATE 流程为基础，并结合前序问答进行勘误与补充。
>
> **版本提示**：核心原理相对稳定，但页大小、Doublewrite 的物理位置与文件组织、刷盘策略、配置项和恢复实现细节会随 MySQL 版本、操作系统、文件系统、存储设备及配置变化。文中的默认值和实现示例主要参照 MySQL 8.4；面试时应先讲稳定原理，再说明版本差异。

---

## 1. 先建立总图：谁保存“页”，谁保存“变化”

| 组件 | 主要位置 | 主要保存什么 | 主要作用 | 崩溃后是否还在 |
|---|---|---|---|---|
| Buffer Pool | 内存 | 按需缓存的**完整 InnoDB 页**及其管理信息；包括数据页、索引页、Undo 页等 | 减少磁盘 I/O；查询和修改主要在内存页上进行 | 不在，内存内容丢失 |
| Redo Log Buffer | 内存 | 尚未刷入 Redo 文件的重做日志记录 | 聚合 Redo 写入 | 不在 |
| Redo Log | 磁盘 | 能够重做底层页修改的日志记录，并由 LSN 串联 | WAL、持久性、崩溃后的前滚恢复 | 在，前提是已按配置真正持久化 |
| Undo Log | Undo 页/Undo 表空间 | 回滚某次记录修改、构造旧版本所需的信息 | 事务回滚、MVCC 一致性读；崩溃时可用于回滚未完成事务 | 已持久化部分仍在；普通 Undo 页自身的修改通常也受 Redo 保护 |
| Doublewrite 区域 | 持久化存储；新版本通常为专用 Doublewrite 文件 | 最近准备写回数据文件的**完整页副本** | 在正式表空间页发生 torn page 时提供完整基线副本 | 已完成写入并刷新的副本仍在 |
| 表空间数据文件 | 磁盘，如 `.ibd`、系统表空间等 | 正式持久化的数据页、索引页及其他 InnoDB 页 | 数据的长期存储 | 在，但崩溃瞬间可能是旧页、新页或撕裂页 |

一句话区分：

- **Buffer Pool、Doublewrite、表空间数据文件**以“页映像”为核心。
- **Redo、Undo**以“恢复某种变化所需的信息”为核心，但二者方向和用途不同。
- Redo 不是 SQL 文本日志，也不能简单概括为“每行做了什么”；它记录的是 InnoDB 能够据此重做页修改的底层日志记录。

---

## 2. Buffer Pool：按需缓存完整数据页，不是全量数据库

### 2.1 为什么缓存完整页，而不是只缓存被修改的字段

InnoDB 以页为基本的存储、读取、缓存和刷写单位。常见默认页大小是 16 KiB，但可由构建/初始化配置决定，不能把 16 KiB 当成所有实例永远不变的值。

假设执行：

```sql
SELECT * FROM user WHERE id = 100;
```

InnoDB 通过 B+ 树定位到目标记录所在的索引页。如果该页不在 Buffer Pool 中，就把**整个页**读入某个页框，再在页内查找记录。它不会只把 `id = 100` 这一行孤立地读入内存，因为页中还包含页头、槽目录、相邻记录、事务相关信息等结构。

因此，Buffer Pool 中的页可能是：

- 与磁盘一致的**干净页**；
- 已在内存中修改、尚未写回正式数据文件的**脏页**；
- 查询或预读加载、但从未修改过的页。

### 2.2 Buffer Pool 不是数据库完整副本

例如数据库文件共 500 GiB，而 Buffer Pool 为 16 GiB，内存中只能保留当前工作集的一部分页：

```text
磁盘表空间：完整持久化数据（大量页）
                 │ 按需读取 / 预读
                 ▼
Buffer Pool：当前缓存的一部分完整页
```

- **命中（hit）**：页已在 Buffer Pool，直接访问内存页。
- **未命中（miss）**：InnoDB 发起文件 I/O，把目标页读入 Buffer Pool。
- 空间不足时，InnoDB 通过改进的 LRU 等机制选择可复用页框：干净页可直接淘汰；脏页通常需要先写回，才能安全复用。
- InnoDB 也可能进行 read-ahead，因此并非只有当前 SQL 精确请求的页才会进入 Buffer Pool。

### 2.3 Buffer Pool miss 与 OS page fault 不是一回事

二者都有“所需内容不在当前快速存储层，于是按需加载”的思想，但属于不同层次。

| 对比项 | InnoDB Buffer Pool miss | OS page fault（缺页异常） |
|---|---|---|
| 管理者 | InnoDB 存储引擎 | 操作系统虚拟内存子系统 |
| 管理对象 | 数据库页 | 进程虚拟地址对应的内存页 |
| 典型触发 | InnoDB 查找页缓存时发现目标页不在其中 | CPU 访问的虚拟页当前无有效物理页映射或权限不满足 |
| 处理方式 | InnoDB 通过文件 I/O 读取表空间页，可能等待 I/O | CPU 陷入内核，由 OS 建立映射、从文件/交换区载入或报错 |
| 页大小 | 由 InnoDB 页大小决定，常见为 16 KiB | 由平台决定，常见基础页为 4 KiB，也可能有大页等 |

注意：InnoDB 发起 I/O 后，操作系统是否还经过文件页缓存，取决于 `innodb_flush_method`、平台和具体 I/O 路径。这不改变 Buffer Pool miss 与 CPU page fault 是两个机制的事实。

---

## 3. 一次 UPDATE 中，Buffer Pool、Redo、Undo 分别发生什么

以这条语句为例：

```sql
UPDATE user SET age = 21 WHERE id = 1;
```

下面描述的是便于面试理解的主干流程；锁、二级索引、Change Buffer、binlog 两阶段提交、组提交等细节按场景另行展开。

```mermaid
flowchart TD
    A[执行 UPDATE] --> B{目标页在 Buffer Pool?}
    B -- 否 --> C[从表空间按页读入 Buffer Pool]
    B -- 是 --> D[定位并锁定目标记录]
    C --> D
    D --> E[生成回滚/MVCC 所需的 Undo 记录]
    E --> F[修改 Buffer Pool 中的完整页]
    F --> G[生成对应的 Redo 日志记录]
    G --> H[数据页与相关 Undo 页成为脏页]
    H --> I[事务提交时按配置持久化 Redo]
    I --> J[数据脏页可在之后由后台线程刷盘]
    J --> K[先写并持久化 Doublewrite 副本]
    K --> L[再写正式表空间位置]
```

### 3.1 Buffer Pool 的变化

目标页先被完整地放在 Buffer Pool 中。`age` 从 20 改成 21 后，页仍是一个完整页，只是内容和页内 LSN 等元数据发生变化，并被标记为脏页。

```text
正式 .ibd 页：age = 20（可能暂时仍是旧值）
Buffer Pool 页：age = 21（脏页）
```

### 3.2 Undo 的变化

对 UPDATE/DELETE，Undo 记录包含将聚簇索引记录恢复到更早版本所需的信息。它主要服务于：

1. 当前事务失败或显式 `ROLLBACK` 时撤销修改；
2. MVCC 一致性读根据 Read View 沿版本链构造可见旧版本；
3. 崩溃恢复时，对崩溃瞬间仍未完成的事务进行回滚。

Undo 不是“把整页再备份一遍”。Undo 记录写在 Undo 页中；普通持久化表的 Undo 页被修改后，这些页的变化本身也通常会产生 Redo，以保证 Undo 信息可恢复。

### 3.3 Redo 的变化

对数据页、Undo 页等持久化页的修改，会生成能让 InnoDB 重做这些底层变化的 Redo 记录：

- 先进入 Redo Log Buffer；
- 随后写入 Redo 文件，并按照提交策略、组提交等机制刷到持久化介质；
- Redo 记录通过递增的 **LSN（Log Sequence Number）**组织。

Redo 的表述应是“物理为主、带有一定逻辑含义的页级重做日志”，而不是以下任一错误说法：

- “Redo 就保存原 SQL”；
- “Redo 只按行记录新值”；
- “Redo 每次都存一整个 16 KiB 页”；
- “Redo 一定以 512 B 原子写入，所以绝不会损坏”。

具体的 Redo 块格式、校验、写入粒度和原子性依赖 MySQL 版本与 I/O 栈，面试不应把某个历史实现数字说成永恒保证。

### 3.4 提交不等于马上刷数据页

事务提交时，InnoDB 通常只需根据配置确保必要的日志持久化，不要求目标数据页同步写回 `.ibd`。默认耐久配置下，已提交修改即使只存在于已持久化 Redo、尚未进入正式数据页，也能在重启时恢复。

但“提交一定不丢”仍依赖：

- `innodb_flush_log_at_trx_commit` 等配置；
- 如果启用 binlog，还涉及 binlog 与 Redo 的协调；
- 操作系统、文件系统、磁盘控制器是否正确兑现 flush/FUA 等持久化语义；
- 存储设备没有发生超出崩溃恢复设计范围的物理损坏。

---

## 4. 脏页、刷盘、WAL 与 Checkpoint

### 4.1 什么是脏页

Buffer Pool 页被修改后，其内容比正式表空间中的对应页更新，这个内存页就是脏页。脏页可能因以下原因刷盘：

- 后台页清理线程按刷新列表推进；
- Checkpoint 需要推进；
- Buffer Pool 需要回收页框；
- 正常关闭等其他时机。

### 4.2 WAL 的核心约束

**WAL（Write-Ahead Logging）要求：在某个脏数据页写入正式数据文件前，能重做该页修改所需的 Redo 必须先达到要求的持久化位置。**

这解决的是：数据页尚未写回或只写回旧版本时，如何用已持久化日志把修改重新做出来。

```text
先：持久化对应 Redo
后：允许把脏数据页写回表空间
```

WAL 不等于 Doublewrite：

- WAL 让“旧的但完整的页 + Redo”可以前滚到新状态；
- Doublewrite 让“正式页被撕裂”时仍能先得到一个完整页基线。

### 4.3 Checkpoint 的意义

Checkpoint 表示：在某个 LSN 之前，恢复所需的页修改已经有足够进展，旧 Redo 空间可逐步回收复用。崩溃恢复通常从最近有效 Checkpoint LSN 附近开始扫描，而不是从 Redo 文件诞生之初把所有日志无条件重放。

---

## 5. 数据页撕裂（torn page）是什么

### 5.1 成因

InnoDB 一次要写回的是一个完整数据库页，例如常见的 16 KiB。但从 MySQL 到真正的稳定介质之间还有文件系统、OS、块层、控制器、磁盘固件等多层。一次数据库页写入可能由底层拆分、合并、缓存或重排；崩溃、断电或 I/O 故障可能使正式位置只落下部分新内容。

结果可能是：

```text
正式页 = 一部分旧内容 + 一部分新内容
```

这种既不是完整旧页、也不是完整新页的状态就是页撕裂。InnoDB 可通过页校验、页号、页 LSN 等信息发现某些不一致。

### 5.2 不要把成因机械说成“四个 4 KiB 页”

题库用“默认 16 KiB InnoDB 页与常见 4 KiB OS 页”解释非原子写，适合帮助入门，但面试中应补充：

- 不能断言每个 16 KiB 数据页写入在所有平台上都**严格拆成四次 4 KiB 写**；
- OS 页大小、文件系统块大小、扇区大小、设备原子写单元和实际 I/O 请求并不是同一个概念；
- 即使某次系统调用请求 16 KiB，也不代表整个 I/O 栈对这 16 KiB 提供断电原子性；
- 页大小、直接 I/O、原子写能力等都可能改变实际路径。

真正稳定的结论是：**数据库页写入可能大于底层可保证的原子持久化单元，因此存在部分写风险。**

---

## 6. Doublewrite：先持久化完整副本，再覆盖正式页

### 6.1 稳定的逻辑顺序

```mermaid
flowchart LR
    A[Buffer Pool 中的完整脏页] --> B[写入 Doublewrite 持久化区域]
    B --> C[等待该阶段写入/刷新完成]
    C --> D[写到表空间正式位置]
    D --> E[正式页写入完成]
```

关键顺序：

1. 收集准备刷新的完整脏页；
2. 将页写入 Doublewrite 持久化区域；
3. **确认 Doublewrite 阶段完成并持久化**；
4. 才把这些页写到各自在表空间中的正式位置。

所以系统始终力图保持至少一个可用基线：

- Doublewrite 未完成时，正式数据页尚未因这轮刷写而被覆盖，旧页仍应完整；
- Doublewrite 已完成后，即使正式页写坏，也已有完整新页副本可修复。

### 6.2 “Buffer”不代表它只在内存

Doublewrite 过程可能有内存中的暂存/批处理结构，但其防崩溃价值来自**已持久化的 Doublewrite 页副本**。只存在于内存的副本在断电后没有恢复价值。

### 6.3 Doublewrite 区域不等于独立物理磁盘

Doublewrite 描述的是逻辑/文件区域和写入协议，不保证它与 `.ibd` 位于不同物理盘。两者完全可能落在同一块设备上。它主要防的是覆盖正式页时的部分写，而不是提供磁盘级冗余。

因此它不能替代：

- 全量/增量备份；
- 主从复制或多副本；
- 存储介质故障保护；
- 异地灾备。

### 6.4 版本差异：不要死记“共享表空间中的约 2 MiB”

老资料常描述“内存中的约 2 MiB Doublewrite Buffer，成批顺序写入系统表空间，再随机写 `.ibd`”。这是理解经典实现的有用框架，但不是所有版本都完全如此。

在较新的 MySQL 8.x 中，Doublewrite 使用专用文件，并有 `innodb_doublewrite_dir`、`innodb_doublewrite_files`、`innodb_doublewrite_pages` 等相关配置；文件和缓冲组织还与 Buffer Pool 实例、flush list/LRU list 刷新有关。面试优先讲“先把完整页副本持久化，再写正式位置”，除非面试官明确追问特定版本。

---

## 7. 四类核心崩溃场景

假设：

- 正式表空间原页为完整旧页 **A**；
- Buffer Pool 中修改后页为完整新页 **B**；
- 能产生 B 的必要 Redo 已满足 WAL 的持久化要求。

### 场景 1：Doublewrite 写入过程中中断

```text
Doublewrite：B 的副本不完整或该批次未完成持久化
正式表空间：A，尚未开始本轮覆盖
```

恢复思路：

1. 不把不完整/无效的 Doublewrite 副本当作可靠页；
2. 使用正式表空间中仍完整的旧页 A；
3. 从最近 Checkpoint 开始分析 Redo；
4. 根据页状态、页 LSN 和日志有效性，只应用该页尚未包含的相关 Redo，把 A 前滚到应有状态。

重点：**Doublewrite 自己不必永远写不坏。写它时中断，本轮尚未去覆盖正式页，旧基线仍在。**

### 场景 2：Doublewrite 已完成，但正式页尚未写

```text
Doublewrite：完整 B
正式表空间：完整 A
```

此时两个基线都完整。恢复实现可根据校验、页 LSN 和 Redo 状态判断使用何者；即使从 A 出发，也可应用必要 Redo 前滚。不能机械地说“只要 Doublewrite 有 B，就一定无条件覆盖 A”。

### 场景 3：Doublewrite 已完成，正式页只写了一部分

```text
Doublewrite：完整 B
正式表空间：A/B 混合的撕裂页
```

这是 Doublewrite 的核心用例：

1. 恢复时发现正式页校验、页结构或相关信息异常；
2. 从 Doublewrite 找到对应的完整页副本 B；
3. 用 B 修复正式页，先恢复一个结构完整的基线；
4. 再依据页 LSN、Checkpoint LSN 和有效 Redo，只补做 B 尚未包含的更新。

### 场景 4：正式页已经完整写完

```text
Doublewrite：完整 B
正式表空间：完整 B
```

恢复时正式页可通过校验，页 LSN 也表明其已包含相应修改。与该页相比不更新的 Redo 不需要再次产生效果；如果还有更新的有效 Redo，则继续应用。

### 场景汇总

| 崩溃点 | Doublewrite | 正式页 | 主要恢复基线 | 后续动作 |
|---|---|---|---|---|
| 写 Doublewrite 前/内存暂存阶段 | 无有效新副本 | 完整 A | A | 按页 LSN 等应用必要 Redo |
| Doublewrite 写入中断 | 可能不完整 | 完整 A | A | 忽略无效副本，按需 Redo |
| Doublewrite 完成、正式页未写 | 完整 B | 完整 A | A 或 B，依实现判断 | 按页状态与 LSN 补做 Redo |
| 正式页写到一半 | 完整 B | 撕裂 | B | 先修页，再按需 Redo |
| 正式页写完 | 完整 B | 完整 B | 正式页 B | 仅应用更后的必要 Redo |

### 超出保证范围的情况

如果 Doublewrite 副本和正式页都因介质损坏、固件错误或虚假 flush 语义而不可用，Doublewrite 无法凭空恢复数据。这时要依赖备份、复制、存储冗余或时间点恢复。

---

## 8. Redo 为什么不能代替 Doublewrite

### 8.1 Redo 通常是“修改描述”，不是通用的完整页镜像

Redo 的优势是体积相对小、顺序追加，可把一个**结构完整的较旧页**重做到较新状态。但如果正式页已经撕裂：

- 某些本应保留的旧字节已经丢失；
- 页头、槽目录或记录结构可能互相不一致；
- Redo 只描述本次变更，并不一定包含重建整个页所需的全部原始内容。

在损坏基线上机械重放增量修改，未必能得到正确完整页。

### 8.2 Doublewrite 与 Redo 是“先修底座，再补变化”

```text
撕裂正式页
   │
   ├─ Doublewrite：提供完整页副本，修复可用基线
   │
   └─ Redo：从该基线继续应用尚未体现在页中的修改
```

精炼面试回答：

> Redo 解决“修改还没写到数据页怎么办”，Doublewrite 解决“数据页写到一半，连可重放的完整基线都坏了怎么办”。Redo 通常不是全页备份，无法普遍从 torn page 推导出丢失的所有字节，所以两者不能互相替代。

补充：某些特殊页/压缩页操作可能在 Redo 中记录更多甚至页映像相关信息，这是具体实现优化，不能据此推导出“Redo 普遍等价于完整页备份”。

---

## 9. 崩溃恢复：不是对所有 Redo 无条件重放

可把 InnoDB 崩溃恢复理解为以下主线：

```mermaid
flowchart TD
    A[MySQL 重启] --> B[发现相关表空间]
    B --> C[定位最近有效 Checkpoint LSN]
    C --> D[扫描并验证后续完整 Redo 记录组]
    D --> E{目标正式页是否撕裂/不可用?}
    E -- 是 --> F[用有效 Doublewrite 副本修复完整基线]
    E -- 否 --> G[读取有效正式页]
    F --> H[比较页 LSN 与待应用 Redo]
    G --> H
    H --> I[只应用页面尚未包含的有效修改]
    I --> J[识别崩溃时未完成的事务]
    J --> K[必要时利用 Undo 回滚这些事务]
    K --> L[Change Buffer merge / Purge 等继续运行]
```

关键点：

1. 恢复从最近有效 Checkpoint 附近开始，不扫描“历史上所有 Redo”。
2. 只处理校验和结构有效的完整日志记录组；损坏或不完整尾部不会被当作任意有效修改。
3. 对具体页，要结合页校验、页 LSN、日志 LSN 等判断该修改是否已体现在页中。
4. Doublewrite 先解决撕裂页的完整基线问题；Redo 再做前滚。
5. 前滚可能会恢复崩溃前已经写入页的未提交事务修改，之后再识别并回滚未完成事务。这体现了 Redo 与 Undo 的分工。
6. Undo 回滚不是“所有崩溃恢复必有的固定最后一步”：如果崩溃时没有需回滚的未完成事务，就没有对应工作；而且 Change Buffer merge、Purge 等任务也可能在恢复后与正常服务并行继续。

### 页 LSN 的直觉

可以把页 LSN 理解为“该页已经包含到哪个日志进度”的重要标记：

- 若某条 Redo 的 LSN 不比页中已体现的进度更新，通常无需再补做；
- 若 Redo 更新，并且日志记录有效、对象匹配，则需要应用；
- 如果页本身撕裂或校验失败，不能只信页 LSN，需先从 Doublewrite 等来源恢复完整页。

实际恢复判断比这段伪规则更复杂，但它足以纠正“把所有日志从头到尾无条件执行一遍”的误解。

---

## 10. Redo、Undo、Doublewrite 到底各自恢复什么

| 机制 | 面向的问题 | 恢复方向 | 需要的关键前提 | 不能替代什么 |
|---|---|---|---|---|
| Redo | 页是旧的，修改尚未完全进入正式数据文件 | **前滚**：重做已记录的页修改 | 有效 Redo；通常需要结构完整的页基线 | 不能普遍修复撕裂页；不能替代 Undo 回滚语义 |
| Undo | 事务要撤销；一致性读要看旧版本 | **后退/构造旧版本** | 可用 Undo 记录和事务/MVCC 元数据 | 不能保证已提交事务持久性；不能作为全页副本 |
| Doublewrite | 正式页在刷写时发生部分写 | **修复基线页**：用完整页副本替换撕裂页 | Doublewrite 中存在对应的有效完整副本 | 不能判断事务提交语义；不能代替 Redo/Undo；不能代替备份 |

记忆口令：

> **Redo 补新变化，Undo 撤销/看旧版本，Doublewrite 修完整页底座。**

---

## 11. 常见误区与纠正

### 误区 1：Buffer Pool 保存全量数据库

错。它是容量有限的页缓存，只保存当前工作集和预读进入的一部分完整页。

### 误区 2：Buffer Pool 只保存被修改的字段

错。修改发生在完整页的内存副本上；字段只是页中的一小部分。

### 误区 3：Buffer Pool miss 就是操作系统缺页中断

错。前者是 InnoDB 缓存未命中并发起文件 I/O，后者是 CPU/OS 虚拟内存机制。可以类比，不能等同。

### 误区 4：Redo 记录 SQL 或逐行操作

不严谨。Redo 记录能够重做 InnoDB 底层页变化的信息，不是 SQL 文本日志；也不能把复杂页操作统统简化成“某行从 X 改成 Y”。

### 误区 5：Redo 一定按 512 B 原子落盘

错。日志块格式、扇区/块大小、写入与刷盘语义会随版本和平台变化。InnoDB 有校验和恢复协议，但不应把某个数字描述为跨版本、跨设备的绝对原子保证。

### 误区 6：16 KiB 页必然拆成四个 4 KiB OS 页写入

错。该说法只是解释风险的教学模型。真实拆分取决于 OS、文件系统、I/O 模式、设备和请求合并等因素。

### 误区 7：Doublewrite 区域一定在另一块物理磁盘

错。它可能只是同一设备上的专用文件/区域。它提供写入顺序与完整页副本，不天然提供设备级冗余。

### 误区 8：Doublewrite 保证一批页“要么全写，要么全不写”

不够准确。它不是数据库事务的原子提交机制，也不保证一批业务修改整体原子。它的核心是：对可能被部分写坏的正式页，提供可用于恢复的完整页副本。

### 误区 9：事务提交时必须把数据页刷进 `.ibd`

错。WAL 允许先持久化日志，数据脏页稍后刷回。是否达到业务期望的持久性还取决于配置和存储语义。

### 误区 10：恢复时把所有 Redo 无条件重放

错。恢复从 Checkpoint 附近开始，验证日志完整性，并结合页 LSN 等只应用需要的 Redo。

### 误区 11：Undo 是每次崩溃恢复的固定最后一步

错。Undo 主要用于事务回滚和 MVCC；崩溃后只有存在需撤销的未完成事务时才有对应回滚工作，而且恢复后还可能有 merge、purge 等后台任务。

### 误区 12：有了 Doublewrite 就不需要备份

错。Doublewrite 主要防页写一半，不防双区域同时损坏、误删、逻辑错误、勒索软件或整盘故障。

---

## 12. 面试回答模板

### 12.1 30 秒版

> InnoDB 以页为基本 I/O 单位。Buffer Pool 不是全量数据库，而是按需缓存完整数据页；更新先在 Buffer Pool 改页并产生 Undo 和 Redo，页变脏。WAL 保证脏页写回前相关 Redo 已先持久化，所以提交不要求立刻刷数据页。由于一次数据库页写入可能发生部分写，InnoDB 会先把完整页副本写入并持久化到 Doublewrite，再写正式表空间。若正式页撕裂，先用 Doublewrite 修复完整页，再按页 LSN 等应用必要 Redo。Undo 负责回滚和 MVCC，不等同于 Redo 或 Doublewrite。

### 12.2 2 分钟版

> 一条 UPDATE 首先定位记录所在页；页不在 Buffer Pool 时按页从表空间读取。InnoDB 生成回滚和 MVCC 所需的 Undo，在 Buffer Pool 的完整页上修改记录，生成能重做页变化的 Redo，并把相关页标脏。Redo 先进入 Log Buffer，事务提交时是否真正同步持久化取决于配置，默认耐久配置下可用已落盘 Redo 保证已提交修改可恢复。数据页由后台稍后刷盘，这就是 WAL 带来的性能与持久性平衡。
>
> 刷数据页仍有 torn page 风险，因为数据库页写入不一定得到底层同等大小的断电原子保证。Doublewrite 的稳定逻辑是：先把完整脏页副本写入持久化区域并确认完成，再覆盖正式表空间位置。若写 Doublewrite 时断电，正式旧页还没被这轮覆盖，可从旧页加 Redo 恢复；若 Doublewrite 完成而正式页写一半，就用完整副本修页，再按页 LSN 补做必要 Redo；若正式页已完整写完，则不重复应用页中已经包含的修改。Redo 一般是增量修改描述，不是通用全页镜像，因此不能替代 Doublewrite。Undo 负责撤销未完成事务和提供 MVCC 旧版本，而不是所有恢复场景的固定最后一步。

### 12.3 “Redo 为什么不能代替 Doublewrite”专项版

> Redo 擅长从完整旧页重做到新状态，但它通常只包含本次页修改所需的信息，不包含重建整个页的全部字节。如果正式页发生 torn page，部分未被本次更新触及的旧内容也可能丢失，直接重放 Redo 没有可靠基线。Doublewrite 保存完整页副本，先把撕裂页修成结构完整的基线，再由 Redo 补做更后的修改，所以二者分工不同。

---

## 13. 可用于排查/复习的简短 SQL

```sql
-- 查看实例页大小；常见为 16384，但不要硬编码假设
SHOW VARIABLES LIKE 'innodb_page_size';

-- 查看 Doublewrite 是否启用及其模式（可选值随版本变化）
SHOW VARIABLES LIKE 'innodb_doublewrite';

-- 查看事务提交时 Redo 的写入/刷盘策略
SHOW VARIABLES LIKE 'innodb_flush_log_at_trx_commit';

-- 查看 Redo 容量配置（MySQL 8.x 的具体变量以版本为准）
SHOW VARIABLES LIKE 'innodb_redo_log_capacity';

-- 查看部分 Buffer Pool 状态
SHOW STATUS LIKE 'Innodb_buffer_pool%';

-- MySQL 8.x 可通过 Performance Schema 观察 Redo 文件信息；列随版本变化
SELECT FILE_ID, START_LSN, END_LSN, SIZE_IN_BYTES, IS_FULL
FROM performance_schema.innodb_redo_log_files;
```

这些命令用于观察当前实例，不能仅凭某个变量值推断整个 I/O 链路具有何种原子持久化保证。

---

## 14. 自测题

### 题目

1. 一个 300 GiB 的 InnoDB 数据库，Buffer Pool 只有 12 GiB。Buffer Pool 中是否有全量数据？查询未命中时发生什么？
2. 为什么 Buffer Pool 要缓存完整页，而不是只缓存命中的一行？
3. Buffer Pool miss 与 OS page fault 的共同点和本质区别是什么？
4. 执行 UPDATE 时，Buffer Pool、Redo 和 Undo 各发生什么变化？
5. 事务提交成功是否意味着 `.ibd` 中目标页已经是最新版本？为什么？
6. WAL 保证了什么？它为什么仍不能消除 torn page 问题？
7. 为什么不能断言 16 KiB 页总会严格拆成四个 4 KiB 写？
8. Doublewrite 正在写时断电，为什么仍可能安全恢复？
9. Doublewrite 已完整，正式页只写一半时如何恢复？
10. 正式页已经完整写完后，恢复为什么不应无条件再次应用所有 Redo？
11. Redo、Undo、Doublewrite 分别面向什么问题？
12. Doublewrite 文件与 `.ibd` 在同一物理盘上，它是否仍有价值？它又防不了什么？

<details>
<summary>参考答案</summary>

1. 没有。Buffer Pool 只缓存工作集的一部分页；未命中时 InnoDB 发起文件 I/O，按页读入，必要时淘汰或先刷新旧页。
2. InnoDB 以页组织 B+ 树、记录和页内元数据，读取、缓存、修改、刷盘都围绕页进行；单行不能脱离页结构独立工作。
3. 都体现按需加载；但 miss 是数据库存储引擎的页缓存机制，page fault 是 CPU/OS 虚拟内存异常处理机制。
4. Buffer Pool 中的完整页被修改并变脏；Undo 保存撤销/旧版本所需信息；Redo 保存可重做底层页变化的日志记录。
5. 不一定。WAL 允许先持久化必要日志，脏数据页稍后写回；持久性仍取决于相关配置和存储是否兑现 flush 语义。
6. WAL 保证数据页写回前相关 Redo 先满足持久化要求；它能从完整旧页前滚，但不能普遍补齐撕裂页中丢失且未被 Redo 覆盖的所有字节。
7. OS 页、文件系统块、设备扇区和 I/O 原子单元不是同一概念，实际 I/O 还会被拆分、合并、缓存或重排。
8. Doublewrite 阶段尚未成功时，本轮正式页覆盖尚未开始，旧正式页仍应完整；可从旧页按页 LSN 应用必要 Redo。
9. 先检测正式页异常，从 Doublewrite 取完整副本修复正式页，再按页 LSN、Checkpoint 和日志有效性应用尚未包含的 Redo。
10. 正式页的页 LSN 等表明它已包含部分修改；恢复只应补做尚未包含的有效修改，否则会违背幂等/恢复协议并可能破坏结构。
11. Redo：前滚页修改与持久性；Undo：事务回滚和 MVCC 旧版本；Doublewrite：修复刷写中撕裂的完整页基线。
12. 仍有价值，因为它通过先写副本、后覆盖正式页，避免同一正式位置被部分覆盖后无完整基线；但它不能防整盘损坏、双区域同时损坏、逻辑误操作，也不能替代备份和复制。

</details>

---

## 15. 最终记忆框架

```text
读：表空间页 --miss--> Buffer Pool 中的完整页

改：Undo 记录旧版本/回滚信息
    + 修改 Buffer Pool 完整页并标脏
    + Redo 记录可重做的底层页变化

提交：默认耐久配置下先保证必要 Redo 持久化
      不要求数据页立刻写回

刷页：先持久化 Doublewrite 完整页副本
      再写正式表空间位置

恢复：若正式页撕裂，Doublewrite 先修完整基线
      再从 Checkpoint 附近按页 LSN 等应用必要 Redo
      对确有需要的未完成事务使用 Undo 回滚
```

最后一句：

> **Buffer Pool 管“内存里的完整页”，Redo 管“把变化重新做出来”，Undo 管“撤销与看见旧版本”，Doublewrite 管“正式页写坏时先找回完整底座”。**

---

## 参考资料

1. 项目只读资料：《150道 MySQL+Redis 面试题—小林 coding v2.0》，重点参考 UPDATE/Redo 与 Doublewrite 小节（本地 Markdown 约第 1240—1291 行）。
2. MySQL 8.4 Reference Manual：[Buffer Pool](https://dev.mysql.com/doc/refman/8.4/en/innodb-buffer-pool.html)
3. MySQL 8.4 Reference Manual：[Doublewrite Buffer](https://dev.mysql.com/doc/refman/8.4/en/innodb-doublewrite-buffer.html)
4. MySQL 8.4 Reference Manual：[Redo Log](https://dev.mysql.com/doc/refman/8.4/en/innodb-redo-log.html)
5. MySQL 8.4 Reference Manual：[Undo Logs](https://dev.mysql.com/doc/refman/8.4/en/innodb-undo-logs.html)
6. MySQL 8.4 Reference Manual：[InnoDB Recovery](https://dev.mysql.com/doc/refman/8.4/en/innodb-recovery.html)

