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

主要的架構是求子數組和，$x_i$ 在符合某個限制下的貢獻為 $+f(x_i)$ 不符合情況時 $-g(x_i)$。

題目通常會有多個限制需要計算其中一個限制作用在同一個陣列上時的子數組和。

* 求 subarray 的問題，或是求多個 subarray 的問題，透過 kadane 的思想，可以定義狀態為 $f_0, f_1, f_2, ...$ ，$f_0$ 表示第一個 subarray **前**的結果，$f_1$ 表示第一個 subarray **中**，$f_2$ 表示第一個 subarray **後**的結果:

    ```cpp
    |-----f0----|-----f1----|-----f2----|
    ```
    
    以 kadane 為例子，轉移方程為 $f_1 = max(f_1, f_0) + x$，因為 $f_0$ 都為空，所以普通的 kadane $f_0$ 會是 0。

    * [3434. 子数组操作后的最大频率](https://leetcode.cn/problems/maximum-frequency-after-subarray-operation/description/?envType=problem-list-v2&envId=1VhVUpsv)

        這題利用上面的想法，把狀態定義成 $f_0, f_1, f_2$ ，分別表示:

        * $f_0:$ 被修改的子數組的左邊
        * $f_1:$ 被修改的子數組
        * $f_2:$ 被修改的子數組的右邊

        轉移方程為:

        \[
        \begin{array}{ll}
            f_2 = max(f_2, max(f_1[x])) + (x == k)\\
            f_1[x] = max(f_1[x], f_0) + 1\\
            f_0 = f_0 + (x == k)
        \end{array}
        \]

    * **利用狀態定義可以推廣到 > 1 以上的 subarray 應用**

* [3984. 可整除游戏](https://leetcode.cn/problems/divisible-game/description/)

**Biweekly #169 Q3｜貢獻為 0，還是不能延伸？**

寫這題時，我可能把 Maximum Subarray Sum 的「以 `i` 結尾的最大和」跟這題的「以 `i` 結尾的最長非遞減子陣列長度」混在一起了。

用 `[3, 5, 1, 3, 1]` 手推。從 `5` 走到 `1` 時，`f[0]` 還沒用過修改，前一段已經接不上，只能從 `1` 重新開始。

```cpp
f[0] += (x >= pre0);             // 錯：加 0 仍保留長度 2
f[0] = x >= pre0 ? f[0] + 1 : 1; // 對：以 1 結尾的長度是 1
```

`f[1]` 只負責把舊的 `f[0]` 往後傳一輪，空一格給下一輪的 `f[2]` 跨過被修改的元素。`f[2]` 的每個轉移來源也要先判斷能不能接，再計算長度。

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

