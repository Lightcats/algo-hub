# 0042. 接雨水

给定 `n` 个非负整数表示每个宽度为 `1` 的柱子的高度图，计算按此排列的柱子，下雨之后能接多少雨水。

---

**示例1：** 

![rainwatertrap](images/rainwatertrap.png)

> **输入：** height = [0,1,0,2,1,0,1,3,2,1,2,1]
>
> **输出：** 6
>
> **解释：** 上面是由数组 [0,1,0,2,1,0,1,3,2,1,2,1] 表示的高度图，在这种情况下，可以接 6 个单位的雨水（蓝色部分表示雨水）。

**示例2：** 

> **输入：** height = [4,2,0,3,2,5]
>
> **输出：** 6

---

**提示：** 

- $n == height.length$ 
- $1 <= n <= 2 * 10^4$ 
- $0 <= height[i] <= 10^5$ 

---

## 解答：

### 思路1：峰值匹配法

> 偏暴力，循环逐一匹配，仅供娱乐，学习思路。
>
> 时间复杂度： $O(n^2)$ 
>
> 空间复杂度： $O(n)$ 

观察可以得知，储水区域总是出现在某两个局部峰值（类似于小山丘）中间。

![1](images/1.png)



#### 寻找所有局部峰值：

我们要寻找的局部峰值就是图中的 **所有极大值** 。

我们可以通过数组 **单调性的变化** 来寻找极大值，开始时默认递增，当不满足递增条件时，上一个点就是极大值点，然后将这一次的递减操作做完，直至重新递增。

然后观察是否有其他特殊情况：

我们发现最右侧的柱子即使为递增状态，它也是局部峰值，如图所示，下标 11 不是极大值点，但它是局部峰值。

![3](images/3.png)

相关代码如下：

```cpp
// 寻找所有局部峰值，记录在布尔标记数组 local_max 中
vector<bool> local_max(n, false); // 局部峰值数组
{
    int i = 1;
    while (i < n) {
        if (height[i] < height[i - 1]) { // 出现递减时
            local_max[i - 1] = true; // 前一个点为极大值点/局部峰值点
            while (i < n && height[i] <= height[i - 1]) { // 将单调递减的区域遍历完
                i++;
            }
        } else { // 仍为递增，不进行操作
            i++;
        }
    }
    if (height[n - 1] >= height[n - 2]) { // 最后一个柱子为局部峰值的特殊情况
        local_max[n - 1] = true;
    }
}
```



#### 寻找储水区间并计算储水量：

如图所示，我们可以找到局部峰值的下标为： 1, 3, 7, 10 。该图的储水区间为 1-3, 3-7, 7-10 三个区间。

> 有的同学问：第三个局部峰值不是 8-10 么？
>
> 因为我们只看局部峰值的下标，储水量是由储水区域两侧柱子的最小值来决定的，因此 8-10 与 7-10 并无差别。

![1](images/1.png)

那么有聪明的就要问了：我找到局部峰值以后，储水区间就是相邻的两个局部峰值之间的区域么？

答案是 **否定** 的。

我给出以下示例：

![2](images/2.png)

这时候发现，局部峰值的下标仍为：1, 3, 7, 10。但是储水区间变成了 1-3, 3-10。我们发现局部峰值 7 没有被使用到，所以我们要进行峰值匹配，寻找可以配对的局部峰值。

匹配有两个要求：

1. 储水区间 **不能重合** 

2. 确定了左峰值以后，找右峰值需要满足：寻找 **高度大于或等于左峰值** 且离左峰值 **最近** 的柱子，如果不存在，那么寻找 **高度最高** 的柱子

   > 要求2是怎么想出来的？
   >
   > 同学们可以自行思考一下，我们确定了左侧峰值以后，往里面装水，到右侧哪根柱子使得水不会溢出来。

然后由局部峰值从左至右匹配，注意某一峰值在匹配的时候可能 **跨越** 其他峰值，这些被跨越的峰值就不用匹配了，因为储水区间不能重合，这些被跨越的峰值已经被其他匹配的峰值储的水 **淹没** 了。

通过每个储水区间的 **两侧最小峰值高度与区间内各下标的柱子高度之差** 来累加每个下标能储蓄的水量，得到该区间的储水量。

代码如下：

```cpp
int ans = 0; // 总储水量
int left = 0;
while (left < n) {
    if (local_max[left]) {
        // 已知左峰值下标 left ，寻找右峰值
        int right = -1;
        for (int p = left + 1; p < n; p++) {
            if (local_max[p]) {
                if (height[p] >= height[left]) { // 找到高度大于或等于左峰值的柱子
                    right = p;
                    break; // 从左往右遍历，找到就是最近的，所以直接退出循环
                }
                if (right == -1 || height[p] > height[right]) { // 寻找高度最高的柱子
                    right = p;
                }
            }
        }

        if (right == -1) { // 右侧无局部峰值，即右侧无储水区间，则退出循环
            break;
        }

        int s = 0; // 储水区间的储水量
        int height_min = min(height[left], height[right]); // 储水区间双侧柱子高度的最小值
        for (int i = left; i <= right; i++) {
            s += max(height_min - height[i], 0); // 保证单格储水量非负
        }
        ans += s;
        left = right;
    } else {
        left++;
    }
}
```

然后累加每个储水区间的储水量得到最终答案。

#### AC代码：

```cpp
class Solution {
public:
    int trap(vector<int>& height) {
        int n = height.size();

        if (n < 3) { // 宽度小于3，无法储水
            return 0;
        }
        
        vector<bool> local_max(n, false); // 局部峰值数组
        {
            int i = 1;
            while (i < n) {
                if (height[i] < height[i - 1]) { // 出现递减时
                    local_max[i - 1] = true; // 前一个点为极大值点/局部峰值点
                    while (i < n && height[i] <= height[i - 1]) { // 将单调递减的区域遍历完
                        i++;
                    }
                } else { // 仍为递增，不进行操作
                    i++;
                }
            }
            if (height[n - 1] >= height[n - 2]) { // 最后一个柱子为局部峰值的特殊情况
                local_max[n - 1] = true;
            }
        }

        int ans = 0; // 总储水量
        int left = 0;
        while (left < n) {
            if (local_max[left]) {
                // 已知左峰值下标 left ，寻找右峰值
                int right = -1;
                for (int p = left + 1; p < n; p++) {
                    if (local_max[p]) {
                        if (height[p] >= height[left]) { // 找到高度大于或等于左峰值的柱子
                            right = p;
                            break; // 从左往右遍历，找到就是最近的，所以直接退出循环
                        }
                        if (right == -1 || height[p] > height[right]) { // 寻找高度最高的柱子
                            right = p;
                        }
                    }
                }

                if (right == -1) { // 右侧无局部峰值，即右侧无储水区间，则退出循环
                    break;
                }

                int s = 0; // 储水区间的储水量
                int height_min = min(height[left], height[right]); // 储水区间双侧柱子高度的最小值
                for (int i = left; i <= right; i++) {
                    s += max(height_min - height[i], 0); // 保证单格储水量非负
                }
                ans += s;
                left = right;
            } else {
                left++;
            }
        }

        return ans;
    }
};
```

---

### 思路2：双指针法

有没有一种方法可以让算法的时间复杂度给降到 $O(n)$ 呢，答案是有的，接下来介绍 **双指针** 大法。

在计算储水区间的时候，如果要将时间复杂度降低到 $O(n)$ ，在遍历下标的时候就要同步计算该下标的储水量了。

#### 原理：

那么每个下标的储水量是由什么确定的呢？

- 由它 **两侧** **最高的两根柱子** 中 **最矮** 的柱子高度 `h_min` 来决定。则该下标的储水量为 $h\_min - height[i]$ 

如图：

![2](images/2.png)

- 对于下标 2 来说，左侧最高的柱子为 1 ，右侧最高的柱子为 3，10。其中最矮的是 1 （高度为 1 ），所以储水量为 1 - 0 = 1 。

- 对于下标 6 来说，左侧最高的柱子为 3 ，右侧最高的柱子为 10 。其中最矮的是 3，10 （高度为 4 ），所以储水量为 4 - 1 = 3 。

再举个例子，如图：

![1](images/1.png)

- 对于下标 5 来说，左侧最高的柱子为 3 ，右侧最高的柱子为 7 。其中最矮的是 3 （高度为 2 ），所以储水量为 2 - 0 = 2 。

这样应该理解了吧 awa 

那么知道了每个下标的储水量是由两侧的最高柱子决定的，为了 $O(n)$ 的时间复杂度，我们不可能在遍历每一个下标的时候去每次找两侧最高柱子是谁，那样时间复杂度照样是 $O(n^2)$ ，那怎么办？

既然要找的两侧的最大值，那我们干脆从 **两侧** 开始遍历，这就引出了我们这个思路的大法： **双指针** 。

定义两个指针 `left` 和 `right` ，从两侧往中心遍历，每次移动记录两侧的最大值 `left_max` 和 `right_max` 。

> left_max 不包括 left 指向位置本身，right 同理。
>
> 它们俩是记录两侧的最高值来计算指向下标位置的储水量的，因此不能把要计算的区域包含进去。

#### 指针如何移动：

那么就有疑问了，如何移动呢？指针呆在两侧，我是先移动 `left` 还是 `right` 呢？

根据常理，我们可以得到：

- 水会从矮的地方漏出去。

假如 $left\_max < right\_max$ 即左侧最高柱子的高度低，那么对于左侧这根柱子往右的区域来说，它储水量的起点就是它的高度本身，因为右侧有比它更高的柱子挡着，使他不会漏出去，我们可以直接算出左侧 `left` 指向下标的储水量。

> 假如我们先计算右侧 `right` 指向下标的储水量的话，因为右侧最高柱子比目前左侧最高柱子高，现在直接进行计算的话我们就是用左侧高度来计算，如果左侧在右移过程中遇到了比之前更高的柱子，那么我们计算的值就会偏小。

简单来说就是：

对于 right 来说，它的右边已经处理完了，它的右侧最高柱子已经确定了，但是左侧最高柱子还没有确定，因为它左侧还没有遍历完。在

- 当 $left\_max > right\_max$ 时：

  左侧的最高柱子只会变得更高，不会降低。它两侧最高柱子的最矮柱子就是它右侧的最高柱子，高度为 right_max。

  所以 right 下标的储水量可以确定了。

- 当 $left\_max < right\_max$ 时：

  左侧的最高柱子还会变高，还不确定两侧谁更矮，因此暂时无法计算。

由上面的分析可知， **最大值较小侧的指针先移动** 。

#### AC代码：

```cpp
class Solution {
public:
    int trap(vector<int>& height) {
        int n = height.size();
        if (n < 3) { // 宽度小于3，无法储水
            return 0;
        }

        int ans = 0;
        int left = 1, right = n - 2; // 最两边肯定没法储水，因此跳过 0 和 n-1
        int left_max = height[0], right_max = height[n - 1];
        while (left <= right) {
            if (left_max <= right_max) {
                ans += max(left_max - height[left], 0);
                left_max = max(left_max, height[left]);
                left++;
            } else {
                ans += max(right_max - height[right], 0);
                right_max = max(right_max, height[right]);
                right--;
            }
        }

        return ans;
    }
};
```

---

### 思路3：预处理法

由 **思路2** 中的：每个下标的储水量是由它 **两侧** **最高的两根柱子** 中 **最矮** 的柱子高度 `h_min` 来决定的。

我们可以想到先预处理一下每个下标的左侧最高柱子和右侧最高柱子，记录到两个数组中，这样我们就可以在遍历的时候同步计算了。

#### AC代码：

```cpp
class Solution {
public:
    int trap(vector<int>& height) {
        int n = height.size();
        if (n < 3) {
            return 0;
        }

        // 左侧最高柱子记录数组 left_max
        vector<int> left_max(n);
        left_max[0] = height[0];
        for (int i = 1; i < n; i++) {
            left_max[i] = max(left_max[i - 1], height[i]);
        }

        //右侧最高柱子记录数组 right_max
        vector<int> right_max(n);
        right_max[n - 1] = height[n - 1];
        for (int i = n - 2; i >= 0; i--) {
            right_max[i] = max(right_max[i + 1], height[i]);
        }

        int ans = 0;
        for (int i = 0; i < n; i++) {
            ans += max(min(left_max[i], right_max[i]) - height[i], 0);
        }

        return ans;
    }
};
```

