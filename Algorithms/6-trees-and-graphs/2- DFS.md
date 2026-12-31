# Depth-First Search (DFS)

**Depth-First Search (DFS)** explores a graph by going **as deep as possible** along each branch before backtracking. It uses a **Stack** — either implicitly via **recursion** (most common) or explicitly with `std::stack`.

```text
Graph:          0
              /   \
             1     2
            / \     \
           3   4     5

One DFS order:  0 -> 1 -> 3 -> 4 -> 2 -> 5
(Follows 0 -> 1 -> 3 all the way down before backtracking to 4, then 2 -> 5.)
```

---

## Recursive DFS Template (Adjacency List)

```cpp
#include <vector>
using namespace std;

void DFS(int u, const vector<vector<int>>& adj, vector<bool>& visited)
{
    visited[u] = true;
    // Process node u (preorder)

    for (int v : adj[u])
    {
        if (!visited[v])
        {
            DFS(v, adj, visited);
        }
    }

    // Process node u after all descendants (postorder / finish time!)
}
```

- **Time Complexity:** **`O(V + E)`** — every vertex visited once, every edge examined once (twice if undirected).
- **Space Complexity:** **`O(V)`** (`visited` array + call stack up to depth `V`).

---

## Iterative DFS (Prevents Stack Overflow!)

On deep graphs (like a path of `200,000` nodes), recursion can overflow the system call stack. Use an explicit `std::stack`:

```cpp
#include <stack>
#include <vector>
using namespace std;

void DFSIterative(int start, const vector<vector<int>>& adj, vector<bool>& visited)
{
    stack<int> st;
    st.push(start);

    while (!st.empty())
    {
        int u = st.top();
        st.pop();

        if (visited[u]) continue;   // May be pushed multiple times before popped
        visited[u] = true;

        for (int v : adj[u])
        {
            if (!visited[v])
            {
                st.push(v);
            }
        }
    }
}
```

---

## Grid DFS (Flood Fill / Number of Islands)

Mark visited cells directly (or in a separate `visited` grid) and explore the 4 directions:

```cpp
#include <vector>
using namespace std;

void FloodFill(int r, int c, vector<vector<char>>& grid)
{
    int rows = static_cast<int>(grid.size());
    int cols = static_cast<int>(grid[0].size());

    if (r < 0 || r >= rows || c < 0 || c >= cols || grid[r][c] != '1')
    {
        return;
    }

    grid[r][c] = '0';   // Mark visited

    FloodFill(r - 1, c, grid);
    FloodFill(r + 1, c, grid);
    FloodFill(r, c - 1, grid);
    FloodFill(r, c + 1, grid);
}
```

- **Time:** `O(rows · cols)` | **Space:** `O(rows · cols)` worst-case recursion depth.

---

## Classic Applications of DFS

- **Reachability:** can we get from `A` to `B`?
- **Connected Components & Flood Fill** (counting islands, coloring regions)
- **Cycle Detection** (undirected & directed graphs)
- **Topological Sort** (reverse postorder on a DAG)
- **Backtracking / Path Enumeration**
- **Bipartite Check** (2-coloring graph)
- **Bridges & Articulation Points / SCCs** (Tarjan's & Kosaraju's algorithms)

> **Important:** DFS does **NOT** guarantee the shortest path in an unweighted graph! Use **BFS** for shortest paths when all edges have equal weight.

---

## Common Pitfalls

- **Forgetting `visited[u] = true` BEFORE recursing** → infinite loop on cycles!
- **Calling DFS from only node `0`** when the graph can be **disconnected**.
- **Stack overflow** on graphs with `V ≥ 10⁵` arranged as a long chain — switch to iterative DFS!
- **Using DFS to find shortest path** — DFS may wander along a huge detour before hitting the target.

---

## Key Takeaways

```text
• DFS goes deep first using recursion (or an explicit stack).

• Always runs in O(V + E) time and O(V) space.

• Mark visited[] as soon as you enter a node to avoid infinite loops on cycles.

• Perfect for reachability, components, cycles, topological sort, and flood fill —
  NOT for shortest paths (use BFS instead).
```

---

# Next Topic

➡️ **BFS** (`3- BFS.md`)
