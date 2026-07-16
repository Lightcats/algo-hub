## ABC466.B - Representative Balls

Time Limit: 2 sec / Memory Limit: 1024 MiB

Score : 200 points

### Problem Statement

There are $N$ balls.

The color of the *i*-th ball is $C_i$ , and its size is $S_i$ . Here, the colors are represented by integers $1,2,…,M$ .

For $k=1,2,…,M$ , output the maximum size of a ball of color $k$ , or `-1` if there is no ball of color $k$ .

### Constraints

- $1≤N,M≤100$ 
- $1≤C_i≤M$ 
- $1≤S_i≤100$ 
- All input values are integers.

---

### Input

The input is given from Standard Input in the following format:

```text
N M
C1 S1
C2 S2
...
Cn Sn
```

### Output

In the order $k=1,2,…,M$ , output the maximum size of a ball of color $k$ if such a ball exists, or `-1` otherwise, separated by spaces.

### Sample Input 1

```text
4 5
1 3
2 10
1 7
4 9
```

### Sample Output 1

```text
7 10 -1 9 -1
```

The maximum size of a ball of color **1** is **7** , that of a ball of color **2** is **10** , and that of a ball of color **4** is **9** .

There is no ball of color **3** or color **5** .

### Sample Input 2

```text
5 5
2 6
5 12
5 2
5 9
2 7
```

### Sample Output 2

```text
-1 7 -1 -1 12
```

---

## 中文题面：ABC466.B - 代表球

### 问题描述

有 $N$ 个球。

第 $i$ 个球的颜色为 $C_i$ ，大小为 $S_i$ 。这里，颜色用整数 $1,2,\dots,M$ 表示。

对于 $k=1,2,\dots,M$ ，输出颜色为 $k$ 的球的最大尺寸，如果不存在颜色为 $k$ 的球，则输出 `-1`。

### 约束条件

- $1 \le N, M \le 100$
- $1 \le C_i \le M$
- $1 \le S_i \le 100$
- 所有输入值均为整数。

---

### 输入

输入从标准输入按以下格式给出：

```text
N M
C1 S1
C2 S2
...
CN SN
```

### 输出

按照 $k=1,2,\dots,M$ 的顺序，输出颜色为 $k$ 的球的最大尺寸（如果存在），否则输出 `-1`，用空格分隔。

### 样例输入1

```text
4 5
1 3
2 10
1 7
4 9
```

### 样例输出1

```text
7 10 -1 9 -1
```

颜色 **1** 的球的最大尺寸为 **7**，颜色 **2** 的球的最大尺寸为 **10**，颜色 **4** 的球的最大尺寸为 **9**。

不存在颜色 **3** 或颜色 **5** 的球。

### 样例输入2

```text
5 5
2 6
5 12
5 2
5 9
2 7
```

### 样例输出2

```text
-1 7 -1 -1 12
```

---

## 解答

这道题的目的是输出颜色为 $k$ ( $k=1,2,…,M$ )的球的最大尺寸。那么我们只要关注最大尺寸就行。

可以直接用数组记录所有颜色的最大型号。

### AC代码

```cpp
#include <iostream>
#include <vector>
using namespace std;
int main() {
    int n, m;
    cin >> n >> m;
    vector<int> s_max(m + 1, -1); // 初始化为-1
    for (int i = 0; i < n; i++) {
        int ci, si;
        cin >> ci >> si;
        s_max[ci] = max(s_max[ci], si); // 记录最大尺寸
    }
    for (int i = 1; i <= m; i++) {
        cout << s_max[i] << " ";
    }
    cout << endl;
    return 0;
}
```

