# Unordered Map & Set

`std::unordered_set` and `std::unordered_map` are C++'s **hash table** containers — the equivalents of C#'s `HashSet<T>` and `Dictionary<K, V>`.

They trade away sorted order in exchange for **`O(1)` average** lookup, insertion, and deletion.

- Header for `unordered_set`: `#include <unordered_set>`
- Header for `unordered_map`: `#include <unordered_map>`

```text
key ──► hash(key) % buckets ──► [ bucket 0 ] → ...
                                [ bucket 1 ] → (key1, val1) → (key2, val2)
                                [ bucket 2 ] → ...
```

---

## Part 1: `std::unordered_set`

Stores **unique** elements in no particular order.

```cpp
#include <iostream>
#include <unordered_set>
using namespace std;

int main()
{
    unordered_set<int> seen;
    seen.insert(42);
    seen.insert(7);
    seen.insert(42);               // Duplicate — ignored

    if (seen.count(7))             // O(1) average (C++20: seen.contains(7))
    {
        cout << "7 is present\n";
    }

    seen.erase(42);

    // Order is arbitrary!
    for (int x : seen)
    {
        cout << x << ' ';
    }
    cout << '\n';
}
```

### Example: Check for Duplicates in `O(n)`

```cpp
bool HasDuplicate(const vector<int>& nums)
{
    unordered_set<int> seen;
    seen.reserve(nums.size());     // Avoid rehashing

    for (int x : nums)
    {
        if (!seen.insert(x).second) // insert returns {iterator, wasInserted}
        {
            return true;
        }
    }

    return false;
}
```

- **Time Complexity:** `O(n)` average
- **Space Complexity:** `O(n)`

---

## Part 2: `std::unordered_map`

Stores unique **key-value pairs** in no particular order.

### Example 1: Frequency Counting

```cpp
#include <iostream>
#include <string>
#include <unordered_map>
#include <vector>
using namespace std;

int main()
{
    vector<string> words = {"cat", "dog", "cat", "bird", "cat"};
    unordered_map<string, int> freq;

    for (const string& w : words)
    {
        freq[w]++;                 // Initializes missing keys to 0, then increments
    }

    for (const auto& [word, count] : freq)
    {
        cout << word << ": " << count << '\n';
    }
}
```

### Example 2: Two Sum (`O(n)` Average)

Find indices of two numbers that add up to `target`:

```cpp
#include <unordered_map>
#include <utility>
#include <vector>
using namespace std;

pair<int, int> TwoSum(const vector<int>& nums, int target)
{
    unordered_map<int, int> indexOf;   // value -> index
    indexOf.reserve(nums.size());

    for (int i = 0; i < static_cast<int>(nums.size()); i++)
    {
        int need = target - nums[i];

        auto it = indexOf.find(need);
        if (it != indexOf.end())
        {
            return {it->second, i};
        }

        indexOf[nums[i]] = i;
    }

    return {-1, -1};
}
```

---

## Ordered vs Unordered Comparison

| Feature | `set` / `map` | `unordered_set` / `unordered_map` |
|---|---|---|
| Underlying structure | Red-Black Tree (BST) | Hash Table |
| Average time (insert/find/erase) | `O(log n)` | **`O(1)`** |
| **Worst-case** time | **`O(log n)`** | `O(n)` (hash collisions!) |
| Elements sorted? | **Yes** | No (arbitrary order) |
| `lower_bound` / `upper_bound`? | **Yes** | No |
| Supports `pair` / `tuple` keys by default? | **Yes** (needs `<`) | No (needs custom hash) |
| Memory overhead | Lower per bucket, tree pointers | Bucket array + load factor overhead |

### When to Choose Which?

- **Use `unordered_map` / `unordered_set`** for fast frequency counting, visited checks, and Two Sum–style lookups when order does not matter.
- **Use `map` / `set`** when you need sorted output, `lower_bound`/`upper_bound`, `pair`/`vector` keys without writing a hash, or guaranteed `O(log n)` worst-case performance.

---

## Performance Tip: `reserve()` & Hash Collisions

When inserting `n` elements into an `unordered_map`, the table occasionally **rehashes** (allocates a bigger bucket array and reinserts every element). Calling `reserve(n)` avoids those intermediate rehashes.

```cpp
unordered_map<int, int> mp;
mp.reserve(100000);
```

### Worst-Case Collision Attack (Competitive Programming!)

On platforms like Codeforces, adversarial test cases can force standard `std::hash<int>` (which is often the identity function on GCC/libstdc++) into **`O(n²)`** total time!

If you ever hit a surprising Time Limit Exceeded (TLE) with `unordered_map<int, int>` or `unordered_map<long long, int>`, either:
1. Switch to `std::map` (guaranteed `O(n log n)`), **or**
2. Use a randomized custom hash (`splitmix64`):

```cpp
#include <chrono>
#include <cstdint>

struct CustomHash
{
    static uint64_t splitmix64(uint64_t x)
    {
        x += 0x9e3779b97f4a7c15;
        x = (x ^ (x >> 30)) * 0xbf58476d1ce4e5b9;
        x = (x ^ (x >> 27)) * 0x94d049bb133111eb;
        return x ^ (x >> 31);
    }

    size_t operator()(uint64_t x) const
    {
        static const uint64_t FIXED_RANDOM =
            chrono::steady_clock::now().time_since_epoch().count();
        return splitmix64(x + FIXED_RANDOM);
    }
};

// Usage:
unordered_map<long long, int, CustomHash> safeMap;
```

### Hashing a `std::pair`

Because `std::pair` has no default hash in C++:

```cpp
struct PairHash
{
    size_t operator()(const pair<int, int>& p) const
    {
        uint64_t combined = (static_cast<uint64_t>(static_cast<uint32_t>(p.first)) << 32)
                          | static_cast<uint32_t>(p.second);
        return CustomHash{}(combined);
    }
};

unordered_set<pair<int, int>, PairHash> coords;
```

---

## Common Pitfalls

1. **Same `mp[key]` trap as `std::map`.**
   Reading `mp[missing]` inserts `{missing, 0}` into the table. Always use `find()` / `count()` (or C++20 `contains()`) for read-only lookups.
2. **Expecting sorted iteration.**
   `unordered_map` and `unordered_set` iterate in bucket order, which is meaningless and can even change after inserting new elements.
3. **Forgetting custom hash for `pair` / `struct` keys.**
   `unordered_set<pair<int, int>>` fails to compile unless you supply a hash functor (or use `std::set<pair<int, int>>`).
4. **Assuming `O(1)` is guaranteed in the worst case.**
   Collisions can degrade operations to `O(n)`. In competitive programming, be ready to switch to `map` or a custom hash.

---

## Key Takeaways

```text
• unordered_set / unordered_map are hash tables with O(1) average lookup,
  insert, and erase — but O(n) worst case on hash collisions.

• They do NOT keep elements sorted and do NOT support lower_bound / upper_bound.

• Use reserve(n) when size is known to prevent repeated rehashing.

• Reading mp[key] inserts a default value if missing — use find() for safe checks.

• std::pair has no default hash: use std::set/map or provide a custom hash struct.

• On adversarial inputs (e.g., Codeforces), use a splitmix64 custom hash or fall
  back to std::map for guaranteed O(n log n).
```

---

# Next Topic

➡️ **Priority Queue** (`6- Priority Queue.md`)
