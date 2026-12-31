# Pair & Tuple

When you need to group two or more values together without declaring a full `struct`, C++ gives you **`std::pair`** and **`std::tuple`**. They are used everywhere in algorithms — coordinates, graph edges, sorting with tie-breakers, and returning multiple values from a function.

- Header for `std::pair`: `#include <utility>` (also pulled in by `<iostream>`, `<map>`, `<vector>`, etc., though including `<utility>` explicitly is good practice)
- Header for `std::tuple`: `#include <tuple>`

---

## Part 1: `std::pair`

A **`std::pair<T1, T2>`** holds exactly two values: **`first`** and **`second`**.

```text
pair<int, string> p = {101, "Alice"};
┌─────────┬──────────┐
│ .first  │ .second  │
│   101   │ "Alice"  │
└─────────┴──────────┘
```

### Creating and Accessing a `pair`

```cpp
#include <iostream>
#include <string>
#include <utility>
using namespace std;

int main()
{
    pair<int, string> p1 = {1, "apple"};       // Brace initialization (cleanest)
    pair<int, string> p2 = make_pair(2, "banana");
    auto p3 = make_pair(3, 4.5);               // Deduced as pair<int, double>

    cout << p1.first << " -> " << p1.second << '\n';

    // C++17 Structured Bindings (readable unpacking!)
    auto [id, name] = p1;
    cout << id << ": " << name << '\n';

    // Modify in place through reference bindings
    auto& [refId, refName] = p1;
    refName = "apricot";
}
```

### Lexicographical Comparison (Huge Advantage!)

Pairs automatically support `==`, `!=`, `<`, `<=`, `>`, `>=` by comparing **`.first` first**, and breaking ties using **`.second`**:

```cpp
pair<int, int> a = {1, 5};
pair<int, int> b = {1, 8};
pair<int, int> c = {2, 0};

// a < b is true  (first ties at 1, then 5 < 8)
// b < c is true  (1 < 2, second is not even checked)
```

This makes sorting by two keys effortless:

```cpp
#include <algorithm>
#include <iostream>
#include <utility>
#include <vector>
using namespace std;

int main()
{
    // (score, name)
    vector<pair<int, string>> students = {
        {90, "Zaid"},
        {95, "Mona"},
        {90, "Ali"}
    };

    sort(students.begin(), students.end());
    // Result: (90, "Ali"), (90, "Zaid"), (95, "Mona")

    for (const auto& [score, name] : students)
    {
        cout << score << " - " << name << '\n';
    }
}
```

### Common Algorithm Uses for `pair`

- **2D coordinates / intervals:** `pair<int, int>` for `{row, col}` or `{start, end}`
- **Weighted graph edges:** `pair<int, int>` for `{neighbor, weight}` (or `{distance, node}` in Dijkstra!)
- **Value + original index:** `pair<int, int>` so you don't lose original positions after sorting
- **Returning two values from a function:**

```cpp
pair<int, int> MinMax(const vector<int>& nums)
{
    int mn = nums[0];
    int mx = nums[0];

    for (int x : nums)
    {
        mn = min(mn, x);
        mx = max(mx, x);
    }

    return {mn, mx};
}
```

---

## Part 2: `std::tuple`

A **`std::tuple<T1, T2, T3, ...>`** generalizes `pair` to **any fixed number of elements** (even 0, 3, 4, or more) of potentially different types.

### Creating and Accessing a `tuple`

```cpp
#include <iostream>
#include <string>
#include <tuple>
using namespace std;

int main()
{
    tuple<int, string, double> t1 = {1, "Cairo", 22.5};
    auto t2 = make_tuple(2, "Alexandria", 20.0);

    // Access by compile-time constant index
    cout << get<0>(t1) << ", " << get<1>(t1) << ", " << get<2>(t1) << '\n';

    // C++17 Structured Bindings (preferred!)
    auto [id, city, temp] = t1;
    cout << city << " is " << temp << "°C\n";

    // Unpack into existing variables (use std::ignore to skip fields)
    int x;
    double y;
    tie(x, ignore, y) = t2;
    cout << x << ", " << y << '\n';
}
```

### Tuple Comparison & Sorting

Just like `pair`, tuples compare **lexicographically from index `0` onward**:

```cpp
// Edge represented as (weight, from, to) — super handy for Kruskal's MST!
vector<tuple<int, int, int>> edges = {
    {5, 0, 1},
    {2, 1, 2},
    {2, 0, 2}
};

sort(edges.begin(), edges.end());
// Result: (2, 0, 2), (2, 1, 2), (5, 0, 1)

for (const auto& [weight, u, v] : edges)
{
    cout << u << " --(" << weight << ")--> " << v << '\n';
}
```

---

## `pair` vs `tuple` vs `struct`

| Feature | `std::pair` | `std::tuple` | Custom `struct` |
|---|---|---|---|
| Number of fields | Always `2` | Any fixed count | Any count |
| Field names | `.first`, `.second` | Positional (`get<0>`) or structured binding | Descriptive (`edge.weight`, `edge.to`) |
| Auto comparison (`<`, `==`) | Built-in | Built-in | Write operator (or `tie`) |
| Best for | Quick 2-value grouping, maps, intervals | Quick 3+ sorting keys or multi-return | Production code & readability |

> **Tip:** Inside a custom `struct`, you can get free lexicographical comparison in one line using `std::tie`:
> ```cpp
> struct Edge
> {
>     int weight, u, v;
>     bool operator<(const Edge& other) const
>     {
>         return tie(weight, u, v) < tie(other.weight, other.u, other.v);
>     }
> };
> ```

---

## Time Complexity

Creating, reading, writing, and swapping a `pair` or `tuple` all take **`O(1)`** (plus the cost of copying/moving the types inside — e.g., copying a `string` costs `O(len)`).

---

## Common Pitfalls

1. **Dynamic index in `get<i>(t)`:**
   `std::get<index>(t)` requires a **compile-time constant** — a loop variable `for (int i = 0; ...)` will not compile.
2. **Putting `pair` directly into `unordered_map` / `unordered_set`:**
   C++ does **not** provide a default `std::hash` for `std::pair` or `std::tuple`. You must either use `map`/`set` or supply a custom hash function.
3. **Deep nesting readability:**
   `pair<int, pair<int, int>>` is hard to read — prefer `tuple<int, int, int>` or a named `struct`.
4. **Forgetting `&` in structured bindings inside loops:**
   `for (auto [k, v] : items)` copies every pair/tuple! Use `for (const auto& [k, v] : items)` for read-only iteration.

---

## Key Takeaways

```text
• std::pair holds 2 values (.first, .second); std::tuple holds any fixed number.

• Both compare lexicographically left-to-right, making multi-key sorting trivial.

• Prefer C++17 structured bindings (auto [a, b] = p) for clean, readable code.

• Use std::tie with std::ignore to unpack selectively or write quick comparators.

• When fields need meaningful names (beyond 2–3 quick values), prefer a struct.
```

---

# Next Topic

➡️ **Stack & Queue** (`3- Stack & Queue.md`)
