# Error Prone

讀題時和送出前可以回來確認這些容易漏掉的條件。解題卡住時可以翻 [Stuck Ideas](stuck.md)。

## 審題

* 先用範例把題意驗證一遍，再開始想做法
* 特別注意這些字眼
    * 「只能一次」: [Biweekly 187 Q4](../contest/leetcode/2026_S3.md)、[3440. 重新安排会议得到最多空余时间 II](../problems/leetcode/2025_S4.md)
    * 「所有」vs「相鄰」: [Weekly 499 Q1](../contest/leetcode/2026_S2.md)
    * 「下標」vs「距離」: [Weekly 499 Q4](../contest/leetcode/2026_S2.md)
    * 值不一定是原陣列中的元素，可以組合出來: [Biweekly 188 Q2](../contest/leetcode/2026_S3.md)

## 構造測資

**送出前，挑一個最不放心的轉移，先想要測的行為，再填數字。**

1. 先寫下哪個行為應該發生，或哪個行為應該被擋下。
2. 選一組小測資，讓其他條件都滿足，並讓這個行為一旦判錯就會改變答案。
3. 先手算預期答案，再跑程式比對。

像 Weekly Contest 530 Q3，要確認選過數位看板、接上一面普通看板之後，仍然不能再選數位看板。可以用三個間距至少為 `2 * gap` 的城市，把兩端的數位看板收益設高，讓錯誤地多選一面數位看板會拉高答案。

[Weekly Contest 530 Q3 檢討](../contest/leetcode/2026_S4.md#weekly-contest-530)

## 實作

* 取模 → 直接用 AtCoder Library 的 modint，不要手動取模: [ABC 468 E](../contest/atcoder/2026_S3.md)
* 讀入時判斷不合法也不能中途 return，要把輸入讀完: [CF](../problems/codeforces/codeforces.md)
* 二分找不到會回傳 `end()`: [Weekly 494 Q2](../contest/leetcode/2026_S1.md)
* 交互題注意輸出格式: [ABC 466 C](../contest/atcoder/2026_S3.md)
* 有兩種寫法時盡量寫 BFS，DFS 可能爆 stack: [ABC 450 C](../contest/atcoder/2026_S1.md)

## 邊界

* 取絕對值後，上下界要交換: [ABC 449 D](../contest/atcoder/2026_S1.md)
* 長度可能變成 0 或負數，要取 max: [3614. 用特殊操作处理字符串 II](../problems/leetcode/2025_S4.md)
* 快溢出的情況要想清楚: [Weekly 492 Q2](../contest/leetcode/2026_S1.md)
* 猜到結論後先檢查邊界再送出: [Weekly 506 Q3](../contest/leetcode/2026_S2.md)
