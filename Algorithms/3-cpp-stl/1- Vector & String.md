# Vector & String

`std::vector` and `std::string` are the two most used containers in C++ problem solving. Both store elements in **contiguous memory**, support `O(1)` index access, and grow dynamically as needed.

- Header for `std::vector`: `#include <vector>`
- Header for `std::string`: `#include <string>`

---

## Part 1: `std::vector`

A **`std::vector<T>`** is a dynamic array — the C++ equivalent of C#'s `List<T>`.

```text
size = 4, capacity = 8
        ┌────┬────┬────┬────┬────┬────┬────┬────┐
Value:  │ 10 │ 20 │ 30 │ 40 │ -- │ -- │ -- │ -- │
        └────┴────┴────┴────┴────┴────┴────┴────┘
Index:    0    1    2    3   (unused reserved capacity)
```

### `size()` vs `capacity()`

- **`size()`** — how many elements are currently stored.
- **`capacity()`** — how many elements fit in the allocated buffer before a reallocation happens.

When `size() == capacity()` and you call `push_back()`, the vector typically allocates a buffer of **2×** the capacity, moves/copies existing elements into it, and frees the old buffer. Because reallocations happen exponentially less often, `push_back()` is **`O(1)` amortized**.

> Calling `v.reserve(n)` ahead of time avoids repeated reallocations when you know the approximate final size.

### Initializing a `vector`

```cpp
#include <iostream>
#include <vector>
using namespace std;

int main()
{
    vector<int> a;                   // Empty vector
    vector<int> b = {10, 20, 30};    // Initializer list
    vector<int> c(5);                // 5 elements, all 0: {0, 0, 0, 0, 0}
    vector<int> d(5, -1);            // 5 elements, all -1: {-1, -1, -1, -1, -1}

    // 2D vector: 3 rows x 4 columns, initialized to 0
    vector<vector<int>> grid(3, vector<int>(4, 0));

    // Copy of another vector
    vector<int> copy = b;
}
```

### Core `vector` Operations & Complexity

| Operation | Code | Time Complexity |
|---|---|---|
| Access by index (unchecked) | `v[i]` | `O(1)` |
| Access by index (bounds-checked) | `v.at(i)` | `O(1)` |
| First / last element | `v.front()` / `v.back()` | `O(1)` |
| Append at end | `v.push_back(x)` / `v.emplace_back(...)` | `O(1)` amortized |
| Remove from end | `v.pop_back()` | `O(1)` |
| Insert / erase at index `i` | `v.insert(v.begin() + i, x)` / `v.erase(...)` | `O(n)` |
| Current length / empty check | `v.size()` / `v.empty()` | `O(1)` |
| Change size (adds/removes elements) | `v.resize(n, val)` | `O(n)` |
| Pre-allocate buffer (no new elements) | `v.reserve(n)` | `O(n)` if reallocating |
| Remove all elements | `v.clear()` | `O(n)` (keeps capacity) |

### Essential `vector` Patterns

```cpp
#include <iostream>
#include <vector>
using namespace std;

int main()
{
    vector<int> nums = {1, 2, 3};

    nums.push_back(4);               // {1, 2, 3, 4}
    nums.pop_back();                 // {1, 2, 3}

    // Range-based for loop (use const auto& to avoid copies)
    for (int x : nums)
    {
        cout << x << ' ';
    }
    cout << '\n';

    // Modify elements in place using a reference (&)
    for (int& x : nums)
    {
        x *= 2;                      // {2, 4, 6}
    }

    // Safe 0-based index loop
    for (size_t i = 0; i < nums.size(); i++)
    {
        cout << nums[i] << ' ';
    }
    cout << '\n';

    // Erase element at index 1
    nums.erase(nums.begin() + 1);    // {2, 6}

    // Insert 99 at index 1
    nums.insert(nums.begin() + 1, 99); // {2, 99, 6}
}
```

> **Note:** `v.size()` returns an **unsigned** `size_t`. Writing `v.size() - 1` when `v` is empty underflows to a huge positive number (`18446744073709551615`). Check `!v.empty()` first, or cast with `static_cast<int>(v.size())`.

### `push_back` vs `emplace_back`

- `push_back(obj)` copies or moves an already-constructed object into the vector.
- `emplace_back(args...)` constructs the object **directly in place** inside the vector, avoiding a temporary copy (useful for `pair` or custom structs).

```cpp
vector<pair<int, string>> users;
users.push_back({1, "Ali"});
users.emplace_back(2, "Sara");   // Constructs pair in place
```

---

## Part 2: `std::string`

Unlike C# (where `string` is immutable), **`std::string` in C++ is mutable**. You can modify characters in place and append in **`O(1)` amortized** time — no separate `StringBuilder` is required.

```cpp
#include <iostream>
#include <string>
using namespace std;

int main()
{
    string s = "hello";

    s[0] = 'H';                 // Valid in C++! -> "Hello"
    s.push_back('!');           // O(1) amortized -> "Hello!"
    s += " world";              // O(len) amortized -> "Hello! world"

    cout << s << '\n';          // Hello! world
    cout << s.size() << '\n';   // 12 (same as s.length())
}
```

> **Watch out:** Write `s += ch;` or `s.push_back(ch);` — **NOT** `s = s + ch;`. Writing `s = s + ch;` creates a brand-new copy every iteration, turning a linear loop into **`O(n²)`**!

### Core `string` Operations & Complexity

| Operation | Code | Time Complexity |
|---|---|---|
| Access / update character | `s[i]` | `O(1)` |
| Append one char | `s.push_back(c)` / `s += c` | `O(1)` amortized |
| Remove last char | `s.pop_back()` | `O(1)` |
| Substring `[pos, pos + len)` | `s.substr(pos, len)` | `O(len)` |
| Find substring or char | `s.find("ab")` / `s.find('a')` | `O(n · m)` / `O(n)` |
| Length / empty check | `s.size()` / `s.empty()` | `O(1)` |
| Compare lexicographically | `a == b`, `a < b` | `O(min(len(a), len(b)))` |
| Convert string ↔ number | `stoi(s)`, `stoll(s)`, `to_string(x)` | `O(len)` |
| Reverse / sort | `reverse(s.begin(), s.end())` | `O(n)` / `O(n log n)` |

### Useful `string` Patterns

```cpp
#include <iostream>
#include <string>
using namespace std;

int main()
{
    string text = "algorithms";

    // Substring: starting at index 4, length 5 -> "rithm"
    string sub = text.substr(4, 5);

    // Search returns string::npos if not found
    size_t pos = text.find("gor");
    if (pos != string::npos)
    {
        cout << "Found at index " << pos << '\n';
    }

    // String <-> Number conversions
    int n = stoi("42");
    long long big = stoll("1000000000000");
    string asText = to_string(n + 8);   // "50"

    // Character checks (<cctype>)
    char ch = '7';
    bool isDig = isdigit(static_cast<unsigned char>(ch));
    int digitValue = ch - '0';          // 7
}
```

### Reading Full Lines (`getline`)

`cin >> s` stops at whitespace. To read a full line including spaces, use `getline(cin, s)`.

```cpp
int n;
cin >> n;
cin.ignore();          // Consume the leftover '\n' after reading n!

string line;
getline(cin, line);    // Now reads the actual next line
```

Skipping `cin.ignore()` (or `cin >> ws`) causes `getline` to read an empty string!

---

## C# ↔ C++ Quick Comparison

| Concept | C# | C++ STL |
|---|---|---|
| Dynamic array | `List<T>` | `std::vector<T>` |
| Append | `list.Add(x)` | `v.push_back(x)` |
| Count / length | `list.Count` | `v.size()` |
| Mutable string building | `StringBuilder` | `std::string` (`push_back` / `+=`) |
| Substring | `s.Substring(pos, len)` | `s.substr(pos, len)` |
| Find substring | `s.IndexOf("ab")` (`-1`) | `s.find("ab")` (`string::npos`) |

---

## Common Pitfalls

1. **Passing large `vector` or `string` by value.**
   `void solve(vector<int> v)` copies the entire vector (`O(n)`). Pass by `const vector<int>& v` (read-only) or `vector<int>& v` (modify in place).
2. **Unsigned underflow with `v.size() - 1`.**
   If `v` is empty, `for (size_t i = 0; i < v.size() - 1; i++)` loops nearly forever and crashes out of bounds.
3. **Writing `s = s + c` inside a loop.**
   Allocates and copies the whole string each step (`O(n²)`). Always use `s += c` or `s.push_back(c)`.
4. **Forgetting `string::npos` in `find`.**
   `s.find(...)` does not return `-1` directly as a signed `int` — compare against `string::npos`.
5. **Reallocation invalidates pointers/iterators/references.**
   Don't hold onto an iterator or reference to an element of a `vector` after calling `push_back`.

---

## Key Takeaways

```text
• std::vector is a contiguous dynamic array with O(1) index access and
  O(1) amortized push_back.

• Use reserve(n) when final size is known to avoid repeated reallocations.

• std::string is mutable in C++ — use push_back / += (never s = s + c in a loop).

• Always pass large vectors and strings by reference (& or const &) to functions.

• Watch out for unsigned v.size() - 1 when empty, string::npos for find(),
  and leftover newlines before getline().
```

---

# Next Topic

➡️ **Pair & Tuple** (`2- Pair & Tuple.md`)
