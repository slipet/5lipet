# Stuck Ideas

寫題目時按數據範圍、結構或關鍵字查找解法。詳細說明見 [Error Prone](error_prone.md)。

## 數據範圍

* 估算最壞情況時，若迴圈超過 $10^8$ 輪，要留意仍有 TLE 的可能。
* $n \le 20$ → 狀壓、枚舉子集，但 $O(3^n)$ 可能 TLE
* $n \le 40$ → 折半枚舉 [Meet in the middle](../search/meet_in_middle.md) · [Weekly 494 Q3](../contest/leetcode/2026_S1.md)
* 值域 $\le 2^{20}$ 且和 bit 有關 → [SOS DP](../dp/sos_dp.md)
* 元素值很小(如 $\le 6$) → 用質因數的次數當狀態 · [Weekly 490 Q4](../contest/leetcode/2026_S1.md)
* 枚舉看起來會超時 → 代入最大 $n$，算合法組合數和每組的工作量。 · [ABC 461 D](../contest/atcoder/2026_S2.md#atcoder-beginner-contest-461) · [Weekly 490 Q4](../contest/leetcode/2026_S1.md#weekly-contest-490)

## 題型與結構

### 子陣列

* 枚舉右維護左，用前綴和找左端點 · [Weekly 513 Q4](../contest/leetcode/2026_S3.md)
* 固定右端點，找最遠的合法左端點 · [ABC 444 E](https://atcoder.jp/contests/abc444/tasks/abc444_e)

* 固定右端點，每個不同值只貢獻一次 → 同值上次出現在 $p$，這次只更新 $p<l\le r$ 的左端點。 · [Weekly 472 Q4](../contest/leetcode/2025_S4.md#weekly-contest-472)
* 區間權重含左端點 → 試拆成 $i-l+1=(i+1)-l$，分別維護兩項。 · [Weekly 530 Q4](../contest/leetcode/2026_S4.md#weekly-contest-530)
* 對每個位置 `i`，找左右最近滿足 `a[j] >= x` 的位置，且門檻 `x` 可隨查詢改變 → 維護區間最大值，做[線段樹二分](../ds/seg_tree/seg_tree.md#線段樹二分)。往左用 `find_last(0, i-1, x)`，往右用 `find_first(i+1, n-1, x)`，找不到分別回傳 `-1`、`n`。

### 枚舉中點 / 切點

* 固定切點後，左右只靠一個值配對 → 各自按值分組，把同組數量相乘。 · [Biweekly 194 Q3／Q4（VP）](../contest/leetcode/2026_S4.md#biweekly-contest-194-vp)

### 子序列

* 選或不選，不要一直想枚舉選哪個 · [Weekly 488 Q4](../contest/leetcode/2026_S1.md)

### 分配

* 枚舉分配的個數: [Conclusion](../conclusion/conclusion.md)「分配問題」 · [3664. 两个字母卡牌游戏](https://leetcode.cn/problems/two-letter-card-game/)

### 兩兩配對 / 相鄰不能相同

* 先看出現最多的元素是否超過一半 · [CSES String Reorder](../CSES/Introductory_Problems.md)

### 搬運 / 流量

* 多的看成正、少的看成負，看每個區間要流入還是流出 · [517. 超级洗衣机](https://leetcode.cn/problems/super-washing-machines/)

### 圖

* 路徑有額外限制(如連續次數) → 分層圖，普通 Dijkstra 可能錯 · [Weekly 507 Q3](../contest/leetcode/2026_S2.md)
* 多源 BFS 要大的先擴散 → 先排序 · [Weekly 498 Q3](../contest/leetcode/2026_S2.md)
* 走邊有額外代價 → 在選邊時判斷就好 · [Weekly 512 Q4](../contest/leetcode/2026_S3.md)

* 最少步數、每步等價 → BFS。最小費用、邊權非負且不全相同 → 可用 Dijkstra。 · [手推反例](error_prone.md#weighted-path)

### 網格

* 對角線、反對角線、奇偶交錯: [Conclusion](../conclusion/conclusion.md)「Grid/網格圖」

### 樹

* 修改子樹 → DFS 時間戳: [Conclusion](../conclusion/conclusion.md)「區間修改子樹」
* 換根: 往 child 算時，先扣掉 child 本身的貢獻 · [Weekly 479 Q4](../contest/leetcode/2025_S4.md)

### 區間查詢與修改 {#range-queries}

#### 離線區間查詢 {#offline-range-queries}

多筆 `[L, R]` 可以離線處理時，先假設所有詢問都是 `[1, R]`。再固定 `R`、改變 `L`，想想**每個位置要記錄什麼，才能直接用 `query(L, R)` 求和？**

按右端點排序，掃到 `R` 時先更新貢獻，再回答所有右端點為 `R` 的詢問。

| 題目 | 位置 i 的貢獻 | 右端點移到 R 時如何更新 |
| --- | --- | --- |
| HH 的項鍊 | 是否為該值在 `[1, R]` 最後出現的位置 | 同值上次出現的位置減一，`R` 加一 |
| [Weekly 534 Q4](../ds/bit.md#weekly-contest-534-q4) | 以 `i` 起頭、右端點不超過 `R` 的合法子陣列數量 | 用 Logtrick 找出右端點恰為 `R` 的合法左端點區間，各段加一，保留歷史貢獻 |

手推 `[4,4,4]`，掃到 `R = 3` 時查 `[2,3]`。

* HH 的項鍊維護 `[0,0,1]`，答案為 1。同一個值只算一次。
* Q4 維護 `[3,2,1]`，答案為 2 + 1 = 3。位置 2 累積了 `[2,2]`、`[2,3]`，位置 3 貢獻 `[3,3]`。

#### 區間修改、單點查詢

* 看到區間修改，先確認查詢需要什麼。只查某個位置累積了哪些修改 → **差分 + BIT**，把區間修改轉成兩次單點修改，查詢時取差分的前綴。
* 閉區間 `[l, r]` 從 `l` 開始生效，在 `r + 1` 取消。區間加分別加上 `x`、`-x`，區間 XOR 則兩處都 XOR `x`。若 `r` 已是最後一格，省略第二次修改。
* 手推：對 `[2, 4]` XOR `x`，在 2、5 各 XOR 一次。查到 4 時累積量為 `x`，查到 5 時變成 `x ^ x = 0`。
* 修改樹上一點會影響整棵子樹的前綴 XOR → DFS 序轉成區間，原本的樹上前綴 XOR 再 XOR 該位置的 BIT 前綴查詢結果。

#### 區間修改、區間查詢 {#range-update-query}

* 區間加、區間求和 → 對差分再求一次前綴和，同時維護 $d_i$ 和 $i\cdot d_i$。· [差分 BIT 推導](../ds/bit.md#bit-range) · [模板](../ds/bit_template/index.md#bit-range)
* 若要支援區間賦值、區間最大值等操作，考慮 Lazy Segment Tree。先想整段修改後如何更新節點資訊，再想新舊標記如何合併。

#### 分治 → 線段樹 {#divide-and-conquer-segtree}

每筆詢問都重新分治到葉節點，光走訪就可能花 $\Theta(qn)$。試著保存分治結果，檢查能否只靠左右節點快速合併，且不同切法得到相同結果。

* 最大子陣列和 → 維護 `sum、pre、suf、ans`，跨中點的最大和為 `L.suf + R.pre`。
* Weekly 534 Q4 → 可嘗試壓縮左右區間的前後綴 `(AND, GCD)`，合併時枚舉左後綴與右前綴，先估算配對成本。

### DP

* 轉移想不到 → 先寫暴力轉移，再拆式子優化。 · [1937. 扣分后的最大得分](https://leetcode.cn/problems/maximum-number-of-points-with-cost/)

* **開頭有限制、結尾較自由** → 從結尾往前定義。 · [4072. 一次删除后的最大交替子数组和](https://leetcode.cn/problems/maximum-alternating-subarray-sum-with-one-deletion/) · [329. 矩阵中的最长递增路径](https://leetcode.cn/problems/longest-increasing-path-in-a-matrix/)
* **轉移要取滑動區間的最大值** → 試用單調佇列維護。 · [Weekly 505 Q3](../contest/leetcode/2026_S2.md)
* **兩個「至少」** → 先用「恰好」定義狀態。 · [DP Conclusion](../dp/conclusion.md) · [Weekly 505 Q3](../contest/leetcode/2026_S2.md)
* **分段長度只允許奇數** → 把遞迴往前移兩格，檢查能否消去重疊項。 · [4073. Count Good Strings](https://leetcode.cn/problems/count-good-strings/description/)
* **背包計數求至少 $k$** → 用總方案數扣掉小於 $k$ 的方案。 · [2518. 好分区的数目](https://leetcode.cn/problems/number-of-great-partitions/solutions/2032009/ni-xiang-si-wei-01-bei-bao-fang-an-shu-p-v47x/) · [3333. 找到初始输入字符串 II](https://leetcode.cn/problems/find-the-original-typed-string-ii/solutions/2966856/zheng-nan-ze-fan-qian-zhui-he-you-hua-dp-5mi9/)
* **每次轉移代價相同，要求最少次數** → 用 BFS 按步數擴展狀態。 · [ABC 443 F](../problems/atcoder/2026_S2.md)
* **劃分時只能併到前一段或後一段** → 分類討論能否貪心。 · [Biweekly 186 Q3](../contest/leetcode/2026_S3.md)

## 題目關鍵字

### 「整除」

* 先對除數取模，用餘數做運算。 · [Biweekly 193 Q3（VP）](../contest/leetcode/2026_S4.md#biweekly-contest-193-vp)

### 「最少移除元素」

* 改算最多能保留多少 · [Weekly 494 Q3](../contest/leetcode/2026_S1.md)

### 「AND 為 0 / 沒有共同 bit」

* 在補集的子集中找 → [SOS DP](../dp/sos_dp.md) · [3670. 没有公共位的整数最大乘积](https://leetcode.cn/problems/maximum-product-of-two-integers-with-no-common-bits/)

### 「XOR」

* 把 XOR 看成不進位的加法，先想一般加法會怎麼做 · [Weekly 494 Q3](../contest/leetcode/2026_S1.md)
* 最大 XOR → 0/1 Trie、試填法: [Conclusion](../conclusion/conclusion.md)「子陣列最大 XOR sum」

### 「第 k 個 / 恰好 k 個」

**第 $k$ 個 → 從排名轉換成計數**

* 第 $k$ 個目標元素之前，恰好有 $k-1$ 個目標元素。
* 若直接計數困難，可以嘗試交換計數方向。 · [LC 3911](../contest/leetcode/2026_S4.md#biweekly-contest-181-vp)
    * 第 $k$ 個剩餘元素之前，有多少個被刪除的元素？
    * 反過來，第 $i$ 個被刪除的元素之前，有多少個剩餘元素？

**恰好 $k$ 個 → 轉換成至少 / 至多**

* 恰好 $k$ 個 ＝ 至少 $k$ 個 − 至少 $k+1$ 個
* 恰好 $k$ 個 ＝ 至多 $k$ 個 − 至多 $k-1$ 個

### 「第 k 小 / 字典序最小 / 按位最小」

* 試填法: 由高位往低位，先試 0 再檢查剩下是否合法 → [試填法](../greedy/bitmask.md) · [Weekly 486 Q4、Weekly 491 Q3](../contest/leetcode/2026_S1.md)

### 「最大化最小值 / 最少需要多少」

* 二分答案，先確認單調性 · [2071. 你可以安排的最多任务数目](https://leetcode.cn/problems/maximum-number-of-tasks-you-can-assign/)、[3049. 标记所有下标的最早秒数 II](https://leetcode.cn/problems/earliest-second-to-mark-indices-ii/)

### 「個數相等的子區間」

* 一種看成 +1、一種看成 -1，找前綴和相同的位置 · [Weekly 497 Q3](../contest/leetcode/2026_S2.md)、[Weekly 471 Q3](../contest/leetcode/2025_S4.md)

### 「中位數」

* 對頂堆，或 [Conclusion](../conclusion/conclusion.md)「找中位數」「找區域中位數」 · [Weekly 478 Q4](../contest/leetcode/2025_S4.md)

### 「刪除一個 / 修改一個元素」

* 固定被刪除或修改的位置，看看左右能否分開算 · [4072. 一次删除后的最大交替子数组和](https://leetcode.cn/problems/maximum-alternating-subarray-sum-with-one-deletion/)、[Weekly 493 Q3](../contest/leetcode/2026_S1.md)
* [Conclusion](../conclusion/conclusion.md)「修改一個元素」

### 「長度為 k 的窗口做 AND / OR / GCD」

* 分塊: [Conclusion](../conclusion/conclusion.md)「定滑窗」

### 「把兩個數操作成相同」

* 讓兩個數走到同一個中間狀態: [Conclusion](../conclusion/conclusion.md)「操作 X, Y 使得兩數相同」 · [ABC 465 D](https://atcoder.jp/contests/abc465/tasks/abc465_d)

### 「對所有 $x$ 都成立」

* 改找一個不成立的 $x$，量詞和條件一起取反。 · [Logic](../math/logic.md) · [4119. 有效整数中最少置位数目](https://leetcode.cn/problems/minimum-set-bits-in-a-valid-integer/)

### 「填 $k$ 個數且總和為 $S$」

* 先看能否轉成放球問題。 · [Weekly 512 Q3](../contest/leetcode/2026_S3.md) · [放球問題](../math/combination.md#_3)
