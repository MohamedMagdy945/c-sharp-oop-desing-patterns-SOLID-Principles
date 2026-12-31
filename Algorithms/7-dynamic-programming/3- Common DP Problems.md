# Common DP Problems

Here are **6 classic Dynamic Programming patterns** that show up over and over in interviews and contests. Learn the **state + transition** of each one, and dozens of harder variations immediately click!

---

## 1. House Robber (1D Take / Skip DP)

You cannot rob two **adjacent** houses. Find the maximum money you can rob.

- **State:** `dp[i]` = max money from houses `0..i`.
- **Transition:** either **skip** house `i` (`dp[i - 1]`) or **rob** it (`nums[i] + dp[i - 2]`).
  `dp[i] = max(dp[i - 1], nums[i] + dp[i - 2])`

```cpp
#include <algorithm>
#include <vector>
using namespace std;

int HouseRobber(const vector<int>& nums)
{
    int prev2 = 0;   // dp[i - 2]
    int prev1 = 0;   // dp[i - 1]

    for (int money : nums)
    {
        int curr = max(prev1, money + prev2);
        prev2 = prev1;
        prev1 = curr;
    }

    return prev1;
}
```

- **Time:** `O(n)` | **Space:** **`O(1)`**

---

## 2. Coin Change (Minimum Coins — Unbounded Knapsack)

Given coin denominations `coins` (unlimited supply of each) and target `amount`, return the **fewest coins** needed to make `amount` (or `-1` if impossible).

- **State:** `dp[a]` = minimum coins needed to form sum `a`.
- **Base case:** `dp[0] = 0`; all others start at `INF = amount + 1` (impossible upper bound).
- **Transition:** `dp[a] = min(dp[a], dp[a - coin] + 1)`

```cpp
#include <algorithm>
#include <vector>
using namespace std;

int CoinChange(const vector<int>& coins, int amount)
{
    const int INF = amount + 1;   // Safe sentinel (avoids INT_MAX + 1 overflow!)
    vector<int> dp(amount + 1, INF);
    dp[0] = 0;

    for (int a = 1; a <= amount; a++)
    {
        for (int coin : coins)
        {
            if (coin <= a)
            {
                dp[a] = min(dp[a], dp[a - coin] + 1);
            }
        }
    }

    return (dp[amount] == INF) ? -1 : dp[amount];
}
```

- **Time:** `O(amount · coins.size())` | **Space:** `O(amount)`

---

## 3. 0/1 Knapsack (Each Item Used At Most Once!)

Given `n` items with weights `wt[i]` and values `val[i]`, maximize total value with total weight **`≤ W`**.

- **1D Space-Optimized State:** `dp[w]` = max value using capacity `w`.
- **Critical loop direction:** Iterate `w` **BACKWARD (`W` down to `wt[i]`)** so each item is considered **at most once**!

```cpp
#include <algorithm>
#include <vector>
using namespace std;

int Knapsack01(int W, const vector<int>& wt, const vector<int>& val)
{
    vector<int> dp(W + 1, 0);

    for (size_t i = 0; i < wt.size(); i++)
    {
        for (int w = W; w >= wt[i]; w--)   // BACKWARD = each item used at most once!
        {
            dp[w] = max(dp[w], val[i] + dp[w - wt[i]]);
        }
    }

    return dp[W];
}
```

- **Time:** `O(n · W)` | **Space:** **`O(W)`**
- *(Note: looping `w` **forward** turns this into **Unbounded Knapsack**, where items can be reused infinitely!)*

---

## 4. Unique Paths / Grid DP (2D)

Count ways to move from `(0, 0)` to `(rows - 1, cols - 1)` moving only **right** or **down**.

- **State:** `dp[r][c]` = number of ways to reach cell `(r, c)`.
- **Transition:** `dp[r][c] = dp[r - 1][c] + dp[r][c - 1]`

```cpp
#include <vector>
using namespace std;

long long UniquePaths(int rows, int cols)
{
    vector<long long> dp(cols, 1);   // Row 0 is all 1s

    for (int r = 1; r < rows; r++)
    {
        for (int c = 1; c < cols; c++)
        {
            dp[c] += dp[c - 1];      // dp[c] was top; dp[c - 1] is left!
        }
    }

    return dp[cols - 1];
}
```

- **Time:** `O(rows · cols)` | **Space:** **`O(cols)`**

---

## 5. Longest Common Subsequence (LCS — Classic 2-String DP)

Given strings `a` and `b`, find the length of the longest subsequence appearing in both (order preserved, not necessarily contiguous).

- **State:** `dp[i][j]` = LCS length of prefixes `a[0..i-1]` and `b[0..j-1]`.
- **Transition:**
  - If `a[i - 1] == b[j - 1]`: `dp[i][j] = 1 + dp[i - 1][j - 1]`
  - Else: `dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])`

```cpp
#include <algorithm>
#include <string>
#include <vector>
using namespace std;

int LongestCommonSubsequence(const string& a, const string& b)
{
    int n = static_cast<int>(a.size());
    int m = static_cast<int>(b.size());
    vector<vector<int>> dp(n + 1, vector<int>(m + 1, 0));

    for (int i = 1; i <= n; i++)
    {
        for (int j = 1; j <= m; j++)
        {
            if (a[i - 1] == b[j - 1])
            {
                dp[i][j] = 1 + dp[i - 1][j - 1];
            }
            else
            {
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1]);
            }
        }
    }

    return dp[n][m];
}
```

- **Time:** `O(n · m)` | **Space:** `O(n · m)` (compressible to `O(min(n, m))`)

---

## 6. Longest Increasing Subsequence (LIS)

Find the length of the longest **strictly increasing** subsequence in `nums`.

### DP Version (`O(n²)`)

`dp[i]` = length of longest increasing subsequence **ending at index `i`**:
```cpp
dp[i] = max over all j < i where nums[j] < nums[i] of (dp[j] + 1)
```

### Optimal Patience-Sorting Version (`O(n log n)`!)

Maintain `tails[len - 1]` = **smallest possible tail value** of an increasing subsequence of length `len`:

```cpp
#include <algorithm>
#include <vector>
using namespace std;

int LengthOfLIS(const vector<int>& nums)
{
    vector<int> tails;

    for (int x : nums)
    {
        auto it = lower_bound(tails.begin(), tails.end(), x);   // Strictly increasing!
        if (it == tails.end()) tails.push_back(x);
        else                   *it = x;
    }

    return static_cast<int>(tails.size());
}
```

- **Time:** **`O(n log n)`** | **Space:** `O(n)`
- *(Note: `tails` itself is **NOT** necessarily the actual subsequence — only its **length** is guaranteed exact! For non-decreasing LIS, use `upper_bound` instead.)*

---

## DP Pattern Cheat Sheet

| Problem | Pattern | Time | Space |
|---|---|---|---|
| House Robber | 1D Take / Skip | `O(n)` | `O(1)` |
| Coin Change | Unbounded Knapsack | `O(n · amount)` | `O(amount)` |
| 0/1 Knapsack | Backward 1D Knapsack | `O(n · W)` | `O(W)` |
| Unique Paths | 2D Grid DP | `O(r · c)` | `O(c)` |
| LCS / Edit Distance | 2-String `dp[i][j]` | `O(n · m)` | `O(n · m)` |
| LIS | `tails` + `lower_bound` | `O(n log n)` | `O(n)` |

---

## Key Takeaways

```text
• Most DP problems are slight variations of 6 patterns: Take/Skip, Unbounded
  Knapsack, 0/1 Knapsack, Grid DP, 2-String DP (LCS), and LIS.

• 0/1 Knapsack compressed to 1D MUST iterate capacity BACKWARD;
  Unbounded Knapsack iterates FORWARD.

• Use safe sentinels like amount + 1 (not INT_MAX) to avoid overflow on + 1.

• For LCS/Edit Distance, size (n+1) x (m+1) eliminates all i==0/j==0 edge cases.

• Practice recognizing the pattern first — then state, transition, and base case!
```

---

# Next Section

➡️ **Practice** (`8-practice/1- Easy Problems.md`)
