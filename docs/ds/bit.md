# Fenwick Tree / Binary Indexed Tree

## 1. 操作速查表

| 操作 | 維護資訊 | 初始化 |
| --- | --- | --- |
| [單點加、區間和](#bit-basic) | $a_i$ | `FenwickTree<ll> t(n);` |
| [區間加、單點值](#bit-diff) | $d_i=a_i-a_{i-1}$ | `DiffFenwickTree<ll> t(n + 1);` |
| [區間加、區間和](#bit-range) | $d_i$ 和 $i\cdot d_i$ | `RangeFenwickTree<ll> t(n + 1);` |
| [值域統計、第 k 小的下標](#bit-kth) | 出現次數 | `FenwickTree<int> t(V);` |
| [第 k 小的原值、前 k 小的和](#bit-kth-code) | 次數和數值總和 | `OrderStatisticBIT t(sorted);` |

表中 `ll` 為 `long long`，`n` 為原陣列長度，`V` 為值域大小，`sorted` 為排序去重後的原值陣列。詳見[初始化與下標轉換](#bit-index)。

設 BIT 長度為 $n$，單次操作 $O(\log n)$，空間 $O(n)$。模板使用 C++20、`using namespace std;`，BIT 下標從 1 開始，區間為閉區間 $[l,r]$。

## 2. 基本原理

### Lowbit

`i & -i` 取出二進位最低位的 1 所代表的值。

```text
 i = 10010
-i = (NOT i) + 1 = 01101 + 1 = 01110
 i & -i = 00010
```

`tree[i]` 維護以 $i$ 為右端點、長度為 $\operatorname{lowbit}(i)$ 的區間。

$$
[i-\operatorname{lowbit}(i)+1,i]
$$

![每格數字是 tree 的下標，藍色為查詢路徑，橘色為更新路徑](./bit-intervals.svg)

每條色塊的數字是右端點。`tree[8]` 管 $[1,8]$，查詢前 13 項和修改第 5 項都會用到它。

### Query 與 Update

| 操作 | 每一步 | 走訪順序（n = 16） |
| --- | --- | --- |
| `pre(13)` | `i -= i & -i` | 13 → 12 → 8 → 0，遇 0 停止 |
| `update(5, val)` | `i += i & -i` | 5 → 6 → 8 → 16，超過 n 停止 |

* 查詢時，每次移除最低位的 1，也可以寫成 `i &= i - 1`。因為 $13=(1101)_2=8+4+1$，依序取 $[13,13]$、$[9,12]$、$[1,8]$，剛好拼成 $[1,13]$。
* 修改時，更新所有包含 5 的關鍵區間，依序為 $[5,5]$、$[5,6]$、$[1,8]$、$[1,16]$。

### 初始化與下標轉換 {#bit-index}

建構子接收的大小等於 **BIT 最大有效下標**。模板內部已預留第 0 格，差分另外多開一格存放 `r + 1`。

| 用途 | 原始範圍 | BIT 有效下標 | 傳入大小 |
| --- | --- | --- | --- |
| 一般陣列 | `[0, n-1]` | `[1, n]` | `n` |
| 一般陣列 | `[1, n]` | `[1, n]` | `n` |
| 值域統計 | `[0, mx]` | `[1, mx+1]` | `mx + 1` |
| 值域統計 | `[1, mx]` | `[1, mx]` | `mx` |
| 離散化 | `sorted` 中的原值 | `[1, V]` | `V = sorted.size()` |
| 差分 | `[1, n]` | `[1, n+1]` | `n + 1` |

原陣列使用 0-based 時，先確定右端點是否包含在內。

```cpp
t.query(l + 1, r + 1); // [l, r]，最後一項是 r
t.query(l + 1, r);     // [l, r)，最後一項是 r - 1
```

## 3. 單點修改、區間查詢 {#bit-basic}

令 $S_i=\sum_{j=1}^i a_j$，則 $sum(l,r)=S_r-S_{l-1}$。

??? example "C++20 · FenwickTree 完整模板"

    ```cpp
    #define bit_idx(i) ((i) + 1)

    template<typename T>
    class FenwickTree {
        vector<T> tree;
        const int hi_bit;
    public:
        explicit FenwickTree(int n) : tree(n + 1),
            hi_bit(1 << (bit_width(1u * n) - 1)) {}

        void update(int i, T val) {
            for (; i < tree.size(); i += i & -i) tree[i] += val;
        }

        T pre(int i) const {
            T res = 0;
            for (; i > 0; i -= i & -i) res += tree[i];
            return res;
        }

        T query(int l, int r) const {
            return l > r ? T{} : pre(r) - pre(l - 1);
        }

        // 回傳第 k 小的 BIT 下標 i + 1。頻率非負、k >= 1，找不到回傳 n + 1。
        int kth(T k) const {
            int i = 0;
            for (int b = hi_bit; b; b >>= 1) {
                int nxt = i | b;
                if (nxt < tree.size() && tree[nxt] < k) {
                    k -= tree[nxt];
                    i = nxt;
                }
            }
            return i + 1;
        }
    };
    ```

[原模板來源](https://leetcode.cn/circle/discuss/mOr1u6/)

原陣列若使用 0-based，下標在呼叫時轉換一次。

```cpp
FenwickTree<long long> t(n);
t.update(bit_idx(i), val);
auto s = t.query(bit_idx(l), bit_idx(r));
```

!!! warning "下標 0"
    `pre(0)` 回傳 0。`update(0, val)` 會因為 lowbit 為 0 而無窮迴圈。

## 4. 區間修改、單點查詢 {#bit-diff}

**差分的前綴和可以還原單點值。** 令 $a_0=0$，定義 $d_i=a_i-a_{i-1}$，則 $a_i=\sum_{j=1}^i d_j$。

`query(i)` 回傳差分前綴和。若 BIT 只記錄修改量，更新後的值為 `a[i] + t.query(i)`。若已存入初始差分，直接取 `t.query(i)`。

對 $[l,r]$ 加上 $v$，區間內相鄰兩項同時增加，差值不變。只需修改 $d_l$ 和 $d_{r+1}$。

例如對 $[2,4]$ 加 3。

| i | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| 原陣列 | 1 | 2 | 3 | 4 | 5 |
| 原差分 | 1 | 1 | 1 | 1 | 1 |
| 修改後差分 | 1 | **4** | 1 | 1 | **−2** |
| 修改後陣列 | 1 | 5 | 6 | 7 | 5 |

第 4、5 節的差分 BIT 都多開一格，讓 `r == n` 時也能在 `n + 1` 記錄 `-val`。原陣列的查詢範圍仍是 `[1, n]`。

??? example "C++20 / C++23 · DiffFenwickTree 完整模板"

    ```cpp
    template<typename T>
    class DiffFenwickTree {
        vector<T> tree;

    public:
        explicit DiffFenwickTree(int n) : tree(n + 1) {}

        // d[i] += val
        void add(int i, T val) {
            for (; i < tree.size(); i += i & -i)
                tree[i] += val;
        }

        // [l, r] 加上 val
        void update(int l, int r, T val) {
            add(l, val);
            add(r + 1, -val);
        }

        // d[1] + ... + d[i]
        T query(int i) const {
            T res = 0;
            for (; i > 0; i -= i & -i)
                res += tree[i];
            return res;
        }
    };
    ```

以上表為例，先用 `add` 存入初始差分，之後用 `update` 修改區間。

```cpp
vector<int> a = {0, 1, 2, 3, 4, 5}; // a[0] = 0
int n = a.size() - 1;
DiffFenwickTree<long long> t(n + 1);
for (int i = 1; i <= n; ++i)
    t.add(i, 1LL * a[i] - a[i - 1]);

t.update(2, 4, 3);
auto value = t.query(3); // 6
```

!!! warning "差分 BIT 的前綴和不一定單調"
    `kth` 需要前綴和單調不減。上例的差分為 `[1,4,1,1,-2]`，前綴和為 `[1,5,6,7,5]`，最後從 7 降到 5，因此不能直接用 `kth` 二分。

## 5. 區間修改、區間查詢 {#bit-range}

### 差分的二次前綴和

要算前 4 項的和，先看每個 $d_j$ 出現幾次。

$$
\begin{aligned}
a_1&=d_1\\
a_2&=d_1+d_2\\
a_3&=d_1+d_2+d_3\\
a_4&=d_1+d_2+d_3+d_4\\
S_4&=4d_1+3d_2+2d_3+d_4
\end{aligned}
$$

$d_j$ 出現在 $a_j$ 到 $a_x$，共 $x-j+1$ 次。交換枚舉順序後，將查詢位置 $x$ 提出來。

$$
\begin{aligned}
S_x&=\sum_{i=1}^x\sum_{j=1}^i d_j\\
&=\sum_{j=1}^x(x-j+1)d_j\\
&=(x+1)\underbrace{\sum_{j=1}^x d_j}_{F(x)}
-\underbrace{\sum_{j=1}^x j\,d_j}_{G(x)}
\end{aligned}
$$

$$
\boxed{S_x=(x+1)\sum_{i=1}^{x}d_i-\sum_{i=1}^{x}i\cdot d_i}
$$

### 同一次遍歷維護 f 和 g

`f` 維護 $d_i$，`g` 維護 $i\cdot d_i$。兩者更新、查詢的路徑相同，可以共用迴圈，最後回傳 $(x+1)F(x)-G(x)$。

**加權用的是原始差分位置。** 修改 $d_5$ 時，雖然會經過節點 5、6、8，三處的 `g` 都要加上 `5 * val`，所以進迴圈前先算好 `iv`。

!!! warning "加權項可能溢位"
    即使 `val` 放得進 `int`，`i * val` 和 `(x + 1) * s` 仍可能超過範圍。例如 $10^5 \times 10^5 = 10^{10}$。建議用 `RangeFenwickTree<long long>`，讓乘法和累加都使用 64 位元整數。

??? example "C++20 · RangeFenwickTree 完整模板"

    ```cpp
    template<typename T>
    class RangeFenwickTree {
        vector<T> f, g;

        void add(int i, T val) {
            T iv = i * val; // 固定原始差分位置
            for (; i < f.size(); i += i & -i) {
                f[i] += val;
                g[i] += iv;
            }
        }

    public:
        explicit RangeFenwickTree(int n) : f(n + 1), g(n + 1) {}

        void update(int l, int r, T val) {
            add(l, val);
            add(r + 1, -val);
        }

        T pre(int i) const {
            T s = 0, t = 0;
            int x = i;
            for (; i > 0; i -= i & -i) {
                s += f[i];
                t += g[i];
            }
            return (x + 1) * s - t;
        }

        T query(int l, int r) const {
            return l > r ? T{} : pre(r) - pre(l - 1);
        }
    };
    ```

```cpp
RangeFenwickTree<long long> t(n + 1); // 預留 r + 1，初始全為 0
t.update(l, r, val);
auto s = t.query(l, r);
auto x = t.query(i, i);
```

### Weekly Contest 534 Q4

以 [Logtrick](../greedy/logtrick.md#and-gcd) 同時維護 AND 和 GCD。固定右端點 `i`，每找到一段合法左端點 `[L, R)` 就整段加一。將 Query 按右端點排序，更新完再回答右端點為 `i` 的查詢。

```cpp
// 原陣列 0-based，BIT 1-based
t.update(L + 1, R, 1);              // [L, R)
ans[id] = t.query(l + 1, i + 1);   // [l, i]
```

BIT 第 `j + 1` 格對應以 `j` 起頭、右端點 **小於等於 i** 的合法子陣列數量。查完要保留歷史貢獻，不做 rollback。

## 6. 樹狀陣列上二分 {#bit-kth}

### 值域 BIT

| 模板 | `update` 的第一個參數 | `kth(k)` 回傳值 |
| --- | --- | --- |
| `FenwickTree` | 1-based BIT 下標 | `i + 1`，第 k 小的下標 |
| `OrderStatisticBIT` | 1-based 離散化排名 | `sorted[i]`，第 k 小的原值 |

例如 `sorted = [10, 30, 50]`，各插入一次排名 1、2、3。查詢 `kth(2)` 時，前者回傳排名 2，後者回傳原值 30。

把值當成下標，`pre(x)` 就是小於等於 $x$ 的元素個數。例如 `[1,2,2,4,4,4,6,8]`，直接用值域 $[1,8]$。

| x | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 次數 | 1 | 2 | 0 | 3 | 0 | 1 | 0 | 1 |
| 前綴和 | 1 | 3 | 3 | 6 | 6 | 7 | 7 | 8 |
| tree | 1 | 3 | 0 | 6 | 0 | 1 | 0 | 8 |

當各值的次數非負時，前綴和單調不減。第 $k$ 小就是累積次數第一次達到 $k$ 的位置。

$$
\min\{x\mid pre(x)\ge k\}=1+\max\{x\mid pre(x)<k\}
$$

直接二分下標，每輪再查一次前綴和，總共 $O(\log^2 n)$。

```cpp
int l = 0, r = n + 1;
while (l + 1 < r) {
    int m = (l + r) / 2;
    (t.pre(m) < k ? l : r) = m;
}
return r;
```

### Binary Lifting {#bit-kth-jump}

可以直接在 BIT 上找最後一個前綴和小於 $k$ 的位置。每個步長只讀一個節點，總共 $O(\log n)$。

#### 初始化 hi_bit {#bit-hi-bit}

設 $V$ 為 BIT 最大有效下標，$b$ 為 $V$ 的最高位編號（從 0 開始）。起始步長 `hi_bit` 取這一位代表的值。

$$
2^b\le V<2^{b+1}
\quad\Rightarrow\quad b=\lfloor\log_2 V\rfloor,\qquad
\text{hi\_bit}=2^b
$$

`bit_width(V)` 是二進位的位數。最低位從第 0 位算起，所以最高位的編號是 `bit_width(V) - 1`。把 1 左移這麼多位，就得到 $2^b$。

```cpp
// V 為正的無號整數
int hi_bit = 1 << (bit_width(V) - 1);
```

| 值域 | BIT 下標 | V |
| --- | --- | --- |
| 原值從 1 開始 | `[1, mx]` | `mx` |
| 原值從 0 開始，下標加 1 | `[1, mx + 1]` | `mx + 1` |
| 離散化後的排名 | `[1, sorted.size()]` | `sorted.size()` |

例如離散化後有 7 種值，$7=(111)_2$ 共 3 位，故 `hi_bit = 1 << (3 - 1) = 4`。`cnt.size()` 包含第 0 格，若用 8 計算會多跳一輪。

建樹時假設 `n > 0`，離散化版本的 `sorted` 非空。

#### 為什麼可以直接使用 tree[nxt]？

程式中的 `b` 表示步長，從 `hi_bit` 開始，每輪減半。每輪開始時 `i` 是 `2*b` 的倍數。`nxt = i | b` 等同 `i + b`，且 `lowbit(nxt) = b`，所以 `tree[nxt]` 剛好是下一段 $[i+1,i+b]$ 的次數。

若 `nxt` 在範圍內且次數小於剩餘的 $k$，跳過整段並扣掉次數。**剛好等於 k 時也不能跳過**，第 k 小就在這段內。

#### kth 實作與範例

```cpp
int kth(T k) const {
    int i = 0;
    for (int b = hi_bit; b; b >>= 1) {
        int nxt = i | b;
        if (nxt < tree.size() && tree[nxt] < k) {
            k -= tree[nxt];
            i = nxt;
        }
    }
    return i + 1;
}
```

仍以上面的值域 BIT 找第 5 小。

| b | i | nxt | 嘗試區間 | 次數 | 剩餘 k | 跳過 |
| --- | --- | --- | --- | --- | --- | --- |
| 8 | 0 | 8 | [1,8] | 8 | 5 | 否 |
| 4 | 0 | 4 | [1,4] | 6 | 5 | 否 |
| 2 | 0 | 2 | [1,2] | 3 | 5 → 2 | 是 |
| 1 | 2 | 3 | [3,3] | 0 | 2 | 是 |

最後 `i = 3`，回傳 `i + 1 = 4`。

### 離散化與前 k 小的和

將所有可能出現的值排序去重得到 `sorted`。BIT 的第 `i` 格對應原值 `sorted[i - 1]`，沿同一條路徑更新次數 `cnt` 和數值總和 `sum`。

每次跳過整段，同時累加 `sum[nxt]`。判斷跳躍只看次數，原值可以是負數。

以集合 `[1,2,2,4,4,4,6,8]` 求前 5 小的和。離散化後 `sorted = [1,2,4,6,8]`。

![離散化後用步長 4、2、1 找第 5 小，只跳過原值 1 和 2](./bit-kth.svg)

| 步長 | 嘗試的 BIT 區間 | 區間次數 | 剩餘 k | 已累加的和 |
| --- | --- | --- | --- | --- |
| 4 | [1,4] | 7 | 5 | 0 |
| 2 | [1,2] | 3 | 2 | 5 |
| 1 | [3,3] | 3 | 2 | 5 |

結束時 `i = 2`，第 5 小是 `sorted[2] = 4`。三個 4 只取兩個，前 5 小的和為 $5+2\times 4=13$。

### C++ 模板 {#bit-kth-code}

設 $V$ 為不同原值的個數。離散化後，插入、刪除、查詢皆為 $O(\log V)$。

建樹前，先把所有可能插入的值排序、去重，存入 `sorted`。BIT 持有它的參考，使用期間請保留這個陣列，並維持內容不變。

??? example "C++20 / C++23 · OrderStatisticBIT 完整模板"

    ```cpp
    // 傳入已排序、去重的值域，初始集合為空。
    class OrderStatisticBIT {
        const vector<int>& sorted;
        const int hi_bit;
        vector<int> cnt;
        vector<long long> sum;

    public:
        explicit OrderStatisticBIT(const vector<int>& sorted)
            : sorted(sorted),
              hi_bit(1 << (bit_width(sorted.size()) - 1)), // bit_width 填 BIT 最大有效下標，離散化後就是不同值的個數
              cnt(sorted.size() + 1), sum(sorted.size() + 1) {}

        // i 為離散化後的排名（從 1 開始），插入用 +1，刪除用 -1。
        void update(int i, int delta) {
            int x = sorted[i - 1];
            for (; i < cnt.size(); i += i & -i) {
                cnt[i] += delta;
                sum[i] += 1LL * delta * x;
            }
        }

        // BIT 下標 i + 1 對應原值 sorted[i]，1 <= k <= 集合大小
        int kth(int k) const {
            int i = 0;
            for (int b = hi_bit; b; b >>= 1) {
                int nxt = i | b;
                if (nxt < cnt.size() && cnt[nxt] < k) {
                    k -= cnt[nxt];
                    i = nxt;
                }
            }
            return sorted[i];
        }

        // 前 k 小的和，0 <= k <= 集合大小
        long long pre_sum(int k) const {
            long long s = 0;
            int i = 0;
            for (int b = hi_bit; b; b >>= 1) {
                int nxt = i | b;
                if (nxt < cnt.size() && cnt[nxt] < k) {
                    k -= cnt[nxt];
                    s += sum[nxt];
                    i = nxt;
                }
            }
            return s + 1LL * sorted[i] * k;
        }
    };
    ```

```cpp
vector<int> sorted = nums;
ranges::sort(sorted);
sorted.erase(unique(sorted.begin(), sorted.end()), sorted.end());

vector<int> ranks;
for (int x : nums)
    ranks.push_back(ranges::lower_bound(sorted, x) - sorted.begin() + 1);

OrderStatisticBIT t(sorted);
for (int i : ranks) t.update(i, 1);
int median = t.kth((nums.size() + 1) / 2); // 非空集合的下中位數
t.update(ranks[0], -1);
```

應用見 [找中位數與絕對差總和](../conclusion/conclusion.md#_3)。


### 常見操作

設集合非空、大小為 $n$、總和為 $S$。`pre_sum(0) = 0`，其餘名次從 1 開始。

| 操作 | 做法 |
| --- | --- |
| 第 k 小 | `kth(k)` |
| 第 k 大 | `kth(n - k + 1)` |
| 前 k 小的和 | `pre_sum(k)` |
| 前 k 大的和 | `S - pre_sum(n - k)` |
| 第 l 到 r 小的和 | `pre_sum(r) - pre_sum(l - 1)` |
| 下中位數 | `kth((n + 1) / 2)` |
| 上中位數 | `kth(n / 2 + 1)` |

## 7. 常見應用

### 逆序對

由左往右遍歷，第 `i` 個位置之前有 `i` 個元素。扣掉小於等於目前值的個數，剩下的就是以 `i` 結尾的逆序對數。

```cpp
FenwickTree<int> t(V); // V 為離散化後不同值的個數
long long ans = 0;
for (int i = 0; i < n; ++i) {
    int x = ranks[i]; // 1-based，相等的值用相同排名
    ans += i - t.pre(x);
    t.update(x, 1);
}
```

### 值域統計

已插入 $m$ 個元素，以下的 $x,l,r$ 都是 1-based 值域下標。

| 條件 | 個數 |
| --- | --- |
| $<x$ | `t.pre(x - 1)` |
| $\le x$ | `t.pre(x)` |
| $>x$ | `m - t.pre(x)` |
| $\ge x$ | `m - t.pre(x - 1)` |
| $=x$ | `t.query(x, x)` |
| $[l,r]$ | `t.query(l, r)` |
