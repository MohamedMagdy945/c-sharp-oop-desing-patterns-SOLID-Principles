# Greedy

A **Greedy** algorithm builds a solution step by step, always making the **locally best choice right now**, hoping it leads to the **globally optimal solution** — without ever backtracking or reconsidering past decisions.

When greedy works, it is usually **fast (`O(n)` or `O(n log n)`) and super simple**.
The catch: **greedy does NOT always produce the optimal answer!**

---

## When Greedy Works vs When It Fails

### Example Where Greedy Fails: Coin Change (`{1, 3, 4}`, target `6`)

- **Greedy choice (largest coin first):** `4 + 1 + 1` → **3 coins** ❌
- **Optimal answer:** `3 + 3` → **2 coins** ✅

*(Arbitrary coin change requires **Dynamic Programming**, NOT greedy!)*

### Example Where Greedy Works: Activity Selection (Max Non-Overlapping Meetings)

Given meetings `(start, end)`, pick the **maximum number** that don't overlap.

- Sort by **earliest END time**! (Not earliest start time, not shortest duration!)
- Always pick the next meeting whose `start >= lastEnd`.

```text
Sorted by end time:
  [1───3]               ✓ pick (lastEnd = 3)
     [2─────5]          ✗ overlaps (2 < 3)
          [3───6]       ✓ pick (lastEnd = 6)
             [4─────8]  ✗ overlaps (4 < 6)
                [6──9]  ✓ pick (lastEnd = 9)
```

**Why earliest end time is optimal (exchange argument):**
Picking the meeting that finishes earliest always leaves **the most remaining time** for future meetings. Replacing any optimal schedule's first meeting with the one that ends earliest can never make the remaining room smaller!

```cpp
#include <algorithm>
#include <utility>
#include <vector>
using namespace std;

// Each pair is {start, end}
int MaxNonOverlapping(vector<pair<int, int>>& meetings)
{
    sort(meetings.begin(), meetings.end(), [](const auto& a, const auto& b)
    {
        return a.second < b.second;   // Sort by earliest END time!
    });

    int count = 0;
    int lastEnd = -1e9;

    for (const auto& [start, end] : meetings)
    {
        if (start >= lastEnd)
        {
            count++;
            lastEnd = end;
        }
    }

    return count;
}
```

- **Time:** `O(n log n)` (sorting) | **Space:** `O(1)`

---

## More Classic Greedy Examples

### 1. Jump Game (Can You Reach the Last Index?)

Track the **farthest index reachable so far**:

```cpp
#include <algorithm>
#include <vector>
using namespace std;

bool CanJump(const vector<int>& nums)
{
    int farthest = 0;

    for (int i = 0; i < static_cast<int>(nums.size()); i++)
    {
        if (i > farthest) return false;              // Stuck — can't reach i!
        farthest = max(farthest, i + nums[i]);
    }

    return true;
}
```

- **Time:** `O(n)` | **Space:** `O(1)`

### 2. Other Famous Greedy Algorithms

| Problem | Greedy Rule |
|---|---|
| **Fractional Knapsack** | Take items with highest `value / weight` ratio |
| **Huffman Coding** | Repeatedly merge the two lowest-frequency nodes |
| **Dijkstra's Shortest Path** | Repeatedly expand the closest unvisited node (non-negative weights!) |
| **Kruskal's / Prim's MST** | Repeatedly pick the cheapest edge without forming a cycle |
| **Assign Cookies / Two-Array Match** | Sort both arrays; match smallest sufficient item |

---

## How to Verify a Greedy Idea

Before trusting a greedy strategy:
1. **Try hard to break it!** Construct tiny tricky counterexamples (like coins `{1, 3, 4}` for target `6`).
2. **Check the Exchange Argument:** If you swap one choice in an optimal solution for your greedy choice, is the result still valid and at least as good?
3. **If you find even ONE counterexample** → greedy is wrong! Pivot to **Dynamic Programming** or **Backtracking**.

---

## Greedy vs Dynamic Programming

| Feature | Greedy | Dynamic Programming |
|---|---|---|
| Decisions | Makes **1** best choice, never looks back | Considers **all** choices, stores best sub-results |
| Speed | Usually `O(n)` or `O(n log n)` | Often `O(n²)` or `O(n · W)` |
| Correctness | Requires greedy-choice property | Always optimal if optimal substructure holds |

---

## Common Pitfalls

- **Picking the wrong sorting key** (e.g., sorting intervals by `start` or `length` instead of `end` in Activity Selection).
- **Skipping counterexample testing** — trusting intuition without trying to break it!
- **Using Greedy on 0/1 Knapsack or arbitrary Coin Change** (those require DP).
- **Using Dijkstra with negative edge weights** (greedy assumption breaks when a later edge reduces distance!).

---

## Key Takeaways

```text
• Greedy picks the locally best option at every step — fast and clean when valid.

• Most greedy solutions start by sorting (or using a priority queue).

• ALWAYS try to break your greedy rule with small counterexamples first.
  One counterexample means switch to DP!

• Classic greedy wins: Activity Selection (earliest end), Jump Game,
  Fractional Knapsack, Dijkstra (non-negative weights), and MST.
```

---

# Next Section

➡️ **Trees and Graphs** (`6-trees-and-graphs/1- Tree Traversal.md`)
