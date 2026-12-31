# Space Complexity

**Space Complexity** measures how the **memory** required by an algorithm grows as its input size `n` increases.

Fast code that runs out of memory (or causes a stack overflow) still fails — so analyzing space is just as important as analyzing time.

---

## Total Space vs Auxiliary Space

- **Input Space:** Memory used to store the input itself (e.g., the input array of size `n`).
- **Auxiliary Space:** **Extra** memory allocated by the algorithm while solving the problem (temporary variables, helper arrays, hash maps, recursion call stack).

```text
Total Space = Input Space + Auxiliary Space
```

In algorithm discussions, "space complexity" usually refers to **auxiliary space** — the extra memory you can control.

### Note on Output Space

If a problem asks you to *return a new array of size `n`*, clarify whether output space is counted:
- **Auxiliary working space** (excluding required output) vs
- **Total allocated space** (including the returned array of size `n` → `O(n)`).

---

## Where Memory Comes From

1. **Primitive / Fixed Variables** (`int`, `bool`, `double`, fixed-size arrays like `int[26]`) → `O(1)`
2. **Dynamic Data Structures** (`int[n]`, `List<T>`, `HashSet<T>`, `Dictionary<K, V>`, 2D arrays) → depends on how many elements they store
3. **Call Stack** (each active function call uses a stack frame) → depends on **maximum recursion depth**

---

## Common Space Complexity Examples (C#)

### `O(1)` — Constant Space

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

Only `sum` and the loop variable are created — regardless of how large `numbers` is.

### `O(1)` — In-Place Array Reversal

```csharp
void ReverseInPlace(int[] numbers)
{
    int left = 0;
    int right = numbers.Length - 1;

    while (left < right)
    {
        int temp = numbers[left];
        numbers[left] = numbers[right];
        numbers[right] = temp;

        left++;
        right--;
    }
}
```

An algorithm that modifies the input directly using only `O(1)` extra memory is called **in-place**.

### `O(n)` — Linear Space (Helper Data Structure)

```csharp
bool ContainsDuplicate(int[] numbers)
{
    HashSet<int> seen = new HashSet<int>();

    foreach (int number in numbers)
    {
        if (!seen.Add(number))
        {
            return true;
        }
    }

    return false;
}
```

In the worst case (all elements unique), `seen` stores all `n` elements → `O(n)` auxiliary space.

### `O(1)` — Fixed Character Set Is Still Constant Space!

```csharp
int[] CountLowercaseLetters(string text)
{
    int[] freq = new int[26]; // Fixed size: always 26 ints

    foreach (char c in text)
    {
        freq[c - 'a']++;
    }

    return freq;
}
```

Even if `text` has `1,000,000` characters, `freq` only ever has `26` slots → **`O(1)`** space!

### `O(n²)` — Quadratic Space

```csharp
int[,] CreateMultiplicationTable(int n)
{
    int[,] table = new int[n, n];

    for (int r = 0; r < n; r++)
    {
        for (int c = 0; c < n; c++)
        {
            table[r, c] = (r + 1) * (c + 1);
        }
    }

    return table;
}
```

The 2D matrix holds `n × n` integers → `O(n²)` space.

### `O(n)` — Call Stack Space (Recursion)

```csharp
int SumToN(int n)
{
    if (n <= 0)
    {
        return 0;
    }

    return n + SumToN(n - 1);
}
```

Even though there are **no arrays or lists**, `n` stack frames stay open simultaneously:

```text
SumToN(4)
  → SumToN(3)
    → SumToN(2)
      → SumToN(1)
        → SumToN(0)   ← stack depth = 5
```

- **Auxiliary Space:** `O(n)` (call stack)
- Compare with an iterative loop, which achieves the same result in **`O(1)`** space.

---

## Hidden Space Costs in C#

Watch out for operations that allocate memory behind the scenes:

- **Creating strings in a loop:** `result += ch` allocates temporary strings; `StringBuilder` avoids repeated allocations.
- **`text.Substring(...)` / `arr[1..]` (range slices):** allocates a new string or array copy of the sliced length.
- **LINQ materialization (`.ToList()`, `.ToArray()`):** allocates a new collection holding the elements.
- **Copying inside recursion:** passing `arr.Skip(1).ToArray()` at every recursive call allocates `O(n²)` total memory (and time)! Pass indices (`start`, `end`) instead.

---

## Space Reuse Across Sequential Steps

Unlike time (where work accumulates), **memory can be freed and reused**.

```csharp
void Example(int n)
{
    int[] a = new int[n]; // O(n)
    int[] b = new int[n]; // O(n)
}
// Total: O(n) + O(n) = O(2n) → O(n)
```

For recursive calls that finish one branch before starting the next, stack memory is **reused** — so space complexity depends on the **maximum depth**, not the total number of calls.

---

## The Time-Space Trade-Off

Often, you can make an algorithm faster by spending extra memory — or use less memory by accepting more work.

Example: **Contains Duplicate**

| Approach | Time Complexity | Auxiliary Space | Mutates Input? |
|---|---|---|---|
| Nested loops (brute force) | `O(n²)` | `O(1)` | No |
| Sort + compare adjacent | `O(n log n)` | `O(1)`–`O(log n)` (depends on sort) | Yes |
| `HashSet<int>` | `O(n)` average | `O(n)` | No |

There is no single "best" answer — choose based on your memory limits, speed requirements, and whether modifying the input is allowed.

---

## Key Takeaways

```text
• Space complexity measures memory growth; auxiliary space excludes the input.

• Always count the call stack when analyzing recursive functions.

• A fixed-size array (like int[26] for 'a'–'z') is O(1) space.

• In-place algorithms achieve O(1) auxiliary space by modifying the input directly.

• Watch for hidden allocations: Substring, array copies, LINQ .ToList(),
  and passing copied slices into recursion.

• Space complexity of recursion depends on maximum depth, not total calls.
```

---

# Next Topic

➡️ **Recursive Complexity**
