# Conditions & Loops

Most algorithms are built from two fundamental control-flow tools:

- **Conditions** — making decisions based on data.
- **Loops** — repeating steps until a task is finished or a condition changes.

Mastering these cleanly eliminates a huge class of beginner bugs such as off-by-one errors, infinite loops, and out-of-bounds access.

---

## 1. Conditional Statements

Conditions let a program execute different paths depending on whether a boolean expression is `true` or `false`.

### `if` / `else if` / `else`

```csharp
string ClassifyNumber(int n)
{
    if (n > 0)
    {
        return "Positive";
    }
    else if (n < 0)
    {
        return "Negative";
    }
    else
    {
        return "Zero";
    }
}
```

### `switch` Statement

Useful when comparing one variable against several discrete constant values:

```csharp
string GetDayType(int day)
{
    switch (day)
    {
        case 6:
        case 7:
            return "Weekend";
        case 1:
        case 2:
        case 3:
        case 4:
        case 5:
            return "Weekday";
        default:
            return "Invalid";
    }
}
```

### Ternary Operator (`? :`)

A concise way to choose between two values:

```csharp
int max = (a >= b) ? a : b;
```

Use it for simple value selection; prefer `if`/`else` when the logic becomes nested or harder to read.

---

## 2. Comparison & Logical Operators

### Comparison Operators

| Operator | Meaning                  | Example  |
| -------- | ------------------------ | -------- |
| `==`     | Equal to                 | `x == 5` |
| `!=`     | Not equal to             | `x != 5` |
| `<`      | Less than                | `i < n`  |
| `<=`     | Less than or equal to    | `i <= n` |
| `>`      | Greater than             | `x > 0`  |
| `>=`     | Greater than or equal to | `x >= 0` |

### Logical Operators

| Operator | Meaning     | True When                   |
| -------- | ----------- | --------------------------- |
| `&&`     | Logical AND | Both sides are `true`       |
| `\|\|`   | Logical OR  | At least one side is `true` |
| `!`      | Logical NOT | The operand is `false`      |

### Short-Circuit Evaluation

`&&` and `||` stop evaluating as soon as the result is known.

```text
if (A && B):
    If A is false, B is NOT evaluated.

if (A || B):
    If A is true, B is NOT evaluated.
```

This is essential in algorithms for safe bounds checking:

```csharp
// Safe: numbers[i] is only accessed if i < numbers.Length is true.
if (i < numbers.Length && numbers[i] == target)
{
    return i;
}
```

Reversing the order (`numbers[i] == target && i < numbers.Length`) throws an `IndexOutOfRangeException` when `i == numbers.Length`.

---

## 3. Loops

### `for` Loop

Best when you know the number of iterations or need an index:

```csharp
for (int i = 0; i < numbers.Length; i++)
{
    Console.WriteLine(numbers[i]);
}
```

Parts of a `for` loop:

```text
for (initialization; condition; update)
```

1. **Initialization** runs once before the loop starts.
2. **Condition** is checked before each iteration.
3. **Body** runs if the condition is `true`.
4. **Update** runs at the end of each iteration.

### `while` Loop

Best when the number of iterations is unknown ahead of time and depends on a changing condition:

```csharp
int count = 0;
int value = 1024;

while (value > 1)
{
    value /= 2;
    count++;
}
// count is 10
```

### `do-while` Loop

Runs the body **at least once**, then checks the condition:

```csharp
int n = 0;
int digits = 0;

do
{
    digits++;
    n /= 10;
} while (n != 0);
// digits is 1 (even for n = 0)
```

### `foreach` Loop

Best when you want to read every element and do not need the index:

```csharp
int sum = 0;

foreach (int number in numbers)
{
    sum += number;
}
```

---

## 4. Loop Control: `break` and `continue`

### `break`

Stops the current loop immediately.

```csharp
int FindIndex(int[] numbers, int target)
{
    int index = -1;

    for (int i = 0; i < numbers.Length; i++)
    {
        if (numbers[i] == target)
        {
            index = i;
            break; // Stop searching once found
        }
    }

    return index;
}
```

### `continue`

Skips the rest of the current iteration and jumps to the next iteration.

```csharp
int SumPositive(int[] numbers)
{
    int sum = 0;

    foreach (int number in numbers)
    {
        if (number <= 0)
        {
            continue; // Skip zero and negative numbers
        }

        sum += number;
    }

    return sum;
}
```

---

## 5. Common Loop Patterns in Algorithms

### Counting

```csharp
int CountEvens(int[] numbers)
{
    int count = 0;

    foreach (int number in numbers)
    {
        if (number % 2 == 0)
        {
            count++;
        }
    }

    return count;
}
```

### Accumulation

```csharp
int SumArray(int[] numbers)
{
    int total = 0;

    foreach (int number in numbers)
    {
        total += number;
    }

    return total;
}
```

### Finding Minimum and Maximum

```csharp
int FindMax(int[] numbers)
{
    if (numbers.Length == 0)
    {
        throw new ArgumentException("Array must not be empty.");
    }

    int max = numbers[0];

    for (int i = 1; i < numbers.Length; i++)
    {
        if (numbers[i] > max)
        {
            max = numbers[i];
        }
    }

    return max;
}
```

> Always initialize `max` to `numbers[0]` (not `0`), otherwise an array of negative numbers like `[-5, -2, -9]` would wrongly return `0`.

### Reverse Traversal

```csharp
for (int i = numbers.Length - 1; i >= 0; i--)
{
    Console.WriteLine(numbers[i]);
}
```

### Step / Stride Loop

```csharp
// Visit every even index: 0, 2, 4, ...
for (int i = 0; i < numbers.Length; i += 2)
{
    Console.WriteLine(numbers[i]);
}
```

---

## 6. Nested Loops

A loop inside another loop runs the inner loop fully for each iteration of the outer loop.

### Full Grid Traversal (`n × m`)

```text
Outer i = 0 → Inner j = 0, 1, 2
Outer i = 1 → Inner j = 0, 1, 2
Outer i = 2 → Inner j = 0, 1, 2
```

```csharp
for (int row = 0; row < rows; row++)
{
    for (int col = 0; col < cols; col++)
    {
        Console.Write($"{matrix[row, col]} ");
    }

    Console.WriteLine();
}
```

### Checking All Unique Pairs

Start the inner loop at `i + 1` so you never compare an element with itself or repeat a pair:

```csharp
for (int i = 0; i < numbers.Length; i++)
{
    for (int j = i + 1; j < numbers.Length; j++)
    {
        // Pair: (numbers[i], numbers[j])
    }
}
```

For `n = 4`, the pairs visited are:

```text
(0, 1), (0, 2), (0, 3)
(1, 2), (1, 3)
(2, 3)
```

Total pairs: `n * (n - 1) / 2`, which still grows as `O(n²)`.

---

## 7. Loop Complexity Intuition

| Loop Shape | How Iterations Grow | Typical Time Complexity |
|---|---|---|
| `for (i = 0; i < n; i++)` | Linear (`n` steps) | `O(n)` |
| `for (i = 0; i < n; i += 2)` | Half linear (`n / 2` steps) | `O(n)` |
| `for (i = 0; i < n; i++)` with inner `for (j = 0; j < n; j++)` | Quadratic (`n²` steps) | `O(n²)` |
| `for (i = 0; i < n; i++)` with inner `for (j = i + 1; j < n; j++)` | Triangular (`n(n-1)/2` steps) | `O(n²)` |
| `while (n > 1) { n /= 2; }` | Halving each step | `O(log n)` |
| `for (i = 1; i * i <= n; i++)` | Up to square root | `O(√n)` |

---

## 8. Common Pitfalls

### Off-by-One Errors

```text
0-based indices of an array of length 5: 0, 1, 2, 3, 4

Correct:   for (int i = 0; i < arr.Length; i++)
Incorrect: for (int i = 0; i <= arr.Length; i++)  // Out of bounds at index 5!
```

### Infinite Loops

Make sure every loop makes progress toward making its condition `false`:

```csharp
// Bug: i never changes
int i = 0;
while (i < 5)
{
    Console.WriteLine(i);
}
```

### Modifying the Loop Variable Inside the Body

Accidentally changing `i` inside a `for` loop makes behavior hard to trace and often skips elements.

### Accidental Semicolon After `if` or `for`

```csharp
if (x > 0); // Empty body! The block below ALWAYS executes.
{
    Console.WriteLine("Positive");
}
```

---

## Key Takeaways

```text
• Conditions decide which path executes; loops repeat work cleanly.

• Use short-circuiting (&& and ||) to guard array/null accesses safely.

• Pick the right loop: for (with index), foreach (read-only),
  while (unknown count), do-while (runs at least once).

• break exits the loop early; continue skips to the next iteration.

• Initialize min/max to the first element, not 0.

• Always check loop boundaries (< vs <=) and verify progress toward termination.

• Recognize common loop complexities: O(n), O(n²), O(log n), and O(√n).
```

---

# Next Topic

➡️ **Functions**
