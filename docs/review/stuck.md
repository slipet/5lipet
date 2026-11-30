# Stuck Ideas

寫題目卡住時來這裡找想法。列出我常卡住、易錯的地方，每條只寫重點，更深入的說明連到對應的筆記。

## 看數據範圍

* $n \le 20$ → 狀壓、枚舉子集，但 $O(3^n)$ 可能 TLE
* $n \le 40$ → 折半枚舉 [Meet in the middle](../search/meet_in_middle.md)
    * 例: [Weekly 494 Q3](../contest/leetcode/2026_S1.md)
* 值域 $\le 2^{20}$ 且和 bit 有關 → [SOS DP](../dp/sos_dp.md)
* 元素值很小(如 $\le 6$) → 用質因數的次數當狀態
    * 例: [Weekly 490 Q4](../contest/leetcode/2026_S1.md)
* 算出 $O(n^3)$ 先別放棄，把常數算清楚
    * 例: [ABC 461 D](../contest/atcoder/2026_S2.md)

## 看題目關鍵字

### 「最少移除 / 最少操作」

* 反過來找最多保留
    * 例: [Weekly 494 Q3](../contest/leetcode/2026_S1.md)

### 「AND 為 0 / 沒有共同 bit」

* 在補集的子集中找 → [SOS DP](../dp/sos_dp.md)
    * 例: [3670. 没有公共位的整数最大乘积](https://leetcode.cn/problems/maximum-product-of-two-integers-with-no-common-bits/)

### 「XOR」

* 把 XOR 看成不進位的加法，先想一般加法會怎麼做
    * 例: [Weekly 494 Q3](../contest/leetcode/2026_S1.md)
* 最大 XOR → 0/1 Trie、試填法: [Conclusion](../conclusion/conclusion.md)「子陣列最大 XOR sum」

### 「第 k 小 / 字典序最小 / 按位最小」

* 試填法: 由高位往低位，先試 0 再檢查剩下是否合法 → [試填法](../greedy/bitmask.md)
    * 例: [Weekly 486 Q4、Weekly 491 Q3](../contest/leetcode/2026_S1.md)

### 「最大化最小值 / 最少需要多少」

* 二分答案，先確認單調性
    * 例: [2071. 你可以安排的最多任务数目](https://leetcode.cn/problems/maximum-number-of-tasks-you-can-assign/)、[3049. 标记所有下标的最早秒数 II](https://leetcode.cn/problems/earliest-second-to-mark-indices-ii/)

### 「個數相等的子區間」

* 一種看成 +1、一種看成 -1，找前綴和相同的位置
    * 例: [Weekly 497 Q3](../contest/leetcode/2026_S2.md)、[Weekly 471 Q3](../contest/leetcode/2025_S4.md)
* 有重複元素 → 只讓第一次出現的元素貢獻
    * 例: [Weekly 472 Q4](../contest/leetcode/2025_S4.md)

### 「中位數」

* 對頂堆，或 [Conclusion](../conclusion/conclusion.md)「找中位數」「找區域中位數」
    * 例: [Weekly 478 Q4](../contest/leetcode/2025_S4.md)

### 「刪除一個 / 修改一個元素」

* 前後綴分解: 分別算前綴和後綴，再枚舉被修改的位置
    * 例: [4072. 一次删除后的最大交替子数组和](https://leetcode.cn/problems/maximum-alternating-subarray-sum-with-one-deletion/)、[Weekly 493 Q3](../contest/leetcode/2026_S1.md)
* [Conclusion](../conclusion/conclusion.md)「修改一個元素」

### 「長度為 k 的窗口做 AND / OR / GCD」

* 分塊: [Conclusion](../conclusion/conclusion.md)「定滑窗」

### 「把兩個數操作成相同」

* 讓兩個數走到同一個中間狀態: [Conclusion](../conclusion/conclusion.md)「操作 X, Y 使得兩數相同」
    * 例: [ABC 465 D](https://atcoder.jp/contests/abc465/tasks/abc465_d)

## 看結構

### 子陣列

* 枚舉右維護左，用前綴和找左端點
    * 例: [Weekly 513 Q4](../contest/leetcode/2026_S3.md)
* 固定右端點，找最遠的合法左端點
    * 例: [ABC 444 E](https://atcoder.jp/contests/abc444/tasks/abc444_e)

### 枚舉中點 / 切點

* 前後綴分解 → 固定切點，分別統計左右兩側，再合併貢獻

### 子序列

* 選或不選，不要一直想枚舉選哪個
    * 例: [Weekly 488 Q4](../contest/leetcode/2026_S1.md)

### 分配

* 枚舉分配的個數: [Conclusion](../conclusion/conclusion.md)「分配問題」
    * 例: [3664. 两个字母卡牌游戏](https://leetcode.cn/problems/two-letter-card-game/)

### 兩兩配對 / 相鄰不能相同

* 先看出現最多的元素是否超過一半
    * 例: [CSES String Reorder](../CSES/Introductory_Problems.md)

### 搬運 / 流量

* 多的看成正、少的看成負，看每個區間要流入還是流出
    * 例: [517. 超级洗衣机](https://leetcode.cn/problems/super-washing-machines/)

### 圖

* 路徑有額外限制(如連續次數) → 分層圖，普通 Dijkstra 可能錯
    * 例: [Weekly 507 Q3](../contest/leetcode/2026_S2.md)
* 多源 BFS 要大的先擴散 → 先排序
    * 例: [Weekly 498 Q3](../contest/leetcode/2026_S2.md)
* 走邊有額外代價 → 在選邊時判斷就好
    * 例: [Weekly 512 Q4](../contest/leetcode/2026_S3.md)

### 網格

* 對角線、反對角線、奇偶交錯: [Conclusion](../conclusion/conclusion.md)「Grid/網格圖」

### 樹

* 修改子樹 → DFS 時間戳: [Conclusion](../conclusion/conclusion.md)「區間修改子樹」
* 換根: 往 child 算時，先扣掉 child 本身的貢獻
    * 例: [Weekly 479 Q4](../contest/leetcode/2025_S4.md)

## 逆向思維/正難則反

* 背包求 $\ge k$ 不好算 → 用 $all - (< k)$ 間接得到
    * 例: [2518. 好分区的数目](https://leetcode.cn/problems/number-of-great-partitions/solutions/2032009/ni-xiang-si-wei-01-bei-bao-fang-an-shu-p-v47x/)、[3333. 找到初始输入字符串 II](https://leetcode.cn/problems/find-the-original-typed-string-ii/solutions/2966856/zheng-nan-ze-fan-qian-zhui-he-you-hua-dp-5mi9/)
* 「對所有 x 都滿足」不好判斷 → 取反成「存在一個 x 不滿足」，找到一個反例就能否定: $\forall x,\ P(x) \iff \neg\, \exists x,\ \neg P(x)$ → [Logic](../math/logic.md)
    * 量詞和條件要<span style="color:red">同時</span>翻: 「全班都及格」的否定是「有人不及格」，不是「全班都不及格」
    * 例: [4119. 有效整数中最少置位数目](https://leetcode.cn/problems/minimum-set-bits-in-a-valid-integer/)，對所有 x 都有 $y \,\&\, x \ne 0$ → y 不合法 $\iff$ 存在 x 使 $y \,\&\, x = 0$，即 $x \subseteq \complement_U y$ → y 合法 $\iff$「$\complement_U y$ 的子集中沒有任何 x」

## DP 寫不出來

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

## 完全沒方向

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

* 先用範例把題意驗證一遍，再開始想做法
* 特別注意這些字眼
    * 「只能一次」: [Biweekly 187 Q4](../contest/leetcode/2026_S3.md)、[3440. 重新安排会议得到最多空余时间 II](../problems/leetcode/2025_S4.md)
    * 「所有」vs「相鄰」: [Weekly 499 Q1](../contest/leetcode/2026_S2.md)
    * 「下標」vs「距離」: [Weekly 499 Q4](../contest/leetcode/2026_S2.md)
    * 值不一定是原陣列中的元素，可以組合出來: [Biweekly 188 Q2](../contest/leetcode/2026_S3.md)

### 實作

* 取模 → 直接用 AtCoder Library 的 modint，不要手動取模: [ABC 468 E](../contest/atcoder/2026_S3.md)
* 讀入時判斷不合法也不能中途 return，要把輸入讀完: [CF](../problems/codeforces/codeforces.md)
* 二分找不到會回傳 `end()`: [Weekly 494 Q2](../contest/leetcode/2026_S1.md)
* 交互題注意輸出格式: [ABC 466 C](../contest/atcoder/2026_S3.md)
* 有兩種寫法時盡量寫 BFS，DFS 可能爆 stack: [ABC 450 C](../contest/atcoder/2026_S1.md)

### 邊界

* 取絕對值後，上下界要交換: [ABC 449 D](../contest/atcoder/2026_S1.md)
* 長度可能變成 0 或負數，要取 max: [3614. 用特殊操作处理字符串 II](../problems/leetcode/2025_S4.md)
* 快溢出的情況要想清楚: [Weekly 492 Q2](../contest/leetcode/2026_S1.md)
* 猜到結論後先檢查邊界再送出: [Weekly 506 Q3](../contest/leetcode/2026_S2.md)
