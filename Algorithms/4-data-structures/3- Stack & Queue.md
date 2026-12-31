# Stack & Queue (Under the Hood)

In `3-cpp-stl/3- Stack & Queue.md`, we learned *how to use* `std::stack`, `std::queue`, and `std::deque`. Here, we focus on **how they are implemented internally** and the design patterns built on top of them.

---

## Part 1: Stack (LIFO — Last In, First Out)

A stack supports operations at **one end only** (the **top**): `push`, `pop`, `peek/top`.

### Implementation 1: Dynamic Array (Preferred!)

Using the **end** of a dynamic array as the top gives **`O(1)`** push/pop (amortized) with **excellent cache locality**:

```cpp
#include <stdexcept>
#include <vector>
using namespace std;

template <typename T>
class ArrayStack
{
    vector<T> data;

public:
    void push(const T& value) { data.push_back(value); }

    void pop()
    {
        if (data.empty()) throw underflow_error("Stack is empty");
        data.pop_back();
    }

    const T& top() const
    {
        if (data.empty()) throw underflow_error("Stack is empty");
        return data.back();
    }

    bool empty() const { return data.empty(); }
    size_t size() const { return data.size(); }
};
```

### Implementation 2: Singly Linked List

Treat **`head`** as the **top**:
- `push`: insert new node at `head` → **`O(1)`** worst-case (never resizes!)
- `pop`: remove `head` → **`O(1)`** worst-case
- Trade-off: extra pointer memory per node and worse cache performance.

### Key Stack Pattern: Monotonic Stack

A **monotonic stack** keeps its elements strictly increasing or decreasing by popping elements that violate the order before pushing. It solves **"Next Greater Element"**, **"Daily Temperatures"**, and **"Largest Rectangle in Histogram"** in **`O(n)`** instead of `O(n²)`!

*(Each element is pushed once and popped at most once → `O(n)` total work.)*

---

## Part 2: Queue (FIFO — First In, First Out)

Elements enter at the **rear (back)** and leave from the **front**.

### Why a Naive Array Queue Fails

If you append at the back and call `erase(begin())` at the front, dequeuing costs **`O(n)`** every time due to shifting!
And if you simply advance a `front` index without wrapping around, all the empty slots at the front are wasted forever.

### Solution: Circular Buffer (Ring Buffer)

Wrap `front` and `rear` around using **modulo `% capacity`**!

```text
capacity = 5, front = 3, rear = 1, size = 3

Index:   0     1     2     3     4
       ┌─────┬─────┬─────┬─────┬─────┐
       │ 50  │ --  │ --  │ 30  │ 40  │
       └─────┴─────┴─────┴─────┴─────┘
               ▲           ▲
              rear       front
Order in queue: 30 -> 40 -> 50
Next enqueue writes at rear (1), then rear = (1 + 1) % 5 = 2.
Next dequeue reads front (3), then front = (3 + 1) % 5 = 4.
```

```cpp
#include <stdexcept>
#include <vector>
using namespace std;

template <typename T>
class CircularQueue
{
    vector<T> data;
    size_t head = 0;
    size_t tail = 0;
    size_t count = 0;

public:
    explicit CircularQueue(size_t capacity) : data(capacity) {}

    bool push(const T& value)
    {
        if (count == data.size()) return false;   // Queue full
        data[tail] = value;
        tail = (tail + 1) % data.size();
        count++;
        return true;
    }

    void pop()
    {
        if (count == 0) throw underflow_error("Queue is empty");
        head = (head + 1) % data.size();
        count--;
    }

    const T& front() const
    {
        if (count == 0) throw underflow_error("Queue is empty");
        return data[head];
    }

    bool empty() const { return count == 0; }
    size_t size() const { return count; }
};
```

- Every operation (`push`, `pop`, `front`, `empty`, `size`) is strictly **`O(1)`** with zero shifting!

### Linked-List Queue

Keep both a `head` (dequeue here) and a `tail` (enqueue here) pointer:
- Both `push` and `pop` are **`O(1)`** worst-case with unbounded size.
- Just remember: when popping the **last** node, set **`tail = nullptr`** too!

---

## Classic Interview Trick: Queue Using Two Stacks

Use an **`in`** stack (for pushes) and an **`out`** stack (for pops). When `out` is empty, pour everything from `in` into `out` — reversing the LIFO order twice yields **FIFO**!

```text
push(1), push(2), push(3):   in = [1, 2, 3], out = []
pop() -> pour in to out:     in = [],        out = [3, 2, 1] -> pop 1!
pop():                       in = [],        out = [3, 2]    -> pop 2!
```

Each element is pushed to `in` once, moved to `out` once, and popped from `out` once → **`O(1)` amortized** per operation!

---

## Summary: Implementation Trade-offs

| Structure | Best Backing | Time (push/pop) | Space |
|---|---|---|---|
| Stack | Dynamic array (`vector`) | `O(1)` amortized | `O(n)` |
| Stack | Linked list | `O(1)` worst-case | `O(n)` + pointer/node |
| Queue (fixed cap) | Circular array buffer | **`O(1)`** worst-case | `O(capacity)` |
| Queue (dynamic) | Chunked array (`deque`) or Linked list | **`O(1)`** | `O(n)` |

---

## Common Pitfalls

- **Dequeuing from the front of a `vector` (`erase(begin())`)** — hidden `O(n)` bug!
- **Forgetting to update `tail = nullptr`** when popping the last node of a linked-list queue.
- **Forgetting modulo wrap-around** (`% capacity`) in a circular buffer.
- **Confusing LIFO vs FIFO** — DFS uses a **Stack** (explicit or call stack); BFS uses a **Queue**.

---

## Key Takeaways

```text
• Back a stack with a dynamic array end (or linked list head) for O(1) ops.

• Back a queue with a circular buffer (ring buffer) or head+tail linked list
  to avoid O(n) front-shifting.

• Two stacks can simulate a queue in O(1) amortized time.

• Stacks power recursion, DFS, parentheses matching, and monotonic stack patterns.
• Queues power BFS, level-order traversal, buffering, and task scheduling.
```

---

# Next Topic

➡️ **Hash Table** (`4- Hash Table.md`)
