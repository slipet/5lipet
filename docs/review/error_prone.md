# Error Prone

從比賽檢討整理容易出錯的觀念、解題推導和例題。賽中速查見 [Stuck Ideas](stuck.md)。

## 構造測資

**送出前，挑一個最不放心的轉移，先想要測的行為，再填數字。**

1. 先寫下哪個行為應該發生，或哪個行為應該被擋下。
2. 選一組小測資，讓其他條件都滿足，並讓這個行為一旦判錯就會改變答案。
3. 先手算預期答案，再跑程式比對。

像 Weekly Contest 530 Q3，要確認選過數位看板、接上一面普通看板之後，仍然不能再選數位看板。可以用三個間距至少為 `2 * gap` 的城市，把兩端的數位看板收益設高，讓錯誤地多選一面數位看板會拉高答案。

[Weekly Contest 530 Q3 檢討](../contest/leetcode/2026_S4.md#weekly-contest-530)

## 前後綴分解 { #prefix-suffix }

固定中點或切點，分別統計左右兩側，再合併這個切點的貢獻。

**左右端點按值配對。** Biweekly 194 Q3 原先把固定切點後的配對數估成 $O(n^3)$。實際上，固定切點後，左右能否配對只取決於兩段的字元種類數是否相同。設 $L[c]$、$R[c]$ 為兩側種類數等於 $c$ 的端點數，這一刀的貢獻就是 $\sum_c L[c]R[c]$。左右各掃一次即可統計，整題是 $O(n^2)$。Q4 再用首次／末次出現位置，把種類數不變的整段端點一起算。 [Biweekly 194 Q3／Q4（VP）](../contest/leetcode/2026_S4.md#biweekly-contest-194-vp)

**固定右端點的去重貢獻。** Weekly 472 Q4 枚舉右端點 $r$，同值前一次出現在 $p$。對 $l \le p$ 的區間 $[l,r]$，這個值原本就出現過。只有 $p < l \le r$ 的區間因為新增 $r$ 而首次出現這個值，所以只更新這段左端點的貢獻。 [Weekly 472 Q4](../contest/leetcode/2025_S4.md#weekly-contest-472)

**區間加權和。** Weekly 530 Q4 在查詢 $[l,r]$ 時，$a[i]$ 的權重是 $i-l+1$。把它拆成 $(i+1)-l$ 後，第一部分只跟元素下標有關，第二部分的 $l$ 對整段都一樣，所以兩棵 BIT 分別維護 $(i+1)a[i]$ 和 $a[i]$ 就能回答查詢。 [Weekly 530 Q4](../contest/leetcode/2026_S4.md#weekly-contest-530)

## DP 順序/方向 { #dp-direction }

通常會以順序的方向思考 DP 但是如果多個起點會導致較難做思考/計算的話，要嘗試反向的方式定義/思考問題

---
* [4072. 一次删除后的最大交替子数组和](https://leetcode.cn/problems/maximum-alternating-subarray-sum-with-one-deletion/)
  
  這題雖然可以使用前後綴分解但是邊界條件在處理上有點麻煩。這題一開始看到最大子數組和先聯想到kadane 但是因為subarray 的開始位置有限制導致(必須為 +)我沒有往DP思考。

  但是可以發現subarray的結尾位置是沒有限制的，所以可以用反向的處理順序做DP。

  

    <details> <summary>hidden</summary>
    另外這題用交替合應該要想到狀態機DP
    </details>
---

## 解法簡單，但是起頭/過程推導卡住的題目 { #odd-length-recurrence }

---
* [4073. Count Good Strings](https://leetcode.cn/problems/count-good-strings/description/)


    a. 釐清題意
    題目要求將字串拆分，最終可以拆成若干奇數字串

    b. 先找出DP規律，枚舉最後一段奇數字串可以透過加法原理將方案數加起來
    $f(i) = f(i - 1) + f(i - 3) + f(i - 5) ....$


    <details> <summary>hidden</summary>
    c. 優化

    這是最難想到的
    我只有想到聯想到f(1) f(3) f(5)
    $f(i - 2) = f(i - 3) + f(i - 5) ....$
        
    用 $f(i - 2)$ 替換 $f(i - 3) + f(i - 5) ....$ 可以得到 $f(i) = f(i - 1) + f(i - 2)$

    d. 用矩陣快速冪計算fib
    </details>

## 解題補充

### 正難則反 { #complement-counting }

* 背包求 $\ge k$ 不好算 → 用 $all - (< k)$ 間接得到
    * 例: [2518. 好分区的数目](https://leetcode.cn/problems/number-of-great-partitions/solutions/2032009/ni-xiang-si-wei-01-bei-bao-fang-an-shu-p-v47x/)、[3333. 找到初始输入字符串 II](https://leetcode.cn/problems/find-the-original-typed-string-ii/solutions/2966856/zheng-nan-ze-fan-qian-zhui-he-you-hua-dp-5mi9/)

### 量詞取反 { #quantifier-negation }

* 「對所有 x 都滿足」不好判斷 → 取反成「存在一個 x 不滿足」，找到一個反例就能否定: $\forall x,\ P(x) \iff \neg\, \exists x,\ \neg P(x)$ → [Logic](../math/logic.md)
    * 量詞和條件要<span style="color:red">同時</span>翻: 「全班都及格」的否定是「有人不及格」，不是「全班都不及格」
    * 例: [4119. 有效整数中最少置位数目](https://leetcode.cn/problems/minimum-set-bits-in-a-valid-integer/)，對所有 x 都有 $y \,\&\, x \ne 0$ → y 不合法 $\iff$ 存在 x 使 $y \,\&\, x = 0$，即 $x \subseteq \complement_U y$ → y 合法 $\iff$「$\complement_U y$ 的子集中沒有任何 x」

### DP 轉移與例題 { #dp-transitions }

* **先分清狀態的意義。** Weekly 530 Q3 中，「最後一面是不是數位看板」和「數位額度有沒有用掉」是兩件事。接上普通看板後，下一面要檢查的距離會改變，額度仍然已用完。 [Weekly 530 Q3](../contest/leetcode/2026_S4.md#weekly-contest-530)
* **先用原始下標寫清轉移，再做位移。** Weekly 505 Q3 可以先定義 $f(i,j)$ 是前 $j$ 個元素選恰好 $i$ 段的最大值，寫清楚上一段接在哪裡、切點的合法閉區間是什麼，最後才換成實作用的下標。這樣可以逐項核對 DP 和前綴和的索引。 [Weekly 505 Q3](../contest/leetcode/2026_S2.md#weekly-contest-505)

* 起點不固定 / 開頭有限制 → 反向定義，從結尾往前
    * 例: [4072. 一次删除后的最大交替子数组和](https://leetcode.cn/problems/maximum-alternating-subarray-sum-with-one-deletion/)、[329. 矩阵中的最长递增路径](https://leetcode.cn/problems/longest-increasing-path-in-a-matrix/)
* 轉移想不到 → 先老實寫出暴力轉移，再拆式子優化
    * 例: [1937. 扣分后的最大得分](https://leetcode.cn/problems/maximum-number-of-points-with-cost/)
* 狀態同時有兩個「至少」→ 改成「恰好」: [DP Conclusion](../dp/conclusion.md)「至多/恰好/至少」
    * 例: [Weekly 505 Q3](../contest/leetcode/2026_S2.md)
* 轉移要取區間最大值 → 先想單調佇列，不要直接上線段樹
    * 例: [Weekly 505 Q3](../contest/leetcode/2026_S2.md)
* 推出 $f(i) = f(i-1) + f(i-3) + f(i-5) + \dots$ → 用 $f(i-2)$ 消掉後面那串
    * 例: [4073. Count Good Strings](https://leetcode.cn/problems/count-good-strings/)
* 「填 k 個數、和為 S」的方案數 → 放球問題: [Combination](../math/combination.md)「放球問題」
    * 例: [Weekly 512 Q3](../contest/leetcode/2026_S3.md)
* 不知道要轉移幾次 → BFS 刷表，每個狀態只走一次
    * 例: [ABC 443 F](../problems/atcoder/2026_S2.md)
* 劃分型 DP 卡住 → 試貪心，分類討論和前一個還是後一個一起處理
    * 例: [Biweekly 186 Q3](../contest/leetcode/2026_S3.md)

### 重新找解題方向

* **先估實際的枚舉量。** ABC 461 D 同時枚舉兩條有順序限制的邊界，合法組合只有 $n(n+1)/2$。比賽中只看到 $O(n^3)$ 就放棄，少算了這個常數。Weekly 490 Q4 則反過來，每個元素有乘、除、不選三種決策，應以 $3^n$ 估算，再評估折半。 [ABC 461 D](../contest/atcoder/2026_S2.md#atcoder-beginner-contest-461) · [Weekly 490 Q4](../contest/leetcode/2026_S1.md#weekly-contest-490)
* **選資料結構前先找最壞輸入。** Weekly 503 Q4 的線段樹剪枝缺少每次查詢少走多少節點的保證，最壞仍可能掃過整個陣列。先確認查詢能否離線，再評估分塊等做法。 [Weekly 503 Q4](../contest/leetcode/2026_S2.md#weekly-contest-503)

* 先把所有線索列出來，不要一看到題目就鐵頭往第一個想到的做法走
* 想得太複雜 → reset，整理現有資訊重新想
* 題目有幾個變數，就從每個變數、值域的角度各想一次
* 反向: 從結果往回推、從結尾往前
* 直接求太難 → 找中間狀態: [Conclusion](../conclusion/conclusion.md)「Indirect」
* 想到一半發現會 TLE → 馬上換方向，不要賭數據
* 不要被題單分類或熟悉的框架綁住
    * 例: [2071. 你可以安排的最多任务数目](https://leetcode.cn/problems/maximum-number-of-tasks-you-can-assign/)(雙序列貪心題單，其實是二分答案)

## 易錯

### 審題

* **操作後再做下一次操作。** Triple Removal 刪掉三個元素後，剩下的元素會重新接起來。Removal of a Sequence 每一輪也是按刪完後的新下標刪除。拿小陣列手推兩輪，就能看出每次操作套用的是哪一個版本的序列。 [Triple Removal](../contest/codeforces/2025_S4.md#c-triple-removal) · [Removal of a Sequence](../contest/codeforces/2025_S4.md#d1-removal-of-a-sequence-easy-version)
* **把等量和排列條件分開。** 0 和 1 的數量相等時，`0011` 也合法。拿它和 `0101` 對照，可以檢查有沒有自己加上相鄰交替的限制。 [Weekly 497 Q3](../contest/leetcode/2026_S2.md#weekly-contest-497)
* **對限制寫出作用對象。** 「任兩面相隔至少 `gap`」也涵蓋兩面普通看板。「至多一個負數」則直接決定要處理幾個缺口。 [Weekly 530 Q3](../contest/leetcode/2026_S4.md#weekly-contest-530) · [Weekly 480 Q3](../contest/leetcode/2025_S4.md#weekly-contest-480)

* 先用範例把題意驗證一遍，再開始想做法
* 特別注意這些字眼
    * 「只能一次」: [Biweekly 187 Q4](../contest/leetcode/2026_S3.md)、[3440. 重新安排会议得到最多空余时间 II](../problems/leetcode/2025_S4.md)
    * 「所有」vs「相鄰」: [Weekly 499 Q1](../contest/leetcode/2026_S2.md)
    * 「下標」vs「距離」: [Weekly 499 Q4](../contest/leetcode/2026_S2.md)
    * 值不一定是原陣列中的元素，可以組合出來: [Biweekly 188 Q2](../contest/leetcode/2026_S3.md)

### 實作

* **以 byte 估記憶體。** ABC 453 D 用兩個長度 $5 \times 10^6$ 的陣列跑 BFS 時 MLE，合併成一個後通過。估用量時把每個陣列的元素數乘上型別大小，再加上佇列等額外空間。 [ABC 453 D](../contest/atcoder/2026_S2.md#atcoder-beginner-contest-453)
* **區分索引和值。** 排序的是索引時，先確認比較函式的參數是不是原陣列下標。如果比較的是 `nums[i]` 和 `nums[j]`，就只查一次原陣列。 [Weekly 479 Q1](../contest/leetcode/2025_S4.md#weekly-contest-479)
* **取模後要做整除。** ABC 448 E 中已知 $M \mid N$，可先算 $N \bmod (MP)$，再整除 $M$，得到 $(N/M) \bmod P$。把中間模數只設成 $P$ 會丟掉整除所需的資訊。 [ABC 448 E](../contest/atcoder/2026_S1.md#atcoder-beginner-contest-448)

* 取模 → 直接用 AtCoder Library 的 modint，不要手動取模: [ABC 468 E](../contest/atcoder/2026_S3.md)
* 讀入時判斷不合法也不能中途 return，要把輸入讀完: [CF](../problems/codeforces/codeforces.md)
* 二分找不到會回傳 `end()`: [Weekly 494 Q2](../contest/leetcode/2026_S1.md)
* 交互題注意輸出格式: [ABC 466 C](../contest/atcoder/2026_S3.md)
* 有兩種寫法時盡量寫 BFS，DFS 可能爆 stack: [ABC 450 C](../contest/atcoder/2026_S1.md)

### 邊界

* **乘法在比較前就可能溢位。** Weekly 492 Q2 的正整數後綴乘積可能在檢查前就超過型別上限。若只需要判斷 $prod \cdot x > sum$，可在 $x>0$ 時改比較 $prod>\lfloor sum/x\rfloor$。 [Weekly 492 Q2](../contest/leetcode/2026_S1.md#weekly-contest-492)
* **確認除法整除與不整除兩種情況。** ABC 457 D 同時踩到向上取整公式和中間計數的型別。對 $a\ge0, b>0$ 可以用 $a/b + [a\bmod b\ne0]$，避免取整公式先加法溢位。 [ABC 457 D](../contest/atcoder/2026_S2.md#atcoder-beginner-contest-457)
* **零值要測單個和整段。** Weekly 470 Q2 有兩次 WA，分別來自漏掉含零與全零。針對 XOR 或乘積這類運算，可以各手算這兩種輸入。 [Weekly 470 Q2](../contest/leetcode/2025_S4.md#weekly-contest-470)

* 取絕對值後，上下界要交換: [ABC 449 D](../contest/atcoder/2026_S1.md)
* 長度可能變成 0 或負數，要取 max: [3614. 用特殊操作处理字符串 II](../problems/leetcode/2025_S4.md)
* 猜到結論後先檢查邊界再送出: [Weekly 506 Q3](../contest/leetcode/2026_S2.md)
