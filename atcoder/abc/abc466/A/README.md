## ABC466.A - Compromise

Time Limit: 2 sec / Memory Limit: 1024 MiB

Score : 100 points

### Problem Statement

There are *N* choices.

You will choose one of these choices. If you choose the $i-th$ choice, your happiness will be $X_i$ .

If your happiness will be negative no matter which choice you choose, output `Yes`; otherwise, output `No`.

### Constraints

- $2 \le N \le 10$ 
- $-100 \le X_i \le 100$ 
- All input values are integers.

---

### Input

The input is given from Standard Input in the following format:

```text
N
X1 X2 ... Xn
```

### Output

Output `Yes` or `No` according to the instructions in the problem statement.

---

### Sample Input 1 1

```text
4
2 0 -1 2
```

### Sample Output 1

```text
No
```

If you choose choice 1, 2, or 4, the happiness will not be negative.

---

### Sample Input 2

```text
3
-5 -2 -1
```

### Sample Output 2

```text
Yes
```

---

### Sample Input 3

```text
4
0 -2 0 -1
```

### Sample Output 3

```text
No
```

---

## 中文题面：ABC466.A - 妥协

时间限制：2 秒 / 内存限制：1024 MiB

分数：100 分

### 问题描述

有 *N* 个选项。

你将从中选择一个选项。如果选择第 *i* 个选项，你的幸福值为 $X_i$ 。

如果无论选择哪个选项，你的幸福值都是负数，则输出 `Yes`；否则输出 `No`。

### 约束条件

- $2 \le N \le 10$ 
- $-100 \le X_i \le 100$ 
- 所有输入值均为整数。

---

### 输入

输入从标准输入按以下格式给出：

```text
N
X1 X2 ... Xn
```

### 输出

根据问题描述中的指示，输出 `Yes` 或 `No`。

---

### 样例输入 1

```text
4
2 0 -1 2
```

### 样例输出 1

```text
No
```

如果选择选项 1、2 或 4，幸福值不会为负数。

---

### 样例输入 2

```text
3
-5 -2 -1
```

### 样例输出 2

```text
Yes
```

---

### 样例输入 3

```text
4
0 -2 0 -1
```

### 样例输出 3

```text
No
```

---

## 解答

这道题可以简化为：

给你 N 个数，如果全是负数，那么输出 `Yes` ，否则输出 `No` 。

那么这道题就很简单了。

### AC代码

```cpp
#include <iostream>
#include <vector>
using namespace std;
int main() {
    int n;
    cin >> n;
    vector<int> x(n);
    bool flag = true;
    for (int i = 0; i < n; i++) {
        cin >> x[i];
        if (x[i] >= 0) {
            flag = false;
        }
    }
    if (flag) {
        cout << "Yes" << endl;
    } else {
        cout << "No" << endl;
    }
    return 0;
}
```

