# Sliding Window

**Sliding Window** is a specialized Two Pointers pattern for **contiguous subarrays or substrings**. Instead of recomputing everything inside each window from scratch (`O(n · k)` or `O(n²)`), you maintain a running state (sum, frequency map, max) as the window slides right — adding the entering element and removing the leaving element in **`O(n)`** total time!

```text
Window slides one step right:
  [ 2,  1,  5 ] 1   3   2     sum = 8
    -2 [ 1,  5,  1 ] 3   2    sum = 8 - 2 + 1 = 7
         -1 [ 5,  1,  3 ] 2   sum = 7 - 1 + 3 = 9
```

---

## Type 1: Fixed-Size Window

The window size **`k`** is constant.

Example: **Maximum Sum Subarray of Size `k`**:

```cpp
#include <algorithm>
#include <vector>
using namespace std;

int MaxSubarraySum(const vector<int>& nums, int k)
{
    int n = static_cast<int>(nums.size());
    if (k <= 0 || k > n) return 0;

    int windowSum = 0;
    for (int i = 0; i < k; i++)
    {
        windowSum += nums[i];
    }

    int maxSum = windowSum;
    for (int right = k; right < n; right++)
    {
        windowSum += nums[right] - nums[right - k];   // Enter right, leave left
        maxSum = max(maxSum, windowSum);
    }

    return maxSum;
}
```

- **Time:** `O(n)` | **Space:** `O(1)`

---

## Type 2: Variable-Size Window (Expand & Shrink)

The window grows with `right`, and **shrinks from `left`** whenever the window violates (or satisfies) a condition:

```text
for right = 0 .. n-1:
    add nums[right] to window state
    while window condition is invalid (or ready to shrink):
        update answer (if looking for minimum valid window)
        remove nums[left] from window state
        left++
    update answer (if looking for maximum valid window)
```

### Example A: Longest Substring Without Repeating Characters

```cpp
#include <algorithm>
#include <string>
#include <vector>
using namespace std;

int LongestUniqueSubstring(const string& s)
{
    vector<int> freq(256, 0);
    int left = 0;
    int best = 0;

    for (int right = 0; right < static_cast<int>(s.size()); right++)
    {
        unsigned char in = s[right];
        freq[in]++;

        // Shrink until the duplicate is removed
        while (freq[in] > 1)
        {
            unsigned char out = s[left];
            freq[out]--;
            left++;
        }

        best = max(best, right - left + 1);
    }

    return best;
}
```

- **Time:** `O(n)` — `left` and `right` each move at most `n` steps!
- **Space:** `O(1)` (fixed 256 ASCII table)

### Example B: Smallest Subarray with Sum `>= target` (Positive Numbers!)

```cpp
#include <algorithm>
#include <climits>
#include <vector>
using namespace std;

int MinSubarrayLen(const vector<int>& nums, int target)
{
    int left = 0;
    int sum = 0;
    int best = INT_MAX;

    for (int right = 0; right < static_cast<int>(nums.size()); right++)
    {
        sum += nums[right];

        while (sum >= target)
        {
            best = min(best, right - left + 1);
            sum -= nums[left];
            left++;
        }
    }

    return (best == INT_MAX) ? 0 : best;
}
```

---

## Critical Rule: When Does Sliding Window Fail?

**Negative numbers break sum-based variable sliding windows!**

If an array contains negative numbers (e.g., `[2, -1, 5, -3]`), adding an element might *decrease* the sum and removing one might *increase* it — so shrinking when `sum >= target` can accidentally skip a valid shorter/longer answer!

- **With negative numbers:** switch to **Prefix Sum + Hash Map** (or Prefix Sum + Monotonic Deque).

---

## How to Spot Sliding Window

- Keywords: **contiguous subarray**, **substring**, **window of size `k`**, **longest/shortest subarray with condition...**
- The window state can be updated **incrementally** when adding `nums[right]` and removing `nums[left]`.
- Expanding/shrinking behaves **monotonically** (e.g., frequency counts, distinct count, or sums of **non-negative** numbers).

---

## Common Pitfalls

- **Updating `best` at the wrong spot:**
  - *Longest valid window:* update `best` **after** the `while` shrink loop (once the window is valid again).
  - *Shortest valid window:* update `best` **inside** the `while` loop (while the window is still valid).
- **Off-by-one length:** window length is always **`right - left + 1`**.
- **Using variable sliding window on subarray sum with negative numbers** (use Prefix Sum + Hash Map instead).
- **Signed `char` indexing** — cast to `unsigned char` before indexing a 256-entry array.

---

## Key Takeaways

```text
• Sliding Window turns O(n*k) / O(n^2) contiguous subarray/substring problems
  into O(n) by reusing overlapping work.

• Fixed window: slide both ends together (add right, subtract right - k).
• Variable window: expand right; shrink left with a while loop.

• Length of [left, right] is always right - left + 1.

• Negative numbers break sum-based variable windows -> use Prefix Sum + Hash Map!
```

---

# Next Topic

➡️ **Prefix Sum** (`5- Prefix Sum.md`)
