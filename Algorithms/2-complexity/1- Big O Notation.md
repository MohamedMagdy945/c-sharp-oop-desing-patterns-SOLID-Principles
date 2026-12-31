# Big O Notation

**Big O Notation** describes how the **runtime or memory usage** of an algorithm grows as the input size `n` becomes large.

Instead of measuring exact seconds, Big O measures **scalability** — how much *more* work an algorithm does when the input grows from `10` elements to `1,000,000` elements.

---

## Why Not Measure Execution Time in Seconds?

Timing a program in milliseconds depends on things outside the algorithm:

- CPU speed and hardware architecture
- Programming language and compiler optimizations
- Operating system and background processes
- Memory cache behavior

Big O strips away machine-specific details and focuses purely on the **growth rate of operations** as `n` increases.

---

## Common Complexity Classes

From fastest-growing efficiency (best) to slowest (worst):

| Big O | Name | Example | `n = 10` | `n = 1,000` | `n = 1,000,000` |
|---|---|---|---|---|---|
| `O(1)` | Constant | Array index access | `1` | `1` | `1` |
| `O(log n)` | Logarithmic | Binary search | `~3` | `~10` | `~20` |
| `O(√n)` | Square root | Prime check / divisors | `~3` | `~32` | `1,000` |
| `O(n)` | Linear | Linear search | `10` | `1,000` | `1,000,000` |
| `O(n log n)` | Linearithmic | Merge sort / `Array.Sort` | `~33` | `~10,000` | `~20,000,000` |
| `O(n²)` | Quadratic | Nested loops (all pairs) | `100` | `1,000,000` | `10¹²` |
| `O(2ⁿ)` | Exponential | Generating all subsets | `1,024` | astronomical | impossible |
| `O(n!)` | Factorial | Generating all permutations | `3,628,800` | impossible | impossible |

```text
Operations
  ^   O(n!)  O(2ⁿ)  O(n²)
  |     |     /      /
  |     |    /      /
  |     |   /      /     O(n log n)
  |     |  /     /     /
  |     | /    /    /     O(n)
  |     |/   /   /    ---
  |     |  /  /  ---         O(log n)
  |     | / /---      -------
  |     |/---  -------       O(1)
  +---------------------------------> Input Size (n)
```

---

## Rules for Simplifying Big O

### 1. Drop Constant Factors

Big O focuses on the shape of the growth curve, not exact multipliers:

```text
O(2n)    → O(n)
O(500)   → O(1)
O(n / 2) → O(n)
```

Two sequential `O(n)` loops still grow linearly:

```csharp
// First loop: O(n)
for (int i = 0; i < numbers.Length; i++) { }

// Second loop: O(n)
for (int i = 0; i < numbers.Length; i++) { }

// Total: O(n) + O(n) = O(2n) → O(n)
```

### 2. Drop Non-Dominant Terms

For very large `n`, the fastest-growing term completely overshadows smaller terms:

```text
O(n² + n)       → O(n²)
O(n + log n)    → O(n)
O(n² + 1000n)   → O(n²)
O(2ⁿ + n³)      → O(2ⁿ)
```

### 3. Use Different Variables for Different Inputs

Never merge two independent input sizes into one variable `n`:

```csharp
void PrintBoth(int[] first, int[] second)
{
    foreach (int a in first)  { Console.WriteLine(a); } // O(n)
    foreach (int b in second) { Console.WriteLine(b); } // O(m)
}
// Total: O(n + m)  (NOT O(n)!)

void PrintPairs(int[] first, int[] second)
{
    foreach (int a in first)
    {
        foreach (int b in second)
        {
            Console.WriteLine($"{a}, {b}");
        }
    }
}
// Total: O(n * m)  (NOT O(n²)!)
```

---

## Quick Code Examples

### `O(1)` — Constant

```csharp
int GetFirst(int[] numbers)
{
    return numbers[0];
}
```

Takes the same number of steps whether `numbers` has 5 elements or 5 million.

### `O(log n)` — Logarithmic

```csharp
int CountHalvings(int n)
{
    int steps = 0;

    while (n > 1)
    {
        n /= 2;
        steps++;
    }

    return steps;
}
```

### `O(n)` — Linear

```csharp
int FindSum(int[] numbers)
{
    int sum = 0;

    foreach (int number in numbers)
    {
        sum += number;
    }

    return sum;
}
```

### `O(n²)` — Quadratic

```csharp
bool HasDuplicate(int[] numbers)
{
    for (int i = 0; i < numbers.Length; i++)
    {
        for (int j = i + 1; j < numbers.Length; j++)
        {
            if (numbers[i] == numbers[j])
            {
                return true;
            }
        }
    }

    return false;
}
```

---

## Best, Average, and Worst Case

An algorithm's runtime can depend on the *arrangement* of input data, not just its size.

Example: **Linear Search** for `target` in an array of length `n`:

- **Best Case:** `target` is at index `0` → `O(1)`
- **Average Case:** `target` is somewhere in the middle → `O(n)`
- **Worst Case:** `target` is at the end or missing → `O(n)`

When people state Big O without qualification, they almost always mean the **worst-case** upper bound (so you know the algorithm won't unexpectedly blow up on tough inputs).

---

## Asymptotic Notations Overview (`O`, `Ω`, `Θ`)

- **Big O (`O`)** — Upper bound (growth is *at most* this fast).
- **Big Omega (`Ω`)** — Lower bound (growth is *at least* this fast).
- **Big Theta (`Θ`)** — Tight bound (growth is *exactly* this rate from both sides).

In interviews and everyday engineering, **`O(...)`** is the standard notation used most often.

---

## Common Misconceptions

1. **`O(1)` means "takes 1 operation."**
   False — `O(1)` means the number of operations is bounded by a constant independent of `n` (it could be 3 steps or 500 steps).
2. **`O(n)` is always faster than `O(n²)` in practice.**
   For tiny inputs (like `n = 5`), constants matter — a simple `O(n²)` loop can beat a heavy `O(n log n)` or `O(n)` solution with large setup costs. Big O describes growth for **large** `n`.
3. **Every single line costs `O(1)`.**
   False — calling a helper or built-in method like `list.Contains(x)` or `Array.Sort(arr)` carries its own complexity.

---

## Key Takeaways

```text
• Big O measures how work or memory grows with input size n — not raw seconds.

• Always drop constants (O(2n) → O(n)) and lower-order terms (O(n² + n) → O(n²)).

• Keep separate variables for independent inputs: O(n + m), O(n * m).

• By default, Big O refers to worst-case complexity.

• Knowing the hierarchy O(1) < O(log n) < O(√n) < O(n) < O(n log n) < O(n²)
  < O(2ⁿ) < O(n!) helps you pick algorithms that scale.
```

---

# Next Topic

➡️ **Time Complexity**
