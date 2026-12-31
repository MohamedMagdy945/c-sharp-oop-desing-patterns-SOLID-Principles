# Disjoint Set Union (DSU / Union-Find)

**Disjoint Set Union (DSU)** — also called **Union-Find** — tracks a collection of elements partitioned into **non-overlapping groups (sets)** and supports two super-fast operations as edges are added dynamically:

1. **`find(x)`** — which group (representative root) does `x` belong to?
2. **`unite(a, b)`** — merge the groups containing `a` and `b`.

With **two simple optimizations**, both operations run in **`O(α(n))` amortized time** — where `α(n)` (inverse Ackermann function) is **≤ 4** for every realistic `n` — effectively **`O(1)`**!

---

## The Two Magic Optimizations

```text
1. Path Compression (inside find):
   Every node visited points DIRECTLY to the root afterward -> nearly flat tree!

2. Union by Size (or Rank):
   Always attach the SMALLER tree under the LARGER tree's root -> keeps height tiny!
```

```text
Before find(4):         After find(4) (path compression):
      (1)                       (1)
       │                      /  │  \
      (2)                   (2) (3) (4)
       │
      (3)
       │
      (4)
```

---

## Clean Reusable DSU Implementation (C++)

```cpp
#include <numeric>
#include <utility>
#include <vector>
using namespace std;

struct DSU
{
    vector<int> parent;
    vector<int> sz;
    int components;

    explicit DSU(int n) : parent(n), sz(n, 1), components(n)
    {
        iota(parent.begin(), parent.end(), 0);   // Each node starts as its own root
    }

    int find(int x)
    {
        if (parent[x] == x) return x;
        return parent[x] = find(parent[x]);      // Path compression!
    }

    // Returns true if a and b were in different sets (and got merged)
    // Returns false if a and b were ALREADY connected (edge forms a cycle!)
    bool unite(int a, int b)
    {
        a = find(a);
        b = find(b);
        if (a == b) return false;

        if (sz[a] < sz[b]) swap(a, b);           // Union by size: attach smaller to larger
        parent[b] = a;
        sz[a] += sz[b];
        components--;
        return true;
    }

    bool connected(int a, int b)
    {
        return find(a) == find(b);
    }

    int sizeOf(int x)
    {
        return sz[find(x)];
    }
};
```

- **Time per operation:** **`O(α(n))` ≈ `O(1)` amortized**
- **Space:** **`O(n)`**

---

## Classic Applications

### 1. Kruskal's Minimum Spanning Tree (MST)

Sort all edges by weight, and greedily add each edge if it connects two different components!

```cpp
#include <algorithm>
#include <tuple>
#include <vector>
using namespace std;

// edges: {weight, u, v}
long long KruskalMST(int V, vector<tuple<int, int, int>>& edges)
{
    sort(edges.begin(), edges.end());
    DSU dsu(V);
    long long totalWeight = 0;

    for (const auto& [w, u, v] : edges)
    {
        if (dsu.unite(u, v))   // No cycle created!
        {
            totalWeight += w;
        }
    }

    return (dsu.components == 1) ? totalWeight : -1;   // -1 if graph not connected
}
```

- **Time:** `O(E log E)` (sorting edges)

### 2. Cycle Detection (Undirected)

Loop over all edges `(u, v)`. The first time `dsu.unite(u, v)` returns **`false`**, that edge completes a cycle!

### 3. Dynamic Connectivity & Merging Accounts

- Count remaining components as edges arrive (`dsu.components`).
- Track largest component size (`maxSize = max(maxSize, dsu.sizeOf(a))`).
- Group emails/accounts that share a common email.

---

## DSU vs DFS/BFS

| Scenario | Best Choice |
|---|---|
| Edges added dynamically / streaming queries | **DSU (`O(α(n))` per op)** |
| Finding cycles while adding undirected edges | **DSU** |
| Kruskal's Minimum Spanning Tree | **DSU** |
| Need exact path between `u` and `v` or shortest path | **BFS / DFS** |
| Directed graph reachability / SCCs | **DFS / BFS** (DSU is **undirected** only!) |

---

## Common Pitfalls

- **Comparing `parent[a] == parent[b]` instead of `find(a) == find(b)`** — `parent[x]` might not point straight to the root yet!
- **Forgetting `if (a == b) return false;`** in `unite` → corrupts `sz[a]` by doubling it and wrongly decrements `components`!
- **Using DSU for edge deletion** — standard DSU only supports **merging** (adding edges), not splitting!
- **Using DSU on directed graphs** — DSU represents symmetric equivalence relations (undirected connectivity).
- **1-based node IDs (`1..n`)** — construct `DSU dsu(n + 1)` (and ignore index `0` in `components`).

---

## Key Takeaways

```text
• DSU (Union-Find) maintains dynamic connected components with O(α(n)) ≈ O(1)
  find() and unite() operations.

• Always combine BOTH optimizations: Path Compression + Union by Size/Rank.

• unite(u, v) returning false means u and v were already connected (cycle!).

• Go-to tool for Kruskal's MST, redundant connections, dynamic connectivity,
  and equivalence grouping.
```

---

# Next Topic

➡️ **Topological Sort** (`8- Topological Sort.md`)
