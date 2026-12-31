# STL Algorithms

The C++ Standard Template Library provides dozens of battle-tested, generic algorithms in **`<algorithm>`** and **`<numeric>`**. They operate on **half-open iterator ranges `[first, last)`** — meaning `first` is **included** and `last` is **excluded**.

- `#include <algorithm>` — sorting, searching, reversing, min/max, permutations, etc.
- `#include <numeric>` — `accumulate`, `iota`, `gcd`, `lcm`, `partial_sum`

```text
vector<int> v = {10, 20, 30, 40, 50};
                  ↑                   ↑
               v.begin()           v.end()  (one past the last element!)
               [included]          [excluded]
```

> Subrange example: `sort(v.begin() + 1, v.begin() + 4)` sorts indices **`1, 2, 3`** only (stops before index `4`).

---

## 1. Sorting (`sort` & `stable_sort`)

- `std::sort` uses **Introsort** (QuickSort + HeapSort + InsertionSort): **`O(n log n)`** worst-case.
- `std::stable_sort` preserves the relative order of equal elements: **`O(n log n)`** (uses `O(n)` extra memory).

```cpp
#include <algorithm>
#include <iostream>
#include <vector>
using namespace std;

int main()
{
    vector<int> v = {5, 1, 4, 2, 8};

    // Ascending (default)
    sort(v.begin(), v.end());                       // {1, 2, 4, 5, 8}

    // Descending
    sort(v.begin(), v.end(), greater<int>());       // {8, 5, 4, 2, 1}
    // Or using reverse iterators:
    sort(v.rbegin(), v.rend());                     // {8, 5, 4, 2, 1}

    // Custom lambda comparator (sort by absolute value, then by value)
    vector<int> mixed = {-3, 1, 3, -1, 2};
    sort(mixed.begin(), mixed.end(), [](int a, int b)
    {
        if (abs(a) != abs(b)) return abs(a) < abs(b);
        return a < b;
    });
    // Result: {-1, 1, 2, -3, 3}
}
```

> **Strict Weak Ordering Rule (Critical!):**
> A comparator **must return `false` when `a == b`**!
> Always use `<` or `>`, **never `<=` or `>=`**, or `std::sort` can crash with undefined behavior.

---

## 2. Binary Search (`binary_search`, `lower_bound`, `upper_bound`)

**Prerequisite:** The range **must already be sorted**!

```text
Sorted vector:  { 10,  20,  20,  20,  30,  40 }
Index:             0    1    2    3    4    5
                        ↑              ↑
              lower_bound(20)     upper_bound(20)
              (first >= 20)       (first > 20)
```

```cpp
#include <algorithm>
#include <iostream>
#include <vector>
using namespace std;

int main()
{
    vector<int> v = {10, 20, 20, 20, 30, 40};

    bool found = binary_search(v.begin(), v.end(), 20);  // true

    auto lb = lower_bound(v.begin(), v.end(), 20);       // Iterator to index 1
    auto ub = upper_bound(v.begin(), v.end(), 20);       // Iterator to index 4

    int firstIdx = lb - v.begin();                       // 1
    int afterIdx = ub - v.begin();                       // 4
    int freqOf20 = ub - lb;                              // 3 occurrences!

    // Last element <= 25:
    auto it = upper_bound(v.begin(), v.end(), 25);
    if (it != v.begin())
    {
        --it;
        cout << "Last <= 25 is " << *it << '\n';         // 20
    }
}
```

- **Time Complexity:** **`O(log n)`** on random-access containers (`vector`, `string`, arrays).
- Always check `it != v.end()` before dereferencing `*it`!

---

## 3. Min, Max, Sum & Prefix (`min_element`, `accumulate`, `iota`)

```cpp
#include <algorithm>
#include <iostream>
#include <numeric>
#include <vector>
using namespace std;

int main()
{
    vector<int> v = {3, 7, 2, 9, 5};

    int mn = *min_element(v.begin(), v.end());           // 2
    int mx = *max_element(v.begin(), v.end());           // 9
    int mxIdx = max_element(v.begin(), v.end()) - v.begin(); // 3

    // Sum — ALWAYS use 0LL when sum can exceed 32-bit int!
    long long total = accumulate(v.begin(), v.end(), 0LL);   // 26

    // Fill with 1, 2, 3, 4, 5
    vector<int> seq(5);
    iota(seq.begin(), seq.end(), 1);                     // {1, 2, 3, 4, 5}

    // Prefix sum array (in-place or into another vector)
    vector<int> prefix(seq.size());
    partial_sum(seq.begin(), seq.end(), prefix.begin()); // {1, 3, 6, 10, 15}

    // C++17 built-in GCD and LCM
    int g = gcd(12, 18);                                 // 6
    int l = lcm(12, 18);                                 // 36
}
```

---

## 4. Rearranging & Deduplicating (`reverse`, `rotate`, `unique`)

```cpp
#include <algorithm>
#include <vector>
using namespace std;

int main()
{
    vector<int> v = {3, 1, 2, 3, 2, 4, 1};

    // Reverse in place: O(n)
    reverse(v.begin(), v.end());

    // Remove duplicates (Sort -> unique -> erase idiom!)
    sort(v.begin(), v.end());                            // {1, 1, 2, 2, 3, 3, 4}
    auto newEnd = unique(v.begin(), v.end());            // Moves uniques to front
    v.erase(newEnd, v.end());                            // Shrinks vector -> {1, 2, 3, 4}

    // Left-rotate by 1 position: {2, 3, 4, 1}
    rotate(v.begin(), v.begin() + 1, v.end());

    // Generate all permutations in lexicographical order
    vector<int> p = {1, 2, 3};
    sort(p.begin(), p.end());
    do
    {
        // Use current permutation p (3! = 6 permutations total)
    } while (next_permutation(p.begin(), p.end()));
}
```

> **Note:** `std::unique` only removes **consecutive** duplicates and does **not** resize the vector. Always `sort` first (if removing all duplicates) and finish with `v.erase(...)`.

---

## 5. Searching, Counting & Predicates

```cpp
#include <algorithm>
#include <vector>
using namespace std;

int main()
{
    vector<int> v = {2, 4, 7, 4, 8};

    int cnt = count(v.begin(), v.end(), 4);                          // 2
    int evens = count_if(v.begin(), v.end(), [](int x) { return x % 2 == 0; }); // 4

    auto it = find(v.begin(), v.end(), 7);                           // Iterator to index 2
    bool hasOdd = any_of(v.begin(), v.end(), [](int x) { return x % 2 != 0; }); // true
    bool allPos = all_of(v.begin(), v.end(), [](int x) { return x > 0; });      // true
    bool noNeg  = none_of(v.begin(), v.end(), [](int x) { return x < 0; });     // true

    // Remove all occurrences of 4 (erase-remove idiom)
    v.erase(remove(v.begin(), v.end(), 4), v.end());                 // {2, 7, 8}

    // Partial sort / find Kth element in O(n) average!
    vector<int> a = {9, 1, 5, 3, 7};
    nth_element(a.begin(), a.begin() + 2, a.end());
    // a[2] is now the true sorted element at index 2 (median = 5)!
}
```

---

## Quick Reference Cheat Sheet

| Algorithm | Header | What It Does | Time Complexity |
|---|---|---|---|
| `sort(b, e, cmp)` | `<algorithm>` | Sort range | `O(n log n)` |
| `stable_sort(b, e, cmp)` | `<algorithm>` | Sort preserving equal order | `O(n log n)` |
| `nth_element(b, m, e)` | `<algorithm>` | Place `m`-th smallest at `m` | `O(n)` avg |
| `binary_search(b, e, x)` | `<algorithm>` | Check if `x` exists (sorted) | `O(log n)` |
| `lower_bound(b, e, x)` | `<algorithm>` | First element `>= x` (sorted) | `O(log n)` |
| `upper_bound(b, e, x)` | `<algorithm>` | First element `> x` (sorted) | `O(log n)` |
| `reverse(b, e)` | `<algorithm>` | Reverse range in place | `O(n)` |
| `min_element` / `max_element` | `<algorithm>` | Iterator to min / max | `O(n)` |
| `count` / `count_if` | `<algorithm>` | Count matching elements | `O(n)` |
| `find` / `find_if` | `<algorithm>` | First matching iterator | `O(n)` |
| `unique` + `erase` | `<algorithm>` | Remove consecutive duplicates | `O(n)` |
| `remove` + `erase` | `<algorithm>` | Delete matching values | `O(n)` |
| `next_permutation(b, e)` | `<algorithm>` | Next lexicographical permutation | `O(n)` per call |
| `accumulate(b, e, init)` | `<numeric>` | Sum / fold elements | `O(n)` |
| `partial_sum(b, e, out)` | `<numeric>` | Compute prefix sums | `O(n)` |
| `iota(b, e, start)` | `<numeric>` | Fill with `start, start+1, ...` | `O(n)` |
| `gcd(a, b)` / `lcm(a, b)` | `<numeric>` | Greatest common divisor / LCM | `O(log(min(a,b)))` |

---

## Common Pitfalls

1. **Using `<=` or `>=` in a `sort` comparator.**
   Violates strict weak ordering and causes crashes/UB. Always return strict `<` or `>`.
2. **Overflow in `accumulate(v.begin(), v.end(), 0)`.**
   The type of the initial value sets the accumulator type! Pass **`0LL`** for `long long` sums.
3. **Calling `binary_search` / `lower_bound` / `upper_bound` on unsorted data.**
   Silently returns wrong answers.
4. **Calling `std::lower_bound` on a `std::set` or `std::map`.**
   Runs in `O(n)` instead of `O(log n)` — use the member method `s.lower_bound(x)`.
5. **Forgetting `.erase(...)` after `unique` or `remove`.**
   Those algorithms only shift elements forward; the vector's `size()` stays unchanged until you call `erase`.
6. **Dereferencing `v.end()` after `find` / `lower_bound`.**
   Always guard with `if (it != v.end())`.

---

## Key Takeaways

```text
• STL algorithms operate on half-open ranges [begin, end).

• sort + unique + erase deduplicates a vector; remove + erase filters it.

• lower_bound finds first >= x; upper_bound finds first > x; their difference
  counts occurrences of x in a sorted array in O(log n).

• Watch accumulator types: use accumulate(..., 0LL) to avoid 32-bit overflow.

• Never use <= or >= inside a sort comparator (must be strict weak ordering).

• Prefer nth_element for O(n) average median / Kth-element selection.
```

---

# Next Section

➡️ **Data Structures** (`4-data-structures/1- Arrays.md`)
