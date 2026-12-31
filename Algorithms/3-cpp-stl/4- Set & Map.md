# Set & Map

`std::set`, `std::multiset`, `std::map`, and `std::multimap` are **ordered associative containers**. Internally, they are implemented as **self-balancing Binary Search Trees** (usually a Red-Black Tree).

Because the elements stay **sorted at all times**:
- Lookups, insertions, and deletions are guaranteed **`O(log n)`** (even in the worst case!).
- Iterating through them visits elements in **sorted ascending order**.
- You get fast range/neighbor queries via **`lower_bound`** and **`upper_bound`**.

- Header for `set` / `multiset`: `#include <set>`
- Header for `map` / `multimap`: `#include <map>`

```text
Balanced BST (Red-Black Tree) — height is always O(log n)
            [20]
           /    \
        [10]    [30]
        /  \       \
      [5]  [15]    [40]
```

---

## Part 1: `std::set` (Unique Sorted Keys)

A **`std::set<T>`** stores **distinct** elements in sorted order. Inserting a duplicate is silently ignored.

```cpp
#include <iostream>
#include <set>
using namespace std;

int main()
{
    set<int> s;
    s.insert(30);
    s.insert(10);
    s.insert(20);
    s.insert(10);                // Duplicate — ignored!

    // Prints in sorted order: 10 20 30
    for (int x : s)
    {
        cout << x << ' ';
    }
    cout << '\n';

    // Membership check
    if (s.count(20))             // Returns 0 or 1 (C++20 also has s.contains(20))
    {
        cout << "20 is in the set\n";
    }

    // Smallest and largest elements
    int smallest = *s.begin();   // 10  (O(1))
    int largest  = *s.rbegin();  // 30  (O(1))

    // Binary search on the tree: O(log n)
    auto it1 = s.lower_bound(20); // First element >= 20  -> *it1 == 20
    auto it2 = s.upper_bound(20); // First element >  20  -> *it2 == 30

    if (it1 != s.end()) cout << *it1 << '\n';
    if (it2 != s.end()) cout << *it2 << '\n';

    s.erase(20);                 // Removes 20 -> {10, 30}
}
```

> **Important:** Always use the **member** `s.lower_bound(x)` / `s.find(x)` (`O(log n)`), **NOT** the free function `std::lower_bound(s.begin(), s.end(), x)` (which takes **`O(n)`** because set iterators are bidirectional, not random-access!).

### Descending Order

```cpp
set<int, greater<int>> desc;
desc.insert(10);
desc.insert(30);
desc.insert(20);
// Iterates: 30 20 10
```

---

## Part 2: `std::multiset` (Allows Duplicates)

A **`std::multiset<T>`** works just like `set`, except **duplicates are allowed**.

```cpp
#include <iostream>
#include <set>
using namespace std;

int main()
{
    multiset<int> ms = {10, 20, 20, 20, 30};

    cout << ms.count(20) << '\n';   // 3 (takes O(log n + count)!)

    // Remove ONLY ONE occurrence of 20:
    auto it = ms.find(20);
    if (it != ms.end())
    {
        ms.erase(it);               // {10, 20, 20, 30}
    }

    // Remove ALL occurrences of 20:
    ms.erase(20);                   // {10, 30}
}
```

> **Classic bug:** Calling `ms.erase(x)` removes **every** copy of `x`! When you want to delete just **one** copy, always do `ms.erase(ms.find(x))` (after verifying `it != ms.end()`).

---

## Part 3: `std::map` (Sorted Key-Value Pairs)

A **`std::map<K, V>`** stores unique keys mapped to values, kept sorted by **key**.

```cpp
#include <iostream>
#include <map>
#include <string>
using namespace std;

int main()
{
    map<string, int> freq;

    freq["banana"] = 2;
    freq["apple"]++;             // Default-initializes to 0, then becomes 1
    freq["cherry"] = 5;

    // Iterates in alphabetical key order: apple, banana, cherry
    for (const auto& [word, count] : freq)
    {
        cout << word << ": " << count << '\n';
    }

    // Safe lookup (does NOT insert a new key if missing)
    auto it = freq.find("mango");
    if (it != freq.end())
    {
        cout << it->second << '\n';
    }
    else
    {
        cout << "mango not found\n";
    }

    freq.erase("banana");
}
```

### The `map[key]` Trap!

Using `mp[key]` just to *read* a missing key **silently inserts** `{key, default_value}` into the map!

```cpp
map<int, int> mp;

if (mp[999] == 0) { }   // BUG if unintended: mp now CONTAINS key 999 with value 0!
                        // mp.size() just grew from 0 to 1!

// Correct read-only check:
if (mp.find(999) != mp.end() && mp[999] == 0) { }
// Or (C++20):
if (mp.contains(999) && mp[999] == 0) { }
```

---

## Operations & Time Complexity

| Operation | `set` | `multiset` | `map` |
|---|---|---|---|
| Insert | `O(log n)` | `O(log n)` | `O(log n)` |
| Find / `contains` | `O(log n)` | `O(log n)` | `O(log n)` |
| `count(x)` | `O(log n)` | `O(log n + k)`* | `O(log n)` |
| Erase by key | `O(log n)` | `O(log n + k)`* | `O(log n)` |
| Erase by iterator | `O(1)` amortized | `O(1)` amortized | `O(1)` amortized |
| `lower_bound` / `upper_bound` | `O(log n)` | `O(log n)` | `O(log n)` |
| Min / Max (`*begin()` / `*rbegin()`) | `O(1)` | `O(1)` | `O(1)` |

*\*`k` = number of occurrences of `x`.*

---

## C# ↔ C++ Quick Comparison

| Concept | C# | C++ STL |
|---|---|---|
| Ordered unique set | `SortedSet<T>` | `std::set<T>` |
| Ordered key-value map | `SortedDictionary<K, V>` | `std::map<K, V>` |
| Ordered multiset | (no direct built-in) | `std::multiset<T>` |

---

## Common Pitfalls

1. **No random indexing (`s[i]` doesn't exist).**
   `set` and `map` are trees, not arrays. You cannot jump to the `k`-th element in `O(1)`.
2. **Using `std::lower_bound(s.begin(), s.end(), x)`.**
   That runs in `O(n)` on sets/maps — always call `s.lower_bound(x)`.
3. **`ms.erase(val)` on a `multiset`.**
   Deletes ALL copies of `val`, not just one. Use `auto it = ms.find(val); if (it != ms.end()) ms.erase(it);`.
4. **Reading `mp[key]` when checking existence.**
   Accidentally inserts a default entry and bloats memory/size. Use `find()` or `count()` (or C++20 `contains()`).
5. **Erasing while iterating incorrectly.**
   Capture the next iterator returned by `erase`:
   ```cpp
   for (auto it = s.begin(); it != s.end(); )
   {
       if (*it % 2 == 0) it = s.erase(it);
       else ++it;
   }
   ```

---

## Key Takeaways

```text
• set, multiset, and map use balanced BSTs (Red-Black Trees) — always sorted,
  guaranteed O(log n) worst-case operations.

• Always call member s.lower_bound(x) / s.upper_bound(x) (O(log n)), never
  std::lower_bound(s.begin(), s.end(), x) (O(n)).

• In a multiset, erase(value) deletes ALL copies; erase(find(value)) deletes one.

• Accessing mp[key] inserts a default value if key is missing — use find() for
  read-only checks.

• Choose set/map over unordered versions when you need sorted order, range queries,
  or worst-case O(log n) guarantees.
```

---

# Next Topic

➡️ **Unordered Map & Set** (`5- Unordered Map & Set.md`)
