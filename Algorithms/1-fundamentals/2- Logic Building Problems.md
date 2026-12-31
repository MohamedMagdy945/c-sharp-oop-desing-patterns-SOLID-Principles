# Logic Building Problems

Logic building is the ability to analyze a problem, understand its requirements, identify the relationships between its inputs and outputs, and construct a correct solution through a sequence of logical steps.

It is one of the fundamental skills in programming because writing code is only the implementation of a solution. The more important skill is being able to **discover, reason about, and validate the solution before writing the code**.

## Problem-Solving Process

### 1. Understand the Problem

Before thinking about code, make sure the problem is completely understood.

Ask:

- What exactly is the problem asking?
    
- What information is given?
    
- What result is required?
    
- What are the constraints?
    
- Are there any special rules or conditions?
    
- What cases might behave differently?
    

Do not start coding while the problem is still unclear.

---

### 2. Identify Inputs and Outputs

Clearly define the relationship between the input and the expected output.

For example:

```text
Input:
An array of integers

Output:
The largest element in the array
```

Determine:

- Input type
    
- Input size
    
- Output type
    
- Valid values
    
- Possible invalid or empty inputs
    

This helps establish exactly what the algorithm must accomplish.

---

### 3. Work Through Examples

Use small examples to understand the behavior of the problem.

For each example:

```text
Input  →  Processing  →  Output
```

Try to manually solve the example without writing code.

Examples are useful for discovering:

- Patterns
    
- Conditions
    
- Relationships
    
- Edge cases
    
- Possible mistakes in interpretation
    

---

### 4. Break the Problem Down

Large problems should not be attacked as one block.

Divide the problem into smaller tasks.

For example:

```text
Problem
   ↓
Understand input
   ↓
Process each element
   ↓
Apply condition
   ↓
Store required result
   ↓
Return output
```

Each step should have a clear purpose.

If a problem is still difficult to explain in simple steps, it probably needs to be broken down further.

---

### 5. Identify the Required Logic

Determine what operations are actually necessary to transform the input into the output.

Consider:

- Conditions
    
- Loops
    
- Comparisons
    
- Counters
    
- Accumulators
    
- Variables
    
- Data structures
    
- Mathematical relationships
    
- Searching
    
- Sorting
    
- Recursion
    

The goal is to find the **simplest correct logic**, not immediately the most complicated solution.

---

### 6. Consider Different Approaches

A problem can often be solved in multiple ways.

Start with a straightforward approach, then consider whether a better solution exists.

For example:

```text
Brute Force
     ↓
Correctness
     ↓
Identify unnecessary work
     ↓
Optimize
     ↓
Efficient Solution
```

Compare solutions based on:

- Correctness
    
- Simplicity
    
- Time complexity
    
- Space complexity
    
- Maintainability
    

An optimized solution is valuable, but a correct and understandable solution should come first.

---

### 7. Write Pseudocode

Before implementing the solution, describe the algorithm using simple language or pseudocode.

Example:

```text
Set maximum to the first element

For each element in the array:
    If the current element is greater than maximum:
        Update maximum

Return maximum
```

Pseudocode separates **problem-solving from programming language syntax**.

---

### 8. Implement the Algorithm

Once the algorithm is clear, translate it into code.

At this stage, the programming language should mainly be used to express an already-defined solution.

The implementation should:

- Follow the planned algorithm
    
- Use meaningful names
    
- Avoid unnecessary complexity
    
- Handle expected edge cases
    
- Follow the language's conventions
    

---

### 9. Test the Solution

Testing should not only confirm that the solution works for the provided example.

Create different test cases.

#### Normal Cases

Typical inputs expected by the problem.

#### Edge Cases

Inputs at the boundaries of the problem.

Examples:

- Empty input
    
- Single element
    
- Zero
    
- Negative values
    
- Very large values
    
- Duplicate values
    
- Already sorted data
    
- Reverse-sorted data
    

#### Invalid Cases

Inputs that violate the stated requirements, when invalid input handling is relevant.

---

### 10. Trace the Algorithm

When a solution is difficult to understand or debug, manually trace its execution.

Create a table showing how important variables change.

```text
Step | Current Value | Result | Condition
-----|---------------|--------|-----------
  1  |      5        |   5    |     -
  2  |      8        |   8    |     ✓
  3  |      3        |   8    |     ✗
```

Tracing helps identify:

- Incorrect conditions
    
- Wrong variable updates
    
- Infinite loops
    
- Incorrect assumptions
    
- Missing edge cases
    

---

### 11. Prove Correctness

A solution should not only appear to work; there should be a reason why it works.

Ask:

> Why does this algorithm produce the correct result for every valid input?

Check whether every important case is handled.

For more advanced problems, correctness can be reasoned about using:

- Invariants
    
- Induction
    
- Case analysis
    
- Mathematical reasoning
    

---

### 12. Analyze Complexity

After obtaining a correct solution, analyze its efficiency.

#### Time Complexity

Determine how the amount of work grows as the input size increases.

Examples:

```text
O(1)
O(log n)
O(n)
O(n log n)
O(n²)
```

#### Space Complexity

Determine how much additional memory the algorithm requires.

The objective is to understand the trade-offs between different approaches.

---

### 13. Optimize

Once the solution is correct, look for opportunities to improve it.

Ask:

- Can unnecessary loops be removed?
    
- Can repeated calculations be avoided?
    
- Can a better data structure be used?
    
- Can the number of operations be reduced?
    
- Can time be traded for space?
    
- Can space be reduced without significantly increasing time?
    

Optimization should come **after understanding and validating the basic solution**.

---

## Common Problem-Solving Techniques

As problem-solving skills develop, recognize common patterns and techniques:

- Brute Force
    
- Two Pointers
    
- Sliding Window
    
- Frequency Counting
    
- Hashing
    
- Prefix Sum
    
- Binary Search
    
- Recursion
    
- Backtracking
    
- Divide and Conquer
    
- Greedy Approach
    
- Dynamic Programming
    

The objective is not to memorize solutions, but to recognize **when a particular technique is appropriate**.

---

## Questions to Ask Before Coding

Before writing the first line of code:

```text
What is the problem?

What are the inputs?

What is the expected output?

What are the constraints?

What are the edge cases?

Can I solve it manually?

What pattern do I see?

Can I break it into smaller steps?

What is the simplest correct approach?

Can I improve it?

What is its time complexity?

What is its space complexity?
```

---

## Recommended Practice Cycle

For every problem, follow the same process:

```text
Read
 ↓
Understand
 ↓
Identify Input / Output
 ↓
Analyze Examples
 ↓
Break Down
 ↓
Find the Logic
 ↓
Write Pseudocode
 ↓
Implement
 ↓
Test
 ↓
Trace
 ↓
Analyze Complexity
 ↓
Optimize
 ↓
Review
```

The purpose of logic-building practice is not to memorize how individual problems are solved. It is to develop a **repeatable problem-solving process** that can be applied to unfamiliar problems.

> **Understand the problem first. Build the logic second. Write the code last.**