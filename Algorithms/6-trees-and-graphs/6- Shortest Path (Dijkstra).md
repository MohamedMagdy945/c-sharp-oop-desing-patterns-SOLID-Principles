# Shortest Path (Dijkstra's Algorithm)

**Dijkstra's Algorithm** finds the **shortest path from one source vertex** to all other vertices in a **weighted graph with NON-NEGATIVE edge weights (`w ≥ 0`)**.

It is a greedy algorithm powered by a **min-heap (`priority_queue`)**: repeatedly lock in the unvisited node with the smallest known distance, and **relax** all of its outgoing edges.

---

## Core Idea: Edge Relaxation

```text
If dist[u] + weight(u, v) < dist[v]:
    dist[v] = dist[u] + weight(u, v)
    push {dist[v], v} into min-heap
```

```text
     (1)
  0 ─────► 1
  │        │
(4)       (2)       Initial: dist = [0, INF, INF]
  │        ▼        Pop (0, 0): relax 0->1 (dist[1]=1), 0->2 (dist[2]=4)
  └──────► 2        Pop (1, 1): relax 1->2 (1+2=3 < 4 -> update dist[2]=3!)
                    Final: dist = [0, 1, 3]
```

---

## Standard C++ Implementation (`O((V + E) log V)`)

```cpp
#include <functional>
#include <limits>
#include <queue>
#include <utility>
#include <vector>
using namespace std;

// adj[u] stores {neighbor, weight} with weight >= 0
vector<long long> Dijkstra(
    int V,
    int source,
    const vector<vector<pair<int, int>>>& adj)
{
    const long long INF = numeric_limits<long long>::max() / 4;
    vector<long long> dist(V, INF);

    using State = pair<long long, int>;   // {distance, node}
    priority_queue<State, vector<State>, greater<State>> pq;

    dist[source] = 0;
    pq.push({0, source});

    while (!pq.empty())
    {
        auto [d, u] = pq.top();
        pq.pop();

        // CRITICAL: Skip stale/outdated heap entries!
        if (d > dist[u]) continue;

        for (const auto& [v, w] : adj[u])
        {
            if (dist[u] + w < dist[v])
            {
                dist[v] = dist[u] + w;
                pq.push({dist[v], v});
            }
        }
    }

    return dist;   // dist[x] == INF means x is unreachable
}
```

- **Time Complexity:** **`O((V + E) log V)`**
- **Space Complexity:** **`O(V + E)`**

---

## Crucial Details to Remember

1. **Why `if (d > dist[u]) continue;` matters:**
   Because C++'s `priority_queue` has no `decreaseKey`, we simply push the new improved `{dist[v], v}` pair. Old worse entries stay in the heap until popped and skipped. Without this check, performance can degrade horribly!
2. **Use `long long` for distances** — summing many `10⁹` edge weights easily overflows 32-bit `int`!
3. **Never set `INF = LLONG_MAX` if you ever add to it** — `numeric_limits<long long>::max() / 4` prevents overflow on `dist[u] + w`.
4. **Put `distance` FIRST in `pair<long long, int>`** so the min-heap orders by distance, not node ID.

---

## Reconstructing the Shortest Path

Add a `vector<int> parent(V, -1);`, update `parent[v] = u;` whenever you relax `(u, v)`, then walk backward from `target` to `source` and `reverse`.

---

## When Should You Use Which Shortest-Path Algorithm?

| Graph Properties | Algorithm | Time Complexity |
|---|---|---|
| Unweighted (all weights = 1) | **BFS** | **`O(V + E)`** |
| Weights are only `0` or `1` | **0-1 BFS (`deque`)** | **`O(V + E)`** |
| **Non-negative weights (`w ≥ 0`)** | **Dijkstra** | **`O((V + E) log V)`** |
| **Negative weights** (detect neg cycles) | Bellman-Ford | `O(V · E)` |
| **All-pairs** shortest path (small `V ≤ 400`) | Floyd-Warshall | `O(V³)` |
| DAG (even with negative weights!) | Topo Sort + DP | **`O(V + E)`** |

---

## Why Dijkstra Fails with Negative Edges

Dijkstra assumes that once a node is popped with minimum distance `d`, **no future path can ever be shorter** (since adding non-negative weights can only increase or keep distance equal). A negative edge violates that assumption — a later path could drop the distance below `d`!

---

## Common Pitfalls

- **Running Dijkstra on negative edge weights.**
- **Forgetting `if (d > dist[u]) continue;`** (causes duplicate relaxations and TLE).
- **Putting `{node, dist}` instead of `{dist, node}`** in the priority queue.
- **Using a max-heap by accident** (forgetting `greater<State>`).
- **32-bit `int` overflow** on accumulated path weights.

---

## Key Takeaways

```text
• Dijkstra finds single-source shortest paths when all edge weights >= 0.

• Uses a min-heap storing {distance, node} -> O((V + E) log V) time.

• Always skip outdated entries with: if (d > dist[u]) continue;

• Use long long for distances and a safe INF = LLONG_MAX / 4.

• Negative weights? Switch to Bellman-Ford (or Topo Sort + DP if it's a DAG).
```

---

# Next Topic

➡️ **DSU** (`7- DSU.md`)
