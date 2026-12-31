# Recursion

**Recursion** solves a problem by breaking it down into **smaller copies of the exact same problem**, until reaching a trivial **base case**.

Every recursive function needs exactly **two things**:
1. **Base case** — when to **stop** (otherwise → Stack Overflow!).
2. **Recursive case** — how to reduce the problem strictly **closer to the base case**.

---

## How the Call Stack Works

```text
factorial(3)
  └─> 3 * factorial(2)
            └─> 2 * factorial(1)
                      └─> returns 1    (base case!)
            └─> returns 2 * 1 = 2
  └─> returns 3 * 2 = 6
```

Each recursive call pushes a **stack frame** (parameters + local variables + return address) onto the call stack. That's why recursion uses **`O(depth)` extra memory**!

---

## Core Recursion Shapes

### 1. Linear Recursion (Single Branch)

Example: **Fast Power / Binary Exponentiation** (`a^b` in **`O(log b)`** instead of `O(b)`!):

```cpp
long long Power(long long base, long long exp)
{
    if (exp == 0) return 1;              // Base case

    long long half = Power(base, exp / 2);
    long long result = half * half;

    if (exp % 2 == 1) result *= base;
    return result;
}
```

- **Time:** `O(log exp)` | **Space:** `O(log exp)` call stack

### 2. Branching Recursion & Backtracking (Choose → Explore → Undo!)

Backtracking explores a **decision tree** and **undoes** each choice when returning so the next branch starts clean.

Example: **Generate All Subsets of `nums`**:

```text
                 []
            /          \
         [1]            []
        /   \          /   \
     [1,2]  [1]      [2]    []
```

```cpp
#include <vector>
using namespace std;

void GenerateSubsets(
    int idx,
    const vector<int>& nums,
    vector<int>& current,
    vector<vector<int>>& all)
{
    if (idx == static_cast<int>(nums.size()))
    {
        all.push_back(current);
        return;
    }

    // Choice 1: Include nums[idx]
    current.push_back(nums[idx]);
    GenerateSubsets(idx + 1, nums, current, all);
    current.pop_back();                  // UNDO (backtrack)!

    // Choice 2: Exclude nums[idx]
    GenerateSubsets(idx + 1, nums, current, all);
}
```

- **Time:** `O(n · 2ⁿ)` (`2ⁿ` subsets, copying each takes up to `O(n)`)
- **Space:** `O(n)` recursion depth (excluding output storage)

### 3. Divide & Conquer (Split → Solve → Combine)

Split the input into independent halves, solve each recursively, then combine:
- **Merge Sort** (`O(n log n)`)
- **Quick Sort** (`O(n log n)` avg)
- **Tree DFS** (solve left subtree, solve right subtree, combine at root)

---

## How to Think About Recursion ("Leap of Faith")

1. **Define clearly** what `f(state)` returns/does.
2. **Write the base case(s)** — smallest valid inputs (`n == 0`, `idx == n`, `node == nullptr`).
3. **Assume `f(smaller)` already works correctly** — don't trace 10 levels in your head!
4. **Combine** `f(smaller)` to solve `f(state)`.
5. **Check progress:** does every call strictly shrink toward a base case?

---

## Recursion vs Iteration

| Feature | Recursion | Iteration |
|---|---|---|
| Trees, graphs, backtracking | **Natural & clean** | Harder (needs manual stack) |
| Stack space | `O(depth)` (can overflow if `depth > ~10⁴–10⁵`!) | **`O(1)`** |
| Overlapping subproblems | Exponential without memoization (`O(2ⁿ)`) | Easy bottom-up DP (`O(n)`) |

---

## Common Pitfalls

- **Missing or unreachable base case** → infinite recursion / **Stack Overflow**.
- **Forgetting to undo state (`pop_back()`)** in backtracking!
- **Passing large vectors/strings by value** inside recursive calls (`O(n)` copied at every single call → massive slowdown!). Always pass by reference (`&` or `const &`).
- **Recomputing identical subproblems** (e.g., naive `fib(n)`) → add **memoization** (`7-dynamic-programming/`).
- **Deep recursion on huge linear input** (`n = 200,000`) → convert to an iterative loop or explicit `stack`.

---

## Key Takeaways

```text
• Every recursion needs a base case and a recursive step that moves toward it.

• Recursion uses O(depth) call stack space — watch for stack overflow on
  deep inputs (n > 10^4–10^5).

• Backtracking follows the golden template: Choose -> Explore -> Undo.

• Pass containers by reference inside recursive functions to avoid O(n) copies.

• If recursive calls solve the same subproblem repeatedly, add memoization (DP)!
```

---

# Next Topic

➡️ **Greedy** (`9- Greedy.md`)
