# Prefix Sum

A **Prefix Sum** array stores the running cumulative total of an array. After **`O(n)`** preprocessing, you can answer **any range sum query `[L, R]` in `O(1)`** — even with negative numbers!

---

## 1D Prefix Sum (The 1-Indexed Trick!)

Using size `n + 1` with `prefix[0] = 0` eliminates every `L == 0` edge case:

```text
nums:    [ 2,  4, -1,  7,  3 ]
index:     0   1   2   3   4

prefix:  [ 0,  2,  6,  5, 12, 15 ]
index:     0   1   2   3   4   5

sum(L=1, R=3) = prefix[3 + 1] - prefix[1] = prefix[4] - prefix[1] = 12 - 2 = 10
Check: 4 + (-1) + 7 = 10 ✓
```

```cpp
#include <vector>
using namespace std;

vector<long long> BuildPrefix(const vector<int>& nums)
{
    vector<long long> prefix(nums.size() + 1, 0);

    for (size_t i = 0; i < nums.size(); i++)
    {
        prefix[i + 1] = prefix[i] + nums[i];
    }

    return prefix;
}

// Sum of nums[left .. right] (0-indexed, inclusive) in O(1)
long long RangeSum(const vector<long long>& prefix, int left, int right)
{
    return prefix[right + 1] - prefix[left];
}
```

- **Build:** `O(n)` | **Each query:** **`O(1)`** | **Space:** `O(n)`
- *(Use `long long` for `prefix` to avoid 32-bit integer overflow!)*

---

## Classic Power Combo: Prefix Sum + Hash Map

Subarray `[L, R]` has sum **`k`** exactly when:

```text
prefix[R + 1] - prefix[L] = k
⟺  prefix[L] = prefix[R + 1] - k
```

So while scanning left to right, count how many times **`currentSum - k`** has appeared earlier! This works **even with negative numbers and zeros** (where Sliding Window fails!).

### Example: Subarray Sum Equals `k`

```cpp
#include <unordered_map>
#include <vector>
using namespace std;

long long CountSubarraysWithSum(const vector<int>& nums, long long k)
{
    unordered_map<long long, long long> freq;
    freq[0] = 1;                // Empty prefix before index 0!

    long long currentSum = 0;
    long long count = 0;

    for (int x : nums)
    {
        currentSum += x;

        auto it = freq.find(currentSum - k);
        if (it != freq.end())
        {
            count += it->second;
        }

        freq[currentSum]++;
    }

    return count;
}
```

- **Time:** `O(n)` avg | **Space:** `O(n)`
- **Don't forget `freq[0] = 1`!** It accounts for subarrays starting right at index `0`.

---

## 2D Prefix Sum (Matrix Subrectangle Sums)

Precompute sums of every rectangle from `(0, 0)` to `(r, c)` using inclusion-exclusion:

```text
prefix[r+1][c+1] = grid[r][c]
                 + prefix[r][c+1]      (top)
                 + prefix[r+1][c]      (left)
                 - prefix[r][c]        (subtract double-counted overlap!)
```

Query sum of subrectangle `(r1, c1)` to `(r2, c2)` (inclusive) in **`O(1)`**:

```cpp
long long RectSum(const vector<vector<long long>>& p, int r1, int c1, int r2, int c2)
{
    return p[r2 + 1][c2 + 1]
         - p[r1][c2 + 1]
         - p[r2 + 1][c1]
         + p[r1][c1];
}
```

---

## Bonus: Difference Array (Range Updates in `O(1)`!)

The **inverse** of Prefix Sum! To add `+val` to every element in `[L, R]` across `q` updates:

```cpp
vector<long long> diff(n + 1, 0);

// Apply each range update in O(1):
diff[L] += val;
diff[R + 1] -= val;

// At the end, take the prefix sum of `diff` in O(n) to get final values!
for (int i = 1; i < n; i++)
{
    diff[i] += diff[i - 1];
}
```

- `q` range updates + final array in **`O(n + q)`** instead of `O(n · q)`!

---

## When Prefix Sum Isn't Ideal

If the array gets **frequent point updates mixed with range sum queries**, rebuilding the prefix sum each time costs `O(n)` — switch to a **Fenwick Tree (BIT)** or **Segment Tree** (`O(log n)` update and query).

---

## Common Pitfalls

- **32-bit overflow** — sums of up to `10⁵` ints can easily reach `10¹⁴`! Always use `long long`.
- **Off-by-one indexing** — stick to 1-indexed `prefix` of length `n + 1` (`prefix[r + 1] - prefix[l]`).
- **Forgetting `freq[0] = 1`** in Prefix Sum + Hash Map problems.
- **Checking `freq[currentSum - k]` instead of `find()`** — accidentally inserts `0` entries into the map.
- **Using Prefix Sum when data changes constantly** (use Fenwick/Segment Tree).

---

## Key Takeaways

```text
• Prefix Sum precomputes running totals in O(n) so any [L, R] sum is O(1).

• Always use size n + 1 with prefix[0] = 0 and long long to avoid edge cases
  and overflow.

• Prefix Sum + Hash Map solves subarray sum == k even with negative numbers
  (don't forget freq[0] = 1!).

• Difference Arrays are the inverse: O(1) range add updates, O(n) final pass.
```

---

# Next Topic

➡️ **Frequency Counting** (`6- Frequency Counting.md`)
