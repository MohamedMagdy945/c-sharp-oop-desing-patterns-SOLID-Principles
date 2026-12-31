# Linked List

A **linked list** stores elements in separate **nodes** scattered across memory. Each node holds a value and a pointer to the next node.

Unlike arrays, elements do **not** sit side by side — which makes inserting/deleting at a known node **`O(1)`**, at the cost of losing `O(1)` random index access.

---

## Types of Linked Lists

### 1. Singly Linked List

Each node points only to the **next** node.

```text
head
 │
 ▼
[10 | •] ──► [20 | •] ──► [30 | •] ──► nullptr
```

### 2. Doubly Linked List

Each node stores both **`prev`** and **`next`** pointers — allows moving both directions and `O(1)` deletion when you already hold a pointer to the node. *(C++'s `std::list` and C#'s `LinkedList<T>` are doubly linked lists.)*

```text
nullptr ◄── [• | 10 | •] ◄──► [• | 20 | •] ◄──► [• | 30 | •] ──► nullptr
              ▲                                   ▲
             head                                tail
```

### 3. Circular Linked List

The last node's `next` points back to `head` instead of `nullptr`.

---

## Array vs Linked List

| Operation | Array / `vector` | Singly Linked List | Doubly Linked List |
|---|---|---|---|
| Access `k`-th element | **`O(1)`** | `O(n)` | `O(n)` |
| Insert / delete at **head** | `O(n)` | **`O(1)`** | **`O(1)`** |
| Insert / delete at **tail** | `O(1)` amortized | `O(1)` w/ tail (delete `O(n)`) | **`O(1)`** w/ tail |
| Delete a **given node pointer** | `O(n)` (shift) | `O(n)` (need `prev`) | **`O(1)`** |
| Extra memory per element | None | 1 pointer | 2 pointers |
| Cache locality | **Excellent** | Poor (pointer chasing) | Poor |

> In real-world software, **`vector` / arrays almost always beat linked lists** for general lists because of cache locality and zero pointer overhead. Linked lists shine in specific cases like **LRU caches** (doubly linked list + hash map), adjacency lists, and interview pointer problems.

---

## Node Definition & Core Operations (C++)

```cpp
#include <iostream>
using namespace std;

struct Node
{
    int val;
    Node* next;

    explicit Node(int v, Node* n = nullptr) : val(v), next(n) {}
};

// Insert at front: O(1)
Node* PushFront(Node* head, int val)
{
    return new Node(val, head);
}

// Search for target value: O(n)
Node* Find(Node* head, int target)
{
    Node* curr = head;
    while (curr != nullptr)
    {
        if (curr->val == target) return curr;
        curr = curr->next;
    }
    return nullptr;
}

// Delete first occurrence of target: O(n)
Node* DeleteValue(Node* head, int target)
{
    Node dummy(0, head);   // Dummy node handles deleting head cleanly!
    Node* prev = &dummy;

    while (prev->next != nullptr)
    {
        if (prev->next->val == target)
        {
            Node* toDelete = prev->next;
            prev->next = toDelete->next;
            delete toDelete;
            break;
        }
        prev = prev->next;
    }

    return dummy.next;
}
```

---

## 3 Essential Linked List Patterns

### 1. The Dummy (Sentinel) Node

Handling the `head` node as a special case causes bugs. Creating a temporary `Node dummy(0, head)` placed *before* `head` makes inserting/deleting at the front identical to anywhere else — then simply `return dummy.next;`.

### 2. Reverse a Linked List In-Place (`O(n)` time, `O(1)` space)

Track three pointers: `prev`, `curr`, and `next`:

```text
Before:  nullptr   [1] ──► [2] ──► [3] ──► nullptr
           ▲        ▲
          prev     curr

Step 1:  save next = [2], point [1]->next = prev, advance both
After:   nullptr ◄── [1]   [2] ──► [3] ──► nullptr
                      ▲     ▲
                     prev  curr
```

```cpp
Node* ReverseList(Node* head)
{
    Node* prev = nullptr;
    Node* curr = head;

    while (curr != nullptr)
    {
        Node* next = curr->next;   // Save next BEFORE breaking link!
        curr->next = prev;         // Reverse pointer
        prev = curr;               // Advance prev
        curr = next;               // Advance curr
    }

    return prev;                   // New head
}
```

### 3. Fast & Slow Pointers (Tortoise & Hare)

Move `slow` by **1 step** and `fast` by **2 steps**.

- **Find the middle node:** when `fast` reaches the end, `slow` is at the middle!
- **Detect a cycle (Floyd's Algorithm):** if there is a cycle, `fast` eventually laps `slow` and they meet (`slow == fast`).

```cpp
bool HasCycle(Node* head)
{
    Node* slow = head;
    Node* fast = head;

    while (fast != nullptr && fast->next != nullptr)
    {
        slow = slow->next;
        fast = fast->next->next;

        if (slow == fast)
        {
            return true;
        }
    }

    return false;
}
```

- **Time:** `O(n)` | **Space:** `O(1)`

---

## Common Pitfalls & Edge Cases

1. **Null pointer dereference (`nullptr->next`):**
   Always check `fast != nullptr && fast->next != nullptr` before writing `fast->next->next`.
2. **Overwriting `curr->next` before saving it:**
   Always store `Node* next = curr->next;` first, or you lose the rest of the list!
3. **Edge cases to test every time:**
   - Empty list (`head == nullptr`)
   - Single-node list (`head->next == nullptr`)
   - Two-node list
   - Operation targeting the `head` or the `tail`
   - List containing a cycle (causes infinite loops if unchecked)
4. **Memory leaks in manual C++ implementations:**
   In production C++, prefer `std::list` / `std::forward_list` or smart pointers rather than raw `new`/`delete`.

---

## Key Takeaways

```text
• Linked lists store nodes non-contiguously, connected by pointers.

• O(1) insert/delete at known positions, but O(n) search/indexing and poor
  cache locality compared to arrays.

• Dummy nodes remove annoying head special cases.

• Master the core trio: In-place reversal (prev/curr/next), Fast & Slow pointers
  (middle & cycle detection), and merging two sorted lists.

• Always test empty, 1-node, head, and tail cases.
```

---

# Next Topic

➡️ **Stack & Queue** (`3- Stack & Queue.md`)
