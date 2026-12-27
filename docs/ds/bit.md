# Fenwick Tree/Binary Indexed Tree


區間拆分是將 $[1, n]$ 中的下標 $i$ 做二進制分解，使用不同的關鍵區間維護前綴資訊，ex: $13 \rightarrow 1101 \rightarrow 8 + 4 + 1$，下標 $i$ 表示維護每個關鍵區間的區間和/最大/最小值

* tree[x] 管的是長度 **lowbit(x)** 的區間，右端點是 x。

* 取 lowbit = $i \& -i$
```
i = 10010
-i = (~i) + 1 = 01101 + 1 = 01110
i & -i = 00010
```

* query
要往後加lowbit直到超過陣列大小: $i += (i \& -i)$
	
* update
要往前更新 = 減去lowbit: $i -= (i \& -i)$
    * i &= (i - 1)，相當於 i = 10010，i - 1 = 10001，i &= (i - 1) = 10000

```cpp
// 模板来源 https://leetcode.cn/circle/discuss/mOr1u6/
// 根据题目用 FenwickTree<int> t(n) 或者 FenwickTree<long long> t(n) 初始化

#define bit_idx(i) (i + 1)

template<typename T>
class FenwickTree {
    vector<T> tree;
    const int high_bit;
    int n;
public:
    // input range [0, n - 1]，size = n
    // 如果要開值域為 mx 的 BIT，宣告 FenwickTree<> t(bit_idx(mx))
    // 使用下标 1 到 n
    FenwickTree(int n) : 
        n(n), 
        tree(n + 1), 
        high_bit(1 << (bit_width(1u * n) - 1)) {}
    
    // a[i] 增加 val
    // 1 <= i <= n
    // 时间复杂度 O(log n)
    void update(int i, T val) {
        for (; i < tree.size(); i += i & -i) {
            tree[i] += val;
        }
    }

    // 求前缀和 a[1] + ... + a[i]
    // 1 <= i <= n
    // 时间复杂度 O(log n)
    T pre(int i) const {
        T res = 0;
        for (; i > 0; i -= (i & -i)) {
            res += tree[i];
        }
        return res;
    }
    // 求區間
    // 0 <= l <= r <= n - 1
    // 时间复杂度 O(log n)
    //usage: [l, r] -> query(l, r)
    T query(int l, int r) const {
        if (r < l) {
            return 0;
        }
        return pre(r) - pre(l - 1);
    }
    // 返回第 k 小的数（k 从 1 开始）
    // 二分前綴和小於 k 的位置，回傳 i + 1
    // 找不到第 k 小，回傳 n + 1
    int kth(int k) const {
        int i = 0;
        for (int b = high_bit; b > 0; b >>= 1) {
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

## 樹狀陣列上二分求第 k 小與前 k 小的和 {#bit-kth}

將所有可能出現的值排序去重得到 `xs`。BIT 的第 `i` 格對應原值 `xs[i - 1]`，沿同一條路徑更新次數 `cnt` 和數值總和 `sum`。

第 $k$ 小是累積次數第一次達到 $k$ 的值。各值的出現次數非負，故可以對次數前綴和二分。即使原值有負數也適用。

### 為什麼可以直接跳過一段？ {#bit-kth-jump}

從不超過值域大小的最大 2 的冪開始，每輪將步長 `b` 減半。此時 `i` 是 `2*b` 的倍數，所以 `nxt = i + b` 的 lowbit 恰好是 `b`，`cnt[nxt]` 剛好涵蓋下一段 `[i+1, nxt]`。

* 若 `cnt[nxt] < k`，整段都在目標之前。扣掉這段的次數，累加 `sum[nxt]`，再令 `i = nxt`。
* 若次數足夠，縮小步長繼續找。**等於 k 時也不能跳過**，第 k 小就在這段內。

以集合 `[1,2,2,4,4,4,6,8]` 求前 5 小的和。離散化後 `xs = [1,2,4,6,8]`。

| 步長 | 嘗試的 BIT 區間 | 區間次數 | 剩餘 k | 已累加的和 |
| --- | --- | --- | --- | --- |
| 4 | [1,4] | 7 | 5 | 0 |
| 2 | [1,2] | 3 | 2 | 5 |
| 1 | [3,3] | 3 | 2 | 5 |

結束時 `i = 2`，第 5 小是 `xs[2] = 4`。三個 4 只取兩個，前 5 小的和為 $5+2\times 4=13$。

### C++ 模板 {#bit-kth-code}

設 $V$ 為不同原值的個數。離散化後，插入、刪除、查詢皆為 $O(\log V)$。

```cpp
// C++20。初始化時傳入所有可能出現的值，初始集合為空。
class OrderStatisticBIT {
    vector<int> xs, cnt;
    vector<long long> sum;

    // 回傳第 k 小的原值、前 k 小的和。要求 1 <= k <= 集合大小。
    pair<int, long long> select_k(int k) const {
        int i = 0;
        long long s = 0;
        for (int b = bit_floor((unsigned)xs.size()); b; b >>= 1) {
            int nxt = i + b;
            if (nxt < (int)cnt.size() && cnt[nxt] < k) {
                k -= cnt[nxt];
                s += sum[nxt];
                i = nxt;
            }
        }
        // BIT 的第 i+1 格對應 xs[i]，還需取 k 個相同的值。
        return {xs[i], s + 1LL * xs[i] * k};
    }

public:
    explicit OrderStatisticBIT(vector<int> values) : xs(move(values)) {
        sort(xs.begin(), xs.end());
        xs.erase(unique(xs.begin(), xs.end()), xs.end());
        cnt.resize(xs.size() + 1);
        sum.resize(xs.size() + 1);
    }

    // x 為原值。插入用 +1，刪除用 -1，刪除後次數不可為負。
    void update(int x, int delta) {
        int i = lower_bound(xs.begin(), xs.end(), x) - xs.begin() + 1;
        for (; i < (int)cnt.size(); i += i & -i) {
            cnt[i] += delta;
            sum[i] += 1LL * delta * x;
        }
    }

    int kth(int k) const { return select_k(k).first; }
    long long pre_sum(int k) const {
        return k == 0 ? 0 : select_k(k).second;
    }
};
```

```cpp
OrderStatisticBIT t(nums);
for (int x : nums) t.update(x, 1);
int median = t.kth((nums.size() + 1) / 2); // 非空集合的下中位數
t.update(nums[0], -1);
```

應用見 [找中位數與絕對差總和](../conclusion/conclusion.md#_3)。
