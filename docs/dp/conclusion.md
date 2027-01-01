# Conclusion

放一些 DP 的心得/小結論

## 狀態設計

* 當狀態數有限，但是值域很大時可以使用 hash table + encoding 

    * [3490. Count Beautiful Numbers](https://leetcode.com/problems/count-beautiful-numbers/description/)
  

### 至多/恰好/至少

#### 至多

只有在 $f(\ge 0)$ 的時候都是合法值

* 可以利用 **恰好** 轉換，計算中同時統計答案

#### 恰好

只有在 $f(0)$ 的時候會是合法值

#### 至少

只有在 $f(\le 0)$ 的時候是合法值

* 假設 $f(k, i)$ 要在前 i 個中操作 **至少 k** 可以初始化成

    ```cpp
    //1.
    f[0][0] = 0;
    for(int k = 0; k <= K; ++k) {
        ...
        for(int i = 0; i < n; ++i) {
            //1-1
            f[k][i + 1] = op(f[k][i], f[max(0, k - 1)][max(0, p)] + cost());
            //1-2
            f[k][i + 1] = f[k][i];
            if(k > 0) {/*do....other*/}
        }
    }

    //2.
    ranges::fill(f[0], 0);
    //start at k = 1
    for(int k = 1; k <= K; ++k) {
        ....
    }
    ```
* [3505. 使 K 个子数组内元素相等的最少操作数](https://leetcode.cn/problems/minimum-operations-to-make-elements-within-k-subarrays-equal/description/)

## Multi-kadane

這是我自己取的名字。

求子陣列的最佳值時，可以嘗試固定右端點 $i$。$f[i]$ 表示 **必須以 $i$ 結尾** 的最佳結果，$ans$ 則記錄目前所有合法結尾中的最佳結果。

**同一個狀態下，什麼時候可以只保留 $A$、捨棄 $B$？只要 $B$ 能接的後綴，$A$ 都能接，而且接完後 $A$ 仍然不劣於 $B$。**

若操作只作用在一段 subarray 上，可以用 $f_0, f_1, f_2$ 分別表示這段 subarray **前**、**中**、**後** 的狀態。

```
|-----f0----|-----f1----|-----f2----|
```

以普通 Kadane 為例，$f_1$ 表示 **以 $i$ 結尾** 的最大子陣列和。還沒選任何元素時 $f_0=0$，所以

$$
f_1 = \max(f_1, f_0) + x_i
= \max\left(\underbrace{f_1 + x_i}_{\text{接}},\ \underbrace{x_i}_{\text{不接}}\right)
$$

推廣到多個狀態時，每個狀態都要想清楚兩件事。

* **接**：可以從哪些狀態轉移？要滿足什麼條件？
* **不接**：依照這個狀態的定義，重新開始時該給什麼值？

!!! example "LC 3738 · 替換至多一個元素後的最長非遞減子陣列"

    [題目](https://leetcode.cn/problems/longest-non-decreasing-subarray-after-replacing-at-most-one-element/description/) · [Biweekly 169 Q3](https://leetcode.com/contest/biweekly-contest-169/)

    接不上時，不能加 `0` 保留舊長度。未修改時從長度 `1` 開始，修改前一個元素時可從長度 `2` 開始。

!!! example "LC 3434 · 子陣列操作後的最大頻率"

    [題目](https://leetcode.cn/problems/maximum-frequency-after-subarray-operation/description/)

    `f0`、`f1[x]`、`f2` 分別對應修改前、修改中、修改後。`f1[x]` 記錄選擇把區間內的 `x` 變成 `k` 時，前綴中最多有幾個 `k`。

    ```cpp
    for (int x : nums) {
        f2 = max(f2, ranges::max(f1)) + (x == k);
        f1[x] = max(f1[x], f0) + 1;
        f0 += (x == k);
    }
    // 修改區間可能延伸到最後一個元素
    return max(f2, ranges::max(f1));
    ```

!!! example "LC 3984 · 可整除遊戲"

    [題目](https://leetcode.cn/problems/divisible-game/description/)

    固定 $k$，若 $x$ 可以被 $k$ 整除，貢獻為 $+x$，否則為 $-x$。這樣就能用 Maximum Subarray Sum 求出這個 $k$ 的最大分差。

??? example "反例 · 什麼時候不能只保留最大值？"

    **最大乘積子陣列**　以 `[-2, 5, -2]` 為例，走到 `5` 時，兩個候選乘積為 $5$ 和 $-10$。接上 $-2$ 後，分別變成 $-10$ 和 $20$。乘上負數會讓大小關係反轉，所以要同時維護最大值與最小值。

    **子陣列和不超過 $k$ 的最大和**　以 `[2, 2, 3]`、$k=5$ 為例，走到第二個 `2` 時，兩個候選和為 $4$ 和 $2$。接上 $3$ 後，$4+3$ 超過上限，$2+3$ 卻剛好等於 $5$。

## 利用 f(i - 1) 將前綴最優狀態轉移

* Leetcode [#2320. 统计放置房子的方式数](https://leetcode.cn/problems/count-number-of-ways-to-place-houses/description/)

    Transition function: $f(i) = f(i - 1) + f(i - 2)$
    Initial: $f(0) = 1, f(1) = 2$

    $f(0)$ 代表選擇為空的方案數，$f(1)$ 代表選擇 $\{\{\emptyset\}, \{1\}\}$ 兩種方案。
    
    對於位置 i 來說有兩種選擇:

    1. 選擇當前位置: 構造出以當前位置為結尾可以產生出的合法方案，有 $f(i - 2)$ 個方案數。

    2. 不選擇當前位置: 不選當前位置可以產生出的方案，此時有 $f(i - 1)$ 個。

    $f(i-1)$ 代表不選第 $i$ 個位置的方案數（繼承前綴所有可能）；$f(i-2)$ 代表選擇第 $i$ 個位置的方案數（受限於相鄰約束）。

* Leetcode [3186. 施咒的最大总伤害](https://leetcode.cn/problems/maximum-total-damage-with-spell-casting/description/)

    Transition function: $f(i) = max(f(i - 1), f(j) + x \times n)$

    值域的打家劫舍只能取間隔超過 2 的元素。$f(i - 1)$ 的值同時也隱含著 $f(i - 2)$ 為最優的可能性。而 j 則是剛好 $< x - 2$ 的位置。
    
## 利用剩餘最優結果進行優化

也就是假設剩餘"最優"結果都沒辦法使當前結果更好，那就不繼續下去。

* [leetcode #3459. 最长 V 形对角线段的长度](https://leetcode.cn/problems/length-of-longest-v-shaped-diagonal-segment/description/)
    因為網格的大小固定，透過剩下路徑可能的長度進行減枝。

## 容斥

