# Graphs

A **graph** `G = (V, E)` models relationships between objects: a set of **vertices (nodes)** `V` connected by **edges** `E`.

Trees are actually a special case of graphs (connected and acyclic). General graphs can have **cycles**, **disconnected pieces**, **directions**, and **weights**.

Real-world examples: road maps, social networks, web links, package dependencies, computer networks, and grids/mazes (implicit graphs!).

---

## Core Terminology

```text
Undirected graph                 Directed graph (Digraph)
   (0) ─── (1)                      (0) ──► (1)
    │       │                        ▲       │
    │       │                        │       ▼
   (2) ─── (3)                      (2) ◄── (3)
```

- **Undirected vs Directed:** edges work both ways vs one-way arrows (`u → v`).
- **Weighted vs Unweighted:** edges carry a cost/distance (e.g., `5 km`) vs all edges equal.
- **Degree (undirected):** number of edges touching a vertex.
  - **Directed:** **in-degree** (incoming arrows) and **out-degree** (outgoing arrows).
- **Path:** a sequence of vertices connected by edges.
- **Cycle:** a path that starts and ends at the same vertex.
- **Connected Component:** a maximal group of vertices where every vertex can reach every other vertex.
- **DAG (Directed Acyclic Graph):** directed graph with **no cycles** (used for dependencies & Topological Sort).

---

## 3 Ways to Represent a Graph

Suppose we have `V = 4` vertices (`0..3`) and undirected edges: `(0,1), (0,2), (1,3), (2,3)`.

### 1. Adjacency List (Default Choice!)

Store a list of neighbors for each vertex.

```text
0: [1, 2]
1: [0, 3]
2: [0, 3]
3: [1, 2]
```

```cpp
#include <utility>
#include <vector>
using namespace std;

// Unweighted undirected graph with V vertices (0-indexed)
int V = 4;
vector<vector<int>> adj(V);

auto addUndirectedEdge = [&](int u, int v)
{
    adj[u].push_back(v);
    adj[v].push_back(u);   // Omit this line for a directed graph!
};

addUndirectedEdge(0, 1);
addUndirectedEdge(0, 2);
addUndirectedEdge(1, 3);
addUndirectedEdge(2, 3);

// Weighted graph: store {neighbor, weight}
vector<vector<pair<int, int>>> wAdj(V);
wAdj[0].push_back({1, 5});   // 0 --(5)--> 1
```

### 2. Adjacency Matrix

A `V × V` grid where `matrix[u][v]` is `1` (or edge weight) if edge `u → v` exists, else `0` (or `INF`).

```text
     0  1  2  3
  0 [0, 1, 1, 0]
  1 [1, 0, 0, 1]
  2 [1, 0, 0, 1]
  3 [0, 1, 1, 0]
```

```cpp
vector<vector<int>> matrix(V, vector<int>(V, 0));
matrix[0][1] = 1;
matrix[1][0] = 1;   // Undirected
```

### 3. Edge List

Simply store every edge as a tuple/struct `(weight, u, v)` — ideal for **Kruskal's MST** and **Bellman-Ford**, where algorithms loop over all edges.

```cpp
#include <tuple>
#include <vector>
using namespace std;

vector<tuple<int, int, int>> edges;   // {weight, u, v}
edges.emplace_back(5, 0, 1);
edges.emplace_back(2, 1, 3);
```

---

## Representation Comparison

| Operation / Metric | Adjacency List | Adjacency Matrix | Edge List |
|---|---|---|---|
| **Space** | **`O(V + E)`** | `O(V²)` | `O(E)` |
| Check if edge `(u, v)` exists | `O(deg(u))` | **`O(1)`** | `O(E)` |
| Iterate all neighbors of `u` | **`O(deg(u))`** | `O(V)` | `O(E)` |
| Add edge | **`O(1)`** | **`O(1)`** | **`O(1)`** |
| Best for | **Sparse graphs** (almost all problems!) | Dense graphs (`E ≈ V²`), small `V` (Floyd-Warshall) | Sorting/scanning all edges (Kruskal, Bellman-Ford) |

> **Rule of thumb:** If `V = 100,000` and `E = 200,000`, an adjacency matrix requires `10¹⁰` integers (~**40 GB RAM** → crash!). An adjacency list uses only a few MB.

---

## Grids as Implicit Graphs

A 2D grid (`rows × cols`) is a graph where each cell `(r, c)` has up to 4 neighbors — no need to build an explicit adjacency list!

```cpp
int dr[4] = {-1, 1, 0, 0};   // Up, Down, Left, Right
int dc[4] = {0, 0, -1, 1};

for (int d = 0; d < 4; d++)
{
    int nr = r + dr[d];
    int nc = c + dc[d];

    if (nr >= 0 && nr < rows && nc >= 0 && nc < cols)
    {
        // Valid neighbor (nr, nc)!
    }
}
```

---

## Quick Preview: Traversing with `visited[]`

Unlike trees, graphs can contain **cycles**, so DFS and BFS **must** track visited vertices to avoid infinite loops!

```cpp
#include <vector>
using namespace std;

void DFS(int u, const vector<vector<int>>& adj, vector<bool>& visited)
{
    visited[u] = true;

    for (int neighbor : adj[u])
    {
        if (!visited[neighbor])
        {
            DFS(neighbor, adj, visited);
        }
    }
}

// Handle disconnected graphs by looping over ALL vertices:
int CountComponents(int V, const vector<vector<int>>& adj)
{
    vector<bool> visited(V, false);
    int components = 0;

    for (int i = 0; i < V; i++)
    {
        if (!visited[i])
        {
            DFS(i, adj, visited);
            components++;
        }
    }

    return components;
}
```

- **Time:** `O(V + E)` | **Space:** `O(V)`

*(Full deep dives on DFS, BFS, Components, Cycles, Dijkstra, DSU, and Topological Sort are in `6-trees-and-graphs/`.)*

---

## Common Pitfalls & Edge Cases

- **Forgetting `visited[]`** → infinite recursion / TLE on cyclic graphs.
- **Starting DFS/BFS only from node `0`** → misses **disconnected components**! Always check whether the problem guarantees connectivity.
- **1-based vs 0-based vertex IDs** → if input uses `1..n`, allocate `adj(n + 1)` (or subtract `1` on read).
- **Forgetting to add the reverse edge** for undirected graphs (or accidentally adding it for directed graphs!).
- **Self-loops (`u → u`) and parallel/multi-edges** between the same pair of vertices.

---

## Key Takeaways

```text
• A graph G = (V, E) models general connections — can be directed/undirected,
  weighted/unweighted, cyclic, or disconnected.

• Default to an Adjacency List (O(V + E) space) for almost all graph problems.

• Use an Adjacency Matrix only when V is small or the graph is very dense.
• Use an Edge List when algorithms iterate/sort all edges (Kruskal, Bellman-Ford).

• Always maintain a visited[] array to prevent infinite loops, and loop over
  all vertices when the graph might be disconnected.
```

---

# Next Section

➡️ **Problem Solving Techniques** (`5-problem-solving-techniques/1- Brute Force.md`)
