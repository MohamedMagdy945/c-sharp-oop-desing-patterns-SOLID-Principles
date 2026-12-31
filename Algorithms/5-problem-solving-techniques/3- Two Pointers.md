# Two Pointers

The **Two Pointers** technique places two index variables on an array or string and moves them strategically to solve problems in **`O(n)`** time and **`O(1)`** extra space — replacing `O(n²)` nested loops.

---

## The 3 Core Shapes of Two Pointers

### 1. Opposite Ends (Converging)

Start `left = 0`, `right = n - 1`, and move them inward until they meet.

```text
[ 1,  3,  4,  7,  11,  15 ]   target = 15
  ↑                     ↑     1 + 15 = 16 > 15 -> right--
  ↑               ↑           1 + 11 = 12 < 15 -> left++
      ↑           ↑           3 + 11 = 14 < 15 -> left++
          ↑       ↑           4 + 11 = 15 == 15 -> FOUND!
```

**Why it works (sorted array):**
- If `sum > target`, decreasing `right` is the only way to shrink the sum.
- If `sum < target`, increasing `left` is the only way to grow the sum.

```cpp
#include <utility>
#include <vector>
using namespace std;

// Input `nums` MUST be sorted!
pair<int, int> TwoSumSorted(const vector<int>& nums, int target)
{
    int left = 0;
    int right = static_cast<int>(nums.size()) - 1;

    while (left < right)
    {
        int sum = nums[left] + nums[right];

        if (sum == target) return {left, right};
        if (sum < target)  left++;
        else               right--;
    }

    return {-1, -1};
}
```

- **Time:** `O(n)` | **Space:** `O(1)`
- Other uses: **Palindrome check**, **Reverse array/string**, **Container With Most Water**, **3Sum** (fix one element, run two pointers on the rest → `O(n²)`!).

### 2. Same Direction (Slow / Write & Fast / Read)

Both pointers start at `0`. `fast` scans every element; `slow` marks the boundary of the processed result.

Example: **Remove Duplicates from a Sorted Array In-Place**:

```cpp
#include <vector>
using namespace std;

int RemoveDuplicates(vector<int>& nums)
{
    if (nums.empty()) return 0;

    int slow = 0;
    for (int fast = 1; fast < static_cast<int>(nums.size()); fast++)
    {
        if (nums[fast] != nums[slow])
        {
            slow++;
            nums[slow] = nums[fast];
        }
    }

    return slow + 1;   // New length of unique prefix
}
```

- **Time:** `O(n)` | **Space:** `O(1)`
- Other uses: **Move Zeros**, **Partitioning**, **Linked List Cycle Detection** (fast moves 2×).

### 3. Two Separate Arrays

One pointer in `a` (`i`) and one in `b` (`j`), advancing whichever is smaller — classic **Merge step of Merge Sort**, intersection of two sorted arrays, or subsequence check!

```cpp
#include <vector>
using namespace std;

vector<int> MergeSorted(const vector<int>& a, const vector<int>& b)
{
    vector<int> result;
    result.reserve(a.size() + b.size());

    size_t i = 0, j = 0;
    while (i < a.size() && j < b.size())
    {
        if (a[i] <= b[j]) result.push_back(a[i++]);
        else              result.push_back(b[j++]);
    }

    while (i < a.size()) result.push_back(a[i++]);
    while (j < b.size()) result.push_back(b[j++]);

    return result;
}
```

- **Time:** `O(n + m)` | **Space:** `O(n + m)`

---

## When Should You Think "Two Pointers"?

- The array/string is **sorted** (or you can sort it without breaking the problem).
- You need to find **pairs / triplets** meeting a target or condition.
- You need to check **palindromes / symmetry** from both ends.
- You need to **filter / compact / deduplicate** in place.
- You need to compare or merge **two sorted sequences**.

*(Note: When searching for an optimal contiguous **subarray/substring**, that's the closely related **Sliding Window** pattern!)*

---

## Common Pitfalls

- **Forgetting the array must be sorted** for converging sum problems (and if original indices matter, either save `{value, index}` pairs or use a hash map!).
- **`left < right` vs `left <= right`:** Use `<` when two pointers must refer to **distinct** elements (e.g., pairs); `<=` when a single middle element matters.
- **Duplicate triplets in 3Sum:** Skip identical values (`if (i > 0 && nums[i] == nums[i - 1]) continue;`) after sorting.
- **Forgetting the leftover loop** when merging two arrays of unequal length.

---

## Key Takeaways

```text
• Two Pointers eliminates nested loops -> typically O(n) time, O(1) space.

• Three shapes:
  1. Opposite ends (sorted Two Sum, palindrome, container with most water)
  2. Same direction (deduplicate, move zeros, fast/slow cycle detection)
  3. Two arrays (merge sorted lists, intersection, subsequence check)

• Because each pointer only moves forward (or inward) without backtracking,
  total steps are bounded by O(n).
```

---

# Next Topic

➡️ **Sliding Window** (`4- Sliding Window.md`)
