# LeetCode 25：K 个一组翻转链表

## 1. 核心思路

每次处理一组长度为 `k` 的链表：

1. 找到当前组第 `k` 个节点 `kth`。
2. 保存下一组起点 `nextGroup`。
3. 断开当前组的前后连接。
4. 反转当前组。
5. 重新连接前后两组。
6. 更新指针，处理下一组。

整体采用 **虚拟头节点 + 局部反转 + 指针重新连接**。

------

## 2. 四个核心指针

| 指针         | 含义                 |
| ------------ | -------------------- |
| `groupPre`   | 当前组前面的节点     |
| `groupStart` | 当前组原来的头节点   |
| `kth`        | 当前组的最后一个节点 |
| `nextGroup`  | 下一组的起点         |

注意：反转之后，`groupStart` 和 `groupEnd` 的身份发生变化。

```
反转前：

groupPre → 1 → 2 → 3 → 4
             当前组    下一组

反转后：

groupPre → 2 → 1 → 3 → 4
               ↑
           新的 groupPre
```

**原来的头节点变成新的尾节点，原来的尾节点变成新的头节点。**

------

## 3. 本次犯的三个关键错误

### 错误一：寻找 kth 时多走一步

错误：

```
for (int i = 0; i <= k; i++) {
    kth = kth.next;
}
```

正确：

```
for (int i = 0; i < k && kth != null; i++) {
    kth = kth.next;
}
```

原因：

`kth` 初始指向 `groupPre`，从这里走 `k` 步，刚好到达当前组最后一个节点。

例如：

```
dummy → 1 → 2 → 3

k = 2

dummy → 1 → 2
         走两步
```

### 错误二：反转后 groupPre 更新错误

错误：

```
groupPre = groupEnd;
```

正确：

```
groupPre = groupStart;
```

原因：

反转后：

- `groupEnd` 是新头节点。
- `groupStart` 是新尾节点。

下一组必须从上一组的尾节点开始连接。

更新顺序：

```
groupPre = groupStart;
groupStart = nextGroup;
kth = groupPre;
```

注意顺序，不能先覆盖 `groupStart`。

### 错误三：反转指针初始化早于断开操作（本次 TLE 的关键）

这是最值得记住的错误。

你原来的代码：

```
ListNode pre = groupStart;
ListNode cur = groupStart.next;

groupPre.next = null;
groupEnd.next = null;
```

问题出在 `k = 1`。

假设：

```
1 → 2 → 3 → 4

k = 1
```

此时：

```
groupStart = 1;
groupEnd = 1;
nextGroup = 2;

pre = 1;
cur = 2;
```

注意：

**cur 已经指向下一组了！**

随后执行：

```
groupEnd.next = null;
```

虽然 `1.next` 已经断开，但是 `cur` 仍然指向节点 2。

原因是：

`cur` 保存的是一个独立的节点引用，修改 `groupStart.next` 不会自动修改 `cur`。

于是反转操作会把后面整条链表都反转，最终重新连接时形成环：

```
1 → 2 → 1 → 2 → ...
```

导致死循环，最终 TLE。

**正确顺序：先断开，再初始化反转指针。**

```
// 1. 保存下一组起点
ListNode nextGroup = kth.next;

// 2. 断开当前组
groupPre.next = null;
groupEnd.next = null;

// 3. 初始化反转指针
ListNode pre = groupStart;
ListNode cur = groupStart.next;
```

这样 `k = 1` 时：

```
groupEnd == groupStart;
```

断开后：

```
cur = groupStart.next; // null
```

反转循环不会执行。

------

## 4. 最终正确代码

```
class Solution {
    public ListNode reverseKGroup(ListNode head, int k) {

        ListNode dummy = new ListNode(0);
        dummy.next = head;

        ListNode kth = dummy;
        ListNode groupPre = dummy;
        ListNode groupStart = head;

        while (true) {

            // 1. 找到当前组第 k 个节点
            for (int i = 0; i < k && kth != null; i++) {
                kth = kth.next;
            }

            if (kth == null) {
                break;
            }

            // 2. 保存当前组边界
            ListNode groupEnd = kth;
            ListNode nextGroup = kth.next;

            // 3. 先断开当前组
            groupPre.next = null;
            groupEnd.next = null;

            // 4. 初始化反转指针
            ListNode pre = groupStart;
            ListNode cur = groupStart.next;

            // 5. 反转当前组
            while (cur != null) {
                ListNode next = cur.next;
                cur.next = pre;
                pre = cur;
                cur = next;
            }

            // 6. 重新连接
            groupPre.next = groupEnd;
            groupStart.next = nextGroup;

            // 7. 更新下一组指针
            groupPre = groupStart;
            groupStart = nextGroup;
            kth = groupPre;
        }

        return dummy.next;
    }
}
```

------

## 5. 面试需要记住的三个原则

| 原则     | 记忆重点                   |
| -------- | -------------------------- |
| 找边界   | 从 `groupPre` 出发走 k 步  |
| 反转     | 保存 next，再修改 cur.next |
| 更新指针 | 原头节点变成新尾节点       |

### 特别注意三个边界

| 情况              | 处理                         |
| ----------------- | ---------------------------- |
| `k = 1`           | 每组只有一个节点，不需要反转 |
| `k = 2`           | 两个节点交换                 |
| 剩余节点不足 k 个 | 不反转，直接退出             |

### 复杂度

- 时间复杂度：**O(n)**，每个节点只进行常数次操作。
- 空间复杂度：**O(1)**，只使用有限个指针，没有额外数据结构。

------

**本次复习最重要的一句话：**

> 修改链表连接关系，不等于修改已经保存的节点引用。断开链表之前，要先保存需要保留的节点；断开之后，再初始化需要操作的指针。

这是你这次出现 TLE 的核心原因。