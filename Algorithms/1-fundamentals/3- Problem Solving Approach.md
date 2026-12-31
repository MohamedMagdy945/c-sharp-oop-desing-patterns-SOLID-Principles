# Problem Solving Approach

While **Logic Building** focuses on how to think through a single problem step by step, a **Problem Solving Approach** is the repeatable strategy you use to go from a raw problem statement to a clean, efficient, and bug-free implementation — especially under time pressure or when facing unfamiliar problems.

---

## The End-to-End Workflow

```text
Read Carefully
      ↓
Clarify Constraints & Edge Cases
      ↓
Work Through Examples
      ↓
Design Brute Force Solution
      ↓
Spot Bottlenecks / Repeated Work
      ↓
Choose a Better Pattern or Data Structure
      ↓
Write Clean Code
      ↓
Test, Trace, and Analyze Complexity
```

A useful rule of thumb: **make it correct first, then make it fast.**

---

## Reading Constraints to Estimate Complexity

Problem constraints tell you how fast your algorithm needs to be before you write any code. As a rough guideline, most competitive programming and interview environments execute around $10^7$ to $10^8$ simple operations per second.

| Input Size ($n$) | Typical Acceptable Complexity | Common Techniques                                          |
| ---------------- | ----------------------------- | ---------------------------------------------------------- |
| $n \le 10$       | $O(n!)$                       | Permutations, Backtracking                                 |
| $n \le 20$       | $O(2^n)$                      | Subsets, Recursion, Bitmask DP                             |
| $n \le 10^3$     | $O(n^2)$                      | Nested loops, 2D DP                                        |
| $n \le 10^5$     | $O(n \log n)$ or $O(n)$       | Sorting, Two Pointers, Hashing, Sliding Window, Prefix Sum |
| $n \le 10^6$     | $O(n)$                        | Linear scan, Counting, Sieve                               |
| $n \le 10^9$     | $O(\log n)$ or $O(\sqrt{n})$  | Binary Search, Math formulas, Divisors                     |

Checking constraints early prevents you from spending time coding an $O(n^2)$ approach for $n = 10^5$ (which would require roughly $10^{10}$ operations).

---

## Worked Example 1: Sum of Numbers from `1` to `n`

### Problem

Given a positive integer `n`, return the sum `1 + 2 + 3 + ... + n`.

### Brute Force (Loop)

```csharp
long SumLoop(int n)
{
    long sum = 0;

    for (int i = 1; i <= n; i++)
    {
        sum += i;
    }

    return sum;
}
```

- **Time Complexity:** `O(n)`
- **Space Complexity:** `O(1)`

### Spot the Bottleneck

If `n = 1,000,000,000`, the loop runs a billion times just to add consecutive integers.

### Optimized Approach (Math Formula)

Pair numbers from both ends:

```text
1 + 5 = 6
2 + 4 = 6
3     = 3

Total = n * (n + 1) / 2
```

```csharp
long SumFormula(int n)
{
    if (n <= 0)
    {
        return 0;
    }

    long value = n;
    return value * (value + 1) / 2;
}
```

- **Time Complexity:** `O(1)`
- **Space Complexity:** `O(1)`
- **Edge Case Note:** Casting to `long` avoids 32-bit integer overflow when `n` is large (for example, `n = 100,000`).

---

## Worked Example 2: Contains Duplicate

### Problem

Given an integer array `numbers`, return `true` if any value appears at least twice, and `false` if every element is distinct.

```text
Input:  [1, 2, 3, 2]
Output: true

Input:  [1, 2, 3, 4]
Output: false
```

### Brute Force Approach

Compare every pair of elements:

```csharp
bool ContainsDuplicateBruteForce(int[] numbers)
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

- **Time Complexity:** `O(n²)`
- **Space Complexity:** `O(1)`

### Spot the Bottleneck

For each element, we scan all remaining elements again just to ask: *"Have I seen this value before?"*

### Optimized Approach (Hash Set)

Store visited numbers in a `HashSet<int>` so lookups take `O(1)` average time:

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

- **Time Complexity:** `O(n)` average
- **Space Complexity:** `O(n)`

Notice the **time-space trade-off**: we use extra memory to dramatically reduce runtime.

> An alternative is sorting the array first and checking adjacent elements: `O(n log n)` time and less extra space (depending on the sort), though it modifies the array order.

---

## Worked Example 3: Two Sum

### Problem

Given an array of integers `numbers` and an integer `target`, return the indices of two distinct elements whose sum equals `target`. Return `[-1, -1]` if no pair exists.

```text
Input:  numbers = [2, 7, 11, 15], target = 9
Output: [0, 1]   (because 2 + 7 = 9)
```

### Brute Force Approach

Try every pair `(i, j)` with `j > i`:

```csharp
int[] TwoSumBruteForce(int[] numbers, int target)
{
    for (int i = 0; i < numbers.Length; i++)
    {
        for (int j = i + 1; j < numbers.Length; j++)
        {
            if (numbers[i] + numbers[j] == target)
            {
                return new[] { i, j };
            }
        }
    }

    return new[] { -1, -1 };
}
```

- **Time Complexity:** `O(n²)`
- **Space Complexity:** `O(1)`

### Key Observation

When looking at `numbers[i]`, we already know the exact partner we need:

```text
complement = target - numbers[i]
```

Instead of scanning the array for `complement`, store each previously seen value and its index in a `Dictionary<int, int>`.

### Optimized Approach (Hash Map)

```csharp
int[] TwoSum(int[] numbers, int target)
{
    Dictionary<int, int> seen = new Dictionary<int, int>();

    for (int i = 0; i < numbers.Length; i++)
    {
        int complement = target - numbers[i];

        if (seen.TryGetValue(complement, out int complementIndex))
        {
            return new[] { complementIndex, i };
        }

        if (!seen.ContainsKey(numbers[i]))
        {
            seen[numbers[i]] = i;
        }
    }

    return new[] { -1, -1 };
}
```

### Trace Example

```text
numbers = [2, 7, 11, 15], target = 9

i = 0 | val = 2 | complement = 7 | seen contains 7? No  | add 2 -> 0
i = 1 | val = 7 | complement = 2 | seen contains 2? Yes | return [0, 1]
```

- **Time Complexity:** `O(n)` average
- **Space Complexity:** `O(n)`

---

## Common Mistakes to Avoid

### 1. Jumping Straight Into Code

Writing code before fully understanding the problem often leads to rewriting everything or missing key requirements.

### 2. Ignoring Edge Cases

Always ask: what happens if the input is...

- Empty (`[]`, `""`)
- Size 1 (`[5]`)
- All identical (`[3, 3, 3]`)
- Contains `0` or negative numbers (`[-5, 0, -2]`)
- Already sorted or reverse sorted
- At the minimum or maximum integer limit (overflow risk)

### 3. Off-by-One Errors

Confusing `<` with `<=`, or `n` with `n - 1`, especially when indexing arrays or writing loops.

### 4. Premature Optimization

Trying to write a clever one-pass solution before you can solve the problem correctly makes debugging harder.

### 5. Not Checking Assumptions

For example, assuming an array is sorted when the problem didn't guarantee it, or assuming all values are positive.

---

## Effective Debugging Strategy

When your solution fails a test case:

1. **Find the smallest failing input** — a 3-element array is far easier to trace than a 100-element array.
2. **Trace by hand** — write down variable values after each iteration.
3. **Compare expected vs actual** — identify the exact step where your code diverged from your logic.
4. **Check boundary conditions** — inspect loop start, loop end, and `if` conditions.
5. **Re-test all cases** — after fixing the bug, rerun both the failing case and earlier passing cases.

---

## Quick Pre-Submission Checklist

```text
[ ] Did I handle empty / single-element inputs?
[ ] Could any variable overflow int? (consider long)
[ ] Are all array/string indices strictly within bounds?
[ ] Does every loop terminate?
[ ] Did I avoid modifying input data unless allowed?
[ ] Does my time & space complexity fit the constraints?
```

---

## Key Takeaways

```text
• Use problem constraints to estimate the target time complexity early.

• Always start with a simple, correct solution (often brute force).

• Optimize by removing repeated work, picking better data structures,
  or spotting mathematical relationships.

• Common optimization pattern: trade O(n) space for faster O(1) lookups.

• Watch out for overflow, off-by-one errors, and hidden assumptions.

• Debug using the smallest failing input and a manual trace table.
```

---

# Next Topic

➡️ **Conditions & Loops**
