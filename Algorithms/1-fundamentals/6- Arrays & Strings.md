# Arrays & Strings

**Arrays** and **Strings** are the most frequently used data structures in algorithmic problem solving. Almost every fundamental pattern — searching, sorting, two pointers, sliding window, prefix sums, and frequency counting — starts here.

---

## Part 1: Arrays

An **array** stores elements of the same type in **contiguous (side-by-side) memory locations**.

```text
Index:     0      1      2      3      4
        ┌──────┬──────┬──────┬──────┬──────┐
Value:  │  10  │  20  │  30  │  40  │  50  │
        └──────┴──────┴──────┴──────┴──────┘
Addr:    1000   1004   1008   1012   1016   (4 bytes per int)
```

Because every element has the same size and sits next to the previous one, the address of index `i` is computed directly:

```text
address(i) = base_address + i * element_size
```

That is why accessing any element by index takes **`O(1)`** time — regardless of how large the array is — and why arrays use **0-based indexing**.

---

## Array Operations & Time Complexity

| Operation                               | Time Complexity  | Why                               |
| --------------------------------------- | ---------------- | --------------------------------- |
| Access by index (`arr[i]`)              | `O(1)`           | Direct address calculation        |
| Update by index (`arr[i] = x`)          | `O(1)`           | Direct address calculation        |
| Search (unsorted)                       | `O(n)`           | May need to check every element   |
| Search (sorted, Binary Search)          | `O(log n)`       | Halves the search space each step |
| Insert / Delete at beginning or middle  | `O(n)`           | Elements must be shifted          |
| Append at end (dynamic array `List<T>`) | `O(1)` amortized | Resizes only occasionally         |

---

## Fixed Array vs Dynamic Array (`int[]` vs `List<int>`)

In C#:

```csharp
// Fixed size: length cannot change after creation
int[] numbers = new int[] { 10, 20, 30 };
int length = numbers.Length;

// Dynamic size: grows automatically as elements are added
List<int> dynamicNumbers = new List<int> { 10, 20, 30 };
dynamicNumbers.Add(40);
int count = dynamicNumbers.Count;
```

- Use `int[]` when the size is known and fixed.
- Use `List<int>` when you need to add or remove elements dynamically.

---

## Essential Array Patterns

### 1. Reverse In-Place (Two Ends Meeting)

Swap the first and last elements, then move inward:

```text
[1, 2, 3, 4, 5]
 ↑           ↑     swap(0, 4) -> [5, 2, 3, 4, 1]
    ↑     ↑        swap(1, 3) -> [5, 4, 3, 2, 1]
       ↑           stop (left >= right)
```

```csharp
void Reverse(int[] numbers)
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

- **Time Complexity:** `O(n)`
- **Space Complexity:** `O(1)` (modifies the array in place)

### 2. Prefix Sum (Running Total)

Precompute cumulative sums so any subarray sum `[left, right]` can be answered in `O(1)`:

```csharp
int[] BuildPrefixSum(int[] numbers)
{
    int[] prefix = new int[numbers.Length + 1];

    for (int i = 0; i < numbers.Length; i++)
    {
        prefix[i + 1] = prefix[i] + numbers[i];
    }

    return prefix;
}

// Sum of elements from index left to right (inclusive)
int RangeSum(int[] prefix, int left, int right)
{
    return prefix[right + 1] - prefix[left];
}
```

Example:

```text
numbers: [ 2,  4,  1,  7 ]
prefix:  [ 0,  2,  6,  7, 14 ]

RangeSum(1, 3) = prefix[4] - prefix[1] = 14 - 2 = 12   (4 + 1 + 7)
```

### 3. Frequency Counting

When values fall inside a small known range (e.g., `0` to `100`), an array can count occurrences directly:

```csharp
int[] CountFrequencies(int[] numbers, int maxValue)
{
    int[] freq = new int[maxValue + 1];

    foreach (int number in numbers)
    {
        freq[number]++;
    }

    return freq;
}
```

If the range of values is huge or includes negative numbers, use `Dictionary<int, int>` instead.

---

## 2D Arrays (Matrices)

A 2D array stores data in rows and columns:

```csharp
int[,] matrix =
{
    { 1, 2, 3 },
    { 4, 5, 6 }
};

int rows = matrix.GetLength(0);    // 2
int cols = matrix.GetLength(1);    // 3

for (int r = 0; r < rows; r++)
{
    for (int c = 0; c < cols; c++)
    {
        Console.Write($"{matrix[r, c]} ");
    }

    Console.WriteLine();
}
```

---

## Part 2: Strings

A **string** is a sequence of characters.

```text
Index:     0     1     2     3     4
        ┌─────┬─────┬─────┬─────┬─────┐
Char:   │ 'h' │ 'e' │ 'l' │ 'l' │ 'o' │
        └─────┴─────┴─────┴─────┴─────┘
```

### Immutability in C#

In C#, strings are **immutable** — once created, their characters cannot be changed in place.

Every time you do `result += ch;` inside a loop, a brand-new string is allocated and all previous characters are copied:

```text
Iteration 1: "a"       (copies 1 char)
Iteration 2: "ab"      (copies 2 chars)
Iteration 3: "abc"     (copies 3 chars)
...
Iteration n:           1 + 2 + ... + n = O(n²) total work!
```

When building or modifying a string repeatedly inside a loop, use **`StringBuilder`**:

```csharp
using System.Text;

string ReverseString(string text)
{
    StringBuilder sb = new StringBuilder(text.Length);

    for (int i = text.Length - 1; i >= 0; i--)
    {
        sb.Append(text[i]);
    }

    return sb.ToString();
}
```

- **Time Complexity:** `O(n)`
- **Space Complexity:** `O(n)`

---

## Character Arithmetic & Helpers

Characters have numeric codes (ASCII / Unicode). For lowercase English letters `'a'`–`'z'`, codes are consecutive:

```text
'a' - 'a' = 0
'b' - 'a' = 1
...
'z' - 'a' = 25
```

This lets you map any lowercase letter straight into an array of size `26`.

Useful C# helpers:

- `char.IsLetter(c)`
- `char.IsDigit(c)`
- `char.IsLetterOrDigit(c)`
- `char.ToLower(c)` / `char.ToUpper(c)`
- `c - '0'` converts a digit char like `'7'` into the integer `7`

---

## Essential String Patterns

### 1. Palindrome Check

A palindrome reads the same forwards and backwards (e.g., `"racecar"`):

```csharp
bool IsPalindrome(string text)
{
    int left = 0;
    int right = text.Length - 1;

    while (left < right)
    {
        if (text[left] != text[right])
        {
            return false;
        }

        left++;
        right--;
    }

    return true;
}
```

- **Time Complexity:** `O(n)`
- **Space Complexity:** `O(1)`

### 2. Anagram Check (Lowercase `'a'`–`'z'`)

Two strings are anagrams if they contain the exact same characters with the exact same frequencies (e.g., `"listen"` and `"silent"`):

```csharp
bool AreAnagrams(string first, string second)
{
    if (first.Length != second.Length)
    {
        return false;
    }

    int[] counts = new int[26];

    for (int i = 0; i < first.Length; i++)
    {
        counts[first[i] - 'a']++;
        counts[second[i] - 'a']--;
    }

    foreach (int count in counts)
    {
        if (count != 0)
        {
            return false;
        }
    }

    return true;
}
```

- **Time Complexity:** `O(n)`
- **Space Complexity:** `O(1)` (fixed array of 26 integers)

> If strings can contain uppercase letters, spaces, punctuation, or Unicode characters, use a `Dictionary<char, int>` (and clarify case-sensitivity rules first).

---

## Common Edge Cases

- Empty array (`[]`) or empty string (`""`)
- Single element (`[42]`, `"a"`)
- `null` input
- Duplicate values or repeated characters
- Mixed case (`"RaceCar"`), spaces, or punctuation in strings
- Out-of-bounds access when checking `i - 1` or `i + 1`
- Character subtraction `'c' - 'a'` failing if input contains uppercase or non-letter characters

---

## Key Takeaways

```text
• Arrays store elements contiguously, enabling O(1) index access.

• Inserting or deleting in the middle of an array takes O(n) due to shifting.

• Use List<T> when you need a dynamically sized array in C#.

• Strings are immutable in C# — use StringBuilder when concatenating in a loop.

• Two pointers (left/right), prefix sums, and frequency arrays solve a huge
  number of array and string problems efficiently.

• Always clarify string constraints: case sensitivity, whitespace, and character set.
```

---

# Next Topic

➡️ **Basic Mathematics**
