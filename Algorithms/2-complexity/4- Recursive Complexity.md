# Recursive Complexity

Analyzing recursive algorithms can feel tricky because loops aren't explicitly written out. Instead, work is hidden across a **tree of function calls**.

The secret is two simple formulas:

```text
Time Complexity  = Total Number of Calls  ×  Work Done per Call
Space Complexity = Maximum Call Stack Depth × Stack Space per Call
                   (+ any heap allocations held at once)
```

---

## Pattern 1: Linear Recursion (`O(n)`)

Each call makes **1** recursive call, shrinking `n` by `1`:

```csharp
int Factorial(int n)
{
    if (n <= 1)
    {
        return 1;
    }

    return n * Factorial(n - 1);
}
```

- **Recurrence:** `T(n) = T(n - 1) + O(1)`
- **Call chain:** `n → n-1 → n-2 → ... → 1` (`n` calls)
- **Work per call:** `O(1)`
- **Time Complexity:** `n × O(1) = O(n)`
- **Space Complexity:** `O(n)` (stack depth is `n`)

### Trap: Copying the Array in Each Call

Passing a copied subarray instead of an index turns `O(n)` work per call into:

```text
n + (n - 1) + (n - 2) + ... + 1 = O(n²) time and memory!
```

Always pass indices (`start`, `end`) when recursing over an array.

---

## Pattern 2: Logarithmic Recursion (`O(log n)`)

Each call makes **1** recursive call, shrinking `n` by a **constant factor** (usually half):

```csharp
int BinarySearchRecursive(int[] sorted, int target, int left, int right)
{
    if (left > right)
    {
        return -1;
    }

    int mid = left + (right - left) / 2;

    if (sorted[mid] == target)
    {
        return mid;
    }
    else if (sorted[mid] < target)
    {
        return BinarySearchRecursive(sorted, target, mid + 1, right);
    }
    else
    {
        return BinarySearchRecursive(sorted, target, left, mid - 1);
    }
}
```

- **Recurrence:** `T(n) = T(n / 2) + O(1)`
- **Number of calls:** `log₂(n)`
- **Time Complexity:** `O(log n)`
- **Space Complexity:** `O(log n)` (stack depth)

> Note: An **iterative** binary search keeps the same `O(log n)` time while reducing auxiliary space to **`O(1)`**.

---

## Pattern 3: Divide & Conquer (`O(n log n)`)

Each call splits the problem into **2** halves and does **`O(n)`** total work combining them (e.g., **Merge Sort**).

- **Recurrence:** `T(n) = 2T(n / 2) + O(n)`

### Visualizing the Recursion Tree

```text
Level 0:            [n]                 → work = n
                   /   \
Level 1:       [n/2]   [n/2]            → work = n/2 + n/2 = n
               /  \    /  \
Level 2:    [n/4][n/4][n/4][n/4]        → work = 4 * (n/4) = n
             ...   ...   ...
Level log n: [1] [1] ... [1] (n leaves) → work = n
```

- **Number of levels:** `log₂(n) + 1`
- **Work per level:** `O(n)`
- **Total Time Complexity:** `O(n) × O(log n)` = **`O(n log n)`**
- **Space Complexity:** `O(n)` (for temporary merge arrays; call stack depth is `O(log n)`)

---

## Pattern 4: Exponential Branching (`O(2ⁿ)`)

Each call makes **2** recursive calls, shrinking `n` by only `1` or `2`.

### Naive Fibonacci

```csharp
int Fibonacci(int n)
{
    if (n <= 1)
    {
        return n;
    }

    return Fibonacci(n - 1) + Fibonacci(n - 2);
}
```

### Visualizing the Call Tree (`Fibonacci(5)`)

```text
                    Fib(5)
                 /          \
            Fib(4)          Fib(3)
           /      \        /      \
       Fib(3)   Fib(2)  Fib(2)   Fib(1)
       /    \    /   \   /   \
    Fib(2) F(1) F(1)F(0)F(1)F(0)
    /   \
  F(1) F(0)
```

Notice two huge insights:

1. **Time Complexity:** `≈ O(2ⁿ)` (tighter bound is `O(φⁿ)` where `φ ≈ 1.618`, commonly approximated as `O(2ⁿ)`). The number of calls roughly doubles whenever `n` increases by `1`.
2. **Space Complexity:** **`O(n)`**, **NOT** `O(2ⁿ)`! Only one branch is active on the call stack at any time, and the deepest path is `n → n-1 → ... → 1`.

Look at `Fib(3)` and `Fib(2)` in the tree above — they are computed **multiple times**. Storing computed answers (**Memoization**) collapses the tree from `O(2ⁿ)` down to **`O(n)`**.

### Generating All Subsets

For an array of length `n`, there are `2ⁿ` subsets (each element is either included or excluded):
- **Total subset nodes:** `O(2ⁿ)`
- **Copying each subset to output:** up to `O(n)` per subset → **`O(n · 2ⁿ)`** total time.

---

## Pattern 5: Factorial Recursion (`O(n!)`)

When generating all **permutations** of `n` elements:
- First position has `n` choices
- Second position has `n - 1` choices
- Third position has `n - 2` choices, etc.

Total leaves = `n!`, and recording each permutation takes `O(n)` → **`O(n · n!)`** time.

---

## Recurrence Cheat Sheet

| Recurrence Relation | Example Algorithm | Time Complexity |
|---|---|---|
| `T(n) = T(n - 1) + O(1)` | Factorial, linear recursion | `O(n)` |
| `T(n) = T(n - 1) + O(n)` | Selection sort (recursive) | `O(n²)` |
| `T(n) = T(n / 2) + O(1)` | Binary search, fast power | `O(log n)` |
| `T(n) = T(n / 2) + O(n)` | Quickselect (average) | `O(n)` |
| `T(n) = 2T(n / 2) + O(1)` | Tree traversal (visit all nodes) | `O(n)` |
| `T(n) = 2T(n / 2) + O(n)` | Merge sort, Quicksort (avg) | `O(n log n)` |
| `T(n) = 2T(n - 1) + O(1)` | Tower of Hanoi, subsets | `O(2ⁿ)` |
| `T(n) = T(n - 1) + T(n - 2) + O(1)` | Naive Fibonacci | `O(2ⁿ)` (tighter: `O(1.618ⁿ)`) |

---

## Stack Overflow Warning

Every active call consumes stack memory. In typical C# environments, recursion depth of tens of thousands of frames can trigger a `StackOverflowException`.

When `n` can be very large (e.g., `n = 10⁵` or `10⁶`):
- Convert linear recursion into a loop, **or**
- Use an explicit `Stack<T>` on the heap.

---

## Key Takeaways

```text
• Time = (number of calls) × (work per call).

• Space depends on MAXIMUM stack depth — branches finish and reuse stack frames.

• Drawing a small recursion tree makes work-per-level immediately clear.

• Never assume recursive branching means exponential space:
  Naive Fibonacci is O(2ⁿ) time, but only O(n) space!

• Avoid copying arrays or strings at every recursive step; pass indices instead.

• Repeated subproblems in a recursion tree are a strong signal for Memoization / DP.
```

---

# Next Topic

➡️ **Algorithm Optimization**
