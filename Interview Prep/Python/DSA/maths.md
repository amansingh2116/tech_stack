# Maths for Data Structures & Algorithms

> Resources: https://www.youtube.com/watch?v=lmSpZ0bjCyQ
https://www.youtube.com/watch?v=w6Jw2fsoNn4

---

## Table of Contents

0. [Roadmap: what "maths for DSA" really means](#0-roadmap-what-maths-for-dsa-really-means)
1. [Prime numbers](#1-prime-numbers)
2. [Factors (divisors) of a number](#2-factors-divisors-of-a-number)
3. [All primes up to N: the Sieve of Eratosthenes](#3-all-primes-up-to-n-the-sieve-of-eratosthenes)
4. [Finding square roots](#4-finding-square-roots)
5. [Modular arithmetic](#5-modular-arithmetic)
6. [Fast exponentiation (binary exponentiation)](#6-fast-exponentiation-binary-exponentiation)
7. [GCD / HCF and Euclid's algorithm](#7-gcd--hcf-and-euclids-algorithm)
8. [LCM](#8-lcm)
9. [Factorials, permutations and combinations (nCr)](#9-factorials-permutations-and-combinations-ncr)
10. [Problem solving: observation-based problems](#10-problem-solving-observation-based-problems)
11. [Complexity summary](#11-complexity-summary)
12. [Cheat sheet](#12-cheat-sheet)
13. [Practice problems with solutions](#13-practice-problems-with-solutions)
14. [Coding exercises (LeetCode, GFG & Codeforces)](#14-coding-exercises-leetcode-gfg--codeforces)

---

## 0. Roadmap: what "maths for DSA" really means

When people hear "maths for DSA" they imagine algebra, trigonometry or heavy calculus. That is **not** what is asked. What is asked is a small toolbox of **basic number theory** that you must be able to *code efficiently*:

| Topic | Question it answers |
|---|---|
| Prime numbers | Is $n$ prime? |
| Factors | What divides $n$? |
| Sieve of Eratosthenes | Which numbers up to $N$ are prime? |
| Square root methods | How do I compute $\sqrt{n}$ without a library? |
| Modular arithmetic | How do I work with huge answers ("print the answer modulo $10^9+7$")? |
| Binary exponentiation | How do I compute $a^b$ (mod $m$) fast? |
| GCD / HCF, Euclid | What is the largest number dividing both $a$ and $b$? |
| LCM | What is the smallest number divisible by both $a$ and $b$? |
| Factorial, nCr | In how many ways can I choose / arrange things? |

**Where these show up:** interview questions (prime checks, GCD, factors), LeetCode problems that say *"return the answer modulo $10^9 + 7$"*, and competitive-programming problems that look scary but collapse after one observation.

**Structure of each topic.** Each topic follows the same flow:

1. the **intuition** (why the idea works),
2. the **brute-force** solution first (always do this first in an interview),
3. the **optimisation** and the reason it is valid,
4. **Python code** with expected output,
5. **time and space complexity**.

Section 10 then uses everything on real problems.

> **A note on Python.** Python integers never overflow, so some "overflow" examples below are *simulated*. The ideas still matter: in Java, C++ and similar languages an `int` holds only up to $2^{31}-1$, and even in Python, keeping numbers small with `%` keeps programs fast. Python's `math` module (`math.gcd`, `math.isqrt`, `math.comb`, ...) is mentioned where relevant, but you should be able to write each algorithm yourself.

**Companion notes.** Complexity analysis (Big-Oh, recurrences, Akra-Bazzi) is covered in the *Time & Space Complexity* guide. Here we only use its results, for example "$T(n) = T(n/2) + O(1)$ gives $O(\log n)$".

---

## 1. Prime numbers

### 1.1 Definition

A **prime number** is a number that is divisible only by **$1$ and itself** (exactly two divisors).

$$2,\ 3,\ 5,\ 7,\ 11,\ 13,\ 17,\ ...$$

Facts you must remember:

- $1$ is **neither prime nor composite** (it has only one divisor). Why? If $1$ were prime, prime factorisation wouldn't be unique ($6 = 2 \times 3 = 1 \times 2 \times 3 = 1^2 \times 2 \times 3$), breaking the *Fundamental Theorem of Arithmetic*.
- $0$ and negative numbers are not prime (every integer divides $0$, so $0$ has infinitely many divisors).
- $2$ is the **only even prime**. Every other prime is odd (any even number $> 2$ is divisible by $2$).
- A number with more than two divisors is **composite** (e.g. $12$ has divisors $1, 2, 3, 4, 6, 12$).

**Divisors of 13:** only $1$ and $13$ → prime. **Divisors of 12:** $1, 2, 3, 4, 6, 12$ → not prime.

### 1.2 The question

> Given a number $n$, write a program to decide whether $n$ is prime.

### 1.3 Brute force: try every possible divisor

To test $n = 13$: ignore $1$ and $13$ itself and look at everything in between.

```text
 1 | 2  3  4  5  6  7  8  9  10  11  12 | 13
 x                                        x
     \_________ candidates ______________/
```

A number bigger than $13$ cannot divide $13$. So if **any** of $2, 3, ..., 12$ divides $13$, then $13$ is not prime. Otherwise it is.

```python
def is_prime_brute(n):
    if n <= 1:                 # 0, 1 and negatives are not prime
        return False
    for i in range(2, n):      # candidates 2 .. n-1
        if n % i == 0:         # i divides n  ->  n has a third divisor
            return False
    return True

print(is_prime_brute(13))   # True
print(is_prime_brute(12))   # False
print([x for x in range(1, 21) if is_prime_brute(x)])
# [2, 3, 5, 7, 11, 13, 17, 19]
```

**Dry run for $n = 6$:** $i=2$: $6 \bmod 2 = 0$ → return `False` immediately. For $n = 11$ the loop runs through $i = 2, ..., 10$ and nothing divides, so it returns `True`.

**Complexity:** worst case (when $n$ *is* prime) the loop runs $n-2$ times → $O(n)$ time, $O(1)$ space.

### 1.4 The key insight: divisors come in pairs

Write **every** divisor pair of $36$ (a pair means $d \times \frac{36}{d}$):

```text
  1 x 36
  2 x 18
  3 x 12
  4 x  9
  6 x  6   <--- the "middle": sqrt(36) = 6
  9 x  4   \
 12 x  3    |  these are the SAME pairs
 18 x  2    |  as above, just reversed
 36 x  1   /
```

Look at the bottom half: it is just the top half *reversed*. If you already know that $3 \times 12 = 36$, there is no need to separately check that $12 \times 3 = 36$. (If you checked $1 + 2 = 3$ you would not check $2 + 1$.)

The same happens for $20$:

```text
20 % 1  = 0  ->  1 x 20          20 % 5  = 0  ->  5 x 4   (repeat of 4 x 5)
20 % 2  = 0  ->  2 x 10          20 % 10 = 0  ->  10 x 2  (repeat of 2 x 10)
20 % 4  = 0  ->  4 x 5           20 % 20 = 0  ->  20 x 1  (repeat of 1 x 20)
```

So we only need to look at the first half of each list, i.e. **divisors up to $\sqrt{n}$**.

**Proof.** Suppose $n = a \times b$ with $a \le b$. Then $a^2 \le a \times b = n$, so $a \le \sqrt{n}$. Therefore:

> **If $n$ has any divisor other than $1$ and itself, it has one that is $\le \sqrt{n}$.**
> So to prove $n$ is prime it is enough to test $2, 3, ..., \lfloor\sqrt{n}\rfloor$.

```text
Divisor symmetry around sqrt(n):

  1 ---- d_small ----> sqrt(n) <---- n / d_small ---- n
          (test here)                  (automatic pairs!)
```

### 1.5 Optimised prime check: $O(\sqrt{n})$

The condition $c \le \sqrt{n}$ is the same as $c \times c \le n$ (square both sides). Using `c * c <= n` avoids floating-point square roots and keeps the code clean.

```python
def is_prime(n):
    if n <= 1:                 # 0, 1 and negatives cannot be prime
        return False
    c = 2
    while c * c <= n:          # same as c <= sqrt(n), avoids float inaccuracy
        if n % c == 0:         # c divides n evenly -> found a 3rd divisor
            return False
        c += 1
    return True                # no divisor up to sqrt(n) -> prime

for i in range(1, 11):
    print(f"{i:>2}: {'prime' if is_prime(i) else 'not prime'}")

print("10^9 + 7 prime?", is_prime(1_000_000_007))
```

**Output & analysis:**
```text
 1: not prime    (only 1 divisor)
 2: prime        (loop 2*2 <= 2 doesn't run -> returns True immediately)
 3: prime        (2*2 > 3 -> returns True)
 4: not prime    (c=2 divides 4 -> returns False on 1st iteration)
 ...
 9: not prime    (c=2 fails, c=3 divides 9 -> returns False)
10: not prime    (c=2 divides 10)
10^9 + 7 prime? True
```
Notice `1_000_000_007` only takes $\lfloor\sqrt{10^9 + 7}\rfloor - 1 \approx 31{,}621$ iterations instead of a billion.

**Dry run on $n = 17$:** We test $c = 2, 3, 4$ (because $4 \times 4 = 16 \le 17$, whereas $5 \times 5 = 25 > 17$). None divides $17$, so it returns `True`. Any larger divisor would pair with a smaller one $< 5$ that we already tested.

**Dry run on $n = 36$:** $c = 2$: $36 \bmod 2 = 0$ → returns `False` on the very first iteration (worst case only happens when $n$ *is* prime or a square of a prime like $49 = 7^2$).

| | Brute force | Optimised |
|---|---|---|
| Time | $O(n)$ | $O(\sqrt{n})$ |
| Space | $O(1)$ | $O(1)$ |
| For $n = 10^{6}$ | up to $10^{6}$ steps | up to $10^{3}$ steps |
| For $n = 10^{12}$ | impossible | $10^{6}$ steps (fine) |

```text
Steps
  ^             /  Brute force O(n)
  |           /
  |         /
  |       /
  |     /     . - '  Optimised O(sqrt(n))
  |   /   . '
  | / . '
  +------------------------> n
```

### 1.6 Using it to list primes

Printing all primes up to $N$ by calling `is_prime` for every number costs:

$$N \times \sqrt{N} = O(N\sqrt{N})$$

That works but is slow. Section 3 improves it to nearly $O(N)$ with the **Sieve of Eratosthenes**.

---

## 2. Factors (divisors) of a number

### 2.1 Definition

A **factor** (or **divisor**) of $n$ is a number that divides $n$ completely (remainder $0$).

$$\text{factors}(20) = \{1, 2, 4, 5, 10, 20\}, \qquad \text{factors}(12) = \{1, 2, 3, 4, 6, 12\}$$

A number is **prime exactly when it has two factors**.

### 2.2 Brute force: $O(n)$

Check every number from $1$ to $n$.

```python
def factors_brute(n):
    result = []
    for i in range(1, n + 1):
        if n % i == 0:
            result.append(i)
    return result

print(factors_brute(20))    # [1, 2, 4, 5, 10, 20]
```

Time $O(n)$, auxiliary space $O(1)$ (if we only print).

### 2.3 Using pairs: $O(\sqrt{n})$

Reuse the pairing idea from Section 1.4. If $i$ divides $n$, then **$n/i$ also divides $n$**. Both are factors, found with **one** division. So loop only while $i \times i \le n$, and every time $i$ divides $n$ record **both** $i$ and $n/i$.

**One special case:** when $n$ is a perfect square, e.g. $36 = 6 \times 6$, then $i = n/i = 6$. Record it **once**, not twice.

```python
def factors(n):
    result = []
    i = 1
    while i * i <= n:
        if n % i == 0:
            result.append(i)
            if i != n // i:            # avoid duplicating the square root
                result.append(n // i)
        i += 1
    return result

print(factors(20))   # [1, 20, 2, 10, 4, 5]   (correct but not in sorted order)
print(factors(36))   # [1, 36, 2, 18, 3, 12, 4, 9, 6]   (6 appears once)
```

### 2.4 Getting them in sorted order

Look at the order in which pairs are found for $20$:

```text
i      : 1   2   4          <- small factors, found in ASCENDING order
n // i : 20  10  5          <- large factors, found in DESCENDING order
```

So keep the small ones in the output as we go, **store the large ones separately**, and append them in reverse at the end.

```python
def factors_sorted(n):
    small, large = [], []
    i = 1
    while i * i <= n:
        if n % i == 0:
            small.append(i)            # discovered in ascending order
            if i != n // i:            # skip duplicate when n is a perfect square
                large.append(n // i)   # discovered in descending order
        i += 1
    return small + large[::-1]         # reverse large so the whole list is sorted

print(factors_sorted(20))   # [1, 2, 4, 5, 10, 20]
print(factors_sorted(36))   # [1, 2, 3, 4, 6, 9, 12, 18, 36]
```

**Dry run for $n = 36$:**

| $i$ | $36 \bmod i$ | `small` | `large` | Note |
|---|---|---|---|---|
| 1 | 0 | `[1]` | `[36]` | $1 \ne 36$ |
| 2 | 0 | `[1, 2]` | `[36, 18]` | $2 \ne 18$ |
| 3 | 0 | `[1, 2, 3]` | `[36, 18, 12]` | $3 \ne 12$ |
| 4 | 0 | `[1, 2, 3, 4]` | `[36, 18, 12, 9]` | $4 \ne 9$ |
| 5 | 1 | `[1, 2, 3, 4]` | `[36, 18, 12, 9]` | skipped |
| 6 | 0 | `[1, 2, 3, 4, 6]` | `[36, 18, 12, 9]` | $i = n // i = 6$, so not added to `large` |

Reversing `large` gives `[9, 12, 18, 36]`, and concatenating produces `[1, 2, 3, 4, 6, 9, 12, 18, 36]` in $O(\sqrt{n})$ without needing `.sort()`.

Because we now *store* factors, the extra space is proportional to how many there are (at most about $\sqrt{n}$ entries of each kind), so we say $O(\sqrt{n})$ time **and** $O(\sqrt{n})$ space. (Constants do not matter in Big-Oh.)

| Method | Time | Auxiliary space |
|---|---|---|
| Brute force (1 to $n$) | $O(n)$ | $O(1)$ |
| Pairs up to $\sqrt{n}$, print only | $O(\sqrt{n})$ | $O(1)$ |
| Pairs up to $\sqrt{n}$, sorted | $O(\sqrt{n})$ | $O(\sqrt{n})$ |

### 2.5 Connection to primes

```python
def count_factors(n):
    return len(factors(n))

print(count_factors(13))   # 2 -> prime
print(count_factors(12))   # 6 -> composite
print(count_factors(36))   # 9 -> odd count because 36 is a perfect square
```

> **Neat fact:** only perfect squares have an **odd** number of divisors, because their square root pairs with itself.

### 2.6 Prime factorisation of a single number ($O(\sqrt{n})$) & counting divisors

Every integer $n > 1$ can be written uniquely as a product of prime powers:

$$n = p_1^{e_1} \cdot p_2^{e_2} \cdot ... \cdot p_k^{e_k}$$

To factorise $n$ without building a sieve, divide out each candidate factor $d = 2, 3, ...$ up to $\sqrt{n}$ completely using a `while` loop. Because smaller prime factors are divided out completely before $d$ advances, $d$ can only divide the remaining $n$ when $d$ is prime! If `n > 1` remains after the loop, that remainder itself is a prime factor $> \sqrt{n}$ (there can be at most one such prime factor, since two primes $> \sqrt{n}$ would multiply to $> n$).

```python
def prime_factorise(n):
    """Returns dict {prime: exponent} for n > 1 in O(sqrt(n)) time."""
    factors = {}
    d = 2
    while d * d <= n:
        while n % d == 0:              # divide out d completely before moving on
            factors[d] = factors.get(d, 0) + 1
            n //= d
        d += 1
    if n > 1:                          # leftover > 1 is guaranteed to be prime
        factors[n] = factors.get(n, 0) + 1
    return factors

print(prime_factorise(84))    # {2: 2, 3: 1, 7: 1}  -> 84 = 2^2 * 3^1 * 7^1
print(prime_factorise(36))    # {2: 2, 3: 2}        -> 36 = 2^2 * 3^2
print(prime_factorise(97))    # {97: 1}             -> 97 is prime
```

**Formula for total number of divisors:** For $n = p_1^{e_1} p_2^{e_2} \cdot ... \cdot p_k^{e_k}$, each prime $p_i$ can be picked $0, 1, ..., e_i$ times ($e_i + 1$ choices), so:

$$\text{number of divisors} = (e_1 + 1)(e_2 + 1) \cdot ... \cdot (e_k + 1)$$

*Check on $36 = 2^2 \cdot 3^2$:* $(2 + 1)(2 + 1) = 3 \times 3 = 9$ divisors (matching `count_factors(36) == 9`). And notice this product is odd if and only if every $(e_i + 1)$ is odd, i.e. every $e_i$ is even — which means $n$ is a perfect square!

---

## 3. All primes up to N: the Sieve of Eratosthenes

### 3.1 The problem

> Given $N$, print all primes $\le N$.
> Example: $N = 40$ → `2 3 5 7 11 13 17 19 23 29 31 37`.

### 3.2 Brute force

As soon as you see an interview problem, **write the brute force first**. We already have `is_prime`, so just call it for each number:

```python
def primes_upto_brute(n):
    return [x for x in range(2, n + 1) if is_prime(x)]

print(primes_upto_brute(40))
# [2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37]
```

Each call costs $O(\sqrt{x})$ and there are $N$ calls: **$O(N\sqrt{N})$**. Can we avoid the repeated work, as we did with factor pairs?

### 3.3 The idea: eliminate multiples

Once you know that $2$ is prime, you know that $4, 6, 8, 10, 12, ...$ are **not** prime (because $2$ divides them). Do you need to test those numbers individually? No: **cross them out in one sweep.**

Then move to the next number that has **not** been crossed out. If $3$ survived, it is prime; cross out *its* multiples $6, 9, 12, 15, ...$ (many, like $6$ and $12$, are already gone).

When we reach $4$: it was already crossed out (by $2$). A crossed-out number is composite, because some smaller number divided it earlier. **Skip it.** Same for $6, 8, 9, ...$.

### 3.4 The data structure: a boolean array

Use an array indexed by the numbers themselves, `composite[i]`:

- `False` → not crossed out (so far): **prime** candidate,
- `True` → crossed out: **not prime**.

(A fresh boolean array is all `False`, which is why this convention is convenient. We assume everyone is prime and eliminate.)

Because we want index $N$ to exist and arrays start at $0$, make the array of size **$N + 1$**.

### 3.5 Step by step for $N = 40$

Legend: `(p)` = confirmed prime, `[x]` = crossed out, plain = not yet crossed. ($1$ is crossed out at the start: it is not prime.)

```text
Start: all numbers are candidates; 1 is removed.

p = 2  (prime). Cross out 4, 6, 8, ... 40:
[ 1] ( 2)   3  [ 4]   5  [ 6]   7  [ 8]   9  [10]
 11  [12]  13  [14]  15  [16]  17  [18]  19  [20]
 21  [22]  23  [24]  25  [26]  27  [28]  29  [30]
 31  [32]  33  [34]  35  [36]  37  [38]  39  [40]

p = 3  (prime). Cross out 9, 12, 15, ... (6 and 12 were already gone):
[ 1] ( 2) ( 3) [ 4]   5  [ 6]   7  [ 8] [ 9] [10]
 11  [12]  13  [14] [15] [16]  17  [18]  19  [20]
[21] [22]  23  [24]  25  [26] [27] [28]  29  [30]
 31  [32] [33] [34]  35  [36]  37  [38] [39] [40]

p = 4 -> already crossed out, skip.
p = 5  (prime). Cross out 25, 30, 35, 40 (10, 15, 20 were already gone):
[ 1] ( 2) ( 3) [ 4] ( 5) [ 6]   7  [ 8] [ 9] [10]
 11  [12]  13  [14] [15] [16]  17  [18]  19  [20]
[21] [22]  23  [24] [25] [26] [27] [28]  29  [30]
 31  [32] [33] [34] [35] [36]  37  [38] [39] [40]

p = 6 -> crossed out, skip.   Next candidate p = 7, but 7*7 = 49 > 40, so we STOP.
```

Everything not crossed out is prime:

$$2,\ 3,\ 5,\ 7,\ 11,\ 13,\ 17,\ 19,\ 23,\ 29,\ 31,\ 37.$$

### 3.6 Two optimisations (and why they are valid)

**(a) Start crossing out from $p \times p$, not $2p$.**
For $p = 5$ the multiples are $10, 15, 20, 25, ...$. But $10 = 2 \times 5$, $15 = 3 \times 5$, $20 = 4 \times 5$ all contain a smaller factor and were already removed by $2$ or $3$. The first multiple of $5$ that is *new* is $5 \times 5 = 25$. In general, $p \times k$ with $k < p$ has a factor $k < p$ that already removed it.

**(b) Stop the outer loop at $\sqrt{N}$.**
This is the same argument as for the prime check: any composite number $\le N$ has a divisor $\le \sqrt{N}$, so it is crossed out by a prime $p \le \sqrt{N}$. For $N = 40$, $\sqrt{40} \approx 6.3$, so we only process $p \le 6$. In code: `while p * p <= n`.

### 3.7 Code

First the direct version (start from $2p$, loop all the way to $N$):

```python
def sieve_simple(n):
    composite = [False] * (n + 1)          # index n must exist -> size n+1
    primes = []
    for i in range(2, n + 1):
        if not composite[i]:               # not crossed out -> prime
            primes.append(i)
            for j in range(2 * i, n + 1, i):   # cross out multiples of i
                composite[j] = True
    return primes

print(sieve_simple(40))
# [2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37]
```

Now with both optimisations:

```python
def sieve(n):
    if n < 2:
        return []
    composite = [False] * (n + 1)          # False = still a prime candidate
    p = 2
    while p * p <= n:                      # (b) only need p <= sqrt(n)
        if not composite[p]:
            for j in range(p * p, n + 1, p):   # (a) start at p*p, step p
                composite[j] = True
        p += 1
    return [i for i in range(2, n + 1) if not composite[i]]

print(sieve(40))   # [2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37]
print(sieve(37))   # [2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37]
print(len(sieve(100)))   # 25
```

Python-style speed-up using slice assignment (same algorithm, much faster in CPython):

```python
def sieve_fast(n):
    if n < 2:
        return []
    is_p = bytearray([1]) * (n + 1)        # 1 = prime candidate
    is_p[0] = is_p[1] = 0
    for p in range(2, int(n ** 0.5) + 1):
        if is_p[p]:
            is_p[p * p : n + 1 : p] = bytearray(len(range(p * p, n + 1, p)))
    return [i for i in range(2, n + 1) if is_p[i]]

print(sieve_fast(40) == sieve(40))   # True
```

### 3.8 Time and space complexity

**Space:** the array has $N + 1$ entries → $O(N)$ auxiliary space.

**Time:** count how many crossings happen. Prime $2$ crosses about $N/2$ numbers, prime $3$ about $N/3$, prime $5$ about $N/5$, and so on:

$$\frac{N}{2} + \frac{N}{3} + \frac{N}{5} + \frac{N}{7} + ... = N\left(\frac{1}{2} + \frac{1}{3} + \frac{1}{5} + \frac{1}{7} + ...\right)$$

The bracket is the **sum of reciprocals of the primes**, a "harmonic series over primes". It is known that this sum grows like $\log(\log N)$. Therefore:

$$T(N) = O(N \log \log N)$$

(The proof uses Taylor-series / Euler product ideas; knowing the bound $O(N \log \log N)$ is what matters for DSA.)

`log log N` grows extremely slowly: for $N = 10^{9}$, $\log_2\log_2 N \approx 5$. So the sieve is *nearly linear*.

**Comparison:**

| $N$ | Brute force $N\sqrt{N}$ | Sieve $\approx N \log_2\log_2 N$ |
|---|---|---|
| 256 | 4,096 | about 768 |
| $10^{4}$ | 1,000,000 | about 37,000 |
| $10^{6}$ | 1,000,000,000 | about 4,300,000 |

```text
Operations
  ^           |  Brute force O(N sqrt(N))
  |          /
  |         /
  |       /
  |     /         . '  Sieve O(N log log N)  (nearly linear)
  |   /       . '
  | /     . '  . '  O(N)
  +------------------------> N
```

> **When to use it.** Whenever you need *all primes up to $N$* (or many primality queries with a bounded $N$), build a sieve once. For a *single* number, `is_prime` in $O(\sqrt{n})$ is better.

### 3.9 Smallest prime factor (SPF) sieve for fast factorisation

The same crossing idea can remember *which prime* crossed a number out. That gives the **smallest prime factor** (SPF) of every number, and factorising any $x \le N$ then takes $O(\log x)$.

```python
def spf_sieve(n):
    spf = list(range(n + 1))                   # spf[i] = i initially (every number is its own SPF)
    for p in range(2, int(n ** 0.5) + 1):
        if spf[p] == p:                        # p was never overwritten -> p is prime
            for j in range(p * p, n + 1, p):
                if spf[j] == j:                # only set the FIRST (smallest) prime dividing j
                    spf[j] = p
    return spf

def prime_factors(x, spf):
    result = []
    while x > 1:
        result.append(spf[x])                  # grab smallest prime factor of x
        x //= spf[x]                           # shrink x by at least half -> O(log x) steps
    return result

spf = spf_sieve(100)
print("spf[84] =", spf[84], " -> factors:", prime_factors(84, spf))
print("spf[97] =", spf[97], " -> factors:", prime_factors(97, spf))
```

**Output & trace for `84`:**
```text
spf[84] = 2  -> factors: [2, 2, 3, 7]
spf[97] = 97 -> factors: [97]
```
Step-by-step division: `84 -> (÷2) 42 -> (÷2) 21 -> (÷3) 7 -> (÷7) 1`. Since each step divides $x$ by at least $2$, factorising any $x \le N$ takes at most $\log_2 x$ divisions ($O(\log x)$ time), which is huge when answering thousands of factorisation queries!

> **Memory note ($N > 10^7$):** A standard sieve needs $O(N)$ memory ($\sim 10^7$ ints/bytes fits easily, $10^9$ does not). When asked for primes in a large range $[L, R]$ (e.g. $L, R \le 10^{12}$ with $R - L \le 10^6$), use a **segmented sieve**: sieve primes up to $\sqrt{R}$ first, then mark multiples only inside the shifted array of size $R - L + 1$.

---

## 4. Finding square roots

> **Problem.** Given $n$, compute $\sqrt{n}$ without a library function.
> (Interviews ask for the *integer part*; harder variants ask for a few decimal places.)

### 4.1 Linear scan

The integer square root of $36$: try $1 \times 1, 2 \times 2, 3 \times 3, ...$ until the square reaches $36$ (it does at $6$). For non-perfect squares, take the last $i$ with $i \times i \le n$. Time $O(\sqrt{n})$.

But we are testing a **sorted sequence** of candidates $0, 1, 2, ..., n$ (their squares are increasing). Whenever you search a sorted range, think **binary search**.

### 4.2 Binary search on the answer: $O(\log n)$

Search the range $[0, n]$. Look at the middle element `mid`:

```text
 0 ................ 18 ................ 36
 start             mid                  end

 if mid * mid > n   -> answer is smaller       -> end   = mid - 1
 else               -> answer is mid or bigger -> start = mid + 1  (remember mid as a candidate)
```

Visualising how the search window halves on $y = x^2$:

```text
x^2
  ^                 / (36, 1296)
  |                /
  |       18^2=324/  <- too big: discard right half
  |              /
  |  n=36 ------*--- <- hit at mid=6
  |           / |
  +---------*---+-------------------> x
  0         6  18    36
  [<-search->]  (halves each step -> O(log n))
```

For $n = 36$: $18^2 = 324 > 36$, so move left, and so on.

| start | end | mid | mid² | action |
|---|---|---|---|---|
| 0 | 36 | 18 | 324 | too big → end = 17 |
| 0 | 17 | 8 | 64 | too big → end = 7 |
| 0 | 7 | 3 | 9 | $\le 36$ → remember 3, start = 4 |
| 4 | 7 | 5 | 25 | $\le 36$ → remember 5, start = 6 |
| 6 | 7 | 6 | 36 | equals $n$ → perfect square, answer 6 |

```python
def isqrt_binary(n):
    """floor(sqrt(n)) for n >= 0, using binary search."""
    start, end = 0, n
    ans = 0
    while start <= end:
        mid = start + (end - start) // 2      # avoids overflow in other languages
        if mid * mid == n:
            return mid                         # perfect square
        elif mid * mid > n:
            end = mid - 1                      # root lies in the left half
        else:
            ans = mid                          # mid is a valid floor candidate
            start = mid + 1                    # try for something larger
    return ans

print(isqrt_binary(36))   # 6
print(isqrt_binary(40))   # 6   (floor of 6.3245...)
print(isqrt_binary(50))   # 7
```

**Complexity:** the range halves each step → $T(n) = T(n/2) + O(1)$ → $O(\log n)$ time, $O(1)$ space.

### 4.3 Adding decimal places

$\sqrt{40} = 6.3245...$. The integer part ($6$) comes from the binary search above. To get decimals, **extend one digit at a time**:

1. Start with `root = 6`.
2. Add $0.1$ repeatedly while `root * root <= n`. When it overshoots, step back once.
3. Repeat with step $0.01$, then $0.001$, and so on, once per decimal place wanted.

```text
root = 6
step 0.1  : 6.1, 6.2, 6.3  (6.3^2 = 39.69 <= 40)   6.4^2 = 40.96 > 40  -> back to 6.3
step 0.01 : 6.31, 6.32     (6.32^2 = 39.9424)      6.33^2 = 40.0689 > 40 -> back to 6.32
step 0.001: 6.321 ... 6.324 (6.324^2 = 39.992976)  6.325^2 = 40.0056 > 40 -> back to 6.324
Answer to 3 decimals: 6.324
```

```python
def sqrt_binary(n, precision):
    """sqrt(n) to `precision` decimal places: binary search for the integer part, then digit by digit."""
    root = isqrt_binary(n)
    step = 0.1
    for _ in range(precision):
        while root * root <= n:            # keep adding the step
            root += step
        root -= step                       # overshot, go back once
        step /= 10                         # next decimal place
    return round(root, precision)

print(sqrt_binary(40, 3))    # 6.324
print(sqrt_binary(36, 3))    # 6.0
print(sqrt_binary(2, 4))     # 1.4142
```

**Complexity:** the binary search costs $O(\log n)$. Each decimal digit needs at most $10$ steps, and the number of digits (the precision $p$) is a constant we choose. So the total is $O(\log n + p)$, usually written **$O(\log n)$**.

> **Caution:** adding $0.1$ in floating point accumulates tiny errors. For exact digits use integers: the first $p$ decimals of $\sqrt{n}$ equal `isqrt(n * 10**(2p)) / 10**p`.
> `math.isqrt(40 * 10**6) / 10**3` gives `6.324`.

### 4.4 Newton–Raphson method

There is a much faster way. For any guess $x$ of $\sqrt{n}$, a *better* guess is:

$$\text{root} = \frac{1}{2}\left(x + \frac{n}{x}\right)$$

**Why does this work (intuition)?**

- If $x$ is **too big** ($x > \sqrt{n}$), then $n/x$ is **too small**, and vice versa. The true root lies between them, so their **average** is closer to the root than either.
- If the guess is exactly right, $x = \sqrt{n}$, then $\frac{1}{2}(\sqrt{n} + \frac{n}{\sqrt{n}}) = \frac{1}{2}(\sqrt{n} + \sqrt{n}) = \sqrt{n}$. The formula leaves a correct guess unchanged.

**Derivation.** Newton–Raphson finds a zero of $f(x) = x^2 - n$ by following the tangent line at the current guess $x_0$:

1. Slope of tangent at $x_0$ is $f'(x_0) = 2x_0$.
2. Tangent line equation: $y - (x_0^2 - n) = 2x_0(x - x_0)$.
3. Set $y = 0$ (where the tangent crosses the x-axis) and solve for $x$:

$$x = x_0 - \frac{x_0^2 - n}{2x_0} = \frac{2x_0^2 - x_0^2 + n}{2x_0} = \frac{x_0 + n/x_0}{2}$$

```text
f(x) = x^2 - n
  ^               /  f(x0)
  |             / |
  |           /   |  <- tangent line hits x-axis at x1 = (x0 + n/x0) / 2
  |         / . ' |
  |       / .'    |
--+-----*--*------+--------> x
     sqrt(n) x1   x0
```

**Algorithm:**

1. Assign $x = n$ (any positive starting guess works).
2. Repeat: compute `root = 0.5 * (x + n / x)`. The error is `|root - x|`. If the error is smaller than the tolerance, stop and report `root`.
3. Otherwise update $x = \text{root}$ and repeat.

**Trace for $n = 40$, tolerance $1$ (starting at $x = 40$):**

| $x$ | new root | error $\lvert \text{root} - x \rvert$ |
|---|---|---|
| 40 | 20.5 | 19.5 |
| 20.5 | 11.2256 | 9.2744 |
| 11.2256 | 7.3944 | 3.8312 |
| 7.3944 | **6.4020** | 0.9925 → below 1, **stop** |
| 6.4020 | 6.3250 | 0.0769 |
| 6.3250 | 6.32456 | 0.0005 |

With tolerance $1$ we get $6.402$; with tolerance $0.5$ we get $6.325$. A smaller tolerance means more precision but more iterations.

```python
def sqrt_newton(n, tolerance=1e-9):
    x = float(n)                              # step 1: initial guess
    while True:
        root = 0.5 * (x + n / x)              # step 2: improved guess
        if abs(root - x) < tolerance:         # error small enough -> done
            return root
        x = root                              # step 3: update and repeat

print(sqrt_newton(40, 1))        # 6.401955619075...   (tolerance 1)
print(sqrt_newton(40, 0.5))      # 6.325023209103...   (tolerance 0.5)
print(sqrt_newton(40))           # 6.324555320336...   (very precise)
print(sqrt_newton(2))            # 1.414213562373...
```

An **integer-only** Newton version also works and gives $\lfloor\sqrt{n}\rfloor$ exactly:

```python
def isqrt_newton(n):
    if n < 2:
        return n
    x = n
    y = (x + n // x) // 2
    while y < x:                 # the sequence decreases until it reaches floor(sqrt(n))
        x = y
        y = (x + n // x) // 2
    return x

print(isqrt_newton(40), isqrt_newton(36), isqrt_newton(10**18))   # 6 6 1000000000
```

**Complexity.** Newton's method converges *quadratically*: the number of correct digits roughly **doubles** each iteration. Formally it takes $O\big((\log n) \cdot F(n)\big)$, where $F(n)$ is the cost of computing $f(x)/f'(x)$ to $n$-digit precision, so in practice it finishes in very few iterations.

### 4.5 Comparison

| Method | Idea | Time |
|---|---|---|
| Linear scan | test $1, 2, 3, ...$ | $O(\sqrt{n})$ |
| Binary search | halve the range of candidates | $O(\log n)$ |
| Newton–Raphson | repeatedly average $x$ and $n/x$ | very fast (quadratic convergence) |
| `math.isqrt(n)` | built-in exact integer sqrt | exact, use in real code |

---

## 5. Modular arithmetic

### 5.1 What is "mod"?

$a \bmod m$ (written `a % m`) is the **remainder** when $a$ is divided by $m$. It always lies in $0, 1, ..., m-1$.

$$17 \bmod 5 = 2, \qquad 100 \bmod 7 = 2, \qquad 12 \bmod 12 = 0$$

Every integer can be written as $a = q\,m + r$ with $0 \le r < m$; here $r = a \bmod m$.

Think of modulo $m$ as **clock arithmetic** wrapping around a circle of size $m$ (for example, $m = 5$ wraps every $5$ steps):

```text
          0 (5, 10, 15, ...)
        /   \
       4     1 (6, 11, ...)     Moving clockwise = +1
       |     |                  Wrapping past m-1 returns to 0
       3 --- 2 (7, 12, ...)     Moving anti-clockwise past 0 wraps (+m)
```

> **Sign warning.** In Python, `a % m` is non-negative when $m > 0$ (e.g. `-3 % 12 == 9`). In Java/C++, `-3 % 12` is `-3`. This is why the subtraction formula below adds $m$.

### 5.2 Why do we need it?

Many problems say *"print the answer modulo $10^9 + 7$"*. The true answer can be astronomically large (e.g. $7^{100000}$), so it will not fit in an `int` (max $2^{31}-1 \approx 2.1 \times 10^{9}$) or even a `long`.

But the final result $\bmod\ m$ is always in $[0, m-1]$, so it **is** small. The trick is to apply `% m` **at every step**, never letting numbers grow. For that we need to know which operations survive taking mod.

**The overflow problem, concretely.** Suppose a machine can only hold numbers up to 200, and $a = 100$, $b = 200$, $m = 40$. We want $(a + b) \bmod 40$:

- Naively: $a + b = 300$, which **overflows** the limit of 200.
- With mod first: $(100 \bmod 40) + (200 \bmod 40) = 20 + 0 = 20$, then $20 \bmod 40 = 20$ (matching $300 \bmod 40 = 20$).

### 5.3 The properties

Let $m > 0$.

| Operation | Formula |
|---|---|
| **Addition** | $(a + b) \bmod m = \big((a \bmod m) + (b \bmod m)\big) \bmod m$ |
| **Subtraction** | $(a - b) \bmod m = \big((a \bmod m) - (b \bmod m) + m\big) \bmod m$ |
| **Multiplication** | $(a \cdot b) \bmod m = \big((a \bmod m) \cdot (b \bmod m)\big) \bmod m$ |
| **Division** | $\left(\frac{a}{b}\right) \bmod m = \big((a \bmod m) \cdot (b^{-1} \bmod m)\big) \bmod m$ (modular inverse, §5.5) |
| **Idempotence** | $(a \bmod m) \bmod m = a \bmod m$ |
| **Multiples of $m$** | $m^x \bmod m = 0$ for every positive integer $x$ |

**Why addition and multiplication work (proof sketch).** Write $a = q_1 m + r_1$ and $b = q_2 m + r_2$. Then

- $a + b = (q_1 + q_2)m + (r_1 + r_2)$: the multiples of $m$ vanish under mod, leaving $r_1 + r_2$.
- $a \cdot b = q_1 q_2 m^2 + (q_1 r_2 + q_2 r_1)m + r_1 r_2$: again everything except $r_1 r_2$ is a multiple of $m$.

**Why $+m$ in subtraction?** $(a \bmod m) - (b \bmod m)$ can be negative (e.g. $7 - 10 = -3$). Adding $m$ makes it non-negative before the final mod.

**Worked check with $m = 12$, $a = 115$, $b = 70$:** $a \bmod 12 = 7$ and $b \bmod 12 = 10$.

| Operation | Direct | Using properties |
|---|---|---|
| $a + b$ | $185 \bmod 12 = 5$ | $(7 + 10) \bmod 12 = 17 \bmod 12 = 5$ |
| $a - b$ | $45 \bmod 12 = 9$ | $(7 - 10 + 12) \bmod 12 = 9$ |
| $a \cdot b$ | $8050 \bmod 12 = 10$ | $(7 \cdot 10) \bmod 12 = 70 \bmod 12 = 10$ |

```python
a, b, m = 115, 70, 12

print((a + b) % m, ((a % m) + (b % m)) % m)             # 5 5
print((a - b) % m, ((a % m) - (b % m) + m) % m)         # 9 9
print((a * b) % m, ((a % m) * (b % m)) % m)             # 10 10

# Simulating a 32-bit signed int to see the overflow problem:
def to_int32(x):
    x &= 0xFFFFFFFF
    return x - (1 << 32) if x >= (1 << 31) else x

MOD = 10**9 + 7
big = 2_000_000_000
print(to_int32(big + big))                      # -294967296   (overflowed!)
print(((big % MOD) + (big % MOD)) % MOD)        # 999999979  (always stays below MOD)
```

> **Division is different — why naive division fails:** Suppose $a = 12,\ b = 4,\ m = 5$. The true answer is $(12 / 4) \bmod 5 = 3 \bmod 5 = 3$. If you naively reduced first, $\frac{12 \bmod 5}{4 \bmod 5} = \frac{2}{4} = 0.5$, which isn't even an integer! Division requires multiplying by the *modular inverse* instead.

### 5.4 Modulo "gotchas" worth remembering

- $(a \bmod m) \bmod m = a \bmod m$: applying mod twice changes nothing, so adding extra `% m` is always safe.
- Reduce **after each** operation in a long chain (e.g. in a loop multiplying thousands of numbers).
- Keep the sign in mind in other languages: use `((x % m) + m) % m` to get a non-negative result.

### 5.5 Multiplicative modular inverse

For division we need $b^{-1} \bmod m$, defined as the number $y$ with

$$(b \cdot y) \bmod m = 1.$$

**Example:** modulo $7$, the inverse of $6$ is $6$, because $6 \times 6 = 36$ and $36 \bmod 7 = 1$ ($7 \times 5 = 35$, remainder $1$).

**When does it exist?** Exactly when $b$ and $m$ are **coprime**, i.e. share no common factor except $1$ (their $\gcd$ is $1$). For instance $6$ and $7$ are coprime (the only common factor is $1$).

```python
def mod_inverse_brute(b, m):
    for y in range(1, m):
        if (b * y) % m == 1:
            return y
    return None                      # no inverse (b and m not coprime)

print(mod_inverse_brute(6, 7))       # 6
print(mod_inverse_brute(3, 11))      # 4    (3 * 4 = 12 = 1 mod 11)
print(mod_inverse_brute(4, 8))       # None (gcd(4, 8) = 4)
print(pow(6, -1, 7))                 # 6    (Python 3.8+ built-in)
```

The brute force is $O(m)$. Faster ways are in §5.6 (Fermat, prime modulus) and §7.8 (extended Euclid).

### 5.6 Fermat's little theorem

If $p$ is a **prime** that does **not divide** $b$, then:

$$b^{p-1} \equiv 1 \pmod p \quad \to \quad a \cdot b^{p-1} \bmod p = a \bmod p$$

Multiplying both sides by $b^{-1}$ gives a very useful consequence:

$$b^{-1} \equiv b^{p-2} \pmod p$$

So for a prime modulus, the inverse is just a **modular power**, computed quickly with binary exponentiation (next section). (Proving Fermat's theorem or the Chinese Remainder Theorem is deeper number theory; for DSA interviews, knowing and using these properties is enough.)

```python
p = 7
for b in range(1, p):
    assert pow(b, p - 1, p) == 1              # Fermat: b^(p-1) = 1 (mod p)
    assert (b * pow(b, p - 2, p)) % p == 1    # b^(p-2) is the inverse of b
print("Fermat checks passed")
```

---

## 6. Fast exponentiation (binary exponentiation)

> **Problem.** Compute $a^b$, or $a^b \bmod m$, for very large $b$.

### 6.1 Naive method: $O(b)$

Multiply $a$ by itself $b$ times.

```python
def power_naive(a, b):
    result = 1
    for _ in range(b):
        result *= a
    return result

print(power_naive(3, 4))    # 81
```

This takes $b$ multiplications. If $b = 10^{9}$ that is far too slow. Is there a cleverer way?

### 6.2 The idea: halve the exponent

Write $b$ in binary. For example $11 = 1011_2 = 8 + 2 + 1$, so

$$5^{11} = 5^{8} \cdot 5^{2} \cdot 5^{1}.$$

Equivalently, **split the problem in half**:

$$a^{b} = \begin{cases} 1 & b = 0 \\ \left(a^{b/2}\right)^2 & b \text{ even} \\ \left(a^{\lfloor b/2 \rfloor}\right)^2 \cdot a & b \text{ odd} \end{cases}$$

For $5^{13}$:

```text
5^13 = (5^6)^2 * 5          13 is odd
5^6  = (5^3)^2              6  is even
5^3  = (5^1)^2 * 5          3  is odd
5^1  = (5^0)^2 * 5 = 5      1  is odd      (5^0 = 1)
```

Only four "levels" instead of $13$ multiplications. Each level computes the half-power **once** and squares it (never compute the half power twice!).

### 6.3 Recursive code and trace

```python
def power(a, b):
    if b == 0:
        return 1
    x = power(a, b // 2)         # solve the half-size problem ONCE
    if b % 2 == 1:
        return x * x * a         # odd exponent needs one extra factor of a
    return x * x                 # even exponent

print(power(3, 5))      # 243
print(power(2, 10))     # 1024
```

**Trace of `power(3, 5)`:**

```text
power(3,5)         b odd,  x = power(3,2) = 9   ->  9*9*3 = 243
 └─ power(3,2)     b even, x = power(3,1) = 3   ->  3*3   = 9
     └─ power(3,1) b odd,  x = power(3,0) = 1   ->  1*1*3 = 3
         └─ power(3,0) -> 1   (base case)
```

Each call hands the problem down, waits for the answer ("let me get the answer from someone else"), then combines it, exactly as in any recursion.

### 6.4 Complexity

The exponent halves at every call: $T(b) = T(b/2) + O(1)$. This is the same recurrence as binary search, so:

$$T(b) = O(\log b)$$

(With Akra-Bazzi: $a_1 = 1,\ b_1 = 1/2$ → $p = 0$, and $\int_1^b \frac{1}{u}\,du = \ln b$.)

- Time: $O(\log b)$ multiplications.
- Space: $O(\log b)$ for the recursion stack (height of the recursion tree), or $O(1)$ for the iterative version below.

```text
Multiplications
  ^         /  Naive O(b)
  |        /
  |       /
  |      /
  |     /     . - '  Binary exponentiation O(log b)
  |    /  . '        (b = 10^9 -> ~30 steps)
  |  /. '
  +------------------------> Exponent (b)
```

| $b$ | naive multiplications | binary exponentiation (about) |
|---|---|---|
| 13 | 13 | 4 |
| 1,000 | 1,000 | 10 |
| $10^{9}$ | $10^{9}$ | 30 |

### 6.5 Iterative version (using the bits of $b$)

Look at $b = 13 = 1101_2$. Scan the bits from least significant: whenever a bit is $1$, multiply the answer by the current power of $a$; after each bit, **square** $a$.

```text
b = 13 = 1101 (binary)

bit  : 1    0    1    1
power: a^1  a^2  a^4  a^8        (a squared each step)
use? : yes  no   yes  yes
result = a^1 * a^4 * a^8 = a^13
```

```python
def power_iter(a, b):
    result = 1
    while b > 0:
        if b & 1:                # bitwise AND with 1 checks if b is odd (lowest bit == 1)
            result *= a          # include current power of a in the product
        a *= a                   # square base: a -> a^2 -> a^4 -> a^8 ...
        b >>= 1                  # right-shift by 1 bit (same as b //= 2, drops processed bit)
    return result

print("5^13 match?", power_iter(5, 13) == 5 ** 13)
print("2^100 =", power_iter(2, 100))
```

**Output & analysis:**
```text
5^13 match? True
2^100 = 1267650600228229401496703205376
```
`2^100` takes just `7` loop iterations (`100` has `7` bits: `1100100_2`) instead of `100` multiplications.

### 6.6 Modular exponentiation

Now put the modulus in. Because multiplication survives mod, reduce **after every multiplication** (the properties of §5.3), so numbers never exceed $m^2$:

```python
def power_mod(a, b, m):
    result = 1
    a %= m                        # reduce the base once
    while b > 0:
        if b & 1:
            result = (result * a) % m
        a = (a * a) % m
        b >>= 1
    return result

print(power_mod(7, 100000, 10))                       # 1   -> 7^100000 mod 10 (7^4 = 2401 ends in 1)
print(power_mod(2, 10, 1000))                         # 24  -> 1024 mod 1000
print(power_mod(3, 10**18, 10**9 + 7))                # works instantly
print(power_mod(3, 10**18, 10**9 + 7) == pow(3, 10**18, 10**9 + 7))   # True
```

The recursive modular version:

```python
def power_mod_rec(a, b, m):
    if b == 0:
        return 1 % m
    x = power_mod_rec(a, b // 2, m)
    x = (x * x) % m              # (x*x) mod m
    if b % 2 == 1:
        x = (x * a) % m          # extra factor of a for odd exponents
    return x

print(power_mod_rec(2, 10, 1000))    # 24
```

> **Python built-in:** `pow(a, b, m)` does exactly this. Use it in real code; write your own for interviews.
>
> **Note for 64-bit C++/Java:** If $m$ is around $10^{18}$, `(result * a)` can overflow 64-bit integers before `% m`. To avoid that, use **binary multiplication** (Russian peasant multiplication: compute `(a * b) % m` by adding and doubling `a` in $O(\log b)$ steps) or `__int128` in C++.

### 6.7 Speed demo

```python
import time

a, b = 3, 100_000
t = time.perf_counter(); power_naive(a, b); t_naive = time.perf_counter() - t
t = time.perf_counter(); power_mod(a, b, 10**9 + 7); t_fast = time.perf_counter() - t
print(f"naive: {t_naive:.3f}s   binary exponentiation (mod): {t_fast:.6f}s")
# naive takes far longer (and builds a number with ~47,700 digits); the modular version is instant
```

---

## 7. GCD / HCF and Euclid's algorithm

### 7.1 Definition

The **GCD** (greatest common divisor), also called **HCF** (highest common factor), of $a$ and $b$ is the **largest number that divides both**.

List the factors and pick the biggest common one:

| Numbers | Factors | Common factors | GCD |
|---|---|---|---|
| $4,\ 18$ | $\{1,2,4\}$ and $\{1,2,3,6,9,18\}$ | $1, 2$ | $\mathbf{2}$ |
| $3,\ 9$ | $\{1,3\}$ and $\{1,3,9\}$ | $1, 3$ | $\mathbf{3}$ |
| $60,\ 45$ | $\{1,2,3,4,5,6,10,12,15,20,30,60\}$ and $\{1,3,5,9,15,45\}$ | $1, 3, 5, 15$ | $\mathbf{15}$ |

Two numbers are **coprime** when $\gcd = 1$ (e.g. $6$ and $7$).

```python
def gcd_brute(a, b):
    best = 1
    for d in range(1, min(a, b) + 1):
        if a % d == 0 and b % d == 0:
            best = d
    return best

print(gcd_brute(60, 45))    # 15
print(gcd_brute(4, 18))     # 2
```

This is $O(\min(a, b))$. Euclid's algorithm is dramatically faster, but first let us understand what a GCD *really* is, because the same fact explains why Euclid works.

### 7.2 A second, deeper definition (the Die Hard water jugs)

In the movie *Die Hard with a Vengeance*, a bomb can only be disarmed by placing **exactly 4 gallons** of water on a scale. There is no marking on the jugs, and only two jugs are available: **3 gallons** and **5 gallons**. How do you measure 4?

You cannot "fill about 2/3 of a jug"; only exact operations are allowed: **fill** a jug, **empty** a jug, or **pour** one into the other until the source is empty or the target is full.

State $(A, B)$ = (water in the 3-gallon jug, water in the 5-gallon jug):

```text
Round 1:  (0,0) -> fill A (3,0) -> pour A into B (0,3)
Round 2:  (0,3) -> fill A (3,3) -> pour A into B until B is full (1,5)
          (1,5) -> empty B (1,0) -> pour A into B (0,1)
Round 3:  (0,1) -> fill A (3,1) -> pour A into B (0,4)   <-- 4 gallons!
```

Notice that even though we never "measured 1 gallon" directly, we *created* it (the $(0,1)$ state) and used it.

**Turning this into an equation.** Suppose jug $A$ (capacity $a$) was filled $s_1$ times in total and jug $B$ (capacity $b$) was emptied $s_2$ times. The water remaining in $B$ at the end is

$$r = a\,s_1 - b\,s_2 .$$

Rename $x = s_1$ and $y = -s_2$ and this becomes

$$r = a\,x + b\,y \qquad (x, y \text{ integers, possibly negative}).$$

So **every amount we can ever produce is an integer combination of the jug sizes**, and the water-jug question "can we make $L$?" becomes "does $a\,x + b\,y = L$ have an integer solution?"

**Which values of $ax + by$ are possible?** Look at the smallest *positive* value it can take.

- $3x + 5y$: with $x = -3,\ y = 2$ we get $-9 + 10 = \mathbf{1}$. The minimum positive value is $1$.
- $3x + 9y = 3(x + 3y)$: with $x = -2,\ y = 1$ we get $3(-2 + 3) = \mathbf{3}$. The minimum positive value is $3$.

And these are exactly $\gcd(3, 5) = 1$ and $\gcd(3, 9) = 3$! 

> **Bézout's identity:** $\gcd(a, b)$ is the smallest positive value of $a x + b y$ ($x, y \in \mathbb{Z}$).
> Moreover, **every** value $a x + b y$ is a multiple of $\gcd(a, b)$, and every multiple of it can be reached.

**Why every combination is a multiple of the GCD:** if $g = \gcd(a, b)$ divides both $a$ and $b$, then it divides $ax + by$ for any $x, y$. (Take $g$ out as a common factor.) That is why a combination can never be smaller than $g$ unless it is $0$.

**Consequence for the jugs:** $L$ can be formed from jugs $a, b$ if and only if $\gcd(a, b)$ divides $L$.

| Jugs | Target | $\gcd$ | Possible? | Why |
|---|---|---|---|---|
| 2, 4 | 5 | 2 | **No** | $2x + 4y = 2(x + 2y) = 5$ → $x + 2y = 2.5$, not an integer |
| 3, 6 | 9 | 3 | **Yes** | $3(x + 2y) = 9$ → $x + 2y = 3$ |
| 3, 5 | 4 (or 17, or anything) | 1 | **Yes** | $1$ divides everything; whenever the GCD is $1$ you can form any amount |

> **Note on real jugs:** the *algebra* says which amounts are *combinations*. With physical jugs you additionally cannot hold more than the capacity (for two jugs, at most $a + b$ in total, and at most $\max(a, b)$ in a single jug). That is why the algebraic answer is stated as "can form", and a search (BFS) finds actual pouring steps.

BFS to find an actual shortest pouring sequence:

```python
from collections import deque
from math import gcd

def water_jug(a, b, target):
    """Return a list of (A, B) states reaching `target` in either jug, or None."""
    if target % gcd(a, b) != 0 or target > max(a, b):
        return None                                   # algebraically or physically impossible
    start = (0, 0)
    parent = {start: None}
    queue = deque([start])
    while queue:
        x, y = queue.popleft()
        if x == target or y == target:                # rebuild the path
            path, cur = [], (x, y)
            while cur is not None:
                path.append(cur)
                cur = parent[cur]
            return path[::-1]
        pour_xy = min(x, b - y)                       # pour A -> B
        pour_yx = min(y, a - x)                       # pour B -> A
        for nxt in [(a, y), (x, b), (0, y), (x, 0),
                    (x - pour_xy, y + pour_xy), (x + pour_yx, y - pour_yx)]:
            if nxt not in parent:
                parent[nxt] = (x, y)
                queue.append(nxt)
    return None

print(water_jug(3, 5, 4))
# one shortest sequence: [(0,0),(0,5),(3,2),(0,2),(2,0),(2,5),(3,4)]  (6 moves)
print(water_jug(2, 4, 5))   # None
```

(The search may find a different, equally short sequence from the one drawn above.)

### 7.3 Euclid's algorithm

$$\gcd(a, b) = \gcd(b \bmod a,\ a) \qquad \text{(equivalently } \gcd(a, b) = \gcd(b,\ a \bmod b)\text{)}$$

**Example:**

$$\gcd(105, 224) = \gcd(224 \bmod 105,\ 105) = \gcd(14, 105) = \gcd(105 \bmod 14,\ 14) = \gcd(7, 14) = \gcd(0, 7) = 7$$

**Stopping rule.** If one number is $0$, the answer is the other: $\gcd(0, b) = b$. (Because every number divides $0$, so the largest common divisor of $0$ and $b$ is $b$.) Since the remainders keep shrinking, you must reach $0$.

### 7.4 Why does it work? (the intuition)

By Bézout, $\gcd(105, 224)$ is the minimum positive value of $105x + 224y$. We claim this equals the minimum positive value of $14x' + 105y'$.

**Why we may "subtract":** the GCD of $105$ and $224$ also divides *any* integer combination of them, such as:

$$224 - 2 \times 105 = 14 \qquad (\text{this is exactly } 224 \bmod 105)$$

So every common divisor of $(105, 224)$ is also a common divisor of $(14, 105)$. Conversely, $224 = 2 \times 105 + 14$, so every common divisor of $(14, 105)$ divides $224$ too. **The two pairs have exactly the same common divisors**, hence the same greatest one. Replacing the bigger number by "bigger minus a multiple of the smaller" (the remainder) does not change the GCD, but it makes the numbers smaller.

### 7.5 Code

```python
def gcd(a, b):                        # gcd(a, b) = gcd(b mod a, a)
    if a == 0:
        return b                      # base case
    return gcd(b % a, a)

print(gcd(60, 45))     # 15
print(gcd(105, 224))   # 7
print(gcd(4, 8))       # 4
print(gcd(4, 9))       # 1   (4 and 9 are coprime)
print(gcd(0, 300))     # 300 (base case)
```

The other common form (works whichever number is larger, because the first step simply swaps them), and an iterative version:

```python
def gcd2(a, b):                       # gcd(a, b) = gcd(b, a mod b)
    if b == 0:
        return a
    return gcd2(b, a % b)

def gcd_iter(a, b):                   # no recursion -> O(1) space
    while b:
        a, b = b, a % b
    return a

print(gcd2(45, 60), gcd_iter(60, 45))    # 15 15
```

**Trace of `gcd2(60, 45)`:**

```text
gcd2(60, 45)  -> b != 0  ->  gcd2(45, 60 % 45 = 15)
gcd2(45, 15)  -> b != 0  ->  gcd2(15, 45 % 15 = 0)
gcd2(15, 0)   -> b == 0  ->  return 15
```

The answer returned from the deepest call travels back up through every waiting call.

### 7.6 Time complexity

**Claim:** $O(\log \min(a, b))$.

**Reason:** after one step the pair becomes $(b, a \bmod b)$, and $a \bmod b < a/2$:

- if $b \le a/2$ then $a \bmod b < b \le a/2$;
- if $b > a/2$ then $a \bmod b = a - b < a/2$.

So **every two steps the numbers at least halve** → at most about $2\log_2(\min(a, b))$ steps. The worst case is two consecutive **Fibonacci numbers**:

```python
def gcd_steps(a, b):
    steps = 0
    while b:
        a, b = b, a % b
        steps += 1
    return steps

print(gcd_steps(89, 55))      # 9 steps (consecutive Fibonacci numbers: the worst case)
print(gcd_steps(10**18, 3))   # tiny
```

Compare: brute force on two 18-digit numbers could need up to $10^{18}$ steps, while Euclid needs at most about $90$.

```text
Value left
  ^  |
  |  * (224, 105)
  |  | \
  |  |   * (105, 14)      Euclid shrinks values by at least half every 2 steps
  |  |    \               -> O(log min(a, b))
  |  |     *--* (7, 0)
  +-----------------------> Step
```

| Version | Time | Extra space |
|---|---|---|
| Brute force | $O(\min(a, b))$ | $O(1)$ |
| Euclid (recursive) | $O(\log \min(a, b))$ | $O(\log \min(a, b))$ stack |
| Euclid (iterative) | $O(\log \min(a, b))$ | $O(1)$ |

### 7.7 GCD of many numbers

$\gcd(a, b, c) = \gcd(\gcd(a, b), c)$.

```python
from functools import reduce
from math import gcd as math_gcd

print(reduce(math_gcd, [12, 18, 30]))    # 6
print(math_gcd(60, 45))                  # 15   (built-in)
```

### 7.8 Extended Euclid (finding $x$ and $y$) and modular inverses

Bézout says $ax + by = \gcd(a, b)$ has integer solutions. **Extended Euclid** *finds* them while running the normal algorithm.

If $\gcd(b, a \bmod b) = g = b\,x_1 + (a \bmod b)\,y_1$ and $a \bmod b = a - \lfloor a/b \rfloor\, b$, then substituting gives

$$g = a\,y_1 + b\,\big(x_1 - \lfloor a/b \rfloor\, y_1\big).$$

```python
def ext_gcd(a, b):
    """returns (g, x, y) with a*x + b*y = g = gcd(a, b)"""
    if b == 0:
        return a, 1, 0
    g, x1, y1 = ext_gcd(b, a % b)
    return g, y1, x1 - (a // b) * y1

g, x, y = ext_gcd(3, 5)
print(g, x, y, 3 * x + 5 * y)     # 1 2 -1 1       (3*2 + 5*(-1) = 1)

def mod_inverse(b, m):
    g, x, _ = ext_gcd(b, m)
    if g != 1:
        return None               # inverse exists only if gcd(b, m) = 1
    return x % m

print(mod_inverse(6, 7), mod_inverse(3, 11), mod_inverse(4, 8))   # 6 4 None
```

**Step-by-step trace of `ext_gcd(30, 12)`:**

1. **Going down (Euclid steps):**
   - `ext_gcd(30, 12)` calls `ext_gcd(12, 6)` ($30 // 12 = 2$, $30 \bmod 12 = 6$)
   - `ext_gcd(12, 6)` calls `ext_gcd(6, 0)` ($12 // 6 = 2$, $12 \bmod 6 = 0$)
   - `ext_gcd(6, 0)` hits base case → returns `(g=6, x=1, y=0)` because $6(1) + 0(0) = 6$.
2. **Unwinding back up (`x = y1`, `y = x1 - (a // b) * y1`):**
   - At `(12, 6)` with `(x1, y1) = (1, 0)`: `x = 0`, `y = 1 - (12 // 6)*0 = 1` → `(6, 0, 1)` ($12(0) + 6(1) = 6$).
   - At `(30, 12)` with `(x1, y1) = (0, 1)`: `x = 1`, `y = 0 - (30 // 12)*1 = -2` → `(6, 1, -2)` ($30(1) + 12(-2) = 6$).

And for `ext_gcd(3, 5)`: it returns `(1, 2, -1)` because $3(2) + 5(-1) = 1$, so $3^{-1} \bmod 5 = 2 \bmod 5 = 2$ (check: $3 \times 2 = 6 \equiv 1 \pmod 5$).

This is the general-purpose way to get a modular inverse (it works for any modulus coprime to $b$, not only primes).

---

## 8. LCM

### 8.1 Definition

The **LCM** (least common multiple) of $a$ and $b$ is the **smallest positive number divisible by both**.

- $\operatorname{lcm}(2, 4) = 4$
- $\operatorname{lcm}(3, 7) = 21$
- $\operatorname{lcm}(9, 18) = 18$

**By listing multiples** for $60$ and $45$:

```text
multiples of 60: 60, 120, 180, 240, 300, 360, ...
multiples of 45: 45,  90, 135, 180, 225, 270, 315, 360, ...
common         :              180                  360 ...      -> smallest = 180
```

Listing works but is slow. There is a neat formula connecting LCM to GCD.

### 8.2 Deriving the formula

Let $d = \gcd(a, b)$. Since $d$ divides both, write

$$a = f \cdot d, \qquad b = g \cdot d \qquad\text{where } f = \frac{a}{d},\ g = \frac{b}{d}.$$

**Key fact: $f$ and $g$ have no common factor** (they are coprime). If they shared a factor $k > 1$, then $d \cdot k$ would also divide both $a$ and $b$, contradicting that $d$ is the *greatest* common divisor.

*Example:* $a = 9,\ b = 18$, $d = 9$, so $f = 1,\ g = 2$ (coprime). If someone wrongly used $d = 3$, they would get $f = 3,\ g = 6$, which share a factor $3$ — a signal that $d$ was not the greatest. Moving that $3$ into $d$ fixes it.

**The LCM must be a multiple of both $a = fd$ and $b = gd$.** The smallest such number is $f \cdot g \cdot d$:

- $f g d = (g)\cdot(fd) = g \cdot a$, a multiple of $a$.
- $f g d = (f)\cdot(gd) = f \cdot b$, a multiple of $b$.
- Any common multiple $M = a s = f d s$ must also equal $b t = g d t$, so $f s = g t$. Because $f$ and $g$ are coprime, $g$ must divide $s$, so $s \ge g$ and $M \ge f g d$. **So $f g d$ is the smallest.**

$$\operatorname{lcm}(a, b) = f \cdot g \cdot d$$

Now compute the product of the two numbers:

$$a \cdot b = (f d)(g d) = d \cdot (f g d) = \gcd(a, b) \cdot \operatorname{lcm}(a, b)$$

**The formula** (holds for **two** numbers only):

$$\gcd(a, b) \times \operatorname{lcm}(a, b) = a \times b \quad \to \quad \operatorname{lcm}(a, b) = \frac{a \times b}{\gcd(a, b)}$$

**Check:** $\gcd(60, 45) = 15$, $\operatorname{lcm} = 180$, and $15 \times 180 = 2700 = 60 \times 45$.

### 8.3 Code

```python
def gcd(a, b):
    return a if b == 0 else gcd(b, a % b)

def lcm(a, b):
    return a // gcd(a, b) * b          # divide first: smaller intermediate value (no overflow in C++/Java)

print(lcm(60, 45))     # 180
print(lcm(9, 18))      # 18
print(lcm(2, 7))       # 14
print(lcm(210, 105))   # 210
```

> **Why `a // gcd * b` and not `a * b // gcd`?** In fixed-width languages $a \times b$ can overflow even if the final LCM fits. Dividing first keeps the numbers small (the division is exact because $\gcd$ divides $a$).

### 8.4 LCM of many numbers

$\operatorname{lcm}(a, b, c) = \operatorname{lcm}(\operatorname{lcm}(a, b), c)$. (The product formula $\gcd \cdot \operatorname{lcm} = \text{product}$ does **not** extend to three numbers.)

```python
from functools import reduce

print(reduce(lcm, [12, 18, 30]))       # 180
```

### 8.5 Quick relationship summary

| Fact | Statement |
|---|---|
| Product rule | $\gcd(a,b)\cdot\operatorname{lcm}(a,b) = a\cdot b$ |
| Coprime numbers | $\gcd = 1$ → $\operatorname{lcm}(a,b) = a\cdot b$ |
| One divides the other | $a \mid b$ → $\gcd = a,\ \operatorname{lcm} = b$ |
| Ordering | $\gcd(a,b) \le \min(a,b) \le \max(a,b) \le \operatorname{lcm}(a,b)$ |
| Equal numbers | $\gcd(a,a) = \operatorname{lcm}(a,a) = a$ |

---

## 9. Factorials, permutations and combinations (nCr)

### 9.1 Factorial

$$n! = 1 \times 2 \times 3 \times ... \times n, \qquad 5! = 1 \cdot 2 \cdot 3 \cdot 4 \cdot 5 = 120$$

**Always remember:** $0! = 1$ (and $1! = 1$). Why?
- **Combinatorially:** there is exactly `1` way to arrange $0$ items (do nothing).
- **Algebraically:** since $n! = n \cdot (n - 1)!$, plugging in $n = 1$ gives $1! = 1 \cdot 0!$, so $0! = 1! / 1 = 1$. It also keeps formulas like $\binom{n}{0} = \frac{n!}{0!n!} = 1$ consistent.

```text
Value
  ^    | n! (explodes past 2^n; 21! overflows 64-bit int)
  |    |   /  2^n
  |    |  /
  |   /  /   . - '  n^2
  |  / / . '
  | // .'
  +------------------------> n
```

```python
def factorial(n):
    if n == 0:
        return 1                      # base case: 0! = 1
    result = 1
    for i in range(1, n + 1):         # multiply 1 * 2 * ... * n
        result *= i
    return result

def factorial_rec(n):                  # recursive version: n! = n * (n-1)!
    return 1 if n <= 1 else n * factorial_rec(n - 1)

print(factorial(5), factorial(10), factorial(0))   # 120 3628800 1
print(factorial_rec(5))                            # 120
```

**Complexity:** $O(n)$ time; $O(1)$ space iteratively, $O(n)$ stack recursively.

> **Growth warning:** factorials explode. $20! \approx 2.4 \times 10^{18}$ barely fits in a signed 64-bit integer, and $21!$ does not. In C++/Java you must use modular arithmetic or big integers; Python's integers grow as needed.

### 9.2 Combinations: $\binom{n}{r}$ (read "n choose r")

$\binom{n}{r}$ ($= {}^nC_r$) is the number of ways to **choose $r$ items out of $n$**, where **order does not matter**.

**Example:** four items (blue, red, yellow, green); choose any two. The $6$ possibilities are:

```text
blue-red      blue-yellow      blue-green
red-yellow    red-green        yellow-green
```

so $\binom{4}{2} = 6$.

$$\binom{n}{r} = \frac{n!}{r!\,(n-r)!}$$

**Check:** $\binom{5}{2} = \frac{5!}{2!\,3!} = \frac{120}{2 \cdot 6} = 10$; $\binom{4}{2} = \frac{24}{2 \cdot 2} = 6$.

**Edge cases (the base cases):**

- $\binom{n}{0} = \binom{n}{n} = 1$ (one way to choose nothing / everything)
- $\binom{n}{r} = 0$ if $r > n$ (you cannot choose more items than exist)
- Symmetry: $\binom{n}{r} = \binom{n}{n-r}$

```python
def ncr_factorial(n, r):
    if r < 0 or r > n:
        return 0
    if r == 0 or r == n:
        return 1
    return factorial(n) // (factorial(r) * factorial(n - r))

print(ncr_factorial(5, 2))     # 10
print(ncr_factorial(4, 2))     # 6
print(ncr_factorial(10, 12))   # 0
```

This is simple but computes huge factorials. The next two methods avoid that.

### 9.3 Pascal's rule (the recursive formula)

$$\binom{n}{r} = \binom{n-1}{r-1} + \binom{n-1}{r}$$

**Combinatorial reason:** single out one particular item. Every choice of $r$ items either **includes** it (then choose the other $r-1$ from the remaining $n-1$) or **excludes** it (choose all $r$ from the remaining $n-1$).

**Algebraic proof:**

$$\binom{n-1}{r-1} + \binom{n-1}{r} = \frac{(n-1)!}{(r-1)!\,(n-r)!} + \frac{(n-1)!}{r!\,(n-1-r)!}$$

Bring both to the common denominator $r!\,(n-r)!$ (multiply the first by $\frac{r}{r}$, the second by $\frac{n-r}{n-r}$):

$$= \frac{(n-1)!\,\big[r + (n-r)\big]}{r!\,(n-r)!} = \frac{(n-1)!\cdot n}{r!\,(n-r)!} = \frac{n!}{r!\,(n-r)!} = \binom{n}{r}$$

**Pascal's triangle** (each entry is the sum of the two above it; row $n$, position $r$ holds $\binom{n}{r}$):

```text
n=0:               1
n=1:             1   1
n=2:           1   2   1
n=3:         1   3   3   1
n=4:       1   4   6   4   1
n=5:     1   5  10  10   5   1
n=6:   1   6  15  20  15   6   1
```

(Row sums are $2^n$; the $\binom{4}{2} = 6$ from earlier is the middle of row $4$.)

**Code:**

```python
def ncr_rec(n, r):
    if r > n:
        return 0
    if r == 0 or r == n:
        return 1
    return ncr_rec(n - 1, r - 1) + ncr_rec(n - 1, r)

print(ncr_rec(5, 2))    # 10
```

> **Warning:** this plain recursion recomputes the same subproblems repeatedly and takes **exponential** time (like naive Fibonacci). Cache the results:

```python
from functools import lru_cache

@lru_cache(maxsize=None)
def ncr_memo(n, r):
    if r > n:
        return 0
    if r == 0 or r == n:
        return 1
    return ncr_memo(n - 1, r - 1) + ncr_memo(n - 1, r)

print(ncr_memo(50, 25))    # 126410606437752     (O(n*r) time with memoisation)
```

### 9.4 The multiplicative method: $O(r)$

Use symmetry to make $r$ small, then build the answer one factor at a time. After step $i$ the running value is exactly $\binom{n-r+i}{i}$, so the division is **always exact**.

$$\binom{n}{r} = \prod_{i=1}^{r} \frac{n - r + i}{i}$$

```python
def ncr(n, r):
    if r < 0 or r > n:
        return 0
    r = min(r, n - r)                     # use symmetry: C(n, r) = C(n, n-r) to do fewer steps
    result = 1
    for i in range(1, r + 1):
        result = result * (n - r + i) // i
    return result

print(ncr(10, 3), ncr(52, 5), ncr(50, 25))
```

**Output & dry run for `ncr(10, 3)`:**
```text
120 2598960 126410606437752
```
Step-by-step for `n = 10, r = 3` (`n - r = 7`):
- `i = 1`: `result = 1 * (7 + 1) // 1 = 8` (which is $\binom{8}{1}$)
- `i = 2`: `result = 8 * (7 + 2) // 2 = 72 // 2 = 36` (which is $\binom{9}{2}$)
- `i = 3`: `result = 36 * (7 + 3) // 3 = 360 // 3 = 120` (which is $\binom{10}{3}$)

Notice that multiplying before dividing guarantees exact integer division at every step because the product of $i$ consecutive integers is always divisible by $i!$ (and here the intermediate value equals $\binom{n-r+i}{i}$).

**Complexity:** $O(r)$ time, $O(1)$ space, and the intermediate numbers stay small.

### 9.5 Permutations: $^nP_r$

Order **does** matter: the number of ways to arrange $r$ items chosen from $n$.

$${}^nP_r = \frac{n!}{(n-r)!} = n(n-1)...(n-r+1), \qquad {}^nC_r = \frac{{}^nP_r}{r!}$$

*Reason:* every unordered choice of $r$ items can be arranged in $r!$ orders.

```python
def npr(n, r):
    result = 1
    for i in range(n, n - r, -1):
        result *= i
    return result

print(npr(5, 2))              # 20      (5 * 4)
print(npr(5, 2) // 2)         # 10 = C(5, 2)
```

### 9.6 nCr with a modulus (links back to §5 and §6)

When the answer is required modulo a prime $p$, you cannot divide directly. Use the **modular inverse** from Fermat's theorem: $x^{-1} \equiv x^{p-2}$.

```python
MOD = 10**9 + 7

def build_factorials(n, mod=MOD):
    fact = [1] * (n + 1)
    for i in range(1, n + 1):
        fact[i] = fact[i - 1] * i % mod
    return fact

fact = build_factorials(1000)

def ncr_mod(n, r, mod=MOD):
    if r < 0 or r > n:
        return 0
    num = fact[n]
    den = fact[r] * fact[n - r] % mod
    return num * pow(den, mod - 2, mod) % mod      # den^(p-2) = inverse of den

print(ncr_mod(10, 3))                              # 120
print(ncr_mod(1000, 500) == ncr(1000, 500) % MOD)  # True
```

### 9.7 Complexity summary

| Task | Method | Time | Space |
|---|---|---|---|
| $n!$ | loop | $O(n)$ | $O(1)$ |
| $\binom{n}{r}$ | factorial formula | $O(n)$ | $O(1)$ (big numbers) |
| $\binom{n}{r}$ | Pascal recursion (no cache) | exponential | $O(n)$ stack |
| $\binom{n}{r}$ | Pascal + memo | $O(n\cdot r)$ | $O(n\cdot r)$ |
| $\binom{n}{r}$ | multiplicative | $O(r)$ | $O(1)$ |
| $\binom{n}{r} \bmod p$ | factorials + Fermat inverse | $O(\log p)$ per query after $O(n)$ setup | $O(n)$ |

---

## 10. Problem solving: observation-based problems

Most "maths" problems in interviews and contests do not need a new algorithm. They need **one observation** that turns the problem into a few lines of code. A good routine:

1. **Try small cases by hand** (or write a brute force) and look for a pattern.
2. **Use parity** (even/odd), divisibility, or the GCD/LCM structure.
3. Find a **construction** (an answer that always works) and prove it, or prove that no answer exists.
4. Code the clean solution, and **check it against the brute force** on small inputs.

In every problem below the code includes a brute-force checker, so you can see the observation is correct.

### Problem 1: Sum of two primes equal to a given prime ([Codeforces B. Primes](https://codeforces.com/problemset/gymProblem/102267/B))

> Given a **prime** $n$, find two primes whose sum is $n$, or report $-1$ if impossible.

**Observation (parity).** Every prime except $2$ is odd. An odd number split into two positive parts always has one **odd** and one **even** part. For both parts to be prime, the even part must be the only even prime, $2$. So the answer must be $2 + (n - 2)$, and it works **only if $n - 2$ is prime**.

- $n = 2$: would need $2 = 1 + 1$, and $1$ is not prime → $-1$.
- $n = 13$: $13 - 2 = 11$ is prime → $(2, 11)$.
- $n = 11$: $11 - 2 = 9$ is not prime → $-1$.

```python
def is_prime(n):
    if n <= 1:
        return False
    c = 2
    while c * c <= n:
        if n % c == 0:
            return False
        c += 1
    return True

def two_primes_sum(n):
    return (2, n - 2) if n > 2 and is_prime(n - 2) else None

def brute(n):
    return any(is_prime(a) and is_prime(n - a) for a in range(1, n))

for n in range(2, 300):
    if is_prime(n):
        assert (two_primes_sum(n) is not None) == brute(n)

print(two_primes_sum(13), two_primes_sum(11), two_primes_sum(2))   # (2, 11) None None
```

### Problem 2: Prefix sums that are prime ([Codeforces A. Prefix Sum Primes](https://codeforces.com/problemset/problem/1149/A))

> You have some tiles, each marked $1$ or $2$. Arrange them in a sequence to maximise how many **prefix sums** are prime. (Prefix sum $i$ = sum of the first $i$ tiles.)

**Reading the problem.** For the array `[1, 1, 2]` the prefix sums are $1, 2, 4$. We want as many primes as possible among them.

**Observation.** Primes are mostly **odd numbers** ($2$ is the only even prime). So we want the prefix sums to hit odd numbers as often as possible, and it must start with the right first values:

1. The first prime is $2$, so if there is a tile $2$, **put it first** (prefix $2$).
2. Then the next prime is $3$, so put a $1$ next (prefix $3$).
3. Now every following tile of value $2$ moves the sum $3, 5, 7, 9, 11, ...$ — all **odd**, the best chance to be prime. So place **all remaining $2$s**.
4. Finally place all the remaining $1$s (sums keep alternating odd/even, but we have already used the best arrangement).

If there is no $2$ (or no $1$) just output whatever exists.

```text
tiles: 1 1 1 1 1 1 1  and  2 2      (seven 1s, two 2s)
order: 2 1 2 1 1 1 1 1 1
prefix: 2 3 5 6 7 8 9 10 11    primes: 2, 3, 5, 7, 11  -> 5 primes
```

```python
from itertools import permutations

def best_arrangement(c1, c2):
    arr = []
    if c2 > 0:
        arr.append(2); c2 -= 1
    if c1 > 0:
        arr.append(1); c1 -= 1
    arr += [2] * c2
    arr += [1] * c1
    return arr

def prime_prefixes(arr):
    total, count = 0, 0
    for x in arr:
        total += x
        if is_prime(total):
            count += 1
    return count

print(best_arrangement(7, 2), prime_prefixes(best_arrangement(7, 2)))
# [2, 1, 2, 1, 1, 1, 1, 1, 1] 5

# verify against all permutations for small inputs
for c1 in range(0, 6):
    for c2 in range(0, 4):
        tiles = [1] * c1 + [2] * c2
        best = max((prime_prefixes(p) for p in set(permutations(tiles))), default=0)
        assert prime_prefixes(best_arrangement(c1, c2)) == best
print("Problem 2 verified")
```

### Problem 3: A prime to add so the sum is not prime ([Codeforces A. Factorise N+M](https://codeforces.com/problemset/problem/1740/A))

> Given a prime $p$, find a prime $q$ such that $p + q$ is **not** prime. (Several answers may exist; print any.)

**Observation.** Always choose $q = 7$.

- If $p$ is **odd**, then $p + 7$ is odd + odd = **even** and larger than $2$, so it is composite.
- If $p = 2$, then $2 + 7 = 9 = 3 \times 3$ is composite.

(Any prime $q \ne 2$ works for odd $p$; $q = 7$ is the one that also handles $p = 2$. No sieve is needed: this is a pure observation problem.)

```python
for p in range(2, 500):
    if is_prime(p):
        assert is_prime(7) and not is_prime(p + 7)
print("p + 7 is never prime for prime p")
```

### Problem 4: Prime deletion ([Codeforces A. Prime Deletion](https://codeforces.com/problemset/problem/1861/A))

> You get a string containing each digit $1$ to $9$ exactly once. Delete digits (keeping the order of the rest) to leave a number with **at least two digits** that is **prime**.

**Observation.** Both $13$ and $31$ are prime, and the string contains both digits $1$ and $3$. Keep only those two: if $1$ appears **before** $3$ the remaining number is $13$; otherwise it is $31$.

```python
import random

def prime_deletion(s):
    return "13" if s.index("1") < s.index("3") else "31"

def is_subsequence(small, big):
    it = iter(big)
    return all(ch in it for ch in small)

for _ in range(500):
    digits = list("123456789")
    random.shuffle(digits)
    s = "".join(digits)
    ans = prime_deletion(s)
    assert is_subsequence(ans, s) and is_prime(int(ans))
print(prime_deletion("123456789"), prime_deletion("931245678"))   # 13 31
```

### Problem 5: Prime subtraction ([Codeforces A. Prime Subtraction](https://codeforces.com/problemset/problem/1238/A))

> Given $x > y$, you may choose **one** prime $p$ and subtract it from $x$ as many times as you like. Can you make $x$ equal to $y$?

**Observation.** Let $d = x - y$. We need $p \mid d$ for some prime $p$ (subtract $p$ exactly $d/p$ times).

- If $d \ge 2$, then $d$ is either prime itself (take $p = d$) or has a prime factor (every integer $\ge 2$ does). **Always possible.**
- If $d = 1$, no prime divides $1$. **Impossible.**

So the answer is YES unless $x - y = 1$. Because the numbers can be as large as $10^{18}$, a sieve or factorisation would be hopeless; the observation makes it $O(1)$.

```python
def can_equalise(x, y):
    return x - y != 1

def brute(x, y):
    d = x - y
    return any(is_prime(p) and d % p == 0 for p in range(2, d + 1))

for x in range(2, 60):
    for y in range(1, x):
        assert can_equalise(x, y) == brute(x, y)
print(can_equalise(100, 98), can_equalise(100, 99))   # True False
```

### Problem 6: LCM in a range ([Codeforces A. LCM Problem](https://codeforces.com/problemset/problem/1389/A))

> Given $l \le r$, find $x < y$ with $l \le x < y \le r$ and $l \le \operatorname{lcm}(x, y) \le r$, or report $-1$.

**Observation.** The smallest possible pair that has a small LCM is $(l, 2l)$: here $\operatorname{lcm}(l, 2l) = 2l$ (one number is a multiple of the other). It works iff $2l \le r$.

**Why no answer exists when $2l > r$:** take any valid pair $x < y$. If $x \mid y$ then $y \ge 2x \ge 2l$, so $2l \le y \le r$. Otherwise $\operatorname{lcm}(x, y)$ is a multiple of $y$ different from $y$, hence at least $2y > 2x \ge 2l$, and it must be $\le r$. Either way $2l \le r$.

```python
from math import gcd

def lcm_range(l, r):
    return (l, 2 * l) if 2 * l <= r else None

def brute(l, r):
    for x in range(l, r + 1):
        for y in range(x + 1, r + 1):
            if l <= x * y // gcd(x, y) <= r:
                return True
    return False

for l in range(1, 25):
    for r in range(l, 60):
        assert (lcm_range(l, r) is not None) == brute(l, r)
print(lcm_range(1, 1337), lcm_range(13, 69), lcm_range(2, 4), lcm_range(88, 89))
# (1, 2) (13, 26) (2, 4) None
```

### Problem 7: GCD equal to LCM ([Codeforces A. GCD vs LCM](https://codeforces.com/problemset/problem/1665/A))

> Given $n \ge 4$, find positive integers $a, b, c, d$ with $a + b + c + d = n$ and $\gcd(a, b) = \operatorname{lcm}(c, d)$.

**Observation.** Make both sides $1$. If $c = d = 1$ then $\operatorname{lcm}(c, d) = 1$. If $b = 1$ then $\gcd(a, 1) = 1$ for any $a$. Then $a = n - 3$.

**Answer:** $(a, b, c, d) = (n - 3,\ 1,\ 1,\ 1)$, which sums to $n$ and satisfies $\gcd(n - 3, 1) = 1 = \operatorname{lcm}(1, 1)$.

```python
def lcm(a, b):
    return a // gcd(a, b) * b

for n in range(4, 200):
    a, b, c, d = n - 3, 1, 1, 1
    assert a + b + c + d == n and gcd(a, b) == lcm(c, d)
print("(n-3, 1, 1, 1) works; e.g. n = 7 ->", (4, 1, 1, 1))
```

### Problem 8: Pairs with small $\operatorname{lcm}/\gcd$ ([Codeforces A. Madoka and Strange Thoughts](https://codeforces.com/problemset/problem/1717/A))

> Count ordered pairs $(a, b)$ with $1 \le a, b \le n$ and $\frac{\operatorname{lcm}(a, b)}{\gcd(a, b)} \le 3$.

**Use the derivation from §8.2.** With $d = \gcd(a, b)$, $a = fd$, $b = gd$, $\gcd(f, g) = 1$, and $\operatorname{lcm} = fgd$:

$$\frac{\operatorname{lcm}(a, b)}{\gcd(a, b)} = \frac{fgd}{d} = f \cdot g$$

We need $f \cdot g \le 3$ with $f, g$ coprime positive integers, so $f \cdot g \in \{1, 2, 3\}$:

| $(f, g)$ | meaning | pairs $(a, b)$ |
|---|---|---|
| $(1, 1)$ | $a = b$ | $n$ pairs |
| $(1, 2)$ and $(2, 1)$ | one is exactly **double** the other | $\lfloor n/2 \rfloor$ each → $2\lfloor n/2 \rfloor$ |
| $(1, 3)$ and $(3, 1)$ | one is exactly **triple** the other | $\lfloor n/3 \rfloor$ each → $2\lfloor n/3 \rfloor$ |

$$\text{answer} = n + 2\left\lfloor \frac{n}{2} \right\rfloor + 2\left\lfloor \frac{n}{3} \right\rfloor$$

(For double: choose the smaller number $a \in [1, \lfloor n/2 \rfloor]$ and $b = 2a$; the reverse order gives the other $\lfloor n/2 \rfloor$.)

```python
def count_pairs(n):
    return n + 2 * (n // 2) + 2 * (n // 3)

def brute(n):
    return sum(1 for a in range(1, n + 1) for b in range(1, n + 1)
               if lcm(a, b) // gcd(a, b) <= 3)

for n in range(1, 80):
    assert count_pairs(n) == brute(n)
print(count_pairs(1), count_pairs(2), count_pairs(3), count_pairs(10))   # 1 4 7 26
```

### Problem 9: Counting passwords (nCr) ([Codeforces A. Password](https://codeforces.com/problemset/problem/1743/A))

> A 4-digit password (digits $0$–$9$) uses **exactly two distinct digits, each appearing twice** (e.g. `3377`, `7373`). You remember that $a$ specific digits were **not** used. How many passwords are possible?

**Counting in two independent steps (multiply the counts):**

1. **Choose which two digits are used.** $10 - a$ digits are allowed, pick $2$: $\binom{10 - a}{2}$.
2. **Arrange them.** Of the $4$ positions, pick $2$ for the first digit; the other two positions automatically get the second digit: $\binom{4}{2} = 6$.

$$\text{answer} = \binom{10 - a}{2} \times 6.$$

*Example:* if $8$ digits were not used, only $2$ remain (say $3$ and $7$): $\binom{2}{2} \times 6 = 6$, namely `3377, 3737, 3773, 7337, 7373, 7733`.

```python
from math import comb
from itertools import product

def password_count(a):
    return comb(10 - a, 2) * 6

def brute(forbidden):
    allowed = set("0123456789") - set(forbidden)
    count = 0
    for tup in product("0123456789", repeat=4):
        s = "".join(tup)
        if set(s) <= allowed and len(set(s)) == 2 and all(s.count(c) == 2 for c in set(s)):
            count += 1
    return count

print(password_count(8), brute("01245689"))          # 6 6   (allowed digits: 3 and 7)
print(password_count(6), brute("012345"))            # 36 36
print(password_count(0), brute(""))                  # 270 270
```

### Problem 10: Largest $k \le n$ with $k \bmod x = y$ ([Codeforces A. Required Remainder](https://codeforces.com/problemset/problem/1374/A))

> Given $x, y, n$ (with $0 \le y < x$), find the maximum $k$ with $0 \le k \le n$ and $k \bmod x = y$.

**Observation.** Numbers with remainder $y$ look like $y,\ y + x,\ y + 2x, ...$ — a multiple of $x$ plus $y$. Take the **largest multiple of $x$ not exceeding $n$**, which is $n - (n \bmod x)$, and add $y$:

$$k = n - (n \bmod x) + y.$$

If this overshoots ($k > n$), step back one multiple: $k = k - x$.

*Example:* $x = 7,\ y = 5,\ n = 100$. Largest multiple of $7$ up to $100$ is $98$. $98 + 5 = 103 > 100$, so $k = 103 - 7 = 96$, and indeed $96 \bmod 7 = 5$.

```python
def max_k(x, y, n):
    k = n - n % x + y
    if k > n:
        k -= x
    return k

def brute(x, y, n):
    return max(k for k in range(n + 1) if k % x == y)

for x in range(2, 15):
    for y in range(x):
        for n in range(y, 80):          # n >= y so that an answer exists
            assert max_k(x, y, n) == brute(x, y, n)
print(max_k(7, 5, 100))                 # 96
```

### Problem 11: $m \bmod 2^n$ with huge $n$ ([Codeforces A. Modular Exponentiation](https://codeforces.com/problemset/problem/913/A))

> Given $n$ and $m$ (with $n$ up to $10^{8}$ and $m \le 10^{8}$), compute $m \bmod 2^{n}$.

**Read the problem carefully!** It asks for $m \bmod 2^n$, **not** $2^n \bmod m$. (It is easy to solve the reverse problem by mistake.)

**Observation.** $2^n$ is astronomically large for big $n$, so do **not** build it. But if $2^n > m$, then $m \bmod 2^n = m$ (a number smaller than the divisor is its own remainder). Since $m \le 10^{8} < 2^{27}$, any $n \ge 27$ gives $2^n > m$.

```python
def m_mod_2n(n, m):
    if n >= 27:                  # 2^27 = 134,217,728 > 10^8 >= m
        return m
    return m % (1 << n)          # 2^n for small n is cheap

print(m_mod_2n(4, 42), m_mod_2n(1, 58), m_mod_2n(98765432, 23456789))
# 10 0 23456789
assert all(m_mod_2n(n, m) == m % 2**n for n in range(1, 40) for m in [1, 99, 10**8])
```

### Summary of the observation toolbox

| Technique | Where it appeared |
|---|---|
| Parity (only $2$ is an even prime) | Problems 1, 2, 3 |
| Greedy construction / "best order" | Problem 2 |
| Small fixed constructions ($1, 1, 1$; $l, 2l$; $13$ / $31$) | Problems 4, 6, 7 |
| Divisibility reasoning ($p \mid d$) | Problem 5 |
| $a = fd$, $b = gd$ with coprime $f, g$ | Problems 6, 8 |
| Multiply independent counts, use nCr | Problem 9 |
| Largest multiple + offset, then correct | Problem 10 |
| Shortcut when the answer saturates | Problem 11 |

---

## 11. Complexity summary

| Task | Naive | Optimised | Space | Key idea |
|---|---|---|---|---|
| Is $n$ prime? | $O(n)$ | $O(\sqrt{n})$ | $O(1)$ | divisors come in pairs |
| Factors of $n$ | $O(n)$ | $O(\sqrt{n})$ | $O(1)$ / $O(\sqrt{n})$ sorted | pairs $(i, n/i)$ |
| All primes $\le N$ | $O(N\sqrt{N})$ | $O(N\log\log N)$ | $O(N)$ | Sieve of Eratosthenes |
| $\lfloor\sqrt{n}\rfloor$ | $O(\sqrt{n})$ | $O(\log n)$ | $O(1)$ | binary search on the answer |
| $\sqrt{n}$ to precision | – | $O(\log n)$ | $O(1)$ | digit by digit, or Newton |
| $a^b$ | $O(b)$ | $O(\log b)$ | $O(1)$ / $O(\log b)$ | halve the exponent |
| $a^b \bmod m$ | $O(b)$ | $O(\log b)$ | $O(1)$ | mod after each multiply |
| $\gcd(a,b)$ | $O(\min(a,b))$ | $O(\log\min(a,b))$ | $O(1)$ / $O(\log)$ | Euclid: $\gcd(a,b)=\gcd(b,\ a \bmod b)$ |
| $\operatorname{lcm}(a,b)$ | – | $O(\log\min(a,b))$ | $O(1)$ | $\frac{a}{\gcd(a,b)}\cdot b$ |
| $n!$ | – | $O(n)$ | $O(1)$ | product |
| $\binom{n}{r}$ | factorials / recursion | $O(r)$ | $O(1)$ | multiplicative formula |

---

## 12. Cheat sheet

**Prime check ($O(\sqrt n)$)**

```python
def is_prime(n):
    if n <= 1: return False
    c = 2
    while c * c <= n:
        if n % c == 0: return False
        c += 1
    return True
```

**Sieve ($O(N \log\log N)$)**

```python
def sieve(n):
    comp = [False] * (n + 1)
    p = 2
    while p * p <= n:
        if not comp[p]:
            for j in range(p * p, n + 1, p): comp[j] = True
        p += 1
    return [i for i in range(2, n + 1) if not comp[i]]
```

**Fast power mod ($O(\log b)$)**

```python
def power_mod(a, b, m):
    r, a = 1, a % m
    while b:
        if b & 1: r = r * a % m
        a = a * a % m
        b >>= 1
    return r
```

**GCD, LCM**

```python
def gcd(a, b): return a if b == 0 else gcd(b, a % b)
def lcm(a, b): return a // gcd(a, b) * b
```

**Formulas**

| Fact | Formula |
|---|---|
| Divisor pairs | check only $i \le \sqrt{n}$; record $i$ and $n/i$ |
| Sieve start / stop | cross out from $p^2$; outer loop while $p^2 \le N$ |
| Newton's update | $x \leftarrow \frac{1}{2}\left(x + \frac{n}{x}\right)$ |
| Mod add / sub / mul | $(a \pm b)\bmod m$, $(ab)\bmod m$ via reduced values; add $m$ for subtraction |
| Modular inverse | $b^{-1} \equiv b^{p-2} \pmod p$ ($p$ prime) or extended Euclid |
| Bézout | $\gcd(a,b)$ is the smallest positive $ax+by$ |
| GCD–LCM | $\gcd(a,b)\cdot\operatorname{lcm}(a,b) = ab$ |
| Choose | $\binom{n}{r} = \frac{n!}{r!(n-r)!} = \binom{n-1}{r-1} + \binom{n-1}{r}$ |
| Constants | $0! = 1$, $\binom{n}{0} = \binom{n}{n} = 1$, $2$ is the only even prime, $1$ is not prime |

**Python built-ins** (know them, but be able to write the algorithm):

| Task | Built-in |
|---|---|
| $\lfloor\sqrt n\rfloor$ | `math.isqrt(n)` |
| Modular power | `pow(a, b, m)` |
| Modular inverse | `pow(b, -1, m)` (3.8+) |
| GCD / LCM | `math.gcd(a, b)`, `math.lcm(a, b)` (3.9+) |
| Factorial | `math.factorial(n)` |
| nCr / nPr | `math.comb(n, r)`, `math.perm(n, r)` |

---

## 13. Practice problems with solutions

**Q1.** Is $97$ prime? Which divisors do you need to test?  
**A:** $\sqrt{97} \approx 9.8$, so test $2, 3, ..., 9$ (since $9^2 = 81 \le 97$ but $10^2 = 100 > 97$). None divides $97$ → **prime**.

**Q2.** How many divisors does $36$ have? Why is the count odd?  
**A:** $1, 2, 3, 4, 6, 9, 12, 18, 36$ → **9**. Looping $i \le 6$ finds the pairs $(1,36), (2,18), (3,12), (4,9)$ and the single self-paired $6$: $4 \times 2 + 1 = 9$. Perfect squares have an odd number of divisors.

**Q3.** List the primes up to $50$. Which values of $p$ does the sieve's outer loop actually process?  
**A:** $2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47$ (**15 primes**). The outer loop needs only $p \le \sqrt{50} \approx 7.07$, i.e. primes $2, 3, 5, 7$, crossing out from $4,\ 9,\ 25,\ 49$ respectively.

**Q4.** Compare the work for listing primes up to $10^{6}$ using `is_prime` on every number versus the sieve.  
**A:** Brute force $\approx N\sqrt{N} = 10^{6} \times 10^{3} = 10^{9}$ steps. The sieve does $\approx N\log\log N \approx 4 \times 10^{6}$ operations, roughly $200$ times fewer.

**Q5.** Find $\lfloor\sqrt{50}\rfloor$ with binary search on $[0, 50]$.  
**A:** Track `(start, end, mid)` and `ans`:
- `(0, 50)`: `mid = 25`, $25^2 = 625 > 50$ → `end = 24`
- `(0, 24)`: `mid = 12`, $12^2 = 144 > 50$ → `end = 11`
- `(0, 11)`: `mid = 5`, $5^2 = 25 \le 50$ → `ans = 5`, `start = 6`
- `(6, 11)`: `mid = 8`, $8^2 = 64 > 50$ → `end = 7`
- `(6, 7)`: `mid = 6`, $6^2 = 36 \le 50$ → `ans = 6`, `start = 7`
- `(7, 7)`: `mid = 7`, $7^2 = 49 \le 50$ → `ans = 7`, `start = 8` → loop ends (`start > end`).  
Answer: **7**.

**Q6.** Run Newton's method for $\sqrt{2}$ starting at $x = 2$.  
**A:** Apply $x_{k+1} = \frac{1}{2}\left(x_k + \frac{2}{x_k}\right)$:
- $x_0 = 2$
- $x_1 = \frac{1}{2}(2 + 2/2) = 1.5$
- $x_2 = \frac{1}{2}(1.5 + 2/1.5) = \frac{17}{12} \approx 1.41667$
- $x_3 = \frac{1}{2}(1.41667 + 2/1.41667) \approx 1.41422$
- $x_4 \approx 1.41421356$ (correct digits roughly double each step).

**Q7.** Compute $(123456789 \times 987654321) \bmod 1000$ without the full product.  
**A:** Reduce each factor mod $1000$ first: $(789 \times 321) \bmod 1000 = 253269 \bmod 1000 = \mathbf{269}$.

**Q8.** What is $7^{222} \bmod 10$?  
**A:** Powers of $7$ mod $10$ cycle: $7, 9, 3, 1, 7, ...$ with period $4$ ($7^4 = 2401 \equiv 1 \pmod{10}$). Since $222 = 4 \times 55 + 2$, $7^{222} \equiv 7^2 = 49 \equiv \mathbf{9} \pmod{10}$. (Binary exponentiation gives the same result: `pow(7, 222, 10) == 9`.)

**Q9.** Find $3^{-1} \bmod 11$. Does $4^{-1} \bmod 8$ exist?  
**A:** $3 \times 4 = 12 \equiv 1 \pmod{11}$, so the inverse is **4**. For $4$ and $8$, $\gcd(4, 8) = 4 \ne 1$ → **no inverse**.

**Q10.** Compute $\gcd(1071, 462)$ with Euclid.  
**A:** Using $\gcd(a, b) = \gcd(b, a \bmod b)$:
- $\gcd(1071, 462) = \gcd(462, 1071 \bmod 462) = \gcd(462, 147)$ ($1071 = 2 \cdot 462 + 147$)
- $= \gcd(147, 462 \bmod 147) = \gcd(147, 21)$ ($462 = 3 \cdot 147 + 21$)
- $= \gcd(21, 147 \bmod 21) = \gcd(21, 0) = \mathbf{21}$.

**Q11.** Compute $\operatorname{lcm}(12, 18, 30)$.  
**A:** $\operatorname{lcm}(12, 18) = \frac{12 \cdot 18}{\gcd(12, 18)} = \frac{216}{6} = 36$; $\operatorname{lcm}(36, 30) = \frac{36 \cdot 30}{\gcd(36, 30)} = \frac{36 \cdot 30}{6} = \mathbf{180}$.

**Q12.** With jugs of $6$ and $10$ litres, can you measure $7$ litres? With $4$ and $9$ litres, can you measure $6$ litres?  
**A:** $\gcd(6, 10) = 2 \nmid 7$ → **no**. $\gcd(4, 9) = 1$ divides everything → **yes** ($6 \le 9$ also fits a jug).

**Q13.** In how many ways can a team of $3$ be chosen from $8$ people? In how many ways can $3$ of them be arranged in a line?  
**A:** $\binom{8}{3} = \frac{8\cdot7\cdot6}{3!} = \mathbf{56}$. Arrangements: ${}^8P_3 = 8 \cdot 7 \cdot 6 = \mathbf{336}$ $(= 56 \times 3!)$.

**Q14.** In Problem 8, how many ordered pairs satisfy the condition for $n = 10$?  
**A:** $10 + 2\cdot5 + 2\cdot3 = \mathbf{26}$.

**Q15.** Largest $k \le 100$ with $k \bmod 7 = 5$.  
**A:** $100 - (100 \bmod 7) + 5 = 98 + 5 = 103 > 100$, so subtract $7$: **96**.

**Q16.** How many multiplications does binary exponentiation use for $2^{1000}$?  
**A:** $1000 = 1111101000_2 = 512 + 256 + 128 + 64 + 32 + 8$ has $10$ bits ($6$ of them `1`). Iterative binary exponentiation does $10$ squarings (one per bit) plus $6$ multiplications into `result` = **16 multiplications** (or $15$ if skipping the last squaring/initial `1 * a`), compared to $999$ for the naive loop.

**Q17.** Prove $\gcd(a, b) \cdot \operatorname{lcm}(a, b) = ab$ (short version).  
**A:** Let $d = \gcd(a,b)$, $a = fd$, $b = gd$ with $\gcd(f,g) = 1$. Then $\operatorname{lcm} = fgd$ and $d \cdot fgd = (fd)(gd) = ab$.

**Q18.** Why does a prime check need only test up to $\sqrt{n}$, and why does the sieve only start crossing out at $p^2$?  
**A:** Divisors come in pairs $(d, n/d)$ and the smaller of the two is $\le \sqrt{n}$. In the sieve, multiples $p \cdot k$ with $k < p$ were already crossed out by a smaller prime factor of $k$, so the first new multiple is $p \cdot p$.

**Q19.** (Coding) Write `count_primes(n)` returning how many primes are $\le n$ in $O(n\log\log n)$.  
**A:**

```python
def count_primes(n):
    if n < 2:
        return 0
    comp = [False] * (n + 1)
    p = 2
    while p * p <= n:
        if not comp[p]:
            for j in range(p * p, n + 1, p):
                comp[j] = True
        p += 1
    return sum(1 for i in range(2, n + 1) if not comp[i])

print(count_primes(10), count_primes(100), count_primes(10**6))   # 4 25 78498
```

**Q20.** (Coding) Given a list of numbers, return the GCD and the LCM of the whole list.  
**A:**

```python
from functools import reduce
from math import gcd

def gcd_lcm_list(nums):
    g = reduce(gcd, nums)
    l = reduce(lambda a, b: a // gcd(a, b) * b, nums)
    return g, l

print(gcd_lcm_list([12, 18, 30]))    # (6, 180)
```

---

## 14. Coding exercises (LeetCode, GFG & Codeforces)

Click [*Show problem tags*](https://leetcode.com/tag/math/) on LeetCode to filter more problems by the topics covered above. Below are all the practice problems with concise, complete solutions.

### 14.1 Codeforces (solved in Section 10)

| # | Problem | Core idea | Section |
|---|---|---|---|
| 1 | [B. Primes](https://codeforces.com/problemset/gymProblem/102267/B) | Parity: only $2 + (n-2)$ can work | [Problem 1](#problem-1-sum-of-two-primes-equal-to-a-given-prime-codeforces-b-primes) |
| 2 | [A. Prefix Sum Primes](https://codeforces.com/problemset/problem/1149/A) | Place one `2`, one `1`, remaining `2`s, remaining `1`s | [Problem 2](#problem-2-prefix-sums-that-are-prime-codeforces-a-prefix-sum-primes) |
| 3 | [A. Factorise N+M](https://codeforces.com/problemset/problem/1740/A) | Pick $q = 7$ ($p + 7$ is even $> 2$ or $9$) | [Problem 3](#problem-3-a-prime-to-add-so-the-sum-is-not-prime-codeforces-a-factorise-nm) |
| 4 | [A. Prime Deletion](https://codeforces.com/problemset/problem/1861/A) | Keep `"13"` or `"31"` based on order | [Problem 4](#problem-4-prime-deletion-codeforces-a-prime-deletion) |
| 5 | [A. Prime Subtraction](https://codeforces.com/problemset/problem/1238/A) | Possible iff $x - y \ne 1$ | [Problem 5](#problem-5-prime-subtraction-codeforces-a-prime-subtraction) |
| 6 | [A. LCM Problem](https://codeforces.com/problemset/problem/1389/A) | Pair $(l, 2l)$ works iff $2l \le r$ | [Problem 6](#problem-6-lcm-in-a-range-codeforces-a-lcm-problem) |
| 7 | [A. GCD vs LCM](https://codeforces.com/problemset/problem/1665/A) | Fixed construction $(n-3, 1, 1, 1)$ | [Problem 7](#problem-7-gcd-equal-to-lcm-codeforces-a-gcd-vs-lcm) |
| 8 | [A. Madoka and Strange Thoughts](https://codeforces.com/problemset/problem/1717/A) | $n + 2\lfloor n/2 \rfloor + 2\lfloor n/3 \rfloor$ | [Section 10, Problem 8](#10-problem-solving-observation-based-problems) |
| 9 | [A. Password](https://codeforces.com/problemset/problem/1743/A) | $\binom{10-a}{2} \times 6$ | [Problem 9](#problem-9-counting-passwords-ncr-codeforces-a-password) |
| 10 | [A. Required Remainder](https://codeforces.com/problemset/problem/1374/A) | Largest multiple $\le n$ plus $y$, step back $x$ if $> n$ | [Section 10, Problem 10](#10-problem-solving-observation-based-problems) |
| 11 | [A. Modular Exponentiation](https://codeforces.com/problemset/problem/913/A) | If $n \ge 27$, $2^n > m$ so answer is $m$ | [Section 10, Problem 11](#10-problem-solving-observation-based-problems) |

---

### 14.2 Easy

#### E1. [Roman to Integer](https://leetcode.com/problems/roman-to-integer/)
**Idea:** Scan left to right; if a numeral is smaller than the next numeral (like `IV` or `CM`), subtract it, otherwise add it. **Complexity:** $O(n)$ time, $O(1)$ space.

```python
def roman_to_int(s: str) -> int:
    val = {'I': 1, 'V': 5, 'X': 10, 'L': 50, 'C': 100, 'D': 500, 'M': 1000}
    total = 0
    for i, ch in enumerate(s):
        # Subtractive pair (e.g. IV, IX, CM): current < next
        if i + 1 < len(s) and val[ch] < val[s[i + 1]]:
            total -= val[ch]
        else:
            total += val[ch]
    return total
```

#### E2. [Happy Number](https://leetcode.com/problems/happy-number/)
**Idea:** Repeatedly sum squares of digits until reaching `1` or entering a cycle; detect cycles in $O(1)$ space using slow/fast pointers. **Complexity:** $O(\log n)$ per step, $O(1)$ space.

```python
def is_happy(n: int) -> bool:
    def next_num(x: int) -> int:
        s = 0
        while x:
            x, d = divmod(x, 10)
            s += d * d
        return s

    slow, fast = n, next_num(n)
    while fast != 1 and slow != fast:
        slow = next_num(slow)
        fast = next_num(next_num(fast))
    return fast == 1
```

#### E3. [Armstrong Numbers](https://practice.geeksforgeeks.org/problems/armstrong-numbers2727/1/?category[]=Mathematical&category[]=Mathematical&page=2&query=category[]Mathematicalpage2category[]Mathematical)
**Idea:** For a 3-digit integer $n$, sum the cubes of its digits and compare with $n$. **Complexity:** $O(\log_{10} n)$ time, $O(1)$ space.

```python
def is_armstrong(n: int) -> bool:
    temp, total = n, 0
    while temp:
        temp, d = divmod(temp, 10)
        total += d ** 3
    return total == n
```

#### E4. [Power of Four](https://leetcode.com/problems/power-of-four/)
**Idea:** Must be positive, a power of $2$ (`(n & (n - 1)) == 0`), and have its single `1`-bit at an even position (equivalently `(n - 1) % 3 == 0` since $4^k - 1 = (4-1)(...)$). **Complexity:** $O(1)$ time, $O(1)$ space.

```python
def is_power_of_four(n: int) -> bool:
    return n > 0 and (n & (n - 1)) == 0 and (n - 1) % 3 == 0
```

#### E5. [Factorial](https://practice.geeksforgeeks.org/problems/factorial5739/1/?category[]=Mathematical&category[]=Mathematical&page=3&query=category[]Mathematicalpage3category[]Mathematical)
**Idea:** Multiply $1 \times 2 \times ... \times N$ iteratively ($0! = 1$). **Complexity:** $O(N)$ time, $O(1)$ space.

```python
def factorial_n(n: int) -> int:
    ans = 1
    for i in range(2, n + 1):
        ans *= i
    return ans
```

#### E6. [Excel Sheet Column Title](https://leetcode.com/problems/excel-sheet-column-title/)
**Idea:** Bijective base-26 (`1 -> A`, ..., `26 -> Z` with no zero digit). Decrement `n` by $1$ before each `% 26` and `// 26`. **Complexity:** $O(\log_{26} n)$ time, $O(\log_{26} n)$ space.

```python
def convert_to_title(column_number: int) -> str:
    chars = []
    while column_number > 0:
        column_number -= 1                 # shift 1..26 to 0..25
        column_number, rem = divmod(column_number, 26)
        chars.append(chr(ord('A') + rem))
    return "".join(reversed(chars))

# Example trace: 28 -> (28-1)=27 -> 27%26=1 ('B'), 27//26=1 -> (1-1)=0 -> 0%26=0 ('A') -> "AB"
print(convert_to_title(1), convert_to_title(28), convert_to_title(701))  # A AB ZY
```

#### E7. [Maximum Product of Three Numbers](https://leetcode.com/problems/maximum-product-of-three-numbers/)
**Idea:** The max product of three numbers is either `(three largest)` or `(two smallest negatives * largest)`. Track the top 3 maxima and bottom 2 minima in one pass. **Complexity:** $O(n)$ time, $O(1)$ space.

```python
def maximum_product(nums: list[int]) -> int:
    max1 = max2 = max3 = float('-inf')
    min1 = min2 = float('inf')
    for x in nums:
        if x > max1:
            max1, max2, max3 = x, max1, max2
        elif x > max2:
            max2, max3 = x, max2
        elif x > max3:
            max3 = x
        if x < min1:
            min1, min2 = x, min1
        elif x < min2:
            min2 = x
    return max(max1 * max2 * max3, min1 * min2 * max1)
```

#### E8. [Climbing Stairs](https://leetcode.com/problems/climbing-stairs/)
**Idea:** Step $i$ is reached from $i-1$ or $i-2$, so ways satisfy Fibonacci: $f(n) = f(n-1) + f(n-2)$ with $f(1) = 1, f(2) = 2$. **Complexity:** $O(n)$ time, $O(1)$ space.

```python
def climb_stairs(n: int) -> int:
    a, b = 1, 1
    for _ in range(n):
        a, b = b, a + b
    return a
```

#### E9. [Self Dividing Numbers](https://leetcode.com/problems/self-dividing-numbers/)
**Idea:** For each number $x$ in `[left, right]`, extract every digit $d$ and ensure $d \ne 0$ and $x \bmod d == 0$. **Complexity:** $O((R - L)\log_{10} R)$ time, $O(1)$ auxiliary space.

```python
def self_dividing_numbers(left: int, right: int) -> list[int]:
    def ok(x: int) -> bool:
        t = x
        while t:
            t, d = divmod(t, 10)
            if d == 0 or x % d != 0:
                return False
        return True

    return [x for x in range(left, right + 1) if ok(x)]
```

#### E10. [Add Binary](https://leetcode.com/problems/add-binary/)
**Idea:** Walk backward from the ends of `a` and `b` keeping a `carry`, recording `total % 2` and updating `carry = total // 2`. **Complexity:** $O(\max(|a|, |b|))$ time and space.

```python
def add_binary(a: str, b: str) -> str:
    i, j, carry = len(a) - 1, len(b) - 1, 0
    out = []
    while i >= 0 or j >= 0 or carry:
        total = carry
        if i >= 0:
            total += ord(a[i]) - ord('0'); i -= 1
        if j >= 0:
            total += ord(b[j]) - ord('0'); j -= 1
        out.append(str(total & 1))
        carry = total >> 1
    return "".join(reversed(out))
```

#### E11. [Power of Two](https://leetcode.com/problems/power-of-two/)
**Idea:** A positive power of $2$ has exactly one `1`-bit, so `n & (n - 1)` clears that single bit to `0`. **Complexity:** $O(1)$ time and space.

```python
def is_power_of_two(n: int) -> bool:
    return n > 0 and (n & (n - 1)) == 0
```

---

### 14.3 Medium

#### M1. [Integer to Roman](https://leetcode.com/problems/integer-to-roman/)
**Idea:** Greedily subtract the largest value from a descending table that includes the subtractive pairs (`900`, `400`, `90`, `40`, `9`, `4`). **Complexity:** $O(1)$ time and space (input $\le 3999$).

```python
def int_to_roman(num: int) -> str:
    table = [
        (1000, "M"), (900, "CM"), (500, "D"), (400, "CD"),
        (100, "C"),  (90, "XC"),  (50, "L"),  (40, "XL"),
        (10, "X"),   (9, "IX"),   (5, "V"),   (4, "IV"), (1, "I"),
    ]
    res = []
    for val, sym in table:
        if num == 0:
            break
        cnt, num = divmod(num, val)
        res.append(sym * cnt)
    return "".join(res)
```

#### M2. [Unique Paths](https://leetcode.com/problems/unique-paths/)
**Idea:** Any path from `(0, 0)` to `(m-1, n-1)` takes $(m-1)$ downs and $(n-1)$ rights in some order, so the count is $\binom{m+n-2}{m-1}$ using the $O(\min(m, n))$ multiplicative `ncr` formula (§9.4). **Complexity:** $O(\min(m, n))$ time, $O(1)$ space.

```python
def unique_paths(m: int, n: int) -> int:
    total, r = m + n - 2, min(m - 1, n - 1)
    ans = 1
    for i in range(1, r + 1):
        ans = ans * (total - r + i) // i
    return ans
```

#### M3. [Gray Code](https://leetcode.com/problems/gray-code/)
**Idea:** The $i$-th standard binary-reflected Gray code is `i ^ (i >> 1)`, guaranteeing adjacent codes differ by 1 bit. **Complexity:** $O(2^n)$ time and space.

```python
def gray_code(n: int) -> list[int]:
    return [i ^ (i >> 1) for i in range(1 << n)]
```

#### M4. [Perfect Squares](https://leetcode.com/problems/perfect-squares/)
**Idea:** Standard DP: `dp[i] = 1 + min(dp[i - j*j])` for $j^2 \le i$ in $O(n\sqrt{n})$. *(Number theory note: by Lagrange's four-square and Legendre's three-square theorems, the answer is always $1, 2, 3,$ or $4$, giving an $O(\sqrt{n})$ solution too.)* **Complexity:** $O(n\sqrt{n})$ time, $O(n)$ space.

```python
def num_squares(n: int) -> int:
    dp = [0] + [float('inf')] * n
    for i in range(1, n + 1):
        j = 1
        while j * j <= i:
            dp[i] = min(dp[i], dp[i - j * j] + 1)
            j += 1
    return dp[n]
```

#### M5. [Next Greater Element III](https://leetcode.com/problems/next-greater-element-iii/)
**Idea:** Compute the next lexicographical permutation of the digits of $n$: find rightmost `i` with `d[i] < d[i+1]`, swap with rightmost `d[j] > d[i]`, reverse `d[i+1:]`, and verify it fits in signed 32-bit `int` ($\le 2^{31} - 1$). **Complexity:** $O(\log_{10} n)$ time and space.

```python
def next_greater_element(n: int) -> int:
    d = list(str(n))
    i = len(d) - 2
    while i >= 0 and d[i] >= d[i + 1]:
        i -= 1
    if i < 0:
        return -1                              # digits are non-increasing -> no larger permutation
    j = len(d) - 1
    while d[j] <= d[i]:
        j -= 1
    d[i], d[j] = d[j], d[i]
    d[i + 1:] = reversed(d[i + 1:])
    ans = int("".join(d))
    return ans if ans < (1 << 31) else -1

# Example: n=1243 -> pivot i=1 ('2'), rightmost > '2' is '3' -> swap -> 1342 -> reverse suffix -> 1324
print(next_greater_element(1243), next_greater_element(321))  # 1324 -1
```

#### M6. [Angle Between Hands of a Clock](https://leetcode.com/problems/angle-between-hands-of-a-clock/)
**Idea:** Minute hand moves $6^\circ$ per minute; hour hand moves $30^\circ$ per hour plus $0.5^\circ$ per minute. Return the smaller of `diff` and `360 - diff`. **Complexity:** $O(1)$ time and space.

```python
def angle_clock(hour: int, minutes: int) -> float:
    min_angle = 6 * minutes
    hour_angle = 30 * (hour % 12) + 0.5 * minutes
    diff = abs(hour_angle - min_angle)
    return min(diff, 360 - diff)
```

#### M7. [String to Integer (atoi)](https://leetcode.com/problems/string-to-integer-atoi/)
**Idea:** Strip leading spaces, read optional `+/-`, parse consecutive digits, and clamp the final signed result to $[-2^{31}, 2^{31} - 1]$. **Complexity:** $O(n)$ time, $O(1)$ space.

```python
def my_atoi(s: str) -> int:
    i, n = 0, len(s)
    while i < n and s[i] == ' ':
        i += 1
    if i == n:
        return 0
    sign = 1
    if s[i] in '+-':
        sign = -1 if s[i] == '-' else 1
        i += 1
    val, INT_MAX, INT_MIN = 0, (1 << 31) - 1, -(1 << 31)
    while i < n and s[i].isdigit():
        val = val * 10 + (ord(s[i]) - ord('0'))
        i += 1
    val *= sign
    return max(INT_MIN, min(INT_MAX, val))
```

#### M8. [The $k^{\text{th}}$ Factor of $n$](https://leetcode.com/problems/the-kth-factor-of-n/)
**Idea:** Reuse sorted factor pairs up to $\sqrt{n}$ (§2.4): scan `i` upward up to $\lfloor\sqrt{n}\rfloor$ decrementing `k`; if `k` hasn't hit `0`, scan downward from $\lfloor\sqrt{n}\rfloor$ for the paired large factors `n // i` (skipping `i == n // i`). **Complexity:** $O(\sqrt{n})$ time, $O(1)$ space.

```python
import math

def kth_factor(n: int, k: int) -> int:
    root = math.isqrt(n)
    for i in range(1, root + 1):           # small factors in ascending order
        if n % i == 0:
            k -= 1
            if k == 0:
                return i
    for i in range(root, 0, -1):           # paired large factors in ascending order
        if n % i == 0 and i != n // i:
            k -= 1
            if k == 0:
                return n // i
    return -1

# Factors of 12: small=(1,2,3), large=(12,6,4) -> 3rd factor is 3, 5th factor is 6
print(kth_factor(12, 3), kth_factor(12, 5), kth_factor(7, 2))  # 3 6 7
```

#### M9. [Queries on Number of Points Inside a Circle](https://leetcode.com/problems/queries-on-number-of-points-inside-a-circle/)
**Idea:** Avoid `sqrt` by comparing squared distances: $(x - c_x)^2 + (y - c_y)^2 \le r^2$. **Complexity:** $O(Q \cdot P)$ time, $O(1)$ extra space.

```python
def count_points(points: list[list[int]], queries: list[list[int]]) -> list[int]:
    return [
        sum((x - cx) ** 2 + (y - cy) ** 2 <= r * r for x, y in points)
        for cx, cy, r in queries
    ]
```

#### M10. [Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/)
**Idea:** Store prefix products left-to-right in `ans`, then multiply by a running suffix product right-to-left (works even with zeros, without division). **Complexity:** $O(n)$ time, $O(1)$ auxiliary space.

```python
def product_except_self(nums: list[int]) -> list[int]:
    n = len(nums)
    ans = [1] * n
    prefix = 1
    for i in range(n):
        ans[i] = prefix
        prefix *= nums[i]
    suffix = 1
    for i in range(n - 1, -1, -1):
        ans[i] *= suffix
        suffix *= nums[i]
    return ans
```

#### M11. [Multiply Strings](https://leetcode.com/problems/multiply-strings/)
**Idea:** Grade-school multiplication into an array `res` of size $|a| + |b|$: product `a[i] * b[j]` adds to `res[i + j + 1]` and carries into `res[i + j]`. **Complexity:** $O(|a|\cdot|b|)$ time and space.

```python
def multiply_strings(num1: str, num2: str) -> str:
    if num1 == "0" or num2 == "0":
        return "0"
    m, n = len(num1), len(num2)
    res = [0] * (m + n)
    for i in range(m - 1, -1, -1):
        for j in range(n - 1, -1, -1):
            mul = (ord(num1[i]) - 48) * (ord(num2[j]) - 48)
            total = mul + res[i + j + 1]
            res[i + j + 1] = total % 10
            res[i + j] += total // 10
    start = 0 if res[0] != 0 else 1
    return "".join(map(str, res[start:]))
```

#### M12. [Encode and Decode TinyURL](https://leetcode.com/problems/encode-and-decode-tinyurl/)
**Idea:** Assign each unique URL an incrementing integer ID encoded in base-62 (`0-9a-zA-Z`), storing bidirectional maps for $O(1)$ encode/decode. **Complexity:** $O(1)$ per call.

```python
class Codec:
    ALPHABET = "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ"

    def __init__(self):
        self.url_to_code = {}
        self.code_to_url = {}
        self.counter = 1

    def encode(self, longUrl: str) -> str:
        if longUrl in self.url_to_code:
            return self.url_to_code[longUrl]
        num = self.counter
        self.counter += 1
        code = []
        while num:
            num, r = divmod(num, 62)
            code.append(self.ALPHABET[r])
        short = "http://tinyurl.com/" + "".join(code)
        self.url_to_code[longUrl] = short
        self.code_to_url[short] = longUrl
        return short

    def decode(self, shortUrl: str) -> str:
        return self.code_to_url[shortUrl]
```

#### M13. [Integer Break](https://leetcode.com/problems/integer-break/)
**Idea:** By AM-GM / calculus ($e \approx 2.718$ maximises $x^{n/x}$), split $n \ge 4$ into as many `3`s as possible; if remainder is `1`, convert the last `3 + 1` into `2 * 2 = 4` (since $4 > 3 \cdot 1$). For $n \le 3$, return $n - 1$. **Complexity:** $O(\log n)$ time (via `pow`), $O(1)$ space.

```python
def integer_break(n: int) -> int:
    if n <= 3:
        return n - 1
    q, r = divmod(n, 3)
    if r == 0:
        return 3 ** q
    if r == 1:
        return (3 ** (q - 1)) * 4          # 2 * 2 beats 3 * 1
    return (3 ** q) * 2
```

---

### 14.4 Hard

#### H1. [Permutation Sequence](https://leetcode.com/problems/permutation-sequence/)
**Idea:** Factorial number system: among $n$ remaining digits, each choice for the first position opens $(n-1)!$ permutations. With 0-based `k -= 1`, index `k // (n-1)!` gives the next digit and `k %= (n-1)!` advances. **Complexity:** $O(n^2)$ time (removing from list), $O(n)$ space.

```python
def get_permutation(n: int, k: int) -> str:
    fact = [1] * n
    for i in range(1, n):
        fact[i] = fact[i - 1] * i
    digits = [str(i) for i in range(1, n + 1)]
    k -= 1                                 # convert to 0-indexed
    out = []
    for i in range(n - 1, -1, -1):
        idx, k = divmod(k, fact[i])
        out.append(digits.pop(idx))
    return "".join(out)

# Example: n=3, k=4 -> 0-based k=3; fact=[1,1,2]; idx=3//2=1 ('2'), idx=1//1=1 ('3'), idx=0 ('1') -> "231"
print(get_permutation(3, 4), get_permutation(4, 9))  # 231 2314
```

#### H2. [Basic Calculator](https://leetcode.com/problems/basic-calculator/)
**Idea:** Maintain running `res`, current `num`, and `sign` (`+1`/`-1`). On `(`, push `(res, sign)` onto a stack and reset; on `)`, finish the sub-expression and combine with the popped outer `(prev_res, prev_sign)`. **Complexity:** $O(n)$ time, $O(n)$ space.

```python
def calculate(s: str) -> int:
    res, num, sign = 0, 0, 1
    stack = []
    for ch in s:
        if ch.isdigit():
            num = num * 10 + (ord(ch) - 48)
        elif ch in '+-':
            res += sign * num
            num = 0
            sign = 1 if ch == '+' else -1
        elif ch == '(':
            stack.append((res, sign))
            res, sign = 0, 1
        elif ch == ')':
            res += sign * num
            num = 0
            prev_res, prev_sign = stack.pop()
            res = prev_res + prev_sign * res
    return res + sign * num

# Trace "(1+(4+5+2)-3)+(6+8)": pushes outer (res, sign) before each '(' and restores on ')'
print(calculate("(1+(4+5+2)-3)+(6+8)"))  # 23
```

#### H3. [Max Points on a Line](https://leetcode.com/problems/max-points-on-line/)
**Idea:** Fix each point $i$ as an anchor and reduce every vector `(dx, dy)` by `gcd(|dx|, |dy|)` (§7) with a canonical sign (`dx > 0`, or `dx == 0` with `dy = 1`), avoiding floating-point slope errors. **Complexity:** $O(n^2)$ time, $O(n)$ space.

```python
from collections import defaultdict
from math import gcd

def max_points(points: list[list[int]]) -> int:
    n = len(points)
    if n <= 2:
        return n
    best = 1
    for i in range(n):
        slopes = defaultdict(int)
        x1, y1 = points[i]
        for j in range(i + 1, n):
            dx, dy = points[j][0] - x1, points[j][1] - y1
            g = gcd(abs(dx), abs(dy))
            dx, dy = dx // g, dy // g
            if dx < 0 or (dx == 0 and dy < 0):
                dx, dy = -dx, -dy          # canonical direction
            slopes[(dx, dy)] += 1
            best = max(best, slopes[(dx, dy)] + 1)
    return best

# Using gcd avoids float division (1/3 == 0.333333... precision loss)
print(max_points([[1,1],[3,2],[5,3],[4,1],[2,3],[1,4]]))  # 4
```

#### H4. [Number of Digit One](https://leetcode.com/problems/number-of-digit-one/)
**Idea:** Count how many times digit `1` appears at each place value $m = 1, 10, 100, ...$ independently. Split $n$ into `high = n // (10m)`, `cur = (n // m) % 10`, and `low = n % m`: add `high * m`, plus `0` if `cur == 0`, `low + 1` if `cur == 1`, or `m` if `cur > 1`. **Complexity:** $O(\log_{10} n)$ time, $O(1)$ space.

```python
def count_digit_one(n: int) -> int:
    count, m = 0, 1
    while m <= n:
        high, rem = divmod(n, m * 10)
        cur, low = divmod(rem, m)
        count += high * m
        if cur == 1:
            count += low + 1
        elif cur > 1:
            count += m
        m *= 10
    return count

# Trace n=13: m=1 gives 2 ones (1, 11) + m=10 gives 4 ones (10,11,12,13) = 6 total
print(count_digit_one(13), count_digit_one(0))  # 6 0
```
