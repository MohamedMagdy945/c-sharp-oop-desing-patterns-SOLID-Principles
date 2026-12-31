# Hash Table

A **hash table** (behind `std::unordered_map`, `std::unordered_set`, C#'s `Dictionary<K, V>`, Python's `dict`, and JS `Map`) stores **key-value pairs** and achieves **`O(1)` average** lookup, insertion, and deletion.

It combines an array's `O(1)` indexing with a **hash function** that turns any key (string, number, object) into an array index!

---

## How It Works

```text
   key          hash function             bucket index       bucket array
 "apple"  ──►   hash("apple") = 4912  ──►  4912 % 8 = 0  ──► [0]: ("apple", 5)
 "cat"    ──►   hash("cat")   = 1027  ──►  1027 % 8 = 3  ──► [1]: empty
 "dog"    ──►   hash("dog")   = 2051  ──►  2051 % 8 = 3  ──► [2]: empty
                                                             [3]: ("cat", 2) -> ("dog", 9)  ← collision!
```

Every operation has 3 steps:
1. Compute `h = hash(key)` (deterministic: the same key **always** produces the same hash).
2. Compress to a valid slot: `index = h % capacity`.
3. Read/insert/delete at `buckets[index]`.

---

## Hash Collisions & How to Resolve Them

Because there are infinitely many possible keys and only `capacity` slots, two different keys will eventually land on the **same bucket index** — a **collision**.

There are two main strategies to handle collisions:

### 1. Separate Chaining (Linked List / Bucket per Slot)

Each bucket stores a list of all `(key, value)` pairs that mapped to it.

```text
buckets[3]: ("cat", 2) ──► ("dog", 9) ──► ("fox", 4)
```

- Simple to implement and delete from.
- Handles high load factors gracefully.
- Used by C++'s `std::unordered_map` (standard library guarantees).

### 2. Open Addressing (Linear Probing)

All entries live **directly inside the array**. If slot `index` is occupied, probe the next slot: `index + 1, index + 2, ... (mod capacity)`.

```text
Insert "dog" at slot 3 (occupied by "cat"):
  try 3 (occupied) -> try 4 (empty!) -> store "dog" at slot 4
```

- Better **CPU cache locality** (no linked list nodes).
- Requires **tombstones** (deleted markers) when deleting, so searches don't stop early and miss keys probed past the deleted slot!
- Variants: **Linear Probing**, **Quadratic Probing**, **Double Hashing**.

---

## Load Factor & Rehashing

```text
load_factor (α) = number_of_elements / bucket_capacity
```

- As `α` grows, collisions increase and chains get longer.
- When `α` exceeds a threshold (commonly **`0.75`** or `1.0`), the table **rehashes**:
  1. Allocates a new bucket array (~**2×** larger).
  2. Recomputes `hash(key) % new_capacity` for **every** element.
  3. Inserts them into the new array.

Rehashing takes `O(n)`, but happens so rarely that insertions stay **`O(1)` amortized** — and because `α` stays bounded by a constant, average chain length stays **`O(1)`**.

---

## Minimal Hash Table (Separate Chaining in C++)

```cpp
#include <functional>
#include <list>
#include <string>
#include <utility>
#include <vector>
using namespace std;

template <typename K, typename V>
class HashTable
{
    vector<list<pair<K, V>>> buckets;
    size_t count = 0;

    size_t getIndex(const K& key) const
    {
        return hash<K>{}(key) % buckets.size();
    }

    void rehash()
    {
        vector<list<pair<K, V>>> newBuckets(buckets.size() * 2);

        for (auto& chain : buckets)
        {
            for (auto& entry : chain)
            {
                size_t idx = hash<K>{}(entry.first) % newBuckets.size();
                newBuckets[idx].push_back(move(entry));
            }
        }

        buckets = move(newBuckets);
    }

public:
    explicit HashTable(size_t initialCapacity = 8) : buckets(initialCapacity) {}

    void put(const K& key, const V& value)
    {
        if (static_cast<double>(count + 1) / buckets.size() > 0.75)
        {
            rehash();
        }

        auto& chain = buckets[getIndex(key)];
        for (auto& [k, v] : chain)
        {
            if (k == key)
            {
                v = value;   // Update existing key
                return;
            }
        }

        chain.emplace_back(key, value);
        count++;
    }

    V* get(const K& key)
    {
        for (auto& [k, v] : buckets[getIndex(key)])
        {
            if (k == key) return &v;
        }
        return nullptr;
    }
};
```

---

## Time & Space Complexity

| Operation | Average Case | Worst Case (all collide) |
|---|---|---|
| Insert | **`O(1)`** amortized | `O(n)` |
| Lookup | **`O(1)`** | `O(n)` |
| Delete | **`O(1)`** | `O(n)` |
| Space | `O(n)` | `O(n)` |

---

## Hash Table vs Balanced BST (`unordered_map` vs `map`)

| Feature | Hash Table | Balanced BST |
|---|---|---|
| Average lookup / insert / delete | **`O(1)`** | `O(log n)` |
| Worst-case guarantee | `O(n)` | **`O(log n)`** |
| Sorted key order? | No | **Yes** |
| Range queries (`lower_bound`, `[L, R]`) | No | **Yes** |
| Key requirement | Good hash + `==` | Ordering `<` |

---

## Designing Good Keys & Common Pitfalls

1. **Mutating a key after insertion breaks the table!**
   If a key's value changes, its `hash(key)` changes, and you'll never find it in the bucket where it was originally stored. Always keep keys **immutable**.
2. **Expecting ordering from a hash table.**
   Iteration order depends on bucket indices and can change completely after a rehash.
3. **Poor hash functions destroy performance.**
   If every key hashes to the same bucket, the hash table degrades into a single **`O(n)`** linked list.
4. **Overlooking `O(n)` worst-case in competitive programming.**
   Use a randomized hash (like `splitmix64`) or a balanced BST (`std::map`) if anti-hash tests are possible.
5. **Forgetting to check hash key cost.**
   Hashing a string of length `L` takes **`O(L)`**, not `O(1)`!

---

## Key Takeaways

```text
• Hash tables map keys to array indices using hash(key) % capacity for O(1)
  average lookup, insert, and delete.

• Collisions are inevitable — resolved via Separate Chaining (buckets of lists)
  or Open Addressing (probing inside the array).

• Rehashing keeps the load factor low so chains/probes remain O(1) on average.

• Keys must be immutable; iteration order is arbitrary; range queries need a BST.

• Always account for key length (hashing a string costs O(L)) and worst-case O(n)
  collisions.
```

---

# Next Topic

➡️ **Trees** (`5- Trees.md`)
