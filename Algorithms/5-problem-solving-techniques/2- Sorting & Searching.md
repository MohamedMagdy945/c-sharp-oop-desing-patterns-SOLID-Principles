# Sorting & Searching

**Sorting** arranges data in order (`O(n log n)`), unlocking **Binary Search** (`O(log n)`), **Two Pointers** (`O(n)`), duplicate detection, and greedy strategies. Together, sorting and binary search solve a massive fraction of interview and contest problems.

---

## Part 1: Sorting Algorithms Overview

| Algorithm | Best | Average | Worst | Space | Stable? |
|---|---|---|---|---|---|
| Bubble / Insertion / Selection | `O(n)` (Insertion) | `O(n²)` | `O(n²)` | `O(1)` | Bubble/Insertion: Yes |
| **Merge Sort** | `O(n log n)` | `O(n log n)` | `O(n log n)` | `O(n)` | **Yes** |
| **Quick Sort** | `O(n log n)` | `O(n log n)` | `O(n²)` | `O(log n)` | No |
| **Heap Sort** | `O(n log n)` | `O(n log n)` | `O(n log n)` | `O(1)` | No |
| **Counting Sort** | `O(n + k)` | `O(n + k)` | `O(n + k)` | `O(k)` | Yes |

*(In practice, use **`std::sort`** — Introsort, guaranteed `O(n log n)` worst-case — or **`std::stable_sort`** when equal items must keep their original order.)*

### Classic Custom Sorting Example: Merge Intervals

Sort intervals by **start time**, then merge overlapping ones in one pass:

```cpp
#include <algorithm>
#include <utility>
#include <vector>
using namespace std;

vector<pair<int, int>> MergeIntervals(vector<pair<int, int>>& intervals)
{
    if (intervals.empty()) return {};

    sort(intervals.begin(), intervals.end());   // Sorts by start, then end
    vector<pair<int, int>> merged = {intervals[0]};

    for (size_t i = 1; i < intervals.size(); i++)
    {
        auto& last = merged.back();
        if (intervals[i].first <= last.second)  // Overlap!
        {
            last.second = max(last.second, intervals[i].second);
        }
        else
        {
            merged.push_back(intervals[i]);
        }
    }

    return merged;
}
```

- **Time:** `O(n log n)` | **Space:** `O(n)`

---

## Part 2: Binary Search (`O(log n)`)

Binary search eliminates **half of the search space** on every step. It works whenever the search space is **monotonic** (sorted values, or a condition that flips once from `false → true` or `true → false`).

```text
[ 2,  5,  8,  12,  16,  23,  38,  56 ]   target = 23
  L            M                   R     12 < 23 -> discard left half
                    L    M         R     23 == 23 -> FOUND at index 5!
```

### Standard Binary Search

```cpp
#include <vector>
using namespace std;

int BinarySearch(const vector<int>& nums, int target)
{
    int left = 0;
    int right = static_cast<int>(nums.size()) - 1;

    while (left <= right)
    {
        int mid = left + (right - left) / 2;   // Prevents (left + right) overflow!

        if (nums[mid] == target) return mid;
        if (nums[mid] < target)  left = mid + 1;
        else                     right = mid - 1;
    }

    return -1;
}
```

### Finding First `true` (Lower Bound Template!)

When duplicates exist or you're searching for a boundary:

```text
Condition:  F  F  F  T  T  T  T
                     ▲
               first true!
```

```cpp
// First index where nums[i] >= target (returns nums.size() if none)
int LowerBound(const vector<int>& nums, int target)
{
    int left = 0;
    int right = static_cast<int>(nums.size());   // Half-open [left, right)

    while (left < right)
    {
        int mid = left + (right - left) / 2;
        if (nums[mid] >= target) right = mid;    // Keep mid as a candidate
        else                     left = mid + 1;
    }

    return left;
}
```

*(In C++ STL, `lower_bound(v.begin(), v.end(), target) - v.begin()` does the exact same thing!)*

---

## Part 3: Binary Search on the Answer!

One of the most powerful problem-solving patterns: instead of searching an array, **binary search over possible answer values `[lo, hi]`**!

Use it whenever:
1. The question asks for the **"minimum possible maximum"** or **"maximum possible minimum"**.
2. You can write a fast `bool canAchieve(candidate)` check.
3. `canAchieve` is monotonic (`F F F T T T` or `T T T F F F`).

Example skeleton: **Minimum ship capacity to ship packages within `D` days**:

```cpp
bool CanShip(const vector<int>& weights, int days, int capacity)
{
    int usedDays = 1;
    int currentLoad = 0;

    for (int w : weights)
    {
        if (currentLoad + w > capacity)
        {
            usedDays++;
            currentLoad = 0;
        }
        currentLoad += w;
    }

    return usedDays <= days;
}

int MinShipCapacity(const vector<int>& weights, int days)
{
    int left = *max_element(weights.begin(), weights.end());       // Must fit heaviest box
    int right = accumulate(weights.begin(), weights.end(), 0);     // All in 1 day

    while (left < right)
    {
        int mid = left + (right - left) / 2;
        if (CanShip(weights, days, mid)) right = mid;   // Try smaller capacity
        else                             left = mid + 1;
    }

    return left;
}
```

- **Time:** `O(n · log(sum - max))` | **Space:** `O(1)`

---

## Common Pitfalls

- **Integer overflow in `(left + right) / 2`** — always write `left + (right - left) / 2`.
- **Infinite loop** when setting `left = mid` without rounding `mid` up (`left + (right - left + 1) / 2`).
- **Running binary search on unsorted data.**
- **Wrong `<=` vs `<` / `right = mid` vs `right = mid - 1`** — stick to the two clean templates above!
- **Using `<=` inside a custom sort comparator** (must be strict weak ordering: `<` or `>`).

---

## Key Takeaways

```text
• Sorting (O(n log n)) enables Binary Search, Two Pointers, interval merging,
  and easy duplicate grouping.

• Binary search works on ANY monotonic predicate (F...F T...T), not just
  sorted arrays.

• Binary Search on the Answer solves "min of max" / "max of min" problems
  using a simple feasibility function canAchieve(mid).

• Always compute mid = left + (right - left) / 2 to avoid overflow.
```

---

# Next Topic

➡️ **Two Pointers** (`3- Two Pointers.md`)
