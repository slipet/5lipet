# Stuck Ideas

寫題目時按數據範圍、結構或關鍵字查找解法。詳細說明見 [Error Prone](error_prone.md)。

## 數據範圍

* 估算最壞情況時，若迴圈超過 $10^8$ 輪，要留意仍有 TLE 的可能。
* $n \le 20$ → 狀壓、枚舉子集，但 $O(3^n)$ 可能 TLE
* $n \le 40$ → 折半枚舉 [Meet in the middle](../search/meet_in_middle.md) · [Weekly 494 Q3](../contest/leetcode/2026_S1.md)
* 值域 $\le 2^{20}$ 且和 bit 有關 → [SOS DP](../dp/sos_dp.md)
* 元素值很小(如 $\le 6$) → 用質因數的次數當狀態 · [Weekly 490 Q4](../contest/leetcode/2026_S1.md)
* 算出 $O(n^3)$ 先別放棄，把常數算清楚 · [ABC 461 D](../contest/atcoder/2026_S2.md)

## 題型與結構

### 子陣列

* 枚舉右維護左，用前綴和找左端點 · [Weekly 513 Q4](../contest/leetcode/2026_S3.md)
* 固定右端點，找最遠的合法左端點 · [ABC 444 E](https://atcoder.jp/contests/abc444/tasks/abc444_e)

### 枚舉中點 / 切點

* 固定切點，分別統計左右兩側，再合併貢獻 → [前後綴分解](error_prone.md#prefix-suffix)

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

#### 最短路徑｜普通 BFS 的反例

```mermaid
flowchart LR
    A((A)) -->|5| C((C))
    A -->|1| B((B))
    B -->|1| C
```

* **普通 BFS** 先找到 `A → C`，走 1 步，費用為 **5**。
* **Dijkstra** 找到 `A → B → C`，走 2 步，最小總費用為 **2**。

### 網格

* 對角線、反對角線、奇偶交錯: [Conclusion](../conclusion/conclusion.md)「Grid/網格圖」

### 樹

* 修改子樹 → DFS 時間戳: [Conclusion](../conclusion/conclusion.md)「區間修改子樹」
* 換根: 往 child 算時，先扣掉 child 本身的貢獻 · [Weekly 479 Q4](../contest/leetcode/2025_S4.md)

### DP

* **開頭有限制、結尾較自由** → 從結尾往前定義。 · [反向 DP](error_prone.md#dp-direction)
* **轉移要取滑動區間的最大值** → 試用單調佇列維護。 · [轉移例題](error_prone.md#dp-transitions)
* **兩個「至少」** → 先用「恰好」定義狀態。 · [轉移例題](error_prone.md#dp-transitions)
* **分段長度只允許奇數** → 把遞迴往前移兩格，檢查能否消去重疊項。 · [4073 推導](error_prone.md#odd-length-recurrence)
* **背包計數求至少 $k$** → 用總方案數扣掉小於 $k$ 的方案。 · [正難則反](error_prone.md#complement-counting)
* **每次轉移代價相同，要求最少次數** → 用 BFS 按步數擴展狀態。 · [轉移例題](error_prone.md#dp-transitions)
* **劃分時只能併到前一段或後一段** → 分類討論能否貪心。 · [轉移例題](error_prone.md#dp-transitions)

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

### 「第 k 小 / 字典序最小 / 按位最小」

* 試填法: 由高位往低位，先試 0 再檢查剩下是否合法 → [試填法](../greedy/bitmask.md) · [Weekly 486 Q4、Weekly 491 Q3](../contest/leetcode/2026_S1.md)

### 「最大化最小值 / 最少需要多少」

* 二分答案，先確認單調性 · [2071. 你可以安排的最多任务数目](https://leetcode.cn/problems/maximum-number-of-tasks-you-can-assign/)、[3049. 标记所有下标的最早秒数 II](https://leetcode.cn/problems/earliest-second-to-mark-indices-ii/)

### 「個數相等的子區間」

* 一種看成 +1、一種看成 -1，找前綴和相同的位置 · [Weekly 497 Q3](../contest/leetcode/2026_S2.md)、[Weekly 471 Q3](../contest/leetcode/2025_S4.md)
* 有重複元素 → 只讓第一次出現的元素貢獻 · [Weekly 472 Q4](../contest/leetcode/2025_S4.md)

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

* 改查是否存在反例。 · [量詞取反](error_prone.md#quantifier-negation)

### 「填 $k$ 個數且總和為 $S$」

* 先看能否轉成放球問題。 · [放球問題](../math/combination.md#_3)
