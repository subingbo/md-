# UTF-8、字符串下标与 Go / Java 的区别

## 1. 我最初的疑惑

UTF-8 是一种**变长编码**，一个字符可能占用 1～4 个字节。

那么，如果程序内部和网络传输全程使用 UTF-8，如何通过下标直接访问第 N 个字符？

**答案：可以按下标访问字节，但不能直接按下标访问第 N 个字符。**

## 2. UTF-8 字符占用多少字节？

| 字符类型            | UTF-8 字节数 | 示例         |
| ------------------- | ------------ | ------------ |
| ASCII 英文、数字    | 1            | A、1         |
| 部分其他文字        | 2            | 部分欧洲文字 |
| 大部分中日韩文字    | 3            | 中、文       |
| Emoji、部分生僻文字 | 4            | 😀            |

例如字符串 `A中B`：

```
字符： A       中              B
UTF-8: 41      E4 B8 AD        42
下标： 0       1  2  3         4
```

总共 5 个字节，但只有 3 个 Unicode 码点。

## 3. Go：字符串内部使用 UTF-8 字节

Go 的 string 本质上是不可变的字节序列，通常使用 UTF-8 编码。

### ① 直接使用下标

```
s := "A中B"

fmt.Println(len(s)) // 5

fmt.Println(s[0]) // 65，A 对应的字节
fmt.Println(s[1]) // 228，中对应的第一个字节
```

注意：

- `len(s)` 返回字节数。
- `s[i]` 返回 byte（uint8）。
- 不能把 `s[i]` 理解成第 i 个字符。

### ② 使用 range 遍历字符

```
s := "A中B"

for i, r := range s {
    fmt.Printf("%d %c\n", i, r)
}
```

输出：

```
0 A
1 中
4 B
```

其中：

- `i`：字符在 UTF-8 字节序列中的起始偏移量。
- `r`：解码得到的 Unicode 码点（rune）。

**range 会自动识别 UTF-8 字符的字节长度并进行解码。**

### ③ 想通过下标访问第 N 个码点？

转换成 rune 切片：

```
s := "A中B"

r := []rune(s)

fmt.Println(r[0]) // A
fmt.Println(r[1]) // 中
fmt.Println(r[2]) // B
```

注意：

- 转换需要遍历解码，时间复杂度 O(n)。
- 转换后通过下标访问是 O(1)。
- 会产生额外内存开销。

## 4. Java：与 Go 的根本区别

Java String 并不是以 UTF-8 作为内部存储编码。

JDK 21 使用 Compact Strings：

- Latin-1 字符可以使用单字节存储。
- 其他字符通常使用 UTF-16 存储。

```
String s = "A中B";

System.out.println(s.length()); // 3

System.out.println(s.charAt(0)); // A
System.out.println(s.charAt(1)); // 中
System.out.println(s.charAt(2)); // B
```

这里的 charAt 操作的是 UTF-16 代码单元下标。

注意：Emoji 等超出基本多文种平面的字符会占用两个 UTF-16 代码单元，因此 charAt 也不完全等于按 Unicode 码点访问。

## 5. Go 和 Java 对比

| 对比            | Go                     | Java                    |
| --------------- | ---------------------- | ----------------------- |
| String 内部表示 | 字节序列，通常为 UTF-8 | Compact Strings         |
| len / length    | UTF-8 字节数           | UTF-16 代码单元数       |
| 下标访问        | byte                   | char（UTF-16 代码单元） |
| 字符遍历        | range                  | codePoint API 等        |
| 字符串是否可变  | 不可变                 | 不可变                  |

## 6. 最终记住三个结论

1. **UTF-8 是变长编码**：一个字符可能占用 1～4 个字节。
2. **字节下标不等于字符下标**：Go 的 `s[i]` 只能直接取得一个字节，`range` 才会逐个解码 Unicode 码点。
3. **网络编码不等于程序内部存储**：网络使用 UTF-8，不代表 Java 内部也必须使用 UTF-8。

### 核心理解

Go 的设计是：

```
UTF-8 字节序列
      |
      | s[i]
      v
   单个字节

UTF-8 字节序列
      |
      | range
      v
  Unicode 码点（rune）
```

**UTF-8 不妨碍访问字符，只是访问字符需要先确定其字节边界并进行解码。**

补充：Unicode 码点不完全等于用户感知的字符，例如某些组合音标和 Emoji 由多个码点组成。