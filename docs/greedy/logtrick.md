# Logtrick

* 單調性
* 應用場景:
  * 集合中的元素單調變化
  * **子數組 AND/OR/GCD/LCM/乘法/除法**
    * 乘法集合的變化也是單調遞增
  * 需要固定右端點，詢問左端點區間的時候
  * **支持維護區間**
  

對於位元運算的時候，不妨將每個元素的位元運算看成對不同集合做運算，也就是:

$$
\begin{aligned}
001 = \{b_1\}, 010 &= \{b_2\}, 011 = \{b_2, b_3\} \\ 
001 | 010 &= 011 = \{b_2, b_3\}\\
\end{aligned}
$$

由集合的角度出發，當遍歷陣列時，一旦固定右端點，不斷的往左進行 OR 運算，集合中的元素只會單調的增加，由陣列的元素值域 $[1, x]$ 可以知道集合的大小最大只會有 $\lfloor \log{x}\rfloor$。

若是做 AND 運算則集合的大小會單調遞減。

利用上面這個性質，我們可以將每次變化的位置記錄下來計算答案所需的部分。

由下面的圖片可以發現若是可以記錄下集合大小變化的位置，那就可以快速處理這些區間的資訊。

![or](./logtrick_or.jpeg)

AND 運算會使集合大小單調遞減。

![and](./logtrick_and.jpeg)

* 可以透過維護一個集合 set 由左往右遍歷陣列，為了維護陣列單調性，每次元素都要與陣列中的元素進行 OR/AND。

* 模板題:
    
  * Leetcode [#3878. 统计好子数组](https://leetcode.cn/problems/count-good-subarrays/solutions/3933380/mo-ban-logtrick-ji-lu-mei-ge-yuan-su-de-otgcv/)

    這題需要統計子陣列的個數，合法的子陣列為子陣列元素作或運算後得到的值 $v_{or}$ 出現在子陣列中。

    透過上圖可以觀察到，設右端點在 $i$，左端點在 $[l,r]$ 中的子陣列的 OR 都是 $v_{or}$。設 $j=pre[v_{or}]$。當 $j \ge l$ 時，左端點為 $l,l+1,...,min(r,j)$，右端點為 $i$ 的子陣列都包含 $v_{or}$，這一共有

    $$min(r,j)−l+1$$

    [ref.](https://leetcode.cn/problems/count-good-subarrays/solutions/3933380/mo-ban-logtrick-ji-lu-mei-ge-yuan-su-de-otgcv/)
    
    * 原地去重要看一下。


```cpp
class Solution {
public:
    long long countGoodSubarrays(vector<int>& nums) {
        vector<pair<int, int>> or_left; // (子数组或值，最小左端点)
        unordered_map<int, int> last;
        long long ans = 0;

        for (int i = 0; i < nums.size(); i++) {
            int x = nums[i];
            last[x] = i;

            // 计算以 i 为右端点的子数组或值
            for (auto& [or_val, _] : or_left) {
                or_val |= x; // **根据题目修改**
            }
            // x 单独一个数作为子数组
            or_left.emplace_back(x, i);

            // 原地去重（相同或值只保留最左边的）
            // 原理见力扣 26. 删除有序数组中的重复项
            int m = 1;
            for (int j = 1; j < or_left.size(); j++) {
                if (or_left[j].first != or_left[j - 1].first) {
                    or_left[m++] = or_left[j];
                }
            }
            or_left.resize(m);

            for (int k = 0; k < m; k++) {
                auto [or_val, left] = or_left[k];
                int right = k + 1 < m ? or_left[k + 1].second - 1 : i;
                // 对于左端点在 [left, right]，右端点为 i 的子数组，OR 值都是 or_val
                auto it = last.find(or_val);
                if (it != last.end() && it->second >= left) {
                    ans += min(right, it->second) - left + 1;
                }
            }
        }
        return ans;
    }
};
```

* [3574. 最大子数组 GCD 分数](https://leetcode.cn/problems/maximize-subarray-gcd-score/description/)
    
    * 注意去重的方式，用前後兩個判斷是否重複，更新區間右端點
    * 這題的重點:
        1. $\gcd$ 越多次，$\gcd$ 越小
        2. $\gcd(x, y) = g$ 的最小公因子 $2^k$ 為 $lowbit(g)$。
    * 假設固定右端點 $i$ ，往左移動左端點 $g$ 的值只會非嚴格的單調遞減，因此我們要考慮的是每個 $g_j$ 構成的區間 $(L_j, R_j]$ 能構造出的最大答案。
    * 假設 $g_j$ 的對應區間為 $(L_j, R_j]$，由 2. 可以知道在 $(L_j, i]$ 中的元素 x 的 $lowbit(x)$ 不會比 $lowbit(g_j)$ 還要小，否則與 $g_j$ 矛盾。
    * 因此考慮 $(L_j, i]$ 中的 $lowbit(g_j)$ 出現位置 $pos$，若是合法的左端點會是 $max(L_j, pos[sz - (k + 1)])$，$pos[sz - (k + 1)]$ 表示最多操作 k 次的合法左端點。
* [3605. 数组的最小稳定性因子](https://leetcode.cn/problems/minimum-stability-factor-of-array/description/)
    關鍵字: **子數組GCD**，貪心，一旦超過 limit 就進行操作變成 1，後面的 gcd 也會跟著變成 1，因此只要判斷 intervals 第一個就可以。

```cpp
long long maxGCDScore(vector<int>& nums, int k) {
    const int n = nums.size();
    int mx = bit_width((uint32_t) ranges::max(nums));
    vector<vector<int>> lowbit_pos(mx);
    ll ans = 0;

    //(l, r]
    struct Interval { int g, l, r; };
    vector<Interval> intervals;
    for(int i = 0; i < n; ++i) {
        int &x = nums[i];
        int tz = countr_zero(1u * x);
        lowbit_pos[tz].push_back(i);
        for(auto &p: intervals) {
            p.g = gcd(p.g, x);
        }
        intervals.emplace_back(x, i - 1, i);
        int idx = 1;
        // 去重（合并 g 相同的区间）
        for(int j = 1; j < intervals.size(); ++j) {
            if(intervals[j].g != intervals[j - 1].g) {
                intervals[idx++] = intervals[j];
            } else {// 因為需要合併區間，所以用前後判斷是否要合併
                intervals[idx - 1].r = intervals[j].r;
            }
        }
        intervals.resize(idx);
        // 此时我们将区间 [0,i] 划分成了 len(intervals) 个左开右闭区间
        // 对于 intervals 中的 (l,r]，对于任意 j∈(l,r]，gcd(区间[j,i]) 的计算结果均为 g
        for(auto &[g, l, r]: intervals) {
            ans = max(ans, 1LL * g * (i - l));
            int tz = countr_zero(1u * g);
            auto &pos = lowbit_pos[tz];
            int minL = pos.size() > k ? max(l, pos[pos.size() - (k + 1)]) : l;
            if(minL < r) {
                ans = max(ans, 2LL * g * (i - minL));
            }
        }
    }
    return ans;
}
```

* [和与乘积](https://www.dotcpp.com/oj/problem2622.html)

## 同時維護 AND 和 GCD

Weekly Contest 534 Q3 要統計有多少個子陣列滿足 `AND == GCD`。固定右端點 $r$，對每個左端點 $l$，直接記錄同一段 $[l,r]$ 的 `(AND, GCD)`。兩者只要有一個改變，就開新的一段。

### 把每一組 (AND, GCD) 畫成一個點

以 `nums = [1,2,6,4,4,12,28]` 為例，下標從 0 開始。固定 `r = 6`，讓 `l` 從 6 往左移到 0。圖中兩軸只列出實際出現的值，AND 往右遞減，GCD 往下遞減。

![固定右端點 6，左端點向左移動時，AND 和 GCD 在格點上走出向右下的階梯。](./and-gcd-path.svg)

| 左端點 l | 新加入的值 | (AND, GCD) | 移動方向 |
| --- | --- | --- | --- |
| 6 | 28 | (28, 28) | 起點 |
| 5 | 12 | (12, 4) | ↘ 兩者都變小 |
| 4 | 4 | (4, 4) | → 只有 AND 變小 |
| 3 | 4 | (4, 4) | 停在原地 |
| 2 | 6 | (4, 2) | ↓ 只有 GCD 變小 |
| 1 | 2 | (0, 2) | → 只有 AND 變小 |
| 0 | 1 | (0, 1) | ↓ 只有 GCD 變小 |

**去重時比較相鄰兩個點，計算答案時比較同一個點的兩個值。**

* `l = 4` 和 `l = 3` 都落在 `(4,4)`，可以合併，對應的左端點區間為 `[3,5)`。因為 $4=4$，這一段貢獻 $5-3=2$。
* `l = 2` 時 AND 仍為 4，但 GCD 變成 2，必須另開一段。若只看 AND 就會多算一個。
* 再加上起點 `(28,28)`，以 6 結尾的合法子陣列共有 3 個，即 `[3,6]`、`[4,6]`、`[6,6]`。

### 為什麼最多只有 m + k − 1 個狀態？

假設 AND 有 $m$ 種值，GCD 有 $k$ 種值。左端點向左移時，兩者都不會變大，因此路徑不會往回走。

從左上角到右下角，水平方向最多走 $m-1$ 格，垂直方向最多走 $k-1$ 格。斜走一步同時用掉一格水平和一格垂直距離，卻只新增一個狀態。加上起點，不同狀態數 $N$ 的上界為

$$
\boxed{N\le 1+(m-1)+(k-1)=m+k-1}
$$

圖中 $m=k=4$，最多 7 個狀態。第一步斜走，少經過一個點，所以實際只有 6 個。停在原地只會增加該狀態對應的左端點數量。

設陣列元素皆為正整數，$V=\max(nums)$。AND 每次改變至少清掉一個 1 bit，GCD 每次改變都成為原值的真因數，至多剩一半。兩者各自只會改變 $O(\log V)$ 次，合併後仍是 $O(\log V)$ 個狀態。

### 右端點往右移時怎麼更新？

圖中固定 `r`、往左枚舉 `l` 是為了看出狀態數上界。實作時由左往右枚舉 `r`，沿用上一輪壓縮好的區間。

若一整段左端點的狀態都是 `(a,g)`，加入右端點 `x = nums[r]` 後，整段都變成 `(a & x, gcd(g,x))`，原本合併的區間不會分裂。再加入單獨一個 `x` 的狀態 `(x,x)`，把更新後相鄰且相同的狀態合併即可。

### C++ 模板

`l` 記錄該段最小左端點。下一段的起點就是這一段的右界（不含），最後一段用 `r + 1`。

```cpp
long long countSubarrays(vector<int>& nums) {
    struct Node {
        int a, g, l;
    };
    vector<Node> seg;
    long long ans = 0;
    for (int r = 0; r < nums.size(); ++r) {
        int x = nums[r];
        for (auto& [a, g, l] : seg) {
            a &= x;
            g = gcd(g, x);
        }
        seg.push_back({x, x, r});

        // 只合併相鄰且兩個值都相同的段，保留最小左端點
        seg.erase(unique(seg.begin(), seg.end(), [](const Node& u, const Node& v) {
            return u.a == v.a && u.g == v.g;
        }), seg.end());

        for (int j = 0; j < seg.size(); ++j) {
            auto [a, g, l] = seg[j];
            int end = j + 1 < seg.size() ? seg[j + 1].l : r + 1;
            if (a == g) ans += end - l; // 左端點落在 [l, end)
        }
    }
    return ans;
}
```

### 用 `ranges::unique` 依多個欄位去重 {#ranges-unique}

固定子陣列右端點 `i`，用 `vector<array<int, 3>> data` 存 `{AND, GCD, l}`，依左端點 `l` 由小到大排列。以下的 `[L, R]` 表示同一組 `(AND, GCD)` 對應的 **左端點範圍**。

`ranges::unique` 只保留每組連續相同的第一筆。用第三個參數（projection）取出 `(AND, GCD)` 比較，忽略 `l`。**正向去重保留 L，反向去重保留 R**，兩種寫法擇一。

#### 保留左端點 L

```cpp
data.erase(ranges::unique(data, {}, [](auto& a) {
    return pair{a[0], a[1]};
}).begin(), data.end());

for (int j = 0; j < data.size(); ++j) {
    int L = data[j][2];
    int R = j + 1 < data.size() ? data[j + 1][2] - 1 : i;
    // [L, R]
}
```

#### 保留右端點 R

```cpp
auto tail = ranges::unique(data | views::reverse, {}, [](auto& a) {
    return pair{a[0], a[1]};
});
data.erase(data.begin(), tail.begin().base());

for (int j = 0; j < data.size(); ++j) {
    int L = j == 0 ? 0 : data[j - 1][2] + 1;
    int R = data[j][2];
    // [L, R]
}
```

反向去重時，保留的元素會集中在原陣列的後面，所以用 `.base()` 轉回正向迭代器，刪掉前面多餘的元素。

以上面的 `nums = [1, 3, 3, 7]`、`i = 3` 為例，`(3, 1)` 對應的左端點範圍是 `[1, 2]`。

| 去重方向 | 保留的資料 | 怎麼還原區間 |
| --- | --- | --- |
| 正向 | `{3, 1, 1}` | 下一段從 3 開始，所以 `R = 3 - 1 = 2` |
| 反向 | `{3, 1, 2}` | 上一段在 0 結束，所以 `L = 0 + 1 = 1` |
