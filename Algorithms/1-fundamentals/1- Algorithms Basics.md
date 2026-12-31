# Algorithms Basics

## What Is an Algorithm?

An **algorithm** is a finite sequence of clear steps used to solve a problem or perform a task.

### Example

Suppose we want to find the largest number in an array:

```text
Input: [4, 7, 2, 9, 5]

1. Start with the first number as the largest.
2. Compare it with the next number.
3. If the next number is larger, update the largest value.
4. Repeat until all numbers are checked.
5. Return the largest number.

Output: 9
```

The steps above form an algorithm.

---

# Characteristics of a Good Algorithm

A good algorithm usually has the following characteristics:

## 1. Input

An algorithm may receive zero or more inputs.

Example:

```text
Array: [1, 2, 3, 4, 5]
Target: 3
```

---

## 2. Output

An algorithm should produce a result.

Example:

```text
Input: [1, 2, 3, 4, 5]
Target: 3

Output: Target found at index 2
```

---

## 3. Definiteness

Every step must be clear and unambiguous.

Bad:

```text
Find the number quickly.
```

Good:

```text
Check each element one by one until the target is found.
```

---
 
## 4. Finiteness

An algorithm must eventually stop.

For example:

```text
for each element in the array
    check the element
```

The loop stops after checking all elements.

---

## 5. Correctness

An algorithm should produce the correct result for valid inputs.

For example:

```text
Input: [4, 7, 2, 9]
Expected Output: 9
```

If the algorithm always returns `9` as the largest number, it is correct for this input.

---

# Algorithm vs Program

An **algorithm** is the logical solution to a problem.

A **program** is the implementation of that solution using a programming language.

### Example

### Algorithm

```text
1. Receive two numbers.
2. Add them together.
3. Return the result.
```

### C#

```csharp
int Add(int a, int b)
{
    return a + b;
}
```

The algorithm describes **what steps to perform**.

The program implements those steps using code.

---

# How to Think About an Algorithm

When solving a problem, ask these questions:

```text
1. What is the problem?

2. What are the inputs?

3. What is the expected output?

4. What rules or constraints exist?

5. What is the simplest possible solution?

6. Can the solution be improved?

7. What is the time complexity?

8. What is the space complexity?
```

---

# Example: Finding a Number

Given an array:

```text
[4, 7, 2, 9, 5]
```

Find the number `9`.

## Simple Algorithm

```text
Start from the first element.

Compare each element with 9.

If an element equals 9:
    Return its index.

If the end of the array is reached:
    Return "Not Found".
```

This algorithm is called **Linear Search**.

---

# Algorithm Correctness

An algorithm is correct if it produces the expected result for all valid inputs.

To verify correctness, test different cases.

### Normal Case

```text
Input: [1, 2, 3]
Target: 2

Output: Found
```

### Target Does Not Exist

```text
Input: [1, 2, 3]
Target: 5

Output: Not Found
```

### Empty Input

```text
Input: []

Output: Not Found
```

### Edge Case

```text
Input: [5]

Target: 5

Output: Found
```

Thinking about **edge cases** is an important part of algorithm design.

---

# Brute Force

A **brute-force algorithm** solves a problem using the simplest and most direct approach.

It may not be the fastest solution, but it is often the best place to start.

### Example

Find whether an array contains a duplicate.

```text
[1, 2, 3, 2]
```

A brute-force approach:

```text
Compare every element with every other element.
```

Conceptually:

```text
for each element:
    compare it with all other elements
```

This solution is simple but may become slow for large inputs.

Later, we can improve it using a **Hash Set**.

---

# Algorithm Efficiency

Different algorithms can solve the same problem with different levels of efficiency.

Example: Searching for a number.

### Linear Search

```text
[1, 2, 3, 4, 5, 6, 7, 8, 9]
```

Check elements one by one.

```text
1 → 2 → 3 → 4 → 5 → ...
```

Worst case:

```text
O(n)
```

---

### Binary Search

If the data is sorted:

```text
[1, 2, 3, 4, 5, 6, 7, 8, 9]
```

Check the middle:

```text
        5
      /   \
  1-4       6-9
```

Then eliminate half of the remaining elements.

Worst case:

```text
O(log n)
```

Both algorithms solve the same problem, but Binary Search is more efficient for large sorted data.

---

# Time Complexity

**Time Complexity** describes how the running time of an algorithm grows as the input size increases.

We usually express it using **Big O notation**.

Examples:

```text
O(1)      Constant

O(log n)  Logarithmic

O(n)      Linear

O(n log n)

O(n²)     Quadratic

O(2ⁿ)     Exponential

O(n!)     Factorial
```

We will study Big O and complexity analysis in detail in the next section.

---

# Space Complexity

**Space Complexity** describes how much additional memory an algorithm needs as the input size grows.

Example:

```csharp
int FindFirst(int[] numbers)
{
    return numbers[0];
}
```

This uses:

```text
O(1) extra space
```

Another example:

```csharp
int[] CopyArray(int[] numbers)
{
    int[] copy = new int[numbers.Length];

    for (int i = 0; i < numbers.Length; i++)
    {
        copy[i] = numbers[i];
    }

    return copy;
}
```

This creates another array proportional to the input size:

```text
O(n) extra space
```

---

# A General Problem-Solving Process

When solving an algorithm problem, follow this process:

```text
┌─────────────────────┐
│ Understand Problem  │
└──────────┬──────────┘
           ↓
┌─────────────────────┐
│ Identify Input      │
│ and Output          │
└──────────┬──────────┘
           ↓
┌─────────────────────┐
│ Understand          │
│ Constraints         │
└──────────┬──────────┘
           ↓
┌─────────────────────┐
│ Think of a Simple   │
│ Solution            │
└──────────┬──────────┘
           ↓
┌─────────────────────┐
│ Implement           │
└──────────┬──────────┘
           ↓
┌─────────────────────┐
│ Test Edge Cases     │
└──────────┬──────────┘
           ↓
┌─────────────────────┐
│ Analyze Complexity  │
└──────────┬──────────┘
           ↓
┌─────────────────────┐
│ Optimize if Needed  │
└─────────────────────┘
```

---

# Key Takeaways

```text
• An algorithm is a sequence of steps used to solve a problem.

• Algorithms should be clear, finite, and correct.

• Always understand the input, output, and constraints first.

• Start with a simple solution before trying to optimize.

• Test normal cases and edge cases.

• Multiple algorithms can solve the same problem.

• Time Complexity measures how execution time grows.

• Space Complexity measures how memory usage grows.

• Big O notation helps us compare algorithm efficiency.
```

---

# Next Topic

➡️ **Logic Buildinng Problems**