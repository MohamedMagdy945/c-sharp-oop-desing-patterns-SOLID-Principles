# Functions

A **function** (also called a **method** in C#) is a reusable block of code designed to perform one clear task.

In algorithms, functions help you break a large problem into small, understandable pieces that are easy to reason about, test, and reuse.

---

## 1. Anatomy of a Function

```csharp
int Add(int a, int b)
{
    int sum = a + b;
    return sum;
}
```

```text
int Add(int a, int b)
 │   │       │
 │   │       └── Parameters (inputs expected by the function)
 │   └────────── Name (describes what it does)
 └────────────── Return type (type of output produced)
```

### Parameters vs Arguments

- **Parameters** are the variables declared in the function signature (`a`, `b`).
- **Arguments** are the actual values passed when calling the function (`Add(3, 5)`).

---

## 2. Return Values vs `void`

### Returning a Value

Functions that compute a result return it to the caller:

```csharp
bool IsEven(int number)
{
    return number % 2 == 0;
}
```

### `void` Functions

Functions that perform an action (such as printing) without returning a value use `void`:

```csharp
void PrintArray(int[] numbers)
{
    foreach (int number in numbers)
    {
        Console.Write($"{number} ");
    }

    Console.WriteLine();
}
```

### Early Return (Guard Clauses)

Returning early handles edge cases immediately and keeps the main logic flat and readable:

```csharp
int FindMax(int[] numbers)
{
    if (numbers == null || numbers.Length == 0)
    {
        throw new ArgumentException("Array must contain at least one element.");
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

---

## 3. Scope and Lifetime

Variables declared inside a function are **local** to that function:

- They exist only while the function is executing.
- Other functions cannot read or overwrite them.
- Each call gets its own fresh set of local variables.

```csharp
void Example()
{
    int x = 10; // Visible only inside Example()
    Console.WriteLine(x);
}
```

Keeping state local prevents unexpected bugs across different parts of an algorithm.

---

## 4. How Arguments Are Passed (C#)

Understanding what a function can and cannot modify saves hours of debugging.

### Value Types (`int`, `double`, `bool`, `char`)

Passed **by value** (a copy is sent):

```csharp
void TryDouble(int x)
{
    x *= 2; // Modifies only the local copy
}

int n = 5;
TryDouble(n);
// n is still 5
```

### Reference Types (arrays, `List<T>`, objects)

The **reference** is passed by value, so modifying the *contents* of an array inside a function affects the caller's array:

```csharp
void Swap(int[] numbers, int i, int j)
{
    int temp = numbers[i];
    numbers[i] = numbers[j];
    numbers[j] = temp;
}

int[] arr = { 1, 2, 3 };
Swap(arr, 0, 2);
// arr is now { 3, 2, 1 }
```

### `ref` and `out` (Briefly)

When you explicitly want a function to reassign a caller's variable (even for a value type):

- `ref` — passes an initialized variable so the function can read and modify it.
- `out` — used when a function must assign an output value before returning (like `int.TryParse` or `dictionary.TryGetValue`).

```csharp
void SwapValues(ref int a, ref int b)
{
    int temp = a;
    a = b;
    b = temp;
}
```

---

## 5. Decomposition: Breaking a Problem Into Functions

Suppose we want to count how many prime numbers exist in a range `[start, end]`.

Instead of putting nested loops and flags inside one big block, split the logic into two clear responsibilities:

```csharp
bool IsPrime(int n)
{
    if (n <= 1)
    {
        return false;
    }

    for (int i = 2; i * i <= n; i++)
    {
        if (n % i == 0)
        {
            return false;
        }
    }

    return true;
}

int CountPrimesInRange(int start, int end)
{
    int count = 0;

    for (int n = start; n <= end; n++)
    {
        if (IsPrime(n))
        {
            count++;
        }
    }

    return count;
}
```

Why this is better:

- `IsPrime` can be tested independently on edge cases (`-3`, `0`, `1`, `2`, `4`, `17`).
- `CountPrimesInRange` reads almost like English.
- `IsPrime` can be reused in other problems without copy-pasting.

---

## 6. Design Best Practices

1. **Single Responsibility** — one function should do one well-defined job.
2. **Clear Names** — use verbs for actions (`CalculateSum`, `SortArray`) and `Is`/`Has`/`Can` for booleans (`IsSorted`, `HasDuplicate`).
3. **Avoid Hidden Side Effects** — prefer returning a new result instead of unexpectedly modifying global state or input parameters.
4. **Keep Functions Focused** — if a function grows long and deeply nested, look for a helper function to extract.
5. **Handle Edge Cases Explicitly** — check empty inputs, negative numbers, or nulls at the top of the function.

---

## 7. The Call Stack & First Look at Recursion

Whenever a function calls another function (or itself), the runtime pushes a **stack frame** onto the **Call Stack** containing that call's parameters and local variables.

```text
Main() calls Factorial(3)
  → Factorial(3) calls Factorial(2)
    → Factorial(2) calls Factorial(1)   [Base Case: returns 1]
    ← Factorial(2) returns 2 * 1 = 2
  ← Factorial(3) returns 3 * 2 = 6
```

A **recursive function** is a function that calls itself to solve a smaller version of the same problem. Every recursive function needs:

1. **Base Case** — when to stop recursing.
2. **Recursive Step** — how to shrink the problem toward the base case.

```csharp
int Factorial(int n)
{
    if (n <= 1)
    {
        return 1; // Base case
    }

    return n * Factorial(n - 1); // Recursive step
}
```

> Without a proper base case (or if the input never moves toward it), the call stack fills up and causes a **Stack Overflow**. Each recursive call also uses memory on the call stack (`O(n)` extra space in `Factorial`).

We will explore recursion in depth later in the **Problem Solving Techniques** section.

---

## 8. Common Pitfalls

- **Missing return path** — every branch in a non-`void` function must return a value.
- **Forgetting to use the return value** — calling `Add(2, 3);` without assigning or returning its result.
- **Unintended mutation** — sorting or overwriting an array passed in when the caller still needs the original order.
- **Doing too much in one function** — makes tracing and debugging much harder.
- **Infinite recursion** — forgetting the base case or failing to shrink the problem.

---

## Key Takeaways

```text
• Functions break complex algorithms into small, reusable, testable steps.

• Use early returns (guard clauses) to handle edge cases cleanly.

• Local variables keep state isolated and prevent accidental bugs.

• In C#, value types pass a copy; reference types (like arrays) allow
  modifying the caller's contents.

• Every function call uses space on the Call Stack.

• Recursive functions require a base case and a smaller recursive step.
```

---

# Next Topic

➡️ **Arrays & Strings**
