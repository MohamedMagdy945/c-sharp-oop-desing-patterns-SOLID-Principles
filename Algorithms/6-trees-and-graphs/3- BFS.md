# Breadth-First Search (BFS)

**Breadth-First Search (BFS)** explores a graph **layer by layer** in expanding waves outward from the starting node, using a **Queue (FIFO)**.

Because it visits all nodes at distance `1`, then distance `2`, then distance `3`, **BFS guarantees the shortest path (fewest edges) in any unweighted graph!**

```text
Graph:          0           ← Layer 0 (dist = 0)
              /   \
             1     2        ← Layer 1 (dist = 1)
            / \     \
           3   4     5      ← Layer 2 (dist = 2)

BFS order:  0, 1, 2, 3, 4, 5
```

---

## Standard BFS Template (Shortest Distances!)

Using `dist` initialized to `-1` serves as **both** the `visited` flag and the shortest-distance array!

```cpp
#include <queue>
#include <vector>
using namespace std;

vector<int> BFSDistances(int V, int start, const vector<vector<int>>& adj)
{
    vector<int> dist(V, -1);   // -1 means unvisited
    queue<int> q;

    dist[start] = 0;           // Mark BEFORE pushing!
    q.push(start);

    while (!q.empty())
    {
        int u = q.front();
        q.pop();

        for (int v : adj[u])
        {
            if (dist[v] == -1)
            {
                dist[v] = dist[u] + 1;
                q.push(v);     // Mark BEFORE pushing so v is never queued twice!
            }
        }
    }

    return dist;
}
```

- **Time Complexity:** **`O(V + E)`**
- **Space Complexity:** **`O(V)`**

> **Golden Rule:** Always mark a node **visited when you PUSH it**, **NOT** when you pop it! Marking on pop allows the same node to be pushed into the queue many times, wasting memory and time.

---

## Reconstructing the Shortest Path

Keep a `parent` array: whenever you discover `v` from `u`, set `parent[v] = u`. Then walk backward from `target` to `start` and reverse!

```cpp
#include <algorithm>
#include <vector>
using namespace std;

vector<int> BuildPath(int start, int target, const vector<int>& parent)
{
    vector<int> path;
    for (int curr = target; curr != -1; curr = parent[curr])
    {
        path.push_back(curr);
    }
    reverse(path.begin(), path.end());
    return (path.front() == start) ? path : vector<int>{};
}
```

---

## Multi-Source BFS (Super Useful Pattern!)

Need the shortest distance from **ANY** of several starting cells (e.g., *Rotting Oranges*, *01 Matrix*, *distance to nearest exit*)?

Simply **push ALL starting sources into the queue at once** with `dist[src] = 0` before the `while` loop starts! Every wave expands simultaneously from all sources in **`O(V + E)`** total time.

---

## Grid BFS (Shortest Path in a Maze)

```cpp
#include <queue>
#include <utility>
#include <vector>
using namespace std;

int ShortestPathGrid(const vector<vector<int>>& grid)   // 0 = open, 1 = wall
{
    int rows = static_cast<int>(grid.size());
    int cols = static_cast<int>(grid[0].size());
    if (grid[0][0] == 1 || grid[rows - 1][cols - 1] == 1) return -1;

    vector<vector<int>> dist(rows, vector<int>(cols, -1));
    queue<pair<int, int>> q;

    dist[0][0] = 0;
    q.push({0, 0});

    int dr[4] = {-1, 1, 0, 0};
    int dc[4] = {0, 0, -1, 1};

    while (!q.empty())
    {
        auto [r, c] = q.front();
        q.pop();

        if (r == rows - 1 && c == cols - 1) return dist[r][c];

        for (int d = 0; d < 4; d++)
        {
            int nr = r + dr[d];
            int nc = c + dc[d];

            if (nr >= 0 && nr < rows && nc >= 0 && nc < cols &&
                grid[nr][nc] == 0 && dist[nr][nc] == -1)
            {
                dist[nr][nc] = dist[r][c] + 1;
                q.push({nr, nc});
            }
        }
    }

    return -1;
}
```

---

## DFS vs BFS Quick Guide

| Feature | DFS | BFS |
|---|---|---|
| Data structure | Stack / Recursion | **Queue (FIFO)** |
| Shortest path (unweighted)? | No | **Yes!** |
| Memory on deep vs wide graphs | `O(depth)` (small on wide trees) | `O(width)` (small on narrow chains) |
| Risk of call-stack overflow | Yes (if recursive) | **No** (always iterative) |
| Best for | Cycles, topo sort, backtracking, components | **Shortest path**, level-order, multi-source spread |

---

## Bonus: Weighted Graphs?

- Edge weights are only **`0` and `1`** → **0-1 BFS** using a `std::deque` (`push_front` for weight `0`, `push_back` for weight `1`) in **`O(V + E)`**!
- Non-negative general weights → **Dijkstra's Algorithm** (`O((V + E) log V)`).

---

## Common Pitfalls

- **Marking visited on pop instead of push** → duplicate queue entries & slowdowns.
- **Using BFS on a weighted graph** expecting shortest distances (BFS minimizes *number of edges*, not total weight!).
- **Forgetting start/target wall check** in grid mazes.
- **Using recursion instead of a queue** — BFS is always iterative.

---

## Key Takeaways

```text
• BFS explores level by level with a Queue -> O(V + E) time, O(V) space.

• Guarantees the shortest path (fewest edges) in unweighted graphs.

• Always mark visited / set dist[] BEFORE pushing into the queue.

• Multi-source BFS starts by pushing ALL sources with dist = 0 at once.

• Weighted edges? Use 0-1 BFS (deque) for 0/1 weights or Dijkstra for >= 0 weights.
```

---

# Next Topic

➡️ **Connected Components** (`4- Connected Components.md`)
