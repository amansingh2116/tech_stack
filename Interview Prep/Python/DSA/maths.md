# Number Theory for DSA & Competitive Programming

A concise reference covering core number theory concepts, optimizations, and Python implementations for Data Structures, Algorithms, and Competitive Programming.

## What Is Number Theory & Why Does It Matter?

Number theory focuses on the properties and relationships of integers. In competitive programming and technical interviews, a typical syllabus includes **factors, prime numbers, prime factorization, GCD/LCM, modular arithmetic, the Sieve of Eratosthenes, and combinatorics**.

It matters because number-theoretic ideas appear both directly in math problems and as building blocks for **modular arithmetic, combinatorics, graph theory, cryptography, and game theory**.

---

## 1. Factors (Divisors)

A **factor** (or divisor) of an integer $n$ is an integer $i$ that divides $n$ evenly with remainder $0$ (`n % i == 0`).

### Problem: Find all factors of $n$

#### Method 1: Brute Force — $O(n)$ time

Check every integer from $1$ to $n$.

```python
def find_factors(n: int) -> list[int]:
    factors = []
    # Check every number from 1 to n; if remainder is 0, it divides n evenly
    for i in range(1, n + 1):
        if n % i == 0:
            factors.append(i)
    return factors
```

#### Method 2: Square Root Optimization — $O(\sqrt{n})$ time

Factors of $n$ always come in pairs $(i, n / i)$ because if $i$ divides $n$, then $n / i$ also divides $n$. In every pair, at least one factor is $\le \sqrt{n}$.

- Looping only up to $\lfloor\sqrt{n}\rfloor$ finds the smaller factor $i$, giving its pair `n // i` for free.
- When $n$ is a perfect square ($i = n / i$), check `if i != n // i` so the square root isn't added twice.

```python
import math


def find_factors(n: int) -> list[int]:
    factors = []
    # Only loop up to sqrt(n) since factors come in pairs (i, n // i)
    for i in range(1, math.isqrt(n) + 1):
        if n % i == 0:
            factors.append(i)          # smaller factor of the pair
            if i != n // i:            # avoid adding sqrt(n) twice for perfect squares
                factors.append(n // i) # paired larger factor
    return sorted(factors)             # sort because pairs aren't discovered in order
```

---

## 2. Prime Numbers

A **prime number** is an integer $n \ge 2$ that has exactly two distinct positive factors: $1$ and itself (e.g., $2, 3, 5, 7, 11, 13, 17$). Numbers $\le 1$ are neither prime nor composite.

### Problem 1: Check if a number $n$ is prime

#### Method 1: Brute Force — $O(n)$ time

If $n$ has any divisor in $[2, n - 1]$, it is not prime.

```python
def is_prime(n: int) -> bool:
    if n < 2:                          # 0, 1, and negatives are not prime
        return False
    # Check for any divisor strictly between 1 and n
    for i in range(2, n):
        if n % i == 0:                 # found a divisor -> composite
            return False
    return True                        # no divisors found -> prime
```

#### Method 2: Square Root Optimization — $O(\sqrt{n})$ time

If $n$ is composite, it must have at least one factor $\le \sqrt{n}$. Checking up to $\lfloor\sqrt{n}\rfloor$ is sufficient.

```python
import math


def is_prime(n: int) -> bool:
    if n < 2:                          # 0, 1, and negatives are not prime
        return False
    # Any composite n has at least one factor <= sqrt(n), so stop at isqrt(n)
    for i in range(2, math.isqrt(n) + 1):
        if n % i == 0:                 # found a factor -> not prime
            return False
    return True
```

---

### Problem 2: Find all prime numbers from $1$ to $n$

#### Method 1: Trial Division — $O(n\sqrt{n})$ time

Run `is_prime(i)` for every number from $2$ to $n$.

```python
def find_primes(n: int) -> list[int]:
    # Test every number from 2 to n individually using is_prime()
    return [i for i in range(2, n + 1) if is_prime(i)]
```

#### Method 2: Sieve of Eratosthenes — $O(n \log \log n)$ time, $O(n)$ space

The Sieve of Eratosthenes efficiently finds all primes up to $n$ by iteratively marking multiples of each prime as composite:

1. **Initialize a boolean array:** Create `is_prime` of size $n + 1$, initially `True` for all indices, then set `is_prime[0] = is_prime[1] = False`.
2. **Mark multiples starting from $i^2$:** For each $i$ from $2$ up to $\lfloor\sqrt{n}\rfloor$, if `is_prime[i]` is `True`, mark all multiples of $i$ starting from $i^2$ (`i*i, i*i + i, ...`) as `False`. Smaller multiples ($2i, 3i, \dots, (i-1)i$) have already been marked by smaller primes.
3. **Collect primes:** Any index $i \ge 2$ that remains `True` is prime.

```python
import math


def sieve_of_eratosthenes(n: int) -> list[int]:
    if n < 2:
        return []

    # Assume all numbers 0..n are prime, then mark 0 and 1 as non-prime
    is_prime = [True] * (n + 1)
    is_prime[0] = is_prime[1] = False

    # Only need to sieve up to sqrt(n); larger composites are already marked
    for i in range(2, math.isqrt(n) + 1):
        if is_prime[i]:
            # Start at i*i because smaller multiples (2i, 3i, ...) were marked by smaller primes
            for multiple in range(i * i, n + 1, i):
                is_prime[multiple] = False

    # Collect all indices that stayed True
    return [i for i in range(2, n + 1) if is_prime[i]]
```
