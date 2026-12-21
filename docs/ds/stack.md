# Stack

## Monotonic stack

單調棧中的每個元素最多進出棧各一次，基本操作合計 $O(n)$。

### 0. 核心直覺：極值的變化點

**固定右端點，站在當前位置往回看。只記錄沿途刷新極值的位置，就能還原所有後綴區間的極值。**

以最大值為例，站在 `i = 5` 往左看。

```cpp
nums = [5, 1, 4, 4, 3, 2]
idx  = [0, 1, 2, 3, 4, 5]
```

| 位置 | 元素 | 目前最大值 | 是否刷新 |
|---:|---:|---:|:---:|
| 5 | 2 | 2 | 是 |
| 4 | 3 | 3 | 是 |
| 3 | 4 | 4 | 是 |
| 2 | 4 | 4 | 否 |
| 1 | 1 | 4 | 否 |
| 0 | 5 | 5 | 是 |

將變化點依 index 由小到大排列，就得到棧底到棧頂的內容。

```cpp
// (idx, val)
st = [(0,5), (3,4), (4,3), (5,2)]
```

#### 0.1 為什麼可以 pop？

加入 `x` 後，從右往左第一個就會看到 `x`。舊的變化點只要小於等於 `x`，就無法再刷新最大值。未來右端點繼續延伸，往回看時也一定會先經過 `x`。

```cpp
while (!st.empty() && nums[st.back()] <= x)
    st.pop_back();
```

#### 0.2 為什麼 pop 包含等號？

往回看時，右邊的 `4` 已刷新最大值，左邊的 `4` 沒有提供新資訊。只維護極值變化點時，保留右邊的 `4` 即可。

若要找左側第一個大於等於自己的元素，左邊的 `4` 就是右邊的 `4` 要找的答案。此時只 pop 嚴格較小的值。

#### 0.3 為什麼每個節點都代表一段區間？

令 $mx[l]=\max(nums[l..i])$，固定 $i=5$。

```cpp
nums = [5, 1, 4, 4, 3, 2]
mx   = [5, 4, 4, 4, 3, 2]
```

| idx | val | 負責的左端點 |
|---:|---:|---|
| 0 | 5 | `(-1,0]` |
| 3 | 4 | `(0,3]` |
| 4 | 3 | `(3,4]` |
| 5 | 2 | `(4,5]` |

往左掃到 `R = 3` 時，最大值刷新為 4，位置 3 要算進去。掃到 `L = 0` 時，最大值已變成 5，位置 0 要排除。所以 4 負責的左端點是 $(L,R]=[1,3]$。

### 操作速查表

由左往右掃，維護最大值單調遞減棧。下圖畫的是 `j` 即將被 pop 的瞬間。

![藍色為剩餘的遞減棧，右端 L 是下一個棧頂。橘色 j 即將被 pop，綠色 i 尚未入棧。](./stack-pop.svg)

- **L**（藍色右端）是 pop 後的新棧頂。棧空時用 `-1`。
- **j**（橘色）是 pop 前的棧頂。
- **i**（綠色）是當前遍歷位置，尚未入棧。

```cpp
while (!st.empty() && nums[st.back()] <= nums[i]) {
    int j = st.back();
    st.pop_back();
    int L = st.empty() ? -1 : st.back();
}
```

圖中 `nums[i] > nums[L]`，下一輪還會 pop `L`。每次 pop 都要重新取得 `j` 和 `L`。

| 我想做什麼？ | 操作時機 | 取得的資訊 |
|---|---|---|
| 找當前元素的左邊界 | `while` 外、push 前 | 最終棧頂 |
| 找舊元素的右邊界 | `while` 內 | 當前位置 `i` |
| 求 `j` 作為極值可向左右延伸的範圍 | 每次 pop 後 | $(L,i)$ |
| 固定右端點 `i-1`，求 `j` 負責的左端點範圍 | 每次 pop 後 | $(L,j]$ |
| 取得新元素接管的完整區間 | `while` 外、push 前 | $(L,i]$，此時 $L$ 為最終棧頂 |
| 移除舊貢獻或計算變化量 | `while` 內 | 舊值、舊區間長度 |
| 加入合併後的貢獻、維護前綴和 | `while` 外 | 新值、新區間長度 |
| 合併 DP 狀態 | `while` 內 | 被取代的各段資訊 |
| 利用最近的更大／更小元素轉移 | `while` 外 | 最終棧頂的 DP 狀態 |
| 移除可以被取代的選擇 | 每次 pop 前 | 比較優劣，確認剩餘選擇可行 |

以下為獨立的 C++20 片段，假設 `n = nums.size()`、`using ll = long long;`。

### 1. 尋找最近符合條件的元素

#### 1.1 找當前元素左側最近的更小元素

以當前元素為對象。先移除不符合條件的候選元素，在 `while` 外讀取答案。

```cpp
vector<int> st, left(n, -1);
for (int i = 0; i < n; ++i) {
    int x = nums[i];
    while (!st.empty() && nums[st.back()] >= x)
        st.pop_back();

    if (!st.empty()) left[i] = st.back();
    st.push_back(i);
}
```

以 `[2,5,3,4]` 為例，遇到 `3` 可以移除 `5`。對未來的元素而言，只要 `5` 符合更小的條件，`3` 也符合，而且距離更近。

#### 1.2 找舊元素右側第一個更小元素

以棧頂元素為對象。棧中都是還在等待答案的位置，當前元素符合誰的需求，就在 `while` 內替誰記錄答案。

```cpp
vector<int> st, right(n, n);
for (int i = 0; i < n; ++i) {
    while (!st.empty() && nums[st.back()] > nums[i]) {
        int j = st.back();
        st.pop_back();
        right[j] = i;
    }
    st.push_back(i);
}
```

| 想找的關係 | 幫當前元素找左邊，pop 不符合者 | 幫舊元素找右邊，pop 已找到答案者 |
|---|---|---|
| 嚴格更小 | `top >= x` | `top > x` |
| 小於等於 | `top > x` | `top >= x` |
| 嚴格更大 | `top <= x` | `top < x` |
| 大於等於 | `top < x` | `top <= x` |

表中 `top` 代表棧頂的值。

#### 1.3 選擇遍歷方向

| 遍歷方向 | `while` 內 | `while` 外 |
|---|---|---|
| 左 → 右 | 舊元素的右邊界 | 當前元素的左邊界 |
| 右 → 左 | 舊元素的左邊界 | 當前元素的右邊界 |

只需要單側邊界時，可以選擇讓自己在 `while` 外讀取答案的方向。

#### 1.4 在候選元素中二分搜尋

若棧存 index，對應的值嚴格遞增，可找棧中最後一個值小於 `k` 的位置。

```cpp
auto it = ranges::lower_bound(st, k, {}, [&](int i) {
    return nums[i];
});
if (it != st.begin()) {
    int idx = *prev(it);
}
```

只會搜尋仍保留在棧中的候選元素。這裡假設棧中沒有哨兵。

代表題：LC 496、503、739。

### 2. 尋找當前元素作為極值的生效範圍

#### 2.1 取得左右邊界

以最小值為例，相同最小值的貢獻歸給最右側元素。當 `j` 被 pop，左右邊界就同時確定。

```cpp
vector<int> st = {-1};
ll ans = 0;
for (int i = 0; i <= n; ++i) {
    while (st.size() > 1 && (i == n || nums[st.back()] >= nums[i])) {
        int j = st.back();
        st.pop_back();
        int L = st.back(), R = i;
        ans += 1LL * nums[j] * (j - L) * (R - j);
    }
    if (i < n) st.push_back(i);
}
```

`i == n` 時結算右側沒有阻擋元素的位置。

#### 2.2 生效區間與貢獻次數

在 `[1,4,3,5,2]` 中，`j = 2` 的值為 3，左側阻擋位置 $L=0$，右側阻擋位置 $R=4$。

| 需求 | 計算方式 |
|---|---|
| 生效區間 | $(L,R)=[1,3]$ |
| 生效長度（如柱狀圖矩形寬度） | $R-L-1=3$ |
| 可選左端點 | $(L,j]$ |
| 可選右端點 | $[j,R)$ |
| 子陣列數量 | $(j-L)(R-j)=4$ |

#### 2.3 pop 是否包含等號？

由左往右遍歷時，包含 `=` 會讓新元素取代舊元素，否則相等元素同時留在棧上。

| pop 條件 | 左側阻擋元素 | 右側阻擋元素 | 相等極值歸屬 |
|---|---|---|---|
| `top >= x` | `<` | `<=` | 最右側最小值 |
| `top > x` | `<=` | `<` | 最左側最小值 |
| `top <= x` | `>` | `>=` | 最右側最大值 |
| `top < x` | `>=` | `>` | 最左側最大值 |

用 `[2,2,2]` 手推，`>=` 時各位置負責的子陣列數為 `[1,2,3]`，`>` 時為 `[3,2,1]`，總數都是 6。

**等號決定誰能跨過相等值。** 若 $L,R$ 都是阻擋位置，兩端都排除，有效區間始終是 $(L,R)$。

#### 2.4 每個元素都需要完整的最大延伸範圍

若相同最小值可以互相跨越，兩側都要找嚴格更小元素。可以分兩次遍歷，在 `while` 外取得答案。

```cpp
vector<int> st, left(n), right(n);
for (int i = 0; i < n; ++i) {
    while (!st.empty() && nums[st.back()] >= nums[i])
        st.pop_back();
    left[i] = st.empty() ? -1 : st.back();
    st.push_back(i);
}
st.clear();
for (int i = n - 1; i >= 0; --i) {
    while (!st.empty() && nums[st.back()] >= nums[i])
        st.pop_back();
    right[i] = st.empty() ? n : st.back();
    st.push_back(i);
}
```

例如 `[2,2]` 的兩個位置都能延伸到整段。若用來累加貢獻，整段就會重複計算。

代表題：LC 84、907、2104。

### 3. 維護前綴／後綴區間資訊

#### 3.1 固定右端點，維護所有後綴的最大值

固定 $i$，令 $f[l]=\max(nums[l..i])$。左端點越往右，區間最大值只會維持或減少。

| i | 新元素 | f |
|---|---|---|
| 0 | 5 | `[5]` |
| 1 | 1 | `[5,1]` |
| 2 | 4 | `[5,4,4]` |
| 3 | 3 | `[5,4,4,3]` |
| 4 | 2 | `[5,4,4,3,2]` |

把相同的值壓成一段，每個節點記錄該段的最後一個位置與極值。

```cpp
struct Node { int idx, val; };
```

| idx | val | 負責的左端點 |
|---|---|---|
| 0 | 5 | `(-1,0]` |
| 2 | 4 | `(0,2]` |
| 3 | 3 | `(2,3]` |
| 4 | 2 | `(3,4]` |

#### 3.2 新增元素影響了哪些區間？

```cpp
vector<Node> st = {{-1, INT_MAX}};
for (int i = 0; i < n; ++i) {
    int x = nums[i];
    while (st.size() > 1 && st.back().val <= x) {
        auto [j, old] = st.back();
        st.pop_back();
        int L = st.back().idx;
        // (L, j] 的最大值從 old 更新為 x
    }
    int L = st.back().idx;
    // 新節點接管 (L, i]
    st.push_back({i, x});
}
```

加入 `4` 後，`f` 從 `[5,4,4,3,2]` 變成 `[5,4,4,4,4,4]`。

| pop 的值 | 影響區間 | 更新 |
|---|---|---|
| 2 | `(3,4]` | 2 → 4 |
| 3 | `(2,3]` | 3 → 4 |
| 4 | `(0,2]` | 4 → 4 |

最後新節點接管 `(0,5]`。相等時 pop 的貢獻變化量為 0，但可以合併相鄰同值區間。

#### 3.3 同一次 pop，何時用 (L,i)，何時用 (L,j]？

```cpp
nums = [5, 1, 4, 3, 2, 6]
idx  = [0, 1, 2, 3, 4, 5]
```

加入 6 時依序 pop 2、3、4、5。看值 4 被 pop 的瞬間，$L=0$、$j=2$、$i=5$。

**4 作為最大值，可以向左右延伸多遠？**

位置 0 的 5 和位置 5 的 6 都會擋住 4。排除兩側，得到 $(L,i)=[1,4]$，對應子陣列 `[1,4,3,2]`。

**加入 6 之前，哪些左端點對應的區間最大值是 4？**

固定右端點 `i-1 = 4`，列出每個左端點對應的最大值。

```cpp
nums = [5, 1, 4, 3, 2]
mx   = [5, 4, 4, 3, 2]
```

左端點必須包含或早於位置 `j = 2`，才能取到 4。因此只有 $(L,j]=[1,2]$。左端點 3 和 4 的舊值已在前兩次 pop 處理，再算到 `i-1` 就會重複。

| 目的 | 區間 | 長度 |
|---|---|---|
| 求包含 `j` 的極值生效範圍 | $(L,i)$ | $i-L-1$ |
| 固定右端點 `i-1`，求舊節點 `j` 負責的左端點 | $(L,j]$ | $j-L$ |
| 全部 pop 完，求新節點 `i` 負責的左端點 | $(L,i]$，取最終的 $L$ | $i-L$ |

#### 3.4 固定左端點，維護所有前綴的最大值

由右往左掃，令 $f[r]=\max(nums[i..r])$。節點改記分段的第一個位置，舊區間變成左閉右開。

```cpp
vector<Node> st = {{n, INT_MAX}};
for (int i = n - 1; i >= 0; --i) {
    int x = nums[i];
    while (st.size() > 1 && st.back().val <= x) {
        auto [j, old] = st.back();
        st.pop_back();
        int R = st.back().idx;
        // [j, R) 的最大值從 old 更新為 x
    }
    // 新節點接管 [i, st.back().idx)
    st.push_back({i, x});
}
```

#### 3.5 只需要每個極值的出現次數

不需要實際位置時，直接維護 `(val, cnt)`。例如 `[5,4,4,3,2]` 壓縮成 `[(5,1),(4,2),(3,1),(2,1)]`。

```cpp
vector<pair<int, int>> st;
for (int x : nums) {
    int cnt = 1;
    while (!st.empty() && st.back().first <= x) {
        cnt += st.back().second;
        st.pop_back();
    }
    st.emplace_back(x, cnt);
}
```

代表題：LC 901、2866。

### 4. 維護區間的聚合資訊

#### 4.1 所有以當前位置結尾的區間最大值總和

要求 $S_i=\sum_{l=0}^{i}\max(nums[l..i])$。

**方法一：移除舊貢獻，加入新貢獻**

```cpp
ll sum = 0;
vector<pair<int, int>> st;
for (int x : nums) {
    int cnt = 1;
    while (!st.empty() && st.back().first <= x) {
        auto [old, len] = st.back();
        st.pop_back();
        sum -= 1LL * old * len;
        cnt += len;
    }
    sum += 1LL * x * cnt;
    st.emplace_back(x, cnt);
}
```

**方法二：直接維護變化量**

每段只補上 $\Delta=(x-old)\times len$，最後加上新區間 `[i,i]`。

```cpp
ll sum = 0;
vector<Node> st = {{-1, INT_MAX}};
for (int i = 0; i < n; ++i) {
    int x = nums[i];
    while (st.size() > 1 && st.back().val <= x) {
        auto [j, old] = st.back();
        st.pop_back();
        int L = st.back().idx;
        sum += (1LL * x - old) * (j - L);
    }
    sum += x;
    st.push_back({i, x});
}
```

#### 4.2 在單調棧上維護前綴和

每次只修改尾端，可以在 pop 完後沿用剩下的棧頂前綴和。對 `f = [5,4,4,3,2]`：

| idx | val | pre |
|---|---|---|
| -1 | INF | 0 |
| 0 | 5 | 5 |
| 2 | 4 | 13 |
| 3 | 3 | 16 |
| 4 | 2 | 18 |

```cpp
struct PrefixNode { int idx, val; ll pre; };
vector<PrefixNode> st = {{-1, INT_MAX, 0}};
auto push = [&](int i, int x) {
    while (st.size() > 1 && st.back().val <= x)
        st.pop_back();
    auto [j, v, pre] = st.back();
    st.push_back({i, x, pre + 1LL * (i - j) * x});
};
```

#### 4.3 查詢任意左端點區間的極值總和

查 `f[0..1]` 時，二分找到第一個 `idx >= 1` 的節點，即 `idx = 2`，扣掉多算的 `f[2]`，得到 $13-(2-1)\times4=9$。

```cpp
auto prefix = [&](int k) -> ll {
    auto it = ranges::lower_bound(st, k, {}, &PrefixNode::idx);
    return it->pre - 1LL * (it->idx - k) * it->val;
};
auto query = [&](int l, int r) -> ll {
    return prefix(r) - prefix(l - 1);
};
```

`pre` 包含當前 index，故閉區間和為 $P(r)-P(l-1)$。哨兵提供 $P(-1)=0$。查詢範圍須在已維護的左端點內。

#### 4.4 同時維護最大值與最小值的貢獻

Biweekly 198 Q4 固定右端點 $r$，維護 $S_r=\sum_{l=0}^{r}mx[l]/mn[l]$。每次 pop 由自己的棧決定區間 $I=(L,j]$，再查另一個棧。

| 更新 | 貢獻變化量 |
|---|---|
| 最大值 `old → x` | $(x-old)\sum_{l\in I}1/mn[l]$ |
| 最小值 `old → x` | $(1/x-1/old)\sum_{l\in I}mx[l]$ |

最大值棧維護最大值總和，最小值棧維護倒數和。倒數和的修正項是 $(idx-k)/val$，使用浮點除法，`k == -1` 時直接回傳 0，避免除以哨兵值 0。

處理完舊區間，再加上 `[r,r]` 的貢獻 1。每次 pop 二分查詢一次，總時間 $O(n\log n)$，空間 $O(n)$。

#### 4.5 將極值變化轉成區間修改

當需要維護更複雜的統計資訊，可用單調棧找到區間，再交給 Lazy Segment Tree。以下假設 `update` 接受閉區間。

```cpp
while (st.size() > 1 && st.back().val <= x) {
    auto [j, old] = st.back();
    st.pop_back();
    seg.update(st.back().idx + 1, j, x, old);
}
```

### 5. 利用單調棧優化 DP

#### 5.1 找上一個更小元素進行轉移

以 LC 907 為例，定義 $dp[i]=\sum_{l=0}^{i}\min(nums[l..i])$。令 $j$ 為左側最近的嚴格更小元素位置。

| 左端點 | 貢獻 |
|---|---|
| $[0,j]$ | 原本的最小值不變，沿用 $dp[j]$ |
| $(j,i]$ | 最小值全部為 `nums[i]` |

因此 $dp[i]=dp[j]+(i-j)\times nums[i]$，約定 $dp[-1]=0$。

```cpp
vector<int> st = {-1};
vector<ll> dp(n);
for (int i = 0; i < n; ++i) {
    while (st.size() > 1 && nums[st.back()] >= nums[i])
        st.pop_back();
    int j = st.back();
    dp[i] = (j == -1 ? 0 : dp[j]) + 1LL * (i - j) * nums[i];
    st.push_back(i);
}
```

#### 5.2 合併具有相同極值的 DP 狀態

分割型 DP 中，令 `prev[j]` 為前一層處理前 `j` 個元素的成本。

$$
dp[i]=\min_{0\le j\le i}\{prev[j]+\max(nums[j..i])\}
$$

若多個切點的區間最大值同為 $x$，則 $\min_j\{prev[j]+x\}=\min_j\{prev[j]\}+x$。合併時只需保留最小的 `prev[j]`。

- `val` 記錄該段最大值。
- `best` 記錄該段最小的 `prev[j]`。
- `mn` 記錄截至該節點的最小轉移成本。

```cpp
struct State { int val; ll best, mn; };
vector<State> st;
vector<ll> dp(n, INF);
for (int i = 0; i < n; ++i) {
    int x = nums[i];
    ll best = prev[i];
    while (!st.empty() && st.back().val <= x) {
        best = min(best, st.back().best);
        st.pop_back();
    }
    ll mn = (best == INF ? INF : best + x);
    if (!st.empty()) mn = min(mn, st.back().mn);
    st.push_back({x, best, mn});
    dp[i] = mn;
}
```

`INF` 表示不可達。此處 `dp[i]` 處理到 index `i`，轉入下一層時對應前 `i + 1` 個元素。

代表題：LC 907、1335、2866。

### 6. Greedy 維護最優序列

#### 6.1 刪除 k 個元素，使字典序最小

每次 pop 前確認能改善字典序，且還有刪除額度。相等時保留舊元素，避免浪費額度。

```cpp
string st;
for (char x : s) {
    while (k > 0 && !st.empty() && st.back() > x) {
        st.pop_back();
        --k;
    }
    st.push_back(x);
}
st.resize(st.size() - k);
```

若還有額度，留下的字串一定非嚴格遞增，從尾端刪除即可。

#### 6.2 保留長度恰好為 k 的最小字典序子序列

pop 後保留的數量加上剩餘可選數量必須至少為 $k$。當前元素還沒 push，所以剩餘數量為 $n-i$。

```cpp
vector<int> st;
for (int i = 0; i < n; ++i) {
    int x = nums[i];
    while (!st.empty() && st.back() > x &&
           (int)st.size() - 1 + (n - i) >= k)
        st.pop_back();
    if ((int)st.size() < k) st.push_back(x);
}
```

#### 6.3 每種字元恰好出現一次，且字典序最小

確認被移除的字元未來能補回。以下假設只有小寫英文字母。

```cpp
int cnt[26] = {};
bool used[26] = {};
string st;
for (char c : s) ++cnt[c - 'a'];
for (char x : s) {
    --cnt[x - 'a'];
    if (used[x - 'a']) continue;
    while (!st.empty() && st.back() > x && cnt[st.back() - 'a'] > 0) {
        used[st.back() - 'a'] = false;
        st.pop_back();
    }
    st.push_back(x);
    used[x - 'a'] = true;
}
```

| 需求 | pop 條件 |
|---|---|
| 字典序最小／最大 | `top > x` ／ `top < x` |
| 刪除 k 個元素 | 還有刪除額度 |
| 保留 k 個元素 | 剩餘數量足以補滿 |
| 每種字元恰好一次 | 被移除的字元未來還能補回 |

代表題：LC 402、316、1673。

### Checklist

- [ ] 我要求的是邊界、生效範圍、分段資訊、聚合資訊、DP 轉移，還是最優序列？
- [ ] 固定哪一側端點？從哪個方向遍歷？
- [ ] 一個節點代表什麼？為什麼可以 pop？
- [ ] 相等時讓誰負責？需要合併嗎？
- [ ] pop 前要保存哪些舊資訊？pop 後的新棧頂代表什麼？
- [ ] 區間的第一個和最後一個合法位置各是誰？
- [ ] 在 `while` 內逐段處理，還是在 `while` 外合併處理？
- [ ] 遍歷結束後是否有尚未結算的元素？
