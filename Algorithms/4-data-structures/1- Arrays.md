# Arrays

An **array** stores elements of the same type side-by-side in **contiguous memory**. It is the foundation behind dynamic arrays (`std::vector` / `List<T>`), strings, hash table buckets, binary heaps, and matrices.

---

## Memory Layout & Why Indexing Is `O(1)`

```text
Index:      0      1      2      3      4
         ┌──────┬──────┬──────┬──────┬──────┐
Value:   │  10  │  20  │  30  │  40  │  50  │
         └──────┴──────┴──────┴──────┴──────┘
Address:   1000   1004   1008   1012   1016   (4 bytes per int)
```

Because every element occupies the exact same number of bytes and sits directly after the previous one:

```text
address(i) = base_address + i * sizeof(element)
```

Computing the address takes a single multiplication and addition — **`O(1)`**, whether the array has `5` elements or `50,000,000`.

### CPU Cache Locality (Hidden Superpower)

Because adjacent elements live on the same memory page/cache line, looping through an array sequentially is dramatically faster in practice than chasing pointers through a linked list or tree — even when both are `O(n)`.

---

## Static Array vs Dynamic Array

| Feature | Static Array (`int arr[N]`) | Dynamic Array (`vector<T>` / `List<T>`) |
|---|---|---|
| Size | Fixed at creation | Grows automatically |
| Memory location | Stack (or fixed static buffer) | Heap (contiguous buffer) |
| Append at end | Not supported beyond `N` | `O(1)` amortized |
| Random access | `O(1)` | `O(1)` |

### How Dynamic Array Resizing Works

When a dynamic array runs out of capacity, it:
1. Allocates a new contiguous buffer — usually **2×** the current capacity.
2. Copies/moves existing elements into the new buffer (`O(n)`).
3. Frees the old buffer and appends the new element.

```text
Capacity 2:  [10 | 20]                 (full!)
Insert 30 -> allocate capacity 4, copy 10, 20:
Capacity 4:  [10 | 20 | 30 | --]
Insert 40:
Capacity 4:  [10 | 20 | 30 | 40]       (full!)
Insert 50 -> allocate capacity 8, copy 10, 20, 30, 40:
Capacity 8:  [10 | 20 | 30 | 40 | 50 | -- | -- | --]
```

**Why is `push_back` still `O(1)` amortized?**
Over `n` insertions, the copies happen at sizes `1, 2, 4, 8, ..., n/2`:

```text
1 + 2 + 4 + ... + n/2  <  n  total copies across n insertions
→ average work per insertion = O(1)
```

*(If you grew by a fixed constant like `+10` instead of doubling, total copies would be `O(n²)`!)*

---

## Shifting: Why Middle Insert/Delete Is `O(n)`

To insert `99` at index `1` without overwriting `20`, every element from index `1` onward must shift **right**:

```text
Before: [10, 20, 30, 40, --]
Shift:       ──► ──► ──►
After:  [10, 99, 20, 30, 40]   (O(n) work)
```

Deleting at index `1` shifts everything after it **left** — also `O(n)`.

---

## Operations & Time Complexity

| Operation | Time Complexity | Notes |
|---|---|---|
| Access `arr[i]` | `O(1)` | Direct offset calculation |
| Update `arr[i] = x` | `O(1)` | Direct offset calculation |
| Search (unsorted) | `O(n)` | Linear scan |
| Search (sorted) | `O(log n)` | Binary search |
| Insert / delete at **end** (dynamic) | `O(1)` amortized | Occasional `O(n)` resize |
| Insert / delete at **start or middle** | `O(n)` | Elements must shift |
| Space | `O(n)` | No per-element pointer overhead |

---

## 2D Arrays (Row-Major Order)

In C++, a 2D array is laid out in memory **row by row**:

```text
Matrix:          Memory layout (row-major):
[ 1, 2, 3 ]  ->  [ 1, 2, 3, 4, 5, 6 ]
[ 4, 5, 6 ]        row 0    row 1
```

Iterating row-by-row (`for r` outer, `for c` inner) reads memory sequentially and is faster than column-by-column due to cache locality.

---

## Classic Array Patterns

### 1. Move Zeros to End (In-Place, `O(n)`)

Use a **write pointer** to compact non-zero elements to the front while preserving order:

```cpp
#include <algorithm>
#include <vector>
using namespace std;

void MoveZeros(vector<int>& nums)
{
    int write = 0;

    for (int read = 0; read < static_cast<int>(nums.size()); read++)
    {
        if (nums[read] != 0)
        {
            swap(nums[write], nums[read]);
            write++;
        }
    }
}
```

- **Time:** `O(n)` | **Space:** `O(1)`

### 2. Rotate Right by `k` (Three Reversals Trick!)

```text
nums = [1, 2, 3, 4, 5], k = 2
1. Reverse all:        [5, 4, 3, 2, 1]
2. Reverse first k:    [4, 5, 3, 2, 1]
3. Reverse remaining:  [4, 5, 1, 2, 3]
```

```cpp
#include <algorithm>
#include <vector>
using namespace std;

void RotateRight(vector<int>& nums, int k)
{
    int n = static_cast<int>(nums.size());
    if (n == 0) return;

    k %= n;   // Handle k >= n!
    reverse(nums.begin(), nums.end());
    reverse(nums.begin(), nums.begin() + k);
    reverse(nums.begin() + k, nums.end());
}
```

- **Time:** `O(n)` | **Space:** `O(1)`

### 3. Swap-with-Last Deletion (When Order Doesn't Matter)

If element order doesn't matter, you can delete index `i` in **`O(1)`** by overwriting `nums[i] = nums.back(); nums.pop_back();` — zero shifting!

---

## Common Pitfalls

- **Off-by-one indexing:** Valid indices for length `n` are `0` through `n - 1`.
- **Forgetting `k %= n` when rotating** (or forgetting to check `n == 0` first).
- **Hidden `O(n)` shifts:** Calling `insert(begin(), x)` or `erase(begin())` inside a loop turns `O(n)` into `O(n²)`.
- **Assuming deletion always preserves order requires `O(n)`** — use swap-with-last when order is irrelevant.

---

## Key Takeaways

```text
• Arrays store elements contiguously -> O(1) indexing + great CPU cache locality.

• Dynamic arrays double capacity on overflow, giving O(1) amortized append.

• Inserting/deleting at the front or middle costs O(n) due to shifting.

• Two pointers (read/write), reversals, prefix sums, and swap-with-last unlock
  most in-place O(n) / O(1)-space array solutions.
```

---

# Next Topic

➡️ **Linked List** (`2- Linked List.md`)
