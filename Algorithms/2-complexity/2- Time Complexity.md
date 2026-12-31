# Time Complexity

**Time Complexity** analyzes how the number of operations performed by an algorithm grows as its input size `n` increases.

This guide gives you practical patterns for reading any piece of code and determining its Big O time complexity accurately.

---

## Step-by-Step Analysis Process

1. Identify the input size variables (`n`, `m`, `k`, etc.).
2. Find the basic operations (comparisons, assignments, arithmetic, lookups).
3. Count how many times each block executes relative to the input size.
4. Combine sequential blocks (add) and nested blocks (multiply).
5. Simplify using Big O rules (drop constants and lower-order terms).

---

## 1. Sequential Blocks (Add → Dominant Term)

When blocks run one after another, add their complexities and keep the fastest-growing term:

```csharp
void Process(int[] numbers)
{
    int sum = 0;

    // Block 1: O(n)
    foreach (int x in numbers)
    {
        sum += x;
    }

    // Block 2: O(n²)
    for (int i = 0; i < numbers.Length; i++)
    {
        for (int j = 0; j < numbers.Length; j++)
        {
            Console.WriteLine(numbers[i] + numbers[j]);
        }
    }
}
// Total: O(n) + O(n²) → O(n²)
```

---

## 2. Conditional Statements

For `if` / `else`, take the **worst-case** branch (unless you know a condition runs only a bounded number of times):

```csharp
if (alreadySorted)
{
    return numbers[0]; // O(1)
}
else
{
    Array.Sort(numbers); // O(n log n)
    return numbers[0];
}
// Worst-case Time Complexity: O(n log n)
```

---

## 3. Single Loop Patterns

### Linear Step (`i++`, `i += k`, `i--`)

```csharp
for (int i = 0; i < n; i += 3)
{
    // runs ~ n / 3 times → O(n)
}
```

### Multiplicative / Halving Step (`i *= 2`, `i /= 2`)

```csharp
for (int i = 1; i < n; i *= 2)
{
    // i takes values: 1, 2, 4, 8, ..., < n
    // runs ~ log₂(n) times → O(log n)
}
```

### Square-Root Bound (`i * i <= n` or `i <= n / i`)

```csharp
for (int i = 1; i <= n / i; i++)
{
    // runs ~ √n times → O(√n)
}
```

### Fixed Constant Bound

```csharp
for (int i = 0; i < 100; i++)
{
    // does NOT depend on n → O(1)
}
```

---

## 4. Nested Loop Patterns

### Full `n × n` Grid

```csharp
for (int i = 0; i < n; i++)
{
    for (int j = 0; j < n; j++)
    {
        // runs n * n times → O(n²)
    }
}
```

### Triangular Loop (`j` depends on `i`)

```csharp
for (int i = 0; i < n; i++)
{
    for (int j = i + 1; j < n; j++)
    {
        // Total iterations: (n - 1) + (n - 2) + ... + 1 = n(n - 1) / 2
        // → O(n²)
    }
}
```

Even though it runs roughly half as often as a full square loop, dropping the `1/2` constant and lower-order term leaves **`O(n²)`**.

### Two Different Inputs (`n × m`)

```csharp
for (int i = 0; i < n; i++)
{
    for (int j = 0; j < m; j++)
    {
        // → O(n * m)
    }
}
```

### Linear Outer + Logarithmic Inner

```csharp
for (int i = 0; i < n; i++)       // O(n)
{
    for (int j = 1; j < n; j *= 2) // O(log n)
    {
        // → O(n log n)
    }
}
```

### Tricky Geometric Sum (`O(n)`, NOT `O(n log n)`!)

```csharp
for (int i = 1; i < n; i *= 2)
{
    for (int j = 0; j < i; j++)
    {
        // Total work = 1 + 2 + 4 + 8 + ... + (< n)
        // Geometric sum < 2n → O(n)!
    }
}
```

Always count the **exact total iterations** when the inner loop limit depends on an outer loop variable that grows exponentially.

---

## 5. Hidden Costs in Built-In Operations (C#)

Lines that look simple can hide loops underneath:

| Operation (C#) | Typical Time Complexity | Note |
|---|---|---|
| `arr[i]` | `O(1)` | Direct index access |
| `list.Add(x)` | `O(1)` amortized | Occasionally copies when resizing (capacity doubles) |
| `list.Insert(0, x)` / `list.RemoveAt(0)` | `O(n)` | Shifts all subsequent elements |
| `list.Contains(x)` / `Array.IndexOf` | `O(n)` | Linear scan |
| `dict[key]` / `hashSet.Contains(x)` | `O(1)` average | `O(n)` worst-case on extreme collisions |
| `Array.Sort(arr)` / `list.Sort()` | `O(n log n)` | IntroSort (QuickSort + HeapSort + InsertionSort) |
| `result += ch` (string in loop) | `O(n)` per concat → `O(n²)` total | Strings are immutable; use `StringBuilder` |
| `stringBuilder.Append(ch)` | `O(1)` amortized | `O(n)` total for `n` characters |

### What Does *Amortized `O(1)`* Mean?

When a `List<int>` runs out of internal capacity, it allocates a new array of **double the size** and copies existing elements (`O(n)`).

Because capacity doubles each time (`1 → 2 → 4 → 8 → ...`), those expensive copies happen rarely enough that across `n` appends, the total cost is roughly `2n` — averaging **`O(1)` per append**.

---

## 6. Quick Practice Exercises

### Exercise A

```csharp
int i = 0;
while (i < n)
{
    for (int j = 0; j < 5; j++)
    {
        Console.WriteLine(i + j);
    }

    i++;
}
```

**Answer:** `O(n)`. The inner loop runs a constant `5` times per outer step (`5n` → `O(n)`).

### Exercise B

```csharp
int count = 0;
for (int i = n; i > 0; i /= 2)
{
    for (int j = 0; j < i; j++)
    {
        count++;
    }
}
```

**Answer:** `O(n)`. Total work is `n + n/2 + n/4 + ... + 1 < 2n` → `O(n)`.

### Exercise C

```csharp
string s = "";
for (int i = 0; i < n; i++)
{
    s += "a";
}
```

**Answer:** `O(n²)`. Each concatenation creates a new string of length `1, 2, 3, ..., n` (`n(n+1)/2` total copies).

### Exercise D

```csharp
// Given a sorted array of length n, print each element after checking existence
for (int i = 0; i < n; i++)
{
    int pos = Array.BinarySearch(numbers, targets[i]); // O(log n)
}
```

**Answer:** `O(n log n)`. An `O(log n)` search runs `n` times.

---

## Common Mistakes

- Assuming every nested loop is automatically `O(n²)` (check the actual bounds!).
- Ignoring built-in method complexities (`.Contains`, `.Sort`, `.Substring`, `+=` on strings).
- Forgetting that `i += 2` or `j = i + 1` only divides work by a constant factor (doesn't lower Big O).
- Confusing **operations count** with **value of `n`** when digits are looped (`while (n > 0) n /= 10;` is `O(log₁₀ n)`, NOT `O(n)`).

---

## Key Takeaways

```text
• Sequential blocks add (keep the dominant term); nested blocks multiply
  when inner bounds are independent of outer progression.

• Linear step → O(n), halving/doubling → O(log n), i <= n / i → O(√n).

• Watch out for hidden loops inside library calls and string concatenation.

• Amortized O(1) means occasional expensive work averages out to constant time.

• For tricky dependent loops, write out the sum of iterations per outer step.
```

---

# Next Topic

➡️ **Space Complexity**
