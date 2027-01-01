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

## 維護不變量（Invariant） {#greedy-invariant}

**做完這次選擇後，剩下的部分還有解嗎？**

1. 先寫出剩餘問題有解的條件，確認一開始成立。
2. 依照貪心策略，分別檢查每種決策做完後，條件是否仍然成立。
3. 走到終點時，利用這個條件確認構造完成。

**例一：從 $1\sim x$ 選出總和為 $q$ 的子集**

令 $S_x=1+\cdots+x$。可以湊出的整數恰好是 $[0,S_x]$，因此要維持 $0\le q\le S_x$。

* $q\ge x$ 時選 $x$，剩餘需求 $q-x\le S_x-x=S_{x-1}$，且 $q-x\ge 0$。
* $q<x$ 時跳過 $x$，剩餘需求 $0\le q\le x-1\le S_{x-1}$。

每處理一個數，可用的範圍就縮小一次。最後只剩 $[0,0]$，所以一定能湊完。

Ref. [Biweekly Contest #170 Q3－連續子集和與貪心證明](../contest/leetcode/2026_S4.md#biweekly-contest-170-vp)

**例二：相鄰字母不同，且字典序最小**

以 `AAHIITVVVV` 為例，填完 `AHA` 後，剩下 `IITVVVV`。如果繼續選最小的 `I`，就只剩 `ITVVVV`。兩個其他字母最多只能隔開三個 `V`，所以這一步必須先放 `V`。

每次從小到大試放與上一個字母不同的 $c$。放完後若剩下 $r$ 個字母，要同時滿足：

* 剛放的 $c$ 不能緊接著再放，剩餘次數最多為 $\lfloor r/2\rfloor$。
* 其他字母可以從下一格開始放，各自剩餘次數最多為 $\lceil r/2\rceil$。

Ref. [CSES－String Reorder](../CSES/Introductory_Problems.md#23-string-reorder)

**字典序最小的證明**　維持有解的條件可以保證構造完成。要證明字典序最小，再比較第一個不同的位置。若每次都選擇能讓後續有解的最小元素，其他合法答案在該位置就不可能更小。
