# Algorithm Optimization

Optimization is the art of solving the **exact same problem** using significantly less time, less memory, or both.

> **Golden Rule:** First make it **correct**, then analyze its **complexity**, then optimize the **actual bottleneck**.

---

## Core Optimization Strategies

### 1. Eliminate Repeated Work (Precompute / Cache)

If your code recalculates the same value over and over, compute it **once** and store it.

Example: Answering `q` queries asking for the sum of elements between indices `left` and `right`:
- **Brute force:** loop from `left` to `right` per query → `O(q · n)`
- **Optimized (Prefix Sum):** precompute running totals in `O(n)`, answer each query in `O(1)` → **`O(n + q)`**

### 2. Choose a Better Data Structure

Replacing a slow lookup with the right structure often gives an instant speedup:

| Slow Pattern | Better Structure | Improvement |
|---|---|---|
| Searching a `List<T>` repeatedly | `HashSet<T>` / `Dictionary<K, V>` | `O(n)` → `O(1)` avg lookup |
| Concatenating `string` in a loop | `StringBuilder` | `O(n²)` → `O(n)` |
| Finding min/max repeatedly after inserts | Priority Queue (Heap) | `O(n)` → `O(log n)` |
| Checking `k` adjacent range sums | Deque / Sliding Window | `O(n · k)` → `O(n)` |

### 3. Exploit Order (Sorting & Two Pointers)

If data is sorted (or cheap to sort in `O(n log n)`):
- Search with **Binary Search** (`O(log n)`) instead of Linear Search (`O(n)`).
- Find pairs or remove duplicates with **Two Pointers** (`O(n)`) instead of nested loops (`O(n²)`).

### 4. Reuse Previous Computation (Sliding Window)

When moving a window one step right, most elements stay the same — only one leaves and one enters.

### 5. Apply Mathematical Insight

Spotting a formula or number-theory property can bypass loops completely:
- Sum `1..n`: loop `O(n)` → `n * (n + 1) / 2` in `O(1)`
- Divisors / primality: loop `1..n` `O(n)` → loop `1..√n` in `O(√n)`
- GCD: repeated subtraction/scan → Euclidean algorithm in `O(log(min(a, b)))`
- Powers: loop `O(b)` → binary exponentiation in `O(log b)`

### 6. Early Exit & Pruning

Stop doing work the moment you know the answer (or know a path cannot succeed):
- `break` / `return` immediately in a search when the target is found.
- Check quick disqualifiers first (e.g., `if (a.Length != b.Length) return false;` in anagram check).
- In backtracking, skip branches that already violate constraints.

### 7. Reduce Extra Memory

Once time is optimal, ask whether you actually need to store all history:
- Convert linear recursion into iteration (`O(n)` stack → `O(1)` space).
- Replace an array storing only the last two states with two variables!

Example — **Fibonacci Space Optimization**:

```csharp
long Fibonacci(int n)
{
    if (n <= 1)
    {
        return n;
    }

    long prev2 = 0;
    long prev1 = 1;

    for (int i = 2; i <= n; i++)
    {
        long current = prev1 + prev2;
        prev2 = prev1;
        prev1 = current;
    }

    return prev1;
}
```

| Version | Time | Space |
|---|---|---|
| Naive Recursion | `O(2ⁿ)` | `O(n)` |
| Array / Tabulation | `O(n)` | `O(n)` |
| Two Rolling Variables | **`O(n)`** | **`O(1)`** |

---

## Walkthrough: Maximum Sum Subarray of Size `k`

### Problem

Given an array of integers `numbers` and a positive integer `k`, return the maximum sum of any contiguous subarray of length `k`.

```text
Input:  numbers = [2, 1, 5, 1, 3, 2], k = 3
Output: 9   (subarray [5, 1, 3])
```

### Step 1: Brute Force (`O(n · k)`)

Calculate the sum of every window from scratch:

```csharp
int MaxSubarraySumBruteForce(int[] numbers, int k)
{
    if (k <= 0 || k > numbers.Length)
    {
        throw new ArgumentException("k must be between 1 and array length.");
    }

    int maxSum = int.MinValue;

    for (int i = 0; i <= numbers.Length - k; i++)
    {
        int windowSum = 0;

        for (int j = i; j < i + k; j++)
        {
            windowSum += numbers[j];
        }

        if (windowSum > maxSum)
        {
            maxSum = windowSum;
        }
    }

    return maxSum;
}
```

### Step 2: Spot the Repeated Work

```text
Window 0: [2, 1, 5]          sum = 8
Window 1:    [1, 5, 1]       sum = 8 - 2 + 1 = 7
Window 2:       [5, 1, 3]    sum = 7 - 1 + 3 = 9
Window 3:          [1, 3, 2] sum = 9 - 5 + 2 = 6
```

Between consecutive windows, `k - 1` elements overlap! We only need to **add the entering element** and **subtract the leaving element**.

### Step 3: Optimized Sliding Window (`O(n)`)

```csharp
int MaxSubarraySum(int[] numbers, int k)
{
    if (k <= 0 || k > numbers.Length)
    {
        throw new ArgumentException("k must be between 1 and array length.");
    }

    int windowSum = 0;

    // Build first window
    for (int i = 0; i < k; i++)
    {
        windowSum += numbers[i];
    }

    int maxSum = windowSum;

    // Slide window forward
    for (int i = k; i < numbers.Length; i++)
    {
        windowSum += numbers[i] - numbers[i - k];

        if (windowSum > maxSum)
        {
            maxSum = windowSum;
        }
    }

    return maxSum;
}
```

- **Time Complexity:** `O(n)` (single pass, independent of `k`!)
- **Space Complexity:** `O(1)`

---

## Bottleneck → Technique Quick Reference

| What Makes Your Solution Slow? | Try This Technique |
|---|---|
| Checking all pairs with nested loops | Hashing (`Dictionary` / `HashSet`), Sorting + Two Pointers |
| Recomputing sums/counts over ranges | Prefix Sum or Sliding Window |
| Searching an array repeatedly | Binary Search (if sorted) or Hash Set/Map |
| Recomputing identical recursive calls | Memoization / Dynamic Programming |
| Doing `O(n)` work per step on digits/math | Math formula, `√n` pairing, or Binary Exponentiation |
| String concatenation inside loops | `StringBuilder` |
| Deep recursion causing stack overflow | Iteration or explicit `Stack<T>` |

---

## When *Not* to Optimize

- **Before it works:** Optimizing a buggy algorithm just creates a faster wrong answer.
- **When input size is guaranteed tiny:** Readability and simplicity win over clever tricks when `n <= 20`.
- **Micro-optimizations that don't change Big O:** Tricks like writing `x >> 1` instead of `x / 2` rarely matter compared to improving `O(n²)` to `O(n)` — and hurt clarity.

---

## Key Takeaways

```text
• Always optimize in order: Correctness → Analyze Complexity → Remove Bottlenecks.

• Look for repeated work first: recomputing sums, redundant searches, or
  overlapping recursive calls.

• Improving Big O (e.g., O(n²) → O(n)) beats micro-optimizations every time.

• Better data structures, Two Pointers, Sliding Window, Prefix Sums, Math,
  and Memoization cover the majority of algorithmic speedups.

• Remember to check memory too — rolling variables and iteration often cut
  auxiliary space down to O(1).
```

---

# Next Section

➡️ **C++ STL** (`3-cpp-stl/1- Vector & String.md`)
