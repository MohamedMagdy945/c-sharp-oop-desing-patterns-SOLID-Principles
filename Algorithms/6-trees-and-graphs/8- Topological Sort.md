# Topological Sort

**Topological Sort** orders the vertices of a **Directed Acyclic Graph (DAG)** into a linear list so that for every directed edge **`u → v`**, vertex **`u` appears BEFORE `v`**.

Think of prerequisites: course scheduling, build systems, package installation order, or task dependencies!

```text
   (5) ──► (0) ◄── (4)
    │               │
    ▼               ▼
   (2) ──► (3) ──► (1)

One valid topological order:  4, 5, 0, 2, 3, 1
(Multiple valid orders can exist!)
```

> **Important:** A topological order exists **if and only if** the graph is a **DAG** (directed with **no cycles**). If there's a cycle (`A → B → A`), no valid ordering is possible!

---

## Approach 1: Kahn's Algorithm (BFS — In-Degree, Preferred!)

1. Count each node's **`inDegree`** (how many prerequisites it has).
2. Push all nodes with **`inDegree == 0`** (ready right now!) into a queue.
3. Repeatedly pop `u`, add it to `order`, and decrement `inDegree[v]` for each outgoing neighbor `v`. If `inDegree[v]` hits `0`, push `v`.
4. **Free cycle check:** if `order.size() < V`, the graph **contains a cycle**!

```cpp
#include <queue>
#include <vector>
using namespace std;

vector<int> TopoSortKahn(int V, const vector<vector<int>>& adj)
{
    vector<int> inDegree(V, 0);
    for (int u = 0; u < V; u++)
    {
        for (int v : adj[u])
        {
            inDegree[v]++;
        }
    }

    queue<int> q;
    for (int i = 0; i < V; i++)
    {
        if (inDegree[i] == 0) q.push(i);
    }

    vector<int> order;
    order.reserve(V);

    while (!q.empty())
    {
        int u = q.front();
        q.pop();
        order.push_back(u);

        for (int v : adj[u])
        {
            if (--inDegree[v] == 0)
            {
                q.push(v);
            }
        }
    }

    // If order.size() != V, a cycle exists -> no valid topological sort!
    return (static_cast<int>(order.size()) == V) ? order : vector<int>{};
}
```

- **Time Complexity:** **`O(V + E)`**
- **Space Complexity:** **`O(V)`**

> **Bonus:** Want the **lexicographically smallest** topological order? Simply replace `queue<int>` with a min-heap `priority_queue<int, vector<int>, greater<int>>`! (`O((V + E) log V)`)

---

## Approach 2: DFS Postorder (Reverse Finish Order)

Run DFS and push `u` **after** exploring all of its neighbors (postorder). Then **reverse** the list!

*(Think about why: if `u → v`, then `v` finishes BEFORE `u`. After reversing, `u` appears BEFORE `v`!)*

```cpp
#include <algorithm>
#include <vector>
using namespace std;

bool TopoDFS(
    int u,
    const vector<vector<int>>& adj,
    vector<int>& state,
    vector<int>& order)
{
    state[u] = 1;   // Visiting

    for (int v : adj[u])
    {
        if (state[v] == 1) return false;                    // Cycle detected!
        if (state[v] == 0 && !TopoDFS(v, adj, state, order)) return false;
    }

    state[u] = 2;   // Done
    order.push_back(u);
    return true;
}

vector<int> TopoSortDFS(int V, const vector<vector<int>>& adj)
{
    vector<int> state(V, 0);
    vector<int> order;

    for (int i = 0; i < V; i++)
    {
        if (state[i] == 0 && !TopoDFS(i, adj, state, order))
        {
            return {};   // Cycle exists
        }
    }

    reverse(order.begin(), order.end());
    return order;
}
```

- **Time Complexity:** **`O(V + E)`**
- **Space Complexity:** **`O(V)`**

---

## Kahn's BFS vs DFS Topological Sort

| Feature | Kahn's Algorithm (BFS) | DFS Postorder |
|---|---|---|
| Cycle detection | Automatic (`order.size() < V`) | Use 3-color `state[]` |
| Iterative (no stack overflow)? | **Yes** | No (recursive) |
| Lexicographically smallest order? | **Easy (swap queue → min-heap)** | Hard |
| Shortest / longest path DP on DAG | Super clean inline | Natural after reversing |

---

## Common Pitfalls

- **Reversing edge direction** — read problems carefully! *"To take course `a`, you must first take `b`"* means edge **`b → a`** (NOT `a → b`).
- **Forgetting to check for cycles** — `order.size() < V` in Kahn's, or `state[v] == 1` in DFS.
- **Forgetting to `reverse(order.begin(), order.end())`** in DFS approach.
- **Assuming topological order is unique** — a DAG can have many valid orderings!

---

## Key Takeaways

```text
• Topological sort orders a DAG so every edge u -> v has u before v.

• Exists ONLY if the graph is acyclic (no cycles).

• Kahn's Algorithm (BFS + inDegree): O(V + E), iterative, detects cycles via
  order.size() < V, and easily supports lexicographically smallest order.

• DFS approach: push nodes in postorder, then reverse (use 3-color cycle check).

• Double-check edge direction for dependency/prerequisite problems!
```

---

# Next Section

➡️ **Dynamic Programming** (`7-dynamic-programming/1- DP Basics.md`)
