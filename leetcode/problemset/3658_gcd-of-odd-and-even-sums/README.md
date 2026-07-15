# 3658. 奇数和与偶数和的最大公约数

给你一个整数 `n` 。请你计算以下两个值的 **最大公约数** （GCD）：

- `sumOdd` ：最小的 `n` 个正奇数的总和。
- `sumEven` ：最小的 `n` 个正偶数的总和。

返回 `sumOdd` 和 `sumEven` 的 **GCD** 。

---

**示例1：** 

> **输入：** n = 4
>
> **输出：** 4
>
> **解释：** 
>
> - 前 4 个奇数的总和 `sumOdd = 1 + 3 + 5 + 7 = 16` 
> - 前 4 个偶数的总和 `sumEven = 2 + 4 + 6 + 8 = 20` 
>
> 因此， `GCD(sumOdd, sumEven) = GCD(16, 20) = 4` 。

**示例2：** 

> **输入：** n = 5
>
> **输出：** 5
>
> **解释：** 
>
> - 前 5 个奇数的总和 `sumOdd = 1 + 3 + 5 + 7 + 9 = 25` 
> - 前 5 个偶数的总和 `sumEven = 2 + 4 + 6 + 8 + 10 = 30` 
>
> 因此， `GCD(sumOdd, sumEven) = GCD(25, 30) = 5` 。

---

**提示：** 

- $1 <= n <= 1000$ 

---

## 解答：

### 思路1：直接计算

将 sumOdd 和 sumEven 都算出来，直接计算两者的 GCD 输出。

#### AC代码：

```cpp
class Solution {
public:
    int gcdOfOddEvenSums(int n) {
        int sumOdd = 0, sumEven = 0;
        for (int i = 0; i < n; i++) {
            sumOdd += 1 + 2 * i; // 每次加上第 i+1 项
            sumEven += 2 + 2 * i;
        }
        int ans = gcd(sumOdd, sumEven); // 需要用到头文件 <numeric> 中的 std::gcd 函数
        return ans;
    }
};
```

#### 复杂度分析：

- 时间复杂度： $O(n)$ 
- 空间复杂度： $O(1)$ 

---

### 思路2：数学公式

由数学公式（等差数列求和）推导以下我们可以得到：

- $sumOdd = 1 + 3 + \cdots + (2n-1) = \frac{(1 + (2n-1)) \times n}{2} = n^2$ 
- $sumEven = 2 + 4 + \cdots + 2n = \frac{(2 + 2n) \times n}{2} = n(n+1)$ 
- $GCD(sumOdd, sumEven) = GCD(n^2,n(n+1)) = n$ （因为 $n$ 与 $n+1$ 互质）

因此答案就是 `n` 。简单吧？

#### AC代码：

```cpp
class Solution {
public:
    int gcdOfOddEvenSums(int n) {
        return n;
    }
};
```

#### 复杂度分析：

- 时间复杂度： $O(1)$ 
- 空间复杂度： $O(1)$ 

---

