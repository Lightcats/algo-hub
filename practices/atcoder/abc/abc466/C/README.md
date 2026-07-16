## ABC466.C - Count Close Pairs

Time Limit: 2 sec / Memory Limit: 1024 MiB

Score : 300 points

### Problem Statement

This is an **interactive problem** (in which your program and the judge program communicate via Standard Input and Output).

On a number line, points $1, 2, …, N$ are arranged from left to right **in that order**.

Initially, you are given only the integer $N$ .

Then, you can ask the judge the following question at most $2N$ times.

- Choose integers $i$ and $j$ satisfying $1≤i<j≤N$ , and ask whether the distance between points $i$ and $j$ is at most 1.

Output the number of pairs of points whose distance is at most 1, that is, the number of pairs of integers $(i,j)$ satisfying $1≤i<j≤N$ such that the distance between points $i$ and $j$ is at most 1.

### Constraints

- $2≤N≤10^3$ 
- $N$ is an integer.

### Interaction

First, receive the integer *N* representing the number of points from Standard Input:

```text
N
```

Then, you can repeat the question described in the problem statement to the judge at most $2N$ times.

Output the question to Standard Output in the following format, where $i$ and $j$ must be integers satisfying $1≤i<j≤N$ :

```text
? i j
```

As a response to this, one of the following will be given from Standard Input:

```text
Yes
```

```text
No
```

Here, `Yes` indicates that the distance between points $i$ and $j$ is at most 1, and `No` indicates that the distance between points $i$ and $j$ is greater than 1.

Once you have found the answer $X$ to the problem, output your answer in the following format, and then terminate the program immediately:

```text
! X
```

### Notes

- **Each time you output something, insert a newline at the end and flush Standard Output. Otherwise, the judge result may be `TLE` .**
- **The judge result is indeterminate if you output something invalid during the interaction, or if the program terminates prematurely.**
- Terminate the program immediately after outputting your answer. Otherwise, the judge result is indeterminate.
- The arrangement of the points and the answer are fixed at the start of the interaction between you and the judge, and do not change depending on, for example, the questions you make.

### Sample Interaction

Below is an example of interaction where $N=3$ and the coordinates of points $1,2,3$ are $0,0.7,1.5$ , respectively. (The coordinates of points $1,2,3$ are not given as input.)

| Input | Output  | Explanation                                                  |
| :---- | :------ | :----------------------------------------------------------- |
| `3`   |         | $N$ is given.                                                |
|       | `? 1 2` | Ask the judge whether the distance between points **1** and **2** is at most 1. |
| `Yes` |         | Obtain the response from the judge that the distance between points **1** and **2** is at most **1** . |
|       | `? 1 3` | Ask the judge whether the distance between points **1** and **3** is at most **1**. |
| `No`  |         | Obtain the response from the judge that the distance between points **1** and **3** is not at most **1** . |
|       | `? 2 3` | Ask the judge whether the distance between points **2** and **3** is at most **1** . |
| `Yes` |         | Obtain the response from the judge that the distance between points **2** and **3** is at most **1** . |
|       | `! 2`   | Answer **2** as the number of pairs satisfying the condition. |

The number of questions is **3** , which is in particular at most $2N=6$ .
Since the answered number of pairs is also correct, the program will be judged as correct if it terminates immediately after this.

---

## 中文题面：ABC466.C - 统计近距离点对

### 问题描述

这是一个 **交互式问题** （你的程序与评测程序通过标准输入输出进行通信）。

在一条数轴上，点 $1, 2, \dots, N$ **按此顺序**从左到右排列。

最初，你只知道整数 $N$。

然后，你可以向评测程序询问以下问题，最多 $2N$ 次。

- 选择满足 $1 \le i < j \le N$ 的整数 $i$ 和 $j$ ，询问点 $i$ 和点 $j$ 之间的距离是否不超过 $1$。

输出距离不超过 $1$ 的点对数量，即满足 $1 \le i < j \le N$ 且点 $i$ 与点 $j$ 之间距离不超过 $1$ 的整数对 $(i, j)$ 的数量。

### 约束条件

- $2 \le N \le 10^3$
- $N$ 为整数。

---

### 交互方式

首先，从标准输入接收表示点数量的整数 $N$：

```text
N
```

然后，你可以按照问题描述中的方式，向评测程序重复提问，最多 $2N$ 次。

按以下格式向标准输出输出问题，其中 $i$ 和 $j$ 必须为满足 $1 \le i < j \le N$ 的整数：

```text
? i j
```

作为回应，会从标准输入给出以下之一：

```text
Yes
```

```text
No
```

其中，`Yes` 表示点 $i$ 和点 $j$ 之间的距离不超过 $1$，`No` 表示点 $i$ 和点 $j$ 之间的距离大于 $1$。

一旦你找到了问题的答案 $X$，按以下格式输出你的答案，然后立即终止程序：

```text
! X
```

### 注意事项

- **每次输出内容后，请在末尾插入换行符并刷新标准输出。否则，评测结果可能为 `TLE`。**
- **如果在交互过程中输出了无效内容，或者程序提前终止，则评测结果将是不确定的。**
- 输出答案后请立即终止程序。否则，评测结果将是不确定的。
- 点和答案的排列在交互开始时就已固定，不会因你所提的问题而改变。

---

### 交互示例

以下是一个 $N=3$ 且点 $1, 2, 3$ 的坐标分别为 $0, 0.7, 1.5$ 时的交互示例。（点 $1, 2, 3$ 的坐标不会作为输入给出。）

| 输入  | 输出    | 说明                                                         |
| :---- | :------ | :----------------------------------------------------------- |
| `3`   |         | 给出 $N$。                                                   |
|       | `? 1 2` | 向评测程序询问点 **1** 和点 **2** 之间的距离是否不超过 $1$。 |
| `Yes` |         | 获得评测程序的回应：点 **1** 和点 **2** 之间的距离 **不超过 $1$**。 |
|       | `? 1 3` | 向评测程序询问点 **1** 和点 **3** 之间的距离是否不超过 $1$。 |
| `No`  |         | 获得评测程序的回应：点 **1** 和点 **3** 之间的距离 **不超过 $1$**。 |
|       | `? 2 3` | 向评测程序询问点 **2** 和点 **3** 之间的距离是否不超过 $1$。 |
| `Yes` |         | 获得评测程序的回应：点 **2** 和点 **3** 之间的距离 **不超过 $1$**。 |
|       | `! 2`   | 答案 **2** 作为满足条件的点对数量。                          |

提问次数为 **3**，特别地，不超过 $2N = 6$。
由于回答的点对数量也是正确的，程序在输出后立即终止将被判定为正确。

---

## 解答

### 题目分析

> 有的同学不知道 **交互题** 是什么意思
>
> 对于这道题来说：
>
> 我们编写好一个程序，用户（评测机）知道每个点的位置，用户（评测机）先输入一个数 N 代表点的个数，你的程序要开始向用户（评测机）询问某两个点之间的距离是否超过1， **你的程序的询问** 就是 **输出** ， **用户（评测机）的回答** 就是 **输入** 。最终，你的程序确定了有几个点对距离是不超过 1 的时候，输出答案。

这道题的目的是让我们通过询问算出 $N$ 个点中距离不超过 $1$ 的点对数量。

如果我们用纯暴力去枚举，枚举过程是： $(1,2),(1,3),...,(1,N),(2,3),(2,4),...,(2,N),...,(N-1,N)$ 

那么需要枚举 $(N-1)+(N-2)+ \cdots + 1 = \frac{N(N-1)}{2}$ 个点对。

我们定义 `left` 为左边点的编号， `right` 是右边点的编号。我们记 **点对的距离** 就是 $(left,right)$ 

枚举过程先固定 `left` ，然后 `right` 从 $left+1$ 开始枚举到 $N$ 。

这种暴力枚举需要询问 $\frac{N(N-1)}{2}$ 次

而题目中最多只允许我们询问 $2N$ 次，$\frac{N(N-1)}{2} \le 2N$ 得出 $N \le 5$ ，由此得知，只有当 $N$ 不超过 $5$ 时，我们才能询问完所有情况，当 $N$ 大于 $5$ 的时候就没办法询问完了。那么有什么方法可以减少我们的询问次数呢？

**如果你知道滑动窗口的话，可以直接跳转思路2** 

### 思路1：双指针 + 利用单调性进行区间批量计数

这个思路是最接近题目本质的，就是优化计数方式。和滑动窗口大差不差，但是推导更接近底层原理。

我们令 `cnt` 为符合条件的点对数量

我们打算去寻找每个 `left` 有多少满足的点对数

**将 $left$ 固定：**  

- `Yes` ：说明当前 $(left,right)$ 是一个答案
  - `cnt++` 
  - `right++` （继续寻找这个 $left$ 的答案）
- `No`：当前 $left$ 已经不能继续扩大右端点
  - `left++` （换下一个 $left$ ）
  - 同时利用之前的信息补充新 $left$ 产生的一部分答案

**如果难以理解，那么请看下面的详细解析：** 

由题目条件可以得到，点是按 **编号顺序从左往右排列** 的，那么就可以得出几条性质：

- 如果 $(left,right) \le 1$ ，该点对符合条件， `cnt` 加 $1$ ，继续看 $(left,right+1)$ 。

  ```cpp
  cnt++;
  right++;
  ```

- 如果在 $right+1$ 了以后遇到 $(left,right)>1$ ，就没有必要再去枚举 $(left,right+1)$ 到 $(left,N)$ 了，因为这些肯定超过 $1$ ，于是可以直接跳到询问 $(left+1,left+2)$ ，又由于 $(left+1,left+2)$ 到 $(left+1,right-1)$ 所有点对都包含在已经询问过并且符合条件的 $(left,right-1)$ 中，因此 `cnt` 可以直接加上 $right-left-2$ 。然后去查询 $(left+1,right)$ 。

  ```cpp
  cnt += max(right-left-2, 0); // 避免小于0的情况发生
  left++;
  ```

> `cnt` 代表符合条件的点对数，在这里我们通过观察左节点的所有符合条件的点对来累加进去。

**考虑一下有无特殊情况（尤其是边界情况）：** 

- **符合条件时 $right++$ 的特殊情况：** 

  当 $right == n$ 的时候， $right$ 再加 $1$ 就越界了，这种情况属于右指针已经到头了，且窗口仍满足条件。那么后续就不用询问了，该窗口内的所有点对都符合条件。加上以后退出循环。

  ```cpp
  if (right == n) {
      left++;
      cnt += ((right-left) + 1) * (right-left) / 2;
  	break;
  }
  ```

- **不符合条件时 $left++$ 的特殊情况：** 

  当 $left+1==right$ 的时候， $left$ 再加 $1$ 就与 $right$ 重合了，我们要寻找的是点对，所以 $right$ 应同时右移。

  当 $right==n$ 的时候， $right$ 无法右移，那么就退出循环。

  ```cpp
  if (left + 1 == right) {
      if (right == n) {
          break;
      }
      left++;
      right++;
      continue;
  }
  ```


这样的话，我们的询问次数就可以降低到 $2N$ 以内了。

> **为什么次数可以降低到2N以内呢？** 
>
> $X$ 和 $Y$ 一直在累加（向右移动），不存在减小（向左移动）的情况，每次要不 $X+1$ ,要不就 $Y+1$ ，每个 $(X,Y)$ 都询问一次，那么需要 $(N-1)+(N-2)=2N-3$ 次，满足题目询问次数最多 $2N$ 的情况。

#### AC代码

```cpp
#include <iostream>
using namespace std;
int main() {
    int n;
    cin >> n;
    string ans;
    int left = 1, right = 2;
    int cnt = 0; // 满足距离不超过1的点对数
    do {
        cout << "? " << left << " " << right << endl;
        cin >> ans;
        if (ans == "Yes") { // (left,right)不超过1
			cnt++;
            if (right == n) {
                left++;
                cnt += ((right-left) + 1) * (right-left) / 2;
                break;
            }
            right++;
        } else { // 超过1
            if (left + 1 == right) {
                if (right == n) {
                    break;
                }
                left++;
                right++;
                continue;
            }
            cnt += max(right - left - 2, 0);
            left++;
        }
    } while(right <= n);
    cout << "! " << cnt << endl;
    return 0;
}
```

### 思路2：滑动窗口

思路过程和思路1大差不差，唯一的区别是在 **计数** 的时候使用的滑动窗口的特性。


