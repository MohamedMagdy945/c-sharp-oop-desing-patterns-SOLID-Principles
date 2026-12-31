# Frequency Counting

**Frequency Counting** records how many times each value or character appears. Instead of repeatedly scanning the array (`O(n²)`), you count once in **`O(n)`** and answer occurrence queries in **`O(1)`**.

---

## Choosing the Right Counter

| Value Domain | Best Structure | Time | Space |
|---|---|---|---|
| Lowercase `'a'`–`'z'` | `int freq[26]` | **`O(1)`** exact | `O(1)` |
| ASCII characters | `int freq[256]` | **`O(1)`** exact | `O(1)` |
| Small non-negative integers `[0..M]` (`M ≤ 10⁶`) | `vector<int> freq(M + 1)` | **`O(1)`** exact | `O(M)` |
| Huge integers, negatives, or strings | `unordered_map<T, int>` | `O(1)` avg | `O(distinct)` |
| Need counts in **sorted key order** | `map<T, int>` | `O(log k)` | `O(distinct)` |

---

## Core Patterns

### 1. Valid Anagram (`O(n)` time, `O(1)` space)

Two strings are anagrams if every character has the exact same frequency:

```cpp
#include <string>
using namespace std;

bool IsAnagram(const string& a, const string& b)
{
    if (a.size() != b.size()) return false;

    int freq[26] = {};
    for (size_t i = 0; i < a.size(); i++)
    {
        freq[a[i] - 'a']++;
        freq[b[i] - 'a']--;
    }

    for (int count : freq)
    {
        if (count != 0) return false;
    }

    return true;
}
```

### 2. First Non-Repeating Character

Two clean passes: count first, then return the first index whose count is `1`:

```cpp
#include <string>
using namespace std;

int FirstUniqueChar(const string& s)
{
    int freq[26] = {};
    for (char ch : s)
    {
        freq[ch - 'a']++;
    }

    for (int i = 0; i < static_cast<int>(s.size()); i++)
    {
        if (freq[s[i] - 'a'] == 1) return i;
    }

    return -1;
}
```

### 3. Count Equal Pairs (`O(n)`)

If a value `x` appears **`c`** times, it forms **`c * (c - 1) / 2`** pairs of equal elements!

```cpp
#include <unordered_map>
#include <vector>
using namespace std;

long long CountEqualPairs(const vector<int>& nums)
{
    unordered_map<int, long long> freq;
    for (int x : nums) freq[x]++;

    long long pairs = 0;
    for (const auto& [value, c] : freq)
    {
        pairs += c * (c - 1) / 2;
    }

    return pairs;
}
```

*(Note: use `long long` because `c * (c - 1) / 2` can easily overflow 32-bit `int`!)*

### 4. Bucket Sort by Frequency (`Top K Frequent` in `O(n)`)

Since no element can appear more than `n` times, create `n + 1` buckets indexed by **frequency**:

```cpp
#include <vector>
#include <unordered_map>
using namespace std;

vector<int> TopKFrequent(const vector<int>& nums, int k)
{
    unordered_map<int, int> freq;
    for (int x : nums) freq[x]++;

    vector<vector<int>> buckets(nums.size() + 1);
    for (const auto& [val, count] : freq)
    {
        buckets[count].push_back(val);
    }

    vector<int> result;
    for (int c = static_cast<int>(nums.size()); c >= 1 && static_cast<int>(result.size()) < k; c--)
    {
        for (int val : buckets[c])
        {
            result.push_back(val);
            if (static_cast<int>(result.size()) == k) break;
        }
    }

    return result;
}
```

- **Time:** **`O(n)`** (beats sorting `O(n log n)` and heap `O(n log k)`!)
- **Space:** `O(n)`

---

## Common Pitfalls

- **Out-of-bounds array indexing** when inputs contain negative numbers, uppercase letters, or values larger than `maxValue`.
- **Overflow in `c * (c - 1) / 2`** — cast or store counts as `long long`.
- **Allocating `vector<int> freq(1000000000)`** when values can be up to `10⁹` (use `unordered_map` or `map` instead!).
- **Forgetting to decrement & erase zero entries** if tracking active distinct counts in a sliding window (`if (--freq[out] == 0) freq.erase(out);`).

---

## Key Takeaways

```text
• Count once in O(n) to answer existence, uniqueness, duplicate, and anagram
  questions in O(1).

• Use a fixed array (26 / 256 / small range) when the domain is tiny;
  use unordered_map / map when values are large, negative, or strings.

• Watch out for overflow in combinatorics like c * (c - 1) / 2.

• Bucket indexing by frequency solves Top-K Frequent in O(n) time.
```

---

# Next Topic

➡️ **Hashing** (`7- Hashing.md`)
