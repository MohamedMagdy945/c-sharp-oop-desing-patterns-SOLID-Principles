# Memoization & Tabulation

There are two ways to implement any Dynamic Programming solution:

1. **Memoization (Top-Down)** — write the natural recursion + cache answers in a `memo` table.
2. **Tabulation (Bottom-Up)** — fill a `dp` array iteratively from the base cases up to the target.

Both compute the exact same subproblems and usually share the same **`O(...)` time complexity** — they just walk the dependency graph in opposite directions!

---

## Side-by-Side: Fibonacci (`n`)

### 1. Naive Recursion (`O(2ⁿ)` — Too Slow)

```cpp
long long FibNaive(int n)
{
    if (n <= 1) return n;
    return FibNaive(n - 1) + FibNaive(n - 2);
}
```

### 2. Memoization — Top-Down (`O(n)` time, `O(n)` space)

```cpp
#include <vector>
using namespace std;

long long FibMemoHelper(int n, vector<long long>& memo)
{
    if (n <= 1) return n;                     // Base case
    if (memo[n] != -1) return memo[n];        // Cache hit! Return immediately

    memo[n] = FibMemoHelper(n - 1, memo)
            + FibMemoHelper(n - 2, memo);
    return memo[n];
}

long long FibMemo(int n)
{
    vector<long long> memo(n + 1, -1);        // -1 = "not computed yet"
    return FibMemoHelper(n, memo);
}
```

### 3. Tabulation — Bottom-Up (`O(n)` time, `O(n)` space)

```cpp
#include <vector>
using namespace std;

long long FibTab(int n)
{
    if (n <= 1) return n;

    vector<long long> dp(n + 1, 0);
    dp[0] = 0;
    dp[1] = 1;

    for (int i = 2; i <= n; i++)
    {
        dp[i] = dp[i - 1] + dp[i - 2];
    }

    return dp[n];
}
```

### 4. Space-Optimized Tabulation (`O(n)` time, **`O(1)`** space!)

Notice `dp[i]` only reads the **last two** values — we don't need the whole array!

```cpp
long long FibOptimal(int n)
{
    if (n <= 1) return n;

    long long prev2 = 0;
    long long prev1 = 1;

    for (int i = 2; i <= n; i++)
    {
        long long curr = prev1 + prev2;
        prev2 = prev1;
        prev1 = curr;
    }

    return prev1;
}
```

---

## Memoization vs Tabulation Comparison

| Feature | Memoization (Top-Down) | Tabulation (Bottom-Up) |
|---|---|---|
| Direction | Target → base cases (recursive) | Base cases → target (iterative) |
| Ease of writing | **Very natural** from recurrence | Must choose correct loop order |
| Only computes reachable states? | **Yes** (skips unused states) | Computes every state in table |
| Stack overflow risk? | **Yes** (deep recursion `n ≥ 10⁵`) | **No** (pure loops!) |
| Constant factor / cache speed | Slightly slower (call overhead) | **Faster** (tight loop, contiguous) |
| Easy to space-optimize (`O(n)` → `O(1)`)? | Hard | **Easy!** (rolling variables / 1D row) |

---

## Converting Memoization → Tabulation (Recipe)

1. Turn `memo[i][j]` into a table `dp[i][j]`.
2. Fill the base cases from the recursion's `if (...) return ...;` checks.
3. Reverse the recursion into `for` loops so every dependency (`dp[i-1]`, `dp[i][j-1]`, etc.) is already computed before you read it.
4. Copy the transition formula inside the loops.
5. Check whether the current row only reads the previous row — if so, compress memory from `O(n · m)` down to **`O(m)`**!

---

## Common Pitfalls

1. **Wrong sentinel value in `memo`!**
   If `-1` can be a **valid** computed answer (e.g., negative scores), don't initialize `memo` to `-1` — use a separate `visited` bool table or a value outside the possible range (e.g., `LLONG_MIN`).
2. **Pass `memo` by reference (`&`)!**
   Passing `vector<long long> memo` by value copies the entire table and destroys the cache!
3. **Wrong loop iteration order in Tabulation** — e.g., in 0/1 Knapsack compressed to 1D, looping capacity **forward** accidentally lets you reuse the same item multiple times (turns it into Unbounded Knapsack!); you must loop **backward**!
4. **Stack overflow with top-down DP** on large `n` (`10⁵+`) — switch to bottom-up!

---

## Key Takeaways

```text
• Memoization (top-down) = recursion + cache. Fast to write; skips unreachable
  states; watch out for recursion depth and sentinel values.

• Tabulation (bottom-up) = iterative loops from base cases up. No stack overflow,
  faster constant factor, and easy to optimize space!

• Always pass your memo table by reference (&).

• When a state only depends on the previous 1–2 rows/values, compress the table
  using rolling variables or a single 1D array.
```

---

# Next Topic

➡️ **Common DP Problems** (`3- Common DP Problems.md`)
