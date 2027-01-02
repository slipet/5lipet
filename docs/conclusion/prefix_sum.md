# Prefix Sum

## 什麼時候用 $(l,r]$ 或 $[l,r)$？ {#endpoints}

### 枚舉右端點，維護左端點 $(l,r]$ {#enumerate-right}

$r$ 是目前掃到的下標，$l$ 是子陣列開始的前一格。

**先用 $r$ 當右端點查答案，這輪最後再把 $r$ 加入左端點候選。** 查詢時只會配到 $l<r$，排除空區間。

例如找和為 $k$ 的最長子陣列，長度為 $r-l$，所以相同的前綴和只保留 **最早的 $l$**。

### 查詢區間和 $[l,r)$ {#empty-prefix}

用 `pre[i]` 表示前 $i$ 個元素的和，查詢 $[l,r)$ 直接取 `pre[r] - pre[l]`。

**下標加上 `offset = 1` 就是前綴長度。** 空前綴的下標 $-1$ 對應到 `pre[0]`，同一段 $(l,r]$ 就寫成 $[l+1,r+1)$。

Ref. [Biweekly 169 Q4](../contest/leetcode/2027_S1.md#biweekly-contest-169-vp) · [正負貢獻轉換](./conclusion.md#positive-negative)
