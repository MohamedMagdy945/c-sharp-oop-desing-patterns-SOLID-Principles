# Trees

A **tree** is a hierarchical, non-linear data structure made of **nodes** connected by **edges**, with **no cycles**. Every tree with `n` nodes has **exact `n - 1` edges** and **exactly one path** between any two nodes.

Trees model file systems, HTML/DOM, organization charts, databases (B-Trees), expression parsing, and fast ordered maps (Red-Black / AVL trees).

---

## Core Terminology

```text
          (1)          ← root (depth 0, height 2)
         /   \
       (2)   (3)       ← depth 1; (3) is a leaf
      /   \
    (4)   (5)          ← leaves (depth 2, height 0)
```

- **Root:** top node (no parent).
- **Parent / Child:** `(1)` is parent of `(2)` and `(3)`; `(2)` and `(3)` are **siblings**.
- **Leaf:** node with no children — `(3)`, `(4)`, `(5)`.
- **Depth** of a node: number of edges from the **root** down to that node.
- **Height** of a node: number of edges on the longest path from that node down to a **leaf**.
- **Subtree:** any node together with all of its descendants.

---

## Binary Tree & Node Representation

In a **binary tree**, each node has **at most 2 children**: `left` and `right`.

```cpp
struct TreeNode
{
    int val;
    TreeNode* left;
    TreeNode* right;

    explicit TreeNode(int v) : val(v), left(nullptr), right(nullptr) {}
};
```

### Important Types of Binary Trees

- **Full Binary Tree:** every node has `0` or `2` children.
- **Complete Binary Tree:** every level is full except possibly the last, which is filled **left to right** (used by **Binary Heaps** so they pack cleanly inside an array!).
- **Balanced Binary Tree:** height is **`O(log n)`** (e.g., `|height(left) - height(right)| <= 1` in AVL trees).
- **Skewed (Degenerate) Tree:** every node has only 1 child — height is **`O(n)`**, behaving like a linked list!

```text
Balanced (height = O(log n))       Skewed (height = O(n))
        (4)                        (1)
       /   \                         \
     (2)   (6)                       (2)
    / \    / \                         \
  (1)(3) (5)(7)                        (3)
                                         \
                                         (4)
```

---

## The 4 Essential Tree Traversals

Given this tree:

```text
        (1)
       /   \
     (2)   (3)
    /   \
  (4)   (5)
```

| Traversal | Order Rule | Output on Example | Common Use |
|---|---|---|---|
| **Preorder** (DFS) | Root → Left → Right | `1, 2, 4, 5, 3` | Copy / serialize tree |
| **Inorder** (DFS) | Left → Root → Right | `4, 2, 5, 1, 3` | **Sorted output on a BST!** |
| **Postorder** (DFS) | Left → Right → Root | `4, 5, 2, 3, 1` | Delete tree / compute subtree height or sum |
| **Level-order** (BFS) | Row by row (queue) | `1, 2, 3, 4, 5` | Shortest depth / level views |

### Recursive DFS + BFS Code

```cpp
#include <iostream>
#include <queue>
using namespace std;

void Inorder(TreeNode* root)
{
    if (root == nullptr) return;
    Inorder(root->left);
    cout << root->val << ' ';
    Inorder(root->right);
}

void LevelOrder(TreeNode* root)
{
    if (root == nullptr) return;
    queue<TreeNode*> q;
    q.push(root);

    while (!q.empty())
    {
        TreeNode* node = q.front();
        q.pop();
        cout << node->val << ' ';

        if (node->left)  q.push(node->left);
        if (node->right) q.push(node->right);
    }
}

// Classic postorder pattern: compute height
int Height(TreeNode* root)
{
    if (root == nullptr) return 0;   // (or -1 if counting edges)
    return 1 + max(Height(root->left), Height(root->right));
}
```

- **Time Complexity:** `O(n)` (every node visited once)
- **Space Complexity:** `O(h)` for DFS call stack (`O(log n)` balanced, `O(n)` skewed); `O(w)` for BFS queue (max width, up to `O(n)`).

---

## Binary Search Tree (BST)

A **BST** is a binary tree that enforces one ordering invariant at **every node**:
- Everything in the **left** subtree is **`< node->val`**.
- Everything in the **right** subtree is **`> node->val`**.

*(Crucial: this applies to the entire subtree, not just immediate children!)*

```cpp
TreeNode* SearchBST(TreeNode* root, int target)
{
    while (root != nullptr)
    {
        if (target == root->val) return root;
        root = (target < root->val) ? root->left : root->right;
    }
    return nullptr;
}

TreeNode* InsertBST(TreeNode* root, int val)
{
    if (root == nullptr) return new TreeNode(val);
    if (val < root->val) root->left = InsertBST(root->left, val);
    else if (val > root->val) root->right = InsertBST(root->right, val);
    return root;
}
```

### BST Time Complexity

| Operation | Balanced BST (AVL / Red-Black) | Unbalanced / Skewed BST |
|---|---|---|
| Search | **`O(log n)`** | `O(n)` |
| Insert | **`O(log n)`** | `O(n)` |
| Delete | **`O(log n)`** | `O(n)` |
| Min / Max | **`O(log n)`** | `O(n)` |

This is why library containers like C++ `std::set`/`std::map` and C# `SortedSet`/`SortedDictionary` use **self-balancing BSTs** (Red-Black Trees) — guaranteeing `O(log n)` height even if you insert sorted data `1, 2, 3, 4, ...`!

---

## Other Important Tree Families (Quick Map)

| Tree | Purpose |
|---|---|
| **Heap (Binary Heap)** | Fast min/max access (`O(1)` peek, `O(log n)` push/pop) |
| **Trie (Prefix Tree)** | String dictionary / autocomplete (`O(L)` per word) |
| **Segment Tree / Fenwick Tree** | Range sum/min/max + updates in `O(log n)` |
| **B-Tree / B+ Tree** | Disk-friendly database indexes |

---

## Common Pitfalls

- **Missing the `root == nullptr` base case** in recursive tree functions.
- **Assuming every BST is `O(log n)`** — inserting already-sorted keys creates a skewed `O(n)` tree unless balanced!
- **Validating a BST incorrectly** — checking only `left->val < root->val < right->val` is a bug; you must pass valid `(min, max)` bounds down the tree.
- **Confusing height definitions** — clarify whether height counts **nodes** (empty = `0`, leaf = `1`) or **edges** (empty = `-1`, leaf = `0`).

---

## Key Takeaways

```text
• A tree has n nodes, n - 1 edges, no cycles, and a unique path between any
  two nodes.

• Know all 4 traversals: Preorder, Inorder (sorted for BST!), Postorder (bottom-up),
  and Level-order (BFS with a queue).

• Balanced BSTs guarantee O(log n) search/insert/delete; skewed BSTs degrade to O(n).

• Self-balancing trees (Red-Black / AVL) power std::set, std::map, and SortedSet.

• Almost every tree problem reduces to: define base case (null), solve left & right
  subtrees recursively, and combine results.
```

---

# Next Topic

➡️ **Graphs** (`6- Graphs.md`)
