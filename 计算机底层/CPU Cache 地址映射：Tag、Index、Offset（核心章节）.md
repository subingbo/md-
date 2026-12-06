# CPU Cache 地址映射：Tag、Index、Offset（核心章节）

> **本章重要程度：★★★★★**
>
> 核心目标：彻底理解物理地址如何映射到 CPU Cache，以及 Tag、Index、Offset 分别决定什么。

### 这是我对这套机制最大的启发:

### 靠的是index可以算出多个相同的值, 然后tag和index可以联合确定一个内存的内存块, 然后用mod算出在内存块中的偏移量, 能用这么点地方对应这么大的内存主要是因为tag可以不管多少位, 直接吃下这些有对应关系的值算完后的数字

### 核心理解

靠的是 **Index 可以让大量不同的主存内存块映射到相同的 Set**，然后通过 **Tag + Index 联合确定唯一的主存内存块**，再通过 Offset 计算这个内存块内部的字节偏移。

为什么这么小的 Cache 可以对应这么大的主存？

因为 Tag 可以保存物理地址剩余的高位，用来区分大量可能映射到同一个 Set 的内存块。

但是要注意：

- Tag 不是无限位数，它由物理地址宽度决定。
- Cache 不会保存所有可能的 Tag，只保存当前实际驻留的 Cache Line 对应的 Tag。
- Cache 只需要保存当前需要的数据，不需要存储整个主存的映射表。

**最核心的逻辑：Index 负责映射，Tag 负责识别，Offset 负责定位块内数据，Way 负责实际存储。**

# 一、先区分两个概念

假设 Cache Line 大小为 64B。

| 名称                       | 含义                                  | 所在位置     |
| -------------------------- | ------------------------------------- | ------------ |
| Memory Block（主存内存块） | 主存物理地址空间中连续的 64B 地址范围 | 主存地址空间 |
| Cache Line（缓存行）       | CPU Cache 中存储数据副本的硬件单元    | CPU Cache    |

例如：

```
主存物理地址空间：

0x1000 ┌──────────────────┐
       │ Memory Block A   │ 64B
0x103F └──────────────────┘

0x1040 ┌──────────────────┐
       │ Memory Block B   │ 64B
0x107F └──────────────────┘
```

当 CPU 访问 Memory Block A，发生 Cache Miss 时：

```
主存 Memory Block A
        |
        | 复制完整的 64B
        v
CPU Cache 中某个 Set 的某个 Way
        |
        v
Cache Line
```

注意：

- Memory Block 是主存地址空间中的一段范围。
- Cache Line 是 CPU Cache 内部的存储单元。
- Cache Line 保存的是 Memory Block 的副本。
- CPU Cache 不关心 Java 对象、数组、变量，只关心地址。

**一条 Cache Line 对应一个主存 Memory Block，而不是多个不同的 Memory Block。**

但是，一个 Memory Block 内部可以包含多个不同变量、对象或数组的数据片段。

例如：

```
主存中的一个 64B Memory Block：

┌────────────────────────────────┐
│ Java 对象 A 的一部分            │
├────────────────────────────────┤
│ Java 对象 B 的一部分            │
├────────────────────────────────┤
│ 数组 C 的一部分                 │
└────────────────────────────────┘

           |
           | 整块复制
           v

CPU Cache 中的一条 Cache Line（64B）
```

Cache 不关心这些数据属于谁，只按照物理地址进行缓存。

# 二、硬件首先决定 Cache 的结构

假设一台机器的 L1 Cache 参数：

| 参数       | 数值  |
| ---------- | ----- |
| Cache 容量 | 32KB  |
| Cache Line | 64B   |
| 相联度     | 8-Way |

计算 Set 数量：

```
Set数量 = Cache容量 / (Cache Line大小 × Way数量)
```

即：

```
32768 / (64 × 8) = 64
```

所以：

- Cache 有 64 个 Set。
- 每个 Set 有 8 个 Way。
- 每个 Way 存放一条 Cache Line。
- 总共可以同时保存 512 条 Cache Line。

结构：

```
L1 Cache（32KB）
       |
       ├── Set 0
       │     ├── Way 0（64B）
       │     ├── Way 1（64B）
       │     ├── ...
       │     └── Way 7（64B）
       |
       ├── Set 1
       │     ├── Way 0（64B）
       │     ├── ...
       │     └── Way 7（64B）
       |
       ...
       |
       └── Set 63
             ├── Way 0（64B）
             ├── ...
             └── Way 7（64B）
```

**重要：Set 数量、Way 数量、Cache Line 大小是硬件设计决定的，不是物理地址决定的。**

# 三、32GB 主存如何映射到 32KB Cache？

这是理解整个机制的关键。

假设：

- 主存地址空间：32GiB。
- 物理地址宽度：35 bit（教学假设）。
- Cache 容量：32KiB。
- Cache Line：64B。
- Set：64。
- Way：8。

### 1. 主存有多少个内存块？

32GiB：

```
32 × 2^30 = 2^35 Byte
```

每个内存块 64B：

```
2^35 / 2^6 = 2^29
```

因此，整个物理地址空间可以划分为：

**536,870,912 个 64B 内存块。**

但 Cache 只有：

```
64 × 8 = 512 个存储位置
```

也就是说，32GB 主存有超过 5 亿个可能的内存块，而 Cache 同时只能保存其中 512 个。

### 2. 物理地址如何拆分？

64B Cache Line：

```
Offset = log2(64) = 6 bit
```

64 个 Set：

```
Index = log2(64) = 6 bit
```

物理地址一共 35 bit。

所以：

```
Tag = 35 - 6 - 6 = 23 bit
```

地址结构：

```
                 35 bit 物理地址

┌─────────────────────┬──────────┬──────────┐
│        Tag          │  Index   │  Offset  │
│       23 bit        │  6 bit   │  6 bit   │
└─────────────────────┴──────────┴──────────┘
```

### 3. 为什么这么小的 Cache 能对应这么大的主存？

因为 Tag 有 23 bit，可以表示很多不同的内存块编号。

每个 Set 对应的可能内存块数量：

```
2^29 / 64 = 2^23
```

也就是说：

每个 Set 理论上可能接收 2^23 个不同的主存内存块，但实际只有 8 个 Way。

例如 Set 0：

```
可能映射到 Set 0 的内存块：

Block 0
Block 64
Block 128
Block 192
Block 256
...
```

它们都可以映射到 Set 0，但 Tag 不同。

Cache 只保存当前实际驻留的 8 个内存块的副本及对应 Tag。

**这就是小容量 Cache 能够服务大容量主存的原因：地址映射范围很大，但实际存储位置有限。**

# 四、重中之重：从物理地址计算 Tag、Index、Offset

这是整个 Cache 地址映射最重要的部分。

我们不直接从 Block 编号开始，而是从物理地址 PA 开始计算。

假设：

- Cache Line = 64B。
- Set 数量 = 64。

定义：

- PA：物理地址。
- B：主存内存块编号。
- L：Cache Line 大小。
- S：Set 数量。

## 第一步：计算 Offset

公式：

```
Offset = PA % L
```

本例：

```
Offset = PA % 64
```

为什么？

因为每条 Cache Line 对应主存中的 64B 地址范围。

取模 64，得到的就是目标地址在这 64B 内存块中的字节偏移。

例如：

| PA     | Offset |
| ------ | ------ |
| 0x1000 | 0      |
| 0x1001 | 1      |
| 0x1005 | 5      |
| 0x103F | 63     |
| 0x1040 | 0      |

注意：

不同物理地址可以得到相同的 Offset。

例如：

```
0x1000 % 64 = 0
0x1040 % 64 = 0
0x1080 % 64 = 0
```

这是正常的。

**Offset 只负责计算块内偏移，不负责区分不同内存块。**

## 第二步：计算内存块编号 B

公式：

```
B = floor(PA / 64)
```

也就是：

**物理地址除以 64，去掉低 6 bit 的 Offset。**

例如：

```
PA = 0x12345
```

那么：

```
B = floor(0x12345 / 64) = 0x48D
```

此时 B 不再是字节地址，而是内存块编号。

## 第三步：计算 Index

公式：

```
Index = B % 64
```

例如：

```
Index = 0x48D % 64 = 13 = 0x0D
```

为什么取模？

因为 Cache 有 64 个 Set。

Index 的取值范围是：

```
0 ~ 63
```

所以不同的内存块可能映射到相同的 Set。

**这里非常重要：Index 允许重复。**

例如：

| 内存块编号 B | Index |
| ------------ | ----- |
| 0            | 0     |
| 64           | 0     |
| 128          | 0     |
| 192          | 0     |
| 1            | 1     |
| 65           | 1     |
| 129          | 1     |

这意味着：

不同的主存内存块可以映射到同一个 Set。

但它们不是进入同一条 Cache Line，而是进入同一个 Set 中不同的 Way。

## 第四步：计算 Tag

公式：

```
Tag = floor(B / 64)
```

例如：

```
Tag = floor(0x48D / 64) = 0x12
```

Tag 是除法的商，Index 是除法的余数。

根据整数除法：

```
B = Tag × 64 + Index
```

这就解释了为什么：

- Index 是内存块编号的低 6 bit。
- Tag 是内存块编号剩余的高位。

**并不是先找到 Index，再额外去内存中寻找 Tag，而是物理地址本身就可以拆成这几个字段。**

## 第五步：完整结果

对于 PA = 0x12345：

| 字段   | 计算结果 | 含义            |
| ------ | -------- | --------------- |
| Tag    | 0x12     | 区分内存块      |
| Index  | 0x0D     | 定位 Set 13     |
| Offset | 0x05     | 块内第 5 个字节 |

完整地址结构：

```
PA = 0x12345

┌──────────┬──────────┬──────────┐
│ Tag      │ Index    │ Offset  │
│ 0x12     │ 0x0D     │ 0x05    │
└──────────┴──────────┴──────────┘
```

对应的主存内存块：

```
起始地址：0x12340
结束地址：0x1237F

总大小：64B
```

## 第六步：从物理地址直接计算三个字段

前面为了理解，我们先计算 B，再计算 Index 和 Tag。

实际上可以直接从 PA 计算：

```
Offset = PA % L

Index = floor(PA / L) % S

Tag = floor(PA / (L × S))
```

代入本例：

```
L = 64
S = 64
PA = 0x12345
```

得到：

```
Offset = 0x12345 % 64 = 5

Index = floor(0x12345 / 64) % 64
      = 0x48D % 64
      = 13

Tag = floor(0x12345 / (64 × 64))
    = 18
    = 0x12
```

这三个公式是实际计算时最直接的方式。

# 五、最关键的证明：为什么 Tag + Index 能确定唯一内存块？

这部分是整个机制的数学基础。

我们已经知道：

```
Index = B % 64

Tag = floor(B / 64)
```

根据整数除法：

```
B = Tag × 64 + Index
```

因此：

**只要 Tag 和 Index 确定，主存内存块编号 B 就唯一确定。**

再计算：

```
MemoryBlockBase = B × 64
```

就能得到主存内存块的起始物理地址。

例如：

```
Tag = 1
Index = 10
```

那么：

```
B = 1 × 64 + 10 = 74
```

对应主存内存块：

```
Base = 74 × 64 = 4736 = 0x1280
```

该块范围：

```
0x1280 ~ 0x12BF
```

Offset 决定这个块内部的具体字节：

| Offset | 物理地址 |
| ------ | -------- |
| 0      | 0x1280   |
| 1      | 0x1281   |
| 5      | 0x1285   |
| 63     | 0x12BF   |

因此：

- Tag + Index：唯一确定一个主存 Memory Block。
- Offset：确定该块内的具体字节。
- Tag + Index + Offset：唯一还原一个物理字节地址。

反向还原公式：

```
B = Tag × S + Index

PA = (B × L) + Offset
```

展开：

```
PA = ((Tag × S + Index) × L) + Offset
```

**这就是为什么 Tag + Index 能锁定一整块 64B，而 Offset 只需要在这 64B 内定位。**

## 1. Tag、Index 单独重复，为什么没关系？

例如：

| B    | Tag  | Index |
| ---- | ---- | ----- |
| 10   | 0    | 10    |
| 74   | 1    | 10    |
| 138  | 2    | 10    |

可以看到：

- Index 都是 10。
- Tag 分别是 0、1、2。
- 它们是三个不同的主存内存块。

Index 相同只代表映射到同一个 Set，不代表是同一条 Cache Line。

Tag 也可以单独重复，例如：

| B    | Tag  | Index |
| ---- | ---- | ----- |
| 10   | 0    | 10    |
| 11   | 0    | 11    |
| 12   | 0    | 12    |

Tag 相同，但 Index 不同，因此映射到不同的 Set。

**真正唯一确定 Memory Block 的是 Tag + Index，而不是单独的 Tag 或 Index。**

## 2. Tag + Index 相同，Offset 不同，意味着什么？

这正是我之前一直没有理解的地方。

假设：

```
Tag = 0x12
Index = 0x0D
```

那么它们已经确定了唯一的主存内存块：

```
0x12340 ~ 0x1237F
```

这个块内部有 64 个字节。

| Offset | 物理地址 |
| ------ | -------- |
| 0      | 0x12340  |
| 1      | 0x12341  |
| 2      | 0x12342  |
| 5      | 0x12345  |
| 63     | 0x1237F  |

这些地址：

- Tag 相同。
- Index 相同。
- Offset 不同。
- 属于同一个主存 Memory Block。

所以：

```
Tag + Index 相同
        |
        v
同一个主存 Memory Block
        |
        ├── Offset 0
        ├── Offset 1
        ├── Offset 2
        ├── ...
        └── Offset 63
```

**这里不是多个不同的内存块，而是同一个内存块中的不同字节。**

如果 Tag、Index、Offset 三者都相同，那么一定是同一个物理字节地址。

# 六、最新理解：同一条 Cache Line 内部到底是什么关系？

这是本章最重要的实践理解。

## 1. 一条 Cache Line 对应一个主存内存块

假设：

```
Cache Line = 64B

主存 Memory Block：
0x12340 ~ 0x1237F
```

发生 Cache Miss 后，正常的缓存行填充会将对应的完整 64B 数据加载到选定的 Cache Line。

对应关系：

| Cache Line 内部位置 | 主存物理地址 |
| ------------------- | ------------ |
| Byte 0              | 0x12340      |
| Byte 1              | 0x12341      |
| Byte 2              | 0x12342      |
| Byte 5              | 0x12345      |
| Byte 63             | 0x1237F      |

**Cache Line 内部的 64 个字节，与主存 Memory Block 的 64 个字节保持一一对应的顺序。**

不是把数据随便塞进一个空白区域，也不是按照 Java 对象分配位置。

## 2. 同一条 Cache Line 内，Tag 和 Index 固定，Offset 不同

例如：

| Cache Line 内部字节 | Tag  | Index | Offset |
| ------------------- | ---- | ----- | ------ |
| Byte 0              | 0x12 | 0x0D  | 0      |
| Byte 1              | 0x12 | 0x0D  | 1      |
| Byte 2              | 0x12 | 0x0D  | 2      |
| Byte 5              | 0x12 | 0x0D  | 5      |
| Byte 63             | 0x12 | 0x0D  | 63     |

这里需要区分：

- Data：每个字节位置实际存储的数据内容，可以不同。
- Tag：整条 Cache Line 共用一个 Tag。
- Index：整条 Cache Line 对应一个 Set。
- Offset：访问时根据物理地址计算，用来选择这条 Line 内的字节或字节范围。

**Tag 和 Index 是整条 Cache Line 的地址标识，不是每个字节单独保存一份。**

Offset 也不是每个字节存储的元数据，而是 CPU 访问时从地址中计算出来的偏移量。

## 3. 一条 Cache Line 不能混合存放两个不同的 Memory Block

例如：

```
Memory Block A：
0x1000 ~ 0x103F

Memory Block B：
0x1040 ~ 0x107F
```

它们是两个不同的主存内存块。

即使它们映射到同一个 Set，也必须分别放在不同的 Way 中。

不能这样：

```
一条 Cache Line：

前 32B → Memory Block A
后 32B → Memory Block B
```

正确方式是：

```
Set 0

Way 0：
Memory Block A 的完整 64B 副本

Way 1：
Memory Block B 的完整 64B 副本
```

**一条 Cache Line 对应一个主存 Memory Block。**

但是这个 Memory Block 内部可以包含多个不同变量、对象或数组的数据片段。

# 七、Tag、Index、Offset、Way 分别决定什么？

必须严格区分：

| 字段   | 决定什么                         | 来源               |
| ------ | -------------------------------- | ------------------ |
| Tag    | 当前缓存的是哪个主存内存块       | PA 高位            |
| Index  | 去哪个 Cache Set                 | PA 中间位          |
| Offset | 读取内存块中的哪个字节           | PA 低位            |
| Way    | 在 Set 中使用哪个 Cache 存储位置 | 空闲选择或替换策略 |

特别注意：

**Way 不是从物理地址中计算出来的。**

它是 Cache 内部实际存储位置的选择。

## 1. Tag 到底是不是决定 Way？

严格来说：

**Tag 不直接决定 Way，而是通过比较 Tag 找到目标数据所在的 Way。**

完整过程：

```
CPU 访问 PA
       |
       v
计算 Tag / Index / Offset
       |
       v
Index 定位 Set 10
       |
       v
并行比较 Set 10 中所有 Way 的 Tag
       |
       ├── Way 0：Tag 不匹配
       |
       ├── Way 1：Tag 不匹配
       |
       ├── Way 2：Tag 匹配
       |
       └── 其他 Way
              |
              v
       命中 Way 2
              |
              v
       找到对应 Cache Line
              |
              v
       Offset 选择字节
```

因此：

- Index 决定进入哪个 Set。
- Tag 负责识别目标 Memory Block。
- Tag 比较结果告诉 CPU 哪个 Way 命中。
- Way 是实际存放 Cache Line 的位置。

注意：在 Cache Miss 时，Way 的选择由空闲位置或替换策略决定，而不是通过 Tag 计算出来。

# 八、Set 满了以后，究竟淘汰什么？

这是另一个重要的理解。

假设 Set 10 有 8 个 Way：

```
Set 10

Way 0 → Memory Block A
Way 1 → Memory Block B
Way 2 → Memory Block C
Way 3 → Memory Block D
Way 4 → Memory Block E
Way 5 → Memory Block F
Way 6 → Memory Block G
Way 7 → Memory Block H
```

现在 CPU 访问 Memory Block I。

假设：

- Index = 10。
- Tag = 8。
- Set 10 中所有 Way 的 Tag 都不匹配。
- 8 个 Way 全部有效。

这时会发生 Cache Miss，需要淘汰一个旧的缓存行。

例如选择 Way 3：

```
Set 10

Way 0 → Memory Block A
Way 1 → Memory Block B
Way 2 → Memory Block C

Way 3 → Memory Block I（替换原来的 D）

Way 4 → Memory Block E
Way 5 → Memory Block F
Way 6 → Memory Block G
Way 7 → Memory Block H
```

这里最重要的是：

**淘汰的是 Way 中原有的整条 Cache Line，而不是 Cache Line 内部的某一部分。**

具体来说：

1. 选择一个 Way。
2. 淘汰该 Way 中原有的完整 64B Cache Line。
3. 如果原来的 Line 是 Dirty 状态，需要处理写回。
4. 将新的 Memory Block 的完整 64B 数据加载进来。
5. 更新 Tag 和相关状态。

### 三种情况

| Set 当前状态                | 处理方式                          |
| --------------------------- | --------------------------------- |
| 有 Way 的 Tag 匹配          | Cache Hit                         |
| 没有匹配，但有 Invalid Way  | 使用空闲 Way                      |
| 没有匹配，且所有 Way 都有效 | 选择一个 Way，淘汰整条 Cache Line |

**Way 是存储位置，Cache Line 是这个位置中存储的数据副本。淘汰的是 Cache Line 的内容，不是删除 Way 这个硬件位置。**

# 九、完整访问流程

```
CPU 请求访问 PA
       |
       v
从 PA 拆分 Tag / Index / Offset
       |
       v
Index 定位 Set
       |
       v
比较该 Set 所有有效 Way 的 Tag
       |
       ├── 命中
       |    |
       |    v
       |  找到对应 Cache Line
       |    |
       |    v
       |  Offset 选择字节或字节范围
       |
       └── 未命中
            |
            v
       检查是否存在 Invalid Way
            |
            ├── 有
            |    |
            |    v
            |  选择空闲 Way
            |
            └── 没有
                 |
                 v
            替换策略选择 Way
                 |
                 v
            必要时处理 Dirty Line 写回
                 |
                 v
            加载对应完整的 64B Memory Block
                 |
                 v
            保存 Data、Tag 和状态
                 |
                 v
            Offset 选择目标字节
```

注意：

- 正常缓存行填充以完整 Cache Line 为单位。
- 某些硬件可以采用 Critical Word First / Early Restart，先返回 CPU 需要的数据，再完成剩余填充。
- 某些写入策略（例如 No-Write-Allocate）可以在写 Miss 时不分配新的 Cache Line。

# 十、常见误区

| 错误理解                                 | 正确理解                                                     |
| ---------------------------------------- | ------------------------------------------------------------ |
| Offset 能区分内存块                      | Offset 只确定块内位置                                        |
| Index 唯一标识内存块                     | Index 可以重复                                               |
| Tag 唯一标识内存块                       | Tag 也可以重复                                               |
| Tag + Index 仍然会对应不同内存块         | 在本例的 PIPT 模型下，Tag + Index 唯一确定一个内存块         |
| Tag 决定 Way                             | Tag 比较结果找到命中的 Way                                   |
| Way 从地址中算出来                       | Way 是 Cache 内部选择的存储位置                              |
| 一条 Cache Line 可以随便存多个不同内存块 | 一条 Cache Line 对应一个主存 Memory Block                    |
| Cache Line 内部只能有一个变量            | 可以包含多个变量或对象的数据片段                             |
| Set 满了只删除 Line 的一部分             | 淘汰该 Way 中的完整 Cache Line                               |
| Cache Line 就是主存 Memory Block         | 一个是缓存存储单元，一个是主存地址范围                       |
| Cache 小就不能对应大内存                 | Tag 可以识别大量可能的内存块，Cache 只保存当前驻留的少量副本 |

# 十一、最终必须记住的公式

设：

- PA：物理地址。
- L：Cache Line 大小。
- S：Set 数量。

从物理地址直接计算：

```
BlockNumber = floor(PA / L)

Offset = PA % L

Index = BlockNumber % S

Tag = floor(BlockNumber / S)
```

等价公式：

```
Offset = PA % L

Index = floor(PA / L) % S

Tag = floor(PA / (L × S))
```

反向还原：

```
BlockNumber = Tag × S + Index

PA = BlockNumber × L + Offset
```

### 一句话总结

**PA 决定属于哪个主存内存块；Index 决定映射到哪个 Set；Tag 区分该 Set 中的不同主存内存块；Way 决定实际使用哪个缓存位置；Offset 决定访问该缓存行中的哪个字节。**

本章采用 PIPT（物理地址索引、物理地址标记）教学模型。真实 CPU 还可能使用 VIPT 等设计，具体实现取决于微架构。