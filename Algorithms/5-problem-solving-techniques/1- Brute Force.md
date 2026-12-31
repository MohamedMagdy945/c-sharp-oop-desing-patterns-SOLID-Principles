# Brute Force

**Brute Force** solves a problem by **systematically trying every possible candidate solution** until you find the valid or optimal one.

It is rarely the fastest approach — and that's fine! In problem solving, brute force is your **starting point**: it guarantees correctness, deepens your understanding of the problem, and often exposes the exact repeated work you need to eliminate to reach an optimal solution.

---

## When Brute Force Is Actually Enough

Before jumping to a clever trick, check the input constraints (`n`)! On modern CPUs, a simple solution typically handles **~10⁷–10⁸ operations per second**:

| Constraint `n` | Typical Passing Complexity | Brute Force Approach |
|---|---|---|
| `n ≤ 10` | `O(n!)` | Try all permutations |
| `n ≤ 20` | `O(2ⁿ)` | Try all subsets (recursion / bitmask) |
| `n ≤ 500` | `O(n³)` | Triple nested loop |
| `n ≤ 5,000` | `O(n²)` | Double nested loop (all pairs/subarrays) |

---

## Core Brute Force Patterns

### 1. Check All Pairs (`O(n²)`)

Example: **Two Sum** — find two indices whose values sum to `target`:

```cpp
#include <utility>
#include <vector>
using namespace std;

pair<int, int> TwoSumBruteForce(const vector<int>& nums, int target)
{
    int n = static_cast<int>(nums.size());

    for (int i = 0; i < n; i++)
    {
        for (int j = i + 1; j < n; j++)   // Start at i + 1 to avoid duplicates/self-pair
        {
            if (nums[i] + nums[j] == target)
            {
                return {i, j};
            }
        }
    }

    return {-1, -1};
}
```

- **Time:** `O(n²)` | **Space:** `O(1)`
- *How it guides optimization:* Inside the inner loop we ask *"does `target - nums[i]` exist?"* — replacing that linear scan with a hash map drops time straight to **`O(n)`**!

### 2. Check All Subarrays (`O(n²)` / `O(n³)`)

Example: **Maximum Subarray Sum**:

```cpp
#include <algorithm>
#include <vector>
using namespace std;

int MaxSubarrayBruteForce(const vector<int>& nums)
{
    int n = static_cast<int>(nums.size());
    int best = nums[0];

    for (int i = 0; i < n; i++)
    {
        int sum = 0;
        for (int j = i; j < n; j++)
        {
            sum += nums[j];               // Reuse previous sum instead of a 3rd loop!
            best = max(best, sum);
        }
    }

    return best;
}
```

- **Time:** `O(n²)` (saves a whole factor of `n` compared to a naive triple loop)
- *Next step:* Kadane's algorithm optimizes this to **`O(n)`**.

### 3. Check All Subsets (Bitmask Enumeration, `O(n · 2ⁿ)`)

For small `n ≤ 20`, every integer `mask` from `0` to `(1 << n) - 1` represents one subset: bit `i` is `1` if element `i` is included.

```cpp
#include <vector>
using namespace std;

bool HasSubsetWithSum(const vector<int>& nums, int target)
{
    int n = static_cast<int>(nums.size());
    int totalMasks = 1 << n;

    for (int mask = 0; mask < totalMasks; mask++)
    {
        int sum = 0;
        for (int i = 0; i < n; i++)
        {
            if (mask & (1 << i))
            {
                sum += nums[i];
            }
        }
        if (sum == target) return true;
    }

    return false;
}
```

### 4. Check All Permutations (`O(n · n!)`)

Using `std::next_permutation` (start from sorted order!):

```cpp
#include <algorithm>
#include <vector>
using namespace std;

void TryAllPermutations(vector<int> nums)
{
    sort(nums.begin(), nums.end());
    do
    {
        // Evaluate current arrangement `nums`
    } while (next_permutation(nums.begin(), nums.end()));
}
```

---

## From Brute Force to Optimal: The Optimization Loop

```text
1. Write Brute Force  -> verify correctness on small examples & edge cases
2. Find Bottleneck    -> "What am I recomputing inside the inner loop?"
3. Pick Better Tool   -> Hashing / Sorting + Two Pointers / Sliding Window /
                         Prefix Sum / Binary Search / DP / Greedy
4. Stress-Test        -> compare optimal output against brute force on random inputs!
```

> **Pro tip (stress testing):** Even when brute force is too slow to submit, keeping it around lets you generate thousands of tiny random test cases and instantly catch bugs in your faster solution.

---

## Common Pitfalls

- **Starting inner loop at `j = 0` instead of `j = i + 1`** when pairs shouldn't repeat or pair an element with itself.
- **Not checking constraints first** — either over-engineering a hard optimization for `n = 15`, or submitting `O(n²)` for `n = 10⁵` (TLE).
- **Forgetting to `sort()` before `next_permutation`** — misses earlier permutations!
- **Integer overflow** when computing `1 << n` for `n >= 31` (use `1LL << n`).

---

## Key Takeaways

```text
• Brute force systematically checks every valid candidate — always a great
  baseline and stress-testing oracle.

• Match complexity to constraints: n<=10 (n!), n<=20 (2^n), n<=5000 (n^2).

• Look inside your innermost loop to spot repeated work — that bottleneck
  usually points straight to the optimal technique.
```

---

# Next Topic

➡️ **Sorting & Searching** (`2- Sorting & Searching.md`)
