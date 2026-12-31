# Basic Mathematics

Many algorithm problems can be drastically simplified — or sped up from `O(n)` to `O(√n)`, `O(log n)`, or even `O(1)` — by applying a few core mathematical ideas.

---

## 1. Integer Division & Modulo (`%`)

When dividing integers in C#, any fractional remainder is **truncated toward zero**:

```text
17 / 5 = 3       (quotient)
17 % 5 = 2       (remainder)
```

### Everyday Uses of `%`

- **Even / Odd check:** `n % 2 == 0` is even; `n % 2 != 0` is odd (safer than `n % 2 == 1` for negative numbers!).
- **Divisibility check:** `a` is divisible by `b` when `a % b == 0` (with `b != 0`).
- **Last digit:** `n % 10` (for non-negative `n`).
- **Circular wrapping:** `(index + 1) % length` wraps back to `0` after the last element.

### Negative Modulo Caveat

In C#, the sign of `%` follows the dividend:

```text
-3 % 5 = -3      // Not 2!
```

To wrap a possibly negative index into `[0, m - 1]`:

```csharp
int wrapped = ((x % m) + m) % m;
```

### Basic Modular Arithmetic Rules

When problems ask for an answer "modulo `1,000,000,007`" to prevent overflow:

```text
(a + b) % m = ((a % m) + (b % m)) % m
(a - b) % m = ((a % m) - (b % m) + m) % m
(a * b) % m = ((a % m) * (b % m)) % m
```

Note that division does **not** follow the same simple rule (it requires modular inverses).

---

## 2. Working With Digits

Using `% 10` and `/ 10` extracts digits from right to left:

```text
n = 482
482 % 10 = 2,   482 / 10 = 48
 48 % 10 = 8,    48 / 10 = 4
  4 % 10 = 4,     4 / 10 = 0   (stop)
```

### Reverse an Integer (Non-Negative)

```csharp
int ReverseNumber(int n)
{
    int reversed = 0;

    while (n > 0)
    {
        int digit = n % 10;
        reversed = reversed * 10 + digit;
        n /= 10;
    }

    return reversed;
}
```

### Count Digits

```csharp
int CountDigits(int n)
{
    if (n == 0)
    {
        return 1;
    }

    int count = 0;
    long value = Math.Abs((long)n);

    while (value > 0)
    {
        value /= 10;
        count++;
    }

    return count;
}
```

- **Time Complexity:** `O(log₁₀ n)` (number of digits in `n`)
- **Edge Case Note:** Casting to `long` before `Math.Abs` avoids overflow on `int.MinValue` (`-2,147,483,648`).

---

## 3. Divisors (Factors)

Divisors always come in **pairs** `(i, n / i)`.

Example for `n = 36`:

```text
1  × 36
2  × 18
3  × 12
4  × 9
6  × 6   (pair is equal — count only once!)
```

Notice that once `i > √n`, you only repeat pairs you already found. So you only need to loop up to `i <= n / i` (which avoids both `Math.Sqrt` floating-point issues and `i * i` overflow):

```csharp
List<int> GetDivisors(int n)
{
    List<int> divisors = new List<int>();

    for (int i = 1; i <= n / i; i++)
    {
        if (n % i == 0)
        {
            divisors.Add(i);

            if (i != n / i)
            {
                divisors.Add(n / i);
            }
        }
    }

    divisors.Sort();
    return divisors;
}
```

- **Naive loop (`1..n`):** `O(n)`
- **Paired divisor loop (`1..√n`):** `O(√n)` (plus sorting if ordered output is required)

---

## 4. Prime Numbers

A **prime number** is an integer greater than `1` that has exactly two positive divisors: `1` and itself.

Important edge cases:
- Numbers `<= 1` (`-5`, `0`, `1`) are **not** prime.
- `2` is the **only even prime** number.

### Checking a Single Number (`O(√n)`)

```csharp
bool IsPrime(int n)
{
    if (n <= 1)
    {
        return false;
    }

    if (n == 2)
    {
        return true;
    }

    if (n % 2 == 0)
    {
        return false;
    }

    for (int i = 3; i <= n / i; i += 2)
    {
        if (n % i == 0)
        {
            return false;
        }
    }

    return true;
}
```

### Finding All Primes Up to `n` (Sieve of Eratosthenes)

When you need **many** prime checks up to `n`, mark multiples of each prime as composite instead of testing every number separately:

```csharp
bool[] SieveOfEratosthenes(int n)
{
    bool[] isPrime = new bool[n + 1];
    Array.Fill(isPrime, true);

    if (n >= 0) isPrime[0] = false;
    if (n >= 1) isPrime[1] = false;

    for (int p = 2; p * p <= n; p++)
    {
        if (isPrime[p])
        {
            for (int multiple = p * p; multiple <= n; multiple += p)
            {
                isPrime[multiple] = false;
            }
        }
    }

    return isPrime;
}
```

- **Time Complexity:** `O(n log log n)`
- **Space Complexity:** `O(n)`

---

## 5. GCD & LCM (Euclidean Algorithm)

- **GCD (Greatest Common Divisor):** the largest positive integer that divides both `a` and `b`.
- **LCM (Least Common Multiple):** the smallest positive integer divisible by both `a` and `b`.

### Euclidean Algorithm

Key property:

```text
gcd(a, b) = gcd(b, a % b)
gcd(a, 0) = a
```

Trace for `gcd(48, 18)`:

```text
(48, 18) → 48 % 18 = 12
(18, 12) → 18 % 12 = 6
(12,  6) → 12 %  6 = 0
( 6,  0) → return 6
```

```csharp
long Gcd(long a, long b)
{
    a = Math.Abs(a);
    b = Math.Abs(b);

    while (b != 0)
    {
        long remainder = a % b;
        a = b;
        b = remainder;
    }

    return a;
}

long Lcm(long a, long b)
{
    if (a == 0 || b == 0)
    {
        return 0;
    }

    // Divide BEFORE multiplying to reduce overflow risk
    return Math.Abs(a / Gcd(a, b) * b);
}
```

- **Time Complexity:** `O(log(min(a, b)))`
- **Space Complexity:** `O(1)`

---

## 6. Useful Sum Formulas

| Series | Formula |
|---|---|
| Sum of `1 + 2 + ... + n` | $\frac{n(n + 1)}{2}$ |
| Sum of first `n` odd numbers (`1 + 3 + 5 + ...`) | $n^2$ |
| Sum of first `n` even numbers (`2 + 4 + 6 + ...`) | $n(n + 1)$ |
| Sum of squares (`1² + 2² + ... + n²`) | $\frac{n(n + 1)(2n + 1)}{6}$ |
| Arithmetic progression (`n` terms, first `a`, last `l`) | $\frac{n(a + l)}{2}$ |
| Geometric progression (`a + ar + ar² + ...`, `r ≠ 1`) | $a \cdot \frac{r^n - 1}{r - 1}$ |

---

## 7. Powers & Logarithms

### Intuition for $\log_2(n)$

$\log_2(n)$ answers: *"How many times can I divide `n` by `2` before reaching `1`?"*

```text
n = 8          → log₂(8) = 3
n = 1,024      → log₂(1,024) = 10
n = 1,000,000  → log₂(1,000,000) ≈ 20
n = 10⁹        → log₂(10⁹) ≈ 30
```

That is why `O(log n)` algorithms (like Binary Search) remain fast even on massive inputs.

### Fast Exponentiation (Binary Exponentiation)

Computing $a^b$ by repeated multiplication takes `O(b)`. By squaring the base and halving the exponent, it takes only **`O(log b)`**:

```text
3^10 = (3^2)^5 = 9^5 = 9 * 9^4 = 9 * (81^2) = 9 * 6561 = 59,049
```

```csharp
long FastPower(long baseValue, long exponent)
{
    long result = 1;

    while (exponent > 0)
    {
        if (exponent % 2 == 1)
        {
            result *= baseValue;
        }

        baseValue *= baseValue;
        exponent /= 2;
    }

    return result;
}
```

- **Time Complexity:** `O(log exponent)`
- **Space Complexity:** `O(1)`

---

## 8. Overflow & Precision Watchouts

- **32-bit `int` max:** `2,147,483,647` (roughly $2.1 \times 10^9$).
- **64-bit `long` max:** `9,223,372,036,854,775,807` (roughly $9.2 \times 10^{18}$).
- **Safe midpoint** (for Binary Search):
  ```csharp
  int mid = left + (right - left) / 2; // Avoids (left + right) overflowing int
  ```
- **Avoid `i * i <= n` overflow:** prefer `i <= n / i` when `n` can be near `int.MaxValue`.
- **Integer vs Floating Point:** avoid `Math.Pow` for exact integer calculations when simple multiplication or `FastPower` gives exact results without rounding errors.

---

## Key Takeaways

```text
• Use % for parity, divisibility, digit extraction, and circular wrapping.

• Remember negative modulo in C# preserves the negative sign.

• Divisors come in pairs, letting you solve divisor and prime checks in O(√n).

• Use the Sieve of Eratosthenes when finding all primes up to n.

• Euclidean algorithm computes GCD in O(log(min(a, b))); divide before multiplying for LCM.

• Formulae and binary exponentiation replace slow loops with O(1) or O(log n) steps.

• Always guard against integer overflow (long, safe mid, i <= n / i, modular arithmetic).
```

---

# Next Topic

➡️ **Big O Notation** (`2-complexity/1- Big O Notation.md`)
