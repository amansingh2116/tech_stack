# Recursion & Backtracking

> **Source:** https://www.youtube.com/playlist?list=PLKYEe2WisBTEY7eJBW7W-jbxlXCGb928P
https://www.youtube.com/watch?v=cNvZK0Wyoik
https://www.youtube.com/watch?v=TGT79h7e7tE
https://www.youtube.com/watch?v=ngCos392W4w
https://www.youtube.com/watch?v=L0NxT2i-LOY
https://www.youtube.com/watch?v=p9m2LHBW81M

---

## Table of Contents

0. [Roadmap](#0-roadmap)
1. [What is recursion?](#1-what-is-recursion)
2. [The five-step method for any recursive problem](#2-the-five-step-method-for-any-recursive-problem)
3. [Warm-up problems](#3-warm-up-problems)
4. [How recursion works: the call stack](#4-how-recursion-works-the-call-stack)
5. [Fibonacci: the rabbit problem and why naive recursion is slow](#5-fibonacci-the-rabbit-problem-and-why-naive-recursion-is-slow)
6. [Memoization and the space-time trade-off](#6-memoization-and-the-space-time-trade-off)
7. [Recursion on data structures](#7-recursion-on-data-structures)
8. [Harder recursive problems: grid paths, partitions, Hanoi](#8-harder-recursive-problems-grid-paths-partitions-hanoi)
9. [Analysing recursive code](#9-analysing-recursive-code)
10. [Backtracking: the idea](#10-backtracking-the-idea)
11. [The backtracking template](#11-the-backtracking-template)
12. [Subsets (LeetCode 78)](#12-subsets-leetcode-78)
13. [Permutations (LeetCode 46)](#13-permutations-leetcode-46)
14. [Combinations (LeetCode 77)](#14-combinations-leetcode-77)
15. [Combination Sum (LeetCode 39)](#15-combination-sum-leetcode-39)
16. [Letter Combinations of a Phone Number (LeetCode 17)](#16-letter-combinations-of-a-phone-number-leetcode-17)
17. [Generate Parentheses (LeetCode 22)](#17-generate-parentheses-leetcode-22)
18. [Word Search (LeetCode 79)](#18-word-search-leetcode-79)
19. [Jump Game II (LeetCode 45)](#19-jump-game-ii-leetcode-45)
20. [Word Search II (LeetCode 212)](#20-word-search-ii-leetcode-212)
21. [N-Queens I and II (LeetCode 51 and 52)](#21-n-queens-i-and-ii-leetcode-51-and-52)
22. [Complexity summary of backtracking problems](#22-complexity-summary-of-backtracking-problems)
23. [Cheat sheet](#23-cheat-sheet)
24. [Practice problems with solutions](#24-practice-problems-with-solutions)

---

## 0. Roadmap

**Recursion** is a way of solving a problem by letting a function call itself on a *smaller version* of the same problem. **Backtracking** is recursion used to *exhaustively explore choices*, undoing each choice after exploring it.

```text
Recursion  ──►  call stack, base case, recurrence  ──►  memoization (dynamic programming)
    │
    └────────►  Backtracking  =  recursion + "make a choice, explore, UNDO the choice"
                                  (subsets, permutations, N-Queens, word search ...)
```

How each topic is taught here: **intuition first → brute-force / simple version → optimisation → Python code with expected output → time and space complexity**.

> **Companion guides.** Recurrence relations such as $T(n) = T(n-1) + T(n-2) + O(1)$ and Akra-Bazzi are in the *Time & Space Complexity* guide. This guide uses their results.

---

## 1. What is recursion?

> **Recursion** is a technique where a function **calls itself**.

The benefit: you can solve a problem **without writing a loop**, by expressing it in terms of a smaller copy of itself.

**Recursion vs iteration (loops): when to use which?**

| | Recursion | Iteration (loops) |
|---|---|---|
| Code | Often shorter and closer to the maths | Usually longer for tree-like problems |
| Speed / memory | Function-call overhead; uses stack memory; can be very slow if subproblems repeat | Usually faster and uses $O(1)$ extra memory |
| Typical use | Trees, graphs, linked lists, divide and conquer, backtracking, DP | Simple counting and scanning |
| In interviews | **Asked a lot** to test problem solving | Expected too |
| In industry | Used where natural (trees, parsing); teams often prefer loops for simple work | Common default |

Every recursive function has two parts:

1. **Base case:** an input whose answer you already know, so no more recursion is needed. Without it the function calls itself forever (until Python raises `RecursionError`).
2. **Recursive case:** reduce the problem to a *smaller* instance of itself, call the function on it, and combine the result.

```python
def countdown(n):
    if n == 0:                 # base case
        print("liftoff")
        return
    print(n)
    countdown(n - 1)           # recursive case: smaller problem

countdown(3)
# 3
# 2
# 1
# liftoff
```

---

## 2. The five-step method for any recursive problem

Whenever you meet a recursive problem, follow these five steps.

| Step | What you do | Question to ask |
|---|---|---|
| **1. Simplest input** | Find the smallest input whose answer is obvious → this becomes the **base case** | "What is the easiest input I can solve with no work?" |
| **2. Try examples** | Work out a *sweep* of small examples that are close to each other; visualise them | "What are the answers for $n = 0, 1, 2, 3, ...$?" |
| **3. Relate bigger to smaller** | Look for how the answer for a larger input is built from the answer(s) for smaller inputs | "If I knew the answer for $n-1$, could I get $n$?" |
| **4. Generalise** | Write the relationship for an arbitrary input $k$ | "What is the formula for $f(k)$ in terms of smaller $f$?" |
| **5. Code** | Base case + recursive relation = the function | "Combine steps 1 and 4." |

> **The recursive leap of faith.** When you write the recursive call, *assume it already works* for the smaller input. To compute `sum_to(5)`, just assume `sum_to(4)` is correct and add $5$ to it. You do not need to unroll the entire recursion in your head; you only need (a) a correct base case and (b) a correct step that makes the problem smaller.

It is also fine to **come back and fix the base cases** after you find the general relationship (you will see this in the partitions problem, §8.2).

---

## 3. Warm-up problems

### 3.1 Multiplication without `*` (loop vs recursion)

Imagine Python has no multiplication operator. Multiplication is **repeated addition**: $4 \times 5 = 4 + 4 + 4 + 4 + 4$.

**Loop version:**

```python
def multiply_loop(a, b):
    result = 0
    for _ in range(b):       # b times
        result += a
    return result

print(multiply_loop(3, 4))   # 12
```

**Recursive version.** Break the problem down:

$$3 \times 4 = 3 + (3 \times 3) = 3 + 3 + (3 \times 2) = 3 + 3 + 3 + (3 \times 1)$$

- **Base case:** if $b = 0$ then $a \times 0 = 0$; if $b = 1$ then $a \times 1 = a$.
- **Recursive case:** $a \times b = a + a \times (b - 1)$ (for $b > 0$).

```python
def multiply(a, b):
    if b == 0:
        return 0                          # base case: multiplying by 0 gives 0
    if b == 1:
        return a                          # base case: multiplying by 1 gives a
    if b < 0:                             # handle negative b cleanly
        return -multiply(a, -b)
    return a + multiply(a, b - 1)         # smaller problem: b decreases by 1

print(multiply(5, 6), multiply(3, 4), multiply(7, 0), multiply(4, -3))
# 30 12 0 -12
```

**What happens inside `multiply(3, 4)`:** it goes *down* until the base case, then comes *back up* adding as it returns.

```text
multiply(3, 4)  = 3 + multiply(3, 3)
                         multiply(3, 3) = 3 + multiply(3, 2)
                                                multiply(3, 2) = 3 + multiply(3, 1)
                                                                       multiply(3, 1) = 3   <- base case

going back up:   3  ->  3 + 3 = 6  ->  3 + 6 = 9  ->  3 + 9 = 12
```

> **A return value always goes to whoever called the function.** The deepest call returns $3$ to the call above it, which adds its own $3$ and returns $6$ to *its* caller, and so on, until $12$ reaches the original caller. This "come down, hit the base case, go back up" is the fundamental shape of recursion.

### 3.2 Factorial

$n! = n \times (n-1) \times ... \times 1$, with $1! = 1$.

- Base case: $1! = 1$ (we also treat $0! = 1$).
- Recursive case: $n! = n \times (n-1)!$.

```python
def factorial(n):
    if n <= 1:                         # base case (covers 0 and 1)
        return 1
    return n * factorial(n - 1)

print(factorial(5))    # 120
print(factorial(10))   # 3628800
```

### 3.3 Sum of the first $n$ numbers (the five steps in action)

> Write `sum_to(n)` returning $1 + 2 + ... + n$.

1. **Simplest input:** $n = 0$ → answer $0$. That is the base case.
2. **Examples:** $0, 1, 3, 6, 10, 15$ for $n = 0, 1, 2, 3, 4, 5$. You can picture them as triangles of blocks, whose bottom row has $n$ blocks.
3. **Relate:** the triangle for $n = 5$ is the triangle for $n = 4$ plus one new bottom row of $5$ blocks: $15 = 10 + 5$.
4. **Generalise:** $\text{sum\_to}(k) = \text{sum\_to}(k-1) + k$.
5. **Code:**

```python
def sum_to(n):
    if n == 0:
        return 0
    return sum_to(n - 1) + n

print(sum_to(5))    # 15
print(sum_to(100))  # 5050
```

**Unrolling `sum_to(5)`** (you can do it, but with the leap of faith you rarely need to):

```text
sum_to(5) = sum_to(4) + 5
          = (sum_to(3) + 4) + 5
          = ((sum_to(2) + 3) + 4) + 5
          = (((sum_to(1) + 2) + 3) + 4) + 5
          = ((((sum_to(0) + 1) + 2) + 3) + 4) + 5     <- base case: sum_to(0) = 0
          = 15
```

### 3.4 Palindrome check

> Given a string, is it a palindrome (reads the same forwards and backwards)?

**Thinking:**

- Which strings are palindromes without looking? Any string of length **1**. Also the **empty string** (length $0$).
- Otherwise compare the **first and last characters**. If they differ → not a palindrome. If equal → remove both and check the middle part.

```text
"madam": m == m -> check "ada": a == a -> check "d" (length 1) -> palindrome
"abcda": a == a -> check "bcd": b != d -> NOT a palindrome
```

```python
def is_palindrome(text):
    if len(text) <= 1:                 # base case: "" or a single character
        return True
    if text[0] == text[-1]:            # first and last match -> check the middle
        return is_palindrome(text[1:-1])
    return False                       # mismatch -> not a palindrome

print(is_palindrome("madam"))     # True
print(is_palindrome("malayalam")) # True
print(is_palindrome("python"))    # False
print(is_palindrome("abba"))      # True   (even length)
```

> **Common bug:** if you only use `len(text) == 1` as the base case, the even-length palindrome `"abba"` crashes. After removing `a...a` and `b...b` you are left with the **empty string** `""`, which has no base case. The base case must be `len(text) <= 1`.
>
> **Optimisation note:** slicing `text[1:-1]` copies the string at every recursive call, which makes total work $n + (n-2) + (n-4) + ... = O(n^2)$ time and space. In interviews, pass two index pointers `(left, right)` instead so each step is $O(1)$ and total time drops to $O(n)$:
> ```python
> def is_palindrome_fast(text, left=0, right=None):
>     if right is None:
>         right = len(text) - 1
>     if left >= right:
>         return True
>     if text[left] != text[right]:
>         return False
>     return is_palindrome_fast(text, left + 1, right - 1)
> ```

### 3.5 Does the order of the print matter? (before vs after the recursive call)

Where you put work *relative to the recursive call* changes the behaviour:

```python
def print_down(n):
    if n == 0:
        return
    print(n)            # work BEFORE the recursive call
    print_down(n - 1)

def print_up(n):
    if n == 0:
        return
    print_up(n - 1)     # recurse first
    print(n)            # work AFTER the call returns

print_down(3)   # 3 2 1
print_up(3)     # 1 2 3
```

Work **before** the call happens on the way *down*; work **after** the call happens on the way *back up*. This is exactly how the linked-list-in-reverse trick works (§7.1), and how backtracking "undoes" choices (§10).

---

## 4. How recursion works: the call stack

### 4.1 Stack frames

Each time a function is called, the computer creates a **stack frame** (an area in memory) that stores:

- the function's **local variables** and parameters (e.g. `n = 4`),
- the **return address**, the place in the caller where execution continues after this call finishes.

Frames are pushed on top of a **stack** (last in, first out). The function that was called *last* finishes *first*; the one that was called first finishes last. If you had to implement a language with recursion, a stack is the data structure you would use. Real languages do.

### 4.2 Tracing `fib(4)`

Define $F(0) = 0,\ F(1) = 1,\ F(n) = F(n-1) + F(n-2)$.

```python
def fib(n):
    if n == 0:
        return 0           # base case
    if n == 1:
        return 1           # base case
    return fib(n - 1) + fib(n - 2)

print([fib(i) for i in range(10)])   # [0, 1, 1, 2, 3, 5, 8, 13, 21, 34]
```

**Recursion tree for `fib(4)`** (leaves are base cases and become numbers):

```text
                        fib(4)
                      /        \
                fib(3)          fib(2)
               /      \         /     \
          fib(2)    fib(1)   fib(1)  fib(0)
          /    \
     fib(1)  fib(0)

Replace leaves:  fib(1)=1, fib(0)=0     fib(2)=1+0=1    fib(3)=1+1=2    fib(4)=2+1=3
```

**The computer does not evaluate the whole tree at once.** Because `fib(n-1)` is written before `fib(n-2)`, it goes **depth-first, left to right**:

```text
Call stack over time (top of stack on the right)

[fib4]
[fib4, fib3]
[fib4, fib3, fib2]
[fib4, fib3, fib2, fib1]   fib1 is a base case -> returns 1 to fib2, frame popped
[fib4, fib3, fib2, fib0]   fib0 returns 0 -> fib2 now = 1+0 = 1, returns 1 to fib3
[fib4, fib3, fib1]         fib1 returns 1 -> fib3 = 1+1 = 2, returns 2 to fib4
[fib4, fib2]               ... fib2 is computed again (see §5), returns 1
fib4 = 2 + 1 = 3, returns 3
```

> **The placement of the recursive calls matters.** `fib(n-1)` is fully finished (including all its descendants) before `fib(n-2)` even starts.

### 4.3 Why a base case is essential

Without a base case the stack grows forever. Python protects itself:

```python
import sys

def broken(n):
    return broken(n + 1)         # no base case!

print(sys.getrecursionlimit())   # 1000 by default
try:
    broken(0)
except RecursionError as e:
    print("RecursionError:", e)  # maximum recursion depth exceeded
```

In languages like Java/C++ this crashes with a **stack overflow**. A very deep but *correct* recursion (e.g. `sum_to(100000)`) can also hit the limit; you can raise it with `sys.setrecursionlimit(...)`, or convert to a loop (§9.3).

### 4.4 Space used by recursion

All active calls sit on the stack at the same time, so the **space complexity of a recursive function is (stack depth) × (space per frame)**. The depth is the **height of the recursion tree** (the longest root-to-leaf path), because only calls on a single root-to-node path can be waiting at the same moment.

For `fib(n)` the longest path is `fib(n) -> fib(n-1) -> ... -> fib(1)`, so the depth is about $n$ and the space is $O(n)$ (even though the *time* is exponential, as the next section shows).

---

## 5. Fibonacci: the rabbit problem and why naive recursion is slow

### 5.1 The rabbit problem (where Fibonacci came from)

In the 15th century an Italian mathematician asked: *start with one newborn pair of rabbits (one male, one female) in a pen. Each pair produces one new male + female pair every month once it is one month old. No rabbit dies. How many pairs are there after a year?*

Count pairs month by month:

| Month | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | ... |
|---|---|---|---|---|---|---|---|---|---|
| Pairs | 1 | 1 | 2 | 3 | 5 | 8 | 13 | 21 | ... |

Each month the number of pairs = (pairs last month) + (pairs two months ago), because only the pairs that are at least one month old reproduce. That is the **Fibonacci** pattern. With this indexing ($\text{rabbits}(0) = \text{rabbits}(1) = 1$):

```python
def rabbits(m):
    if m == 0 or m == 1:
        return 1                         # base cases: we already know these
    return rabbits(m - 1) + rabbits(m - 2)

print(rabbits(4))     # 5
print(rabbits(12))    # 233   pairs after one year
print(rabbits(24))    # 75025 after two years
```

### 5.2 It looks simple, but it is extremely slow

```python
import time

def timed(n):
    start = time.time()
    value = rabbits(n)
    return value, round(time.time() - start, 2)

for n in [20, 25, 30, 32]:
    print(n, timed(n))
# each +1 in n costs about 1.6x more time: exponential growth
# rabbits(36) = 24157817 takes seconds; rabbits(48) would take hours
```

Every extra month multiplies the running time by roughly $1.6$. A web page that called this with $n = 500$ would never load.

### 5.3 Why? Repeated work

```text
                          fib(5)
                    /                \
              fib(4)                  fib(3)           <- fib(3) computed here ...
             /      \                /      \
        fib(3)      fib(2)       fib(2)    fib(1)
        /    \      /    \       /    \
    fib(2) fib(1) fib(1) fib(0) fib(1) fib(0)
    /   \
fib(1) fib(0)
```

To compute `fib(5)` the code computes `fib(3)` **twice**, `fib(2)` **three times**, and so on, redoing entire subtrees from scratch.

### 5.4 Time and space complexity

- At each level the number of calls roughly **doubles** (each call spawns two more): level $0$ has $2^0$ calls, level $1$ has $2^1$, level $2$ has $2^2$, ... and the tree has about $n$ levels, so the leaves number about $2^n$.
- **Time: $O(2^n)$.** (A tighter analysis gives $\Theta(\varphi^n)$ with $\varphi \approx 1.618$; see the complexity guide, §11. Either way it is **exponential**.)
- **Space: $O(n)$**, the height of the recursion tree.

For $n = 100$, $2^{100} \approx 1.27 \times 10^{30}$ operations: it would never finish.

**Counting the calls to see it:**

```python
def fib_calls(n):
    """returns (value, number_of_calls)"""
    if n < 2:
        return n, 1
    a, ca = fib_calls(n - 1)
    b, cb = fib_calls(n - 2)
    return a + b, ca + cb + 1

for n in [5, 10, 15, 20, 25]:
    print(f"n={n:>2}: naive calls = {fib_calls(n)[1]}")
```

**Output & comparison vs memoization:**
```text
n= 5: naive calls =     15   (memoised:  9 calls)
n=10: naive calls =    177   (memoised: 19 calls)
n=15: naive calls =   1973   (memoised: 29 calls)
n=20: naive calls =  21891   (memoised: 39 calls)
n=25: naive calls = 242785   (memoised: 49 calls)
```
Every $+5$ on $n$ multiplies naive calls by $\sim 11.1\times$ ($\varphi^5$), whereas memoisation grows linearly ($2n - 1$ calls)!

```text
Calls
  ^           | Naive O(2^n)   (n=25 -> 242,785 calls)
  |          /
  |         /
  |       /
  |     /
  |   /      . - '  Memoised O(n)  (n=25 -> 49 calls)
  | /   . - '
  +------------------------> n
```

---

## 6. Memoization and the space-time trade-off

### 6.1 The idea

If we have already computed `fib(3)`, why compute it again? **Store results the first time (a cache), and reuse them.** This is called **memoization**. It is the first step into **dynamic programming (DP)**.

> **Space-time trade-off:** we use **more memory** (store results) to use **much less time**. Sometimes you accept extra space to avoid an unusable running time.

### 6.2 Memoised code (dictionary cache)

The base case becomes: *"if the answer is already in the dictionary, return it."*

```python
def rabbits_memo(m, memo=None):
    if memo is None:
        memo = {0: 1, 1: 1}                  # known answers (the base cases)
    if m in memo:                            # already computed -> reuse
        return memo[m]
    memo[m] = rabbits_memo(m - 1, memo) + rabbits_memo(m - 2, memo)   # compute ONCE, store
    return memo[m]

print(rabbits_memo(12))     # 233
print(rabbits_memo(48))     # 7778742049   (instant)
print(rabbits_memo(500) > 10**100)   # True (instant; a 105-digit number)
```

> **Common pitfalls:**
> 1. Forgetting to **pass the dictionary into the recursive calls** (or re-creating it inside every call) means the cache is never shared and the code stays exponential.
> 2. Never write `def f(m, memo={0: 1, 1: 1}):` in Python—mutable default arguments are created **once** when the function is defined and shared across unrelated calls. Always use `memo=None` and initialise inside the `if memo is None:` block.

**Why is it fast now?** Each value from $0$ to $n$ is computed exactly **once**; every other request is a dictionary lookup. The tree collapses into a single chain:

```text
fib(5) -> fib(4) -> fib(3) -> fib(2) -> fib(1)   (computed once each, then reused)
```

- **Time: $O(n)$**, **Space: $O(n)$** (cache plus recursion stack).

### 6.3 Python's built-in cache

```python
from functools import lru_cache

@lru_cache(maxsize=None)
def fib_cached(n):
    if n < 2:
        return n
    return fib_cached(n - 1) + fib_cached(n - 2)

print(fib_cached(100))   # 354224848179261915075
```

### 6.4 Iterative (bottom-up) alternatives

Instead of recursing from the top, build up from the base cases ("tabulation"). It uses no recursion stack and can be made $O(1)$ space.

```python
def fib_table(n):
    if n < 2:
        return n
    dp = [0] * (n + 1)
    dp[1] = 1
    for i in range(2, n + 1):
        dp[i] = dp[i - 1] + dp[i - 2]
    return dp[n]                      # O(n) time, O(n) space

def fib_two_vars(n):
    a, b = 0, 1
    for _ in range(n):
        a, b = b, a + b
    return a                          # O(n) time, O(1) space

print(fib_table(50), fib_two_vars(50))   # 12586269025 12586269025
```

| Approach | Time | Space |
|---|---|---|
| Naive recursion | $O(2^n)$ | $O(n)$ stack |
| Memoised recursion | $O(n)$ | $O(n)$ |
| Table (bottom-up) | $O(n)$ | $O(n)$ |
| Two variables | $O(n)$ | $O(1)$ |

> **When does memoization help?** Only when the recursion has **overlapping subproblems** (the same arguments are requested many times), as in Fibonacci. In backtracking problems such as subsets or permutations every path is genuinely different, so memoization does not help; you must enumerate everything.

---

## 7. Recursion on data structures

Linked lists, trees and graphs are **recursive data structures**: a node points to other nodes that are themselves (smaller) lists/trees. A base case appears naturally at the end: `None`.

### 7.1 Printing a linked list in reverse

```text
head -> 1 -> 3 -> 4 -> 7 -> None          we want to print: 7 4 3 1
```

We are only given the head, so we must *start* at the front, but we want to print the *last* node first. Trick: **do the printing after the recursive call returns** (work on the way back up, §3.5).

1. Base case: if the node is `None`, return (nothing to print).
2. Recursively process `node.next` first.
3. Then print the current node.

```text
reverse(1)              node = 1: first go to the next node
  reverse(3)            node = 3
    reverse(4)          node = 4
      reverse(7)        node = 7
        reverse(None)   base case: return
      print 7           <- unwinding: 7 prints first
    print 4
  print 3
print 1
```

```python
class Node:
    def __init__(self, val, next=None):
        self.val = val
        self.next = next

def print_reverse(node):
    if node is None:                 # base case: end of list
        return
    print_reverse(node.next)         # handle the rest of the list first
    print(node.val, end=" ")         # then print myself

head = Node(1, Node(3, Node(4, Node(7))))
print_reverse(head)    # 7 4 3 1
print()
```

- **Time $O(n)$** (visit each node once).
- **Space $O(n)$**: $n + 1$ frames are on the stack at the deepest point (the call stack is the "memory" of nodes yet to be printed).

### 7.2 Trees

A tree node has a left and right child; leaves have `None` children (base cases). Recursion mirrors the structure:

```python
class TreeNode:
    def __init__(self, val, left=None, right=None):
        self.val, self.left, self.right = val, left, right

def height(node):
    if node is None:
        return 0
    return 1 + max(height(node.left), height(node.right))

def inorder(node, out):
    if node is None:
        return
    inorder(node.left, out)
    out.append(node.val)
    inorder(node.right, out)

#        4
#       / \
#      2   6
#     / \
#    1   3
root = TreeNode(4, TreeNode(2, TreeNode(1), TreeNode(3)), TreeNode(6))
res = []
inorder(root, res)
print(height(root), res)    # 3 [1, 2, 3, 4, 6]
```

For a tree with $n$ nodes each function above is $O(n)$ time and $O(h)$ space where $h$ is the height. Graph search (DFS) is the same idea plus a `visited` set. **Backtracking is a depth-first search over a tree of choices** (§10).

---

## 8. Harder recursive problems: grid paths, partitions, Hanoi

These three use the five-step method (§2) on problems that are not obvious at first.

### 8.1 Unique paths in an $n \times m$ grid

> Count the paths from the top-left to the bottom-right corner of an $n \times m$ grid, moving only **down or right** one step at a time.

**Examples:** a $2 \times 4$ grid has $4$ paths; a $3 \times 3$ grid has $6$.

1. **Simplest input.** A $1 \times 1$ grid has exactly $1$ path. More generally, if either dimension is $1$ there is a single straight line of moves, so **one path**. Base case: `n == 1 or m == 1 → 1`.
2. **Examples** (close to each other): $\text{paths}(2,2) = 2,\ (2,3) = 3,\ (3,2) = 3,\ (3,3) = 6,\ (3,4) = 10$.
3. **Relate.** Every path to the bottom-right corner arrives from **either the cell above or the cell to the left**:
   - each path in the $(n-1) \times m$ grid extends with one **down** move;
   - each path in the $n \times (m-1)$ grid extends with one **right** move.
   These two groups are disjoint and cover everything. Check: $\text{paths}(3,3) = \text{paths}(2,3) + \text{paths}(3,2) = 3 + 3 = 6$, and $\text{paths}(3,4) = \text{paths}(2,4) + \text{paths}(3,3) = 4 + 6 = 10$.

Visualising the path counts in a $3 \times 4$ grid (each cell = top + left):

```text
  1    1    1    1     <- row 1: only 1 way (go straight right)
  1    2    3    4     <- cell (2,3) = 1 + 2 = 3
  1    3    6   10     <- cell (3,4) = 4 + 6 = 10
```
4. **Generalise:** 

$$\text{paths}(n, m) = \text{paths}(n-1, m) + \text{paths}(n, m-1).$$

5. **Code:**

```python
def paths(n, m):
    if n == 1 or m == 1:
        return 1
    return paths(n - 1, m) + paths(n, m - 1)

print(paths(2, 4), paths(3, 3), paths(3, 4))   # 4 6 10
```

This recursion has the same problem as Fibonacci: overlapping subproblems. **Memoise it** and it becomes $O(n \cdot m)$:

```python
from functools import lru_cache
from math import comb

@lru_cache(maxsize=None)
def paths_memo(n, m):
    if n == 1 or m == 1:
        return 1
    return paths_memo(n - 1, m) + paths_memo(n, m - 1)

print(paths_memo(18, 18))                      # 2333606220
print(paths_memo(18, 18) == comb(34, 17))      # True: closed form C(n+m-2, n-1)
```

(A closed form exists: you make $n-1$ downs and $m-1$ rights in some order, so $\binom{n+m-2}{n-1}$ paths. Notice the recursion *is* Pascal's rule.)

### 8.2 Counting partitions

> `count_partitions(n, m)`: in how many ways can the integer $n$ be written as a sum of positive integers, each **at most $m$**, where order does not matter?

**Example:** $n = 6,\ m = 4$ has $9$ partitions:

```text
4+2, 4+1+1, 3+3, 3+2+1, 3+1+1+1, 2+2+2, 2+2+1+1, 2+1+1+1+1, 1+1+1+1+1+1
```

And $n = 5,\ m = 5$ has $7$: `5, 4+1, 3+2, 3+1+1, 2+2+1, 2+1+1+1, 1+1+1+1+1`.

**Step 1: simplest inputs (base cases).**

- $n = 0$: there is exactly **one** way to make $0$: use no parts at all. So `count(0, m) = 1` for any $m$.
- $m = 0$ with $n > 0$: no parts are allowed, so there are **zero** ways.

**Step 3: the key observation.** Split all partitions of $n$ (parts $\le m$) into two **disjoint** groups:

1. **Partitions that do not use $m$ at all.** Their parts are $\le m-1$, so they are exactly the partitions of $n$ with parts up to $m-1$: `count(n, m-1)`.
2. **Partitions that use $m$ at least once.** Remove one copy of $m$; what remains is a partition of $n - m$ with parts up to $m$. Adding $m$ back to each such partition recovers a partition in this group (a one-to-one correspondence): `count(n-m, m)`.

**Verification on $(7, 4)$:** the $8$ partitions of $7$ using parts $\le 3$ all appear among the $11$ partitions with parts $\le 4$; the remaining $3$ all contain a $4$, namely $4+3$, $4+2+1$, $4+1+1+1$, which is exactly `count(7-4, 4) = count(3, 4) = 3`.

**Recursion tree for `count_partitions(4, 3)`:**

```text
                     (4, 3)                    -> 4 total
               /                \
         use 3 /                  \ skip 3
           (1, 3)                (4, 2)
          /      \              /      \
      (-2,3)=0  (1,2)       (2,2)      (4,1)
                /   \       /   \      /   \
           (-1,2)=0 (1,1) (0,2)=1 (2,1) (3,1) (4,0)=0
                     |             |     |
                   (0,1)=1       (0,1)=1 (0,1)=1
```
Each `= 1` leaf corresponds to one valid partition: `(3+1)`, `(2+2)`, `(2+1+1)`, and `(1+1+1+1)`.

**Step 4: generalise**

$$\text{count}(n, m) = \text{count}(n - m, m) + \text{count}(n, m - 1).$$

**Step 5: code.** The call `count(n-m, m)` can have a **negative** first argument when $m > n$, so we add that as a base case (we fix the base cases *after* finding the recurrence, as noted in §2):

```python
def count_partitions(n, m):
    if n == 0:
        return 1                  # exactly one way: use no parts
    if n < 0 or m == 0:
        return 0                  # overshot, or no parts available
    # either use at least one m, or never use m
    return count_partitions(n - m, m) + count_partitions(n, m - 1)

print(count_partitions(6, 4))     # 9
print(count_partitions(5, 5))     # 7
print(count_partitions(7, 4))     # 11
print(count_partitions(9, 5))     # 23
```

Four lines of code for a problem that looks intimidating. (Like Fibonacci, it benefits from memoisation for big inputs.)

### 8.3 Tower of Hanoi

> Move $n$ disks from peg A to peg C using peg B as a helper. Only one disk moves at a time and a larger disk may never sit on a smaller one.

**Leap of faith:** to move $n$ disks, (1) move the top $n-1$ disks to B (assume the function can do it), (2) move the largest disk to C, (3) move the $n-1$ disks from B to C. Base case: $0$ disks → nothing to do.

```text
Start:         Step 1 (n-1 to B):   Step 2 (big to C):   Step 3 (n-1 to C):
  |   |   |      |    |    |          |    |    |          |   |    |
 [1]  |   |      |    |    |          |    |    |          |   |   [1]
 [2]  |   |      |   [1]   |          |   [1]   |          |   |   [2]
[===] |   |    [===] [2]   |          |   [2] [===]        |   |  [===]
  A   B   C      A    B    C          A    B    C          A   B    C
```

```python
def hanoi(n, src, dst, aux, moves):
    if n == 0:
        return
    hanoi(n - 1, src, aux, dst, moves)     # park n-1 disks on the helper peg
    moves.append((src, dst))               # move the biggest disk
    hanoi(n - 1, aux, dst, src, moves)     # bring the n-1 disks on top of it

m = []
hanoi(3, "A", "C", "B", m)
print(len(m), m)
# 7 [('A','C'), ('A','B'), ('C','B'), ('A','C'), ('B','A'), ('B','C'), ('A','C')]
```

Moves: $T(n) = 2T(n-1) + 1 \to T(n) = 2^n - 1$ (exponential: $64$ disks would take $2^{64}-1$ moves).

---

## 9. Analysing recursive code

### 9.1 Time: count calls × work per call

Write a recurrence for the running time, then solve it (see the complexity guide). Common cases:

| Recurrence | Example | Time |
|---|---|---|
| $T(n) = T(n-1) + O(1)$ | factorial, `sum_to`, reverse a list | $O(n)$ |
| $T(n) = T(n-1) + O(n)$ | sum of $n + (n-1) + ...$ | $O(n^2)$ |
| $T(n) = T(n/2) + O(1)$ | binary search, fast power | $O(\log n)$ |
| $T(n) = 2T(n/2) + O(n)$ | merge sort | $O(n \log n)$ |
| $T(n) = 2T(n-1) + O(1)$ | Tower of Hanoi, subsets | $O(2^n)$ |
| $T(n) = T(n-1) + T(n-2) + O(1)$ | naive Fibonacci | $O(\varphi^n) \approx O(1.618^n)$ |
| $T(n) = n \cdot T(n-1)$ | permutations | $O(n!)$ |

**Recursion-tree rule of thumb:** if every call makes $b$ recursive calls and the depth is $d$, there are about $b^d$ calls.

### 9.2 Space: the height of the recursion tree

$$\text{space} \approx (\text{maximum depth of recursion}) \times (\text{space per frame}) + (\text{extra data you keep, such as a memo table})$$

For `fib(n)` the depth is $n$ → $O(n)$. For reversing a list of $n$ nodes it is $n + 1$ → $O(n)$. For binary-search recursion it is $\log n$.

### 9.3 Turning recursion into iteration

Anything recursive can be written with a loop and an **explicit stack** (the thing the language otherwise manages for you). Useful when the depth would exceed Python's limit.

```python
def print_reverse_iterative(head):
    stack = []
    node = head
    while node:                       # "go down": push everything
        stack.append(node.val)
        node = node.next
    while stack:                      # "come back up": pop in reverse order
        print(stack.pop(), end=" ")
    print()

print_reverse_iterative(head)         # 7 4 3 1
```

### 9.4 Tail recursion

A call is a **tail call** if nothing is left to do after it returns (e.g. `return f(n - 1, acc * n)`). Some languages optimise this into a loop; **Python does not**, so deep tail recursion still hits the recursion limit in Python.

### 9.5 Common mistakes checklist

- Forgetting the base case (or a base case that is never reached: the argument must get *closer* to it).
- Too few base cases (e.g. `"abba"` and the empty string).
- Not returning the recursive result (`f(n-1)` instead of `return f(n-1)`).
- Recomputing overlapping subproblems (add memoisation).
- Sharing mutable state incorrectly (lists passed by reference, see §11).

---

## 10. Backtracking: the idea

### 10.1 Definition

> **Backtracking** is a problem-solving technique where you explore possible paths to a solution **step by step**. When you reach a dead end (or a complete answer), you **backtrack**: you **undo your last step** and try something else.

**The maze analogy:** you walk down a corridor, take a turn and hit a dead end. You walk back to the previous junction, pick a different turn, and repeat. Eventually you find the exit, or you have tried everything.

It is called **recursive backtracking** because:

- the function is **recursive** (each call handles the next decision), and
- after the recursive call returns, we **undo** the decision we made so the state is exactly as before and we can try the next option.

It is an **exhaustive search**, i.e. a *brute-force* technique that is made smarter by **pruning** (abandoning a path the moment it cannot lead to a valid answer).

### 10.2 Think of it as a decision tree

Visualise every backtracking problem as a **tree of decisions**:

- the **root** is the starting state (nothing chosen yet),
- each **level** is one decision point,
- each **branch** is one option at that decision,
- each **leaf** (or sometimes any node) is a finished candidate answer.

The computer walks this tree with **depth-first search (DFS)**: go as deep as possible, then step back up, then go down the next branch.

```text
decision 1:  take 1 or skip 1?
                 /        \
decision 2:  take 2?    take 2?          ... and so on
```

### 10.3 When do you use backtracking?

Use it when the problem says **"all"**: *generate all subsets / all permutations / all valid arrangements / all combinations that sum to $k$ / does any path exist...* Any time you must **enumerate every possibility** (possibly with constraints).

| You are asked for... | Use |
|---|---|
| **All** solutions / every combination / count of all valid arrangements | **Backtracking** |
| **One optimal** answer (min/max) with overlapping subproblems | Dynamic programming |
| **One optimal** answer with a provably safe local choice | Greedy |
| A single feasible solution to a constrained puzzle (Sudoku, N-Queens) | Backtracking (stop at the first hit) |

Backtracking has a very high time complexity (often $2^n$ or $n!$), so only use it when you really need *every* possibility.

### 10.4 Plain recursion vs backtracking

In plain recursion (e.g. factorial) you only pass information **down** and combine results **up**. In backtracking you **mutate shared state** (the current path) before the recursive call, and **restore** it afterwards.

```text
choose  ->  explore (recurse)  ->  un-choose
 append       backtrack(...)        pop
```

---

## 11. The backtracking template

### 11.1 The four components

Every backtracking problem breaks into the same four parts. Decide them *before* writing code:

| Component | Question | Example (subsets) |
|---|---|---|
| **1. Base case** | When is the current path a complete answer (or a dead end)? | index reached the end of the array |
| **2. Choices** | What options do I have at this step? | include `nums[i]` or skip it |
| **3. Constraints** | Which choices are not allowed? (prune early) | none; (for permutations: number already used) |
| **4. Backtrack step** | How do I undo the choice? | `path.pop()` |

### 11.2 The universal template

```python
def solve(nums):
    res = []          # all complete answers (what we return)
    path = []         # the current partial answer (changed and restored)

    def backtrack(state):
        if is_complete(state):                 # 1. base case
            res.append(path[:])                #    save a COPY (snapshot)
            return
        for choice in choices(state):          # 2. choices
            if not is_valid(choice):           # 3. constraint -> prune
                continue
            path.append(choice)                # CHOOSE
            backtrack(next_state(state, choice))  # EXPLORE
            path.pop()                         # UN-CHOOSE (the backtracking step)

    backtrack(initial_state)
    return res
```

There are **two common styles** for the choices:

- **Include / exclude (binary decision per element):** two recursive calls per index (`take it`, `skip it`).
- **Loop over candidates:** a `for` loop tries every allowed next element.

### 11.3 Why `path[:]` (a copy) and not `path`?

`path` is **one list object that keeps changing**. If you store `res.append(path)` you store a *reference to the same list*; by the end of the search it has been popped back to `[]`, so `res` would contain many empty lists. You want a **snapshot**: `path[:]`, `list(path)` or `path.copy()`.

```python
res, path = [], []
path.append(1); res.append(path)          # BUG: reference
path.pop()
print(res)                                # [[]]   <- the saved answer vanished

res, path = [], []
path.append(1); res.append(path[:])       # snapshot
path.pop()
print(res)                                # [[1]]
```

### 11.4 Why undo? (state restoration)

After exploring the branch "I picked 3", we must return to the situation *before* picking 3 so that the next branch ("I did not pick 3" or "I pick a different number") starts from a **clean state**. Because we share one `path` list across the whole search, the undo (`pop`) is what makes sharing safe, and it keeps memory low (one list instead of one copy per node).

---

## 12. Subsets (LeetCode 78)

> Given an integer array `nums` of **unique** elements, return **all possible subsets** (the power set). The result must not contain duplicate subsets; any order is fine.

**Example:** `[1, 2, 3]` → `[[], [1], [2], [1,2], [3], [1,3], [2,3], [1,2,3]]`.

### 12.1 Intuition: decide for each number

A subset is a selection of elements (possibly none). For **each** element there is exactly **one decision: take it or skip it**. With $n$ elements that is $2 \times 2 \times ... \times 2 = 2^n$ subsets (for $[1,2,3]$: $2^3 = 8$).

**The decision tree** (left = skip, right = take; `i` is the index being decided):

```text
                                   []                      i = 0  (decide on 1)
                       skip 1 /          \ take 1
                            []            [1]              i = 1  (decide on 2)
                     skip 2 /  \ take 2  skip 2 / \ take 2
                         []   [2]        [1]   [1,2]       i = 2  (decide on 3)
                       s/ \t  s/ \t      s/ \t  s/  \t
                      [] [3] [2] [2,3] [1] [1,3] [1,2] [1,2,3]     i = 3 (out of bounds): LEAVES = answers
```

All 8 leaves are the 8 subsets. A leaf is reached when `i == n` (every element has been decided).

### 12.2 How the computer walks it (DFS with backtracking)

Keep two lists: `res` (all answers) and `path` (the current choices).

```text
path = []                 res = []
skip 1, skip 2, skip 3    i == 3 -> save []                         res = [[]]
          (back to i=2)  take 3: path=[3] -> i==3 -> save [3]       res = [[], [3]]
                         undo:   path=[]         <- backtracking!
          (back to i=1)  take 2: path=[2]
                         skip 3 -> save [2]; take 3: path=[2,3] -> save [2,3]; undo 3
                         undo:   path=[]
          (back to i=0)  take 1: path=[1] ... and so on
```

### 12.3 Code: include / exclude style

```python
def subsets(nums):
    n = len(nums)
    res, path = [], []

    def backtrack(i):
        if i == n:                      # base case: decided every element
            res.append(path[:])         # snapshot (copy!)
            return
        # choice 1: skip nums[i]
        backtrack(i + 1)
        # choice 2: take nums[i]
        path.append(nums[i])            # choose
        backtrack(i + 1)                # explore
        path.pop()                      # un-choose (backtrack)

    backtrack(0)
    return res

print(subsets([1, 2, 3]))
# [[], [3], [2], [2, 3], [1], [1, 3], [1, 2], [1, 2, 3]]
```

Order of results does not matter. (If you explore "take" before "skip" you get a different order, and both are accepted.)

### 12.4 Code: "loop over candidates" style (start index)

At every node record the current path **as an answer** (every node of this tree is a subset), then extend it with each later element:

```python
def subsets_loop(nums):
    res, path = [], []

    def backtrack(start):
        res.append(path[:])                      # every partial path IS a subset
        for i in range(start, len(nums)):        # only look at elements after `start`
            path.append(nums[i])                 # choose
            backtrack(i + 1)                     # explore (never go back to earlier elements)
            path.pop()                           # un-choose

    backtrack(0)
    return res

print(subsets_loop([1, 2, 3]))
# [[], [1], [1, 2], [1, 2, 3], [1, 3], [2], [2, 3], [3]]
```

The `start` index guarantees we never pick elements in a different order (which would create the same subset twice, e.g. `[1,2]` and `[2,1]`).

**Decision tree for loop style** (every node is saved as a subset, unlike the include/exclude tree where only leaves are saved):

```text
                       [] (save)
          /             |             \
     [1] (save)     [2] (save)     [3] (save)
      /      \          |
[1,2] (save) [1,3]   [2,3] (save)
   |
[1,2,3] (save)
```

### 12.5 Other ways to see it

**Bitmask:** each subset corresponds to a binary number from $0$ to $2^n - 1$: bit $j$ set means "take `nums[j]`".

```python
def subsets_bitmask(nums):
    n = len(nums)
    return [[nums[j] for j in range(n) if mask >> j & 1] for mask in range(1 << n)]

print(subsets_bitmask([1, 2, 3]))
# [[], [1], [2], [1, 2], [3], [1, 3], [2, 3], [1, 2, 3]]
```

**Build from smaller power sets (iterative):** the subsets of $[1,2,3]$ are the subsets of $[1,2]$ **plus** each of those with $3$ added.

```python
def subsets_build(nums):
    res = [[]]
    for x in nums:
        res += [s + [x] for s in res]     # copy every existing subset and add x
    return res

print(subsets_build([1, 2]))     # [[], [1], [2], [1, 2]]
```

(The power set of $\{1,2\}$ is $\emptyset, \{1\}, \{2\}, \{1,2\}$; for each new item, duplicate every existing subset and append the new item.)

### 12.6 Complexity

- Number of leaves: $2^n$; the tree has $2^{n+1} - 1$ nodes. **Time: $O(2^n)$** calls; copying each subset costs up to $O(n)$, so the strict total is **$O(n \cdot 2^n)$**.
- **Space: $O(n)$** auxiliary (recursion depth $n$ plus `path`), not counting the output itself (which holds $n \cdot 2^{n-1}$ elements in total).

### 12.7 Variation: Subsets II (duplicates in the input, LeetCode 90)

If `nums` contains duplicates (e.g. `[1, 2, 2]`) we must not output the same subset twice. **Sort**, and in the loop style **skip a value equal to the previous one at the same level** (`i > start and nums[i] == nums[i - 1]`):

- **Why `i > start` (not `i > 0`)?** When `i == start`, we are going *vertically deeper* (so `[1, 2, 2]` can pick the second `2` after picking the first `2`). When `i > start`, we are looping *horizontally across the same level*, where picking another `2` would duplicate the branch we already explored!

```text
nums = [1, 2, 2]
                     []
               /     |      \
             [1]    [2]    [x: skip duplicate 2 at same level]
            /   \     \
         [1,2] [x]   [2,2]    (vertical [1,2,2] IS allowed because i == start)
          /
      [1,2,2]
```

```python
def subsets_with_dup(nums):
    nums.sort()
    res, path = [], []

    def backtrack(start):
        res.append(path[:])
        for i in range(start, len(nums)):
            if i > start and nums[i] == nums[i - 1]:    # same value already tried at this level
                continue
            path.append(nums[i])
            backtrack(i + 1)
            path.pop()

    backtrack(0)
    return res

print(subsets_with_dup([1, 2, 2]))
# [[], [1], [1, 2], [1, 2, 2], [2], [2, 2]]
```

---

## 13. Permutations (LeetCode 46)

> Given an array `nums` of **distinct** integers, return **all permutations** (all orderings).

**Example:** `[1, 2, 3]` → `[[1,2,3], [1,3,2], [2,1,3], [2,3,1], [3,1,2], [3,2,1]]`.

### 13.1 Intuition

Now we are filling **positions**: position 0 can hold any of the $n$ numbers; position 1 any of the remaining $n-1$; and so on. The number of permutations is $n \times (n-1) \times ... \times 1 = n!$.

- **Choices:** every number in `nums`.
- **Constraint (new!):** a number **cannot be used twice** in one path.
- **Base case:** `len(path) == n`.
- **Backtrack:** pop the number and mark it unused.

Compared with subsets the template is identical; the only addition is a **constraint** that prunes invalid choices. (In subsets we wanted *all* combinations; here only *valid* ones.)

```text
                          []
          /               |               \
        [1]              [2]             [3]
       /    \           /    \          /    \
   [1,2]   [1,3]    [2,1]  [2,3]    [3,1]   [3,2]
     |       |         |      |        |       |
 [1,2,3] [1,3,2]  [2,1,3] [2,3,1]  [3,1,2]  [3,2,1]
```

### 13.2 Code: `used` array

```python
def permutations(nums):
    n = len(nums)
    res, path = [], []
    used = [False] * n                  # constraint tracker

    def backtrack():
        if len(path) == n:              # base case: a full permutation
            res.append(path[:])
            return
        for i in range(n):
            if used[i]:                 # constraint: skip numbers already in the path
                continue
            used[i] = True              # choose
            path.append(nums[i])
            backtrack()                 # explore
            path.pop()                  # un-choose
            used[i] = False

    backtrack()
    return res

print(permutations([1, 2, 3]))
# [[1, 2, 3], [1, 3, 2], [2, 1, 3], [2, 3, 1], [3, 1, 2], [3, 2, 1]]
```

### 13.3 Code: in-place swapping (no `used` array)

Fix position `start`, try every element from `start` onwards in that position by swapping it in, recurse, swap back (the backtracking step):

```python
def permutations_swap(nums):
    res = []

    def backtrack(start):
        if start == len(nums):
            res.append(nums[:])
            return
        for i in range(start, len(nums)):
            nums[start], nums[i] = nums[i], nums[start]    # choose
            backtrack(start + 1)                           # explore
            nums[start], nums[i] = nums[i], nums[start]    # un-choose (swap back)

    backtrack(0)
    return res

print(permutations_swap([1, 2, 3]))
# [[1, 2, 3], [1, 3, 2], [2, 1, 3], [2, 3, 1], [3, 2, 1], [3, 1, 2]]
```

### 13.4 Complexity

$n!$ leaves, each copy costs $O(n)$: **time $O(n \cdot n!)$**. **Space $O(n)$** auxiliary (depth $n$, `path`, `used`), excluding output.

### 13.5 Variation: Permutations II (duplicates, LeetCode 47)

Count each distinct value's remaining uses and loop over *distinct values*:

```python
from collections import Counter

def permutations_unique(nums):
    count = Counter(nums)
    n = len(nums)
    res, path = [], []

    def backtrack():
        if len(path) == n:
            res.append(path[:])
            return
        for x in count:                      # each distinct value once per level
            if count[x] > 0:
                count[x] -= 1                # choose
                path.append(x)
                backtrack()
                path.pop()                   # un-choose
                count[x] += 1

    backtrack()
    return res

print(permutations_unique([1, 1, 2]))     # [[1, 1, 2], [1, 2, 1], [2, 1, 1]]
```

---

## 14. Combinations (LeetCode 77)

> Given integers `n` and `k`, return all combinations of **exactly $k$ numbers** chosen from `1..n`. (Order does not matter: `[1,2]` and `[2,1]` are the same.)

**Example:** `n = 4, k = 2` → `[[1,2],[1,3],[1,4],[2,3],[2,4],[3,4]]` ($\binom{4}{2} = 6$).

### 14.1 Intuition

This is **subsets with a size limit**: we only save a path when its length equals $k$. Only the base case changes.

To avoid duplicates (`[1,2]` vs `[2,1]`) only choose numbers **larger than the last one picked**: pass a `start` value.

### 14.2 Code

```python
def combine(n, k):
    res, path = [], []

    def backtrack(start):
        if len(path) == k:                   # base case: exactly k numbers chosen
            res.append(path[:])
            return
        for x in range(start, n + 1):
            path.append(x)                   # choose
            backtrack(x + 1)                 # explore: only larger numbers
            path.pop()                       # un-choose

    backtrack(1)
    return res

print(combine(4, 2))
# [[1, 2], [1, 3], [1, 4], [2, 3], [2, 4], [3, 4]]
```

### 14.3 Pruning (a constraint that saves time)

If we still need `need = k - len(path)` more numbers, there must be at least `need` numbers left from `x` to `n`, i.e. $n - x + 1 \ge \text{need}$, so $x \le n - \text{need} + 1$. Starting a branch later than that can never reach size $k$.

```python
def combine_pruned(n, k):
    res, path = [], []

    def backtrack(start):
        if len(path) == k:
            res.append(path[:])
            return
        need = k - len(path)
        for x in range(start, n - need + 2):     # upper bound n - need + 1 (inclusive)
            path.append(x)
            backtrack(x + 1)
            path.pop()

    backtrack(1)
    return res

print(combine_pruned(4, 2) == combine(4, 2))   # True
```

**Complexity:** $\binom{n}{k}$ answers each costing $O(k)$ to copy: **time $O(k \cdot \binom{n}{k})$**, **space $O(k)$** auxiliary.

---

## 15. Combination Sum (LeetCode 39)

> Given an array `candidates` of **distinct** positive integers and a `target`, return all **unique combinations** whose numbers sum to `target`. The **same number may be used unlimited times**. Order inside a combination does not matter.

**Example:** `candidates = [2, 3, 6, 7]`, `target = 7` → `[[2,2,3], [7]]`.

### 15.1 Intuition

At each step we choose a candidate and **reduce the remaining target**. We stop when the remaining target is:

- **$0$** → found a valid combination, save it;
- **negative** (overshoot) → dead end, backtrack (**prune**).

Because a number can be reused, after choosing `candidates[i]` we **stay at index `i`** in the recursion (`backtrack(i, ...)`, not `i + 1`). To avoid duplicates like `[2,3,2]` vs `[2,2,3]` we only ever move **forward** (never choose an earlier candidate again).

```text
target = 7, candidates = [2, 3, 6, 7]

                              [] rem=7
              /          |           |          \
          [2] r=5      [3] r=4     [6] r=1    [7] r=0 -> SAVE [7]
         /   |  \       |  \         (dead end)
    [2,2]r=3 [2,3]r=2 [3,3]r=1 ...
      /  \
 [2,2,2]r=1  [2,2,3]r=0 -> SAVE [2,2,3]
     (dead end)
```

### 15.2 Code: loop style

```python
def combination_sum(candidates, target):
    res, path = [], []

    def backtrack(start, remaining):
        if remaining == 0:                         # base case: exact sum
            res.append(path[:])
            return
        for i in range(start, len(candidates)):
            if candidates[i] > remaining:          # constraint: would overshoot
                continue
            path.append(candidates[i])             # choose
            backtrack(i, remaining - candidates[i])   # explore: i (not i+1) -> reuse allowed
            path.pop()                             # un-choose

    backtrack(0, target)
    return res

print(combination_sum([2, 3, 6, 7], 7))     # [[2, 2, 3], [7]]
print(combination_sum([2, 3, 5], 8))        # [[2, 2, 2, 2], [2, 3, 3], [3, 5]]
print(combination_sum([2], 1))              # []
```

### 15.3 Code: include / exclude style

```python
def combination_sum_binary(candidates, target):
    res, path = [], []

    def backtrack(i, remaining):
        if remaining == 0:
            res.append(path[:])
            return
        if i >= len(candidates) or remaining < 0:   # dead ends
            return
        # take candidates[i] (and maybe take it again, so stay at i)
        path.append(candidates[i])
        backtrack(i, remaining - candidates[i])
        path.pop()
        # skip candidates[i] forever, move to the next candidate
        backtrack(i + 1, remaining)

    backtrack(0, target)
    return res

print(sorted(combination_sum_binary([2, 3, 6, 7], 7)))   # [[2, 2, 3], [7]]
```

### 15.4 Optimisation and complexity

Sort the candidates; then in the loop style you can `break` as soon as `candidates[i] > remaining` (all later ones are bigger).

With $t$ = target and $m$ = smallest candidate, the depth is at most $t / m$ and each level branches at most `len(candidates)` ways, so time is roughly $O(N^{t/m})$ (loosely $2^{t/m}$ for the binary view); space $O(t/m)$ for the recursion.

### 15.5 Variation: Combination Sum II (each number once, duplicates in input, LeetCode 40)

Sort; use `i + 1` (no reuse); skip duplicates at the same level:

```python
def combination_sum2(candidates, target):
    candidates.sort()
    res, path = [], []

    def backtrack(start, remaining):
        if remaining == 0:
            res.append(path[:])
            return
        for i in range(start, len(candidates)):
            if i > start and candidates[i] == candidates[i - 1]:
                continue                               # avoid duplicate combinations
            if candidates[i] > remaining:
                break                                  # sorted -> nothing further can fit
            path.append(candidates[i])
            backtrack(i + 1, remaining - candidates[i])   # i+1: each element used once
            path.pop()

    backtrack(0, target)
    return res

print(combination_sum2([10, 1, 2, 7, 6, 1, 5], 8))
# [[1, 1, 6], [1, 2, 5], [1, 7], [2, 6]]
```

---

## 16. Letter Combinations of a Phone Number (LeetCode 17)

> Given a string of digits `2-9`, return all letter combinations the number could represent, using the telephone keypad mapping.

```text
2: abc   3: def   4: ghi   5: jkl   6: mno   7: pqrs   8: tuv   9: wxyz
```

**Example:** `"23"` → `["ad","ae","af","bd","be","bf","cd","ce","cf"]`.

### 16.1 Intuition

Each digit is one **decision level**; its letters are the **branches**.

```text
digits = "23"
                       ""
          /            |            \
        "a"           "b"           "c"            <- choices for digit 2
      / | \         / | \         / | \
   "ad""ae""af"  "bd""be""bf"  "cd""ce""cf"        <- choices for digit 3  (leaves)
```

- **Base case:** `len(path) == len(digits)`.
- **Choices:** the letters of the current digit.
- **Constraints:** none (every letter is valid).
- Edge case: empty input → `[]`.

### 16.2 Code

```python
def letter_combinations(digits):
    if not digits:
        return []
    mapping = {"2": "abc", "3": "def", "4": "ghi", "5": "jkl",
               "6": "mno", "7": "pqrs", "8": "tuv", "9": "wxyz"}
    res, path = [], []

    def backtrack(i):
        if i == len(digits):                  # one letter chosen for every digit
            res.append("".join(path))
            return
        for ch in mapping[digits[i]]:
            path.append(ch)                   # choose
            backtrack(i + 1)                  # explore next digit
            path.pop()                        # un-choose

    backtrack(0)
    return res

print(letter_combinations("23"))
# ['ad', 'ae', 'af', 'bd', 'be', 'bf', 'cd', 'ce', 'cf']
print(letter_combinations("7"))     # ['p', 'q', 'r', 's']
print(letter_combinations(""))      # []
```

### 16.3 Complexity

Each digit has at most $4$ letters, so there are up to $4^n$ combinations, each built in $O(n)$: **time $O(n \cdot 4^n)$**; **space $O(n)$** auxiliary.

---

## 17. Generate Parentheses (LeetCode 22)

> Given `n` pairs of parentheses, generate all combinations of **well-formed** parentheses.

**Example:** `n = 3` → `["((()))","(()())","(())()","()(())","()()()"]`.

### 17.1 Intuition

A string of length $2n$ where each position is `(` or `)`: that alone gives $2^{2n}$ strings; most are invalid (e.g. `)(`). **Do not generate everything and filter; prune while building.**

Two **constraints** keep the string valid at every step:

1. You may add `(` only if you have used **fewer than $n$** opening parentheses.
2. You may add `)` only if the number of closing parentheses is **less than** the number of opening ones (otherwise some `)` would have no partner).

- **Base case:** the string has length $2n$ (then it is automatically balanced).
- **Choices:** `(` or `)` (subject to the constraints).
- **Backtrack:** pop the last character.

```text
n = 2
                  ""
                  |  (only "(" allowed)
                 "("
          /               \
       "(("               "()"
        |  (only ")")        |  (only "(")
      "(()"               "()("
        |                    |
      "(())"              "()()"        -> answers
```

### 17.2 Code

```python
def generate_parentheses(n):
    res, path = [], []

    def backtrack(opened, closed):
        if len(path) == 2 * n:                 # base case
            res.append("".join(path))
            return
        if opened < n:                         # constraint 1
            path.append("(")
            backtrack(opened + 1, closed)
            path.pop()
        if closed < opened:                    # constraint 2
            path.append(")")
            backtrack(opened, closed + 1)
            path.pop()

    backtrack(0, 0)
    return res

print(generate_parentheses(3))
# ['((()))', '(()())', '(())()', '()(())', '()()()']
print(generate_parentheses(1))   # ['()']
```

### 17.3 Complexity

The number of valid strings is the **Catalan number** $C_n = \frac{1}{n+1}\binom{2n}{n}$ ($1, 2, 5, 14, 42, ...$), so the work is about $O\left(\frac{4^n}{\sqrt{n}}\right)$ (each answer has length $2n$); **space $O(n)$** auxiliary (depth $2n$).

```python
from math import comb
print([len(generate_parentheses(k)) for k in range(1, 8)])        # [1, 2, 5, 14, 42, 132, 429]
print([comb(2 * k, k) // (k + 1) for k in range(1, 8)])           # [1, 2, 5, 14, 42, 132, 429]
```

---

## 18. Word Search (LeetCode 79)

> Given an `m x n` grid of characters `board` and a string `word`, return `True` if `word` exists in the grid. The word is built from letters of **sequentially adjacent** cells (horizontally or vertically). **The same cell may not be used more than once** in one word.

```text
board:  A B C E          "ABCCED" -> True
        S F C S          "SEE"    -> True
        A D E E          "ABCB"   -> False   (would need to reuse the B)
```

### 18.1 Intuition

This is DFS on a grid, with backtracking because a cell must become available again once we leave it.

1. Try **every cell** as a possible starting point.
2. From a cell, if it matches `word[i]`, move to each of its $4$ neighbours looking for `word[i+1]`.
3. **Constraints:** stay inside the grid; the cell must match the current letter; the cell must not be **already used in this path**.
4. **Choose:** mark the cell as visited (e.g. replace the letter with `#`). **Un-choose:** restore the original letter after exploring.
5. **Base case:** `i == len(word)` → all letters matched → `True`.

> **Why restore?** A cell used on one failed path must be usable again on a *different* path. Restoring the cell is the "undo" of backtracking.

**Visual trace for `"ABCCED"`:**

```text
Step: (0,0)A -> (0,1)B -> (0,2)C -> (1,2)C -> (2,2)E -> (2,1)D  (matched!)
Board during match:    # # # E        Every visited cell is temporarily '#'
                       S F # S        so it cannot be reused in the same path,
                       A # # E        then restored on return.
```

### 18.2 Code

```python
def exist(board, word):
    rows, cols = len(board), len(board[0])

    def dfs(r, c, i):
        if i == len(word):                         # matched every letter
            return True
        if (r < 0 or c < 0 or r >= rows or c >= cols
                or board[r][c] != word[i]):        # off-grid, used (#), or wrong letter
            return False
        saved = board[r][c]
        board[r][c] = "#"                          # choose: mark visited
        found = (dfs(r + 1, c, i + 1) or dfs(r - 1, c, i + 1) or
                 dfs(r, c + 1, i + 1) or dfs(r, c - 1, i + 1))
        board[r][c] = saved                        # un-choose: restore
        return found

    for r in range(rows):
        for c in range(cols):
            if dfs(r, c, 0):
                return True
    return False

board = [list("ABCE"), list("SFCS"), list("ADEE")]
print(exist(board, "ABCCED"))   # True
print(exist(board, "SEE"))      # True
print(exist(board, "ABCB"))     # False
```

(`or` short-circuits: as soon as one direction succeeds, the others are skipped, but the cell is still restored.)

### 18.3 Optimisations

- **Frequency check:** if the board has fewer copies of some letter than the word needs, return `False` immediately.
- **Reverse the word** if its first letter is more frequent than its last letter on the board (fewer starting points to explore).

### 18.4 Complexity

Let $L$ = `len(word)`, grid size $R \times C$. There are $R \cdot C$ starting cells; from each, the DFS goes up to $L$ deep with at most $3$ new directions after the first (we cannot step back onto the cell we just came from).

- **Time: $O(R \cdot C \cdot 3^{L})$** (often quoted loosely as $4^L$).
- **Space: $O(L)$** for the recursion stack (marking cells in place needs no visited set).

---

## 19. Jump Game II (LeetCode 45)

> `nums[i]` is the **maximum** jump length from index `i`. Starting at index $0$, return the **minimum number of jumps** to reach the last index (you may assume it is reachable).

**Example:** `[2, 3, 1, 1, 4]` → `2` (jump $0 \to 1$, then $1 \to 4$).

This problem is a good lesson in *recursion → optimisation*: the brute-force recursion is backtracking-like, but there are better solutions, which is exactly why the guide's rule is "backtracking only when you need all answers".

### 19.1 Brute force recursion

From index `i` try every jump length `1..nums[i]` and take the best:

$$f(i) = \begin{cases} 0 & i \ge n-1 \\ 1 + \min_{1 \le s \le nums[i]} f(i + s) & \text{otherwise} \end{cases}$$

```python
import math

def jump_brute(nums):
    n = len(nums)

    def f(i):
        if i >= n - 1:                         # already at (or past) the end
            return 0
        best = math.inf
        for step in range(1, nums[i] + 1):     # try every possible jump
            best = min(best, 1 + f(i + step))
        return best

    return f(0)

print(jump_brute([2, 3, 1, 1, 4]))   # 2
```

Time: exponential (up to $O(2^n)$): the same subproblem `f(i)` is solved over and over.

### 19.2 Memoisation (DP): $O(n^2)$

```python
from functools import lru_cache

def jump_memo(nums):
    n = len(nums)

    @lru_cache(maxsize=None)
    def f(i):
        if i >= n - 1:
            return 0
        best = math.inf
        for step in range(1, nums[i] + 1):
            best = min(best, 1 + f(i + step))
        return best

    return f(0)

print(jump_memo([2, 3, 0, 1, 4]))   # 2
```

Each index is solved once, each costs up to $O(n)$ → **$O(n^2)$ time, $O(n)$ space**.

### 19.3 Greedy ("BFS by levels"): $O(n)$

Think of it as BFS: with **$k$ jumps** you can reach any index in a window $[..., \text{cur\_end}]$. While scanning that window, track the **farthest** index reachable with one more jump. When you pass the end of the current window you **must** take another jump, and the new window ends at `farthest`.

```text
nums = [2, 3, 1, 1, 4]
index:  0  1  2  3  4
Jump 0: [0]               farthest = 2  -> reach end of window, jump #1 -> [1..2]
Jump 1:    [1  2]         farthest = 4  -> reach end of window, jump #2 -> [3..4] (reaches index 4!)
```

```text
nums = [2, 3, 1, 1, 4]
index:   0  1  2  3  4
i=0: farthest = max(0, 0+2) = 2      i == cur_end(0) -> jump #1, cur_end = 2
i=1: farthest = max(2, 1+3) = 4
i=2: farthest = max(4, 2+1) = 4      i == cur_end(2) -> jump #2, cur_end = 4  (>= last index, done)
answer = 2
```

```python
def jump_greedy(nums):
    jumps = 0
    cur_end = 0           # farthest index reachable with `jumps` jumps
    farthest = 0          # farthest index reachable with `jumps + 1` jumps
    for i in range(len(nums) - 1):          # no need to jump from the last index
        farthest = max(farthest, i + nums[i])
        if i == cur_end:                    # must jump to go any further
            jumps += 1
            cur_end = farthest
    return jumps

print(jump_greedy([2, 3, 1, 1, 4]))   # 2
print(jump_greedy([2, 3, 0, 1, 4]))   # 2
print(jump_greedy([0]))               # 0
```

**Time $O(n)$, space $O(1)$.**

```python
import random
for _ in range(300):
    arr = [random.randint(1, 4) for _ in range(random.randint(1, 12))]
    assert jump_brute(arr) == jump_memo(arr) == jump_greedy(arr)
print("all three agree")
```

(Related: *Jump Game I*, "can you reach the end?", is the same scan with `farthest` and no jump counting.)

---

## 20. Word Search II (LeetCode 212)

> Given an `m x n` board and a **list** of words, return all words that can be found on the board (same rules as Word Search).

**Naive idea:** run Word Search (§18) once per word: $O(W \cdot R \cdot C \cdot 3^L)$ for $W$ words. Wasteful: words with a common prefix repeat the same exploration.

### 20.1 Idea: search all words at once with a trie

A **trie** (prefix tree) stores all words so that common prefixes share a path:

```text
words: oath, pea, eat, rain

root
 ├─ o ─ a ─ t ─ h*        (* = a word ends here)
 ├─ p ─ e ─ a*
 ├─ e ─ a ─ t*
 └─ r ─ a ─ i ─ n*
```

Run **one** DFS from each cell, walking the trie at the same time:

- If the current letter is not a child of the current trie node, **stop immediately** (no word has this prefix → massive pruning).
- If the trie node marks the end of a word, **record it** (and clear the marker so it is not reported twice).
- Mark the cell visited, explore the 4 neighbours, restore the cell (backtracking).
- **Prune the trie:** after exploring, if a trie node has no children left, delete it from its parent. Words already found are never searched again, which speeds things up greatly.

### 20.2 Code

```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.word = None            # stores the full word at the node where it ends

def find_words(board, words):
    root = TrieNode()
    for w in words:                                  # build the trie
        node = root
        for ch in w:
            node = node.children.setdefault(ch, TrieNode())
        node.word = w

    rows, cols = len(board), len(board[0])
    res = []

    def dfs(r, c, parent):
        ch = board[r][c]
        node = parent.children[ch]
        if node.word:                                # a whole word ends here
            res.append(node.word)
            node.word = None                         # avoid duplicates
        board[r][c] = "#"                            # choose: mark visited
        for dr, dc in ((1, 0), (-1, 0), (0, 1), (0, -1)):
            nr, nc = r + dr, c + dc
            if (0 <= nr < rows and 0 <= nc < cols
                    and board[nr][nc] in node.children):     # trie-guided pruning
                dfs(nr, nc, node)
        board[r][c] = ch                             # un-choose
        if not node.children:                        # nothing left below this node
            del parent.children[ch]                  # prune the trie

    for r in range(rows):
        for c in range(cols):
            if board[r][c] in root.children:
                dfs(r, c, root)
    return res

board = [list("oaan"), list("etae"), list("ihkr"), list("iflv")]
print(sorted(find_words(board, ["oath", "pea", "eat", "rain"])))   # ['eat', 'oath']
```

### 20.3 Check against the one-word-at-a-time solution

```python
import random, string, copy

def word_search_each(board, words):
    return [w for w in words if exist(copy.deepcopy(board), w)]

for _ in range(200):
    rows, cols = random.randint(1, 4), random.randint(1, 4)
    b = [[random.choice("abc") for _ in range(cols)] for _ in range(rows)]
    ws = list({"".join(random.choice("abc") for _ in range(random.randint(1, 5)))
               for _ in range(8)})
    assert sorted(find_words(copy.deepcopy(b), ws)) == sorted(word_search_each(b, ws))
print("trie solution matches the naive solution")
```

### 20.4 Complexity

- Building the trie: $O(\text{total characters in all words})$.
- Search: $O(R \cdot C \cdot 4 \cdot 3^{L-1})$ in the worst case, with $L$ the longest word, but the trie prunes dead prefixes so it is far faster in practice than $W$ separate searches.
- Space: $O(\text{total characters})$ for the trie $+ O(L)$ recursion.

---

## 21. N-Queens I and II (LeetCode 51 and 52)

> **N-Queens (51):** place $n$ queens on an $n \times n$ chessboard so that **no two attack each other** (no two share a row, a column, or a diagonal). Return **all** distinct board configurations.
> **N-Queens II (52):** return only the **number** of distinct solutions.

### 21.1 Intuition

- Every row must contain **exactly one** queen (two in a row would attack). So treat **each row as one decision level**.
- **Choices at row `r`:** which column `c` to put the queen in.
- **Constraints:** column `c` not already used; the diagonals through `(r, c)` not already used.
- **Base case:** `r == n` → all $n$ queens are placed validly → record the board.
- **Backtrack:** remove the queen.

**How to detect the diagonals fast.** Along a "↘" diagonal, $r - c$ is constant. Along a "↙" anti-diagonal, $r + c$ is constant. Keep three sets: `cols`, `diag` (values of $r-c$), `anti` (values of $r+c$): checking a square is $O(1)$.

```text
 r\c  0  1  2  3         r - c  (↘ diagonals)          r + c  (↙ anti-diagonals)
 0    .  .  .  .          0 -1 -2 -3                    0  1  2  3
 1    .  .  .  .          1  0 -1 -2                    1  2  3  4
 2    .  .  .  .          2  1  0 -1                    2  3  4  5
 3    .  .  .  .          3  2  1  0                    3  4  5  6
```

The two solutions for $n = 4$:

```text
 . Q . .        . . Q .
 . . . Q        Q . . .
 Q . . .        . . . Q
 . . Q .        . Q . .
```

**Search tree for $n = 4$ (showing pruning and backtracking):**

```text
row 0:   Q at c=0          Q at c=1           ...
           |                  |
row 1:   c=2 or c=3         c=3 (only safe col)
         /        \           |
row 2:  dead!    c=1?       c=0 (only safe col)
       (prune)  (attacks!)    |
                 dead!      c=2 (only safe col) -> SAVE!
```
Putting `Q` at `(0, 0)` eventually hits dead ends in row 2/3, so backtracking unwinds to row 0 and places `Q` at `(0, 1)`, which yields the first valid solution.

### 21.2 Code: return all boards (51)

```python
def solve_n_queens(n):
    res = []
    cols, diag, anti = set(), set(), set()
    board = [["."] * n for _ in range(n)]

    def backtrack(r):
        if r == n:                                          # base case: all rows filled
            res.append(["".join(row) for row in board])
            return
        for c in range(n):
            if c in cols or (r - c) in diag or (r + c) in anti:   # constraints
                continue
            cols.add(c); diag.add(r - c); anti.add(r + c)         # choose
            board[r][c] = "Q"
            backtrack(r + 1)                                      # explore next row
            board[r][c] = "."                                     # un-choose
            cols.remove(c); diag.remove(r - c); anti.remove(r + c)

    backtrack(0)
    return res

for sol in solve_n_queens(4):
    print("\n".join(sol), end="\n\n")
# .Q..      ..Q.
# ...Q      Q...
# Q...      ...Q
# ..Q.      .Q..
print(len(solve_n_queens(6)), len(solve_n_queens(8)))   # 4 92
```

### 21.3 Code: count only (52), with bitmasks

We only need counts, so use three integers as bit sets instead of boards and sets: faster and shorter. In `cols`, `d1`, `d2` a set bit means "attacked".

- **Why `free & -free`?** In two's complement binary, `-free = ~free + 1`, so `free & -free` isolates *only* the rightmost `1`-bit (the next safe column to try), and `free -= bit` clears it.
- **Why shift `d1` and `d2`?** Moving down 1 row shifts a `↘` diagonal (`d1`) one column right (`<< 1` in bit position) and a `↙` diagonal (`d2`) one column left (`>> 1`). `& full` keeps bits within the $n$ columns.

```python
def total_n_queens(n):
    full = (1 << n) - 1                       # n one-bits: every column

    def backtrack(cols, d1, d2):
        if cols == full:                      # every row (= every column) has a queen
            return 1
        count = 0
        free = full & ~(cols | d1 | d2)       # columns that are safe in this row
        while free:
            bit = free & -free                # lowest free column
            free -= bit
            count += backtrack(cols | bit,
                               ((d1 | bit) << 1) & full,   # diagonals drift left...
                               (d2 | bit) >> 1)            # ...and right
        return count

    return backtrack(0, 0, 0)

print([total_n_queens(n) for n in range(1, 9)])
# [1, 0, 0, 2, 10, 4, 40, 92]
```

### 21.4 Complexity

At row $r$ there are at most $n - r$ columns left, so the search is bounded by $O(n!)$, but pruning means the real work is much smaller. **Space:** $O(n)$ for the stack and the three sets, and $O(n^2)$ per stored board.

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| solutions | 1 | 0 | 0 | 2 | 10 | 4 | 40 | 92 | 352 | 724 |

---

## 22. Complexity summary of backtracking problems

| Problem | Decision per level | Leaves / answers | Time | Auxiliary space |
|---|---|---|---|---|
| Subsets (78) | take or skip each element | $2^n$ | $O(n \cdot 2^n)$ | $O(n)$ |
| Permutations (46) | any unused element | $n!$ | $O(n \cdot n!)$ | $O(n)$ |
| Combinations (77) | next larger number | $\binom{n}{k}$ | $O(k \binom{n}{k})$ | $O(k)$ |
| Combination Sum (39) | any candidate $\ge$ current | depends on target | $\approx O(N^{t/m})$ | $O(t/m)$ |
| Letter Combinations (17) | a letter of the digit | $\le 4^n$ | $O(n \cdot 4^n)$ | $O(n)$ |
| Generate Parentheses (22) | `(` or `)` (with constraints) | Catalan $C_n \sim 4^n/n^{1.5}$ | $O(4^n / \sqrt{n})$ | $O(n)$ |
| Word Search (79) | 4 neighbours | – | $O(RC \cdot 3^L)$ | $O(L)$ |
| Jump Game II (45) | jump length | – | brute $O(2^n)$ → memo $O(n^2)$ → greedy $O(n)$ | $O(1)$ greedy |
| Word Search II (212) | 4 neighbours guided by a trie | – | $O(RC \cdot 3^L)$ worst, fast in practice | trie size $+ O(L)$ |
| N-Queens (51/52) | column in the current row | 92 for $n=8$ | $O(n!)$ bound | $O(n)$ |

**General rule:** time $\approx$ (number of nodes in the decision tree) $\times$ (work per node, often copying an answer). Auxiliary space $\approx$ **depth of the tree** (the longest path), not the size of the output.

---

## 23. Cheat sheet

### 23.1 Recursion

```text
1. Base case(s): simplest input(s) with a known answer
2. Recursive case: reduce the input, TRUST the call (leap of faith), combine
3. Check: does every call move closer to a base case?
4. Overlapping subproblems? -> memoise (@lru_cache) -> dynamic programming
Time = number of calls x work per call.   Space = recursion depth (+ memo).
```

### 23.2 Backtracking template (loop style)

```python
def solve(nums):
    res, path = [], []
    def backtrack(start):
        if COMPLETE:                       # base case
            res.append(path[:])            # snapshot, not reference
            return
        for i in range(start, len(nums)):
            if INVALID(i): continue        # constraint / pruning
            path.append(nums[i])           # choose
            backtrack(i + 1)               # explore   (use i for reuse; 0 + used[] for permutations)
            path.pop()                     # un-choose
    backtrack(0)
    return res
```

### 23.3 Which tweak for which problem?

| Problem type | Tweak to the template |
|---|---|
| Subsets | save at every node; recurse with `i + 1` |
| Subsets / combos **with duplicates** | sort; `if i > start and nums[i] == nums[i-1]: continue` |
| Permutations | loop from 0; skip used (or swap); save when `len(path) == n` |
| Combinations | save when `len(path) == k`; recurse with `i + 1` |
| Reuse allowed (Combination Sum) | recurse with `i`; track remaining target; prune when it goes negative |
| One digit/position per level | loop over that level's options (letters, columns) |
| Grid search | mark visited before recursing, restore after |
| Constraint puzzle (N-Queens, Sudoku) | fast constraint checks via sets / bitmasks; stop at first solution if only one is needed |
| Many words at once | trie + backtracking, prune the trie |

### 23.4 Explaining it to someone else (the short version)

> *"Recursion solves a problem by solving a smaller copy of it, and it always needs a case so small that no further recursion is required. Backtracking is recursion where at each step you try an option, explore everything that follows, then undo the option and try the next one, like searching a maze and walking back from dead ends. We draw it as a tree of decisions and walk it depth-first."*

---

## 24. Practice problems with solutions

### 24.1 Concept questions

**Q1.** What are the two things you must define for every recursive function?  
**A:** A **base case** (answer known directly) and a **recursive case** that moves the input strictly closer to the base case.

**Q2.** Why is naive recursive Fibonacci slow, and what are its time and space complexities?  
**A:** It recomputes the same subproblems (`fib(3)` appears many times). Time $O(2^n)$ (tighter: $O(\varphi^n)$); space $O(n)$ (recursion depth). Memoisation reduces time to $O(n)$ at the cost of $O(n)$ extra space (a space-time trade-off).

**Q3.** What data structure does the language use to implement recursion, and what does each entry store?  
**A:** The **call stack**; each stack frame stores the local variables/parameters and the return address of one active call.

**Q4.** What is the space complexity of a recursive function?  
**A:** The maximum recursion depth (the height of the recursion tree) times the space per frame, plus any extra data structures such as a memo table.

**Q5.** Why does `res.append(path)` give a wrong result in a backtracking function, and what is the fix?  
**A:** `path` is a single list that is mutated throughout the search; appending it stores a reference, and the saved "answer" changes (ends up empty). Save a copy: `res.append(path[:])`.

**Q6.** What is the difference between subsets, combinations and permutations in terms of the template?  
**A:** Subsets: save at every node, choose from later elements only. Combinations: save only when the size is $k$. Permutations: order matters, so every unused element is allowed at every level (track `used`), and save when the length is $n$.

**Q7.** How many leaves are in the decision tree for subsets of `[1,2,3,4]`? For permutations of 5 elements?  
**A:** $2^4 = 16$; $5! = 120$.

**Q8.** Why does Word Search restore the cell after the recursive calls?  
**A:** Marking a cell visited is a temporary choice for the *current path*. Other paths must be able to use that cell, so we undo the mark (backtrack).

**Q9.** Why is Word Search's branching factor $3$ rather than $4$ after the first step?  
**A:** One of the four neighbours is the cell we just came from, which is already marked visited.

**Q10.** In N-Queens, why can we place exactly one queen per row and loop only over columns?  
**A:** Two queens in a row attack each other; with $n$ queens on $n$ rows every row must contain exactly one. Choosing a column per row covers all valid layouts while avoiding the huge $\binom{n^2}{n}$ search.

**Q11.** When should you *not* use backtracking, even if the problem looks recursive?  
**A:** When you need one optimal value with overlapping subproblems (use DP) or a provably safe local choice (use greedy), such as Jump Game II. Backtracking is for generating *all* solutions.

### 24.2 Coding problems

**P1. Palindrome Partitioning (LeetCode 131).** Partition a string so every piece is a palindrome; return all ways. *Idea:* at each position choose the next piece `s[start:end+1]`; only continue if it is a palindrome; base case: `start == len(s)`.

```python
def partition(s):
    res, path = [], []

    def backtrack(start):
        if start == len(s):
            res.append(path[:])
            return
        for end in range(start, len(s)):
            piece = s[start:end + 1]
            if piece == piece[::-1]:                 # constraint: piece must be a palindrome
                path.append(piece)
                backtrack(end + 1)
                path.pop()

    backtrack(0)
    return res

print(partition("aab"))   # [['a', 'a', 'b'], ['aa', 'b']]
```
**Complexity:** $O(n \cdot 2^n)$ time (at most $2^{n-1}$ ways to split a string of length $n$, each slicing/copying $O(n)$), $O(n)$ stack space. *(Can be optimised further by precomputing a `is_pal[l][r]` DP table in $O(n^2)$.)*

**P2. Binary strings of length $n$ with no two consecutive 1s.** *Constraint:* you may append `1` only if the last character is not `1`.

```python
def no_consecutive_ones(n):
    res, path = [], []

    def backtrack():
        if len(path) == n:
            res.append("".join(path))
            return
        path.append("0")                              # 0 is always allowed
        backtrack()
        path.pop()
        if not path or path[-1] != "1":               # constraint for 1
            path.append("1")
            backtrack()
            path.pop()

    backtrack()
    return res

print(no_consecutive_ones(3))                         # ['000', '001', '010', '100', '101']
print([len(no_consecutive_ones(k)) for k in range(1, 8)])   # [2, 3, 5, 8, 13, 21, 34]  (Fibonacci!)
```

**P3. Sudoku Solver (LeetCode 37), a classic constraint puzzle.** *Idea:* find the next empty cell, try digits `1..9`, keep a digit only if it does not repeat in the row, column or $3 \times 3$ box, recurse; if no digit works, undo and return `False` so the caller tries its next digit.

*Why `box = (r // 3) * 3 + (c // 3)`?* Dividing `r` and `c` by `3` maps the $9 \times 9$ grid into a $3 \times 3$ grid of boxes `(0..2, 0..2)`, flattened row-by-row into box IDs `0..8`:
```text
c: 0..2  3..5  6..8
r 0..2:  0     1     2
r 3..5:  3     4     5
r 6..8:  6     7     8
```

```python
def solve_sudoku(board):
    rows = [set() for _ in range(9)]
    cols = [set() for _ in range(9)]
    boxes = [set() for _ in range(9)]
    empties = []
    for r in range(9):
        for c in range(9):
            if board[r][c] == ".":
                empties.append((r, c))
            else:
                d = board[r][c]
                rows[r].add(d); cols[c].add(d); boxes[r // 3 * 3 + c // 3].add(d)

    def backtrack(k):
        if k == len(empties):
            return True                                        # every cell filled
        r, c = empties[k]
        b = r // 3 * 3 + c // 3
        for d in "123456789":
            if d in rows[r] or d in cols[c] or d in boxes[b]:  # constraint
                continue
            board[r][c] = d                                    # choose
            rows[r].add(d); cols[c].add(d); boxes[b].add(d)
            if backtrack(k + 1):                               # explore
                return True
            board[r][c] = "."                                  # un-choose
            rows[r].remove(d); cols[c].remove(d); boxes[b].remove(d)
        return False                                           # dead end -> caller backtracks

    return backtrack(0)

puzzle = ["53..7....", "6..195...", ".98....6.", "8...6...3", "4..8.3..1",
          "7...2...6", ".6....28.", "...419..5", "....8..79"]
grid = [list(row) for row in puzzle]
print(solve_sudoku(grid))              # True
print("".join(grid[0]), "".join(grid[8]))   # 534678912 345286179
```

**P4. Count paths in a grid with obstacles (recursion + memo).** *Idea:* same recurrence as §8.1 but a blocked cell contributes $0$.

```python
from functools import lru_cache

def paths_with_obstacles(grid):
    n, m = len(grid), len(grid[0])

    @lru_cache(maxsize=None)
    def f(r, c):
        if r >= n or c >= m or grid[r][c] == 1:    # outside or blocked
            return 0
        if r == n - 1 and c == m - 1:
            return 1
        return f(r + 1, c) + f(r, c + 1)

    return f(0, 0)

print(paths_with_obstacles([[0, 0, 0], [0, 1, 0], [0, 0, 0]]))   # 2
```

**P5. Sum of all subsets equals target (count them).** Reuse the include/exclude tree: at the end, count the leaves whose sum equals the target.

```python
def count_subsets_with_sum(nums, target):
    def backtrack(i, total):
        if i == len(nums):
            return 1 if total == target else 0
        return backtrack(i + 1, total) + backtrack(i + 1, total + nums[i])   # skip + take

    return backtrack(0, 0)

print(count_subsets_with_sum([1, 2, 3, 4, 5], 5))   # 3   ({5}, {1,4}, {2,3})
```
