# Fenwick Tree｜模板

[原理與應用](../bit.md) · [下標轉換](../bit.md#bit-index) · [hi_bit 初始化](../bit.md#bit-hi-bit)

C++20 / C++23 共用。使用 `using namespace std;`、`using ll = long long;`。下標從 1 開始，區間為閉區間 `[l, r]`。

| 操作 | 初始化 | 模板 |
| --- | --- | --- |
| 單點加、區間和 | `FenwickTree<ll> t(n);` | [基本 BIT](#bit-basic) |
| 區間加、單點值 | `DiffFenwickTree<ll> t(n + 1);` | [差分 BIT](#bit-diff) |
| 區間加、區間和 | `RangeFenwickTree<ll> t(n + 1);` | [區間 BIT](#bit-range) |
| 第 k 小的下標 | `FenwickTree<int> t(V);` | [頻率 BIT](#bit-basic) |
| 第 k 小的原值、前 k 小的和 | `OrderStatisticBIT t(sorted);` | [離散化 BIT](#bit-kth-code) |

`n` 是陣列長度。差分多開一格存放 `r + 1`。值域 BIT 的 `V` 是最大有效下標，原值為 `[0, mx]` 時取 `mx + 1`。

## FenwickTree {#bit-basic}

`update(i, val)` 單點加，`pre(i)` 查前綴和，`query(l, r)` 查區間和。以非負頻率建樹時，`kth(k)` 回傳 1-based 下標。建樹長度須大於 0，更新下標不可為 0。

[原理與範例](../bit.md#bit-basic) · [樹狀陣列上二分](../bit.md#bit-kth) · [原模板來源](https://leetcode.cn/circle/discuss/mOr1u6/)

```cpp
// ref. https://slipet.github.io/5lipet/ds/bit_template/#bit-basic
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

## DiffFenwickTree {#bit-diff}

`update(l, r, val)` 區間加，`query(i)` 查差分前綴和。若要直接查原值，先用 `add(i, a[i] - a[i - 1])` 存入初始差分。

[原理與範例](../bit.md#bit-diff)

```cpp
// ref. https://slipet.github.io/5lipet/ds/bit_template/#bit-diff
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

## RangeFenwickTree {#bit-range}

`update(l, r, val)` 區間加，`query(l, r)` 查區間和。加權項 `i * val` 建議使用 `long long`。

[原理與範例](../bit.md#bit-range)

```cpp
// ref. https://slipet.github.io/5lipet/ds/bit_template/#bit-range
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

## OrderStatisticBIT {#bit-kth-code}

`sorted` 是排序去重後的非空值域，使用期間須保持有效且不變。`update(i, ±1)` 傳入 1-based 排名，`kth(k)` 回傳原值，`pre_sum(k)` 回傳前 k 小的和。

[原理與範例](../bit.md#bit-kth-code)

```cpp
// ref. https://slipet.github.io/5lipet/ds/bit_template/#bit-kth-code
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
