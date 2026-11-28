# Logic/命題與量詞轉換

題目條件不好直接判斷或計算時，先用邏輯等價把它改寫成好處理的形式。

### 量詞取反

$$\neg\, \forall x,\ P(x) \iff \exists x,\ \neg P(x)$$

$$\neg\, \exists x,\ P(x) \iff \forall x,\ \neg P(x)$$

合起來:

$$\forall x,\ P(x) \iff \neg\, \exists x,\ \neg P(x)$$

* 「對所有 x 都滿足」要檢查每一個；「存在一個 x 不滿足」只要找到一個反例就能否定
* 量詞和條件要<span style="color:red">同時</span>翻: 「全班都及格」的否定是「有人不及格」，不是「全班都不及格」

例: [4119. 有效整数中最少置位数目](https://leetcode.cn/problems/minimum-set-bits-in-a-valid-integer/)，y 合法若對所有 x 都有 $y \,\&\, x \ne 0$

$$
\begin{aligned}
y \text{ 合法} &\iff \forall x,\ y \,\&\, x \ne 0 \\
&\iff \neg\, \exists x,\ y \,\&\, x = 0 \\
&\iff \neg\, \exists x,\ x \subseteq \complement_U y
\end{aligned}
$$

* 「$\exists x \subseteq s$」可以對所有 s 一次算出 → [SOS DP](../dp/sos_dp.md)「s 的子集中有沒有某個 x」

### ∀/∃ 轉 max/min

「對所有」只要檢查最壞的那個，「存在」只要檢查最好的那個:

$$\forall x,\ f(x) \le t \iff \max_x f(x) \le t$$

$$\exists x,\ f(x) \le t \iff \min_x f(x) \le t$$

* 把一堆 x 的條件壓成一個值，判斷變成 $O(1)$
* 位元版: 對 $\subseteq$ 來說，「最大」的是全部 OR 起來

    $$\forall x,\ x \subseteq s \iff \Big(\bigvee_x x\Big) \subseteq s$$

* <span style="color:red">$\subseteq$ 不是全序</span>，$\exists x,\ x \subseteq s$ 沒有單一的「最小」可以比，所以要用 SOS DP 對每個 s 算

### 計數: 補集計數

$$|\{\text{全部都滿足}\}| = \text{總數} - |\{\text{存在一個不滿足}\}|$$

* 量詞取反的計數版: 直接數「全部都滿足」不好數，改數「至少一個不滿足」
* 例: 背包求 $\ge k$ 的方案數 → $all - (< k)$
    * [3685. 含上限元素的子序列和](https://leetcode.cn/problems/number-of-great-partitions/solutions/2032009/ni-xiang-si-wei-01-bei-bao-fang-an-shu-p-v47x/)
    * [3333. 找到初始输入字符串 II](https://leetcode.cn/problems/find-the-original-typed-string-ii/solutions/2966856/zheng-nan-ze-fan-qian-zhui-he-you-hua-dp-5mi9/)

### 逆否命題

$$A \Rightarrow B \iff \neg B \Rightarrow \neg A$$

* 證明時哪個方向好證就用哪個
* 例: 二分答案的單調性，「t 可行 ⇒ t + 1 可行」等價於「t + 1 不可行 ⇒ t 不可行」
* <span style="color:red">逆命題 $B \Rightarrow A$ 不等價</span>，不要和逆否搞混
