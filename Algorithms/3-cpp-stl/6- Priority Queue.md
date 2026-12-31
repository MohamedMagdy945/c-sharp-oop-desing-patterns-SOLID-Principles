# Priority Queue

A **`std::priority_queue`** is a container adapter implemented as a **Binary Heap** (stored inside a `std::vector` by default). It always gives you instant **`O(1)`** access to the **highest-priority element** (the maximum by default), while inserting or removing takes **`O(log n)`**.

- Header: `#include <queue>`

```text
Max-Heap (default std::priority_queue<int>)
             [50]       ← top() is ALWAYS the largest
            /    \
         [30]    [40]
        /  \     /
     [10] [20] [15]
```

> **C# vs C++ Default Warning:**
> In C#, `PriorityQueue<TElement, TPriority>` is a **min-heap** by default.
> In C++, `std::priority_queue<T>` is a **max-heap** by default!

---

## Part 1: Max-Heap (Default)

```cpp
#include <iostream>
#include <queue>
using namespace std;

int main()
{
    priority_queue<int> pq;

    pq.push(20);
    pq.push(50);
    pq.push(10);
    pq.push(40);

    // Pops in descending order: 50 40 20 10
    while (!pq.empty())
    {
        cout << pq.top() << ' ';
        pq.pop();               // Returns void! Read top() first.
    }
    cout << '\n';
}
```

---

## Part 2: Min-Heap

To get the **smallest** element at the top, pass the underlying container (`vector<T>`) and `greater<T>` as template arguments:

```cpp
#include <functional>
#include <iostream>
#include <queue>
#include <vector>
using namespace std;

int main()
{
    priority_queue<int, vector<int>, greater<int>> minPq;

    minPq.push(20);
    minPq.push(50);
    minPq.push(10);
    minPq.push(40);

    // Pops in ascending order: 10 20 40 50
    while (!minPq.empty())
    {
        cout << minPq.top() << ' ';
        minPq.pop();
    }
    cout << '\n';
}
```

> **Quick trick for integers (avoid overflow edge cases!):**
> Many people push `-x` into a max-heap to simulate a min-heap — that works for small values, **but breaks on `INT_MIN`** (`-INT_MIN` overflows!). Prefer the explicit `greater<int>` syntax.

---

## Part 3: Priority Queue with `pair` (Dijkstra Pattern!)

When storing `pair<distance, node>` in a min-heap, comparisons automatically order by **`distance` first**, then `node`:

```cpp
using State = pair<int, int>;   // {distance, node}
priority_queue<State, vector<State>, greater<State>> pq;

pq.push({10, 2});
pq.push({4, 5});
pq.push({4, 1});

auto [dist, node] = pq.top();   // {4, 1} — smallest distance first!
pq.pop();
```

---

## Part 4: Custom Comparator

A `priority_queue` comparator answers: **"Does `a` have LOWER priority than `b`?"**

Notice that this is the **opposite intuition** from `std::sort`!
- `a < b` (default `std::less`) → smaller elements sink down → **largest rises to `top()` (max-heap)**.
- `a > b` (`std::greater`) → larger elements sink down → **smallest rises to `top()` (min-heap)**.

```cpp
#include <iostream>
#include <queue>
#include <string>
#include <vector>
using namespace std;

struct Task
{
    string name;
    int priority;
    int order;
};

struct CompareTask
{
    // Higher priority comes first; if tied, earlier order comes first
    bool operator()(const Task& a, const Task& b) const
    {
        if (a.priority != b.priority)
        {
            return a.priority < b.priority;   // Lower priority sinks
        }
        return a.order > b.order;             // Larger (later) order sinks
    }
};

int main()
{
    priority_queue<Task, vector<Task>, CompareTask> pq;
    pq.push({"Email", 2, 1});
    pq.push({"Hotfix", 5, 2});
    pq.push({"Alert", 5, 1});

    // Pops: Alert (5,1), Hotfix (5,2), Email (2,1)
    while (!pq.empty())
    {
        cout << pq.top().name << '\n';
        pq.pop();
    }
}
```

---

## Operations & Time Complexity

| Operation | Code | Time Complexity |
|---|---|---|
| Peek top (max or min) | `pq.top()` | `O(1)` |
| Insert element | `pq.push(x)` / `pq.emplace(...)` | `O(log n)` |
| Remove top element | `pq.pop()` | `O(log n)` |
| Build from existing range | `priority_queue<int> pq(v.begin(), v.end())` | **`O(n)`** |
| Size / empty check | `pq.size()` / `pq.empty()` | `O(1)` |

> Building a heap from a vector range `priority_queue<int> pq(v.begin(), v.end())` runs in **`O(n)`** (via Floyd's heapify), faster than calling `push` `n` times (`O(n log n)`).

---

## Classic Example: Kth Largest Element

Maintain a **min-heap of size `k`**. At the end, its top is the `k`-th largest element!

```cpp
#include <functional>
#include <queue>
#include <vector>
using namespace std;

int KthLargest(const vector<int>& nums, int k)
{
    priority_queue<int, vector<int>, greater<int>> minPq;

    for (int x : nums)
    {
        minPq.push(x);

        if (static_cast<int>(minPq.size()) > k)
        {
            minPq.pop();        // Discard the smallest; keep top k largest
        }
    }

    return minPq.top();
}
```

- **Time Complexity:** `O(n log k)` (much better than sorting `O(n log n)` when `k ≪ n`!)
- **Space Complexity:** `O(k)`

---

## `priority_queue` vs `set` / `multiset`

| Need | Best Choice | Why |
|---|---|---|
| Only need max (or min), push & pop | `priority_queue` | Lower constant factor, cache-friendly vector backing |
| Need **both** min and max | `set` / `multiset` | `*begin()` and `*rbegin()` are both `O(1)` |
| Need to delete an arbitrary element by value | `set` / `multiset` | `priority_queue` has no `erase(val)` |
| Dijkstra / Prim / Huffman / Top-K | `priority_queue` | Industry-standard, fast |

---

## Common Pitfalls

1. **Forgetting C++ defaults to a max-heap.**
   If you need the smallest value first, explicitly write `priority_queue<T, vector<T>, greater<T>>`.
2. **Reversed comparator mental model.**
   Return `true` when `a` should be **below** `b` (pushed deeper, popped later).
3. **Calling `top()` or `pop()` on an empty queue.**
   Undefined Behavior — always check `!pq.empty()`.
4. **No iteration and no arbitrary deletion.**
   If you need to update a priority in place (like in Dijkstra), simply push the new pair and ignore outdated entries when popped.
5. **Negating values for a min-heap can overflow.**
   `-INT_MIN` is undefined behavior in signed 32-bit `int`. Always prefer `greater<int>`.

---

## Key Takeaways

```text
• std::priority_queue is a Binary Heap — MAX-heap by default in C++.

• Min-heap syntax: priority_queue<T, vector<T>, greater<T>> pq;

• top() is O(1); push() and pop() are O(log n); range construction is O(n).

• Custom comparator returns true if the first argument has LOWER priority
  (opposite of std::sort's visual ordering).

• Use priority_queue for Top-K, Kth largest, Dijkstra, scheduling, and merging
  sorted streams. Use multiset if you need both min and max or arbitrary erase.
```

---

# Next Topic

➡️ **STL Algorithms** (`7- STL Algorithms.md`)
