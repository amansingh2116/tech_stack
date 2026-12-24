# Dynamic Programming (DP)

---

## Table of Contents

0. [Roadmap](#0-roadmap)
1. [What is dynamic programming?](#1-what-is-dynamic-programming)
2. [Greedy vs dynamic programming vs backtracking](#2-greedy-vs-dynamic-programming-vs-backtracking)
3. [The DP workflow: four ways to write the same solution](#3-the-dp-workflow-four-ways-to-write-the-same-solution)
4. [The five-step framework for finding the subproblem](#4-the-five-step-framework-for-finding-the-subproblem)
5. [Fibonacci Number (LeetCode 509)](#5-fibonacci-number-leetcode-509)
6. [Climbing Stairs (LeetCode 70)](#6-climbing-stairs-leetcode-70)
7. [Min Cost Climbing Stairs (LeetCode 746)](#7-min-cost-climbing-stairs-leetcode-746)
8. [House Robber (LeetCode 198) and House Robber II](#8-house-robber-leetcode-198-and-house-robber-ii)
9. [The take / not-take pattern: Knapsack](#9-the-take--not-take-pattern-knapsack)
10. [Partition Equal Subset Sum (LeetCode 416)](#10-partition-equal-subset-sum-leetcode-416)
11. [Coin Change (LeetCode 322) and Coin Change II](#11-coin-change-leetcode-322-and-coin-change-ii)
12. [Grid DP: Unique Paths, Unique Paths II, Minimum Path Sum, Triangle](#12-grid-dp-unique-paths-unique-paths-ii-minimum-path-sum-triangle)
13. [Maximum Subarray: Kadane's algorithm (LeetCode 53)](#13-maximum-subarray-kadanes-algorithm-leetcode-53)
14. [Jump Game (LeetCode 55)](#14-jump-game-leetcode-55)
15. [Longest Increasing Subsequence (LeetCode 300)](#15-longest-increasing-subsequence-leetcode-300)
16. [Box Stacking (LIS on a graph)](#16-box-stacking-lis-on-a-graph)
17. [Longest Common Subsequence (LeetCode 1143)](#17-longest-common-subsequence-leetcode-1143)
18. [Longest Palindromic Subsequence (LCS variant)](#18-longest-palindromic-subsequence-lcs-variant)
19. [Common subproblem shapes](#19-common-subproblem-shapes)
20. [Complexity summary](#20-complexity-summary)
21. [Cheat sheet](#21-cheat-sheet)
22. [Practice problems with solutions](#22-practice-problems-with-solutions)

---

## 0. Roadmap

Dynamic programming has a reputation for being the hardest topic in DSA. The honest truth: **DP is not a data structure and not one algorithm. It is a technique**, and it has a small number of repeating patterns. The problems can be hard, but once you see the pattern (how to write the recursion, how to memoize it, how to convert it to a table, how to save space) most problems become approachable. It takes practice: expect to solve the same problem several times and to need dozens of problems before it clicks.

```text
Recursion  ──►  Memoization (top-down)  ──►  Tabulation (bottom-up)  ──►  Space optimisation
(brute force)    cache the answers            loops instead of recursion    keep only what you need
 O(2^n) ...        O(states)                    O(states)                     O(smaller)
```

This guide builds that flow on the simplest problem (Fibonacci), then applies it across every major DP pattern:

| Pattern | Problems |
|---|---|
| 1-D "previous one or two" | Fibonacci 509, Climbing Stairs 70, Min Cost Climbing Stairs 746, House Robber 198/213 |
| Take / not take (knapsack family) | 0/1 Knapsack, Unbounded Knapsack, Partition Equal Subset Sum 416, Coin Change 322/518 |
| Grid | Unique Paths 62/63, Minimum Path Sum 64, Triangle 120 |
| "Best ending at i" | Maximum Subarray 53, Longest Increasing Subsequence 300, Box Stacking |
| Two sequences | Longest Common Subsequence 1143, Longest Palindromic Subsequence 516 |
| Reachability | Jump Game 55 |

> **Prerequisite:** the *Recursion & Backtracking* guide (recursion trees, memoization intro). DP is "recursion + not repeating yourself".

---

## 1. What is dynamic programming?

> **Dynamic programming** is a technique for efficiently solving problems that have **overlapping subproblems** and **optimal substructure**.

In plain words:

1. **Optimal substructure:** the answer to the big problem can be built from the answers to smaller versions of the same problem.
2. **Overlapping subproblems:** while solving the smaller versions, the *same* smaller problem is needed again and again.

### 1.1 The intuition: stop recomputing

Suppose someone asks you for the product of two huge numbers. You work it out once. If they ask the same question 1000 more times, you would not multiply again each time: you would **write the answer down** and read it back. DP does exactly that: **compute each distinct subproblem once, store it, and reuse it**.

There are two ways to avoid repeated work:

- **Remember** the answers (**memoization**, top-down), or
- **Reorganise the computation** so you never ask the same thing twice (**tabulation**, bottom-up, using loops).

### 1.2 Seeing the overlap: Fibonacci

```text
                      fib(5)
                    /        \
               fib(4)         fib(3)             <- fib(3) is needed here ...
              /     \         /    \
          fib(3)   fib(2)  fib(2)  fib(1)        <- ... and here
          /   \
      fib(2) fib(1)
```

`fib(3)` is computed twice, `fib(2)` three times. Each repeated call re-explores an entire subtree. For `fib(n)` the naive code makes about $2^n$ calls; memoization reduces it to $n$.

> **Space-time trade-off:** DP buys speed with memory (the cache or table). The skill is deciding what to store.

### 1.3 How to recognise a DP problem

| Clue in the problem | Typical DP flavour |
|---|---|
| "How many ways ...?" | counting DP (add the ways) |
| "Minimum / maximum ... ?" | optimisation DP (take min or max) |
| "Is it possible ...?" | boolean DP (or / and) |
| Each step you **choose** between a few options, and the remaining problem is the same shape | recursion with choices → DP |
| A brute-force recursion exists and the **same arguments repeat** | memoize it |

If instead the problem asks you to **list all** solutions, it is backtracking; DP gives a *value* (count, best, yes/no), not the list.

---

## 2. Greedy vs dynamic programming vs backtracking

All three are **problem-solving techniques**, not specific algorithms.

| | Greedy | Dynamic programming | Backtracking |
|---|---|---|---|
| Idea | Take the **locally best** choice at each step and never look back | Consider **all** choices, but reuse answers to repeated subproblems | Try all choices and undo them |
| Guarantees optimum? | Only if a local choice is provably safe | Yes (it explores all options, implicitly) | Yes (explicit) |
| Output | one answer | one value (best / count / feasible) | all solutions |
| Speed | fastest | polynomial (number of states × work per state) | exponential |

**The road analogy.** Two roads lead to the destination. One looks smooth, the other has potholes. Greedy picks the smooth road *now*. If, further on, the smooth road is closed, greedy is stuck. DP effectively evaluates **both roads all the way** and picks the best overall, which is why it costs more time than greedy but is correct in more situations.

**A concrete failure of greedy: coin change.** Coins $\{1, 3, 4\}$, amount $6$. Greedy ("take the biggest coin that fits") gives $4 + 1 + 1$ = 3 coins; the optimum is $3 + 3$ = 2 coins.

```python
def coin_change_greedy(coins, amount):
    coins = sorted(coins, reverse=True)
    count = 0
    for c in coins:
        count += amount // c
        amount %= c
    return count if amount == 0 else -1

print(coin_change_greedy([1, 3, 4], 6))   # 3   (4 + 1 + 1)  <- NOT optimal
# DP (section 11) returns 2 (3 + 3)
```

(Fractional knapsack, where you may take part of an item, *is* solved greedily by value/weight ratio; the 0/1 knapsack, where you take an item whole or not at all, needs DP. See §9.)

---

## 3. The DP workflow: four ways to write the same solution

You almost never jump straight to the best solution. **Write the plain recursion first, then optimise.** The four steps:

| Step | Name | What you do | Typical cost |
|---|---|---|---|
| 1 | **Recursion** (naive) | Express the answer in terms of smaller answers. Easy to write and correct, but slow (e.g. $O(2^n)$) | exponential |
| 2 | **Memoization** (top-down) | Same recursion + a cache so each distinct input is computed once | $O(\text{states} \times \text{work per state})$ |
| 3 | **Tabulation** (bottom-up) | Fill a table with loops, from the smallest subproblem upwards. No recursion | same time; faster in practice, no stack |
| 4 | **Space optimisation** | Keep only the part of the table you still need (e.g. the last two values) | same time, less memory |

> **"Tabulation" just means "filling a table".** Top-down uses recursion and starts from the big problem going down to base cases; bottom-up uses loops and starts from the base cases going up. Their time and space complexity are usually the same, but bottom-up is a bit faster (no function calls) and can often be space-optimised, which memoization cannot.

> **Interview advice.** Writing the recursion and then memoizing it is usually accepted as solving a DP problem. Writing a tabulated solution directly is much harder; the recursion is the intuitive part, so develop it first. Do the space optimisation only if asked or if you have time.

### 3.1 The memoization recipe (four steps)

1. **Write the recursion** (with base cases).
2. **Identify the changing parameters.** The cache is indexed by exactly the parameters that change between calls: one changing parameter → a 1-D cache, two → a 2-D cache. (Parameters that never change, e.g. the input array, are not part of the key.)
3. **Create the cache** (a dictionary, or an array filled with a sentinel like `-1` meaning "not computed yet").
4. **Check, compute, store:** at the start of the function return the cached value if present; otherwise compute it, **store it before returning**.

### 3.2 The tabulation recipe

1. **Define the state:** exactly what does `dp[i]` (or `dp[i][j]`) mean? (Write it in words!)
2. **Base cases:** fill the entries whose answer you know directly.
3. **Transition:** the formula giving `dp[i]` from smaller entries (this is the recursion's recursive case).
4. **Order:** loop so every entry you need is computed **before** it is used.
5. **Answer:** which cell holds the final answer (often `dp[n]` or `dp[n-1]`, sometimes the maximum over the table).
6. **(Optional) space optimisation:** if `dp[i]` only depends on the previous row / last few entries, keep only those.

---

## 4. The five-step framework for finding the subproblem

The hardest part of DP is finding the right **subproblem** (the "state"). A five-step method that works for many problems:

1. **Visualise examples.** Draw the problem. A very useful picture is a **directed acyclic graph (DAG)**: nodes are elements, an arrow means "this can follow that". Many DP problems become "find the best path in a DAG".
2. **Find a subproblem:** a simpler version of the same problem. A typical choice is "the best answer **ending at** (or starting from) position $k$".
3. **Find relationships among subproblems.** Ask: *to solve subproblem $k$, which smaller subproblems do I need?* (In the graph: which arrows lead into node $k$?)
4. **Generalise** the relationship into a formula that works for any $k$.
5. **Implement:** solve the subproblems in an order such that all prerequisites are solved first.

**Worked illustration (Longest Increasing Subsequence, full code in §15).** For `[1, 2, 5, 3, 4]`, draw an arrow $i \to j$ when $i < j$ and $a_i < a_j$. An increasing subsequence is a **path** in this graph, so the longest one is the longest path (counting nodes). Subproblem: "longest increasing subsequence **ending at index $k$**". To compute it you need the subproblems of all earlier smaller elements: $\text{LIS}(k) = 1 + \max\{\text{LIS}(j) : j < k,\ a_j < a_k\}$.

```text
DAG for [1, 2, 5, 3, 4]  (arrow i -> j whenever a[i] < a[j]):
  (1) ──► (2) ──► (5)       longest path ending at 5: 1 -> 2 -> 5  (len 3)
           │
           └──► (3) ──► (4) longest path ending at 4: 1 -> 2 -> 3 -> 4  (len 4)
```

> **Remember:** most of the effort in DP is *organising the information to find the right subproblem*. That is the skill practice builds.

---

## 5. Fibonacci Number (LeetCode 509)

> $F(0) = 0,\ F(1) = 1,\ F(n) = F(n-1) + F(n-2)$ for $n > 1$. Return $F(n)$.

Sequence: $0, 1, 1, 2, 3, 5, 8, 13, 21, ...$

We solve it in all four ways. **Learn the pattern here; every later problem repeats it.**

### 5.1 Step 1: naive recursion

```python
def fib_rec(n):
    if n == 0:
        return 0
    if n == 1:
        return 1
    return fib_rec(n - 1) + fib_rec(n - 2)

print(fib_rec(10))    # 55
```

- **Time $O(2^n)$** (the call tree doubles every level; a tighter bound is $O(1.618^n)$).
- **Space $O(n)$** (recursion depth).
- It works (and passes small tests) but `fib_rec(48)` would take hours.

### 5.2 Step 2: top-down with memoization

Every call is determined by the single value `n`, so the cache is 1-D.

```python
def fib_memo(n):
    memo = {0: 0, 1: 1}                      # base cases pre-loaded

    def f(x):
        if x in memo:                        # already known -> O(1)
            return memo[x]
        memo[x] = f(x - 1) + f(x - 2)        # compute ONCE, remember
        return memo[x]

    return f(n)

print(fib_memo(10), fib_memo(50))            # 55 12586269025
```

**Why it is fast:** `f(6)` goes straight down the left side to the base cases, filling the cache on the way back (`f(2)=1`, `f(3)=2`, `f(4)=3`, ...). When `f(5)` later asks for `f(3)`, it is a dictionary lookup. Half of the tree disappears.

```text
f(6) -> f(5) -> f(4) -> f(3) -> f(2) -> base cases
(then, unwinding: f(2)=1 stored, f(3)=2 stored, f(4)=3 stored, f(5)=5 stored, f(6)=8 stored;
 every other request is just a lookup)
```

The same idea with an array and a `-1` sentinel ("not computed yet"):

```python
def fib_memo_array(n):
    dp = [-1] * (n + 1)                      # size n+1 so index n exists

    def f(x):
        if x <= 1:
            return x
        if dp[x] != -1:                      # already computed?
            return dp[x]
        dp[x] = f(x - 1) + f(x - 2)          # store BEFORE returning
        return dp[x]

    return f(n)

print(fib_memo_array(30))                    # 832040
```

Or let Python do the caching:

```python
from functools import lru_cache

@lru_cache(maxsize=None)
def fib_lru(n):
    return n if n < 2 else fib_lru(n - 1) + fib_lru(n - 2)

print(fib_lru(80))                           # 23416728348467685
```

- **Time $O(n)$** (each value computed once), **space $O(n)$** (cache + recursion stack of depth $n$).
- It is called **top-down** because we start from the big problem $n$ and recurse down to the base cases.

### 5.3 Step 3: bottom-up tabulation

Start from the base cases and fill upward. Index $i$ of the table holds $F(i)$.

```python
def fib_tab(n):
    if n <= 1:
        return n
    dp = [0] * (n + 1)          # n+1 slots: dp[0] .. dp[n]
    dp[0], dp[1] = 0, 1         # base cases
    for i in range(2, n + 1):   # smallest subproblems first
        dp[i] = dp[i - 1] + dp[i - 2]
    return dp[n]

print(fib_tab(10))              # 55
```

```text
index : 0  1  2  3  4  5   6   7
dp    : 0  1  1  2  3  5   8  13     each cell = sum of the two before it
```

- **Time $O(n)$, space $O(n)$**, but no recursion: no stack overflow and fewer function calls, so it is generally faster than top-down.
- **Why bother with recursion first?** For this problem the loop is obvious. For harder problems writing the loop *directly* is difficult, whereas the recursion is intuitive; so you derive the recurrence recursively, then convert.

### 5.4 Step 4: space optimisation

`dp[i]` needs only `dp[i-1]` and `dp[i-2]`; keep just two variables.

```python
def fib_opt(n):
    if n <= 1:
        return n
    prev, cur = 0, 1                   # F(0), F(1)
    for _ in range(2, n + 1):
        prev, cur = cur, prev + cur    # slide the window forward by one
    return cur

print(fib_opt(10), fib_opt(90))        # 55 2880067194370816120
```

```text
prev cur            (the window slides)
0    1     -> next = 1
1    1     -> next = 2
1    2     -> next = 3
2    3     -> next = 5   ...
```

**Time $O(n)$, space $O(1)$.** Memoization cannot be optimised like this, which is one reason tabulation is preferred when you have the time.

### 5.5 Summary

| Approach | Time | Space |
|---|---|---|
| Naive recursion | $O(2^n)$ | $O(n)$ stack |
| Memoization (top-down) | $O(n)$ | $O(n)$ |
| Tabulation (bottom-up) | $O(n)$ | $O(n)$ |
| Two variables | $O(n)$ | $O(1)$ |
| Matrix power / fast doubling | $O(\log n)$ | $O(1)$ (a mathematical trick, not a general DP technique) |

```python
def fib_fast_doubling(n):
    """O(log n): uses F(2k) = F(k)(2F(k+1) - F(k)) and F(2k+1) = F(k)^2 + F(k+1)^2."""
    def helper(k):
        if k == 0:
            return (0, 1)                       # (F(0), F(1))
        a, b = helper(k // 2)                   # (F(m), F(m+1)) with m = k // 2
        c = a * (2 * b - a)                     # F(2m)
        d = a * a + b * b                       # F(2m + 1)
        return (d, c + d) if k % 2 else (c, d)
    return helper(n)[0]

print(fib_fast_doubling(10), fib_fast_doubling(90) == fib_opt(90))   # 55 True
```

---

## 6. Climbing Stairs (LeetCode 70)

> You climb a staircase with $n$ steps. Each time you can climb **1 or 2** steps. In how many distinct ways can you reach the top?

This is **exactly Fibonacci** in disguise.

**Think backwards from the top.** To stand on step $n$, your last move was either from step $n-1$ (a 1-step) or from step $n-2$ (a 2-step). Therefore

$$\text{ways}(n) = \text{ways}(n-1) + \text{ways}(n-2).$$

**Base cases:** $\text{ways}(1) = 1$ (one way), $\text{ways}(2) = 2$ ($1+1$ or $2$). (Also $\text{ways}(0) = 1$: "stay at the bottom" counts as one way.)

```text
n = 3:  1+1+1,  1+2,  2+1    -> 3 ways = ways(2) + ways(1) = 2 + 1
n = 4:  5 ways = ways(3) + ways(2) = 3 + 2
```

```python
# the four styles in one place
from functools import lru_cache

def climb_rec(n):
    if n <= 2:
        return n
    return climb_rec(n - 1) + climb_rec(n - 2)               # O(2^n)

def climb_memo(n):
    @lru_cache(maxsize=None)
    def f(k):
        return k if k <= 2 else f(k - 1) + f(k - 2)
    return f(n)                                              # O(n) time, O(n) space

def climb_tab(n):
    if n <= 2:
        return n
    dp = [0] * (n + 1)
    dp[1], dp[2] = 1, 2
    for i in range(3, n + 1):
        dp[i] = dp[i - 1] + dp[i - 2]
    return dp[n]                                             # O(n) time, O(n) space

def climb_opt(n):
    if n <= 2:
        return n
    a, b = 1, 2                                              # ways(1), ways(2)
    for _ in range(3, n + 1):
        a, b = b, a + b
    return b                                                 # O(n) time, O(1) space

print([climb_opt(n) for n in range(1, 9)])    # [1, 2, 3, 5, 8, 13, 21, 34]
print(climb_rec(10) == climb_memo(10) == climb_tab(10) == climb_opt(10))   # True
```

**Generalisation:** if you may climb any step size from a set $S$, then $\text{ways}(n) = \sum_{s \in S} \text{ways}(n - s)$ (for $n - s \ge 0$). This is a counting DP; with three step sizes it is "tribonacci".

```python
def climb_general(n, steps):
    dp = [0] * (n + 1)
    dp[0] = 1                                    # one way to be at the start
    for i in range(1, n + 1):
        for s in steps:
            if i - s >= 0:
                dp[i] += dp[i - s]
    return dp[n]

print(climb_general(5, [1, 2]), climb_general(5, [1, 2, 3]))   # 8 13
```

---

## 7. Min Cost Climbing Stairs (LeetCode 746)

> `cost[i]` is the price of stepping **from** stair `i`. Paying it lets you climb **1 or 2** stairs. You may start at index 0 or 1. Return the minimum total cost to reach **the top** (one position past the last stair).

**Example:** `cost = [10, 15, 20]` → `15` (start at index 1, pay 15, jump 2 to the top).
`cost = [1, 100, 1, 1, 1, 100, 1, 1, 100, 1]` → `6`.

**State:** `dp[i]` = minimum cost to **arrive at** position `i` (position $n$ = the top).

**Transition:** you reach `i` from `i-1` (having paid `cost[i-1]`) or from `i-2` (having paid `cost[i-2]`):

$$dp[i] = \min\big(dp[i-1] + cost[i-1],\ dp[i-2] + cost[i-2]\big).$$

**Base cases:** `dp[0] = dp[1] = 0` (you can start on either for free). **Answer:** `dp[n]`.

**Trace for `cost = [10, 15, 20]` ($n = 3$):**
```text
position :  0     1      2       3 (the top, past last stair)
cost     : 10    15     20       -
dp[i]    :  0     0     10      15   <- min(dp[2]+20=30, dp[1]+15=15) = 15
```

```python
def min_cost_climbing(cost):
    n = len(cost)
    dp = [0] * (n + 1)                            # dp[i] = cheapest way to stand on position i
    for i in range(2, n + 1):
        dp[i] = min(dp[i - 1] + cost[i - 1],
                    dp[i - 2] + cost[i - 2])
    return dp[n]

def min_cost_opt(cost):                           # O(1) space
    a = b = 0                                     # dp[i-2], dp[i-1]
    for i in range(2, len(cost) + 1):
        a, b = b, min(b + cost[i - 1], a + cost[i - 2])
    return b

print(min_cost_climbing([10, 15, 20]))                          # 15
print(min_cost_climbing([1, 100, 1, 1, 1, 100, 1, 1, 100, 1]))  # 6
print(min_cost_opt([1, 100, 1, 1, 1, 100, 1, 1, 100, 1]))       # 6

# independent brute force: recurse FORWARD from a starting stair (pay, then jump 1 or 2)
import random
def brute(cost):
    n = len(cost)
    def f(i):                       # cost to finish when standing on stair i
        if i >= n:
            return 0                # already at (or past) the top
        return cost[i] + min(f(i + 1), f(i + 2))
    return min(f(0), f(1))
for _ in range(200):
    c = [random.randint(0, 20) for _ in range(random.randint(2, 12))]
    assert min_cost_climbing(c) == min_cost_opt(c) == brute(c)
print("verified")
```

**Complexity:** $O(n)$ time; $O(n)$ space (or $O(1)$ with two variables).

---

## 8. House Robber (LeetCode 198) and House Robber II

> Houses stand in a line; `nums[i]` is the money in house `i`. You cannot rob **two adjacent houses**. Return the maximum money you can rob.

**Example:** `[2, 7, 9, 3, 1]` → `12` (rob $2 + 9 + 1$).

> **Greedy fails:** "rob every other house" is not always optimal. For `[2, 1, 1, 2]` the two alternating choices give $2 + 1 = 3$ either way, but robbing the first and last houses gives $2 + 2 = 4$ (you may skip **two** houses in a row). We must consider all valid selections, which is a DP.

### 8.1 Step 1: the recursion (take / not take)

Standing at house `i` you have two choices:

- **Take** it: you earn `nums[i]`, but you must skip house `i+1`, so continue from `i + 2`.
- **Not take** it: continue from `i + 1`.

$$f(i) = \max\big(\ nums[i] + f(i+2),\ \ f(i+1)\ \big), \qquad f(i) = 0 \text{ for } i \ge n.$$

(The base case: no houses left → $0$.) The answer is `f(0)`.

```python
def rob_rec(nums):
    n = len(nums)
    def f(i):
        if i >= n:
            return 0
        take = nums[i] + f(i + 2)
        not_take = f(i + 1)
        return max(take, not_take)
    return f(0)

print(rob_rec([2, 7, 9, 3, 1]))    # 12
```

This builds the same exponential tree as Fibonacci: `f(2)` and `f(3)` are each reached through several paths. **Time $O(2^n)$.**

### 8.2 Step 2: memoization

Only `i` changes → a 1-D cache of size $n$.

```python
from functools import lru_cache

def rob_memo(nums):
    n = len(nums)

    @lru_cache(maxsize=None)
    def f(i):
        if i >= n:
            return 0
        return max(nums[i] + f(i + 2), f(i + 1))

    return f(0)

print(rob_memo([2, 7, 9, 3, 1]))   # 12
```

**Time $O(n)$, space $O(n)$.**

### 8.3 Step 3: tabulation

Define **`dp[i]` = the most money obtainable using houses `0..i`**.

- `dp[0] = nums[0]`.
- `dp[1] = max(nums[0], nums[1])` (two adjacent houses: you can only take one, take the richer).
- For $i \ge 2$: either **skip** house `i` (`dp[i-1]`) or **take** it and use the best from houses up to `i-2`:

$$dp[i] = \max\big(dp[i-1],\ dp[i-2] + nums[i]\big).$$

```python
def rob_tab(nums):
    n = len(nums)
    if n == 1:
        return nums[0]                           # corner case: a single house
    dp = [0] * n
    dp[0] = nums[0]
    dp[1] = max(nums[0], nums[1])
    for i in range(2, n):
        dp[i] = max(dp[i - 1], dp[i - 2] + nums[i])
    return dp[n - 1]

print(rob_tab([2, 7, 9, 3, 1]))    # 12
```

**Trace for `[2, 7, 9, 3, 1]`:**

```text
i       : 0   1   2   3   4
nums    : 2   7   9   3   1
dp[i]   : 2   7  11  11  12
          |   |   |   |   +- max(dp[3]=11, dp[2]+1 = 12) = 12
          |   |   |   +----- max(dp[2]=11, dp[1]+3 = 10) = 11
          |   |   +--------- max(dp[1]=7,  dp[0]+9 = 11) = 11
          |   +------------- max(2, 7) = 7
          +----------------- 2
```

### 8.4 Step 4: space optimisation

Only the previous two entries are used.

```python
def rob(nums):
    prev2, prev1 = 0, 0               # best up to i-2, best up to i-1
    for x in nums:
        prev2, prev1 = prev1, max(prev1, prev2 + x)
    return prev1

print(rob([2, 7, 9, 3, 1]), rob([1, 2, 3, 1]), rob([5]))    # 12 4 5
```

**Time $O(n)$, space $O(1)$.**

```python
# verify against brute force: try every subset with no two adjacent houses
from itertools import combinations
import random

def rob_brute(nums):
    n, best = len(nums), 0
    for r in range(n + 1):
        for idx in combinations(range(n), r):
            if all(b - a > 1 for a, b in zip(idx, idx[1:])):      # no adjacent pair
                best = max(best, sum(nums[i] for i in idx))
    return best

for _ in range(300):
    a = [random.randint(0, 15) for _ in range(random.randint(1, 10))]
    assert rob(a) == rob_tab(a) == rob_memo(a) == rob_rec(a) == rob_brute(a)
print("House Robber verified")
```

### 8.5 House Robber II (LeetCode 213): circular street

Now the **last house is adjacent to the first**. Hint: you cannot rob both the first and the last. So the answer is the better of two **linear** problems:

- exclude the **last** house (houses `0..n-2`), or
- exclude the **first** house (houses `1..n-1`).

Any valid circular choice avoids at least one of the two, so it appears in one of these cases. (Unlike "next greater element" with a duplicated array, simply duplicating the array does not work here.)

```python
def rob_circular(nums):
    if len(nums) == 1:
        return nums[0]
    return max(rob(nums[:-1]), rob(nums[1:]))

print(rob_circular([2, 3, 2]), rob_circular([1, 2, 3, 1]), rob_circular([1, 2, 3]))   # 3 4 3

def rob_circular_brute(nums):
    n, best = len(nums), 0
    for r in range(n + 1):
        for idx in combinations(range(n), r):
            s = set(idx)
            ok = all((i + 1) % n not in s for i in idx) if n > 1 else True
            if ok:
                best = max(best, sum(nums[i] for i in idx))
    return best

for _ in range(300):
    a = [random.randint(0, 15) for _ in range(random.randint(1, 9))]
    assert rob_circular(a) == rob_circular_brute(a)
print("House Robber II verified")
```

---

## 9. The take / not-take pattern: Knapsack

Knapsack is not just one problem; it is a **pattern** that solves a large family of problems. The pattern: for each item you make a binary decision, **take it or not take it**, subject to a limit.

### 9.1 The three knapsacks

| Variant | Rule | Technique |
|---|---|---|
| **Fractional** knapsack | You may take a **fraction** of an item | **Greedy**: sort by value/weight ratio |
| **0/1** knapsack | Each item **once** or not at all | **DP** (take / not take) |
| **Unbounded** knapsack | Each item **any number of times** | **DP** (take and *stay* on the same item) |

> **0/1 knapsack has no greedy or formula shortcut:** you must (implicitly) consider all combinations, and the DP does so efficiently.

### 9.2 The 0/1 knapsack problem

> You have $n$ items with `values[i]` and `weights[i]`, and a knapsack of capacity $W$. Choose items (each at most once) with total weight $\le W$ to **maximise total value**.

**Example:** `values = [10, 5, 8, 5, 3]`, `weights = [3, 2, 4, 6, 4]`, $W = 6$.

Candidate selections: $\{10, 5\}$ weighs $3 + 2 = 5 \le 6$ with value $15$; $\{8, 5\}$ (weights 4 + 2) has value $13$; a single $10$ gives $10$. The best is **15**.

**The recursion** (state: current item `i`, remaining capacity `cap`):

- **Base case:** `i == n` (no items left) → $0$.
- **Not take:** `f(i + 1, cap)`.
- **Take** (only allowed if `weights[i] <= cap`): `values[i] + f(i + 1, cap - weights[i])`.
- Answer = the maximum of the two.

```text
                 f(0, 6)
         take 10 /      \ skip
        f(1, 3)          f(1, 6)
        /     \           /    \
   f(2,1)   f(2,3)     f(2,4)  f(2,6) ...      <- many repeated (i, cap) pairs
```

```python
def knapsack_rec(values, weights, W):
    n = len(values)
    def f(i, cap):
        if i == n:
            return 0
        best = f(i + 1, cap)                               # not take
        if weights[i] <= cap:                              # take (if it fits)
            best = max(best, values[i] + f(i + 1, cap - weights[i]))
        return best
    return f(0, W)

print(knapsack_rec([10, 5, 8, 5, 3], [3, 2, 4, 6, 4], 6))   # 15
```

Time $O(2^n)$.

**Memoization.** *Two* parameters change (`i` and `cap`), so the cache is **2-D**: $n \times (W + 1)$ entries.

```python
from functools import lru_cache

def knapsack_memo(values, weights, W):
    n = len(values)

    @lru_cache(maxsize=None)
    def f(i, cap):
        if i == n:
            return 0
        best = f(i + 1, cap)
        if weights[i] <= cap:
            best = max(best, values[i] + f(i + 1, cap - weights[i]))
        return best

    return f(0, W)

print(knapsack_memo([10, 5, 8, 5, 3], [3, 2, 4, 6, 4], 6))   # 15
```

**Time $O(n \cdot W)$, space $O(n \cdot W)$.**

**Tabulation.** `dp[i][w]` = best value using only the **first `i` items** with capacity `w`.

$$dp[i][w] = \begin{cases} dp[i-1][w] & weights[i-1] > w \\ \max\big(dp[i-1][w],\ values[i-1] + dp[i-1][w - weights[i-1]]\big) & \text{otherwise} \end{cases}$$

Row $0$ (no items) is all $0$.

```python
def knapsack_tab(values, weights, W):
    n = len(values)
    dp = [[0] * (W + 1) for _ in range(n + 1)]       # (n+1) x (W+1), row 0 = no items
    for i in range(1, n + 1):
        for w in range(W + 1):
            dp[i][w] = dp[i - 1][w]                  # not take
            if weights[i - 1] <= w:                  # take
                dp[i][w] = max(dp[i][w], values[i - 1] + dp[i - 1][w - weights[i - 1]])
    return dp[n][W]

print(knapsack_tab([10, 5, 8, 5, 3], [3, 2, 4, 6, 4], 6))    # 15
```

```text
knapsack_tab([10, 5, 8, 5, 3], [3, 2, 4, 6, 4], W=6)  2-D DP table:
       w:  0   1   2   3   4   5   6
  i=0 ()   0   0   0   0   0   0   0
  i=1 (10) 0   0   0  10  10  10  10   <- item 0 (v=10, wt=3)
  i=2 (5)  0   0   5  10  10 [15] 15   <- item 1 (v=5,  wt=2): 5 + dp[1][3] = 15
  i=3 (8)  0   0   5  10  10  15  15
  i=4 (5)  0   0   5  10  10  15  15
  i=5 (3)  0   0   5  10  10  15 [15]  <- final answer dp[5][6] = 15
```

**Space optimisation to 1-D.** Row `i` depends only on row `i-1`. Use one array and loop the capacity **downwards**, so `dp[w - weight]` still holds the *previous* item's value (the item is not reused).

```text
Why DOWNWARD matters for item (v=10, wt=3) on dp = [0, 0, 0, 0, 0, 0, 0]:
  Downward (w=6 down to 3): dp[6] reads old dp[3]=0 -> 10; ... dp[3] reads old dp[0]=0 -> 10
  Upward   (w=3 up to 6):   dp[3] becomes 10 FIRST, then dp[6] reads NEW dp[3]=10 -> 20 (reused item twice!)
```

```python
def knapsack_1d(values, weights, W):
    dp = [0] * (W + 1)
    for v, wt in zip(values, weights):
        for w in range(W, wt - 1, -1):               # DOWNWARD: each item used at most once
            dp[w] = max(dp[w], v + dp[w - wt])
    return dp[W]

print(knapsack_1d([10, 5, 8, 5, 3], [3, 2, 4, 6, 4], 6))     # 15
```

**Which items were chosen (reconstruction)?** Walk back through the 2-D table: if `dp[i][w] != dp[i-1][w]` item `i-1` was taken.

```python
def knapsack_items(values, weights, W):
    n = len(values)
    dp = [[0] * (W + 1) for _ in range(n + 1)]
    for i in range(1, n + 1):
        for w in range(W + 1):
            dp[i][w] = dp[i - 1][w]
            if weights[i - 1] <= w:
                dp[i][w] = max(dp[i][w], values[i - 1] + dp[i - 1][w - weights[i - 1]])
    chosen, w = [], W
    for i in range(n, 0, -1):
        if dp[i][w] != dp[i - 1][w]:                 # item i-1 made a difference -> taken
            chosen.append(i - 1)
            w -= weights[i - 1]
    return dp[n][W], chosen[::-1]

print(knapsack_items([10, 5, 8, 5, 3], [3, 2, 4, 6, 4], 6))   # (15, [0, 1])
```

```python
# verification against brute force over all subsets
import random
from itertools import combinations

def knapsack_brute(values, weights, W):
    n, best = len(values), 0
    for r in range(n + 1):
        for idx in combinations(range(n), r):
            if sum(weights[i] for i in idx) <= W:
                best = max(best, sum(values[i] for i in idx))
    return best

for _ in range(300):
    n = random.randint(1, 8)
    v = [random.randint(1, 20) for _ in range(n)]
    wt = [random.randint(1, 8) for _ in range(n)]
    W = random.randint(0, 20)
    ref = knapsack_brute(v, wt, W)
    assert knapsack_rec(v, wt, W) == knapsack_memo(v, wt, W) == knapsack_tab(v, wt, W) == knapsack_1d(v, wt, W) == ref
print("0/1 knapsack verified")
```

### 9.3 Unbounded knapsack

Each item can be taken **any number of times**. The only change in the recursion: after taking item `i`, **stay on `i`** (`f(i, cap - w)` instead of `f(i + 1, ...)`), because it may be taken again.

```python
def unbounded_knapsack_rec(values, weights, W):
    n = len(values)
    @lru_cache(maxsize=None)
    def f(i, cap):
        if i == n:
            return 0
        best = f(i + 1, cap)                                   # not take: move on
        if weights[i] <= cap:
            best = max(best, values[i] + f(i, cap - weights[i]))   # take: STAY at i
        return best
    return f(0, W)

print(unbounded_knapsack_rec([10, 5, 8, 5, 3], [3, 2, 4, 6, 4], 6))   # 20  (item 0 twice)
```

In the 1-D table, loop the capacity **upwards** so an item can be reused within the same pass:

```python
def unbounded_knapsack_1d(values, weights, W):
    dp = [0] * (W + 1)
    for v, wt in zip(values, weights):
        for w in range(wt, W + 1):                 # UPWARD: item may be reused
            dp[w] = max(dp[w], v + dp[w - wt])
    return dp[W]

print(unbounded_knapsack_1d([10, 5, 8, 5, 3], [3, 2, 4, 6, 4], 6))    # 20
```

> **The one-line difference:** 0/1 loops the capacity **downward** (each item once); unbounded loops it **upward** (each item many times).

### 9.4 Fractional knapsack (greedy, for contrast)

When fractions are allowed, take items in decreasing value/weight ratio:

```python
def fractional_knapsack(values, weights, W):
    items = sorted(zip(values, weights), key=lambda t: t[0] / t[1], reverse=True)
    total = 0.0
    for v, wt in items:
        take = min(wt, W)                  # whole item, or the fraction that still fits
        total += v * take / wt
        W -= take
        if W == 0:
            break
    return total

print(fractional_knapsack([60, 100, 120], [10, 20, 30], 50))   # 240.0
```

### 9.5 Why this pattern matters

Whenever a problem says "choose a subset of items subject to a limit", think take / not take: subset sum, equal partition, coin change, target sum, last stone weight, and many more are knapsack in disguise.

---

## 10. Partition Equal Subset Sum (LeetCode 416)

> Given an array of positive integers, can it be **split into two subsets with equal sums**?

**Examples:** `[1, 5, 11, 5]` → `True` ($[1, 5, 5]$ and $[11]$); `[1, 2, 3, 5]` → `False`.

### 10.1 Reduce to subset sum

1. Let `total = sum(nums)`. If `total` is **odd** → impossible → `False`.
2. Otherwise each part must sum to `target = total / 2`.
3. If we can find **any subset with sum `target`**, the remaining elements automatically sum to `total - target = target`. So we do not build two subsets, only **search for one subset summing to `target`**.
4. Quick base case: fewer than 2 elements → `False`.

For `[8, 1, 3, 4, 8]`: total $24$, target $12$; subset $\{8, 4\}$ sums to $12$.

### 10.2 Recursion → memoization (take / not take)

State: index `i` and current sum `s` of the chosen elements.

- `s == target` → `True`.
- `s > target` or `i == n` → `False`.
- Otherwise `True` if **taking** or **not taking** `nums[i]` can still work. (We only need *one* success, so use `or`, not max.)

```python
from functools import lru_cache

def can_partition_memo(nums):
    total = sum(nums)
    if total % 2 or len(nums) < 2:
        return False
    target = total // 2
    n = len(nums)

    @lru_cache(maxsize=None)
    def f(i, s):
        if s == target:
            return True
        if s > target or i == n:
            return False
        return f(i + 1, s + nums[i]) or f(i + 1, s)        # take  or  not take

    return f(0, 0)

print(can_partition_memo([1, 5, 11, 5]), can_partition_memo([1, 2, 3, 5]))   # True False
```

Two parameters change (`i` from $0$ to $n-1$, `s` from $0$ to `target`), so the table is $n \times (\text{target}+1)$.

### 10.3 Tabulation (boolean 1-D)

`dp[s]` = "can some subset of the items seen so far sum to exactly `s`?" Start with `dp[0] = True` (empty subset). For each number, update sums **downwards** (each element once, as in 0/1 knapsack):

```python
def can_partition(nums):
    total = sum(nums)
    if total % 2:
        return False
    target = total // 2
    dp = [False] * (target + 1)
    dp[0] = True                                      # sum 0 is always reachable
    for x in nums:
        for s in range(target, x - 1, -1):            # downward: use each x at most once
            dp[s] = dp[s] or dp[s - x]
    return dp[target]

print(can_partition([1, 5, 11, 5]), can_partition([1, 2, 3, 5]), can_partition([100]))
# True False False
```

**Time $O(n \cdot \text{target})$, space $O(\text{target})$.**

A one-line Python trick: keep the set of reachable sums as the **bits of an integer**:

```python
def can_partition_bits(nums):
    total = sum(nums)
    if total % 2:
        return False
    reach = 1                                 # bit s set  <=>  sum s reachable
    for x in nums:
        reach |= reach << x
    return bool(reach >> (total // 2) & 1)

print(can_partition_bits([1, 5, 11, 5]))      # True
```

```python
import random
from itertools import combinations

def partition_brute(nums):
    total = sum(nums)
    if total % 2:
        return False
    return any(sum(c) == total // 2 for r in range(len(nums) + 1) for c in combinations(nums, r))

for _ in range(300):
    a = [random.randint(1, 9) for _ in range(random.randint(1, 9))]
    assert can_partition(a) == partition_brute(a) == can_partition_bits(a) == can_partition_memo(a)
print("partition verified")
```

---

## 11. Coin Change (LeetCode 322) and Coin Change II

### 11.1 Coin Change: fewest coins

> Given coin values `coins` (unlimited supply of each) and an `amount`, return the **fewest coins** that make up the amount, or `-1` if impossible.

This is the **unbounded knapsack**: coins = items with "weight" = coin value, you want to *minimise the number of items*, and you must fill the capacity *exactly*.

**Examples:** `coins = [1, 2, 5], amount = 11` → `3` ($5 + 5 + 1$); `coins = [2], amount = 3` → `-1`; `amount = 0` → `0`.

**State:** `dp[a]` = fewest coins to make amount `a`.

**Transition:** the last coin used was some `c`, so $dp[a] = 1 + \min_c dp[a - c]$ over coins with $c \le a$. **Base:** `dp[0] = 0`. Unreachable amounts hold $\infty$.

```text
coins = [1, 2, 5], amount = 11
a      : 0 1 2 3 4 5 6 7 8 9 10 11
dp[a]  : 0 1 1 2 2 1 2 2 3 3  2  3       dp[11] = 1 + min(dp[10], dp[9], dp[6]) = 1 + 2 = 3
```

```python
import math

def coin_change(coins, amount):
    dp = [math.inf] * (amount + 1)
    dp[0] = 0                                           # zero coins make amount 0
    for a in range(1, amount + 1):
        for c in coins:
            if c <= a and dp[a - c] + 1 < dp[a]:
                dp[a] = dp[a - c] + 1
    return dp[amount] if dp[amount] != math.inf else -1

print(coin_change([1, 2, 5], 11))     # 3
print(coin_change([2], 3))            # -1
print(coin_change([1], 0))            # 0
print(coin_change([1, 3, 4], 6))      # 2   (3 + 3), where greedy gave 3 coins
```

**Top-down version:**

```python
from functools import lru_cache

def coin_change_memo(coins, amount):
    @lru_cache(maxsize=None)
    def f(a):
        if a == 0:
            return 0
        if a < 0:
            return math.inf
        return 1 + min((f(a - c) for c in coins), default=math.inf)
    ans = f(amount)
    return ans if ans != math.inf else -1

print(coin_change_memo([1, 2, 5], 11))   # 3
```

> With deep recursion (large `amount`) the top-down version may hit Python's recursion limit; the table version does not.

**Complexity:** time $O(\text{amount} \times \#\text{coins})$, space $O(\text{amount})$.

### 11.2 Coin Change II: count the ways (combinations)

> How many **combinations** of coins make `amount`? (Order does not matter: $1+2$ and $2+1$ count once.)

`dp[a]` = number of ways to make `a`. **The loop order is crucial:** put the **coins in the outer loop** so each combination is counted once in a fixed coin order. (Amount outer, coins inner would count *permutations*, like Climbing Stairs.)

```text
coins = [1, 2, 5], amount = 5:
  coins OUTER (combinations): dp = [1, 1, 2, 2, 3, 4]  -> 4 ways: (5), (2+2+1), (2+1+1+1), (1*5)
  amount OUTER (permutations): dp = [1, 1, 2, 3, 5, 9] -> 9 ways (counts 1+2+2, 2+1+2, 2+2+1 separately)
```

```python
def change_ways(coins, amount):
    dp = [0] * (amount + 1)
    dp[0] = 1                                   # one way to make 0: take nothing
    for c in coins:                             # coins OUTER -> combinations
        for a in range(c, amount + 1):
            dp[a] += dp[a - c]
    return dp[amount]

print(change_ways([1, 2, 5], 5))     # 4   (5, 2+2+1, 2+1+1+1, 1+1+1+1+1)
print(change_ways([2], 3))           # 0
```

```python
# verify both coin problems against brute-force recursion
import random

def coin_min_brute(coins, amount):
    best = math.inf
    def go(rem, used):
        nonlocal best
        if rem == 0:
            best = min(best, used); return
        for c in coins:
            if c <= rem:
                go(rem - c, used + 1)
    go(amount, 0)
    return best if best != math.inf else -1

def ways_brute(coins, amount):
    def go(i, rem):
        if rem == 0: return 1
        if i == len(coins) or rem < 0: return 0
        return go(i, rem - coins[i]) + go(i + 1, rem)
    return go(0, amount)

for _ in range(200):
    cs = random.sample(range(1, 8), random.randint(1, 3))
    amt = random.randint(0, 14)
    assert coin_change(cs, amt) == coin_min_brute(cs, amt) == coin_change_memo(cs, amt)
    assert change_ways(cs, amt) == ways_brute(cs, amt)
print("coin change verified")
```

---

## 12. Grid DP: Unique Paths, Unique Paths II, Minimum Path Sum, Triangle

Matrix problems are DP problems where the **state is a cell** `(i, j)` and the answer for a cell depends on the cells **above** and to the **left** (when you may only move right or down).

> **Key relation:** if you can only move right/down, you can arrive at a cell **only from the cell above or the cell to its left**. So the best/count for a cell combines those two.

### 12.1 Unique Paths (LeetCode 62)

> An `m x n` grid; a robot starts top-left and may move **right or down**. How many paths reach the bottom-right?

`dp[i][j]` = number of paths to cell `(i, j)`.

- **First row and first column:** only one way (straight line) → `1`.
- **Others:** `dp[i][j] = dp[i-1][j] + dp[i][j-1]` (from above + from the left).

```text
 m = 3, n = 4                         1-D row update (unique_paths_1d):
 1  1  1  1                             initial: [1, 1, 1, 1]
 1  2  3  4                             after row 1: [1, 2, 3, 4]
 1  3  6 10        answer = 10          after row 2: [1, 3, 6, 10]
```

```python
def unique_paths(m, n):
    dp = [[1] * n for _ in range(m)]                 # first row/column stay 1
    for i in range(1, m):
        for j in range(1, n):
            dp[i][j] = dp[i - 1][j] + dp[i][j - 1]
    return dp[m - 1][n - 1]

def unique_paths_1d(m, n):                           # O(n) space: one row, updated in place
    row = [1] * n
    for _ in range(1, m):
        for j in range(1, n):
            row[j] += row[j - 1]                     # row[j] (above) + row[j-1] (left)
    return row[-1]

from math import comb
print(unique_paths(3, 4), unique_paths_1d(3, 7), unique_paths(18, 18) == comb(34, 17))
# 10 28 True
```

(Closed form: $\binom{m+n-2}{m-1}$; the DP is Pascal's triangle again. Same recurrence as the grid-paths recursion in the recursion guide.)

### 12.2 Unique Paths II (LeetCode 63): with obstacles

An obstacle cell (`1`) cannot be entered: its count is `0`.

```python
def unique_paths_obstacles(grid):
    m, n = len(grid), len(grid[0])
    dp = [[0] * n for _ in range(m)]
    for i in range(m):
        for j in range(n):
            if grid[i][j] == 1:
                dp[i][j] = 0                          # blocked
            elif i == 0 and j == 0:
                dp[i][j] = 1                          # start
            else:
                up = dp[i - 1][j] if i > 0 else 0
                left = dp[i][j - 1] if j > 0 else 0
                dp[i][j] = up + left
    return dp[m - 1][n - 1]

print(unique_paths_obstacles([[0, 0, 0], [0, 1, 0], [0, 0, 0]]))   # 2
print(unique_paths_obstacles([[0, 1], [0, 0]]))                    # 1
print(unique_paths_obstacles([[1, 0]]))                            # 0 (start blocked)
```

### 12.3 Minimum Path Sum (LeetCode 64)

> Each cell has a cost; move only right or down from top-left to bottom-right. Return the minimum total cost.

`dp[i][j]` = minimum cost to reach `(i, j)`.

- **Start:** `dp[0][0] = grid[0][0]`.
- **First row:** `dp[0][j] = dp[0][j-1] + grid[0][j]` (a prefix sum; the only way in is from the left).
- **First column:** `dp[i][0] = dp[i-1][0] + grid[i][0]` (only from above).
- **Others:** `dp[i][j] = grid[i][j] + min(dp[i-1][j], dp[i][j-1])`.

```text
grid:  1 3 1        dp:  1 4 5
       1 5 1             2 7 6
       4 2 1             6 8 7      answer 7   (path 1 -> 3 -> 1 -> 1 -> 1)
```

```python
def min_path_sum(grid):
    m, n = len(grid), len(grid[0])
    dp = [[0] * n for _ in range(m)]
    dp[0][0] = grid[0][0]
    for j in range(1, n):                                  # first row
        dp[0][j] = dp[0][j - 1] + grid[0][j]
    for i in range(1, m):                                  # first column
        dp[i][0] = dp[i - 1][0] + grid[i][0]
    for i in range(1, m):
        for j in range(1, n):
            dp[i][j] = grid[i][j] + min(dp[i - 1][j], dp[i][j - 1])
    return dp[m - 1][n - 1]

print(min_path_sum([[1, 3, 1], [1, 5, 1], [4, 2, 1]]))     # 7
print(min_path_sum([[1, 2, 3], [4, 5, 6]]))                # 12
```

**Complexity:** $O(m \cdot n)$ time and space. Using a single row (as in unique paths) gives $O(n)$ space.

> **Modifying the input in place.** Because each cell is overwritten only after we no longer need its original value, you may reuse `grid` as the DP table and use $O(1)$ extra space. Do this **only if you may destroy the input** or the original values are not needed later. If you do need the originals, **copy** the grid; a plain `grid.copy()` is a *shallow* copy (the inner lists are shared), so use `copy.deepcopy` or `[row[:] for row in grid]`.

```python
def min_path_sum_inplace(grid):
    g = [row[:] for row in grid]                       # copy so the caller's grid is untouched
    m, n = len(g), len(g[0])
    for i in range(m):
        for j in range(n):
            if i == 0 and j == 0:
                continue
            up = g[i - 1][j] if i > 0 else math.inf
            left = g[i][j - 1] if j > 0 else math.inf
            g[i][j] += min(up, left)
    return g[-1][-1]

print(min_path_sum_inplace([[1, 3, 1], [1, 5, 1], [4, 2, 1]]))   # 7
```

**Variant (the "maximum path sum" version):** replace `min` by `max`. Variants where you may start anywhere in the first row, move down/diagonally, and end anywhere in the last row are also standard.

### 12.4 Triangle (LeetCode 120)

> A triangle of numbers; from each number you may move to one of the **two adjacent numbers on the row below** (same column, or column + 1). Return the minimum path sum from top to bottom.

```text
      2
     3 4          min path: 2 -> 3 -> 5 -> 1 = 11
    6 5 7
   4 1 8 3
```

**Bottom-up is easiest:** start from the last row. For a cell `(i, j)`:

$$dp[i][j] = tri[i][j] + \min(dp[i+1][j],\ dp[i+1][j+1]).$$

You only need the row below → a single array of length $n$ (the number of rows).

```python
def minimum_total(triangle):
    dp = triangle[-1][:]                              # best cost starting from the last row
    for i in range(len(triangle) - 2, -1, -1):        # go up row by row
        for j in range(len(triangle[i])):
            dp[j] = triangle[i][j] + min(dp[j], dp[j + 1])
    return dp[0]

print(minimum_total([[2], [3, 4], [6, 5, 7], [4, 1, 8, 3]]))   # 11
print(minimum_total([[-10]]))                                   # -10
```

**Time $O(n^2)$** (the triangle has $n(n+1)/2$ cells), **space $O(n)$**.

```python
# verify the grid problems with brute-force recursion
import random

def min_path_brute(g):
    m, n = len(g), len(g[0])
    def f(i, j):
        if i == m - 1 and j == n - 1:
            return g[i][j]
        best = math.inf
        if i + 1 < m: best = min(best, f(i + 1, j))
        if j + 1 < n: best = min(best, f(i, j + 1))
        return g[i][j] + best
    return f(0, 0)

def tri_brute(t):
    def f(i, j):
        if i == len(t) - 1:
            return t[i][j]
        return t[i][j] + min(f(i + 1, j), f(i + 1, j + 1))
    return f(0, 0)

for _ in range(200):
    m, n = random.randint(1, 5), random.randint(1, 5)
    g = [[random.randint(0, 9) for _ in range(n)] for _ in range(m)]
    assert min_path_sum(g) == min_path_sum_inplace(g) == min_path_brute(g)
    t = [[random.randint(-5, 9) for _ in range(i + 1)] for i in range(random.randint(1, 6))]
    assert minimum_total(t) == tri_brute(t)
print("grid problems verified")
```

---

## 13. Maximum Subarray: Kadane's algorithm (LeetCode 53)

> Given an integer array, find the **contiguous** subarray with the largest sum and return that sum.

**Example:** `[-2, 1, -3, 4, -1, 2, 1, -5, 4]` → `6` (subarray `[4, -1, 2, 1]`).

### 13.1 The subproblem: "best subarray **ending at** index i"

Let `dp[i]` = the maximum sum of a subarray that **ends exactly at index `i`**. The final answer is the maximum of all `dp[i]` (the best subarray ends *somewhere*).

At index `i` there are only two options for that subarray:

1. **Start fresh** at `i`: sum = `nums[i]`.
2. **Extend** the best subarray ending at `i - 1`: sum = `dp[i-1] + nums[i]`.

$$dp[i] = \max\big(nums[i],\ dp[i-1] + nums[i]\big), \qquad dp[0] = nums[0].$$

(If the running sum so far is **negative**, it only hurts; throw it away and start fresh.)

```text
nums : -2   1  -3   4  -1   2   1  -5   4
dp   : -2   1  -2   4   3   5   6   1   5        answer = max(dp) = 6  (ends at index 6)
```

```python
def max_subarray(nums):
    best = cur = nums[0]
    for x in nums[1:]:
        cur = max(x, cur + x)          # extend the previous subarray or restart at x
        best = max(best, cur)          # the answer is the best "ending here" over all positions
    return best

print(max_subarray([-2, 1, -3, 4, -1, 2, 1, -5, 4]))    # 6
print(max_subarray([5, 4, -1, 7, 8]))                    # 23
print(max_subarray([-3, -1, -2]))                        # -1  (all negative: best is the largest element)
```

**Time $O(n)$, space $O(1)$** (only `dp[i-1]` is needed). This space-optimised DP is known as **Kadane's algorithm**.

### 13.2 Recovering the subarray itself

Track where the current run started; when you update the best, record the start and end:

```python
def max_subarray_with_indices(nums):
    best, cur = nums[0], nums[0]
    start = best_start = best_end = 0
    for i in range(1, len(nums)):
        if nums[i] > cur + nums[i]:        # restarting is better
            cur, start = nums[i], i
        else:
            cur += nums[i]
        if cur > best:
            best, best_start, best_end = cur, start, i
    return best, nums[best_start:best_end + 1]

print(max_subarray_with_indices([-2, 1, -3, 4, -1, 2, 1, -5, 4]))   # (6, [4, -1, 2, 1])
```

```python
import random
def max_subarray_brute(a):
    return max(sum(a[i:j]) for i in range(len(a)) for j in range(i + 1, len(a) + 1))

for _ in range(300):
    a = [random.randint(-9, 9) for _ in range(random.randint(1, 12))]
    assert max_subarray(a) == max_subarray_brute(a) == max_subarray_with_indices(a)[0]
print("Kadane verified")
```

---

## 14. Jump Game (LeetCode 55)

> `nums[i]` is the **maximum** jump length from index `i`. Starting at index 0, can you reach the last index?

**Examples:** `[2, 3, 1, 1, 4]` → `True`; `[3, 2, 1, 0, 4]` → `False` (everything leads to index 3, which has jump length 0).

### 14.1 DP view

`good[i]` = "from index `i` the last index is reachable". `good[n-1] = True`. Work backwards: `good[i]` is `True` if some `j` in `i+1 .. i+nums[i]` has `good[j]`.

```python
def can_jump_dp(nums):
    n = len(nums)
    good = [False] * n
    good[n - 1] = True
    for i in range(n - 2, -1, -1):
        for j in range(i + 1, min(n, i + nums[i] + 1)):
            if good[j]:
                good[i] = True
                break
    return good[0]
```

**Time $O(n^2)$, space $O(n)$.**

### 14.2 The greedy simplification: $O(n)$

Walk left to right keeping `farthest`, the furthest index reachable so far. If you ever stand on an index `i > farthest`, you are stuck. (DP shows why the reachable region is always an unbroken interval; then a single number summarises it.)

```python
def can_jump(nums):
    farthest = 0
    for i, x in enumerate(nums):
        if i > farthest:                 # index i is unreachable
            return False
        farthest = max(farthest, i + x)
    return True

print(can_jump([2, 3, 1, 1, 4]), can_jump([3, 2, 1, 0, 4]))     # True False

import random
from functools import lru_cache

def can_jump_brute(nums):
    n = len(nums)
    @lru_cache(maxsize=None)
    def f(i):
        if i >= n - 1:
            return True
        return any(f(i + s) for s in range(1, nums[i] + 1))
    return f(0)

for _ in range(300):
    a = [random.randint(0, 4) for _ in range(random.randint(1, 10))]
    assert can_jump(a) == can_jump_dp(a) == can_jump_brute(a)
print("Jump Game verified")
```

(The minimum-number-of-jumps version, Jump Game II, is in the Recursion & Backtracking guide §19.)

---

## 15. Longest Increasing Subsequence (LeetCode 300)

> Given an array, return the **length** of the longest **strictly increasing subsequence** (elements in increasing order, not necessarily adjacent, original order preserved).

**Example:** `[10, 9, 2, 5, 3, 7, 101, 18]` → `4` (e.g. `[2, 3, 7, 18]` or `[2, 5, 7, 101]`).

### 15.1 Intuition 1: recursion with take / not take

At index `i`, remembering the **previous chosen value** (`prev`), you decide:

- **Take** `nums[i]` (allowed only if there is no previous element, or `nums[i] > prev`): length $1 + f(i+1, i)$.
- **Not take**: $f(i+1, \text{prev})$.

Base case: `i == n` → $0$. Answer $= \max(\text{take}, \text{not take})$.

```python
def lis_rec(nums):
    n = len(nums)
    def f(i, prev):                       # prev = index of the last taken element, -1 if none
        if i == n:
            return 0
        best = f(i + 1, prev)                                      # not take
        if prev == -1 or nums[i] > nums[prev]:                     # take
            best = max(best, 1 + f(i + 1, i))
        return best
    return f(0, -1)

print(lis_rec([10, 9, 2, 5, 3, 7, 101, 18]))    # 4
```

Time $O(2^n)$. **Memoization:** two changing parameters, `i` ($0..n$) and `prev` ($-1..n-1$). If implementing with a 2-D array instead of a dictionary/cache, shift `prev` by `+1` (`prev + 1`) so `-1` maps to index `0`:

```python
from functools import lru_cache

def lis_memo(nums):
    n = len(nums)

    @lru_cache(maxsize=None)
    def f(i, prev):
        if i == n:
            return 0
        best = f(i + 1, prev)
        if prev == -1 or nums[i] > nums[prev]:
            best = max(best, 1 + f(i + 1, i))
        return best

    return f(0, -1)

print(lis_memo([10, 9, 2, 5, 3, 7, 101, 18]))    # 4
```

**Time $O(n^2)$, space $O(n^2)$.**

### 15.2 Intuition 2 ("best ending at i"): the standard $O(n^2)$ DP

Using the five-step framework (§4):

- **Subproblem:** `dp[i]` = length of the longest increasing subsequence **ending at index `i`**.
- **Relationship:** the element before `nums[i]` in that subsequence is some `j < i` with `nums[j] < nums[i]`. So

$$dp[i] = 1 + \max\{\,dp[j] : j < i,\ nums[j] < nums[i]\,\} \quad(\text{or } 1 \text{ if no such } j).$$

- **Order:** left to right (`dp[j]` for smaller `j` first).
- **Answer:** $\max_i dp[i]$ (the best subsequence ends *somewhere*).

**The graph view.** Draw an arrow $j \to i$ when $j < i$ and $nums[j] < nums[i]$. The LIS length is the **longest path** (counting nodes), and `dp[i]` is the longest path ending at node `i`.

```text
nums : 10   9   2   5   3   7  101  18
dp   :  1   1   1   2   2   3    4   4        answer = 4
          dp[3] (5): from 2 -> 1+1 = 2
          dp[5] (7): from 5 (dp 2) or 3 (dp 2) -> 1+2 = 3
          dp[6] (101): from 7 (dp 3)  -> 4
```

```python
def lis_dp(nums):
    n = len(nums)
    dp = [1] * n                              # every element alone is an increasing subsequence
    for i in range(1, n):
        for j in range(i):
            if nums[j] < nums[i]:
                dp[i] = max(dp[i], dp[j] + 1)
    return max(dp)

print(lis_dp([10, 9, 2, 5, 3, 7, 101, 18]))     # 4
print(lis_dp([0, 1, 0, 3, 2, 3]))               # 4
print(lis_dp([7, 7, 7, 7]))                     # 1   (strictly increasing)
```

**Time $O(n^2)$, space $O(n)$.**

### 15.3 Recovering the actual subsequence

Keep, for each `i`, the index `prev[i]` of the element that precedes it ("where did my best value come from?"), with $-1$ meaning "none". Then walk backwards from the best end.

```python
def lis_sequence(nums):
    n = len(nums)
    dp = [1] * n
    prev = [-1] * n                           # prev[i] = previous index in the best subsequence ending at i
    for i in range(1, n):
        for j in range(i):
            if nums[j] < nums[i] and dp[j] + 1 > dp[i]:
                dp[i] = dp[j] + 1
                prev[i] = j
    end = max(range(n), key=lambda i: dp[i])
    seq = []
    while end != -1:
        seq.append(nums[end])
        end = prev[end]
    return seq[::-1]

print(lis_sequence([10, 9, 2, 5, 3, 7, 101, 18]))    # [2, 5, 7, 101]
```

This "track the previous subproblem" trick works for almost every DP that asks for the *solution* rather than just its value. (Ties: several answers can have the same length; any is valid.)

### 15.4 The $O(n \log n)$ method: binary search (lower bound)

Keep a list `tails` where `tails[k]` is the **smallest possible last element of an increasing subsequence of length `k + 1`**. For each number `x`:

- if `x` is larger than every element of `tails` → append it (the subsequence got longer);
- otherwise find the first element `>= x` with **lower bound** (binary search) and **replace** it with `x` (a smaller tail is never worse: it leaves more room to extend later).

The **length of `tails`** is the LIS length.

> **Careful:** `tails` is *not* itself a valid LIS; it just has the right length. Why does `tails` always stay sorted? By induction: any subsequence of length $k+1$ ends with something strictly larger than its $k$-th element, so the smallest possible tail of length $k$ must be $< \text{tails}[k]$. Replacing $\text{tails}[k]$ with a smaller valid `x` never makes future extensions harder.

**Trace for `[10, 9, 2, 5, 3, 7, 101, 18]`:**

```text
x=10  tails=[10]
x=9   replace 10        -> [9]
x=2   replace 9         -> [2]
x=5   append            -> [2, 5]
x=3   replace 5         -> [2, 3]
x=7   append            -> [2, 3, 7]
x=101 append            -> [2, 3, 7, 101]
x=18  replace 101       -> [2, 3, 7, 18]        length 4 = answer
```

```python
from bisect import bisect_left

def lis_nlogn(nums):
    tails = []
    for x in nums:
        k = bisect_left(tails, x)            # first position with tails[k] >= x  (lower bound)
        if k == len(tails):
            tails.append(x)                  # extends the longest subsequence so far
        else:
            tails[k] = x                     # a smaller tail for subsequences of length k + 1
    return len(tails)

print(lis_nlogn([10, 9, 2, 5, 3, 7, 101, 18]))      # 4
print(lis_nlogn([7, 7, 7, 7]))                      # 1
```

**Time $O(n \log n)$** (a loop of $n$ with an $O(\log n)$ lower bound), **space $O(n)$**. Use `bisect_left` for *strictly* increasing; `bisect_right` would give non-decreasing.

```python
import random
from itertools import combinations

def lis_brute(a):
    best = 0
    for r in range(len(a) + 1):
        for idx in combinations(range(len(a)), r):
            if all(a[i] < a[j] for i, j in zip(idx, idx[1:])):
                best = max(best, r)
    return best

for _ in range(300):
    a = [random.randint(0, 9) for _ in range(random.randint(1, 10))]
    ref = lis_brute(a)
    assert lis_rec(a) == lis_memo(a) == lis_dp(a) == lis_nlogn(a) == ref == len(lis_sequence(a))
print("LIS verified")
```

---

## 16. Box Stacking (LIS on a graph)

> You are given $n$ boxes `(length, width, height)`. A box can be placed on another only if **both its length and width are strictly smaller**. Boxes cannot be rotated. Find the **maximum total height** of a stack.

This is the second example from the DAG-style approach: the same method as LIS.

**1. Visualise:** draw an arrow from box $A$ to box $B$ if $A$ can sit on top of $B$. Every **path** in this DAG is a valid stack; the goal is the path of maximum total **height**.

**2. Subproblem:** `dp[i]` = the tallest stack with box `i` as the **base** (bottom). (A partial path ending at `i`.)

**3. Relationship:** the boxes that can lie on top of box `i` are those `j` that fit on it; the best stack with `i` at the bottom is `i`'s own height plus the best of those:

$$dp[i] = height_i + \max\{\,dp[j] : \text{box } j \text{ fits on top of box } i\,\}\ (\text{or } 0).$$

**4. Order:** a box can only be supported by boxes that are *smaller* in length and width, so **sort the boxes by length** (ascending). Then every box that can sit on box `i` appears **before** `i`, and its `dp[j]` is already computed. (Sorting by width would work equally well.)

**5. Answer:** $\max_i dp[i]$.

```python
def box_stacking(boxes):
    boxes = sorted(boxes)                              # sort by length (then width, height)
    n = len(boxes)

    def fits(top, bottom):                             # can `top` be placed on `bottom`?
        return top[0] < bottom[0] and top[1] < bottom[1]

    dp = [b[2] for b in boxes]                         # each box alone: its own height
    prev = [-1] * n
    for i in range(1, n):
        for j in range(i):
            if fits(boxes[j], boxes[i]) and dp[j] + boxes[i][2] > dp[i]:
                dp[i] = dp[j] + boxes[i][2]
                prev[i] = j
    end = max(range(n), key=lambda i: dp[i])
    best = dp[end]
    stack = []
    while end != -1:                                   # rebuild the stack (bottom to top)
        stack.append(boxes[end])
        end = prev[end]
    return best, stack

boxes = [(4, 5, 2), (1, 2, 3), (3, 4, 1), (2, 3, 4), (6, 6, 1)]
print(box_stacking(boxes))
# (11, [(6, 6, 1), (4, 5, 2), (3, 4, 1), (2, 3, 4), (1, 2, 3)])    heights 1 + 2 + 1 + 4 + 3 = 11
```

(Every box in the best stack is strictly smaller than the one below it in both length and width: $6\times6 > 4\times5 > 3\times4 > 2\times3 > 1\times2$. The list is printed bottom to top.) **Time $O(n^2)$** (after the $O(n \log n)$ sort), space $O(n)$.

```python
import random
from itertools import combinations

def box_brute(boxes):
    best = 0
    for r in range(1, len(boxes) + 1):
        for sub in combinations(boxes, r):
            order = sorted(sub, reverse=True)                      # biggest at the bottom
            if all(a[0] > b[0] and a[1] > b[1] for a, b in zip(order, order[1:])):
                best = max(best, sum(b[2] for b in sub))
    return best

for _ in range(200):
    bs = [(random.randint(1, 6), random.randint(1, 6), random.randint(1, 5)) for _ in range(random.randint(1, 7))]
    assert box_stacking(bs)[0] == box_brute(bs)
print("box stacking verified")
```

---

## 17. Longest Common Subsequence (LeetCode 1143)

> Given two strings `text1` and `text2`, return the length of their **longest common subsequence** (characters in the same order in both, not necessarily contiguous).

**Examples:** `"abcde"`, `"ace"` → `3` (`"ace"`); `"abc"`, `"def"` → `0`.
`"abefaghi"` and `"bfajeho"` → `4` (`"bfah"`).

### 17.1 Recursion with two pointers

Use a pointer `i` in `text1` and `j` in `text2`.

- **Base case:** `i` or `j` past the end → $0$ (nothing left to match).
- **If `text1[i] == text2[j]`:** that character belongs to a common subsequence → $1 + f(i+1, j+1)$ (advance both).
- **Otherwise:** they cannot both be used in the match, so **one of them must be skipped, but we do not know which**. Try both and take the best: $\max(f(i+1, j),\ f(i, j+1))$.

```python
def lcs_rec(a, b):
    def f(i, j):
        if i == len(a) or j == len(b):
            return 0
        if a[i] == b[j]:
            return 1 + f(i + 1, j + 1)
        return max(f(i + 1, j), f(i, j + 1))
    return f(0, 0)

print(lcs_rec("abcde", "ace"))            # 3
print(lcs_rec("abefaghi", "bfajeho"))     # 4
```

(Why can't we greedily advance only `i` "because it will probably match"? Because it might be the other pointer that needs to move. We have to try both.)

### 17.2 Memoization

Two changing parameters (`i`, `j`) → a 2-D cache of size $n \times m$.

```python
from functools import lru_cache

def lcs_memo(a, b):
    @lru_cache(maxsize=None)
    def f(i, j):
        if i == len(a) or j == len(b):
            return 0
        if a[i] == b[j]:
            return 1 + f(i + 1, j + 1)
        return max(f(i + 1, j), f(i, j + 1))
    return f(0, 0)

print(lcs_memo("abefaghi", "bfajeho"))    # 4
```

**Time $O(n \cdot m)$, space $O(n \cdot m)$.** Without the cache the time is exponential.

### 17.3 Tabulation (1-based indexing)

`dp[i][j]` = LCS length of the **first `i` characters** of `a` and the **first `j` characters** of `b`. Row $0$ and column $0$ (an empty prefix) are all $0$, which is why we use size $(n+1) \times (m+1)$.

$$dp[i][j] = \begin{cases} 1 + dp[i-1][j-1] & a[i-1] = b[j-1] \\ \max(dp[i-1][j],\ dp[i][j-1]) & \text{otherwise.} \end{cases}$$

```text
a = "abcde", b = "ace"
        ""  a  c  e
    ""   0  0  0  0
    a    0  1← 1  1       Traceback from dp[5][3] = 3:
    b    0  1↑ 1  1         (5,3) 'e'=='e' -> take 'e', go ↖ (4,2)
    c    0  1  2← 2         (4,2) 'd'!='c' -> up ↑ (3,2)
    d    0  1  2↑ 2         (3,2) 'c'=='c' -> take 'c', go ↖ (2,1)
    e    0  1  2  3↖        (2,1) 'b'!='a' -> up ↑ (1,1) -> 'a'=='a' -> take 'a'
```

```python
def lcs_tab(a, b):
    n, m = len(a), len(b)
    dp = [[0] * (m + 1) for _ in range(n + 1)]      # (n+1) rows, (m+1) columns, first row/col = 0
    for i in range(1, n + 1):
        for j in range(1, m + 1):
            if a[i - 1] == b[j - 1]:                # strings are 0-indexed, table is 1-indexed
                dp[i][j] = 1 + dp[i - 1][j - 1]
            else:
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])
    return dp[n][m]

print(lcs_tab("abcde", "ace"), lcs_tab("abc", "def"), lcs_tab("abefaghi", "bfajeho"))   # 3 0 4
```

**Time $O(n \cdot m)$, space $O(n \cdot m)$.**

### 17.4 Space optimisation to two rows

Row `i` needs only row `i - 1`: keep two rows (or even one row plus a saved diagonal).

```python
def lcs_two_rows(a, b):
    if len(b) > len(a):
        a, b = b, a                                 # make b the shorter string -> smaller rows
    prev = [0] * (len(b) + 1)
    for i in range(1, len(a) + 1):
        cur = [0] * (len(b) + 1)
        for j in range(1, len(b) + 1):
            if a[i - 1] == b[j - 1]:
                cur[j] = 1 + prev[j - 1]
            else:
                cur[j] = max(prev[j], cur[j - 1])
        prev = cur
    return prev[-1]

print(lcs_two_rows("abefaghi", "bfajeho"))          # 4
```

**Time $O(nm)$, space $O(\min(n, m))$.**

### 17.5 Recovering the subsequence itself

Walk back from `dp[n][m]`: on a match, take the character and move diagonally; otherwise move towards the larger neighbour.

```python
def lcs_string(a, b):
    n, m = len(a), len(b)
    dp = [[0] * (m + 1) for _ in range(n + 1)]
    for i in range(1, n + 1):
        for j in range(1, m + 1):
            dp[i][j] = 1 + dp[i - 1][j - 1] if a[i - 1] == b[j - 1] else max(dp[i - 1][j], dp[i][j - 1])
    i, j, out = n, m, []
    while i > 0 and j > 0:
        if a[i - 1] == b[j - 1]:
            out.append(a[i - 1]); i -= 1; j -= 1
        elif dp[i - 1][j] >= dp[i][j - 1]:
            i -= 1
        else:
            j -= 1
    return "".join(reversed(out))

print(lcs_string("abefaghi", "bfajeho"))     # 'bfah'
print(lcs_string("abcde", "ace"))            # 'ace'
```

```python
import random
from itertools import combinations

def subseqs(s):
    return {"".join(c) for r in range(len(s) + 1) for c in combinations(s, r)}

def lcs_brute(a, b):
    return max(len(x) for x in subseqs(a) & subseqs(b))

for _ in range(200):
    a = "".join(random.choice("abc") for _ in range(random.randint(0, 7)))
    b = "".join(random.choice("abc") for _ in range(random.randint(0, 7)))
    ref = lcs_brute(a, b)
    assert lcs_rec(a, b) == lcs_memo(a, b) == lcs_tab(a, b) == lcs_two_rows(a, b) == ref == len(lcs_string(a, b))
print("LCS verified")
```

---

## 18. Longest Palindromic Subsequence (LCS variant)

> Given a string `s`, return the length of the **longest palindromic subsequence**. A palindrome reads the same forwards and backwards.

(Do **not** confuse this with *Longest Palindromic Substring*, which must be contiguous and is solved by expanding around centres. Here the characters need not be adjacent.)

**Idea:** a palindrome equals its own reverse. So a palindromic subsequence of `s` is a **common subsequence of `s` and `reversed(s)`**. Hence

$$\text{LPS}(s) = \text{LCS}(s,\ s^{R}).$$

*Example:* `s = "bbbab"`, reverse `"babbb"`, LCS = `"bbbb"` → 4. `s = "cbbd"` → `"bb"` → 2.

```python
def longest_palindromic_subsequence(s):
    return lcs_tab(s, s[::-1])          # reuse the LCS solution on (s, reversed s)

print(longest_palindromic_subsequence("bbbab"))   # 4
print(longest_palindromic_subsequence("cbbd"))    # 2
print(longest_palindromic_subsequence("abfcfyba"))    # 7 ("abfcfba": skip the y)
```

**Alternative: interval DP** ("expand from the outside in"). `dp[i][j]` = LPS length inside `s[i..j]`:

- if `s[i] == s[j]`: `2 + dp[i+1][j-1]`,
- else: `max(dp[i+1][j], dp[i][j-1])`.

```text
Interval DP table for s = "bbbab" (fill bottom row i=4 up to i=0):
      j:  0(b) 1(b) 2(b) 3(a) 4(b)
  i=0(b)   1    2    3    3   [4]  <- answer dp[0][4] = 4 ("bbbb")
  i=1(b)   0    1    2    2    3
  i=2(b)   0    0    1    1    3
  i=3(a)   0    0    0    1    1
  i=4(b)   0    0    0    0    1
```

```python
def lps_interval(s):
    n = len(s)
    dp = [[0] * n for _ in range(n)]
    for i in range(n - 1, -1, -1):          # shorter intervals (larger i) first
        dp[i][i] = 1                        # a single character is a palindrome
        for j in range(i + 1, n):
            if s[i] == s[j]:
                dp[i][j] = 2 + (dp[i + 1][j - 1] if i + 1 <= j - 1 else 0)
            else:
                dp[i][j] = max(dp[i + 1][j], dp[i][j - 1])
    return dp[0][n - 1]

print(lps_interval("bbbab"), lps_interval("cbbd"))      # 4 2

import random
def lps_brute(s):
    return max(len(x) for x in subseqs(s) if x == x[::-1])
for _ in range(200):
    s = "".join(random.choice("abc") for _ in range(random.randint(1, 9)))
    assert longest_palindromic_subsequence(s) == lps_interval(s) == lps_brute(s)
print("LPS verified")
```

**Time $O(n^2)$**, space $O(n^2)$. The expanding-from-the-middle subproblem shape is listed in §19.

---

## 19. Common subproblem shapes

The hardest part of DP is **choosing the subproblem**. These shapes cover most problems:

| Input | Typical subproblem (state) | Examples here |
|---|---|---|
| **One sequence** of length $n$ | "the answer for the first $i$ elements" or "ending at index $i$" | Climbing Stairs, House Robber, Kadane, LIS |
| One sequence given in **random order** | **sort first**, then use a prefix of the sorted order | Box Stacking |
| **Two sequences** | `(i, j)`: prefixes of both | LCS (and Edit Distance in §22) |
| A sequence where the subproblem **expands from the middle** outwards | interval `[i, j]` | Longest Palindromic Subsequence (interval DP) |
| A **2-D grid / matrix** | a sub-matrix, usually the cells reaching `(i, j)` | Unique Paths, Min Path Sum, Triangle |
| A set of items with a **limit** | `(item index, remaining capacity / target)` | Knapsack, Partition, Coin Change |

**How many dimensions?** One per *changing* parameter in the recursion.

**Three questions that find the state:**

1. What choices do I have at this step? (take/not take, which previous element, which direction)
2. What do I need to remember to make the remaining choices? (position, remaining capacity, previous value) → those are the state variables.
3. Can the remaining problem be answered from the state alone, independent of *how* I got here? If yes, it is a DP state.

---

## 20. Complexity summary

| Problem | State | Time | Space (best) |
|---|---|---|---|
| Fibonacci / Climbing Stairs | `dp[i]` | $O(n)$ | $O(1)$ |
| Min Cost Climbing Stairs | `dp[i]` = cheapest way to reach `i` | $O(n)$ | $O(1)$ |
| House Robber | `dp[i]` = best using first $i+1$ houses | $O(n)$ | $O(1)$ |
| 0/1 Knapsack | `dp[i][w]` | $O(nW)$ | $O(W)$ |
| Partition Equal Subset Sum | `dp[s]` reachable | $O(n \cdot \text{sum}/2)$ | $O(\text{sum}/2)$ |
| Coin Change (min coins) | `dp[a]` | $O(a \cdot k)$ | $O(a)$ |
| Unique Paths / Min Path Sum | `dp[i][j]` | $O(mn)$ | $O(n)$ |
| Triangle | `dp[j]` per row | $O(n^2)$ | $O(n)$ |
| Kadane | best ending at `i` | $O(n)$ | $O(1)$ |
| Jump Game | farthest reach | $O(n)$ | $O(1)$ |
| LIS | `dp[i]` = best ending at `i` | $O(n^2)$ or $O(n \log n)$ | $O(n)$ |
| Box Stacking | `dp[i]` = tallest with `i` at base | $O(n^2)$ | $O(n)$ |
| LCS | `dp[i][j]` | $O(nm)$ | $O(\min(n, m))$ |
| Longest Palindromic Subsequence | LCS with reverse / interval | $O(n^2)$ | $O(n)$ with the two-row LCS |

**General rule:** time $= (\text{number of states}) \times (\text{work per state})$.

---

## 21. Cheat sheet

### 21.1 The recipe

```text
1. Define the state in words:          dp[i] = ...
2. Write the recursion (choices):      f(i) = best / sum / or of the options
3. Base cases
4. Memoize (cache keyed by the changing parameters)    -> good enough in most interviews
5. Convert to a table (bottom-up loops, correct order)
6. Optimise space if dp[i] only needs the last row / last few cells
```

### 21.2 Transition patterns

| Pattern | Transition |
|---|---|
| Sum of previous steps (counting) | `dp[i] = dp[i-1] + dp[i-2]` |
| Take / not take (maximise) | `dp[i] = max(dp[i-1], dp[i-2] + x)` |
| 0/1 knapsack (1-D) | `for w in range(W, wt-1, -1): dp[w] = max(dp[w], v + dp[w-wt])` |
| Unbounded knapsack / coin change | `for a in range(c, A+1): dp[a] = min(dp[a], dp[a-c] + 1)` |
| Count combinations of coins | coins in the **outer** loop |
| Grid (right / down) | `dp[i][j] = grid[i][j] + min(dp[i-1][j], dp[i][j-1])` |
| Best ending at `i` | `dp[i] = max(x, dp[i-1] + x)` (Kadane) or `1 + max(dp[j])` (LIS) |
| Two strings | match: `1 + dp[i-1][j-1]`; else `max(dp[i-1][j], dp[i][j-1])` |

### 21.3 Memoization template

```python
from functools import lru_cache

def solve(args):
    @lru_cache(maxsize=None)
    def f(i, j):                       # parameters = exactly the things that change
        if BASE_CASE:
            return VALUE
        return COMBINE(f(i + 1, j), f(i, j + 1))   # take / not take, etc.
    return f(0, 0)
```

### 21.4 Common mistakes

- Forgetting the base case or off-by-one in table size (`n + 1` slots when indices run $0..n$).
- Putting a **mutable** argument (a list) in an `lru_cache` function: cached arguments must be hashable (use indices or tuples).
- Using the wrong loop direction in 1-D knapsack (downward = each item once; upward = unlimited).
- Forgetting that `dp[i]` may mean "ending at `i`" (answer is the max over `i`) versus "using the first `i`" (answer is `dp[n]`).
- Greedy where DP is needed (coin change with arbitrary coins).
- Overwriting input you still need (copy it first).

---

## 22. Practice problems with solutions

### 22.1 Concept questions

**Q1.** What two properties make a problem suitable for DP?  
**A:** Optimal substructure (the answer is built from answers to smaller instances) and overlapping subproblems (the same smaller instances recur).

**Q2.** What is the difference between memoization and tabulation?  
**A:** Memoization is top-down recursion with a cache; tabulation is bottom-up iteration filling a table. Same time complexity in most cases; tabulation avoids recursion overhead and allows space optimisation.

**Q3.** Naive recursive Fibonacci is $O(2^n)$. What is the complexity after memoization and why?  
**A:** $O(n)$: only $n + 1$ distinct states, each computed once in $O(1)$.

**Q4.** Why is DP (not greedy) used for 0/1 knapsack?  
**A:** There is no safe local choice (value/weight ratio fails when items cannot be split), so all combinations must be considered, implicitly, via the table.

**Q5.** In 1-D 0/1 knapsack why do we iterate capacity downward?  
**A:** So `dp[w - wt]` still refers to the state before the current item was considered; iterating upward would let the item be reused (unbounded knapsack).

**Q6.** Why does LIS with binary search give the right length even though `tails` is not the subsequence?  
**A:** `tails[k]` stores the smallest possible last element of an increasing subsequence of length $k+1$; replacing a larger tail by a smaller one never hurts future extensions, and the list grows exactly when a longer subsequence appears.

**Q7.** For Coin Change II (count combinations), what happens if you swap the loops?  
**A:** You count ordered sequences (permutations), e.g. $1+2$ and $2+1$ separately.

**Q8.** What is the difference between DP and backtracking?  
**A:** Backtracking enumerates all solutions (exponential); DP computes one optimal/count/feasibility value by reusing overlapping subproblems (polynomial in the number of states).

### 22.2 Coding problems

**P1. Edit Distance (LeetCode 72).** Minimum insert / delete / replace operations to turn `word1` into `word2`. A two-sequence DP: `dp[i][j]` = cost to convert the first `i` characters of `word1` into the first `j` of `word2`.

```text
a = "horse", b = "ros"
       ""  r  o  s
  ""    0  1  2  3
  h     1  1  2  3     h->r (replace: 1)
  o     2  2  1  2     ho->ro ('o'=='o': 1)
  r     3  2  2  2     hor->ros (2)
  s     4  3  3  2     hors->ros (delete 's': 2)
  e     5  4  4 [3]    horse->ros (delete 'e': 3 ops total)
```

```python
def edit_distance(a, b):
    n, m = len(a), len(b)
    dp = [[0] * (m + 1) for _ in range(n + 1)]
    for i in range(n + 1):
        dp[i][0] = i                                  # delete all i characters
    for j in range(m + 1):
        dp[0][j] = j                                  # insert all j characters
    for i in range(1, n + 1):
        for j in range(1, m + 1):
            if a[i - 1] == b[j - 1]:
                dp[i][j] = dp[i - 1][j - 1]           # characters match: no cost
            else:
                dp[i][j] = 1 + min(dp[i - 1][j - 1],  # replace
                                   dp[i - 1][j],      # delete from a
                                   dp[i][j - 1])      # insert into a
    return dp[n][m]

print(edit_distance("horse", "ros"), edit_distance("intention", "execution"))   # 3 5

import random
def edit_brute(a, b):
    def f(i, j):
        if i == len(a): return len(b) - j
        if j == len(b): return len(a) - i
        if a[i] == b[j]: return f(i + 1, j + 1)
        return 1 + min(f(i + 1, j + 1), f(i + 1, j), f(i, j + 1))
    return f(0, 0)
for _ in range(200):
    a = "".join(random.choice("abc") for _ in range(random.randint(0, 6)))
    b = "".join(random.choice("abc") for _ in range(random.randint(0, 6)))
    assert edit_distance(a, b) == edit_brute(a, b)
print("edit distance verified")
```

**P2. Decode Ways (LeetCode 91).** `'A'->1 ... 'Z'->26`. Count the decodings of a digit string. `dp[i]` = ways to decode the first `i` digits: add `dp[i-1]` if the last digit is `1-9`, and `dp[i-2]` if the last two digits form `10-26`.

```python
def num_decodings(s):
    n = len(s)
    dp = [0] * (n + 1)
    dp[0] = 1                                         # empty prefix: one way
    for i in range(1, n + 1):
        if s[i - 1] != "0":
            dp[i] += dp[i - 1]                        # decode last digit alone
        if i >= 2 and 10 <= int(s[i - 2:i]) <= 26:
            dp[i] += dp[i - 2]                        # decode last two digits together
    return dp[n]

print(num_decodings("12"), num_decodings("226"), num_decodings("06"))   # 2 3 0

def decode_brute(s):
    if not s: return 1
    total = 0
    if s[0] != "0": total += decode_brute(s[1:])
    if len(s) >= 2 and 10 <= int(s[:2]) <= 26: total += decode_brute(s[2:])
    return total
for _ in range(300):
    s = "".join(random.choice("0123456789") for _ in range(random.randint(1, 9)))
    assert num_decodings(s) == decode_brute(s)
print("decode ways verified")
```

**P3. Word Break (LeetCode 139).** Can `s` be split into dictionary words? `dp[i]` = "the first `i` characters can be segmented": true if some `j < i` has `dp[j]` and `s[j:i]` is a word.

```python
def word_break(s, words):
    ws = set(words)
    dp = [False] * (len(s) + 1)
    dp[0] = True                                      # empty prefix
    for i in range(1, len(s) + 1):
        for j in range(i):
            if dp[j] and s[j:i] in ws:
                dp[i] = True
                break
    return dp[len(s)]

print(word_break("leetcode", ["leet", "code"]), word_break("catsandog", ["cats", "dog", "sand", "and", "cat"]))
# True False

def wb_brute(s, words):
    if not s: return True
    return any(s.startswith(w) and wb_brute(s[len(w):], words) for w in words)
for _ in range(300):
    s = "".join(random.choice("ab") for _ in range(random.randint(0, 9)))
    ws = list({"".join(random.choice("ab") for _ in range(random.randint(1, 3))) for _ in range(3)})
    assert word_break(s, ws) == wb_brute(s, ws)
print("word break verified")
```

**P4. Perfect Squares (LeetCode 279).** Fewest perfect squares summing to `n`: Coin Change with coins $1, 4, 9, ...$

```python
def num_squares(n):
    squares = [k * k for k in range(1, int(n ** 0.5) + 1)]
    return coin_change(squares, n)                    # reuse the coin change DP (section 11)

print(num_squares(12), num_squares(13), num_squares(1))   # 3 2 1
```

**P5. Maximum Product Subarray (LeetCode 152).** Like Kadane but a negative number can turn the smallest product into the largest, so track both the max and min product ending at each index.

```python
def max_product(nums):
    best = cur_max = cur_min = nums[0]
    for x in nums[1:]:
        candidates = (x, cur_max * x, cur_min * x)
        cur_max, cur_min = max(candidates), min(candidates)
        best = max(best, cur_max)
    return best

print(max_product([2, 3, -2, 4]), max_product([-2, 0, -1]), max_product([-2, 3, -4]))   # 6 0 24

def mp_brute(a):
    best = a[0]
    for i in range(len(a)):
        p = 1
        for j in range(i, len(a)):
            p *= a[j]; best = max(best, p)
    return best
for _ in range(300):
    a = [random.randint(-4, 4) for _ in range(random.randint(1, 8))]
    assert max_product(a) == mp_brute(a)
print("max product verified")
```

**P6. Last Stone Weight II (LeetCode 1049).** Smashing stones leaves $|S_1 - S_2|$ where $S_1 + S_2 = \text{total}$. Minimising the leftover is equivalent to finding the largest subset sum $s \le \lfloor\text{total}/2\rfloor$ via 0/1 knapsack. **Complexity:** $O(n \cdot \text{total})$ time, $O(\text{total})$ space.

```python
def last_stone_weight_ii(stones):
    total = sum(stones)
    half = total // 2
    dp = [False] * (half + 1)
    dp[0] = True
    for w in stones:
        for s in range(half, w - 1, -1):          # downward: each stone used once
            dp[s] = dp[s] or dp[s - w]
    best = max(s for s in range(half + 1) if dp[s])
    return total - 2 * best

print(last_stone_weight_ii([2, 7, 4, 1, 8, 1]))   # 1  (groups {2, 8, 1}=11 and {7, 4, 1}=12 -> |12 - 11| = 1)
```

**P7. Target Sum (LeetCode 494).** Assign `+` or `-` to each element to reach `target`. Splitting into positive group $P$ and negative group $N$: $P - N = \text{target}$ and $P + N = \text{total}$, so $P = (\text{total} + \text{target}) / 2$. Count subsets summing to $P$ via 0/1 counting DP. **Complexity:** $O(n \cdot P)$ time, $O(P)$ space.

```python
def find_target_sum_ways(nums, target):
    total = sum(nums)
    if (total + target) % 2 != 0 or total < abs(target):
        return 0
    pos = (total + target) // 2
    dp = [0] * (pos + 1)
    dp[0] = 1
    for x in nums:
        for s in range(pos, x - 1, -1):           # downward: each number used once
            dp[s] += dp[s - x]
    return dp[pos]

print(find_target_sum_ways([1, 1, 1, 1, 1], 3))   # 5
```

**P8. Longest Common Substring.** Unlike LCS, a substring must be **contiguous**: reset `dp[i][j] = 0` on mismatch, and track the global maximum over all `(i, j)`. **Complexity:** $O(nm)$ time, $O(\min(n, m))$ space.

```python
def longest_common_substring(a, b):
    n, m = len(a), len(b)
    dp = [[0] * (m + 1) for _ in range(n + 1)]
    best = 0
    for i in range(1, n + 1):
        for j in range(1, m + 1):
            if a[i - 1] == b[j - 1]:
                dp[i][j] = 1 + dp[i - 1][j - 1]
                best = max(best, dp[i][j])
            else:
                dp[i][j] = 0                      # contiguous -> reset on mismatch
    return best

print(longest_common_substring("abcde", "abfce"), longest_common_substring("zxabcdezy", "yzabcdezx"))
# 2 ("ab") 6 ("abcdez")
```

**P9. Unique Paths III (LeetCode 980).** Walk from `1` to `2` visiting **every** empty cell (`0`) exactly once (`-1` is blocked). Because *which cells were visited* matters, a 2-D `(r, c)` DP isn't enough—use **backtracking** counting remaining unvisited cells. **Complexity:** $O(3^{RC})$ worst case, $O(RC)$ stack space.

```python
def unique_paths_iii(grid):
    R, C = len(grid), len(grid[0])
    sr = sc = 0
    todo = 1                                      # count start cell + all empty '0' cells
    for r in range(R):
        for c in range(C):
            if grid[r][c] == 1:
                sr, sc = r, c
            elif grid[r][c] == 0:
                todo += 1

    def dfs(r, c, rem):
        if r < 0 or c < 0 or r >= R or c >= C or grid[r][c] < 0:
            return 0
        if grid[r][c] == 2:
            return 1 if rem == 0 else 0           # reached end: valid only if all cells visited
        saved, grid[r][c] = grid[r][c], -2        # choose: mark visited
        ways = (dfs(r + 1, c, rem - 1) + dfs(r - 1, c, rem - 1) +
                dfs(r, c + 1, rem - 1) + dfs(r, c - 1, rem - 1))
        grid[r][c] = saved                        # un-choose
        return ways

    return dfs(sr, sc, todo)

print(unique_paths_iii([[1, 0, 0, 0], [0, 0, 0, 0], [0, 0, 2, -1]]))   # 2
```

**P10. Maximal Square (LeetCode 221).** `dp[i][j]` = side length of the largest all-`'1'` square whose **bottom-right** corner is `(i-1, j-1)`. A cell of `'1'` can extend a square only as far as the smallest of its three neighbours (`up`, `left`, `top-left`): `1 + min(up, left, diag)`. **Complexity:** $O(mn)$ time, $O(mn)$ space (reducible to $O(n)$).

```python
def maximal_square(matrix):
    if not matrix:
        return 0
    m, n = len(matrix), len(matrix[0])
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    best = 0
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if matrix[i - 1][j - 1] == "1":
                dp[i][j] = 1 + min(dp[i - 1][j], dp[i][j - 1], dp[i - 1][j - 1])
                best = max(best, dp[i][j])
    return best * best

mat = [["1","0","1","0","0"], ["1","0","1","1","1"], ["1","1","1","1","1"], ["1","0","0","1","0"]]
print(maximal_square(mat))                        # 4  (2x2 square)
```

**P11. Best Time to Buy and Sell Stock with Cooldown (LeetCode 309).** State-machine DP tracking three states after each day:
- `hold`: maximum profit while holding a stock (keep holding, or buy from `rest`),
- `sold`: maximum profit if we just sold today (`hold + price`),
- `rest`: maximum profit while free / cooled down (stay in `rest`, or finish cooldown from `sold`).
**Complexity:** $O(n)$ time, $O(1)$ space.

```python
def max_profit_cooldown(prices):
    hold, sold, rest = -prices[0], 0, 0
    for p in prices[1:]:
        prev_sold = sold
        sold = hold + p                           # sell today
        hold = max(hold, rest - p)                # hold or buy after cooldown
        rest = max(rest, prev_sold)               # rest or enter cooldown from yesterday's sale
    return max(sold, rest)

print(max_profit_cooldown([1, 2, 3, 0, 2]))       # 3  (buy 1, sell 3, cooldown, buy 0, sell 2)
```

**P12. Burst Balloons (LeetCode 312).** Interval DP: pad `nums` with `1` at both ends. Choosing which balloon to burst *first* changes neighbours, so think **backwards**: pick balloon `k` to burst **last** inside open interval `(left, right)`. Its neighbours at that moment are guaranteed to be `nums[left]` and `nums[right]`, so left `(left, k)` and right `(k, right)` subproblems are independent! **Complexity:** $O(n^3)$ time, $O(n^2)$ space.

```python
def max_coins(nums):
    a = [1] + nums + [1]
    n = len(a)
    dp = [[0] * n for _ in range(n)]
    for length in range(2, n):                    # interval length = right - left
        for left in range(0, n - length):
            right = left + length
            for k in range(left + 1, right):      # k is the LAST balloon burst in (left, right)
                dp[left][right] = max(
                    dp[left][right],
                    a[left] * a[k] * a[right] + dp[left][k] + dp[k][right]
                )
    return dp[0][n - 1]

print(max_coins([3, 1, 5, 8]))                    # 167
```
