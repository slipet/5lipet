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


#### 相鄰不同與不同元素配對

設 $n$ 為陣列 $a$ 的長度，$m$ 為陣列中單一元素的最大出現次數。

**問題一**　能否重新排列 $a$，使所有相鄰元素都不同？若可以，如何構造？

**答**　若 $m \le n-m+1$ 則有解，否則無解。其餘 $n-m$ 個元素最多能提供 $n-m+1$ 個空位，供出現次數最多的元素插入。

先填偶數下標，再填奇數下標。先放出現次數最多的元素，其餘元素順序任意，相同的元素一次填完。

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

**問題二**　每次刪除 $a$ 中兩個不同的元素，最多能操作幾次？

**答**　最多操作 $\min\left(\left\lfloor \frac{n}{2} \right\rfloor, n-m\right)$ 次。

**問題三**　每次刪除 $a$ 中一個元素或兩個不同的元素，最少要操作幾次才能刪完？

**答**　最少操作 $\max\left(\left\lceil \frac{n}{2} \right\rceil, m\right)$ 次。

參考：[LeetCode 貪心題單](https://leetcode.cn/discuss/post/3091107/fen-xiang-gun-ti-dan-tan-xin-ji-ben-tan-k58yb/)
