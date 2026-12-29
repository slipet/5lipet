# Greedy

## Median


### 中位數貪心

* [中位數貪心及其證明](https://zhuanlan.zhihu.com/p/1922938031687595039)

* 簡單證明 - 剝洋蔥法

* problem:
    

### Median alignment (中位數對齊問題)

    

* problem:

    * [Minimum Adjacent Swaps for K Consecutive Ones](https://leetcode.cn/problems/minimum-adjacent-swaps-for-k-consecutive-ones/description/)
    
    * [D. A and B](https://codeforces.com/contest/2149/problem/D)


## 思想/小結論

#### 替換/取代 操作

* 貢獻法

    對於取代或是替換操作，可以有兩種選擇:

    1. 不操作: 此時的貢獻是原本的 $g$

    2. 操作: 此時的貢獻是減去原本的 $g$ ，加上操作後產生的貢獻 $g'$

    $$cost = max(g, g' - g)$$

    * Leetcode [#2321. 拼接数组的最大分数](https://leetcode.cn/problems/maximum-score-of-spliced-array/description/)

        可以知道最後的答案會是 $$\sum_i{nums1[i]} + (nums2[left] + ... +nums2[right]) - (nums1[right] + ... +nums1[right])$$

        因此核心思想是找最大子數組 $diff[i] = nums2[i] - nums2[i]$ 的和:

        $$\sum_i{nums1[i]} + diff[left] + ... + diff[right]$$

        對於 $nums2$ 同理。


#### 重新排列使相鄰元素不同

* 有解條件為 `mx <= (n + 1) / 2`，其中 `mx` 為最大出現次數。
* 先填出現次數最多的元素，其餘元素順序任意，相同的元素一次填完。
* 先填偶數下標，再填奇數下標。例如 `n = 8` 時，依序填入 `0, 2, 4, 6, 1, 3, 5, 7`。

```cpp
int i = 0;
auto fill = [&](int x, int k) {
    while (k--) {
        if (i >= n) i = 1;
        ans[i] = x;
        i += 2;
    }
};
```
