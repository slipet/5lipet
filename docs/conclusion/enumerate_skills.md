# Enumerate Skills

這裡放一些枚舉技巧

### BIT

#### 子集枚舉

```cpp
for(int sub = s; sub; sub = (sub - 1 & s)) {
		....
} 
//including 0
sub = s;
do {
	sub = (sub - 1 & s);
} while(sub != s);
```

#### low bit

```cpp
low bit = x & -x 
```

* 移除 low bit

```cpp
s = s & (s - 1)
s -= (s & -s)
```

#### including
```cpp
a & b = a //0101 & 1101 = 0101
a | b = b //0101 | 1101 = 1101
```

#### Gosper's Hack

枚舉大小為k的子集

```cpp
void GospersHack(int k, int n)
{
    int cur = (1 << k) - 1;
    int limit = (1 << n);
    while (cur < limit)
    {
        // do something
        int lb = cur & -cur;
        int r = cur + lb;
        cur = ((r ^ cur) >> __builtin_ctz(lb) + 2) | r;
        // 或：cur = (((r ^ cur) >> 2) / lb) | r;
    }
}
//  x     = 0101110
// -x     = 1010010
// lb     = 0000010
//  x     = 0101110
// x + lb = 0110000 -> left
// left^x = 0011110 >> (1 + 2 = 3)
//        = 0000011
//      r = 0110000  

//  x     = [01]110
// -x     = 10010
// lb     = 00010
// x + lb = [10]000
// left ^ x = 11110 >> (ctz(lb) >> 2)
```

### 枚舉對角線

**對角線**

對於每條對角線上的網格 $(r,c)$ 其 $r - c$ 為一定值。

設 k = r - c + n，則可以知道右上角的對角線為 $k = 0 - (n - 1) + n = 1$，而左下角的對角線為 $k = m - 1 - 0 + n = m + n - 1$

透過枚舉 $k = 1, 2, ... + m + n - 1$ 可以枚舉每條對角線。

因此可以知道透過 $r \in [0, m - 1]$ 的極值得到 $c$ 的上下限:

\[
\begin{array}{ll}
    k = 1, 2, ... + m + n - 1\\
    \min_c = max(n - k, 0) \\
    \max_c = min(m + n - 1 - k, n - 1) \\
    r = k + c - n
\end{array}
\]

```cpp
// k = r - c + n
for(int k = 1; k < m + n; ++k) {
    int mnc = max(n - k, 0);
    int mxc = min(m + n - 1 - k, n - 1);
    for(int c = mnc; c <= mxc; ++c) {
        int r = k + c - n;
    }
}
```

**反對角線**

同上設 $k = r + c + 1, k = 1, 2, ...., m + n - 1$

透過 $r \in [0, m - 1]$ 的極值得到 $c$ 的上下限:

\[
\begin{array}{ll}
    k = 1, 2, ... + m + n - 1\\
    \min_c = max(k - m, 0) \\
    \max_c = min(k - 1, n - 1) \\
    r = k - c - 1
\end{array}
\]

```cpp
// k = r + c + 1
for(int k = 1; k < m + n; ++k) {
    int mnc = max(k - m, 0);
    int mxc = min(k - 1, n - 1);
    for(int c = mnc; c <= mxc; ++c) {
        int r = k - c - 1;
    }
}
```

### 求移動絕對值貢獻

給定一個長為 n 的序列 $A = a_1, a_2, ..., a_n$，求 $1 \le j \le n$ 的最大貢獻，貢獻的計算方式為:

$$ G = max_{j = 1}^{n}(gain_j) = max_{j = 1}^{n}max_{i = 1}^{n}(a_i + |j - i|)$$

暴力計算需要 $O(n^2)$，因此先將絕對值消掉想辦法找規律，並專注在某個位置 $j$ 上:

\[
\begin{array}{ll}
    gain_j = max_{i = 1}^{n}{(a_i - (j - i))}, \text{ for } i \le j\\
    gain_j = max_{i = 1}^{n}{(a_i - (i - j))}, \text{ for } i > j
\end{array}
\]

把與 $i$ 的無關項 $j$ 提出來:

\[
\begin{array}{ll}
    gain_j = - j + max_{i = 1}^{n}{(a_i + i)}, \text{ for } i \le j\\
    gain_j = j+ max_{i = 1}^{n}{(a_i - i)}, \text{ for } i > j
\end{array}
\]

可以發現此時 $max$ 內的項只會與 $i$ 有關，接著透過前後綴分解可以得到最大值進行計算，將複雜度降到 $O(n)$

* [leetcode 1937. 扣分后的最大得分](https://leetcode.cn/problems/maximum-number-of-points-with-cost/description/)

### 把某些元素分到兩個集合

1. 枚舉其中一個集合的元素 $k = 0, 1, 2, .. , n$ ，則另一個集合則是 $n - k = n, n - 1, ... , 1, 0$。
    
    接著再利用 k 去計算符合題目限制的要求。


### 原地去重：保留左端點或右端點 {#_5}

將 **連續相同的值** 視為一段，保留左端點就取每段第一筆，保留右端點就取每段最後一筆。

以 [Logtrick](../greedy/logtrick.md#and-gcd) 為例，固定子陣列右端點 `i`，按左端點 `l` 遞增排列。同一個值對應的左端點範圍為 `[L, R]`。

| 保留端點 | 狀態不同 | 狀態相同 | `ranges::unique` |
| --- | --- | --- | --- |
| 左端點 L | 新增 | 忽略，保留第一筆 | 正向 |
| 右端點 R | 新增 | 覆蓋，保留最後一筆 | 反向 |

**手寫迴圈**

`or_left` 存的是 `{OR 值, l}`。先保留第一筆，從 `m = 1` 開始。比較 `j` 和 `j - 1` 判斷是否換段，`m` 指向下一個寫入位置。

```cpp
// 保留左端點 L
int m = 1;
for (int j = 1; j < or_left.size(); ++j) {
    if (or_left[j].first != or_left[j - 1].first) {
        or_left[m++] = or_left[j];
    }
}
or_left.resize(m);
```

```cpp
// 保留右端點 R
int m = 1;
for (int j = 1; j < or_left.size(); ++j) {
    if (or_left[j].first != or_left[j - 1].first) {
        or_left[m++] = or_left[j];
    } else {
        or_left[m - 1] = or_left[j];
    }
}
or_left.resize(m);
```

**C++20 / C++23 · `ranges::unique`**

```cpp
struct Node {
    pair<int, int> val; // AND, GCD
    int l;
};
vector<Node> data;
```

`ranges::unique` 保留遍歷時遇到的第一筆。用 `&Node::val` 指定比較欄位，反向遍歷就會先遇到右端點。

```cpp
// 保留左端點 L
auto tail = ranges::unique(data, {}, &Node::val);
data.erase(tail.begin(), data.end());
```

```cpp
// 保留右端點 R
auto tail = ranges::unique(data | views::reverse, {}, &Node::val);
data.erase(data.begin(), tail.begin().base());
```

反向去重後，保留的資料集中在原陣列尾端。用 `.base()` 轉回正向迭代器，刪除前面多餘的部分。

### Abel 求和

\[
\begin{array}{ll}
    \sum_{i = m}^{n}a_ib_i &=a_nS_n - \sum_{i = m}^{n-1}(a_{i + 1} - a_i)S_i\\
    S_i &= \sum_{k = m}^{i} b_k
\end{array}
\]


* 幾何上的理解，用面積的方式去理解

```
b_i             w = a_i
■■■         ■■■ ×10
■■      =>  ■■ × 9
■■■■■       ■■■■■×7
■           ■ ×5
```

總面積就是 $$\sum a_ib_i$$

不要一根一根 $b_i$ 看 => 改成看**前綴 ($S_i = \sum{b_i}$)** => 每次**權重變化**多少，就把**整塊前綴和乘積變化量**一起扣掉:

$$(a_{i+1} - a_i) \times S_i$$


適合題目的性質:

1. 計算 $\sum a_ib_i$
2. 固定終點
3. 已知前綴和

* [3500. 将数组分割为子数组的最小代价](https://leetcode.cn/problems/minimum-cost-to-divide-array-into-subarrays/description/?envType=problem-list-v2&envId=n91HJ7EL)

    改寫式子:
    1. $(nums[1] + ... + nums[r]) * (cost[l] + ... + cost[r])$
    2. $k * i * (cost[l] + ... + cost[r])$

    第一個式子是劃分型 DP ，第二個式子因為有 i 導致不好計算。

    抽象化的表示:

    ```
    k 1      2       3      4
    i 1 || 2 3 || 4 5 6 || 7 8
      - || - - || - - - || - -
        || - - || - - - || - -
        ||     || - - - || - -
        ||     ||       || - -
    ```

    由於每次 i 的變化量只有 1 也就是 $a_{i + 1} - a_i = 1$，因此上面的求和公式可以寫成

    $$k * S_n - \sum S_i$$

    相當於在求累加後綴和。


### 乘積非常大時的處理

* 如果乘積有上限 limit ，那就把超過上限時設為 limit + 1 處理，因為我們不關心超過上限時的值

  * [3509. 最大化交错和为 K 的子序列乘积](https://leetcode.cn/problems/maximum-product-of-subsequences-with-an-alternating-sum-equal-to-k/description/)
  * [3470. 全排列 IV](https://leetcode.cn/problems/permutations-iv/description/)

### 四邊形不等式優化

公式化解題

$nums$ 和 $cost$ 均非負 $\rightarrow$ 所以決策點一定單調不降 $\rightarrow$ 這個式子滿足四邊形不等式 $\rightarrow$ 直接上決策單調性 dp