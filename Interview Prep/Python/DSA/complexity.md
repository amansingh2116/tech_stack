# Time & Space Complexity

> Resource: https://www.youtube.com/watch?v=mV3wrLBbuuE

---

## Table of Contents

1. [What is Time Complexity? (the intuition)](#1-what-is-time-complexity-the-intuition)
2. [Why do we care? Comparing growth](#2-why-do-we-care-comparing-growth)
3. [The golden rules of complexity analysis](#3-the-golden-rules-of-complexity-analysis)
4. [Common growth rates](#4-common-growth-rates)
5. [Asymptotic notations: O, Ω, Θ, o, ω](#5-asymptotic-notations-o-ω-θ-o-ω)
6. [Space complexity and auxiliary space](#6-space-complexity-and-auxiliary-space)
7. [Analysing loops](#7-analysing-loops)
8. [Sorting algorithms: Bubble, Selection, Insertion](#8-sorting-algorithms-bubble-selection-insertion)
9. [Recursion and recurrence relations](#9-recursion-and-recurrence-relations)
10. [Solving divide & conquer recurrences](#10-solving-divide--conquer-recurrences)
11. [Solving linear recurrences](#11-solving-linear-recurrences)
12. [Space complexity of recursive programs](#12-space-complexity-of-recursive-programs)
13. [P, NP and NP-completeness](#13-p-np-and-np-completeness)
14. [Cheat sheet](#14-cheat-sheet)
15. [Practice problems with solutions](#15-practice-problems-with-solutions)

---

## 1. What is Time Complexity? (the intuition)

### 1.1 The "old computer vs new computer" experiment

Imagine this setup:

| | Old computer | New computer (e.g. a fast MacBook) |
|---|---|---|
| Data | 1,000,000 elements in an array | the same 1,000,000 elements |
| Algorithm | **Linear search** for a target that does *not* exist (so it scans everything) | the same algorithm |
| Time taken | **10 seconds** (slow hardware) | **1 second** (fast hardware) |

**Question:** Which machine has the *worse* time complexity?

**Answer: Neither. Both have the exact same time complexity.** The algorithm is the same, so the *way the running time grows with input size* is the same, even though faster hardware reduces the wall-clock time.

> **Key statement:** **Time complexity ≠ time taken.**
> Time taken depends on the machine (CPU, language, load). Time complexity depends only on the **algorithm** and describes **how the time grows as the input grows**.

### 1.2 Seeing it on a graph

If we run linear search on different input sizes on both machines and plot *size* (x-axis) vs *time* (y-axis):

- Old machine: 10 elements → ~10 units, 100 → ~100, 200 → ~200, 5k → ~5.1k, 10k → ~9k … a **straight line**.
- New machine: same data, a **straight line too**, just with a smaller slope (the angle $\theta$ is smaller).

```text
Time
  ^          /  Old machine (steep slope)
  |        /
  |      /         .  New machine (smaller slope θ)
  |    /      . '
  |  /   . '
  |/. '
  +------------------------> Input size (n)
```

The slopes differ (that's hardware), but **both are straight lines**. The *shape* of the relationship is "linear", and that shape is what time complexity captures.

> **Time complexity is a mathematical function** that describes the relationship between the **input size** and the **time taken**. It tells us *how the time grows as the input grows*, not how many seconds the program takes.

We usually write it as a function of the input size $n$, for example $T(n) = 3n + 5$, and simplify it (using the rules in Section 3) to $O(n)$.

> **What counts as "1 step"? (RAM model):** Basic operations—reading/writing a variable, array indexing (`arr[i]`), arithmetic (`+`, `-`, `*`, `//`), comparisons (`<`, `==`), and returning—all count as $O(1)$ constant-time steps. When analysing an algorithm, we count how many times these basic steps execute as a function of $n$.

### 1.3 Quick Python experiment

```python
import time

def linear_search(arr, target):
    for i, x in enumerate(arr):
        if x == target:
            return i
    return -1

# Timing linear search as n doubles -> elapsed time roughly doubles (O(n))
for n in [10_000, 100_000, 1_000_000, 2_000_000]:
    arr = list(range(n))
    start = time.perf_counter()
    linear_search(arr, -1)          # target not present -> worst case
    elapsed = time.perf_counter() - start
    print(f"n = {n:>9,}   time = {elapsed:.4f} s")
```

Doubling $n$ roughly doubles the time. On a different computer the *absolute* numbers change, but the "doubling $n$ doubles time" pattern stays (going from `100,000` to `1,000,000` makes elapsed time ~10x larger, and `1,000,000` to `2,000,000` makes it ~2x larger). That linear scaling pattern is $O(n)$.

---

## 2. Why do we care? Comparing growth

The two simplest, most famous searches:

- **Linear search** → time grows *linearly* → $O(n)$
- **Binary search** (on a sorted array) → time grows *logarithmically* → $O(\log n)$

On a graph:

- $O(1)$ (constant) is a flat line.
- $O(\log n)$ rises very slowly and flattens out.
- $O(n)$ is a straight line going up.

```text
Operations
  ^
  |               /  O(n)  (linear: straight line up)
  |             /
  |           /
  |         /    . - '  O(log n)  (rises slowly, flattens out)
  |       /  . '
  |     / .'
  |---/----------------------  O(1)  (constant: flat line)
  +------------------------------> Input size (n)
```

### 2.1 Large inputs make the difference obvious

| $n$ | Linear search ($\approx n$ steps) | Binary search ($\approx \log_2 n$ steps) |
|---|---|---|
| 1,000 | 1,000 | ~10 |
| 1,000,000 | 1,000,000 | ~20 |
| 1,000,000,000 | 1,000,000,000 | ~30 |

For a billion elements, linear search does a billion steps while binary search does about thirty. That gap is *why* we study complexity.

### 2.2 Constant time $O(1)$

If the time does not depend on the input size at all (e.g. reading `arr[0]`), it is **constant time**, a horizontal line on the graph.

### 2.3 Small inputs can mislead

For *small* inputs, a "worse" algorithm may actually run faster. In the graph of linear vs logarithmic, there is a region near the start where the lines can cross (constant factors dominate). **That is why we never judge complexity on small $n$**; we only care about what happens as $n$ becomes very large.

```text
Time
  ^                  /  Worse growth (e.g. O(n))
  |                /
  |              /   . - '  Better growth (e.g. O(log n))
  |        . - ' / '
  |  . - '     /        <- after n0, order never flips again
  |          / |
  |        /   |
  +------/-----+------------------> n
               n0 (crossover)
```

---

## 3. The golden rules of complexity analysis

These are the rules the whole subject rests on.

### Rule 1: Always look at the **worst case**

*Example:* Linear search. If the target is the first element, it finishes in 1 step (best case). If it's the last element or missing, it takes $n$ steps (worst case). We report $O(n)$.

*Why worst case?* Think of infrastructure and optimisation: when you design a system (say ten people versus two million users hitting your app) you need a guarantee that it will not fall over in the bad situation. A promise of "never worse than this" is the useful one. This is why we use **Big-Oh** (an upper bound).

> **Common misconception — Case vs. Notation:**
> - **Best / Average / Worst case** describe *which input* we feed the algorithm (e.g. target at index `0` vs missing).
> - **$O, \Omega, \Theta$** are *mathematical bounds* on any function. Every case can have its own bound: e.g., linear search has worst-case $\Theta(n)$ (both $O(n)$ and $\Omega(n)$) and best-case $\Theta(1)$. Do not confuse "Big-Oh = worst case" with "Big-Omega = best case".

### Rule 2: Always think about **large inputs** ($n \to \infty$)

For small data, any algorithm is fast and trends can be misleading. The relationship between two algorithms *stabilises* after some point; beyond that point it never flips again. We care about that eventual, permanent trend. Real trouble (timeouts, crashes) only appears when data is large, so that is the regime we analyse.

### Rule 3: **Ignore constants**

$3n + 5$, $100n$, and $n/2$ all grow **linearly**. If you plot $y = 3x + 5$ and $y = x$, both are straight lines: the *relationship* ("time grows linearly with size") is the same. Constants like $3$ and $5$ change the slope or shift the line, but not the *kind* of growth.

So we ignore them: $3n + 5 \to O(n)$.

> **Why $O(1)$ for any constant?** Because $O(5)$, $O(2k + c)$, $O(1000000)$ are all constants and constants get ignored: $O((2k+c) \times 1) = O(1)$. Anything that doesn't depend on $n$ is written $O(1)$.

### Rule 4: **Ignore the less dominant terms**

When terms are added, only the fastest-growing one matters for large $n$.

*Worked intuition:* suppose $T(n) = n^2 + 6n$ with $n = 1{,}000{,}000$:

- $n^2 = 10^{12} = 1{,}000{,}000{,}000{,}000$
- $6n = 6{,}000{,}000$

The $6n$ is a rounding error next to a trillion. So $n^2 + 6n \to O(n^2)$.

*Another example:*

$$T(n) = 3n^3 + 4n^2 + 5n + 6$$

- Ignore constants ($6$, and the coefficients $3, 4, 5$).
- Ignore the less dominant terms ($n^2, n$).
- Result: $O(n^3)$.

> **Order of dominance** (slowest-growing to fastest): $1 < \log n < n < n \log n < n^2 < n^3 < 2^n < n!$. In a sum, keep only the largest.

### Rule 5: Only the **growth** matters, not the exact value

When we write $T(n) = 3n + 5$, we don't care that it equals 8 at $n = 1$. We only care about the *relationship* (linear). That is why complexity is a *function describing growth*, not a time in seconds.

### 3.1 Why can we ignore small terms? (Python sanity check)

```python
# Compare exact polynomial vs just its leading term as n grows
def exact(n):   return 3*n**3 + 4*n**2 + 5*n + 6
def leading(n): return 3*n**3

for n in [10, 100, 1_000, 1_000_000]:
    print(f"n={n:>9,}  exact/leading = {exact(n)/leading(n):.6f}")
```

**Output & analysis:**
```text
n=       10  exact/leading = 1.152000
n=      100  exact/leading = 1.013502
n=    1,000  exact/leading = 1.001335
n=1,000,000  exact/leading = 1.000001
```
At $n = 10$, the lower-order terms add $15.2\%$. By $n = 1{,}000{,}000$, they add only $0.0001\%$ ($1.000001$). As $n \to \infty$, the ratio tends to $1$, which is why smaller terms are irrelevant.

### 3.2 Warning: exponential growth is terrible

For $n = 100$:

- $n^2 \to 10{,}000$ steps (fine)
- $n \log_2 n \to \sim 664$ steps (great)
- $2^n \to \approx 1.27 \times 10^{30}$ steps (never finishes)

An algorithm with complexity $2^n$ looks bad even for tiny inputs, and for a modest $n = 100$ it won't even come close to finishing.

---

## 4. Common growth rates

```text
Operations
  ^  O(n!)   O(2^n)     O(n^2)
  |   |       /          /
  |   |      /          /      O(n log n)
  |   |     /          /      /
  |   |    /         /     /
  |   |   /        /    /       O(n)
  |   |  /       /   /       /
  |   | /      /  /      /       . - '  O(log n)
  |   |/     / /     /     . - '
  |---/----//----/----. - '-----------  O(1)
  +-------------------------------------> Input size (n)
```

| Name | Notation | Typical example |
|---|---|---|
| Constant | $O(1)$ | array index access, checking `mid` vs target |
| Logarithmic | $O(\log n)$ | binary search |
| Linear | $O(n)$ | linear search, one loop |
| Linearithmic | $O(n \log n)$ | merge sort |
| Quadratic | $O(n^2)$ | bubble / selection / insertion sort, nested loops |
| Cubic | $O(n^3)$ | naive matrix multiplication |
| Exponential | $O(c^n)$ | naive recursive Fibonacci $O(1.618^n)$ |
| Factorial | $O(n!)$ | brute-force permutations |

```python
import math

# Print growth values side-by-side to see how fast 2^n explodes compared to n^2
print(f"{'n':>6} {'log n':>8} {'n log n':>10} {'n^2':>12} {'2^n':>20}")
for n in [1, 2, 5, 10, 20, 40]:
    print(f"{n:>6} {math.log2(n):>8.2f} {n*math.log2(n):>10.1f} {n**2:>12} {2**n:>20}")
```

**Output & analysis:**
```text
     n    log n    n log n          n^2                  2^n
     1     0.00        0.0            1                    2
     2     1.00        2.0            4                    4
     5     2.32       11.6           25                   32
    10     3.32       33.2          100                 1024
    20     4.32       86.4          400              1048576
    40     5.32      212.9         1600        1099511627776
```
Look at $n = 40$: $n \log_2 n$ is just `213` operations and $n^2$ is `1,600`, while $2^{40}$ is over **1 trillion** ($1.099 \times 10^{12}$). Even doubling `n` from `20` to `40` only quadruples $n^2$ (`400 -> 1,600`), whereas $2^n$ jumps by $2^{20} \approx 1{,}000{,}000\times$!

---

## 5. Asymptotic notations: O, Ω, Θ, o, ω

Before the formal definitions, here is the plain-English picture when comparing two functions $f$ (your algorithm's cost) and $g$ (a reference like $N^3$):

| Notation | Meaning | Think of it as | Bound type |
|---|---|---|---|
| $f = O(g)$ | $f$ grows **no faster** than $g$ | $f \le g$ | upper bound |
| $f = \Omega(g)$ | $f$ grows **at least as fast** as $g$ | $f \ge g$ | lower bound |
| $f = \Theta(g)$ | $f$ grows **at the same rate** as $g$ | $f = g$ | tight bound |
| $f = o(g)$ | $f$ grows **strictly slower** than $g$ | $f < g$ | loose (strict) upper bound |
| $f = \omega(g)$ | $f$ grows **strictly faster** than $g$ | $f > g$ | loose (strict) lower bound |

The formal tool for all five is the **limit of the ratio $\frac{f(n)}{g(n)}$ as $n \to \infty$** (or equivalently, the $(c, n_0)$ inequality definition).

> **Formal $(c, n_0)$ textbook definitions (good to know alongside limits):**
> - $f(n) = O(g(n))$ if there exist constants $c > 0$ and $n_0 \ge 1$ such that $0 \le f(n) \le c \cdot g(n)$ for all $n \ge n_0$.
> - $f(n) = \Omega(g(n))$ if there exist $c > 0, n_0$ such that $f(n) \ge c \cdot g(n) \ge 0$ for all $n \ge n_0$.
> - $f(n) = \Theta(g(n))$ if $c_1 \cdot g(n) \le f(n) \le c_2 \cdot g(n)$ for all $n \ge n_0$.
>
> *Why learn both?* Limits are fastest for polynomials/logs, while the $(c, n_0)$ definition still works when $\lim \frac{f(n)}{g(n)}$ doesn't exist (e.g. oscillating functions like $f(n) = n(2 + \sin n)$, which is $\Theta(n)$ since $n \le f(n) \le 3n$).

### 5.1 Big-Oh ($O$): the upper bound

**Example:** Suppose an algorithm has complexity $O(N^3)$.

**In simple words:**

1. **$N^3$ is the upper bound:** the relationship between input size and running time **cannot exceed $N^3$**.
2. Your algorithm might actually run in constant time, or $O(\log N)$, or $O(N)$, or $O(N^2)$. All of those are fine, because they're all $\le N^3$.
3. But it will **never** be something like $O(N^4)$ or $O(N^3 \log N)$. Those would exceed the bound.

> *"Our algorithm will never exceed this complexity. It can be better (solved in less complexity), but in any case it will never exceed it."*

**Math definition (limit form):** $f(n) = O(g(n))$ holds when:

$$\lim_{n \to \infty} \frac{f(n)}{g(n)} < \infty \qquad \text{(the limit is some finite value)}$$

**Why this test works:** we always look at the worst case and at large data, so we let $n \to \infty$. If the ratio stays finite, $f$ does not outgrow $g$ (by more than a constant factor).

**Worked example:** Show $6N^3 + 3N + 5 = O(N^3)$. Here $f(N) = 6N^3 + 3N + 5$ and $g(N) = N^3$.

$$\lim_{N \to \infty} \frac{6N^3 + 3N + 5}{N^3} = \lim_{N \to \infty} \left(6 + \frac{3}{N^2} + \frac{5}{N^3}\right) = 6 + 0 + 0 = 6 < \infty$$

The result $6$ is finite, so $6N^3 + 3N + 5 = O(N^3)$.

### 5.2 Big-Omega ($\Omega$): the lower bound

Big-Omega is the **opposite of Big-Oh**.

**Example:** an algorithm with complexity $\Omega(N^3)$.

**In simple terms:**

1. It will take **at least $N^3$** time (the **lower bound**).
2. It *can* also take $N^4$, $N^3 \log N$, or $N^3 \cdot 2^n$, etc.
3. But it will **never be less than $N^3$**.
4. A minimum of $N^3$ time is required.

**Math definition:** $f(n) = \Omega(g(n))$ holds when:

$$\lim_{n \to \infty} \frac{f(n)}{g(n)} > 0$$

(The ratio does not collapse to zero, so $f$ is not slower than $g$.)

> *Note:* In practice we care mostly about Big-Oh because we always look at the worst case.

### 5.3 Big-Theta ($\Theta$): the tight bound

When an upper bound **and** a lower bound agree (combining Big-Oh and Big-Omega), we get the tight bound—i.e. $f = O(g)$ **and** $f = \Omega(g)$:

$$0 < \lim_{n \to \infty} \frac{f(n)}{g(n)} < \infty \qquad \text{(a finite, positive constant)}$$

*Example:* For $6N^3 + 3N + 5$, the limit against $N^3$ is $6$, which is finite **and** positive, so it is $\Theta(N^3)$.

Intuition: $f$ is "sandwiched" between two constant multiples of $g$: $c_1 \cdot g(n) \le f(n) \le c_2 \cdot g(n)$ for all $n \ge n_0$.

```text
Cost
  ^                  . '  c2 * g(n)   [Big-Oh: upper bound]
  |               . '
  |            . '   /    f(n)        [sandwiched -> Θ(g(n))]
  |         . '   /   .'
  |      . '   /   . '    c1 * g(n)   [Big-Omega: lower bound]
  |     /   /   . '
  |    /   . ' |
  +------------+----------------------> n
               n0
```

### 5.4 Little-oh ($o$): strict upper bound

Little-oh also gives an **upper bound only**, but a **loose/strict** one (not tight, not touching).

| Big-Oh | Little-oh |
|---|---|
| $f = O(g)$ | $f = o(g)$ |
| growth of $f$ is **no faster** than $g$ | $f$ is **strictly slower** than $g$ |
| $f \le g$ | $f < g$ |
| allows $f$ and $g$ to grow at the same rate | does *not* allow the same rate; a stronger statement |

**Math definition:** $f(n) = o(g(n))$ holds when:

$$\lim_{n \to \infty} \frac{f(n)}{g(n)} = 0$$

(Numerator is slower than denominator, so the ratio goes to zero.)

**Example:** $f = N^2$, $g = N^3$:

$$\lim_{N \to \infty} \frac{N^2}{N^3} = \lim_{N \to \infty} \frac{1}{N} = 0$$

Therefore, $N^2 = o(N^3)$.

But $N^3 = o(N^3)$ is **false** (the ratio is $1$, not $0$), even though $N^3 = O(N^3)$ is true.

### 5.5 Little-omega ($\omega$): strict lower bound

Little-omega is a **loose/strict lower bound** (strictly greater).

| Big-Omega | Little-omega |
|---|---|
| $f = \Omega(g)$ | $f = \omega(g)$ |
| $f \ge g$: lower bound, can grow faster or equal | $f > g$ (strictly greater) |

**Math definition:** $f(n) = \omega(g(n))$ holds when:

$$\lim_{n \to \infty} \frac{f(n)}{g(n)} = \infty$$

**Example:** $f = N^3$, $g = N^2$:

$$\lim_{N \to \infty} \frac{N^3}{N^2} = \lim_{N \to \infty} N = \infty$$

Therefore, $N^3 = \omega(N^2)$.

*When do you use $o$ and $\omega$?* When you want to say "strictly faster" or "strictly slower". **In interviews and practice we use Big-Oh almost exclusively.**

### 5.6 The limit test at a glance

Compute $L = \lim_{n \to \infty} \frac{f(n)}{g(n)}$:

| Value of $L$ | Conclusion |
|---|---|
| $L = 0$ | $f = o(g)$ (and also $f = O(g)$) |
| $0 < L < \infty$ | $f = \Theta(g)$ (so also $O$ and $\Omega$) |
| $L = \infty$ | $f = \omega(g)$ (and also $f = \Omega(g)$) |
| $L < \infty$ (finite, including $0$) | $f = O(g)$ |
| $L > 0$ (including $\infty$) | $f = \Omega(g)$ |

### 5.7 Python helper: check notations numerically

You can *estimate* the limit by evaluating the ratio at growing $n$ (a sanity check, not a formal proof):

```python
def ratio_trend(f, g, ns=(10, 10**2, 10**3, 10**4, 10**5, 10**6)):
    return [f(n) / g(n) for n in ns]

def classify(f, g):
    last = ratio_trend(f, g)[-1]
    if last < 1e-3:            # ratio shrinking toward 0 -> strictly slower
        return "f = o(g)   (and O(g))"
    if last > 1e3:             # ratio blowing up -> strictly faster
        return "f = ω(g)   (and Ω(g))"
    return "f = Θ(g)   (O and Ω)"

print(classify(lambda n: 6*n**3 + 3*n + 5, lambda n: n**3))   # Θ
print(classify(lambda n: n**2,             lambda n: n**3))   # o
print(classify(lambda n: n**3,             lambda n: n**2))   # ω
```

**Output & analysis:**
```text
f = Θ(g)   (O and Ω)    # at n=10^6, ratio is 6.000003 (finite positive constant -> Θ)
f = o(g)   (and O(g))  # at n=10^6, ratio is 1e-6     (heading to 0 -> o)
f = ω(g)   (and Ω(g))  # at n=10^6, ratio is 1e6      (heading to infinity -> ω)
```

---

## 6. Space complexity and auxiliary space

### 6.1 Definitions

- **Auxiliary space:** the **extra / temporary space** an algorithm uses (beyond the input itself).
- **Space complexity = input space + auxiliary space.**

*Example:* you take an array of size $N$ as input and do something with it. The space complexity is the $N$ of the input **plus** whatever extra memory your algorithm uses.

> In interviews, when people say "space complexity" they very often mean **auxiliary space** (the *extra* space the algorithm needs). It's worth clarifying which one is meant.

### 6.2 Example: Binary search is $O(1)$ auxiliary space

Binary search only keeps **3 variables**: `start`, `end`, `mid`. Whether the array has 100 elements or 100 million, it still only uses those 3 variables. So its auxiliary space is **constant**, $O(1)$.

```python
def binary_search(arr, target):
    start, end = 0, len(arr) - 1          # 2 variables
    while start <= end:
        mid = (start + end) // 2          # 3rd variable -> constant extra memory
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            start = mid + 1
        else:
            end = mid - 1
    return -1

print(binary_search([1, 3, 5, 7, 9, 11], 7))   # 3
```

- **Time:** each step halves the search range → $T(n) = T(n/2) + c$ → $O(\log n)$.
- **Aux space:** $O(1)$.

> **Where does the "extra step cost" $c$ come from?** Checking whether the target is greater than, less than, or equal to the middle takes constant time. That's the constant $c$ in the recurrence (more on this in Section 9).

### 6.3 More examples

| Algorithm | Aux. space | Why |
|---|---|---|
| Linear search | $O(1)$ | one loop counter |
| Bubble / selection / insertion sort | $O(1)$ | in-place swaps |
| Creating a new array of size $n$ | $O(n)$ | allocated $n$ new cells |
| Recursive program | depends on recursion depth | the call stack (Section 12) |

```python
# O(1) extra space: reverse in place using two pointers
def reverse_in_place(a):
    i, j = 0, len(a) - 1
    while i < j:
        a[i], a[j] = a[j], a[i]
        i += 1; j -= 1

# O(n) extra space: slicing builds a brand-new list of size n
def reversed_copy(a):
    return a[::-1]
```

> **Python slicing tip:** Expressions like `arr[:mid]` or `arr[mid:]` do **not** create zero-cost views—they copy elements into a brand-new list of length `mid`, taking $O(\text{slice size})$ extra time and space. In interviews, pass `(low, high)` index bounds instead if you want $O(1)$ slice overhead.

---

## 7. Analysing loops

The general technique: **count how many times the innermost operation runs**, then simplify with the rules from Section 3.

### 7.1 Simple loops

```python
for i in range(n):          # runs n times
    do_something()          # O(1) -> total O(n)
```

```python
for i in range(n):          # n times
    for j in range(n):      # n times each
        do_something()      # -> O(n^2)
```

### 7.2 Loop with a step $k$

```c
for (i = 1; i <= N; ) {
    for (j = 1; j <= k; j++) {
        // some operation that takes time t
    }
    i = i + k;
}
```

- **Inner loop:** runs $k$ times, each iteration costs $t$ → $O(k \cdot t)$.
- **Outer loop:** $i$ takes the values $1, 1+k, 1+2k, ..., 1+xk$. The loop continues while $1 + xk \le N$, so:

$$x \cdot k \le N - 1 \quad \to \quad x = \frac{N - 1}{k} \qquad \text{(number of outer iterations)}$$

- **Total:**

$$O\left(k \cdot t \times \frac{N - 1}{k}\right) = O(N \cdot t) \qquad \text{(the } k \text{ cancels, constants removed)}$$

```python
def count_ops(N, k):
    count, i = 0, 1
    while i <= N:
        for _ in range(k):
            count += 1        # "time t" = 1 unit
        i += k                # jump by step k
    return count

for N, k in [(1000, 1), (1000, 10), (1000, 50), (1000, 100)]:
    print(N, k, count_ops(N, k))   # always roughly N regardless of k
```

The count stays near $N$ regardless of $k$, matching $O(N \cdot t)$ with $t = 1$.

### 7.3 Triangular nested loop (bubble-sort-style)

```python
def count_nested(n):
    count = 0
    for i in range(0, n - 1):            # i = 0 .. n-2
        for j in range(i + 1, n):        # j = i+1 .. n-1 -> runs (n - 1 - i) times
            count += 1                   # the inner operation
    return count

# i=0 -> n-1 times, i=1 -> n-2 times, ..., i=n-2 -> 1 time
# Total = (n-1) + (n-2) + ... + 1 = n(n-1)/2 -> O(n^2)
print(count_nested(10), 10*9//2)    # 45 45
```

**General approach:**

1. Find how many times the **inner** loop runs for *each* value of the outer variable.
2. Multiply by the number of outer iterations, or *sum* if the inner count changes with the outer variable.
3. Drop constants and lower-order terms: $\frac{n(n-1)}{2} = \frac{n^2}{2} - \frac{n}{2} \to O(n^2)$.

### 7.4 Loops that double or halve

```python
i = 1
while i < n:
    i *= 2           # i = 1, 2, 4, 8, ... -> about log2(n) iterations -> O(log n)
```

If the loop variable is multiplied (or divided) by a constant each time, the loop runs $O(\log n)$ times.

### 7.5 Sequential loops & independent inputs ($O(n + m)$)

- **Same input size $n$ in sequence:** two separate loops take $O(n) + O(n) = O(2n) = O(n)$ (add complexities, don't multiply!).
- **Different independent inputs $n$ and $m$:**

```python
for x in arr_a:      # runs len(arr_a) = n times
    ...
for y in arr_b:      # runs len(arr_b) = m times
    ...
# Total: O(n + m)  (cannot simplify further since either n or m could be larger)
```

### 7.6 Trap: doubling outer loop + `i`-length inner loop ($O(n)$, NOT $O(n \log n)$!)

```python
i = 1
while i <= n:              # i = 1, 2, 4, 8, ..., n
    for j in range(i):     # runs i times
        count += 1
    i *= 2
```

Since `i` doubles, the inner counts form a geometric series: $1 + 2 + 4 + 8 + ... + n = 2n - 1$, which simplifies to **$O(n)$** (the last iteration alone does half the total work!).

### 7.7 Harmonic loop ($O(n \log n)$)

```python
for i in range(1, n + 1):
    for j in range(i, n + 1, i):   # steps by i -> runs n/i times
        count += 1
```

Total work: $\frac{n}{1} + \frac{n}{2} + \frac{n}{3} + ... + \frac{n}{n} = n \cdot H_n = O(n \log n)$ (this is the exact pattern inside divisor-counting loops and similar to the Sieve).

### 7.8 Square-root loop & Amortized $O(1)$

- **Square-root loop:** `i = 1; while i * i <= n: i += 1` stops when $i > \sqrt{n}$, so it runs **$O(\sqrt{n})$** times (used in `is_prime` and `factors`).
- **Amortized complexity:** Sometimes an operation is usually $O(1)$ and rarely $O(n)$—for instance, appending to a Python `list` (dynamic array) copies the whole array whenever capacity doubles ($1, 2, 4, 8, ...$). Over $n$ appends, total copying work is $1 + 2 + 4 + ... + n < 2n$, so the **amortized cost per append is $O(1)$**.

---

## 8. Sorting algorithms: Bubble, Selection, Insertion

Terms used below:

- **In-place:** sorts using only $O(1)$ extra memory.
- **Stable:** equal elements keep their original relative order.

### 8.1 Bubble Sort

**Idea:** repeatedly compare **adjacent** elements and swap them if they are in the wrong order. After each full pass, the largest remaining element has "bubbled" to the end.

**Trace on `[4, 9, 5, 1, 0]`:**

| Step | Array | Action |
|---|---|---|
| start | `4 9 5 1 0` | compare 4, 9: no swap |
| iter 1 | `4 9 5 1 0` | compare 9, 5: **swap** → `4 5 9 1 0` |
| iter 2 | `4 5 9 1 0` | compare 9, 1: **swap** → `4 5 1 9 0` |
| iter 3 | `4 5 1 9 0` | compare 9, 0: **swap** → `4 5 1 0 9` |
| iter 4 | `4 5 1 0 9` | end of pass 1: **9 is in its final place** |

The pass is then repeated on the remaining prefix until sorted.

```python
def bubble_sort(arr):
    n = len(arr)
    for i in range(n - 1):
        swapped = False
        for j in range(n - 1 - i):       # last i elements are already in place
            if arr[j] > arr[j + 1]:
                arr[j], arr[j + 1] = arr[j + 1], arr[j]
                swapped = True
        if not swapped:                  # no swaps -> already sorted -> stop early
            break
    return arr

print(bubble_sort([4, 9, 5, 1, 0]))      # [0, 1, 4, 5, 9]
```

| Property | Value |
|---|---|
| Worst case | $O(n^2)$, when the array is **reverse sorted** |
| Average case | $O(n^2)$ |
| Best case | $O(n)$, when the array is **already sorted** (requires the `swapped` early-exit flag; without it, always $O(n^2)$) |
| Auxiliary space | $O(1)$ |
| In-place | Yes |
| Stable | Yes |

*Why $O(n^2)$?* The nested loops run $(n-1) + (n-2) + ... + 1 = \frac{n(n-1)}{2}$ comparisons (Section 7.3).

### 8.2 Selection Sort

**Idea:** repeatedly **select** the extreme element (here, the maximum) from the unsorted part and swap it into its final position.

**Trace on `[4, 5, 1, 2, 3]` (selecting the max):**

```text
4 5 1 2 3      max of whole array = 5  -> swap with last  -> 4 3 1 2 5
4 3 1 2 | 5    max of first 4    = 4  -> swap with last  -> 2 3 1 4 | 5
2 3 1 | 4 5    max of first 3    = 3  -> swap with last  -> 2 1 3 | 4 5
2 1 | 3 4 5    max of first 2    = 2  -> swap with last  -> 1 2 | 3 4 5
1 2 3 4 5      sorted
```

```python
def selection_sort(arr):
    n = len(arr)
    for end in range(n - 1, 0, -1):
        max_idx = 0
        for j in range(1, end + 1):          # always scans the whole unsorted prefix
            if arr[j] > arr[max_idx]:
                max_idx = j
        arr[max_idx], arr[end] = arr[end], arr[max_idx]   # <= 1 swap per pass
    return arr

print(selection_sort([4, 5, 1, 2, 3]))       # [1, 2, 3, 4, 5]
```

| Property | Value |
|---|---|
| Worst / Average / Best | **all $O(n^2)$** (it *always* scans the unsorted part, even if already sorted) |
| Auxiliary space | $O(1)$ |
| Method | Selection |
| Stable | **No** |

> **Nice property:** selection sort makes at most $O(n)$ swaps, so it is useful when **memory writes are expensive**.
>
> **Why Selection Sort is unstable (counterexample):** Consider `[4a, 4b, 1]` (two equal `4`s tagged `a` and `b`). Selecting the minimum (`1`) swaps it with index `0` (`4a`), giving `[1, 4b, 4a]` — `4a` and `4b` swapped order! By contrast, Bubble Sort and Insertion Sort only swap/shift on strict `>` (`arr[j] > arr[j+1]`), so equal elements never cross each other.

### 8.3 Insertion Sort

**Idea:** like sorting a hand of playing cards. Take the next element and **insert** it into its correct position within the already-sorted prefix.

**Trace on `[5, 3, 4, 1, 2]`:**

```text
5 3 4 1 2     swap 5,3        -> 3 5 4 1 2
3 5 4 1 2     insert 4        -> 3 4 5 1 2
3 4 5 1 2     insert 1        -> 1 3 4 5 2
1 3 4 5 2     insert 2        -> 1 2 3 4 5
```

```python
def insertion_sort(arr):
    for i in range(1, len(arr)):
        key = arr[i]
        j = i - 1
        while j >= 0 and arr[j] > key:     # shift larger elements right to make room
            arr[j + 1] = arr[j]
            j -= 1
        arr[j + 1] = key                   # insert key into its sorted slot
    return arr

print(insertion_sort([5, 3, 4, 1, 2]))     # [1, 2, 3, 4, 5]
```

| Property | Value |
|---|---|
| Worst case | $O(n^2)$, when elements are in **reverse order** |
| Best case | $O(n)$, when elements are **already sorted** |
| Auxiliary space | $O(1)$ |
| In-place | Yes |
| Stable | Yes |

### 8.4 Side-by-side comparison

| Algorithm | Best | Average | Worst | Aux. space | Stable | Notes |
|---|---|---|---|---|---|---|
| Bubble | $O(n)$* | $O(n^2)$ | $O(n^2)$ | $O(1)$ | Yes | *with early-exit flag |
| Selection | $O(n^2)$ | $O(n^2)$ | $O(n^2)$ | $O(1)$ | No | $\le n$ swaps |
| Insertion | $O(n)$ | $O(n^2)$ | $O(n^2)$ | $O(1)$ | Yes | great for nearly-sorted data |
| Merge (Section 10) | $O(n \log n)$ | $O(n \log n)$ | $O(n \log n)$ | $O(n)$ | Yes | divide & conquer |

### 8.5 Counting operations empirically

```python
import random

def bubble_ops(a):
    a = a[:]; ops = 0
    for i in range(len(a) - 1):
        for j in range(len(a) - 1 - i):
            ops += 1
            if a[j] > a[j+1]:
                a[j], a[j+1] = a[j+1], a[j]
    return ops

# Total comparisons always equals n(n-1)/2 without early exit
for n in [10, 100, 1000]:
    print(f"n={n:>4}  ops={bubble_ops(random.sample(range(10*n), n)):>6}  formula={n*(n-1)//2:>6}")
```

**Output:** `n=  10  ops=    45  formula=    45`, `n= 100  ops=  4950  formula=  4950`, `n=1000  ops=499500  formula=499500`. Regardless of input values, the unflagged inner loop always performs the exact triangular sum $n(n-1)/2$.

---

## 9. Recursion and recurrence relations

### 9.1 Why recurrences?

For a **recursive** algorithm, the running time of a call depends on the running time of the smaller calls it makes. Writing that relationship down as an equation gives a **recurrence relation**.

### 9.2 Types of recursions

| Type | Example | Recurrence |
|---|---|---|
| **Linear** | Fibonacci numbers | $f(n) = f(n-1) + f(n-2)$ |
| **Divide & Conquer** | Binary search | $f(n) = f(n/2) + O(1)$ |

Linear recurrences reduce the size by *subtracting* ($n-1, n-2, ...$). Divide & conquer recurrences reduce by *dividing* ($n/2, n/3, ...$).

### 9.3 General form of a divide & conquer recurrence

$$T(x) = a_1 T(b_1 x + \varepsilon_1(x)) + a_2 T(b_2 x + \varepsilon_2(x)) + ... + a_k T(b_k x + \varepsilon_k(x)) + g(x) \qquad \text{for } x \ge x_0$$

- $a_i$: **how many** subproblems of type $i$ the algorithm makes (a positive constant).
- $b_i$: **the fraction** of the input each of those subproblems gets ($0 < b_i < 1$).
- $\varepsilon_i(x)$: a small "fudge" term (e.g. from rounding $\lfloor n/2 \rfloor$), negligible asymptotically.
- $g(x)$: **the extra work done at this level**, outside the recursive calls.

### 9.4 What is $g(n)$?

Split the recurrence into two parts:

- **(a)** the recursive calls themselves,
- **(b)** $g(n)$, everything else.

> $g(n)$ answers: **"Once the recursive calls (a) have returned their answers, what do I do with those answers, and how much time does that take?"** It is the *extra* time needed at that step.

### 9.5 Mapping binary search onto the general form

$T(N) = T(N/2) + C$:

| General form | Binary search |
|---|---|
| $a_1$ | $1$ (one recursive call) |
| $b_1$ | $1/2$ (half the input) |
| $\varepsilon_1(x)$ | $0$ |
| $g(n)$ | $C$, a constant |

**Why is $g(n)$ a constant?** The extra work at each step is just checking whether the target is $\ge$, $\le$, or $=$ the middle element, which takes constant time. So $g(n) = C$, matching the general divide-and-conquer form.

### 9.6 A more complicated example

$$T(N) = 9 \cdot T\left(\frac{N}{3}\right) + \frac{4}{3} \cdot T\left(\frac{5N}{6}\right) + 4N^3$$

Here there are two kinds of recursive calls ($a_1 = 9, b_1 = 1/3$ and $a_2 = 4/3, b_2 = 5/6$), plus extra work $g(N) = 4N^3$. The Akra-Bazzi method (next section) handles recurrences like this directly.

### 9.7 Examples of recurrences from real algorithms

```python
# Binary search:     T(n) = T(n/2) + O(1)          -> O(log n)
# Merge sort:        T(n) = 2T(n/2) + O(n)         -> O(n log n)
# Naive Fibonacci:   T(n) = T(n-1) + T(n-2) + O(1) -> O(phi^n) ~ O(1.618^n)
# Linear recursion:  T(n) = T(n-1) + O(1)          -> O(n)
```

---

## 10. Solving divide & conquer recurrences

### 10.1 Three ways to solve a recurrence

1. **Plug & Chug** (unrolling / repeated substitution)
2. **Master's theorem**
3. **Akra-Bazzi** (1996): the most general—**one formula for (almost) every divide & conquer recurrence**

> **Key takeaway:** Master's theorem only works for a restricted shape (equal subproblem sizes), while Akra-Bazzi works for nearly all divide & conquer recurrences with a single formula.

### 10.2 Method 1: Plug & Chug

Expand the recurrence repeatedly until you see the pattern.

For $T(n) = T(n-1) + n$, $T(0) = 0$:

$$T(n) = n + T(n-1) = n + (n-1) + T(n-2) = n + (n-1) + ... + 1 = \frac{n(n+1)}{2} \to O(n^2)$$

```python
def T(n):
    return 0 if n == 0 else n + T(n - 1)

print(T(100), 100*101//2)    # 5050 5050
```

### 10.3 Method 2: Master's theorem

For $T(n) = a \cdot T(n/b) + \Theta(n^d)$ with $a \ge 1, b > 1$:

| Case | Result |
|---|---|
| $a < b^d$ | $\Theta(n^d)$ |
| $a = b^d$ | $\Theta(n^d \log n)$ |
| $a > b^d$ | $\Theta(n^{\log_b a})$ |

Limitation: all subproblems must be the **same size** ($n/b$). It cannot handle $T(n) = 3T(n/3) + 4T(n/4) + n^2$. Akra-Bazzi can.

**Visual intuition — Recursion Tree for Merge Sort ($T(n) = 2T(n/2) + n$):**

```text
Level 0:            [n]                      work = n
                  /     \
Level 1:      [n/2]     [n/2]                work = n/2 + n/2 = n
              /   \     /   \
Level 2:   [n/4] [n/4] [n/4] [n/4]           work = 4 * (n/4) = n
             ...                             ...  (log2 n levels total)
Level k:   [1] [1] ... [1] (n leaves)        work = n * 1 = n
                                             -------------------------
                                             Total = n * log2(n) -> O(n log n)
```
This tree picture explains why balanced divide-and-conquer gives $O(n \log n)$: there are $\log_2 n$ levels and every level sums to $n$ work. Master's Theorem and Akra-Bazzi simply generalize whether the root ($g(n)$), the levels (balanced $\log n$), or the leaves ($n^p$) dominate!

### 10.4 Method 3: Akra-Bazzi

#### The formula

$$T(x) = \Theta\left( x^p \cdot \left( 1 + \int_1^x \frac{g(u)}{u^{p+1}} \, du \right) \right) \qquad \left(\text{equivalently } x^p + x^p \int_1^x \frac{g(u)}{u^{p+1}}\,du\right)$$

#### Reading the symbols

- $T(x)$: the **time complexity** we're solving for.
- $g(u)$: the extra-work term from the recurrence (Section 9.4). Because it is itself a time complexity, we can use its **simplest form** (constants and lower-order terms dropped).
- $p$: a constant found by solving:

$$a_1 b_1^p + a_2 b_2^p + ... + a_k b_k^p = 1 \qquad \text{i.e. } \sum_{i=1}^k a_i b_i^p = 1$$

#### Procedure (5 steps)

1. Identify $a_i$, $b_i$, and $g(x)$ in the recurrence.
2. Solve $\sum a_i b_i^p = 1$ for $p$.
3. Plug $p$ and $g$ into the integral.
4. Evaluate the integral (basic calculus).
5. Simplify using the rules of Section 3 (drop constants and smaller terms).

#### Why $O(1)$ for anything constant?

$O(c)$, $O(2k + c)$, etc. are all constants, so $O(1)$. If $g(x)$ is a constant, treat it as $1$ (or $c$): that's why binary search's $g$ is just a constant.

---

#### Example 0: Binary search $T(n) = T(n/2) + c$

- $a = 1$, $b = 1/2$, $g = c$.
- Solve $1 \cdot (1/2)^p = 1$ → **$p = 0$**.
- Integral: $\int_1^x \frac{c}{u}\,du = c \ln x$.
- $T(x) = \Theta(x^0 \cdot (1 + c \ln x)) = \Theta(\log x)$.

**Binary search is $O(\log n)$.**

---

#### Example 1: Merge sort $T(N) = 2T(N/2) + (N - 1)$

- $a_1 = 2$, $b_1 = 1/2$, $g(x) = x - 1$.
- Find $p$: $2 \cdot (1/2)^p = 1$ → $(1/2)^p = 1/2$ → **$p = 1$**.
- Substitute:

$$T(x) = \Theta\left( x + x \cdot \int_1^x \frac{u - 1}{u^2}\,du \right)$$

- Split the integrand: $\frac{u - 1}{u^2} = \frac{1}{u} - \frac{1}{u^2}$:

$$\int_1^x \left(\frac{1}{u} - \frac{1}{u^2}\right) du = \left[\ln u + \frac{1}{u}\right]_1^x = \left(\ln x + \frac{1}{x}\right) - (\ln 1 + 1) = \ln x + \frac{1}{x} - 1$$

- So:

$$T(x) = \Theta\left( x + x\left(\ln x + \frac{1}{x} - 1\right) \right) = \Theta(x + x \ln x + 1 - x) = \Theta(x \ln x + 1) = \Theta(x \log x)$$

**Merge sort on an array of size $N$ is $O(N \log N)$.**

*(Why $g = N - 1$? The merge step combines two sorted halves with at most $N - 1$ comparisons: that's the extra work after the recursive calls.)*

```python
def merge_sort(arr):
    if len(arr) <= 1:
        return arr
    mid = len(arr) // 2
    left = merge_sort(arr[:mid])        # T(n/2)
    right = merge_sort(arr[mid:])       # T(n/2)
    return merge(left, right)           # g(n) = O(n)

def merge(a, b):
    out, i, j = [], 0, 0
    while i < len(a) and j < len(b):    # at most len(a)+len(b)-1 comparisons
        if a[i] <= b[j]:
            out.append(a[i]); i += 1
        else:
            out.append(b[j]); j += 1
    out.extend(a[i:]); out.extend(b[j:])
    return out

print(merge_sort([5, 2, 9, 1, 5, 6]))   # [1, 2, 5, 5, 6, 9]
```

---

#### Example 2: $T(N) = 2T(N/2) + \frac{8}{9}T(3N/4) + N^2$

- $a_1 = 2, b_1 = 1/2$; $a_2 = 8/9, b_2 = 3/4$; $g(x) = x^2$.
- Find $p$: try $p = 2$:

$$2 \cdot \left(\frac{1}{2}\right)^2 + \frac{8}{9} \cdot \left(\frac{3}{4}\right)^2 = 2 \cdot \frac{1}{4} + \frac{8}{9} \cdot \frac{9}{16} = \frac{1}{2} + \frac{1}{2} = 1$$

so $\mathbf{p = 2}$.

- Substitute:

$$T(x) = \Theta\left( x^2 + x^2 \int_1^x \frac{u^2}{u^3}\,du \right) = \Theta\left( x^2 + x^2 \int_1^x \frac{1}{u}\,du \right) = \Theta(x^2 + x^2 \ln x)$$

- Drop the smaller term:

$$T(x) = \Theta(x^2 \log x)$$

---

#### Example 3 (when $p$ isn't a nice number): $T(x) = 3T(x/3) + 4T(x/4) + x^2$

Here $a_1 = 3, b_1 = 1/3$; $a_2 = 4, b_2 = 1/4$; $g = x^2$. We need $3(1/3)^p + 4(1/4)^p = 1$.

- **Try $p = 1$:** $3(1/3) + 4(1/4) = 1 + 1 = 2 > 1$, so **we need a larger $p$** (a smaller $b^p$, i.e. increase the exponent).
- **Try $p = 2$:** $3(1/9) + 4(1/16) = 1/3 + 1/4 = 7/12 < 1$.

So $p$ lies **between 1 and 2**, strictly **less than 2**. We don't need its exact value!

**Shortcut rule:** *when $p$ is less than the power of $g(x)$, the answer is $\Theta(g(x))$.* Here $g(x) = x^2$ has power 2 and $p < 2$, so:

$$T(x) = \Theta(x^2)$$

**Proof:**

$$T(x) = \Theta\left( x^p + x^p \int_1^x \frac{u^2}{u^{p+1}}\,du \right) = \Theta\left( x^p + x^p \int_1^x u^{1-p}\,du \right) = \Theta\left( x^p + x^p \cdot \frac{x^{2-p} - 1}{2-p} \right) = \Theta(x^p + x^2)$$

Because $p < 2$, $x^p$ grows more slowly than $x^2$ and is ignored → $\Theta(x^2)$.

#### Summary of the three outcomes

Let $g(x) = x^m$ (polynomial) and $p$ be the Akra-Bazzi exponent:

| Comparison | Result |
|---|---|
| $p < m$ | $\Theta(x^m)$ (the extra work dominates) |
| $p = m$ | $\Theta(x^m \log x)$ (balanced) |
| $p > m$ | $\Theta(x^p)$ (the recursion dominates) |

### 10.5 Python: find $p$ and evaluate Akra-Bazzi numerically

```python
import math

def find_p(terms, lo=-10.0, hi=10.0, iters=200):
    """
    terms = [(a1, b1), (a2, b2), ...] for T(x) = sum a_i T(b_i x) + g(x).
    Solves sum(a_i * b_i**p) = 1 by bisection (strictly decreasing in p since 0 < b_i < 1).
    """
    f = lambda p: sum(a * b**p for a, b in terms) - 1
    for _ in range(iters):
        mid = (lo + hi) / 2
        if f(mid) > 0:     # sum too big -> need larger p
            lo = mid
        else:
            hi = mid
    return (lo + hi) / 2

def simpson(fn, a, b, n=20000):
    # Numerical integration using Simpson's rule
    h = (b - a) / n
    s = fn(a) + fn(b)
    for i in range(1, n):
        s += fn(a + i*h) * (4 if i % 2 else 2)
    return s * h / 3

def akra_bazzi(terms, g, x):
    p = find_p(terms)
    integral = simpson(lambda u: g(u) / u**(p + 1), 1, x)
    return p, x**p * (1 + integral)

# Merge sort: 2T(x/2) + (x-1)
p, val = akra_bazzi([(2, 0.5)], lambda u: u - 1, 10**6)
print("merge sort    p =", round(p, 4), "  value / (x log x) =", val / (10**6 * math.log(10**6)))

# Example 2: 2T(x/2) + 8/9 T(3x/4) + x^2
p, val = akra_bazzi([(2, 0.5), (8/9, 0.75)], lambda u: u**2, 10**4)
print("example 2     p =", round(p, 4), "  value / (x^2 log x) =", val / (10**8 * math.log(10**4)))

# Example 3: 3T(x/3) + 4T(x/4) + x^2
p, val = akra_bazzi([(3, 1/3), (4, 1/4)], lambda u: u**2, 10**4)
print("example 3     p =", round(p, 4), "  value / x^2 =", val / 10**8)

# Binary search: T(x/2) + 1
p, val = akra_bazzi([(1, 0.5)], lambda u: 1, 10**6)
print("binary search p =", round(p, 4), "  value / log x =", val / math.log(10**6))
```

The printed ratios settle near constants, confirming $x \log x$, $x^2 \log x$, $x^2$, and $\log x$:

```text
merge sort     p = 1.0000   ratio = 0.842296    (val / (x ln x) -> constant)
example 2      p = 2.0000   ratio = 1.108727    (val / (x^2 ln x) -> constant)
example 3      p = 1.5605   ratio = 2.253052    (p < 2, so val / x^2 -> constant)
binary search  p = 0.0000   ratio = 2.051362    (val / ln x -> constant)
```
Notice how in Example 3, bisection finds $p \approx 1.5605$ (between $1$ and $2$, matching our manual estimate!), confirming $p < 2$ and $\Theta(x^2)$.

---

## 11. Solving linear recurrences

### 11.1 Homogeneous linear recurrences

**Form:**

$$f(n) = a_1 f(n-1) + a_2 f(n-2) + a_3 f(n-3) + ... + a_d f(n-d) \qquad \text{i.e. } f(n) = \sum_{i=1}^d a_i f(n-i)$$

where the $a_i$ are constants and **$d$ is the order** of the recurrence.

**Why "homogeneous"?** There is **no separate extra function** like $g(n)$; the recurrence is made only of the $f$ terms. *Example:* Fibonacci.

### 11.2 Worked example: Fibonacci $f(n) = f(n-1) + f(n-2)$

**Step 1: Guess a solution of the form $f(n) = \alpha^n$.** *(Why guess $\alpha^n$? Because shifting $n \to n-1$ multiplies $\alpha^n$ by a constant factor $\alpha^{-1}$, turning a recurrence into a simple polynomial equation.)*

$$\alpha^n = \alpha^{n-1} + \alpha^{n-2}$$

$$\alpha^n - \alpha^{n-1} - \alpha^{n-2} = 0$$

Divide by $\alpha^{n-2}$:

$$\alpha^2 - \alpha - 1 = 0 \qquad \text{(characteristic equation)}$$

**Step 2: Take the roots** with the quadratic formula $\frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$:

$$\alpha = \frac{1 \pm \sqrt{5}}{2}$$

$$\alpha_1 = \frac{1 + \sqrt{5}}{2} \approx 1.618, \qquad \alpha_2 = \frac{1 - \sqrt{5}}{2} \approx -0.618$$

**Step 3: Write the general solution.** If there are two roots, then:

$$f(n) = c_1 \alpha_1^n + c_2 \alpha_2^n$$

is a solution (any constants $c_1, c_2$ work). **General rule:** for as many roots as you have, take that many constants times the corresponding root to the power $n$ and add them. With three roots: $c_1 \alpha_1^n + c_2 \alpha_2^n + c_3 \alpha_3^n$.

**Step 4: Find the constants using the initial conditions.**

> **Fact:** **number of roots = number of initial values needed.** Two roots → you need two known values. For Fibonacci: $f(0) = 0$ and $f(1) = 1$.

$$f(0) = 0: \quad c_1 + c_2 = 0 \quad \to \quad c_1 = -c_2$$

$$f(1) = 1: \quad c_1 \frac{1+\sqrt{5}}{2} + c_2 \frac{1-\sqrt{5}}{2} = 1 \quad \to \quad c_1 \left[\frac{1+\sqrt{5}}{2} - \frac{1-\sqrt{5}}{2}\right] = c_1 \sqrt{5} = 1$$

$$c_1 = \frac{1}{\sqrt{5}}, \qquad c_2 = -\frac{1}{\sqrt{5}}$$

**Step 5: The closed form (Binet's formula):**

$$f(n) = \frac{1}{\sqrt{5}} \left[ \left(\frac{1+\sqrt{5}}{2}\right)^n - \left(\frac{1-\sqrt{5}}{2}\right)^n \right]$$

#### Getting the time complexity from this

1. $f(n) = \frac{1}{\sqrt{5}}[\varphi^n - \psi^n]$ with $\varphi = \frac{1+\sqrt{5}}{2} \approx 1.618$, $\psi = \frac{1-\sqrt{5}}{2} \approx -0.618$.
2. As $n \to \infty$, $|\psi| < 1$, so $\psi^n \to 0$.
3. By the rule "ignore the less dominant term", drop $\psi^n$.
4. Therefore the growth is **$O\left(\left(\frac{1+\sqrt{5}}{2}\right)^n\right) \approx O(1.618^n)$**.
5. $1.618...$ is the **golden ratio** ($\varphi$).

> **Why naive recursive Fibonacci hangs even for small $n$:** Binet's formula gives the *value* $F(n) \approx \varphi^n / \sqrt{5}$, and the running time $T(n) = T(n-1) + T(n-2) + O(1)$ has the *same characteristic equation*, so the number of recursive calls also grows like $\varphi^n$—exponential, which is very slow even for `fib(50)` (tens of billions of calls).

#### Python: four ways to compute Fibonacci

```python
import math, time
from functools import lru_cache

# 1) Naive recursion — exponential time O(phi^n), O(n) stack space
def fib_naive(n):
    if n < 2:
        return n
    return fib_naive(n - 1) + fib_naive(n - 2)

# 2) Closed form (Binet) — O(1) arithmetic, but floating-point errors for large n
def fib_formula(n):
    sqrt5 = math.sqrt(5)
    phi = (1 + sqrt5) / 2
    psi = (1 - sqrt5) / 2
    return round((phi**n - psi**n) / sqrt5)       # round(), not int(), to avoid truncation errors

# 3) Iterative — O(n) time, O(1) space
def fib_iter(n):
    a, b = 0, 1
    for _ in range(n):
        a, b = b, a + b
    return a

# 4) Memoisation (top-down DP) — O(n) time, O(n) space
@lru_cache(maxsize=None)
def fib_memo(n):
    return n if n < 2 else fib_memo(n - 1) + fib_memo(n - 2)

for n in [10, 20, 30]:
    t0 = time.perf_counter(); a = fib_naive(n);   t1 = time.perf_counter()
    b = fib_formula(n); c = fib_iter(n); d = fib_memo(n)
    print(n, a, b, c, d, f"naive took {t1 - t0:.3f}s")

# Formula starts to lose accuracy past n ~ 70 due to 64-bit float precision (~15-17 digits):
print("n=70:", fib_formula(70), fib_iter(70))
print("n=75:", fib_formula(75), fib_iter(75))
```

**Output & analysis:**
```text
n=70: 190392490709135 190392490709135    (still matches at 15 digits)
n=75: 2111485077978055 2111485077978050  (diverges by 5! 64-bit float ran out of precision)
```
Notice how `fib_naive(30)` is already noticeably slow (~2.7 million calls) while the others are instant, and `fib_naive(40)` takes minutes. Meanwhile `fib_formula` is $O(1)$ arithmetic steps, but IEEE-754 double-precision floats only store ~15–17 decimal digits accurately, so it breaks down past $n \approx 70$.

#### Counting the calls

```python
def fib_calls(n):
    """Returns (value, number_of_calls)."""
    if n < 2:
        return n, 1
    a, ca = fib_calls(n - 1)
    b, cb = fib_calls(n - 2)
    return a + b, ca + cb + 1

for n in [5, 10, 15, 20, 25]:
    print(f"n={n:>2}  calls={fib_calls(n)[1]}")
```

**Output:** `n=5 -> 15`, `n=10 -> 177`, `n=15 -> 1973`, `n=20 -> 21891`, `n=25 -> 242785` (every $+5$ on $n$ multiplies calls by $\varphi^5 \approx 11.09\times$!).

### 11.3 When roots are repeated

*Question: what if you don't get as many distinct roots as the order?*

**Example:** $f(n) = 2f(n-1) - f(n-2)$, with $f(0) = 0, f(1) = 1$.

$$\alpha^n = 2\alpha^{n-1} - \alpha^{n-2}$$

$$\alpha^2 - 2\alpha + 1 = 0 \quad \to \quad (\alpha - 1)^2 = 0 \quad \to \quad \alpha = 1 \quad \text{(double root)}$$

We expect two roots but get only one distinct value (repeated twice). The fix:

> **General rule:** if a root $\alpha$ is repeated $r$ times, then $\alpha^n,\; n\alpha^n,\; n^2\alpha^n,\; ...,\; n^{r-1}\alpha^n$ are **all** independent solutions of the recurrence.

*Intuition:* we need as many independent solutions as the order, so for a repeated root we manufacture the extra ones by multiplying by powers of $n$.

For the double root $\alpha = 1$:

$$f(n) = c_1 \cdot 1^n + c_2 \cdot n \cdot 1^n = c_1 + c_2 n$$

Use the initial conditions:

$$f(0) = 0 = c_1 \quad \to \quad c_1 = 0$$

$$f(1) = 1 = c_1 + c_2 \quad \to \quad c_2 = 1$$

So **$f(n) = n$**, and the time complexity is **$O(n)$**.

```python
def f(n):
    memo = {0: 0, 1: 1}
    for i in range(2, n + 1):
        memo[i] = 2*memo[i-1] - memo[i-2]
    return memo[n]

print([f(n) for n in range(8)])      # [0, 1, 2, 3, 4, 5, 6, 7] -> f(n) = n
```

### 11.4 Non-homogeneous linear recurrences

**Form:** the same as before, but with an extra function $g(n)$:

$$f(n) = a_1 f(n-1) + a_2 f(n-2) + ... + a_d f(n-d) + g(n)$$

When this extra function is present, the recurrence is **non-homogeneous**.

#### The 3-step method

1. **Replace $g(n)$ by $0$** and solve as usual → the **homogeneous solution** $f_h(n)$.
2. **Move $g(n)$ to one side**, and **guess a particular solution** $f_p(n)$ that looks like $g(n)$; substitute it to find the unknown coefficient(s).
3. **Add** the homogeneous and particular solutions, then use the initial condition(s) to find the remaining constants.

#### Worked Example A: $f(n) = 4f(n-1) + 3^n$, with $f(1) = 1$

**Step 1: homogeneous part** ($g = 0$): $f(n) = 4f(n-1)$.

$$\alpha^n = 4\alpha^{n-1} \quad \to \quad \alpha = 4 \quad \to \quad f_h(n) = c_1 \cdot 4^n$$

**Step 2: particular solution.** Rewrite as $f(n) - 4f(n-1) = 3^n$. Since $g(n) = 3^n$ is exponential, guess the same type: $f_p(n) = C \cdot 3^n$. Substitute:

$$C \cdot 3^n - 4C \cdot 3^{n-1} = 3^n$$

Divide by $3^{n-1}$:

$$3C - 4C = 3 \quad \to \quad -C = 3 \quad \to \quad C = -3$$

$$f_p(n) = -3 \cdot 3^n = -3^{n+1}$$

**Step 3: add them:**

$$f(n) = c_1 \cdot 4^n - 3^{n+1}$$

Use $f(1) = 1$: $4c_1 - 9 = 1$ → $c_1 = 5/2$:

$$f(n) = \frac{5}{2} \cdot 4^n - 3^{n+1} \quad \to \quad O(4^n)$$

```python
def f_rec(n):
    v = 1                      # f(1) = 1
    for i in range(2, n + 1):
        v = 4*v + 3**i
    return v

closed = lambda n: (5/2)*4**n - 3**(n+1)
print([f_rec(n) for n in range(1, 7)])       # [1, 13, 79, 397, 1831, 8053]
print([int(closed(n)) for n in range(1, 7)]) # [1, 13, 79, 397, 1831, 8053] (identical)
```

#### How to guess a particular solution

| If $g(n)$ is… | Guess $f_p(n)$ | Example |
|---|---|---|
| **Exponential** $c^n$ | $a \cdot c^n$ | $g = 3^n \to a \cdot 3^n$ |
| **Sum of exponentials** | one term for each | $g = 2^n + 3^n \to a \cdot 2^n + b \cdot 3^n$ |
| **Polynomial** of degree $k$ | a polynomial of the **same degree** with unknown coefficients | $g = n^2 - 1 \to a n^2 + b n + c$ |
| **Mixed** | combine the guesses | $g = 2^n + n \to a \cdot 2^n + (bn + c)$ |
| **Guess fails** (clashes with a homogeneous root) | multiply the guess by $n$ (then $n^2, ...$) | $a \cdot 2^n$ fails $\to (an + b) \cdot 2^n$ $\to$ if still failing, $(an^2 + bn + c) \cdot 2^n$ |

> **Rule when a guess fails:** If you guessed e.g. $a \cdot 2^n$ and it fails, try $(an + b) \cdot 2^n$. If this also fails (e.g. for a double root), increase the degree and keep trying.

#### Worked Example B (guess fails!): $f(n) = 2f(n-1) + 2^n$, with $f(0) = 1$

**Step 1: homogeneous part.** $f(n) = 2f(n-1)$ → $\alpha = 2$ → $f_h = c_1 \cdot 2^n$.

**Step 2: particular solution.** $g(n) = 2^n$, so first guess $f_p = a \cdot 2^n$:

$$a \cdot 2^n = 2 \cdot a \cdot 2^{n-1} + 2^n$$

$$a \cdot 2^n = a \cdot 2^n + 2^n \quad \to \quad a = a + 1 \qquad \text{(impossible)}$$

The guess fails because $2$ is **already a root** of the homogeneous equation (the guess is already a solution of the homogeneous part, so it cancels out and cannot match $g$). Apply the rule: multiply by $n$, so guess $f_p = (an + b) \cdot 2^n$:

$$(an + b)2^n = 2(a(n-1) + b)2^{n-1} + 2^n$$

$$(an + b)2^n = (a(n-1) + b)2^n + 2^n$$

$$an + b = an - a + b + 1 \quad \to \quad 0 = -a + 1 \quad \to \quad a = 1$$

($b$ cancels out: it's free, so discard $b$.)

So the particular solution is **$f_p(n) = n \cdot 2^n$**.

**Step 3: general solution.**

$$f(n) = c_1 \cdot 2^n + n \cdot 2^n$$

$$f(0) = 1 = c_1 + 0 \quad \to \quad c_1 = 1$$

$$f(n) = 2^n + n \cdot 2^n = (n + 1) \cdot 2^n$$

**Complexity = $O(n \cdot 2^n)$.**

```python
def g_rec(n):
    v = 1                       # f(0) = 1
    for i in range(1, n + 1):
        v = 2*v + 2**i
    return v

print([g_rec(n) for n in range(7)])               # [1, 4, 12, 32, 80, 192, 448]
print([(n + 1) * 2**n for n in range(7)])      # [1, 4, 12, 32, 80, 192, 448] (matches closed form)
```

#### Worked Example C (polynomial guess): $f(n) = 2f(n-1) + n$, $f(0) = 0$

- Homogeneous: $\alpha = 2$, $f_h = c \cdot 2^n$.
- $g(n) = n$ is degree 1 → guess $f_p = an + b$:

$$an + b = 2(a(n-1) + b) + n = 2an - 2a + 2b + n$$

- $n$-coefficient: $a = 2a + 1$ → $a = -1$
- constant term: $b = -2a + 2b$ → $b = 2a = -2$
- $f_p(n) = -n - 2$

- General: $f(n) = c \cdot 2^n - n - 2$. With $f(0) = 0$: $c - 2 = 0$ → $c = 2$.

$$f(n) = 2^{n+1} - n - 2 \quad \to \quad O(2^n)$$

### 11.5 Summary: solving linear recurrences

```text
HOMOGENEOUS:
  1. Replace f(n) by alpha^n -> characteristic equation (polynomial in alpha)
  2. Find the roots
  3. Distinct roots:   f(n) = sum c_i * alpha_i^n
     Root repeated r times:  alpha^n, n*alpha^n, ..., n^(r-1)*alpha^n
  4. #roots (counting repeats) = #initial conditions needed -> solve for c_i
  5. Ignore smaller terms -> complexity

NON-HOMOGENEOUS:
  1. Solve the homogeneous part (g = 0)
  2. Guess a particular solution shaped like g(n)  (multiply by n if it fails)
  3. Add both, use initial conditions for the constants
```

---

## 12. Space complexity of recursive programs

### 12.1 Why recursion is **not** $O(1)$ space

In recursion, **function calls are stored on the call stack**, and each active call takes memory. Therefore a recursive program does **not** have constant space complexity.

### 12.2 The recursion tree for `fib(4)`

```text
                       f(4)  [1]
                     /          \
              f(3) [2]          f(2) [7]
             /        \         /      \
        f(2) [3]    f(1) [6]  f(1) [8]  f(0) [9]
        /      \
   f(1) [4]  f(0) [5]
```

(The bracketed numbers are the order in which calls start.)

### 12.3 The key observation

**At any particular point in time, two function calls at the same level of the recursion tree are never in the stack together.**

*Why?* Take `f(2)` (call 3) and its sibling `f(1)` (call 6). The sibling call 6 does **not even begin** until call 3 has finished and returned. Similarly, calls 7, 8, 9 only execute **after** call 3's entire subtree has returned. So by the time call 7 runs, calls 2–6 have **already finished** and left the stack.

> **Trick to remember:** *only calls that are linked to each other (ancestor → descendant) can be on the stack at the same time*, because each caller **waits** for its callee to return, and that callee waits for its own callee, forming a **chain**.

*Example:* when call 7 executes, calls 2, 3, 4, 5, 6 are already finished (they're not linked to 7). Only `f(4)` (call 1) and `f(2)` (call 7) are on the stack. Calls like 1, 2, 3, 4 **can** be on the stack together because they're linked along one path.

### 12.4 Maximum stack usage

The deepest chain runs **from the root to a leaf**: the **longest root-to-leaf path**. That is the maximum number of calls that can simultaneously sit on the stack.

> **Space complexity of a recursive program = height of the recursion tree ($\times$ space per call)**

### 12.5 Fibonacci

For `fib(n)`, the longest chain is `f(n) → f(n-1) → f(n-2) → … → f(1)`, which has about $n$ calls. So:

$$\text{Auxiliary space of recursive Fibonacci} = O(n)$$

while the *time* is exponential, $O(\varphi^n)$. (Time = total number of nodes in the tree; space = the height of the tree.)

### 12.6 Other examples

| Recursive algorithm | Time | Stack space (tree height) |
|---|---|---|
| Naive Fibonacci | $O(\varphi^n)$ | $O(n)$ |
| Recursive binary search | $O(\log n)$ | $O(\log n)$ |
| Merge sort | $O(n \log n)$ | $O(\log n)$ for the stack ($+ O(n)$ for the merge buffer) |
| Linear recursion $f(n) = f(n-1)+c$ | $O(n)$ | $O(n)$ |

### 12.7 Demonstration in Python

```python
import sys

def fib_depth(n, depth=1, stats=None):
    """Tracks total calls vs the maximum recursion depth reached while computing fib(n)."""
    if stats is None:
        stats = {"max_depth": 0, "calls": 0}
    stats["calls"] += 1
    stats["max_depth"] = max(stats["max_depth"], depth)
    if n >= 2:
        fib_depth(n - 1, depth + 1, stats)
        fib_depth(n - 2, depth + 1, stats)
    return stats

for n in [5, 10, 15, 20]:
    s = fib_depth(n)
    print(f"n={n:>2}  calls={s['calls']:>6}  max stack depth={s['max_depth']}")

print("Python's default recursion limit:", sys.getrecursionlimit())
```

**Output & analysis:**
```text
n= 5  calls=    15  max stack depth=5
n=10  calls=   177  max stack depth=10
n=15  calls=  1973  max stack depth=15
n=20  calls= 21891  max stack depth=20
Python's default recursion limit: 1000
```
Compare the two columns: `calls` (time) blows up exponentially ($15 \to 21{,}891$), while `max stack depth` (space) equals $n$ exactly! Python caps recursion depth at `1000` frames by default precisely so runaway recursion cannot exhaust the process call stack. *(Note: some functional/compiled languages optimise **tail recursion**—where the recursive call is the very last operation—into $O(1)$ stack space, though Python intentionally does not perform tail-call elimination.)*

---

## 13. P, NP and NP-completeness

- **P (polynomial time):** problems that can be **solved** in polynomial time, e.g. $O(n)$, $O(n^2)$, $O(n \log n)$.
- **NP:** problems whose proposed solution can be **verified** in polynomial time. If someone hands you an answer, you can *check* it quickly, even if *finding* it might be hard.
- **NP-complete:** the "hardest" problems in NP. If you could solve **any one** of them in polynomial time, you could solve **every** problem in NP in polynomial time.
- Whether $P = NP$ is a famous open problem with a **one-million-dollar** prize (Clay Mathematics Institute).
- Many classic problems (e.g. subset-sum, travelling salesman decision version, Boolean satisfiability) are NP-complete. No polynomial-time algorithm is known for any of them.

```text
Assuming P != NP:
+----------------------------------------+
|  NP  (verifiable in poly time)         |
|   +-----------------+  +------------+  |
|   | P (solvable in  |  | NP-Complete|  |
|   |    poly time)   |  | (hardest)  |  |
|   +-----------------+  +------------+  |
+----------------------------------------+
```

Everything covered above (sorting, searching, Fibonacci via DP) is comfortably within P. Exponential-time algorithms like naive Fibonacci are slow, but that's because the *algorithm* is inefficient, not because the *problem* is hard.

```python
# Verifying is easy, finding is hard: Subset-Sum
from itertools import combinations

def verify(subset, target):          # O(n): polynomial -> verification is fast
    return sum(subset) == target

def find(nums, target):              # tries up to 2^n subsets -> exponential
    for r in range(len(nums) + 1):
        for combo in combinations(nums, r):
            if sum(combo) == target:
                return combo
    return None

nums = [3, 34, 4, 12, 5, 2]
ans = find(nums, 9)
print(ans, verify(ans, 9))           # (4, 5) True
```

---

## 14. Cheat sheet

### Rules

1. Worst case → Big-Oh
2. Large $n$ → look at $n \to \infty$
3. Drop constants
4. Drop lower-order terms
5. Time complexity ≠ time taken; it's about **growth**

### Order of growth

$$1 < \log n < n < n \log n < n^2 < n^3 < 2^n < n!$$

### Notations by limit of $\frac{f(n)}{g(n)}$ as $n \to \infty$

| Limit | Notation |
|---|---|
| $= 0$ | $f = o(g)$ |
| $< \infty$ | $f = O(g)$ |
| $0 < L < \infty$ | $f = \Theta(g)$ |
| $> 0$ | $f = \Omega(g)$ |
| $= \infty$ | $f = \omega(g)$ |

### Algorithms

| Algorithm | Time (best / avg / worst) | Aux. space |
|---|---|---|
| Linear search | $1 / n / n$ | $1$ |
| Binary search | $1 / \log n / \log n$ | $1$ (iterative) |
| Bubble sort | $n / n^2 / n^2$ | $1$ |
| Selection sort | $n^2 / n^2 / n^2$ | $1$ |
| Insertion sort | $n / n^2 / n^2$ | $1$ |
| Merge sort | $n \log n$ (all) | $n$ |
| Naive Fibonacci | $\varphi^n$ | $n$ (stack) |

### Recurrence toolbox

- **Akra-Bazzi:** $T(x) = \Theta\left(x^p\left(1 + \int_1^x \frac{g(u)}{u^{p+1}}\,du\right)\right)$ with $\sum a_i b_i^p = 1$
- **Shortcut:** if $g = x^m$ and $p < m \to \Theta(x^m)$; $p = m \to \Theta(x^m \log x)$; $p > m \to \Theta(x^p)$
- **Linear homogeneous:** characteristic equation → roots → $\sum c_i \alpha_i^n$ (repeated root: multiply by $n, n^2, ...$)
- **Non-homogeneous:** homogeneous solution + guessed particular solution
- **Recursion space:** height of the recursion tree

---

## 15. Practice problems with solutions

**Q1.** Simplify $T(n) = 7n^4 + 3n^2 \log n + 100n + 5$.  
**A:** The dominant term is $7n^4$; drop the coefficient → **$O(n^4)$**.

**Q2.** Is $n^2 = O(n^3)$? Is $n^2 = \Theta(n^3)$? Is $n^2 = o(n^3)$?  
**A:** $\lim \frac{n^2}{n^3} = 0$. So **yes** to $O$ and $o$; **no** to $\Theta$ (limit isn't positive).

**Q3.** Two machines run the same program; machine A takes 2 s and machine B takes 20 s on the same input. Do they have the same time complexity?  
**A:** **Yes.** Time complexity describes growth, not seconds.

**Q4.** What is the complexity of:

```python
for i in range(n):
    j = 1
    while j < n:
        j *= 2
```

**A:** Outer loop $n$ times $\times$ inner loop $\log n$ → **$O(n \log n)$**.

**Q5.** Solve $T(n) = 4T(n/2) + n$ with Akra-Bazzi.  
**A:** $4(1/2)^p = 1$ → $p = 2$. Plug into Akra-Bazzi:

$$T(n) = \Theta\left(n^2\left(1 + \int_1^n \frac{u}{u^3}\,du\right)\right) = \Theta\left(n^2\left(1 + \left[-\frac{1}{u}\right]_1^n\right)\right) = \Theta\left(n^2\left(2 - \frac{1}{n}\right)\right) = \mathbf{\Theta(n^2)}$$

**Q6.** Solve $T(n) = T(n/2) + n$.  
**A:** $1 \cdot (1/2)^p = 1$ → $p = 0$. Plug into Akra-Bazzi:

$$T(n) = \Theta\left(n^0\left(1 + \int_1^n \frac{u}{u^1}\,du\right)\right) = \Theta(1 + (n - 1)) = \mathbf{\Theta(n)}$$

**Q7.** Solve $f(n) = 5f(n-1) - 6f(n-2)$, $f(0) = 0$, $f(1) = 1$.  
**A:** Characteristic equation: $\alpha^2 - 5\alpha + 6 = (\alpha - 2)(\alpha - 3) = 0$ → $\alpha = 2, 3$.  
General form: $f(n) = c_1 2^n + c_2 3^n$. Initial conditions: $c_1 + c_2 = 0$ and $2c_1 + 3c_2 = 1$ → $c_2 = 1, c_1 = -1$.  
Closed form: $f(n) = 3^n - 2^n$ → **$O(3^n)$**.

**Q8.** What is the auxiliary space of recursive binary search? Of iterative binary search?  
**A:** Recursive: $O(\log n)$ (call stack depth equals recursion tree height). Iterative: $O(1)$ (only 3 pointer variables).

**Q9.** Selection sort vs insertion sort on an already sorted array: which is faster, and why?  
**A:** Insertion sort: $O(n)$ since the inner `while` check fails immediately and nothing shifts. Selection sort still takes $O(n^2)$ because it always scans the entire unsorted prefix to find the extreme element.

**Q10.** Why do we say $O(5)$ is $O(1)$?  
**A:** Constant factors don't scale with $n$ and are dropped: $5 \times 1 \to O(1)$.

**Q11.** Solve $f(n) = 3f(n-1) + 2 \cdot 3^n$, $f(0) = 1$.  
**A:** Homogeneous: $\alpha = 3$ → $f_h(n) = c \cdot 3^n$. Guessing $a \cdot 3^n$ clashes with $\alpha = 3$, so multiply by $n$ and try $f_p(n) = an \cdot 3^n$:

$$an \cdot 3^n = 3a(n-1) \cdot 3^{n-1} + 2 \cdot 3^n \quad \to \quad an = an - a + 2 \quad \to \quad a = 2$$

General form: $f(n) = c \cdot 3^n + 2n \cdot 3^n$. Using $f(0) = 1$ gives $c = 1$, so $f(n) = (2n + 1) \cdot 3^n$ → **$O(n \cdot 3^n)$**.

**Q12.** Solve the Section 9.6 recurrence $T(N) = 9T(N/3) + \frac{4}{3}T(5N/6) + 4N^3$.  
**A:** Find $p$ from $9(1/3)^p + \frac{4}{3}(5/6)^p = 1$:
- At $p = 3$: $9(1/27) + \frac{4}{3}(125/216) = \frac{1}{3} + \frac{125}{162} = \frac{179}{162} > 1$.
- At $p = 4$: $9(1/81) + \frac{4}{3}(625/1296) = \frac{1}{9} + \frac{625}{972} = \frac{733}{972} < 1$.  
So $3 < p < 4$ ($p \approx 3.175$). Since $p > m = 3$ ($g(N) = 4N^3$), the recursion dominates: **$\Theta(N^p) \approx \Theta(N^{3.175})$**.

---

### 15.1 Recurrence Exercises (Set 1)

**1.** $T(n) = 2T(n/2) + n^4$  
$2(1/2)^p = 1$ → $p = 1$. With $g(u) = u^4$:

$$T(n) = \Theta\left(n\left(1 + \int_1^n \frac{u^4}{u^2}\,du\right)\right) = \Theta\left(n\left(1 + \frac{n^3 - 1}{3}\right)\right) = \mathbf{\Theta(n^4)}$$

**2.** $T(n) = T(7n/10) + n$  
$(7/10)^p = 1$ → $p = 0$. With $g(u) = u$:

$$T(n) = \Theta\left(n^0\left(1 + \int_1^n \frac{u}{u^1}\,du\right)\right) = \Theta(1 + (n - 1)) = \mathbf{\Theta(n)}$$

**3.** $T(n) = 16T(n/4) + n^2$  
$16(1/4)^p = 1$ → $4^p = 16$ → $p = 2$. With $g(u) = u^2$:

$$T(n) = \Theta\left(n^2\left(1 + \int_1^n \frac{u^2}{u^3}\,du\right)\right) = \Theta(n^2(1 + \ln n)) = \mathbf{\Theta(n^2 \log n)}$$

**4.** $T(n) = 7T(n/3) + n^2$  
$7(1/3)^p = 1$ → $3^p = 7$ → $p = \log_3 7 \approx 1.771 < 2$. With $g(u) = u^2$:

$$T(n) = \Theta\left(n^p\left(1 + \int_1^n u^{1-p}\,du\right)\right) = \Theta\left(n^p\left(1 + \frac{n^{2-p} - 1}{2 - p}\right)\right) = \Theta(n^p + n^2) = \mathbf{\Theta(n^2)}$$

**5.** $T(n) = 7T(n/2) + n^2$  
$7(1/2)^p = 1$ → $2^p = 7$ → $p = \log_2 7 \approx 2.807 > 2$. With $g(u) = u^2$:

$$T(n) = \Theta\left(n^p\left(1 + \int_1^n u^{1-p}\,du\right)\right) = \Theta\left(n^p\left(1 + \frac{1 - n^{2-p}}{p - 2}\right)\right) = \mathbf{\Theta(n^{\log_2 7})}$$

**6.** $T(n) = 2T(n/4) + \sqrt{n}$  
$2(1/4)^p = 1$ → $4^p = 2$ → $p = 1/2$. With $g(u) = u^{1/2}$:

$$T(n) = \Theta\left(\sqrt{n}\left(1 + \int_1^n \frac{u^{1/2}}{u^{3/2}}\,du\right)\right) = \Theta(\sqrt{n}(1 + \ln n)) = \mathbf{\Theta(\sqrt{n} \log n)}$$

**7.** $T(n) = T(n-2) + n^2$  
Unrolling down by steps of $2$ (for even $n = 2m$, odd $n$ is analogous):

$$T(n) = n^2 + (n-2)^2 + (n-4)^2 + ... + \Theta(1) = \sum_{j=1}^{m} (2j)^2 + \Theta(1) = 4 \cdot \frac{m(m+1)(2m+1)}{6} = \frac{n^3}{6} + O(n^2) = \mathbf{\Theta(n^3)}$$

---

### 15.2 Recurrence Exercises (Set 2)

**1.** $T(n) = 4T(n/3) + n \lg n$  
$4(1/3)^p = 1$ → $p = \log_3 4 \approx 1.262$. Since $p > 1$, the integral $\int_1^n \frac{u \lg u}{u^{p+1}}\,du = \frac{1}{\ln 2}\int_1^n u^{-p}\ln u\,du$ converges to a constant ($\le \frac{1}{(p-1)^2 \ln 2}$):

$$T(n) = \Theta(n^p(1 + \Theta(1))) = \mathbf{\Theta(n^{\log_3 4})}$$

**2.** $T(n) = 3T(n/3) + n / \lg n$  
*(Master's theorem fails here because $n/\lg n$ is not polynomially smaller than $n^1$, so use Akra-Bazzi.)*  
$3(1/3)^p = 1$ → $p = 1$. Substitute $w = \ln u$ ($dw = du/u$):

$$\int_2^n \frac{u/\lg u}{u^2}\,du = \ln 2 \int_2^n \frac{du}{u \ln u} = \ln 2\,[\ln(\ln u)]_2^n = \Theta(\log \log n)$$

$$T(n) = \Theta(n(1 + \Theta(\log \log n))) = \mathbf{\Theta(n \log \log n)}$$

**3.** $T(n) = 4T(n/2) + n^2 \sqrt{n}$  
$4(1/2)^p = 1$ → $2^p = 4$ → $p = 2$. With $g(u) = u^{5/2}$:

$$T(n) = \Theta\left(n^2\left(1 + \int_1^n \frac{u^{5/2}}{u^3}\,du\right)\right) = \Theta\left(n^2\left(1 + 2(\sqrt{n} - 1)\right)\right) = \mathbf{\Theta(n^2 \sqrt{n})}$$

**4.** $T(n) = 3T(n/3 - 2) + n/2$  
The $-2$ is a bounded shift $\varepsilon(n) = -2$ (negligible under Akra-Bazzi). Solving $3(1/3)^p = 1$ gives $p = 1$, and $g(u) = u/2$:

$$T(n) = \Theta\left(n\left(1 + \int_1^n \frac{u/2}{u^2}\,du\right)\right) = \Theta\left(n\left(1 + \frac{1}{2}\ln n\right)\right) = \mathbf{\Theta(n \log n)}$$

**5.** $T(n) = 2T(n/2) + n / \lg n$  
$2(1/2)^p = 1$ → $p = 1$. Identical Akra-Bazzi integral to Problem 2:

$$\int_2^n \frac{u/\lg u}{u^2}\,du = \Theta(\log \log n) \quad \to \quad T(n) = \mathbf{\Theta(n \log \log n)}$$

**6.** $T(n) = T(n/2) + T(n/4) + T(n/8) + n$  
Solve $(1/2)^p + (1/4)^p + (1/8)^p = 1$. At $p = 1$: $\frac{1}{2} + \frac{1}{4} + \frac{1}{8} = \frac{7}{8} < 1$. Because the LHS strictly decreases as $p$ grows, we need a smaller $p$, so $p < 1$ ($p \approx 0.879$). With $g(u) = u$:

$$T(n) = \Theta\left(n^p\left(1 + \int_1^n u^{-p}\,du\right)\right) = \Theta\left(n^p + \frac{n - n^p}{1 - p}\right) = \mathbf{\Theta(n)}$$

**7.** $T(n) = T(n-1) + 1/n$  
Unrolling to $T(1)$ yields the harmonic number $H_n$:

$$T(n) = T(1) + \sum_{k=2}^n \frac{1}{k} = H_n + \Theta(1)$$

By the integral test:

$$\ln(n+1) = \int_1^{n+1}\frac{dx}{x} \le H_n \le 1 + \int_1^n\frac{dx}{x} = 1 + \ln n$$

Therefore, $T(n) = \mathbf{\Theta(\log n)}$.

**8.** $T(n) = T(n-1) + \lg n$  
Unrolling gives $T(n) = T(1) + \sum_{k=2}^n \lg k = \lg(n!) + \Theta(1)$.  
Upper bound: $\sum_{k=1}^n \lg k \le n \lg n$. Lower bound (keeping the top $n/2$ terms): $\sum_{k=\lceil n/2 \rceil}^n \lg k \ge \frac{n}{2} \lg(n/2) = \Omega(n \log n)$. Hence **$\Theta(n \log n)$**.

**9.** $T(n) = T(n-2) + 1/\lg n$  
Unrolling by steps of $2$ gives $T(n) = \Theta(1) + \sum_{k=1}^{\lfloor n/2 \rfloor - 1} \frac{1}{\lg(n - 2k)}$. Splitting the terms at $\sqrt{n}$: the first $\sqrt{n}$ small terms contribute $O(\sqrt{n})$, while the remaining $\sim n/2$ terms satisfy $\frac{1}{\lg n} \le \frac{1}{\lg(2j)} \le \frac{1}{\lg\sqrt{n}} = \frac{2}{\lg n}$:

$$\frac{n/2 - \sqrt{n}}{\lg n} \le T(n) \le \frac{n}{\lg n} + O(\sqrt{n})$$

Therefore, $T(n) = \mathbf{\Theta(n / \log n)}$.

**10.** $T(n) = \sqrt{n}\,T(\sqrt{n}) + n$  
Divide both sides by $n$ and define $S(n) = \frac{T(n)}{n}$:

$$S(n) = S(n^{1/2}) + 1 = S(n^{1/4}) + 2 = ... = S(n^{1/2^k}) + k$$

Stop at a constant base case: $n^{1/2^k} = 2$, so $2^k = \lg n$, which gives $k = \lg \lg n$. Thus $S(n) = \Theta(\log \log n)$, so $T(n) = n \cdot S(n) = \mathbf{\Theta(n \log \log n)}$.

---

### 15.3 Akra-Bazzi Exercises

For all four recurrences, $a = 2$ and $b = 1/4$, so $2(1/4)^p = 1$ → $4^p = 2$ → $p = 1/2$ (meaning $n^p = \sqrt{n}$):

**1.** $T(n) = 2T(n/4) + 1$

$$\int_1^n \frac{1}{u^{3/2}}\,du = \left[-2u^{-1/2}\right]_1^n = 2\left(1 - \frac{1}{\sqrt{n}}\right) \quad \to \quad T(n) = \Theta\left(\sqrt{n}\left(3 - \frac{2}{\sqrt{n}}\right)\right) = \mathbf{\Theta(\sqrt{n})}$$

**2.** $T(n) = 2T(n/4) + \sqrt{n}$

$$\int_1^n \frac{\sqrt{u}}{u^{3/2}}\,du = \int_1^n \frac{1}{u}\,du = \ln n \quad \to \quad T(n) = \Theta(\sqrt{n}(1 + \ln n)) = \mathbf{\Theta(\sqrt{n} \log n)}$$

**3.** $T(n) = 2T(n/4) + n$

$$\int_1^n \frac{u}{u^{3/2}}\,du = \int_1^n u^{-1/2}\,du = 2(\sqrt{n} - 1) \quad \to \quad T(n) = \Theta(\sqrt{n}(2\sqrt{n} - 1)) = \mathbf{\Theta(n)}$$

**4.** $T(n) = 2T(n/4) + n^2$

$$\int_1^n \frac{u^2}{u^{3/2}}\,du = \int_1^n u^{1/2}\,du = \frac{2}{3}(n^{3/2} - 1) \quad \to \quad T(n) = \Theta\left(\sqrt{n}\left(\frac{2}{3}n^{3/2} + \frac{1}{3}\right)\right) = \mathbf{\Theta(n^2)}$$
