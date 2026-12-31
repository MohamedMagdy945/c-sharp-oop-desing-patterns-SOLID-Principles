# Hashing (Problem-Solving Technique)

As a problem-solving technique, **Hashing** means storing previously seen values, states, or **canonical keys** in a hash set/map (`unordered_set` / `unordered_map`) to turn repeated searches from **`O(n)`** into **`O(1)` average**!

*(For how hash tables work internally — buckets, collisions, rehashing — see `4-data-structures/4- Hash Table.md`.)*

---

## The 4 Core Hashing Patterns

### 1. Fast Membership & Complement Lookup

Ask *"Have I already seen the value I need?"* — classic **Two Sum**:

```cpp
#include <unordered_map>
#include <utility>
#include <vector>
using namespace std;

pair<int, int> TwoSum(const vector<int>& nums, int target)
{
    unordered_map<int, int> seen;   // value -> index
    for (int i = 0; i < static_cast<int>(nums.size()); i++)
    {
        auto it = seen.find(target - nums[i]);
        if (it != seen.end()) return {it->second, i};
        seen[nums[i]] = i;
    }
    return {-1, -1};
}
```

### 2. Grouping by a Canonical Key

Transform items that belong in the **same group** into the **exact same key**!

Example: **Group Anagrams** — every anagram produces the same sorted string (e.g., `"eat"`, `"tea"`, `"ate"` → `"aet"`):

```cpp
#include <algorithm>
#include <string>
#include <unordered_map>
#include <vector>
using namespace std;

vector<vector<string>> GroupAnagrams(const vector<string>& words)
{
    unordered_map<string, vector<string>> groups;

    for (const string& word : words)
    {
        string key = word;
        sort(key.begin(), key.end());   // Canonical signature
        groups[key].push_back(word);
    }

    vector<vector<string>> result;
    result.reserve(groups.size());
    for (auto& [key, group] : groups)
    {
        result.push_back(move(group));
    }

    return result;
}
```

- **Time:** `O(n · L log L)` where `L` is average word length *(or `O(n · L)` using a 26-count signature string!)*
- **Space:** `O(n · L)`

### 3. Finding Sequence Starts (`Longest Consecutive Sequence` in `O(n)`!)

Put all numbers in an `unordered_set`. **Only start counting a streak at `x` when `x - 1` is NOT in the set!**

```cpp
#include <algorithm>
#include <unordered_set>
#include <vector>
using namespace std;

int LongestConsecutive(const vector<int>& nums)
{
    unordered_set<int> s(nums.begin(), nums.end());
    int best = 0;

    for (int x : s)
    {
        if (s.count(x - 1)) continue;   // Not the start of a sequence!

        int len = 1;
        while (s.count(x + len))
        {
            len++;
        }
        best = max(best, len);
    }

    return best;
}
```

- **Time:** **`O(n)` average** — each number is walked over at most once!
- **Space:** `O(n)`

### 4. Prefix State Hashing

Store a summary of everything seen so far (like running sum, XOR, or balance of `0`s vs `1`s) in a map. If the same state appears twice (at `i` and `j`), the subarray `(i, j]` had **net change `0`**!

- **Example:** Longest subarray with equal `0`s and `1`s → treat `0` as `-1`, `1` as `+1`, and store the **first index** each running sum appears.

---

## Rolling Hash Preview (String Hashing)

When comparing many substrings quickly, **Polynomial Rolling Hash** turns any substring `s[l..r]` into a number in **`O(1)`** (after `O(n)` precomputation):

```text
H(s) = (s[0]·p^0 + s[1]·p^1 + ... + s[n-1]·p^(n-1)) mod M
```

Used in **Rabin-Karp** substring search, longest repeated substring, and fast palindrome checks. *(Always watch for collisions — use a large prime modulus or double hashing in contests!)*

---

## Hashing vs Sorting

| Approach | Typical Time | Extra Space | Preserves Order? |
|---|---|---|---|
| **Hashing** (`unordered_map/set`) | **`O(n)`** avg | `O(n)` | Yes (easily track indices) |
| **Sorting + Two Pointers** | `O(n log n)` | `O(1)` (in-place) | No (need index pairs) |

---

## Common Pitfalls

- **Looping over `nums` instead of `s`** in `LongestConsecutive` — duplicates cause redundant work!
- **Updating `firstIndex[sum] = i` unconditionally** — for *longest* subarray problems, only store `i` if `sum` is **not already** in the map!
- **Forgetting string key cost** — hashing/comparing a string of length `L` costs `O(L)`.
- **Using `unordered_map` with un-hashable keys (`pair`)** without a custom hash functor.
- **Anti-hash tests** causing `O(n²)` on standard `unordered_map<int, int>` (switch to custom `splitmix64` hash or `std::map`).

---

## Key Takeaways

```text
• Hashing trades O(n) space to turn repeated O(n) searches into O(1) avg lookups.

• Big 4 patterns:
  1. Complement lookup (Two Sum)
  2. Canonical grouping keys (Group Anagrams)
  3. Sequence start filtering (Longest Consecutive in O(n))
  4. Prefix state hashing (equal 0s/1s, subarray XOR/sum == k)

• Watch key costs, duplicate entries, and worst-case collision attacks.
```

---

# Next Topic

➡️ **Recursion** (`8- Recursion.md`)
