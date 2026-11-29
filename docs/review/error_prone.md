# Error Prone

這裡放我常錯的觀念


## 構造測資

**送出前，挑一個最不放心的轉移，先想要測的行為，再填數字。**

1. 先寫下哪個行為應該發生，或哪個行為應該被擋下。
2. 選一組小測資，讓其他條件都滿足，並讓這個行為一旦判錯就會改變答案。
3. 先手算預期答案，再跑程式比對。

像 Weekly Contest 530 Q3，要確認選過數位看板、接上一面普通看板之後，仍然不能再選數位看板。可以用三個間距至少為 `2 * gap` 的城市，把兩端的數位看板收益設高，讓錯誤地多選一面數位看板會拉高答案。

[Weekly Contest 530 Q3 檢討](../contest/leetcode/2026_S4.md#weekly-contest-530)

## 前後綴分解

## DP 順序/方向

通常會以順序的方向思考 DP 但是如果多個起點會導致較難做思考/計算的話，要嘗試反向的方式定義/思考問題

---
* [4072. 一次删除后的最大交替子数组和](https://leetcode.cn/problems/maximum-alternating-subarray-sum-with-one-deletion/)
  
  這題雖然可以使用前後綴分解但是邊界條件在處理上有點麻煩。這題一開始看到最大子數組和先聯想到kadane 但是因為subarray 的開始位置有限制導致(必須為 +)我沒有往DP思考。

  但是可以發現subarray的結尾位置是沒有限制的，所以可以用反向的處理順序做DP。

  

    <details> <summary>hidden</summary>
    另外這題用交替合應該要想到狀態機DP
    </details>
---

## 解法簡單，但是起頭/過程推導卡住的題目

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

---