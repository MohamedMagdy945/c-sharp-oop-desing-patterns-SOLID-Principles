# Stack, Queue & Deque

These three linear containers restrict *where* elements can be inserted and removed, matching specific algorithmic patterns like matching brackets, undo history, BFS, and sliding window maximum.

- `#include <stack>`
- `#include <queue>`
- `#include <deque>`

---

## Part 1: `std::stack` (LIFO)

A **stack** follows **Last In, First Out (LIFO)** — like a stack of plates. You only ever interact with the **top**.

```text
push(30) ──┐   ┌── pop() / top() = 30
           ▼   │
          ┌────┐
          │ 30 │  ← top
          ├────┤
          │ 20 │
          ├────┤
          │ 10 │
          └────┘
```

### Example

```cpp
#include <iostream>
#include <stack>
using namespace std;

int main()
{
    stack<int> st;

    st.push(10);
    st.push(20);
    st.push(30);

    cout << st.top() << '\n';    // 30
    st.pop();                    // Removes 30 (returns void!)
    cout << st.top() << '\n';    // 20
    cout << st.size() << '\n';   // 2
    cout << st.empty() << '\n';  // 0 (false)
}
```

### Classic Use Case: Valid Parentheses

```cpp
#include <stack>
#include <string>
using namespace std;

bool IsValidParentheses(const string& s)
{
    stack<char> st;

    for (char ch : s)
    {
        if (ch == '(' || ch == '[' || ch == '{')
        {
            st.push(ch);
        }
        else
        {
            if (st.empty()) return false;

            char top = st.top();
            st.pop();

            if ((ch == ')' && top != '(') ||
                (ch == ']' && top != '[') ||
                (ch == '}' && top != '{'))
            {
                return false;
            }
        }
    }

    return st.empty();
}
```

- **Time Complexity:** `O(n)`
- **Space Complexity:** `O(n)`

Other common stack patterns: undo/redo, DFS (iterative), postfix expression evaluation, and **monotonic stack** (next greater/smaller element).

---

## Part 2: `std::queue` (FIFO)

A **queue** follows **First In, First Out (FIFO)** — like people standing in a line. Elements enter at the **back** and leave from the **front**.

```text
             ┌────┬────┬────┐
pop()/front  │ 10 │ 20 │ 30 │ ◄── push(40) (back)
   ◄─────────└────┴────┴────┘
```

### Example

```cpp
#include <iostream>
#include <queue>
using namespace std;

int main()
{
    queue<int> q;

    q.push(10);
    q.push(20);
    q.push(30);

    cout << q.front() << '\n';   // 10
    cout << q.back() << '\n';    // 30
    q.pop();                     // Removes 10 (returns void!)
    cout << q.front() << '\n';   // 20
}
```

Common queue patterns: **Breadth-First Search (BFS)**, shortest path in unweighted graphs, level-order tree traversal, and task scheduling.

---

## Part 3: `std::deque` (Double-Ended Queue)

A **`std::deque<T>`** supports **`O(1)`** insertion and removal at **both ends**, **AND** `O(1)` random access by index (`dq[i]`).

```text
push_front / pop_front        push_back / pop_back
        ◄──► ┌────┬────┬────┬────┐ ◄──►
             │ 10 │ 20 │ 30 │ 40 │
             └────┴────┴────┴────┘
               0    1    2    3
```

### Example

```cpp
#include <deque>
#include <iostream>
using namespace std;

int main()
{
    deque<int> dq;

    dq.push_back(20);            // {20}
    dq.push_front(10);           // {10, 20}
    dq.push_back(30);            // {10, 20, 30}

    cout << dq[1] << '\n';       // 20 (O(1) random access!)
    cout << dq.front() << '\n';  // 10
    cout << dq.back() << '\n';   // 30

    dq.pop_front();              // {20, 30}
    dq.pop_back();               // {20}
}
```

Common deque patterns: **monotonic deque** (Sliding Window Maximum in `O(n)`), **0-1 BFS** (shortest path with edge weights `0` and `1`), and palindrome checks from both ends.

> Behind the scenes, `std::stack` and `std::queue` are *container adapters* built on top of `std::deque` by default.

---

## Operations & Time Complexity

| Container | Access | Insert | Remove | Random Access |
|---|---|---|---|---|
| `std::stack` | `top()` `O(1)` | `push()` `O(1)` | `pop()` `O(1)` | No |
| `std::queue` | `front()`, `back()` `O(1)` | `push()` `O(1)` | `pop()` `O(1)` | No |
| `std::deque` | `front()`, `back()` `O(1)` | `push_front/back()` `O(1)` | `pop_front/back()` `O(1)` | `dq[i]` `O(1)` |

All three support `size()` and `empty()` in `O(1)`.

---

## C# ↔ C++ Quick Comparison

| Concept | C# | C++ STL |
|---|---|---|
| Stack | `Stack<T>` (`Push`, `Pop()`, `Peek`) | `std::stack<T>` (`push`, `pop()`, `top`) |
| Queue | `Queue<T>` (`Enqueue`, `Dequeue()`, `Peek`) | `std::queue<T>` (`push`, `pop()`, `front`) |
| Double-ended queue | `LinkedList<T>` (no index access) | `std::deque<T>` (with `O(1)` indexing) |

---

## Common Pitfalls

1. **`pop()` returns `void` in C++ STL!**
   Unlike C# (`int x = st.Pop();`), in C++ you must read first, then pop:
   ```cpp
   int x = st.top();
   st.pop();
   ```
   (Same for `q.front(); q.pop();`.)
2. **Calling `top()`, `front()`, `back()`, or `pop()` on an empty container.**
   This is **Undefined Behavior** (usually a crash/segfault). Always guard with `if (!st.empty())`.
3. **No direct iteration or `.clear()` on `stack` / `queue`.**
   They intentionally hide internal elements. To empty a stack/queue, pop in a `while (!st.empty())` loop or assign an empty one (`st = {};`). If you need iteration or indexing, use `std::vector` (as a stack) or `std::deque`.

---

## Key Takeaways

```text
• stack (LIFO): O(1) push, pop, top — ideal for brackets, DFS, monotonic stack.

• queue (FIFO): O(1) push, pop, front, back — ideal for BFS and scheduling.

• deque: O(1) push/pop at both ends + O(1) indexing — ideal for sliding window
  maximum and 0-1 BFS.

• Always read top()/front() BEFORE calling pop() — pop() returns void!

• Never call top(), front(), back(), or pop() without checking !empty().
```

---

# Next Topic

➡️ **Set & Map** (`4- Set & Map.md`)
