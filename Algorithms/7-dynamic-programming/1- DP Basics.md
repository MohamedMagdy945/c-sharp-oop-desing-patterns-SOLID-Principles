# Dynamic Programming (DP) Basics

**Dynamic Programming** solves complex problems by breaking them into smaller subproblems, **solving each subproblem once**, and **saving its answer** so you never waste time recomputing it.

> **Simple mental formula:**
> **DP = Smart Recursion + Caching** (or building a table bottom-up from the base cases!)

---

## When Does a Problem Use DP?

A problem is a strong DP candidate when it has **both** of these properties:

### 1. Overlapping Subproblems

The naive recursion solves the **exact same subproblem** over and over again.

```text
Naive Fibonacci(5) call tree:
                 fib(5)
               /        \
           fib(4)      fib(3)   <-- fib(3) computed TWICE!
          /     \      /    \
      fib(3)  fib(2) fib(2) fib(1)  <-- fib(2) computed 3 TIMES!
```

Without caching, `fib(n)` takes **`O(2ⁿ)`**. With DP, each `fib(k)` is computed **once** → **`O(n)`**!

### 2. Optimal Substructure

The optimal answer for a larger state can be built directly from the optimal answers to smaller states:

```text
shortestPath(A → C) via B = shortestPath(A → B) + shortestPath(B → C)
dp[n] = dp[n - 1] + dp[n - 2]    (Climbing Stairs)
```

---

## How to Spot DP in Problem Statements

Watch for these clues:
- *"Find the **minimum** / **maximum** cost, value, or length..."*
- *"Count the **number of ways** to..."*
- *"Is it **possible** to reach/partition...?"*
- Making a sequence of **choices** (take/skip, step 1/step 2, pick coin `c`) where **greedy fails** (counterexample exists!).
- Constraints like `n ≤ 1000`, `n · W ≤ 10⁶`, or `n ≤ 10⁵` with a small state per index.

---

## The 4-Step Framework for Designing Any DP

Follow this exact checklist on every DP problem:

1. **Define the State (`dp[i]` or `dp[i][j]`):**
   Write one crystal-clear sentence!
   *Example (Climbing Stairs):* `dp[i]` = number of distinct ways to reach step `i`.
2. **Write the Transition (Recurrence Relation):**
   How do you compute `dp[state]` from smaller/earlier states?
   *Example:* to land on step `i`, you came from `i - 1` (1 step) or `i - 2` (2 steps) →
   `dp[i] = dp[i - 1] + dp[i - 2]`
3. **Define the Base Cases:**
   What are the smallest trivial states?
   *Example:* `dp[0] = 1`, `dp[1] = 1`.
4. **Determine the Final Answer & Compute Order:**
   Where is the answer? `dp[n]`.
   And **what is the complexity?**
   **`Time = (number of states) × (work per state)`**

---

## First Example: Climbing Stairs

You can climb `1` or `2` steps at a time. How many distinct ways to reach the top (`n` steps)?

```cpp
#include <vector>
using namespace std;

int ClimbStairs(int n)
{
    if (n <= 1) return 1;

    vector<int> dp(n + 1, 0);
    dp[0] = 1;   // 1 way to stay at ground
    dp[1] = 1;   // 1 way to reach step 1

    for (int i = 2; i <= n; i++)
    {
        dp[i] = dp[i - 1] + dp[i - 2];
    }

    return dp[n];
}
```

- **States:** `n + 1` → **`O(n)`** time, **`O(n)`** space (and easily **`O(1)`** space with two rolling variables!).

---

## Common DP Families (Roadmap)

| DP Pattern | Typical State | Classic Examples |
|---|---|---|
| **1D Linear DP** | `dp[i]` | Climbing Stairs, House Robber, Coin Change |
| **2D Grid DP** | `dp[r][c]` | Unique Paths, Min Path Sum |
| **Knapsack / Subset DP** | `dp[i][w]` | 0/1 Knapsack, Partition Equal Subset Sum |
| **String / Sequence DP** | `dp[i][j]` | LCS, Edit Distance, LIS |
| **Interval / Tree / Bitmask DP** | `dp[l][r]`, `dp[u]`, `dp[mask]` | Matrix Chain, Tree Diameter/Rob, TSP |

---

## Common Pitfalls

- **Jumping to code before defining `dp[state]` in plain English.** If you can't state what `dp[i]` means, the transition will be guesswork!
- **Wrong or missing base cases** (e.g., `dp[0] = 0` when counting ways where empty choice = `1` way).
- **Forgetting `long long` or `% MOD`** (e.g., `1e9 + 7`) when counting ways!
- **Trying DP when Greedy or Sliding Window works much faster** (check first!).

---

## Key Takeaways

```text
• DP applies when a problem has overlapping subproblems + optimal substructure.

• Always follow 4 steps:
  1. State definition  2. Transition  3. Base cases  4. Answer & order

• Time complexity ≈ (# of states) × (transition cost per state).

• Remember DP[0] / base cases carefully, and watch for overflow (use long long
  or modulo 1e9+7 when counting ways).
```

---

# Next Topic

➡️ **Memoization & Tabulation** (`2- Memoization & Tabulation.md`)
