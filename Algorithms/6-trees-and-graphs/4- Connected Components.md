# Connected Components

In an undirected graph, a **Connected Component** is a maximal group of vertices such that every vertex in the group can reach every other vertex in the group.

```text
Component 1        Component 2      Component 3
 (0) ─── (1)         (3) ─── (4)        (5)
  │
 (2)
```

Total connected components = **`3`**.

*(Many real problems hide this pattern: **Number of Islands**, **Number of Provinces**, **Friends Circles**, **Networks to Connect**.)*

---

## Finding All Connected Components (DFS or BFS)

Loop through **every vertex `0..V-1`**. Whenever you hit an unvisited vertex, start a DFS/BFS to mark its entire component and increment the counter!

```cpp
#include <vector>
using namespace std;

void DFS(int u, const vector<vector<int>>& adj, vector<bool>& visited, int& size)
{
    visited[u] = true;
    size++;

    for (int v : adj[u])
    {
        if (!visited[v])
        {
            DFS(v, adj, visited, size);
        }
    }
}

vector<int> GetComponentSizes(int V, const vector<vector<int>>& adj)
{
    vector<bool> visited(V, false);
    vector<int> sizes;

    for (int i = 0; i < V; i++)
    {
        if (!visited[i])
        {
            int compSize = 0;
            DFS(i, adj, visited, compSize);
            sizes.push_back(compSize);
        }
    }

    return sizes;   // sizes.size() == number of connected components!
}
```

- **Time Complexity:** **`O(V + E)`** (each node and edge visited once across the entire loop)
- **Space Complexity:** **`O(V)`**

---

## Labeling Nodes with Their Component ID

If you later receive many queries *"Are `u` and `v` in the same component?"*, store `componentId[u]` instead of a boolean `visited`:

```cpp
// Answer "same component?" in O(1)!
bool SameComponent(int u, int v, const vector<int>& componentId)
{
    return componentId[u] == componentId[v];
}
```

- **Static graph (no new edges added):** DFS/BFS labeling gives `O(V + E)` build and `O(1)` query.
- **Dynamic graph (edges added over time):** use **DSU (Disjoint Set Union)**!

---

## Classic Grid Version: Number of Islands

```cpp
#include <vector>
using namespace std;

void MarkIsland(int r, int c, vector<vector<char>>& grid)
{
    int rows = static_cast<int>(grid.size());
    int cols = static_cast<int>(grid[0].size());

    if (r < 0 || r >= rows || c < 0 || c >= cols || grid[r][c] != '1') return;

    grid[r][c] = '0';
    MarkIsland(r - 1, c, grid);
    MarkIsland(r + 1, c, grid);
    MarkIsland(r, c - 1, grid);
    MarkIsland(r, c + 1, grid);
}

int NumIslands(vector<vector<char>> grid)
{
    int rows = static_cast<int>(grid.size());
    int cols = rows ? static_cast<int>(grid[0].size()) : 0;
    int islands = 0;

    for (int r = 0; r < rows; r++)
    {
        for (int c = 0; c < cols; c++)
        {
            if (grid[r][c] == '1')
            {
                MarkIsland(r, c, grid);
                islands++;
            }
        }
    }

    return islands;
}
```

---

## Useful Facts

- To connect **`C`** separate components into **1** connected graph, you need at least **`C - 1`** new edges!
- An **isolated vertex** (degree `0`) still counts as **1** connected component.
- For **directed graphs**, reachability isn't symmetric — the equivalent concept is **Strongly Connected Components (SCCs)** (Kosaraju's or Tarjan's algorithm).

---

## Common Pitfalls

- **Starting traversal only from node `0`** — misses disconnected components!
- **Forgetting isolated nodes** (vertices with zero edges in input).
- **Treating directed graphs as undirected** when asked for strong connectivity.
- **Stack overflow on large grids/chains** — use BFS or iterative DFS when `V` or `rows * cols` is large.

---

## Key Takeaways

```text
• Loop over ALL vertices 0..V-1; each unvisited vertex starts a new component.

• Works identically with DFS, BFS, or DSU.

• Time: O(V + E), Space: O(V).

• Connecting C components requires at least C - 1 new edges.

• Static queries -> store componentId[]; dynamic edge additions -> use DSU.
```

---

# Next Topic

➡️ **Cycle Detection** (`5- Cycle Detection.md`)
