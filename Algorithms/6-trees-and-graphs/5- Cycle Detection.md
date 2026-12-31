# Cycle Detection

A **cycle** exists when a path starts and ends at the same vertex without repeating edges.

**Critical difference:** Cycle detection works **differently** for **undirected** graphs vs **directed** graphs! Using the wrong rule causes subtle bugs.

---

## Part 1: Undirected Graph Cycle Detection

In an undirected graph, every edge `(u, v)` appears in **both** `adj[u]` and `adj[v]`. Stepping straight back to the **`parent`** you just came from is **NOT** a cycle!

**Rule:** A cycle exists if DFS hits a **visited** neighbor `v` where **`v != parent`**.

```text
(0) ─── (1)
  \     /      From 0 -> 1 -> 2 -> sees 0 (visited, and 0 != parent 1) => CYCLE!
   \   /
    (2)
```

```cpp
#include <vector>
using namespace std;

bool HasCycleUndirectedDFS(
    int u,
    int parent,
    const vector<vector<int>>& adj,
    vector<bool>& visited)
{
    visited[u] = true;

    for (int v : adj[u])
    {
        if (!visited[v])
        {
            if (HasCycleUndirectedDFS(v, u, adj, visited)) return true;
        }
        else if (v != parent)
        {
            return true;   // Back-edge to an already-visited non-parent!
        }
    }

    return false;
}

bool HasCycleUndirected(int V, const vector<vector<int>>& adj)
{
    vector<bool> visited(V, false);
    for (int i = 0; i < V; i++)
    {
        if (!visited[i] && HasCycleUndirectedDFS(i, -1, adj, visited))
        {
            return true;
        }
    }
    return false;
}
```

- **Time:** `O(V + E)` | **Space:** `O(V)`
- *(Alternative: **DSU** — if `find(u) == find(v)` before unioning edge `(u, v)`, that edge closes a cycle!)*

---

## Part 2: Directed Graph Cycle Detection (3-Color DFS!)

Why doesn't the undirected rule work on directed graphs? Look at this **DAG** (NO cycle!):

```text
  (0) ──► (1)
   │       │
   ▼       ▼
  (2) ──► (3)
```

If DFS visits `0 → 1 → 3`, then backtracks and visits `0 → 2 → 3`, node `3` is **already visited** — yet there is **NO cycle**!

**Solution: Track 3 states (`color[]`):**
- **`0` (Unvisited / White)** — never seen yet
- **`1` (Visiting / Gray)** — currently **on the active DFS recursion stack**
- **`2` (Done / Black)** — completely finished exploring

**Rule:** A cycle exists **if and only if** DFS sees an edge to a node with **`state == 1` (currently on the active path)**!

```cpp
#include <vector>
using namespace std;

bool HasCycleDirectedDFS(
    int u,
    const vector<vector<int>>& adj,
    vector<int>& state)
{
    state[u] = 1;   // Gray: entering active recursion stack

    for (int v : adj[u])
    {
        if (state[v] == 1) return true;   // Back-edge to ancestor on stack -> CYCLE!
        if (state[v] == 0 && HasCycleDirectedDFS(v, adj, state)) return true;
    }

    state[u] = 2;   // Black: finished (safe node)
    return false;
}

bool HasCycleDirected(int V, const vector<vector<int>>& adj)
{
    vector<int> state(V, 0);
    for (int i = 0; i < V; i++)
    {
        if (state[i] == 0 && HasCycleDirectedDFS(i, adj, state))
        {
            return true;
        }
    }
    return false;
}
```

- **Time:** `O(V + E)` | **Space:** `O(V)`
- *(Alternative: **Kahn's Algorithm / Topological Sort** — if the sorted output has fewer than **`V`** nodes, a cycle exists!)*

---

## Comparison Summary

| Graph Type | DFS Approach | Alternative |
|---|---|---|
| **Undirected** | `visited[]` + ignore `parent` | **DSU** (`union(u, v)` returns `false`) |
| **Directed** | **3-color** (`0`=unvisited, `1`=visiting, `2`=done) | **Kahn's BFS** (`processed < V`) |
| **Linked List** | Fast & Slow pointers (Floyd's) | `unordered_set<Node*>` |

---

## Common Pitfalls

- **Using a 2-state `visited[]` on a directed graph** → false positive on diamond DAGs!
- **Forgetting to ignore `parent`** on an undirected graph → instantly reports a fake cycle on the very first edge.
- **Checking only from vertex `0`** → misses cycles inside disconnected components!
- **Ignoring self-loops (`u → u`)** — note that 3-color DFS naturally catches `u → u` because `state[u] == 1` when checking its neighbor `u`!

---

## Key Takeaways

```text
• Undirected cycle: hit a visited neighbor that is NOT your immediate parent
  (or use DSU).

• Directed cycle: hit a neighbor currently ON the active recursion stack
  (state == 1 in 3-color DFS, or Kahn's topo sort visits < V nodes).

• Always loop over all vertices 0..V-1 to handle disconnected graphs.
```

---

# Next Topic

➡️ **Shortest Path (Dijkstra)** (`6- Shortest Path (Dijkstra).md`)
