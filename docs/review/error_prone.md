# Error Prone

比賽和練習常犯的錯，以及可以當場手推的檢查。賽中速查見 [Stuck Ideas](stuck.md)。

## 構造測資

先挑一個最不放心的轉移，寫下哪個行為應該發生或被擋下。讓其他條件都滿足，並讓這一步判錯就會改變答案。先手算預期答案，再跑程式比對。

## 審題

* **操作後再做下一次操作。** Triple Removal 刪掉三個元素後，剩下的元素會重新接起來。Removal of a Sequence 每一輪也是按刪完後的新下標刪除。拿小陣列手推兩輪，就能看出每次操作套用的是哪一個版本的序列。 [Triple Removal](../contest/codeforces/2025_S4.md#c-triple-removal) · [Removal of a Sequence](../contest/codeforces/2025_S4.md#d1-removal-of-a-sequence-easy-version)
* **把等量和排列條件分開。** 0 和 1 的數量相等時，`0011` 也合法。拿它和 `0101` 對照，可以檢查有沒有自己加上相鄰交替的限制。 [Weekly 497 Q3](../contest/leetcode/2026_S2.md#weekly-contest-497)
* **對限制寫出作用對象。** 讀到 `any two` 就列出可能的配對。普通看板在 1、2，數位看板在 8，`gap = 3`。兩面普通看板各自都離數位看板夠遠，但彼此只差 1。「至多一個負數」則直接決定要處理幾個缺口。 [Weekly 530 Q3](../contest/leetcode/2026_S4.md#weekly-contest-530) · [Weekly 480 Q3](../contest/leetcode/2025_S4.md#weekly-contest-480)

* 特別注意這些字眼
    * 「只能一次」: [Biweekly 187 Q4](../contest/leetcode/2026_S3.md)、[3440. 重新安排会议得到最多空余时间 II](../problems/leetcode/2025_S4.md)
    * 「所有」vs「相鄰」: [Weekly 499 Q1](../contest/leetcode/2026_S2.md)
    * 「下標」vs「距離」: [Weekly 499 Q4](../contest/leetcode/2026_S2.md)
    * 值不一定是原陣列中的元素，可以組合出來: [Biweekly 188 Q2](../contest/leetcode/2026_S3.md)

## DP 狀態與轉移 { #dp-transitions }

* **先分清狀態的意義。** Weekly 530 Q3 中，「最後一面是不是數位看板」和「數位額度有沒有用掉」是兩件事。手推「數位 → 普通 → 數位」，讓三個位置的間距都足夠大。接上普通看板後，數位額度仍是已使用，第三步應被擋下。 [Weekly 530 Q3](../contest/leetcode/2026_S4.md#weekly-contest-530)
* **先用原始下標寫清轉移，再做位移。** Weekly 505 Q3 可以先定義 $f(i,j)$ 是前 $j$ 個元素選恰好 $i$ 段的最大值，寫清楚上一段接在哪裡、切點的合法閉區間是什麼，最後才換成實作用的下標。這樣可以逐項核對 DP 和前綴和的索引。 [Weekly 505 Q3](../contest/leetcode/2026_S2.md#weekly-contest-505)

## 複雜度與解題方向

* **先估實際的枚舉量。** ABC 461 D 同時枚舉兩條有順序限制的邊界，合法組合只有 $n(n+1)/2$。比賽中只看到 $O(n^3)$ 就放棄，少算了這個常數。Weekly 490 Q4 則反過來，每個元素有乘、除、不選三種決策，應以 $3^n$ 估算，再評估折半。 [ABC 461 D](../contest/atcoder/2026_S2.md#atcoder-beginner-contest-461) · [Weekly 490 Q4](../contest/leetcode/2026_S1.md#weekly-contest-490)
* **選資料結構前先找最壞輸入。** Weekly 503 Q4 的線段樹剪枝缺少每次查詢少走多少節點的保證，最壞仍可能掃過整個陣列。先確認查詢能否離線，再評估分塊等做法。 [Weekly 503 Q4](../contest/leetcode/2026_S2.md#weekly-contest-503)

* 第一個做法卡住時，寫出目前固定的變數，改固定另一個變數，看看要維護的資訊是否更少。
* 直接求太難 → 找中間狀態。 · [Conclusion](../conclusion/conclusion.md)
* 題單分類容易限制思路 → 回到題目條件，檢查答案是否有單調性。 · [2071. 你可以安排的最多任务数目](https://leetcode.cn/problems/maximum-number-of-tasks-you-can-assign/)

## 圖 { #weighted-path }

用普通 BFS 求最小費用前，先確認每一步的費用是否相同。手推 `A → C = 5`、`A → B = 1`、`B → C = 1`。第一次到 C 就回傳會得到 5，經過 B 的費用只有 2。

## 實作

* **以 byte 估記憶體。** ABC 453 D 用兩個長度 $5 \times 10^6$ 的陣列跑 BFS 時 MLE，合併成一個後通過。估用量時把每個陣列的元素數乘上型別大小，再加上佇列等額外空間。 [ABC 453 D](../contest/atcoder/2026_S2.md#atcoder-beginner-contest-453)
* **區分索引和值。** 排序的是索引時，先確認比較函式的參數是不是原陣列下標。如果比較的是 `nums[i]` 和 `nums[j]`，就只查一次原陣列。 [Weekly 479 Q1](../contest/leetcode/2025_S4.md#weekly-contest-479)
* **取模後要做整除。** ABC 448 E 中已知 $M \mid N$，可先算 $N \bmod (MP)$，再整除 $M$，得到 $(N/M) \bmod P$。把中間模數只設成 $P$ 會丟掉整除所需的資訊。 [ABC 448 E](../contest/atcoder/2026_S1.md#atcoder-beginner-contest-448)

* 取模 → 直接用 AtCoder Library 的 modint，不要手動取模: [ABC 468 E](../contest/atcoder/2026_S3.md)
* 讀入時判斷不合法也不能中途 return，要把輸入讀完: [CF](../problems/codeforces/codeforces.md)
* 二分找不到會回傳 `end()`: [Weekly 494 Q2](../contest/leetcode/2026_S1.md)
* 交互題注意輸出格式: [ABC 466 C](../contest/atcoder/2026_S3.md)
* 有兩種寫法時盡量寫 BFS，DFS 可能爆 stack: [ABC 450 C](../contest/atcoder/2026_S1.md)

## 邊界

* **乘法在比較前就可能溢位。** Weekly 492 Q2 的正整數後綴乘積可能在檢查前就超過型別上限。若只需要判斷 $prod \cdot x > sum$，可在 $x>0$ 時改比較 $prod>\lfloor sum/x\rfloor$。 [Weekly 492 Q2](../contest/leetcode/2026_S1.md#weekly-contest-492)
* **確認除法整除與不整除兩種情況。** ABC 457 D 同時踩到向上取整公式和中間計數的型別。對 $a\ge0, b>0$ 可以用 $a/b + [a\bmod b\ne0]$，避免取整公式先加法溢位。 [ABC 457 D](../contest/atcoder/2026_S2.md#atcoder-beginner-contest-457)
* **零值要測單個和整段。** Weekly 470 Q2 有兩次 WA，分別來自漏掉含零與全零。針對 XOR 或乘積這類運算，可以各手算這兩種輸入。 [Weekly 470 Q2](../contest/leetcode/2025_S4.md#weekly-contest-470)

* 取絕對值後，上下界要交換: [ABC 449 D](../contest/atcoder/2026_S1.md)
* 長度可能變成 0 或負數，要取 max: [3614. 用特殊操作处理字符串 II](../problems/leetcode/2025_S4.md)
* 猜到結論後先檢查邊界再送出: [Weekly 506 Q3](../contest/leetcode/2026_S2.md)
