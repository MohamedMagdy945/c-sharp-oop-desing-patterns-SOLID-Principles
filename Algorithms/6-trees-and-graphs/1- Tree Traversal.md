# Tree Traversal

**Tree Traversal** is the process of visiting every node in a tree in a systematic order. Unlike graphs, trees have **no cycles** — so you never need a `visited[]` array! (For general unrooted trees stored as an adjacency list, simply pass `parent` so you don't step right back where you came from.)

---

## Binary Tree Traversals (DFS & BFS)

```text
          (1)
         /   \
       (2)   (3)
      /   \     \
    (4)   (5)   (6)
```

| Traversal | Order | Result | Key Property |
|---|---|---|---|
| **Preorder** | Root → Left → Right | `1 2 4 5 3 6` | Visits parent before children (clone/serialize) |
| **Inorder** | Left → Root → Right | `4 2 5 1 3 6` | Yields **sorted order** on a BST |
| **Postorder** | Left → Right → Root | `4 5 2 6 3 1` | Visits children before parent (height, delete, DP on trees) |
| **Level-Order** | Level by level (BFS) | `1 2 3 4 5 6` | Groups nodes by depth using a queue |

### Recursive DFS Templates

```cpp
struct TreeNode
{
    int val;
    TreeNode* left;
    TreeNode* right;
    explicit TreeNode(int v) : val(v), left(nullptr), right(nullptr) {}
};

void Preorder(TreeNode* root)
{
    if (!root) return;
    // visit(root)
    Preorder(root->left);
    Preorder(root->right);
}

void Inorder(TreeNode* root)
{
    if (!root) return;
    Inorder(root->left);
    // visit(root)
    Inorder(root->right);
}

void Postorder(TreeNode* root)
{
    if (!root) return;
    Postorder(root->left);
    Postorder(root->right);
    // visit(root)
}
```

### Level-Order Traversal Grouped by Level (BFS)

Snapshot `int levelSize = q.size();` before the inner loop so each iteration processes **exactly one level**:

```cpp
#include <queue>
#include <vector>
using namespace std;

vector<vector<int>> LevelOrderLevels(TreeNode* root)
{
    vector<vector<int>> levels;
    if (!root) return levels;

    queue<TreeNode*> q;
    q.push(root);

    while (!q.empty())
    {
        int levelSize = static_cast<int>(q.size());
        vector<int> currentLevel;
        currentLevel.reserve(levelSize);

        for (int i = 0; i < levelSize; i++)
        {
            TreeNode* node = q.front();
            q.pop();
            currentLevel.push_back(node->val);

            if (node->left)  q.push(node->left);
            if (node->right) q.push(node->right);
        }

        levels.push_back(move(currentLevel));
    }

    return levels;
}
```

---

## Traversing a General (Adjacency-List) Tree

When a tree is given as `n` nodes and `n - 1` undirected edges, pass **`parent`** to prevent walking backward:

```cpp
#include <vector>
using namespace std;

void TreeDFS(int u, int parent, const vector<vector<int>>& adj, vector<int>& subtreeSize)
{
    subtreeSize[u] = 1;

    for (int v : adj[u])
    {
        if (v == parent) continue;        // No visited[] array needed!
        TreeDFS(v, u, adj, subtreeSize);
        subtreeSize[u] += subtreeSize[v]; // Postorder aggregation
    }
}
```

*(Call with `TreeDFS(root, -1, adj, subtreeSize);`!)*

---

## Iterative Inorder (Avoiding Recursion Stack Overflow)

```cpp
#include <stack>
#include <vector>
using namespace std;

vector<int> InorderIterative(TreeNode* root)
{
    vector<int> result;
    stack<TreeNode*> st;
    TreeNode* curr = root;

    while (curr != nullptr || !st.empty())
    {
        while (curr != nullptr)
        {
            st.push(curr);
            curr = curr->left;
        }
        curr = st.top();
        st.pop();
        result.push_back(curr->val);
        curr = curr->right;
    }

    return result;
}
```

---

## Complexity Summary

- **Time:** **`O(n)`** — every node is visited once.
- **Space:**
  - DFS: **`O(h)`** call stack (`O(log n)` balanced, `O(n)` skewed).
  - BFS: **`O(w)`** queue (widest level, up to `O(n)`).

---

## Common Pitfalls

- **Forgetting `if (!root) return;`** base case.
- **Using `q.size()` directly in the `for` loop condition** during level-order BFS — since children are pushed inside the loop, `q.size()` changes! Always snapshot `int levelSize = q.size();` first.
- **Forgetting `if (v == parent) continue;`** on undirected adjacency-list trees → infinite recursion!
- **Confusing top-down (pass state down) vs bottom-up (postorder return values)** — e.g., computing *diameter* combines left & right heights postorder.

---

## Key Takeaways

```text
• Preorder = top-down, Inorder = sorted BST, Postorder = bottom-up combine,
  Level-order = row by row (BFS with levelSize snapshot).

• Trees have no cycles: pass `parent` on undirected adjacency-list trees.

• All standard traversals run in O(n) time; space is O(h) for DFS and O(w) for BFS.
```

---

# Next Topic

➡️ **DFS** (`2- DFS.md`)
