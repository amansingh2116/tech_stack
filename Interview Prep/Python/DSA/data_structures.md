# Data Structures in Python

> Resources: https://www.youtube.com/playlist?list=PLxgZQoSe9cg2DC5wMlW7d0zvSkRXlTobC
https://www.youtube.com/playlist?list=PLKYEe2WisBTGq9T0wPulXz1otUsVeOGey
---

## Table of Contents

0. [Roadmap](#0-roadmap)
1. [Arrays and Python lists](#1-arrays-and-python-lists)
2. [Tuples](#2-tuples)
3. [Strings](#3-strings)
4. [Array and string problems](#4-array-and-string-problems)
5. [Hashing: hash functions, sets and dictionaries](#5-hashing-hash-functions-sets-and-dictionaries)
6. [Hashing problems](#6-hashing-problems)
7. [Linked lists](#7-linked-lists)
8. [Linked list problems](#8-linked-list-problems)
9. [Stacks and queues](#9-stacks-and-queues)
10. [Stack and queue problems](#10-stack-and-queue-problems)
11. [Trees and binary trees](#11-trees-and-binary-trees)
12. [Binary tree problems](#12-binary-tree-problems)
13. [Binary search trees](#13-binary-search-trees)
14. [Heaps and priority queues](#14-heaps-and-priority-queues)
15. [Complexity summary](#15-complexity-summary)
16. [Choosing the right data structure](#16-choosing-the-right-data-structure)
17. [Cheat sheet](#17-cheat-sheet)
18. [Practice problems with solutions](#18-practice-problems-with-solutions)

---

## 0. Roadmap

### 0.1 Why data structures?

Imagine someone forwards you a WhatsApp message with the raw coordinates of every house, hospital and school in India. The *data* is all there, but it is useless to you. Google Maps turns the same data into something useful because it stores it in a **structured** form (graphs, trees, ...) **and** runs **algorithms** on it (shortest path, traffic estimation). Useful software needs both:

> **Data structure** = a way of organising data so that the operations you need are efficient.
> **Algorithm** = a step-by-step procedure that uses the structure to produce a result.

Everything in this guide follows the same flow: **intuition → how it is stored → operations and their cost → Python code → problems**.

### 0.2 The map of this guide

```text
LINEAR (elements in a sequence)                 NON-LINEAR (hierarchy / relationships)
------------------------------------            ----------------------------------------
Arrays / lists / tuples / strings   (1-4)       Trees: binary tree, BST            (11-13)
Hash tables: set, dict              (5-6)       Heaps / priority queues            (14)
Linked lists                        (7-8)       (Graphs: next topic)
Stacks and queues                   (9-10)
```

| Structure | One-line idea | Python tool |
|---|---|---|
| Array | contiguous block, instant access by index | `list` |
| Tuple | read-only sequence | `tuple` |
| String | read-only sequence of characters | `str` |
| Hash set / map | instant lookup by value / key | `set`, `dict` |
| Linked list | nodes joined by pointers, cheap insert/delete at a known place | your own `ListNode` class |
| Stack | last in, first out | `list` (`append`/`pop`) |
| Queue | first in, first out | `collections.deque` |
| Binary tree | each node has at most two children | your own `TreeNode` class |
| BST | tree ordered so searching is fast | your own `TreeNode` class |
| Heap | tree where the min (or max) is always on top | `heapq` |

### 0.3 Recap: how to read complexity

$O(1)$ constant, $O(\log n)$ halving, $O(n)$ one pass, $O(n \log n)$ sorting, $O(n^2)$ nested loops. Full details are in the *Time & Space Complexity* guide. In this guide every operation lists its cost, and **"amortized"** means "average over many operations".

### 0.4 Two themes you will meet again and again

1. **Mutable vs immutable.** A mutable object (list, set, dict) can be changed in place; an immutable one (tuple, str, int) cannot. This decides what can be a dictionary key (§5) and how assignment behaves (§1.6).
2. **Pointers / references.** In a linked list or tree, a node *refers to* other nodes. Understanding "a variable holds a reference to an object" is the key to every pointer problem.

### 0.5 How to use this guide

- Read each section in order: intuition first, then the operations table, then the code.
- **Every Python block was executed**, and most are followed by a check against a brute-force or built-in version on random inputs (the `assert` lines). Blocks run top to bottom as one session: later blocks reuse names defined earlier (`ListNode`, `build_list`, `TreeNode`, `build_tree`, `random`, `deque`, ...), exactly like a notebook.
- Blocks marked `py` in the cheat sheet (§17) are templates, not runnable snippets.
- When you study a problem, cover the solution, state the idea in one sentence, then write the code.

---

## 1. Arrays and Python lists

### 1.1 Static arrays (how memory really works)

A **static array** is a **contiguous block of memory of fixed size**. Each slot has an **index** (position) starting at $0$; the last index is $\text{length} - 1$.

```text
index :   0    1    2    3    4
value : [ 1 ][ 2 ][ 3 ][ 4 ][ 5 ]        length (capacity) = 5, last index = 4
```

Because the elements sit side by side, the computer can jump straight to any position: address of element $i$ = start + $i \times$ element size. That is why **access by index is $O(1)$**.

```text
C / raw static array (stores values directly):
  [  1  ][  2  ][  3  ][  4  ][  5  ]

Python list (contiguous block of fixed-size object references/pointers):
  [ ptr0 ][ ptr1 ][ ptr2 ][ ptr3 ]
     │       │       │       │
     ▼       ▼       ▼       ▼
     5    "hello"  3.14    True
```

Because each pointer has the exact same byte size, Python still jumps to slot `i` in $O(1)$ even when elements have different types and sizes—and this also explains why shallow copying a list of lists shares the inner lists (§1.6).

| Operation on a static array | Cost | Why |
|---|---|---|
| Read `a[i]` | $O(1)$ | direct address calculation |
| Write `a[i] = x` | $O(1)$ | arrays are **mutable** |
| Search for a value (`x in a`) | $O(n)$ | may have to scan every slot |
| Insert in the middle / at the start | $O(n)$ | everything after it must **shift** right (and the last element falls off the end, since the size is fixed) |
| Delete from the middle / start | $O(n)$ | everything after it must **shift** left to keep the block contiguous |

```text
insert 5 at index 1 in [1, 2, 3, 4, 5]  (capacity 5):
before:  1  2  3  4  5
shift :  1  _  2  3  4      <- the old 5 is lost: a static array cannot grow
after :  1  5  2  3  4
```

### 1.2 Dynamic arrays (what Python's `list` is)

A **dynamic array** can change size. Under the hood it is a static array with **spare capacity at the end**:

```text
length 4, capacity 6:   [ 1 | 5 | 2 | 3 | _ | _ ]
append(7) -> uses a spare slot: O(1)
append(8) -> uses the last spare slot: O(1)
append(9) -> FULL: allocate a bigger array, copy all n elements, then add:  O(n)
```

If each time the array is full we allocate a bigger one (conceptually **double** the size), then the expensive $O(n)$ copies become rarer and rarer, so the average cost of `append` over many calls is $O(1)$. This is called **amortized $O(1)$**.

**Why doubling gives $O(1)$ amortized (geometric series proof):** Suppose we append $n$ items (say $n = 16$) starting from capacity $1$. Resizes copy elements at sizes $1, 2, 4, 8$:

```text
append # : 1   2   3   4   5 ... 8   9 ... 16
capacity : 1 → 2 → 4 → 4 → 8 ... 8 → 16 ... 16
copied   : 0 + 1 + 2 + 0 + 4 + ... + 8 = 15 items total (< n)
```

Total copies over $n$ appends is $1 + 2 + 4 + \ldots + \frac{n}{2} = n - 1$. Adding the $n$ normal appends gives $< 2n$ work for $n$ calls, so **$< 2$ operations per append on average**, i.e., **amortized $O(1)$**.

> CPython actually grows lists by roughly 12.5% plus a constant, not exactly doubling, but the amortized $O(1)$ conclusion is the same.

**Why only the *end* is cheap.** Appending and popping at the **end** never shift anything. Inserting or deleting anywhere else shifts the elements after it: $O(n)$.

### 1.3 Creating and using lists

```python
a = [1, 2, 3]
print(a, len(a), type(a))             # [1, 2, 3] 3 <class 'list'>

print(a[0], a[2])                     # 1 3       (indexing starts at 0)
print(a[-1], a[-2])                   # 3 2       (negative index counts from the back)

a[0] = 10                             # lists are mutable
print(a)                              # [10, 2, 3]

mixed = [5, "hello", 3.14, True]      # heterogeneous: any types together
print(mixed, mixed[1])                # [5, 'hello', 3.14, True] hello

print(a * 2, [0] * 5)                 # [10, 2, 3, 10, 2, 3] [0, 0, 0, 0, 0]
```

**Properties of a list:** ordered (keeps insertion order), indexable, mutable, allows duplicates, can hold different types, and has dynamic size.

### 1.4 List methods and their cost

| Method | What it does | Time |
|---|---|---|
| `len(a)` | number of elements | $O(1)$ |
| `a[i]`, `a[i] = x` | read / write | $O(1)$ |
| `a.append(x)` | add at the end | amortized $O(1)$ |
| `a.pop()` | remove and return the last | $O(1)$ |
| `a.insert(i, x)` | insert before index `i` | $O(n)$ |
| `a.pop(i)` | remove and return index `i` | $O(n)$ |
| `a.remove(x)` | remove the **first value** equal to `x` | $O(n)$ |
| `x in a` | membership test | $O(n)$ |
| `a.index(x)` | index of the first `x` (error if missing) | $O(n)$ |
| `a.count(x)` | how many times `x` occurs | $O(n)$ |
| `a.extend(b)` | append every element of `b` | $O(k)$ |
| `a.sort()`, `sorted(a)` | sort (in place / new list) | $O(n \log n)$ |
| `a.reverse()` | reverse in place | $O(n)$ |
| `a.copy()`, `a[:]` | shallow copy | $O(n)$ |
| `a.clear()` | remove everything | $O(n)$ |
| `min(a)`, `max(a)`, `sum(a)` | scan the list | $O(n)$ |

```python
a = [4, 2, 1, 7]

a.append(9)              # [4, 2, 1, 7, 9]
a.insert(2, 100)         # [4, 2, 100, 1, 7, 9]   (shifts the rest right)
print(a)

a.remove(100)            # removes the VALUE 100
print(a)                 # [4, 2, 1, 7, 9]

print(a.pop())           # 9   (removes the last element)
print(a.pop(1))          # 2   (removes index 1)
print(a)                 # [4, 1, 7]

b = [5, 5, 4, 3, 5]
print(b.count(5))        # 3
print(b.index(5))        # 0   first occurrence
print(b.index(5, 1))     # 1   search starting from index 1
print(min(b), max(b), sum(b))    # 3 5 22

b.sort(); print(b)       # [3, 4, 5, 5, 5]
b.reverse(); print(b)    # [5, 5, 5, 4, 3]
b.clear(); print(b)      # []
```

#### `append` vs `extend`

`append` adds its argument as **one element** (even if it is itself a list). `extend` adds **each element** of an iterable.

```python
a = [1, 2]
a.append([3, 4])
print(a, len(a))         # [1, 2, [3, 4]] 3     (a list inside a list)

b = [1, 2]
b.extend([3, 4])
print(b, len(b))         # [1, 2, 3, 4] 4
print(a[2][0])           # 3                    (index twice for nested lists)
```

### 1.5 Slicing

`a[start:stop:step]` takes elements from `start` up to **but not including** `stop`, moving by `step` (like `range`). Omitted parts default to the start, the end and $1$. Negative indices count from the back; a negative step walks backwards.

```text
values:     [ 10,  20,  30,  40,  50,  60,  70,  80 ]
pos idx:       0    1    2    3    4    5    6    7
neg idx:      -8   -7   -6   -5   -4   -3   -2   -1
```

```python
a = [10, 20, 30, 40, 50, 60, 70, 80]

print(a[2:5])        # [30, 40, 50]
print(a[:3])         # [10, 20, 30]
print(a[5:])         # [60, 70, 80]
print(a[:])          # a full (shallow) copy
print(a[::2])        # [10, 30, 50, 70]
print(a[1:7:3])      # [20, 50]
print(a[-3:])        # [60, 70, 80]
print(a[::-1])       # [80, 70, 60, 50, 40, 30, 20, 10]   (reversed copy)
print(a[6:1:-2])     # [70, 50, 30]
```

Slicing makes a **new list** and costs $O(k)$ for $k$ elements.

### 1.6 Assignment, aliasing and copying (very important)

`b = a` does **not** copy a list. It gives the **same object** a second name. A change through either name is visible through both.

```text
a ──►┌────────────┐
     │ [1, 2, 3]  │      b = a   (alias: one list, two names)
b ──►└────────────┘
```

```python
a = [1, 2, 3]
b = a                      # alias, NOT a copy
b.append(4)
print(a, b)                # [1, 2, 3, 4] [1, 2, 3, 4]
print(id(a) == id(b))      # True  (id = identity / "address" of the object)

c = a.copy()               # a new, independent list (shallow copy)
c.append(5)
print(a, c)                # [1, 2, 3, 4] [1, 2, 3, 4, 5]
print(id(a) == id(c))      # False
```

**Shallow vs deep copy.** `copy()` (and slicing) copies the *outer* list only. If the list contains other lists, those inner lists are still **shared**:

```text
shallow = grid.copy()               deep = copy.deepcopy(grid)
  outer copy shares rows:             independent outer AND inner lists:
  grid    ─► [ row0_ref, row1_ref ]   deep ─► [ copy_row0, copy_row1 ]
  shallow ─► [ row0_ref, row1_ref ]              └► [1, 2]   └► [3, 4]
```

```python
import copy

grid = [[1, 2], [3, 4]]
shallow = grid.copy()
deep = copy.deepcopy(grid)

grid[0][0] = 99
print(shallow)    # [[99, 2], [3, 4]]   inner list shared -> changed too
print(deep)       # [[1, 2], [3, 4]]    fully independent
```

> **Classic bug:** `[[0] * 3] * 3` repeats the **same** inner list three times. Build a matrix with a comprehension instead: `[[0] * 3 for _ in range(3)]`.

```python
bad = [[0] * 3] * 3
bad[0][0] = 1
print(bad)        # [[1, 0, 0], [1, 0, 0], [1, 0, 0]]   all rows are the same list

good = [[0] * 3 for _ in range(3)]
good[0][0] = 1
print(good)       # [[1, 0, 0], [0, 0, 0], [0, 0, 0]]
```

### 1.7 Subarray vs subsequence

| Term | Meaning | Example from `[2, 1, 5, 7, 8]` |
|---|---|---|
| **Subarray** | a **contiguous** part | `[1, 5, 7]` |
| **Subsequence** | elements in the **same order**, gaps allowed | `[2, 5, 8]` |

Both keep the original order. Every subarray is a subsequence, but not the other way round. Many problems hinge on which one is asked.

### 1.8 2-D lists (matrices)

A matrix is a **list of lists**. `m[i][j]` is row `i`, column `j`.

```python
m = [[5, 1, 8, 7],
     [3, 2, 9, 6],
     [5, 1, 3, 2]]
rows, cols = len(m), len(m[0])
print(rows, cols, m[1][2])                  # 3 4 9
print([sum(r) for r in m])                  # row sums     [21, 20, 11]
print([sum(r[j] for r in m) for j in range(cols)])   # column sums  [13, 4, 20, 15]
for row in m:                               # iterate every cell
    for x in row:
        pass
```

---

## 2. Tuples

A **tuple** is like a list that **cannot be changed after creation** (immutable). It is written with round brackets.

```python
t = (1, "hi", 3.5, 1)
print(t, type(t), len(t))      # (1, 'hi', 3.5, 1) <class 'tuple'> 4
print(t[0], t[-1], t[1:3])     # 1 1 ('hi', 3.5)    (indexing and slicing work)
print(t.count(1), t.index("hi"))    # 2 1

one = (5,)                     # a single-element tuple NEEDS the trailing comma
print(type(one), type((5)))    # <class 'tuple'> <class 'int'>

# t[0] = 9                     # TypeError: tuples do not support item assignment
```

| | list | tuple |
|---|---|---|
| Brackets | `[ ]` | `( )` |
| Mutable | yes | **no** |
| Ordered, indexable, duplicates, mixed types | yes | yes |
| `append`, `insert`, `remove`, `pop`, `sort`, `clear`, ... | yes | **no** |
| Can be a dict key / set member | **no** | **yes** (if its items are hashable) |
| Methods | many | only `count`, `index` |

**Why use tuples?** They protect data from accidental change, are slightly lighter, and, importantly, are **hashable**, so a tuple such as a coordinate `(3, 4)` can be a dictionary key or a set element. Copying a tuple needs no `copy()`: since nothing can be modified, sharing is harmless.

**Converting:** `list(t)` and `tuple(l)`.

```python
t = (3, 1, 2)
l = list(t)
l.sort()
print(l, tuple(l))             # [1, 2, 3] (1, 2, 3)

visited = {(0, 0), (0, 1)}     # tuples as set elements
print((0, 1) in visited)       # True
```

---

## 3. Strings

A **string** is an immutable sequence of characters. Python has no separate `char` type: a single character is just a string of length 1.

```python
s = "hello"
print(s[0], s[-1], s[1:4], len(s))   # h o ell 5
print(type(s))                       # <class 'str'>

text = """My name is Abhinav.
I love coding."""                    # triple quotes: multi-line string
print(text)

# s[0] = "H"                         # TypeError: strings are immutable
t = "H" + s[1:]                      # build a NEW string instead
print(t)                             # Hello
print("ab" * 3)                      # ababab
```

**Immutability and cost.** Any "modification" creates a **new** string and copies the characters, $O(n)$. Building a string of length $n$ with `s += ch` inside a loop forces copies of sizes $1 + 2 + 3 + \ldots + n = \frac{n(n+1)}{2} = O(n^2)$ total work! Collecting pieces in a list (`append` is amortized $O(1)$) and joining once with `"".join(parts)` pre-allocates the final buffer in one pass and copies each character once: $O(n)$ time and space.

### 3.1 String methods

Every method that "changes" a string **returns a new string** and leaves the original untouched.

| Method | Result (for `s = "Hello World"`) |
|---|---|
| `s.upper()` / `s.lower()` | `"HELLO WORLD"` / `"hello world"` |
| `s.capitalize()` | first letter upper, rest lower: `"Hello world"` |
| `s.replace("o", "0")` | `"Hell0 W0rld"` (all occurrences) |
| `s.count("l")` | `3` |
| `s.find("o")` | first index or `-1`: `4` |
| `s.index("o")` | first index, **error** if missing: `4` |
| `s.startswith("He")`, `s.endswith("ld")` | `True`, `True` |
| `"  hi  ".strip()` | `"hi"` (removes spaces at both ends; middle untouched) |
| `s.isalpha()`, `s.isdigit()`, `s.isalnum()` | character-class checks |
| `s.split()` | `['Hello', 'World']` |
| `"-".join(["a", "b", "c"])` | `"a-b-c"` |

```python
s = "Hello World"
print(s.upper(), s.lower(), s.capitalize())    # HELLO WORLD hello world Hello world
print(s.replace("o", "0"))                     # Hell0 W0rld
print(s.count("l"), s.find("o"), s.find("z"))  # 3 4 -1
print(s.startswith("He"), s.endswith("ld"))    # True True
print("  PW Skills   ".strip() + "|")          # PW Skills|
s2 = s.lower()                                  # keep the result, s itself is unchanged
print(s, s2)                                    # Hello World hello world
```

### 3.2 `split` and `join` (opposites)

```python
sentence = "Hello my   name is Abhinav"
print(sentence.split())            # ['Hello', 'my', 'name', 'is', 'Abhinav']   (any run of spaces)
print(sentence.split(" "))         # ['Hello', 'my', '', '', 'name', 'is', 'Abhinav']  (each single space)
print("a,b,c".split(","))          # ['a', 'b', 'c']
print(list("abc"))                 # ['a', 'b', 'c']                            (characters)

words = ["Hi", "my", "name"]
print(" ".join(words))             # Hi my name
print("".join(["a", "b", "c"]))    # abc   (the "glue" string goes between the items)
```

### 3.3 Escape characters, ASCII, `ord` and `chr`

```python
print("Hello\nWorld")      # \n = new line
print("a\tb")              # \t = tab
print(ord("a"), ord("A"), ord("0"))   # 97 65 48    (ASCII/Unicode code of a character)
print(chr(97), chr(65))               # a A
print(ord("z"), ord("Z"), ord("9"))   # 122 90 57
```

Useful ranges: `'a'..'z'` = 97..122, `'A'..'Z'` = 65..90, `'0'..'9'` = 48..57. So a character `c` is a lowercase letter when `97 <= ord(c) <= 122`, and `ord(c) - ord('a')` gives its alphabet position $0..25$. This is how you can write `isalnum` by hand (used in the palindrome problem).

```python
def is_alnum(c):
    o = ord(c)
    return 97 <= o <= 122 or 65 <= o <= 90 or 48 <= o <= 57

print([is_alnum(c) for c in "a,Z 9"])     # [True, False, True, False, True]
```

### 3.4 Strings as sequences

Strings support indexing, slicing (`s[::-1]` reverses), `len`, iteration and `in` (substring test). Reversing, comparing and counting characters are the building blocks of the problems below.

```python
s = "madam"
print(s == s[::-1])        # True  (palindrome)
for i, ch in enumerate("abc"):
    print(i, ch)           # 0 a / 1 b / 2 c
print("ell" in "hello")    # True
```

| Operation | Time |
|---|---|
| `s[i]`, `len(s)` | $O(1)$ |
| slicing, `+`, `upper`, `replace`, `strip`, `split`, `join` | $O(n)$ |
| `x in s`, `find`, `count` | $O(n)$ (worst case $O(nm)$ for a pattern of length $m$) |

---

## 4. Array and string problems

Almost every problem below uses one of a few reusable patterns. Learn the pattern and the problems become variations.

| Pattern | Idea | Typical use |
|---|---|---|
| **Prefix sum** | store running totals so any range sum is a subtraction | running sum, subarray sums |
| **Two pointers (same direction)** | a *read* pointer scans, a *write* pointer builds the answer in place | remove duplicates, partition by parity |
| **Two pointers (opposite ends)** | `i` from the left, `j` from the right, move them toward each other | palindrome, reverse, sorted two-sum |
| **Running best** | carry `best so far` while scanning once | Kadane, stock profit |
| **Boundary shrinking** | keep four edges and shrink them | spiral matrix |

### 4.1 Running sum of a 1-D array (prefix sum)

**Problem.** Given `nums`, return `run` where `run[i] = nums[0] + ... + nums[i]`.

**Idea.** `run[i] = run[i-1] + nums[i]`. Each answer reuses the previous one, so one pass is enough.

```text
nums = [3, 1, 8, 2, 10, 5]
run  = [3, 4, 12, 14, 24, 29]
```

```python
def running_sum(nums):
    ans = [nums[0]]
    for i in range(1, len(nums)):
        ans.append(ans[i - 1] + nums[i])
    return ans

print(running_sum([3, 1, 8, 2, 10, 5]))      # [3, 4, 12, 14, 24, 29]

from itertools import accumulate
assert running_sum([3, 1, 8, 2, 10, 5]) == list(accumulate([3, 1, 8, 2, 10, 5]))
```

**Time** $O(n)$, **space** $O(n)$ for the answer. *Why it matters:* once you have prefix sums, the sum of any range $[l, r]$ is `run[r] - run[l-1]` in $O(1)$.

### 4.2 Remove duplicates from a sorted array (I and II)

**Problem I.** The array is sorted. Remove duplicates **in place** so each value appears once; return the new length `k`. Only the first `k` slots matter. Use $O(1)$ extra space.

**Idea.** Because it is sorted, equal values are neighbours. Keep a **write pointer** `start` at the last unique value. Scan with `i`; whenever `nums[i] != nums[start]` we found a new value: move `start` forward and copy it there.

```text
nums = [3, 3, 5, 7, 7, 7, 9, 9, 12]
start=0 (3).  i=1: 3==3 skip.  i=2: 5!=3 -> start=1, nums[1]=5
              i=3: 7!=5 -> start=2, nums[2]=7   ... and so on
result prefix = [3, 5, 7, 9, 12]   k = start + 1 = 5
```

```python
def remove_duplicates(nums):
    if not nums:
        return 0
    start = 0
    for i in range(1, len(nums)):
        if nums[i] != nums[start]:
            start += 1
            nums[start] = nums[i]
    return start + 1

a = [3, 3, 5, 7, 7, 7, 9, 9, 12]
k = remove_duplicates(a)
print(k, a[:k])          # 5 [3, 5, 7, 9, 12]
```

**Problem II.** Each value may appear **at most twice**.

**Idea.** The first two elements are always allowed. After that, `nums[i]` may be written only if it differs from the element **two places behind the write position**. If `nums[i] == nums[write-2]`, then (sorted!) we already kept two copies of it.

**Generalisation.** For "at most $k$ copies": allow while `write < k`, otherwise require `x != nums[write - k]` (note the array is sorted, so comparing only against $k$ slots back tells us whether $k$ equal copies are already sitting right behind `write`).

```text
nums = [3, 3, 3, 5, 7, 7, 7], k = 2
x=3 (write=0 < 2): keep at 0 -> [3, ...]       write=1
x=3 (write=1 < 2): keep at 1 -> [3, 3, ...]    write=2
x=3 (nums[0]==3) : SKIP! already two 3s
x=5 (nums[0]!=5) : keep at 2 -> [3, 3, 5, ...] write=3
x=7 (nums[1]!=7) : keep at 3 -> [3, 3, 5, 7]   write=4
x=7 (nums[2]!=7) : keep at 4 -> [..., 7, 7]    write=5
x=7 (nums[3]==7) : SKIP! already two 7s
```

```python
def remove_duplicates_k(nums, k=2):
    write = 0
    for x in nums:
        # First k elements always fit; later elements are kept only if they
        # differ from the item k slots earlier (meaning < k copies written so far).
        if write < k or x != nums[write - k]:
            nums[write] = x
            write += 1
    return write

a = [3, 3, 3, 5, 7, 7, 7, 9, 9, 9, 9, 12, 12]
n = remove_duplicates_k(a, 2)
print(n, a[:n])          # 9 [3, 3, 5, 7, 7, 9, 9, 12, 12]

import random
for _ in range(300):
    arr = sorted(random.randint(0, 6) for _ in range(random.randint(0, 15)))
    expected = []
    for x in arr:
        if expected.count(x) < 2:
            expected.append(x)
    b = arr[:]
    m = remove_duplicates_k(b, 2)
    assert b[:m] == expected
print("remove duplicates (k=2) verified")
```

With `k=1` the same function solves Problem I. **Time** $O(n)$, **space** $O(1)$.

### 4.3 Sort array by parity

**Problem.** Move all even numbers to the front, odds to the back. Any order inside each group is fine.

**Idea.** `start` marks where the next even number belongs. Scan with `i`; every time you meet an even number, swap it into `start` and advance `start`.

```text
[5, 1, 6, 2, 7, 4, 3]   start=0
i=2 (6 even): swap with start=0 -> [6, 1, 5, 2, 7, 4, 3], start=1
i=3 (2 even): swap with start=1 -> [6, 2, 5, 1, 7, 4, 3], start=2
i=5 (4 even): swap with start=2 -> [6, 2, 4, 1, 7, 5, 3]
```

```python
def sort_by_parity(nums):
    start = 0
    for i in range(len(nums)):
        if nums[i] % 2 == 0:
            nums[i], nums[start] = nums[start], nums[i]
            start += 1
    return nums

r = sort_by_parity([5, 1, 6, 2, 7, 4, 3])
print(r)                                   # [6, 2, 4, 1, 7, 5, 3]
k = sum(1 for x in r if x % 2 == 0)
assert all(x % 2 == 0 for x in r[:k]) and all(x % 2 == 1 for x in r[k:])
```

Swap in Python is one line: `a, b = b, a`. **Time** $O(n)$, **space** $O(1)$. This "partition with a write pointer" is the same idea used inside quicksort.

### 4.4 Maximum subarray (Kadane's algorithm)

**Problem.** Find the contiguous subarray with the largest sum (at least one element).

**Idea.** Keep `cur`, the best sum of a subarray **ending at the current position**. At element `x`, either extend the previous subarray (`cur + x`) or start fresh at `x`: notice `cur + x > x` if and only if `cur > 0`. Whenever `cur < 0`, carrying a negative prefix can only shrink any future sum, so we drop it (`max(cur, 0)`). Initializing `best = nums[0]` (not `0`) handles arrays where every number is negative, since at least one element must be picked.

```text
nums = [5, -1, -7, 6, 2, -3, 5, -10, 2]
cur :   5   4  -3→0  6  8   5  10   0   2        best = 10   (subarray [6, 2, -3, 5])
```

```python
def max_subarray(nums):
    best = nums[0]                  # must pick >= 1 element, so start with nums[0]
    cur = 0
    for x in nums:
        cur = max(cur, 0) + x       # extend previous subarray iff cur > 0; else restart at x
        best = max(best, cur)
    return best

def max_subarray_with_indices(nums):        # bonus: also return (best_sum, start, end)
    best, cur = nums[0], 0
    best_l = best_r = cur_l = 0
    for r, x in enumerate(nums):
        if cur <= 0:                        # restart subarray at r
            cur, cur_l = x, r
        else:
            cur += x
        if cur > best:
            best, best_l, best_r = cur, cur_l, r
    return best, best_l, best_r

print(max_subarray([5, -1, -7, 6, 2, -3, 5, -10, 2]))   # 10
print(max_subarray([-3, -1, -2]))                       # -1  (all negative: the largest element)

for _ in range(300):
    arr = [random.randint(-6, 6) for _ in range(random.randint(1, 10))]
    brute = max(sum(arr[i:j]) for i in range(len(arr)) for j in range(i + 1, len(arr) + 1))
    assert max_subarray(arr) == brute
print("kadane verified")
```

**Time** $O(n)$, **space** $O(1)$. (The same algorithm appears as a DP in the *Dynamic Programming* guide.)

### 4.5 Best time to buy and sell stock

**Problem I (one transaction).** `prices[i]` is the price on day `i`. Buy once, then sell later. Maximise profit.

**Idea.** Selling today, the best buy is the **cheapest price seen before today**. Keep `min_price`; profit today is `price - min_price`.

```python
def max_profit_one(prices):
    min_price = prices[0]
    best = 0
    for p in prices[1:]:
        best = max(best, p - min_price)
        min_price = min(min_price, p)
    return best

print(max_profit_one([7, 1, 5, 3, 6, 4]))     # 5   (buy at 1, sell at 6)
print(max_profit_one([7, 6, 4, 3, 1]))        # 0   (never profitable)
```

**Problem II (unlimited transactions).** You may buy and sell many times, but hold at most one share.

**Idea.** Any rising slope `a -> b -> c` ($a < b < c$) has profit $(c - a) = (b - a) + (c - b)$, so summing **every positive daily jump** `prices[i+1] - prices[i]` captures the exact sum of every valley-to-peak run.

```text
prices: 7   1 ↗ 5 ↘ 3 ↗ 6 ↘ 4
gains :     (+4)    (+3)      = 7 total
```

```python
def max_profit_many(prices):
    profit = 0
    for i in range(len(prices) - 1):
        if prices[i + 1] > prices[i]:
            profit += prices[i + 1] - prices[i]
    return profit

print(max_profit_many([7, 1, 5, 3, 6, 4]))    # 7   (1->5 gives 4, 3->6 gives 3)

for _ in range(300):
    p = [random.randint(1, 9) for _ in range(random.randint(1, 8))]
    brute1 = max([0] + [p[j] - p[i] for i in range(len(p)) for j in range(i + 1, len(p))])
    assert max_profit_one(p) == brute1
print("stock I verified")
```

Both are $O(n)$ time and $O(1)$ space.

### 4.6 Richest customer wealth

**Problem.** `accounts[i][j]` = money customer `i` has in bank `j`. Return the maximum total over customers.

```python
def maximum_wealth(accounts):
    return max(sum(row) for row in accounts)

accounts = [[1, 2, 3], [3, 2, 1], [5, 1, 1]]
print(maximum_wealth(accounts))     # 7
```

$O(m \cdot n)$ time. This is the simplest "iterate over a 2-D list" pattern.

### 4.7 Spiral matrix

**Problem.** Return all elements of an $m \times n$ matrix in clockwise spiral order.

**Idea.** Keep four boundaries: `top`, `bottom`, `left`, `right`. Peel the outer ring in four moves, then shrink the boundaries and repeat.

```text
 left → → → right
 top  1  2  3  4        move 1: top row, left→right, then top += 1
      5  6  7  8        move 2: right column, top→bottom, then right -= 1
      9 10 11 12        move 3: bottom row, right→left, then bottom -= 1
 bottom                 move 4: left column, bottom→top, then left += 1
```

After the first two moves the ring may be exhausted (a single row or column), so **re-check** the boundaries before moves 3 and 4:
- For a single row `[[1, 2, 3]]` (`top=0, bottom=0`), move 1 consumes row 0 and increments `top` to `1`. Without `if top <= bottom:`, move 3 would scan row 0 backwards again (`[3, 2, 1]`)!
- Similarly, for a single column `[[1], [2], [3]]` (`left=0, right=0`), move 2 consumes column 0 and decrements `right` to `-1`. Without `if left <= right:`, move 4 would walk back up column `-1` or duplicate elements.

```python
def spiral_order(matrix):
    res = []
    top, bottom = 0, len(matrix) - 1
    left, right = 0, len(matrix[0]) - 1
    while top <= bottom and left <= right:
        for j in range(left, right + 1):            # → top row
            res.append(matrix[top][j])
        top += 1
        for i in range(top, bottom + 1):            # ↓ right column
            res.append(matrix[i][right])
        right -= 1
        if top <= bottom:
            for j in range(right, left - 1, -1):    # ← bottom row
                res.append(matrix[bottom][j])
            bottom -= 1
        if left <= right:
            for i in range(bottom, top - 1, -1):    # ↑ left column
                res.append(matrix[i][left])
            left += 1
    return res

m = [[1, 2, 3, 4],
     [5, 6, 7, 8],
     [9, 10, 11, 12]]
print(spiral_order(m))          # [1, 2, 3, 4, 8, 12, 11, 10, 9, 5, 6, 7]

def spiral_alt(mat):            # independent method: peel the top row, rotate the rest
    mat = [r[:] for r in mat]
    out = []
    while mat:
        out += mat.pop(0)
        mat = [list(r) for r in zip(*mat)][::-1]
    return out

for _ in range(200):
    r, c = random.randint(1, 5), random.randint(1, 5)
    mm = [[random.randint(0, 99) for _ in range(c)] for _ in range(r)]
    assert spiral_order(mm) == spiral_alt(mm)
print("spiral verified")
```

**Time** $O(m \cdot n)$ (each cell once), **space** $O(1)$ beyond the output.

### 4.8 Defanging an IP address

**Problem.** Replace every `.` with `[.]`.

```python
def defang(address):
    return address.replace(".", "[.]")

def defang_manual(address):                 # when built-ins are not allowed
    out = []
    for ch in address:
        out.append("[.]" if ch == "." else ch)
    return "".join(out)

print(defang("1.1.1.1"), defang_manual("255.100.50.0"))
# 1[.]1[.]1[.]1 255[.]100[.]50[.]0
```

### 4.9 Valid palindrome

**Problem.** Ignore case and every non-alphanumeric character. Is the string a palindrome (reads the same forwards and backwards)?

**Idea (two pointers).** `i` at the start, `j` at the end. If `s[i]` is not alphanumeric move `i` right; if `s[j]` is not, move `j` left; otherwise compare (lower-cased) and move both inward.

```python
def is_palindrome(s):
    i, j = 0, len(s) - 1
    while i < j:
        if not s[i].isalnum():
            i += 1
        elif not s[j].isalnum():
            j -= 1
        else:
            if s[i].lower() != s[j].lower():
                return False
            i += 1
            j -= 1
    return True

print(is_palindrome("A man, a plan, a canal: Panama"))   # True
print(is_palindrome("race a car"))                       # False

for _ in range(300):
    s = "".join(random.choice("aAbB ,1") for _ in range(random.randint(0, 9)))
    clean = "".join(c.lower() for c in s if c.isalnum())
    assert is_palindrome(s) == (clean == clean[::-1])
print("palindrome verified")
```

**Time** $O(n)$, **space** $O(1)$. (The `ord`-range check from §3.3 can replace `isalnum`.)

### 4.10 Reverse a string / list of characters in place

**Problem.** `s` is a **list** of characters; reverse it **in place** ($O(1)$ extra memory).

**Idea.** Swap the two ends and move inward.

```python
def reverse_string(s):
    i, j = 0, len(s) - 1
    while i < j:
        s[i], s[j] = s[j], s[i]
        i += 1
        j -= 1

chars = list("Abhinav")
reverse_string(chars)
print("".join(chars))          # vanihbA
```

> **Pitfall.** Inside a function, `s = s[::-1]` rebinds the *local* name to a new list; the caller's list is unchanged. To modify the caller's object write `s[:] = s[::-1]` or use the swap loop.

### 4.11 Reverse the words of a sentence

**Problem.** `"the sky  is blue"` → `"blue is sky the"`; remove extra spaces.

```python
def reverse_words(s):
    return " ".join(s.split()[::-1])        # split() already drops extra spaces

print(reverse_words("  hello   my name is  Abhinav "))   # Abhinav is name my hello
```

**Without `split`/`join`/`reverse` (the interview follow-up).** Scan from the back, skip spaces, find each word's boundaries, and collect words.

```python
def reverse_words_manual(s):
    words = []
    i = len(s) - 1
    while i >= 0:
        while i >= 0 and s[i] == " ":        # skip spaces
            i -= 1
        if i < 0:
            break
        j = i
        while i >= 0 and s[i] != " ":        # walk to the start of the word
            i -= 1
        words.append(s[i + 1:j + 1])
    res = ""
    for k, w in enumerate(words):
        res = w if k == 0 else res + " " + w
    return res

for _ in range(300):
    s = "".join(random.choice("ab  ") for _ in range(random.randint(0, 12)))
    assert reverse_words_manual(s) == reverse_words(s)
print("reverse words verified")
```

### 4.12 Length of the last word

**Problem.** Return the length of the last word in a string that may have trailing spaces.

**Idea.** Walk from the end: skip trailing spaces, then count until the next space.

```python
def length_of_last_word(s):
    i = len(s) - 1
    while i >= 0 and s[i] == " ":
        i -= 1
    count = 0
    while i >= 0 and s[i] != " ":
        count += 1
        i -= 1
    return count

print(length_of_last_word("   fly me   to   the moon  "))   # 4
for _ in range(300):
    s = "".join(random.choice("ab ") for _ in range(random.randint(0, 10)))
    w = s.split()
    assert length_of_last_word(s) == (len(w[-1]) if w else 0)
print("last word verified")
```

$O(n)$ time, $O(1)$ space, no new list created.

---

## 5. Hashing: hash functions, sets and dictionaries

### 5.1 The problem hashing solves

Looking for a value in a list takes $O(n)$ (scan everything). A **hash table** answers "is it here?" and "what is stored under this key?" in **$O(1)$ on average**, no matter how many items it holds.

### 5.2 How a hash table works

A hash table is an array of **buckets** (positions). A **hash function** turns a key into a bucket index:

```text
index = hash(key) mod (number of buckets)
```

Toy hash function: add the alphabet positions of the letters ($a=1, \ldots, z=26$), then take the remainder after dividing by the number of buckets. With 5 buckets:

| key | letters | sum | sum mod 5 | bucket |
|---|---|---|---|---|
| `greg` | 7+18+5+7 | 37 | 2 | 2 |
| `gre` | 7+18+5 | 30 | 0 | 0 |
| `grg` | 7+18+7 | 32 | 2 | **2 (collision with `greg`)** |

```text
1) Separate Chaining                 2) Linear Probing (size 5)
   bucket 0: [gre]                      [0] gre
   bucket 1:                            [1]
   bucket 2: [greg] -> [grg]            [2] greg   (if deleted -> DELETED tombstone!)
   bucket 3:                            [3] grg    (probed +1 past slot 2)
   bucket 4:                            [4]
```

A **collision** means two different keys map to the same bucket. There are far more possible keys than buckets, so collisions are unavoidable. Two standard fixes:

1. **Separate chaining.** Each bucket holds a small list (a linked list in theory) of all keys that landed there. Lookup: hash → go to the bucket → scan that short chain.
2. **Open addressing with linear probing.** Everything lives in the array itself. If bucket `i` is taken, try `i+1`, `i+2`, ... (wrapping around) until you find a free slot. Lookup follows the same path and stops at an **empty** slot (not found). **Deletion** must leave a special marker (a *tombstone* `DELETED`) instead of `EMPTY`: in the diagram above, if `greg` at slot `2` were set back to `EMPTY`, a lookup for `grg` (which also hashes to `2`) would stop at slot `2` and falsely report "not found"! Tombstones tell `get()` "keep probing past here", while `put()` can still reuse tombstone slots.

**Complexity & resizing (load factor).** The **load factor** is $\alpha = \frac{n}{\text{buckets}}$. With a good hash function, keys spread evenly so chains/probe paths stay short and `add`, `lookup`, `remove` take **$O(1)$ on average**. When $\alpha$ crosses a threshold (around $0.67$–$0.75$), real hash tables **resize** (allocate roughly $2\times$ more buckets and **re-hash every key**, because `hash(key) % new_buckets` changes slot positions). Even with occasional $O(n)$ resizes, inserts remain **amortized $O(1)$** (same doubling argument as dynamic arrays). In the worst case (every key collides), performance degrades to $O(n)$. (To prevent crafted-input hash-collision attacks, Python randomizes `hash()` of strings on every interpreter startup.)

### 5.3 Build one yourself (to see what `dict` does)

```python
class ChainedHashMap:
    """Hash map using separate chaining. Keys are strings (toy hash)."""
    def __init__(self, buckets=5):
        self.buckets = [[] for _ in range(buckets)]
        self.size = 0

    def _index(self, key):
        total = sum(ord(c) - 96 for c in key.lower() if c.isalpha())   # a=1 ... z=26
        return total % len(self.buckets)

    def put(self, key, value):
        bucket = self.buckets[self._index(key)]
        for pair in bucket:
            if pair[0] == key:
                pair[1] = value                 # key exists: update
                return
        bucket.append([key, value])             # new key: add to the chain
        self.size += 1

    def get(self, key, default=None):
        for k, v in self.buckets[self._index(key)]:
            if k == key:
                return v
        return default

    def remove(self, key):
        bucket = self.buckets[self._index(key)]
        for i, (k, _) in enumerate(bucket):
            if k == key:
                bucket.pop(i)
                self.size -= 1
                return True
        return False

h = ChainedHashMap()
for name, num in [("greg", 7), ("gre", 5), ("grg", 3), ("joe", 1)]:
    h.put(name, num)
print(h._index("greg"), h._index("gre"), h._index("grg"))   # 2 0 2
print(h.get("greg"), h.get("grg"), h.get("zed"))            # 7 3 None
h.remove("greg")
print(h.get("greg"), h.get("grg"), h.size)                  # None 3 3
```

And the same with linear probing and tombstones:

```python
EMPTY, DELETED = object(), object()

class ProbingHashMap:
    """Open addressing with linear probing (fixed capacity for clarity)."""
    def __init__(self, capacity=8):
        self.keys = [EMPTY] * capacity
        self.vals = [None] * capacity
        self.cap = capacity

    def _start(self, key):
        return sum(ord(c) - 96 for c in key.lower() if c.isalpha()) % self.cap

    def put(self, key, value):
        i, first_free = self._start(key), None
        for _ in range(self.cap):
            if self.keys[i] is EMPTY:
                break
            if self.keys[i] is DELETED:
                if first_free is None:
                    first_free = i
            elif self.keys[i] == key:
                self.vals[i] = value
                return
            i = (i + 1) % self.cap
        slot = first_free if first_free is not None else i
        if self.keys[slot] is not EMPTY and self.keys[slot] is not DELETED:
            raise RuntimeError("table full")
        self.keys[slot], self.vals[slot] = key, value

    def get(self, key, default=None):
        i = self._start(key)
        for _ in range(self.cap):
            if self.keys[i] is EMPTY:           # a truly empty slot ends the search
                return default
            if self.keys[i] is not DELETED and self.keys[i] == key:
                return self.vals[i]
            i = (i + 1) % self.cap
        return default

    def remove(self, key):
        i = self._start(key)
        for _ in range(self.cap):
            if self.keys[i] is EMPTY:
                return False
            if self.keys[i] is not DELETED and self.keys[i] == key:
                self.keys[i] = DELETED          # tombstone, NOT empty
                return True
            i = (i + 1) % self.cap
        return False

p = ProbingHashMap()
p.put("greg", 1); p.put("grg", 2)               # both start at the same slot; grg is probed forward
print(p.get("greg"), p.get("grg"), p.get("g"))  # 1 2 None
p.remove("greg")
print(p.get("grg"))                             # 2   (tombstone keeps the probe path intact)

import random, string
ref, a, b = {}, ChainedHashMap(7), ProbingHashMap(256)
for _ in range(500):
    k = "".join(random.choice("abcde") for _ in range(random.randint(1, 3)))
    op = random.choice(["put", "put", "get", "remove"])
    if op == "put":
        v = random.randint(0, 99); ref[k] = v; a.put(k, v); b.put(k, v)
    elif op == "get":
        assert a.get(k) == ref.get(k) == b.get(k)
    else:
        existed = k in ref; ref.pop(k, None)
        assert a.remove(k) == existed == b.remove(k)
print("hash maps verified against dict")
```

Python's `dict` and `set` are highly tuned hash tables written in C; use them instead of rolling your own.

### 5.4 What can be a key? (hashable objects)

The hash of a key must **never change**, otherwise the key would be looked up in the wrong bucket. So only **immutable** objects are hashable.

| Hashable (usable as dict key / set element) | Not hashable |
|---|---|
| `int`, `float`, `str`, `bool` | `list` |
| `tuple` (if all its items are hashable) | `dict` |
| `frozenset` | `set` |

```python
d = {(1, 2): "a point", "x": 1, 5: "five"}
print(d[(1, 2)])                 # a point
try:
    d[[1, 2]] = "nope"
except TypeError as e:
    print("TypeError:", e)       # TypeError: unhashable type: 'list'
```

Values in a dictionary can be anything; only **keys** must be hashable.

### 5.5 Sets

A **set** stores **unique** elements, with **no order** and **no indexing**. It is a hash table with keys only.

```python
s = {2, 5, 6, 2, 2, 5, "hello", "hello"}
print(s, len(s))                  # {2, 5, 6, 'hello'} 4   (duplicates vanish; print order may vary)

empty = set()                     # {} would create an EMPTY DICTIONARY, not a set
print(type({}), type(empty))      # <class 'dict'> <class 'set'>

nums = [1, 2, 2, 3, 3, 3, 4]
print(len(set(nums)))             # 4  <- number of unique elements
print(sorted(set(nums)))          # [1, 2, 3, 4]
```

| Operation | Meaning | Time |
|---|---|---|
| `s.add(x)` | insert (ignored if present) | $O(1)$ avg |
| `x in s` | membership | $O(1)$ avg |
| `s.remove(x)` | delete; **KeyError** if missing | $O(1)$ avg |
| `s.discard(x)` | delete; **silent** if missing | $O(1)$ avg |
| `s.pop()` | remove an arbitrary element | $O(1)$ |
| `s.clear()`, `len(s)` | | $O(n)$, $O(1)$ |
| `s.copy()` | independent (shallow) copy | $O(n)$ |
| `for x in s` | iterate (order not guaranteed) | $O(n)$ |

```python
s = {1, 2, 3}
s.add(4); s.add(4)                # second add changes nothing
s.discard(99)                     # fine
print(s, 2 in s)                  # {1, 2, 3, 4} True
s.remove(1)
try:
    s.remove(99)
except KeyError:
    print("remove raises KeyError when the element is missing")
```

**Set algebra** (same as the Venn diagrams from maths). With `A = {1, 8, 5, 2, 4}` and `B = {8, 2, 9, 6}`:

| Operation | Operator | Method | Result |
|---|---|---|---|
| Union | `A \| B` | `A.union(B)` | `{1, 2, 4, 5, 6, 8, 9}` |
| Intersection | `A & B` | `A.intersection(B)` | `{2, 8}` |
| Difference | `A - B` | `A.difference(B)` | `{1, 4, 5}` |
| Symmetric difference | `A ^ B` | `A.symmetric_difference(B)` | `{1, 4, 5, 6, 9}` |

```python
A, B = {1, 8, 5, 2, 4}, {8, 2, 9, 6}
print(sorted(A | B), sorted(A & B))     # [1, 2, 4, 5, 6, 8, 9] [2, 8]
print(sorted(A - B), sorted(B - A))     # [1, 4, 5] [6, 9]
print(sorted(A ^ B))                    # [1, 4, 5, 6, 9]   (union minus intersection)
```

**When to reach for a set:** remove duplicates, count unique items, fast membership tests ("have I seen this?"), set algebra.

### 5.6 Dictionaries (hash maps)

A **dictionary** stores **key → value** pairs. Keys are unique and hashable; values are anything. Since Python 3.7 a dict **remembers insertion order**.

```python
d = {1: "Abhinav", "hello": 100, 10.5: "x"}
print(d[1], d["hello"], len(d), type(d))   # Abhinav 100 3 <class 'dict'>

d["new"] = 5                 # add a key (or overwrite if it exists)
d[1] = "Peace"               # update the value of an existing key
print(d)

print(d.get("zzz"), d.get("zzz", 0))       # None 0     (get never raises)
# d["zzz"]                                 # KeyError if the key is missing
print("hello" in d, "zzz" in d)            # True False (membership tests KEYS)

d.pop("new")                               # remove a key (returns its value)
del d[10.5]
print(d)                                   # {1: 'Peace', 'hello': 100}

d.update({"a": 1, "b": 2})                 # merge another dict in
print(list(d.keys()))                      # [1, 'hello', 'a', 'b']
print(list(d.values()))                    # ['Peace', 100, 1, 2]
for key, value in d.items():               # iterate key/value pairs
    pass
```

| Operation | Time (avg) |
|---|---|
| `d[k]`, `d[k] = v`, `k in d`, `d.get(k)`, `d.pop(k)` | $O(1)$ |
| `len(d)` | $O(1)$ |
| iterate `.keys()`, `.values()`, `.items()` | $O(n)$ |

**Copying.** `d2 = d` is an alias; `d.copy()` is a shallow copy (same caution as lists).

### 5.7 The frequency-counting pattern

Counting how many times each element occurs is the most common dictionary use.

```python
names = ["Abhinav", "Aman", "Abhinav", "Rahul", "Aman", "Abhinav"]

freq = {}
for name in names:
    if name not in freq:
        freq[name] = 1
    else:
        freq[name] += 1
print(freq)                          # {'Abhinav': 3, 'Aman': 2, 'Rahul': 1}

freq2 = {}
for name in names:                   # shorter with .get(key, default)
    freq2[name] = freq2.get(name, 0) + 1
assert freq == freq2

from collections import Counter, defaultdict
print(Counter(names))                # Counter({'Abhinav': 3, 'Aman': 2, 'Rahul': 1})
print(Counter("physics skills"))     # works on strings too (counts every character)

groups = defaultdict(list)           # missing key -> automatically starts as []
for w in ["eat", "tea", "tan"]:
    groups[len(w)].append(w)
print(dict(groups))                  # {3: ['eat', 'tea', 'tan']}

counts = defaultdict(int)            # missing key -> 0
for ch in "banana":
    counts[ch] += 1
print(dict(counts))                  # {'b': 1, 'a': 3, 'n': 2}
```

- `collections.Counter(iterable)` builds the frequency dict in one line (also has `.most_common(k)`).
- `collections.defaultdict(factory)` creates missing keys on demand, which removes the "if key not in d" boilerplate.
- In interviews a plain dict is the safest; `Counter`/`defaultdict` are fine when you are comfortable with them.

### 5.8 Complexity cheat sheet for hashing

| Structure | Insert | Lookup | Delete | Notes |
|---|---|---|---|---|
| `list` | $O(1)$ end / $O(n)$ middle | $O(n)$ | $O(n)$ | ordered, indexable |
| `set` | $O(1)$ avg | $O(1)$ avg | $O(1)$ avg | unique, unordered |
| `dict` | $O(1)$ avg | $O(1)$ avg | $O(1)$ avg | key → value |

Building a set from $n$ items is $O(n)$. A lookup inside a loop over $n$ items is $O(n)$ total with a set, but $O(n^2)$ if you test `x in some_list` instead. **Converting a list to a set (or dict) to make repeated lookups cheap is the single most common optimisation in these problems.**

---

## 6. Hashing problems

### 6.1 Two Sum

**Problem.** Return the indices of the two numbers in `nums` that add up to `target`. Exactly one solution exists; you may not use the same element twice.

**Brute force:** try every pair, $O(n^2)$.

**Idea (hash map).** For the current number `x`, the partner we need is `target - x`. If that partner appeared **earlier**, we are done; otherwise remember `x` and its index and move on.

```text
nums = [5, 1, 8, 3, 6, 4], target = 12
i=0 x=5 need 7 -> not seen, store {5:0}
i=1 x=1 need 11 -> store {5:0, 1:1}
i=2 x=8 need 4 -> store ...
i=3 x=3 need 9 -> store ...
i=4 x=6 need 6 -> store (6 itself is not stored yet, so no false match)
i=5 x=4 need 8 -> 8 is in the map at index 2  -> answer [2, 5]
```

```python
def two_sum(nums, target):
    seen = {}                                   # value -> index
    for i, x in enumerate(nums):
        need = target - x
        if need in seen:
            return [seen[need], i]
        seen[x] = i
    return []

print(two_sum([5, 1, 8, 3, 6, 4], 12))          # [2, 5]
print(two_sum([2, 7, 11, 15], 9))               # [0, 1]

for _ in range(300):
    arr = [random.randint(-8, 8) for _ in range(random.randint(2, 9))]
    tgt = random.randint(-10, 10)
    res = two_sum(arr, tgt)
    pairs = [(i, j) for i in range(len(arr)) for j in range(i + 1, len(arr)) if arr[i] + arr[j] == tgt]
    assert (res == []) == (pairs == [])
    if res:
        assert res[0] != res[1] and arr[res[0]] + arr[res[1]] == tgt
print("two sum verified")
```

**Time** $O(n)$, **space** $O(n)$.

### 6.2 Two Sum II (sorted array, 1-based answer)

**Problem.** Same as above but the array is **sorted**, indices are 1-based, and extra space should be $O(1)$.

**Idea (two pointers).** `left` starts at the smallest value, `right` at the largest.
- If `numbers[left] + numbers[right] > target`: since `numbers[left]` is already the smallest remaining element, `numbers[right]` paired with *anything* in `[left..right-1]` would exceed `target`. Thus `right` can be discarded (`right -= 1`).
- If `numbers[left] + numbers[right] < target`: since `numbers[right]` is already the largest remaining element, `numbers[left]` paired with *anything* left in the window is too small. Thus `left` can be discarded (`left += 1`).

```python
def two_sum_sorted(numbers, target):
    left, right = 0, len(numbers) - 1
    while left < right:
        s = numbers[left] + numbers[right]
        if s == target:
            return [left + 1, right + 1]     # 1-indexed as required
        if s > target:
            right -= 1                       # pair sum too large -> drop largest candidate
        else:
            left += 1                        # pair sum too small -> drop smallest candidate
    return []

print(two_sum_sorted([2, 3, 8, 11, 20, 35, 52], 23))    # [2, 5]  (3 + 20)
for _ in range(300):
    arr = sorted(random.randint(-8, 8) for _ in range(random.randint(2, 9)))
    tgt = random.randint(-10, 10)
    res = two_sum_sorted(arr, tgt)
    exists = any(arr[i] + arr[j] == tgt for i in range(len(arr)) for j in range(i + 1, len(arr)))
    assert bool(res) == exists
    if res:
        assert arr[res[0] - 1] + arr[res[1] - 1] == tgt
print("two sum II verified")
```

**Time** $O(n)$, **space** $O(1)$. The hash-map version also works on sorted input but costs extra memory.

### 6.3 Intersection of two arrays

**Problem.** Return the **unique** elements that appear in both arrays, any order.

```python
def intersection(nums1, nums2):
    return list(set(nums1) & set(nums2))

print(sorted(intersection([1, 2, 2, 1], [2, 2])))               # [2]
print(sorted(intersection([4, 9, 5], [9, 4, 9, 8, 4])))         # [4, 9]
```

$O(n + m)$ average. Remember the final `list(...)` if the judge expects a list.

### 6.4 First unique character in a string

**Problem.** Return the index of the first character that appears exactly once, or $-1$.

**Idea (two passes).** Pass 1: count every character. Pass 2: return the first index whose count is 1.

```python
from collections import Counter

def first_unique_char(s):
    count = Counter(s)
    for i, ch in enumerate(s):
        if count[ch] == 1:
            return i
    return -1

print(first_unique_char("leetcode"), first_unique_char("loveleetcode"), first_unique_char("aabb"))
# 0 2 -1

for _ in range(300):
    s = "".join(random.choice("abc") for _ in range(random.randint(0, 8)))
    brute = next((i for i, c in enumerate(s) if s.count(c) == 1), -1)
    assert first_unique_char(s) == brute
print("first unique verified")
```

> **A tempting shortcut that fails.** Scanning right-to-left with a "seen" set and recording the last unseen index looks like it works, but it breaks on inputs where every character repeats (it cannot tell "never unique" apart from "unique") and on characters that repeat *later* in the string. The frequency count is the reliable approach. When a quick idea passes the samples, always test the corner cases (all repeated, empty string, single character).

### 6.5 Valid anagram

**Problem.** Two strings are **anagrams** if they contain exactly the same characters with the same frequencies (only the order differs: `anagram` / `nagaram`).

**Three methods:**

```python
def is_anagram_sort(s, t):                 # O(n log n)
    return sorted(s) == sorted(t)

def is_anagram_counter(s, t):              # O(n)
    return Counter(s) == Counter(t)

def is_anagram_one_dict(s, t):             # O(n), one dictionary
    if len(s) != len(t):
        return False
    freq = {}
    for ch in s:
        freq[ch] = freq.get(ch, 0) + 1     # increment for the first string
    for ch in t:
        if freq.get(ch, 0) == 0:           # a character that is absent or used up
            return False
        freq[ch] -= 1                      # decrement for the second string
    return True

print(is_anagram_sort("anagram", "nagaram"), is_anagram_counter("rat", "car"), is_anagram_one_dict("listen", "silent"))
# True False True

for _ in range(300):
    a = "".join(random.choice("abc") for _ in range(random.randint(0, 6)))
    b = "".join(random.choice("abc") for _ in range(random.randint(0, 6)))
    assert is_anagram_sort(a, b) == is_anagram_counter(a, b) == is_anagram_one_dict(a, b)
print("anagram verified")
```

The length check first is a free early exit: different lengths can never be anagrams.

### 6.6 Group anagrams

**Problem.** Group the strings that are anagrams of each other.

**Idea.** Anagrams become **identical when sorted**. Use the sorted string as a dictionary key (a "signature") and collect the words under it.

```text
"eat" -> "aet"    "tea" -> "aet"    "ate" -> "aet"    => group "aet": [eat, tea, ate]
"tan" -> "ant"    "nat" -> "ant"                       => group "ant": [tan, nat]
"bat" -> "abt"                                          => group "abt": [bat]
```

```python
from collections import defaultdict

def group_anagrams(words):
    groups = defaultdict(list)
    for w in words:
        key = "".join(sorted(w))        # NOTE: sorted(w) is a list; turn it back into a string (hashable)
        groups[key].append(w)
    return list(groups.values())

res = group_anagrams(["eat", "tea", "tan", "ate", "nat", "bat"])
print(res)      # [['eat', 'tea', 'ate'], ['tan', 'nat'], ['bat']]

def normalise(groups):
    return sorted(sorted(g) for g in groups)
assert normalise(res) == normalise([["bat"], ["nat", "tan"], ["ate", "eat", "tea"]])
```

**Time** $O(N \cdot L \log L)$ for $N$ words of length $\le L$. A faster key is a tuple of 26 letter counts, giving $O(N \cdot L)$.

### 6.7 Fixed-size sliding window: good substrings of length 3

**Problem.** Count substrings of length 3 whose three characters are all **different**.

**Idea.** A **fixed window** of size $k$ slides one step at a time. Check each window directly.

```python
def count_good_substrings(s):
    count = 0
    for i in range(len(s) - 2):                       # last window starts at n - 3
        a, b, c = s[i], s[i + 1], s[i + 2]
        if a != b and b != c and a != c:
            count += 1
    return count

print(count_good_substrings("xyzzaz"), count_good_substrings("aababcabc"))   # 1 4

def good_general(s, k=3):                             # any window size, using a set
    return sum(1 for i in range(len(s) - k + 1) if len(set(s[i:i + k])) == k)
for _ in range(200):
    s = "".join(random.choice("abcd") for _ in range(random.randint(0, 10)))
    assert count_good_substrings(s) == good_general(s)
print("good substrings verified")
```

### 6.8 Variable sliding window: longest substring without repeating characters

**Problem.** Find the length of the longest substring in which no character repeats.

**Idea.** Maintain a window `s[left:right+1]` that always has **unique** characters, stored in a set. Extend `right` one step at a time. If the new character is already in the window, shrink from the left (removing characters from the set) until the duplicate is gone. Record the largest window size.

```text
s = "abcbacbb"          window = characters s[left..right], kept unique
right=0,1,2  add a,b,c                    window "abc"   size 3
right=3 'b' is in the window -> drop s[left] until 'b' is gone:
        remove 'a' (left=1), remove 'b' (left=2); add 'b'     window "cb"    size 2
right=4 'a' not in window -> add          window "cba"   size 3
right=5 'c' in window -> remove 'c' (left=3); add 'c'          window "bac"   size 3
right=6 'b' in window -> remove 'b' (left=4); add 'b'          window "acb"   size 3
right=7 'b' in window -> remove 'a','c','b' (left=7); add 'b'  window "b"     size 1
best = 3
```

```python
def length_of_longest_substring(s):
    window = set()
    left = best = 0
    for right, ch in enumerate(s):
        while ch in window:               # shrink until the duplicate is gone
            window.remove(s[left])
            left += 1
        window.add(ch)
        best = max(best, right - left + 1)
    return best

print(length_of_longest_substring("abcbacbb"))     # 3
print(length_of_longest_substring("bbbbb"), length_of_longest_substring("pwwkew"))   # 1 3

def longest_dict(s):                               # jump `left` directly using last-seen indices
    last, left, best = {}, 0, 0
    for right, ch in enumerate(s):
        # Guard `last[ch] >= left`: ignores stale duplicates that sit BEFORE the
        # current window start (e.g., on "abba" at right=3, last['a']=0 < left=2;
        # without `>= left`, left would jump backwards to 1 and falsely include duplicate 'b'!).
        if ch in last and last[ch] >= left:
            left = last[ch] + 1
        last[ch] = right
        best = max(best, right - left + 1)
    return best

for _ in range(500):
    s = "".join(random.choice("abcd") for _ in range(random.randint(0, 12)))
    brute = max([len(set(s[i:j])) == j - i and j - i for i in range(len(s) + 1) for j in range(i, len(s) + 1)] + [0])
    assert length_of_longest_substring(s) == longest_dict(s) == brute
print("longest substring verified")
```

**Time** $O(n)$: each character enters and leaves the window at most once. **Space** $O(\min(n, \text{alphabet}))$.

**The two sliding-window templates:**

```text
Fixed window (size k):     for each end index, add the new item, drop the item that left, update the answer
Variable window:           expand right; while the window is invalid: shrink left; update the answer
```

---

## 7. Linked lists

### 7.1 Why another sequence structure?

An array keeps its elements side by side in memory. That makes reading by index instant, but inserting or deleting in the middle forces a shift of everything after it, and growing needs a copy.

Think of a **train**. The coaches are separate objects, each hooked to the next. You can unhook a coach in the middle, attach new ones, swap the engine, all without moving the other coaches. A **linked list** is exactly that: a chain of separate **nodes**, each holding a value and a **reference (pointer)** to the next node. Nodes live anywhere in memory; the pointers create the order.

```text
head
 │
 ▼
┌───────┬───┐   ┌───────┬───┐   ┌───────┬───┐
│ val 5 │ ●─┼──►│ val 3 │ ●─┼──►│ val 7 │ ●─┼──► None
└───────┴───┘   └───────┴───┘   └───────┴───┘
 data   next      data   next      data   next
```

- The list is identified by its **`head`** (the first node). **Never lose the head**, or you lose the whole list.
- The last node's `next` is `None`: that marks the end.
- There is **no index**. To reach the 5th node you must walk 4 links from the head.

| | Array / `list` | Linked list |
|---|---|---|
| Access by index `a[i]` | $O(1)$ | $O(n)$ (walk from head) |
| Search by value | $O(n)$ | $O(n)$ |
| Insert / delete at the **front** | $O(n)$ | $O(1)$ |
| Insert / delete **after a node you already hold** | $O(n)$ | $O(1)$ |
| Insert / delete at an arbitrary *position* | $O(n)$ | $O(n)$ to find the spot, then $O(1)$ to relink |
| Memory | compact | extra pointer per node |

> Python has no built-in singly linked list, and interviews want you to build the nodes yourself, so we write the `ListNode` class.

### 7.2 The node class and building a list

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val          # the data
        self.next = next        # reference to the next node (None = end)

# Building by hand: create nodes, then connect them.
head = ListNode(5)
b = ListNode(3)
c = ListNode(7)
head.next = b           # 5 -> 3
b.next = c              # 5 -> 3 -> 7
print(head.val, head.next.val, head.next.next.val)    # 5 3 7
```

Every list is represented by its head. Two helper functions will be used throughout the rest of this guide:

```python
def build_list(values):
    """Python list -> linked list, returns the head."""
    dummy = ListNode()
    tail = dummy
    for v in values:
        tail.next = ListNode(v)
        tail = tail.next
    return dummy.next

def to_list(head):
    """Linked list -> Python list (for printing and testing)."""
    out = []
    while head:
        out.append(head.val)
        head = head.next
    return out

def display(head):
    parts = [str(v) for v in to_list(head)]
    print(" -> ".join(parts + ["None"]))

display(build_list([5, 3, 7]))      # 5 -> 3 -> 7 -> None
```

The trick `dummy = ListNode()` ("sentinel" or "dummy head") gives the result list a permanent non-`None` node before index 0, so we never need `if tail is None:` or a special case for inserting the first element. Returning `dummy.next` strips off the dummy node.

### 7.3 Traversal: the most important pattern

Use a **separate pointer `cur`** to walk; never move `head` itself.

```python
def length(head):
    n, cur = 0, head
    while cur:                  # stop when cur becomes None
        n += 1
        cur = cur.next          # NOT cur += 1 : nodes are not numbers, follow the pointer
    return n

def search(head, target):
    cur = head
    while cur:
        if cur.val == target:
            return True
        cur = cur.next
    return False

h = build_list([1, 3, 4, 7])
print(length(h), search(h, 4), search(h, 9))      # 4 True False
```

All traversals are $O(n)$ time and $O(1)$ extra space.

### 7.4 Insertion

**At the head** ($O(1)$): make the new node point at the old head, then it *becomes* the head.

```text
before:        head ─► 5 ─► 3 ─► 7
new node 4:   4.next = head
after:   head ─► 4 ─► 5 ─► 3 ─► 7
```

**At the tail** ($O(n)$ without a tail pointer): walk to the last node (`cur.next is None`), then attach.

**At index `k`** ($O(k)$): walk to the node **just before** position `k` (that is `k-1` steps), then relink **in this order**:

```text
cur = node at index k-1          (before)   cur ─► A ─► B
new.next = cur.next      (1)     the new node first points to what cur pointed to   new ─► B
cur.next = new           (2)     now cur points to new                               cur ─► new ─► B
```

If you did step (2) first, you would lose the reference to the rest of the list.

```python
def insert_at_head(head, val):
    return ListNode(val, head)                 # new head

def insert_at_tail(head, val):
    node = ListNode(val)
    if head is None:
        return node
    cur = head
    while cur.next:
        cur = cur.next
    cur.next = node
    return head

def insert_at_index(head, k, val):
    if k == 0:
        return insert_at_head(head, val)
    cur = head
    for _ in range(k - 1):                     # stop on the node BEFORE index k
        if cur is None:
            raise IndexError("index out of range")
        cur = cur.next
    if cur is None:
        raise IndexError("index out of range")
    cur.next = ListNode(val, cur.next)         # (1) new.next = cur.next   (2) cur.next = new
    return head

h = build_list([5, 3, 7])
h = insert_at_head(h, 4);       display(h)     # 4 -> 5 -> 3 -> 7 -> None
h = insert_at_tail(h, 1);       display(h)     # 4 -> 5 -> 3 -> 7 -> 1 -> None
h = insert_at_index(h, 2, 6);   display(h)     # 4 -> 5 -> 6 -> 3 -> 7 -> 1 -> None
```

### 7.5 Deletion

Deleting a node means making the **previous node skip over it**. No data moves; only a link changes.

```text
delete index k:    cur = node at k-1
cur.next = cur.next.next          cur ─► A ─► B ─► C   becomes   cur ─► A ─► C   (B unlinked)
```

- **Delete the head:** `head = head.next`.
- **Delete the last node:** walk to the *second-last* node (`cur.next.next is None`) and set `cur.next = None`.
- **Delete index k:** walk $k-1$ steps, then `cur.next = cur.next.next`.

```python
def delete_head(head):
    return head.next if head else None

def delete_tail(head):
    if head is None or head.next is None:
        return None
    cur = head
    while cur.next.next:                       # stop at the second-last node
        cur = cur.next
    cur.next = None
    return head

def delete_at_index(head, k):
    if k == 0:
        return delete_head(head)
    cur = head
    for _ in range(k - 1):
        cur = cur.next
    cur.next = cur.next.next                   # skip the node at index k
    return head

h = build_list([4, 5, 6, 3, 7, 1])
h = delete_head(h);        display(h)          # 5 -> 6 -> 3 -> 7 -> 1 -> None
h = delete_tail(h);        display(h)          # 5 -> 6 -> 3 -> 7 -> None
h = delete_at_index(h, 2); display(h)          # 5 -> 6 -> 7 -> None
```

(The removed node is simply no longer reachable; Python's garbage collector reclaims it.)

### 7.6 Keeping a tail pointer

If the list object stores **both** `head` and `tail`, adding at the end becomes $O(1)$ too:

```python
class SinglyLinkedList:
    def __init__(self):
        self.head = self.tail = None
        self.size = 0

    def push_front(self, val):                 # O(1)
        node = ListNode(val, self.head)
        self.head = node
        if self.tail is None:
            self.tail = node
        self.size += 1

    def push_back(self, val):                  # O(1) thanks to the tail pointer
        node = ListNode(val)
        if self.tail is None:
            self.head = self.tail = node
        else:
            self.tail.next = node
            self.tail = node
        self.size += 1

    def pop_front(self):                       # O(1)
        if self.head is None:
            raise IndexError("pop from empty list")
        val = self.head.val
        self.head = self.head.next
        if self.head is None:
            self.tail = None
        self.size -= 1
        return val

    def __iter__(self):
        cur = self.head
        while cur:
            yield cur.val
            cur = cur.next

    def __len__(self):
        return self.size

sl = SinglyLinkedList()
for x in [1, 2, 3]:
    sl.push_back(x)
sl.push_front(0)
print(list(sl), len(sl), sl.pop_front(), list(sl))     # [0, 1, 2, 3] 4 0 [1, 2, 3]
```

Removing the **last** node is still $O(n)$ in a singly linked list, because you need the node *before* the tail and there is no backward link. That is the motivation for the doubly linked list.

### 7.7 Doubly linked list

Each node also stores a pointer to the **previous** node. You can walk both ways, and, if you hold a reference to a node, you can unlink it in $O(1)$ without searching for its predecessor.

```text
None ◄─ prev │ 1 │ next ─► ◄─ prev │ 2 │ next ─► ◄─ prev │ 3 │ next ─► None
         ▲                                                  ▲
        head                                               tail
```

```python
class DNode:
    def __init__(self, val, prev=None, next=None):
        self.val, self.prev, self.next = val, prev, next

class DoublyLinkedList:
    def __init__(self):
        self.head = self.tail = None

    def add_first(self, val):                  # O(1)
        node = DNode(val, None, self.head)
        if self.head:
            self.head.prev = node
        else:
            self.tail = node
        self.head = node
        return node

    def add_last(self, val):                   # O(1)
        node = DNode(val, self.tail, None)
        if self.tail:
            self.tail.next = node
        else:
            self.head = node
        self.tail = node
        return node

    def remove(self, node):                    # O(1): needs only the node itself
        if node.prev:
            node.prev.next = node.next
        else:
            self.head = node.next
        if node.next:
            node.next.prev = node.prev
        else:
            self.tail = node.prev
        return node.val

    def forward(self):
        out, cur = [], self.head
        while cur:
            out.append(cur.val); cur = cur.next
        return out

    def backward(self):
        out, cur = [], self.tail
        while cur:
            out.append(cur.val); cur = cur.prev
        return out

d = DoublyLinkedList()
n1, n2, n3 = d.add_last(1), d.add_last(2), d.add_last(3)
d.add_first(0)
print(d.forward(), d.backward())     # [0, 1, 2, 3] [3, 2, 1, 0]
d.remove(n2)                         # unlink the middle node in O(1)
print(d.forward(), d.backward())     # [0, 1, 3] [3, 1, 0]
d.remove(d.tail)
print(d.forward())                   # [0, 1]
```

Doubly linked lists are used for LRU caches, browser history, and as the engine behind `collections.deque`-style structures.

### 7.8 Circular linked list

The last node points **back to the first** (or to some earlier node) instead of `None`. The loop `while cur:` would never end, so traverse with a "stop when you return to the start" test:

```python
def make_circular(values):
    head = build_list(values)
    cur = head
    while cur.next:
        cur = cur.next
    cur.next = head                 # close the circle
    return head

def traverse_circular(head):
    out, cur = [], head
    while True:
        out.append(cur.val)
        cur = cur.next
        if cur is head:             # back at the start: one full lap done
            break
    return out

print(traverse_circular(make_circular([5, 3, 7])))     # [5, 3, 7]
```

Round-robin scheduling and "keep cycling through players" use circular lists. A *loop in a normal singly linked list* is a bug or a puzzle (see §8.11).

### 7.9 Comparison of the three types

| Type | Node holds | Strength | Cost of removing the last node |
|---|---|---|---|
| Singly | `val`, `next` | simplest, lightest | $O(n)$ (need the second-last) |
| Doubly | `val`, `prev`, `next` | walk both ways, $O(1)$ unlink | $O(1)$ with a tail pointer |
| Circular | `val`, `next` (last → first) | endless cycling | $O(n)$ |

---

## 8. Linked list problems

Almost all linked-list problems are **link-surgery** problems: you do not change the data, you rewire `next` pointers. Draw boxes and arrows first; the code then follows.

Reminders that prevent most bugs:
- Walk with `cur`, keep `head` safe.
- When rewiring, **save what you are about to overwrite** (`nxt = cur.next`).
- Use a **dummy head** to avoid special cases for the first node.
- Guard against `None` (`while cur and cur.next:`).

### 8.1 The fast and slow pointer technique

Two runners on a straight road: A runs at speed $x$, B at $2x$. When B reaches the end, A is exactly **halfway**.

On a **circular** track the faster runner laps the slower one, so they **must meet**. If the track is a straight road, the fast one just reaches the end.

```text
slow moves 1 step, fast moves 2 steps
- fast reaches the end  -> slow is at the MIDDLE
- fast never reaches the end (the two meet) -> the list contains a CYCLE
```

This one idea solves "middle of the list" and "detect a cycle" and more.

### 8.2 Middle of the linked list

**Problem.** Return the middle node; if there are two middle nodes return the second.

**Method 1: two passes.** Count the length $L$, then walk $\lfloor L/2 \rfloor$ steps from the head.

**Method 2: fast and slow, one pass.** Both start at `head`. Move `slow` one step and `fast` two steps while `fast` and `fast.next` exist.

```text
1 → 2 → 3 → 4 → 5                  1 → 2 → 3 → 4 → 5 → 6
s,f=1                              s,f=1
s=2, f=3                           s=2, f=3
s=3, f=5 (f.next is None, stop)    s=3, f=5
middle = 3                         s=4, f=None  (stop)   middle = 4 (second middle)
```

```python
def middle_two_pass(head):
    n, cur = 0, head
    while cur:
        n += 1
        cur = cur.next
    cur = head
    for _ in range(n // 2):
        cur = cur.next
    return cur

def middle_fast_slow(head):
    slow = fast = head
    while fast and fast.next:         # check fast first, then fast.next, to avoid None.next
        slow = slow.next
        fast = fast.next.next
    return slow

for vals in ([1, 2, 3, 4, 5], [1, 2, 3, 4, 5, 6], [7]):
    h = build_list(vals)
    assert middle_two_pass(h) is middle_fast_slow(h)
    print(vals, "->", middle_fast_slow(h).val)       # 3, 4, 7
```

Both are $O(n)$ time; fast/slow walks the list once and uses $O(1)$ space.

### 8.3 Delete a node when you only have that node

**Problem.** You are given a node (not the tail) from a singly linked list, **not** the head. Delete it.

**Idea.** You cannot reach the previous node, so make this node *become* its successor: copy the next node's value into it, then unlink the next node.

```text
delete the node holding 1 in  5 → 6 → 1 → 9
copy 9 into the node:   5 → 6 → 9 → 9
skip the second 9:      5 → 6 → 9
```

```python
def delete_node(node):
    node.val = node.next.val
    node.next = node.next.next

h = build_list([5, 6, 1, 9])
target = h.next.next                  # the node holding 1
delete_node(target)
print(to_list(h))                     # [5, 6, 9]
```

$O(1)$. It only works because the node is guaranteed not to be the last one.

### 8.4 Remove the n-th node from the end

**Problem.** Remove the $n$-th node counted from the **end** (1 = last) and return the head.

**Method 1: two passes.** Length $L$; the node to remove has index $L - n$ from the front; delete it with the normal `index k` deletion (careful when $L - n = 0$, i.e. removing the head).

**Method 2: two pointers, one pass.** Keep a gap of exactly $n$ nodes between `fast` and `slow`. When `fast` reaches the end, `slow` sits right before the node to delete. A **dummy** head makes "delete the head" work with no special case.

```text
n = 3     1 → 2 → 3 → 4 → 5 → 6 → 7
step 1: move fast n steps ahead:   slow=dummy        fast=3
step 2: move both until fast is the last node (fast.next is None):
        slow=4 (the node before 5), fast=7
step 3: slow.next = slow.next.next   → removes 5, the 3rd from the end
```

```python
def remove_nth_from_end_two_pass(head, n):
    L, cur = 0, head
    while cur:
        L += 1
        cur = cur.next
    return delete_at_index(head, L - n)            # reuse §7.5

def remove_nth_from_end(head, n):
    dummy = ListNode(0, head)
    slow = fast = dummy
    for _ in range(n):                             # create a gap of n nodes
        fast = fast.next
    while fast.next:                               # move until fast is the last node
        slow = slow.next
        fast = fast.next
    slow.next = slow.next.next                     # slow is just before the target
    return dummy.next

h = build_list([1, 2, 3, 4, 5, 6, 7])
display(remove_nth_from_end(h, 3))                 # 1 -> 2 -> 3 -> 4 -> 6 -> 7 -> None
display(remove_nth_from_end(build_list([1, 2]), 2))  # 2 -> None   (removing the head works)

for _ in range(200):
    arr = [random.randint(0, 9) for _ in range(random.randint(1, 8))]
    n = random.randint(1, len(arr))
    exp = arr[:len(arr) - n] + arr[len(arr) - n + 1:]
    assert to_list(remove_nth_from_end(build_list(arr), n)) == exp
    assert to_list(remove_nth_from_end_two_pass(build_list(arr), n)) == exp
print("remove nth verified")
```

### 8.5 Remove duplicates from a sorted list

**Problem I.** Keep one copy of each value.

**Idea.** Equal values are adjacent. At `cur`, while `cur.next` has the same value, unlink it; otherwise advance.

```python
def delete_duplicates(head):
    cur = head
    while cur and cur.next:
        if cur.val == cur.next.val:
            cur.next = cur.next.next          # unlink the duplicate, stay on cur
        else:
            cur = cur.next
    return head

display(delete_duplicates(build_list([2, 2, 5, 5, 5, 7, 8, 8])))      # 2 -> 5 -> 7 -> 8 -> None
```

**Problem II (assignment in the lecture).** Remove **every** value that occurs more than once (keep only values that appear once). The head itself may disappear, so use a dummy.

```python
def delete_all_duplicates(head):
    dummy = ListNode(0, head)
    prev = dummy                              # last node known to be kept
    cur = head
    while cur:
        if cur.next and cur.val == cur.next.val:
            dup = cur.val
            while cur and cur.val == dup:     # skip the whole run of equal values
                cur = cur.next
            prev.next = cur                   # prev jumps over the run
        else:
            prev = cur
            cur = cur.next
    return dummy.next

display(delete_all_duplicates(build_list([1, 2, 3, 3, 4, 4, 5])))     # 1 -> 2 -> 5 -> None
for _ in range(200):
    arr = sorted(random.randint(0, 5) for _ in range(random.randint(0, 9)))
    assert to_list(delete_duplicates(build_list(arr))) == sorted(set(arr))
    assert to_list(delete_all_duplicates(build_list(arr))) == [x for x in arr if arr.count(x) == 1]
print("duplicates verified")
```

### 8.6 Reverse a linked list

**Problem.** Reverse the list and return the new head. This is the most important linked-list technique (palindrome check, reverse in groups, ...).

**Idea.** Do not touch values; **flip every arrow**. Walk with three pointers:

```text
prev = None, cur = head
repeat while cur:
    nxt = cur.next      1) remember the rest of the list
    cur.next = prev     2) flip the arrow to point backwards
    prev = cur          3) move prev forward
    cur = nxt           4) move cur forward
when cur is None, prev is the new head
```

```text
1 → 2 → 3 → None
step 1:  None ← 1     2 → 3        prev=1, cur=2
step 2:  None ← 1 ← 2     3        prev=2, cur=3
step 3:  None ← 1 ← 2 ← 3          prev=3, cur=None  → head = 3
```

```text
reverse_list_recursive on 1 → 2 → 3 → None:
  after recursive call on (2 → 3):   1 → 2 ◄─ 3   (new_head = 3; 2 still points to None)
                                     │   ▲
  1.next.next = 1   makes 2 → 1:     └─►─┘         (temporarily a 2-cycle 1 ↔ 2!)
  1.next = None     breaks 1 → 2:    None ◄─ 1 ◄─ 2 ◄─ 3
```

```python
def reverse_list(head):
    prev, cur = None, head
    while cur:
        nxt = cur.next                             # 1. save next node BEFORE overwriting cur.next
        cur.next = prev                            # 2. reverse the pointer
        prev = cur                                 # 3. advance prev
        cur = nxt                                  # 4. advance cur
    return prev

def reverse_list_recursive(head):
    if head is None or head.next is None:
        return head
    new_head = reverse_list_recursive(head.next)   # reverse everything after head
    head.next.next = head                          # make next node point back to head
    head.next = None                               # break forward link so no 2-cycle forms
    return new_head

display(reverse_list(build_list([1, 2, 3, 4, 5])))              # 5 -> 4 -> 3 -> 2 -> 1 -> None
display(reverse_list_recursive(build_list([1, 2, 3, 4, 5])))    # 5 -> 4 -> 3 -> 2 -> 1 -> None
for arr in ([], [1], [1, 2], list(range(10))):
    assert to_list(reverse_list(build_list(arr))) == arr[::-1]
    assert to_list(reverse_list_recursive(build_list(arr))) == arr[::-1]
```

Iterative: $O(n)$ time, $O(1)$ space. Recursive: $O(n)$ time, $O(n)$ call stack.

### 8.7 Palindrome linked list

**Problem.** Is the list a palindrome?

**Idea (all pieces already built).** (1) find the middle with fast/slow, (2) reverse the second half, (3) compare the two halves node by node. $O(n)$ time, $O(1)$ space.

```python
def is_palindrome_list(head):
    if head is None or head.next is None:
        return True
    slow = fast = head
    while fast and fast.next:
        slow, fast = slow.next, fast.next.next
    second = reverse_list(slow)               # reversed second half
    first = head
    while second:                             # the second half is never longer than the first
        if first.val != second.val:
            return False
        first, second = first.next, second.next
    return True

print(is_palindrome_list(build_list([1, 2, 3, 2, 1])), is_palindrome_list(build_list([1, 2, 2, 3])))   # True False
for _ in range(300):
    arr = [random.randint(0, 2) for _ in range(random.randint(0, 7))]
    assert is_palindrome_list(build_list(arr)) == (arr == arr[::-1])
print("list palindrome verified")
```

(This version leaves the second half reversed; restore it with another `reverse_list` if the original list must be preserved.)

### 8.8 Rotate the list to the right by k

**Problem.** Move the last `k` nodes to the front: `1→2→3→4→5`, `k=2` → `4→5→1→2→3`.

**Idea.**
1. Find the length $L$ and the tail. Replace $k$ by $k \bmod L$ (rotating by $L$ changes nothing). If $0$, return.
2. Connect `tail.next = head` (a circle).
3. The new tail is the node at index $L - k - 1$ (walk $L-k-1$ steps from head); the new head is `new_tail.next`.
4. Cut the circle: `new_tail.next = None`.

```text
1 → 2 → 3 → 4 → 5, k=2, L=5
make a circle:  5 → 1
new tail is index L-k-1 = 2 (node 3), new head = node 4, cut after 3
result: 4 → 5 → 1 → 2 → 3
```

```python
def rotate_right(head, k):
    if head is None or head.next is None:
        return head
    L, tail = 1, head
    while tail.next:
        L += 1
        tail = tail.next
    k %= L
    if k == 0:
        return head
    tail.next = head                      # close the circle
    new_tail = head
    for _ in range(L - k - 1):
        new_tail = new_tail.next
    new_head = new_tail.next
    new_tail.next = None                  # break the circle
    return new_head

display(rotate_right(build_list([1, 2, 3, 4, 5]), 2))      # 4 -> 5 -> 1 -> 2 -> 3 -> None
for _ in range(300):
    arr = [random.randint(0, 9) for _ in range(random.randint(0, 8))]
    k = random.randint(0, 20)
    exp = arr[-(k % len(arr)):] + arr[:-(k % len(arr))] if arr and k % len(arr) else arr
    assert to_list(rotate_right(build_list(arr), k)) == exp
print("rotate verified")
```

### 8.9 Intersection of two linked lists

**Problem.** Two lists may **merge** into a shared tail (same *nodes*, not just equal values). Return the first shared node, or `None`.

```text
A:   1 → 2 ↘
              4 → 5 → 6      (shared tail)
B:       7 ↗
```

**Method 1 (lengths).** Find both lengths, advance the longer list's pointer by the difference, then step both together until they are the same node.

**Method 2 (switch heads, no length needed).** Run `p1` from `headA` and `p2` from `headB`. When a pointer reaches the end, **restart it on the other list's head**. Both pointers then travel exactly $|A| + |B|$ nodes (a different split of the same total), so they arrive at the intersection together; if there is none, both reach `None` at the same time.

```python
def get_intersection(headA, headB):
    p1, p2 = headA, headB
    while p1 is not p2:
        p1 = p1.next if p1 else headB
        p2 = p2.next if p2 else headA
    return p1                      # the shared node, or None

def make_intersecting(a_vals, b_vals, common_vals):
    common = build_list(common_vals)
    def build_onto(vals):
        head = tail = None
        for v in vals:
            node = ListNode(v)
            if tail is None:
                head = tail = node
            else:
                tail.next = node; tail = node
        if tail is None:
            return common
        tail.next = common
        return head
    return build_onto(a_vals), build_onto(b_vals), common

A, B, common = make_intersecting([1, 2], [7], [4, 5, 6])
print(get_intersection(A, B).val, get_intersection(A, B) is common)       # 4 True
A, B, common = make_intersecting([1, 2], [7, 8, 9], [])
print(get_intersection(A, B))                                             # None
for _ in range(200):
    a = [random.randint(0, 9) for _ in range(random.randint(0, 5))]
    b = [random.randint(0, 9) for _ in range(random.randint(0, 5))]
    c = [random.randint(0, 9) for _ in range(random.randint(0, 5))]
    A, B, common = make_intersecting(a, b, c)
    expected = common if c else None
    assert get_intersection(A, B) is expected
print("intersection verified")
```

$O(n + m)$ time, $O(1)$ space.

### 8.10 Add two numbers (digits stored in reverse order)

**Problem.** Two non-negative numbers are stored as lists of digits **least significant digit first**: `2→4→3` is 342. Return their sum in the same format.

**Idea.** Exactly school addition from the right: add the two current digits plus the **carry**, write `sum % 10`, carry `sum // 10`. Continue while either list has digits **or** a carry remains. A **dummy head** collects the result.

```python
def add_two_numbers(l1, l2):
    dummy = tail = ListNode(0)
    carry = 0
    while l1 or l2 or carry:
        total = carry
        if l1:
            total += l1.val
            l1 = l1.next
        if l2:
            total += l2.val
            l2 = l2.next
        carry, digit = divmod(total, 10)
        tail.next = ListNode(digit)
        tail = tail.next
    return dummy.next

display(add_two_numbers(build_list([2, 4, 3]), build_list([5, 6, 4])))        # 7 -> 0 -> 8 -> None   (342 + 465 = 807)
display(add_two_numbers(build_list([9, 9, 9]), build_list([1])))               # 0 -> 0 -> 0 -> 1 -> None  (999 + 1)

def to_num(head):
    return int("".join(str(d) for d in to_list(head)[::-1]))
for _ in range(300):
    x, y = random.randint(0, 10**5), random.randint(0, 10**5)
    lx = build_list([int(c) for c in str(x)[::-1]])
    ly = build_list([int(c) for c in str(y)[::-1]])
    assert to_num(add_two_numbers(lx, ly)) == x + y
print("add two numbers verified")
```

Carry is always $0$ or $1$ (the largest possible total is $9+9+1 = 19$). $O(\max(n, m))$ time.

### 8.11 Cycle in a linked list (Floyd's tortoise and hare)

**Problem A.** Does the list contain a cycle?

**Idea.** Fast (2 steps) and slow (1 step). With no cycle, `fast` hits `None`. With a cycle both end up circling, and the gap between them shrinks by 1 each step, so they **meet**.

```python
def build_with_cycle(values, pos):
    """pos = index the last node points back to, or -1 for no cycle. Returns (head, node_at_pos)."""
    head = build_list(values)
    if pos == -1 or head is None:
        return head, None
    nodes, cur = [], head
    while cur:
        nodes.append(cur)
        cur = cur.next
    nodes[-1].next = nodes[pos]
    return head, nodes[pos]

def has_cycle(head):
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow is fast:
            return True
    return False

h, _ = build_with_cycle([1, 2, 3, 4, 5, 6], 2)
print(has_cycle(h), has_cycle(build_list([1, 2, 3])))     # True False
```

**Problem B.** Return the **node where the cycle begins** (or `None`).

*Standard trick.* After they meet inside the cycle, put `ptr` at the head and move `ptr` and `slow` **one step at a time** together; they meet exactly at the cycle's entry.

*Why it works.* Let $a$ = steps from head to the cycle entry, $b$ = steps from the entry to the meeting point, $c$ = cycle length. When they meet, slow walked $a + b$ and fast walked $a + b + mc$ for some integer $m \ge 1$ (fast did extra laps). Fast walks twice as far: $2(a+b) = a+b+mc$, so $a + b = mc$, i.e. $a = mc - b = (m-1)c + (c - b)$. Walking $a$ steps from the meeting point goes $c-b$ steps to the entry (plus whole laps), so a pointer from the head and a pointer from the meeting point reach the entry **at the same time**.

```text
head ──a──► [entry] ──b──► [meeting point]
              ▲                  │
              └────── c − b ─────┘      (the rest of the circle)
```

*Concrete numeric check:* take `1 -> 2 -> [3] -> 4 -> 5 -> 6 -> back to [3]` ($a = 2$ steps to entry `3`, cycle length $c = 4$). Steps: `(s=2, f=3) -> (s=3, f=5) -> (s=4, f=3) -> (s=5, f=5)` (meet at `5`, so $b = 2$ past entry `3`, $c - b = 2$). Now walk `ptr` from `head` (`1 -> 2 -> 3`) and `slow` from `5` (`5 -> 6 -> 3`) for $a = 2$ steps: both meet at entry `3`!

```python
def detect_cycle_start(head):
    slow = fast = head
    while fast and fast.next:
        slow, fast = slow.next, fast.next.next
        if slow is fast:
            ptr = head
            while ptr is not slow:
                ptr, slow = ptr.next, slow.next
            return ptr
    return None

h, entry = build_with_cycle([1, 2, 3, 4, 5, 6], 2)
print(detect_cycle_start(h).val)                       # 3
print(detect_cycle_start(build_list([1, 2, 3])))       # None
```

*Alternative from the lecture (uses the cycle length).* Once slow and fast meet, count the cycle length $c$ by walking `slow` around until it returns. Then put one pointer `c` steps ahead of the other, both starting from the head, and advance both together; they meet at the entry.

```python
def cycle_length(head):
    slow = fast = head
    while fast and fast.next:
        slow, fast = slow.next, fast.next.next
        if slow is fast:
            c, cur = 1, slow.next
            while cur is not slow:
                c += 1
                cur = cur.next
            return c
    return 0

def detect_cycle_start_by_length(head):
    c = cycle_length(head)
    if c == 0:
        return None
    ahead = behind = head
    for _ in range(c):
        ahead = ahead.next
    while ahead is not behind:
        ahead, behind = ahead.next, behind.next
    return behind
```

**Problem C.** Remove the cycle: from the entry walk until `node.next` is the entry, then set `node.next = None`.

```python
def remove_cycle(head):
    entry = detect_cycle_start(head)
    if entry is None:
        return head
    cur = entry
    while cur.next is not entry:
        cur = cur.next
    cur.next = None
    return head

for _ in range(400):
    arr = list(range(random.randint(1, 9)))
    pos = random.randint(-1, len(arr) - 1)
    h, entry = build_with_cycle(arr, pos)
    seen, cur, brute = set(), h, None            # brute force: first node visited twice
    while cur:
        if id(cur) in seen:
            brute = cur
            break
        seen.add(id(cur))
        cur = cur.next
    assert has_cycle(h) == (brute is not None)
    assert detect_cycle_start(h) is brute
    assert detect_cycle_start_by_length(h) is brute
    assert cycle_length(h) == (len(arr) - pos if pos != -1 else 0)
    h = remove_cycle(h)
    assert to_list(h) == arr and not has_cycle(h)
print("cycle problems verified")
```

All of these are $O(n)$ time and $O(1)$ space (the hash-set method works too but costs $O(n)$ memory).

### 8.12 Bonus: merge two sorted lists

Not in the lectures, but it is the classic exercise that combines a dummy head and link surgery. Repeatedly attach the smaller front node.

```python
def merge_two_sorted(a, b):
    dummy = tail = ListNode()
    while a and b:
        if a.val <= b.val:
            tail.next, a = a, a.next
        else:
            tail.next, b = b, b.next
        tail = tail.next
    tail.next = a or b                 # append whatever is left
    return dummy.next

display(merge_two_sorted(build_list([1, 2, 4]), build_list([1, 3, 4])))   # 1 -> 1 -> 2 -> 3 -> 4 -> 4 -> None
for _ in range(200):
    x = sorted(random.randint(0, 9) for _ in range(random.randint(0, 6)))
    y = sorted(random.randint(0, 9) for _ in range(random.randint(0, 6)))
    assert to_list(merge_two_sorted(build_list(x), build_list(y))) == sorted(x + y)
print("merge verified")
```

---

## 9. Stacks and queues

Stacks and queues are not new storage layouts; they are **rules about how you add and remove**. Any structure that obeys the rule *is* a stack or a queue. You can implement either on top of an array/list or a linked list.

### 9.1 Stack: Last In, First Out (LIFO)

A **stack** is like a pile of plates or a bottle with one opening: you put things on **top** and take things from the **top**. The most recently added item comes out first.

```text
push 5      push 7      push 8      pop → 8      pop → 7
┌───┐       ┌───┐       ┌───┐       ┌───┐        ┌───┐
│   │       │   │       │ 8 │←top   │   │        │   │
│   │       │ 7 │←top   │ 7 │       │ 7 │←top    │   │
│ 5 │←top   │ 5 │       │ 5 │       │ 5 │        │ 5 │←top
└───┘       └───┘       └───┘       └───┘        └───┘
```

| Operation | Meaning | Time |
|---|---|---|
| `push(x)` | put `x` on top | $O(1)$ (amortized for a list) |
| `pop()` | remove and return the top | $O(1)$ |
| `peek()` / `top()` | look at the top without removing | $O(1)$ |
| `is_empty()` | is there anything in it? | $O(1)$ |
| `size()` | number of items | $O(1)$ |

All five must be $O(1)$; that is the whole point. (A `full` check exists only when you give the stack a fixed capacity.)

**Where stacks appear:** the **call stack** of recursion (each call waits on top of the previous), **undo / redo**, the browser **back** button, matching brackets, evaluating expressions, depth-first search, "next greater" style problems.

*Browser history example.* Visit `leetcode.com`, then `/problems`, then `codeforces.com`. These are pushed in order. Pressing **Back** pops `codeforces.com` (and pushes it onto a second "forward" stack); pressing **Forward** pops it from there again.

### 9.2 Stack with a Python list

A Python list already does everything: `append` is push, `pop()` is pop (both at the **end**, which is the cheap end), `stack[-1]` is peek, and an empty list is falsy.

```python
stack = []
for x in [5, 4, 3]:
    stack.append(x)              # push
print(stack)                     # [5, 4, 3]
print(stack[-1])                 # 3        peek (top)
print(stack.pop(), stack)        # 3 [5, 4] pop
if stack:                        # "not empty" test
    print("still has items", len(stack))   # still has items 2
```

Guard `pop()` and `[-1]` with `if stack:`; they raise `IndexError` on an empty list.

A small class makes the intent explicit and hides the list:

```python
class Stack:
    def __init__(self):
        self._data = []

    def push(self, x):
        self._data.append(x)

    def pop(self):
        if not self._data:
            raise IndexError("pop from empty stack")
        return self._data.pop()

    def peek(self):
        if not self._data:
            raise IndexError("peek from empty stack")
        return self._data[-1]

    def is_empty(self):
        return not self._data

    def size(self):
        return len(self._data)

s = Stack()
for x in [5, 4, 3, 9]:
    s.push(x)
print(s.pop(), s.peek(), s.size(), s.is_empty())     # 9 3 3 False
```

### 9.3 Stack with a linked list

Use the **head** of a linked list as the top: pushing and popping at the head are $O(1)$ (§7). Keep a `size` counter so `size()` is $O(1)$ too (counting by walking would be $O(n)$).

```text
top ─► [9] ─► [3] ─► [4] ─► [5] ─► None
push(x): new.next = top; top = new
pop():   value = top.val; top = top.next
```

```python
class LinkedStack:
    def __init__(self):
        self.top = None
        self._size = 0

    def push(self, x):
        self.top = ListNode(x, self.top)          # new node points at the old top
        self._size += 1

    def pop(self):
        if self.top is None:
            raise IndexError("pop from empty stack")
        val = self.top.val
        self.top = self.top.next
        self._size -= 1
        return val

    def peek(self):
        if self.top is None:
            raise IndexError("peek from empty stack")
        return self.top.val

    def is_empty(self):
        return self.top is None

    def size(self):
        return self._size

ls = LinkedStack()
for x in [5, 4, 3, 9]:
    ls.push(x)
print(ls.pop(), ls.peek(), ls.size(), ls.is_empty())     # 9 3 3 False

ref, mine = [], LinkedStack()                            # cross-check against a list
for _ in range(500):
    if ref and random.random() < 0.45:
        assert mine.pop() == ref.pop()
    else:
        v = random.randint(0, 9); ref.append(v); mine.push(v)
    assert mine.size() == len(ref) and mine.is_empty() == (not ref)
print("stacks verified")
```

The array version is shorter and faster in practice; the linked version never needs to resize. Both are $O(1)$ per operation.

### 9.4 Queue: First In, First Out (FIFO)

A **queue** is a line at a ticket counter: people join at the **rear** (back) and are served from the **front**. The first to arrive is the first to leave.

```text
enqueue(5), enqueue(4), enqueue(3):

  front                       rear
   ▼                           ▼
 ┌────┬────┬────┐
 │ 5  │ 4  │ 3  │  ◄── enqueue adds here
 └────┴────┴────┘
 ◄── dequeue removes from here
```

| Operation | Meaning | Time (required) |
|---|---|---|
| `enqueue(x)` / `push` | add at the rear | $O(1)$ |
| `dequeue()` / `pop` | remove and return the front | $O(1)$ |
| `front()` / `peek` | look at the front | $O(1)$ |
| `is_empty()`, `size()` | | $O(1)$ |

**Real-world use.** Think of an online judge such as LeetCode. When thousands of users press *Submit* at the same moment, the servers can run only so many programs at once. Submissions are placed in a **queue**; the front-end immediately returns a submission ID, workers take submissions from the front when free, and the page keeps polling "is my result ready?" with that ID. Operating-system task scheduling, printer jobs, message brokers and breadth-first search all use queues.

### 9.5 Queue with a Python list: why it is a trap

Enqueue is `append` (end). Dequeue must remove from the **front**, and `list.pop(0)` shifts everything: $O(n)$. That violates the $O(1)$ requirement.

```python
import time
n = 40000
q = list(range(n))
t0 = time.perf_counter()
while q:
    q.pop(0)                       # O(n) each time -> O(n^2) total
slow = time.perf_counter() - t0

from collections import deque
dq = deque(range(n))
t0 = time.perf_counter()
while dq:
    dq.popleft()                   # O(1) each time
fast = time.perf_counter() - t0
print("deque is faster:", fast < slow)     # deque is faster: True
```

**Two fixes.**

1. A **front pointer** (the lecture's idea): leave consumed items in the list and just advance an index. Simple, but the list never shrinks until you reset it.
2. **`collections.deque`**, the standard tool: a **double-ended queue** (internally a doubly linked structure of blocks) with $O(1)$ `append`, `appendleft`, `pop`, `popleft` at **both** ends.

```python
class ArrayQueue:
    """Queue on a list using a front index (lecture style)."""
    def __init__(self):
        self.data = []
        self.front = 0

    def push(self, x):
        self.data.append(x)

    def pop(self):
        if self.front == len(self.data):
            raise IndexError("pop from empty queue")
        x = self.data[self.front]
        self.front += 1
        if self.front == len(self.data):      # everything consumed: reset to reclaim memory
            self.data.clear()
            self.front = 0
        return x

    def peek(self):
        if self.front == len(self.data):
            raise IndexError("peek from empty queue")
        return self.data[self.front]

    def size(self):
        return len(self.data) - self.front

q = ArrayQueue()
for x in [5, 4, 3, 1]:
    q.push(x)
print(q.peek(), q.pop(), q.size())            # 5 5 3

from collections import deque
d = deque()
d.append(5); d.append(6); d.append(7)         # enqueue at the right
print(d.popleft(), d[0], d[-1], len(d))       # 5 6 7 2    dequeue from the left, peek front / rear
```

For everyday work **use `deque`**.

### 9.6 Queue with a linked list

Keep both `front` (head) and `rear` (tail). Enqueue at the rear and dequeue at the front are both $O(1)$.

```text
front ─► [5] ─► [4] ─► [3] ─► None
                        ▲
                       rear
enqueue(x): rear.next = new; rear = new        (if empty: front = rear = new)
dequeue():  val = front.val; front = front.next (if it becomes None: rear = None as well)
```

```python
class LinkedQueue:
    def __init__(self):
        self.front = self.rear = None
        self._size = 0

    def enqueue(self, x):
        node = ListNode(x)
        if self.rear is None:               # empty queue
            self.front = self.rear = node
        else:
            self.rear.next = node
            self.rear = node
        self._size += 1

    def dequeue(self):
        if self.front is None:
            raise IndexError("dequeue from empty queue")
        val = self.front.val
        self.front = self.front.next
        if self.front is None:              # queue became empty
            self.rear = None
        self._size -= 1
        return val

    def peek(self):
        if self.front is None:
            raise IndexError("peek from empty queue")
        return self.front.val

    def size(self):
        return self._size

lq = LinkedQueue()
for x in [5, 4, 3, 1]:
    lq.enqueue(x)
print(lq.peek(), lq.dequeue(), lq.size())      # 5 5 3

ref, mine = deque(), LinkedQueue()
for _ in range(500):
    if ref and random.random() < 0.45:
        assert mine.dequeue() == ref.popleft()
    else:
        v = random.randint(0, 9); ref.append(v); mine.enqueue(v)
    assert mine.size() == len(ref)
print("queues verified")
```

> **Common bug:** forgetting to set `rear = None` when the last element is dequeued. The next enqueue would then attach to a node that is no longer in the queue.

### 9.7 Other kinds of queues

| Type | Rule | Python |
|---|---|---|
| **Simple queue** | FIFO | `collections.deque` |
| **Double-ended queue (deque)** | add / remove at **both** ends in $O(1)$ | `collections.deque` |
| **Circular queue** | fixed-size array where `rear` wraps around to the start, so freed slots are reused | below |
| **Priority queue** | the element with the **highest priority** leaves first, not the oldest | `heapq` (§14) |

**Circular queue.** A fixed array with indices that wrap using `% capacity`. Nothing is shifted, and no space is wasted after dequeues. Notice why we track `count`: without `count`, the wrap-around state `head == rear` happens when the buffer is **empty** *and* when it is **full**! Storing `count` removes the ambiguity cleanly (`rear = (head + count) % cap`).

```text
cap = 4:   dequeue once (head=1), enqueue 9 at (1 + 2) % 4 = 3:
  index:   [  0  ][  1  ][  2  ][  3  ]
  buf  :   [ old ][  2  ][  3  ][  9  ]    head = 1, count = 3
                      ▲             ▲
                    front          rear slot (next enqueue wraps to (1+3)%4 = 0)
```

```python
class CircularQueue:
    def __init__(self, capacity):
        self.buf = [None] * capacity
        self.cap = capacity
        self.head = 0          # index of the front element
        self.count = 0         # distinguishes empty (0) from full (cap)

    def enqueue(self, x):
        if self.count == self.cap:
            return False                              # full
        self.buf[(self.head + self.count) % self.cap] = x
        self.count += 1
        return True

    def dequeue(self):
        if self.count == 0:
            raise IndexError("empty")
        x = self.buf[self.head]
        self.head = (self.head + 1) % self.cap        # wrap around end of array
        self.count -= 1
        return x

cq = CircularQueue(3)
print([cq.enqueue(x) for x in [1, 2, 3, 4]])          # [True, True, True, False]
print(cq.dequeue(), cq.enqueue(9), [cq.dequeue() for _ in range(3)])     # 1 True [2, 3, 9]
```

**Deque in action.** With a deque you can use the same object as a stack (`append` / `pop`) or as a queue (`append` / `popleft`):

```python
from collections import deque
d = deque([2, 3])
d.appendleft(1)                       # [1, 2, 3]
d.append(4)                           # [1, 2, 3, 4]
print(d.pop(), d.popleft(), list(d))  # 4 1 [2, 3]
```

---

## 10. Stack and queue problems

### 10.1 Implement a queue using two stacks

**Problem.** Build a FIFO queue using only stack operations (`push`, `pop`, `peek`, `empty`).

**Idea.** A stack **reverses** order. Pour one stack into another and the order flips *twice*, which restores FIFO.

```text
in_stack  (receives pushes):         [1, 2, 3]  ← 3 on top
out_stack (serves pops), refilled by pouring in_stack into it when empty:
        pour →  out_stack = [3, 2, 1]  ← 1 on top, so pop() returns 1, the oldest
```

- `push(x)`: always push onto `in_stack` ($O(1)$).
- `pop()`/`peek()`: if `out_stack` is empty, pour **everything** from `in_stack` into it; then pop/peek `out_stack`.

Each element is pushed onto `in_stack` once, moved at most once from `in_stack` to `out_stack`, and popped from `out_stack` once ($\le 3$ stack operations total per item), so every operation is **amortized $O(1)$**. Even though one occasional `pop` after $n$ pushes pours all $n$ items in $O(n)$, averaged over those $n$ items the cost per call is constant. (A naive version that re-pours on every push makes `push` $O(n)$ worst and average; the lazy pour above is better.)

```python
class MyQueue:
    def __init__(self):
        self.in_stack, self.out_stack = [], []

    def push(self, x):
        self.in_stack.append(x)

    def _move(self):
        if not self.out_stack:
            while self.in_stack:
                self.out_stack.append(self.in_stack.pop())

    def pop(self):
        self._move()
        return self.out_stack.pop()

    def peek(self):
        self._move()
        return self.out_stack[-1]

    def empty(self):
        return not self.in_stack and not self.out_stack

mq = MyQueue()
mq.push(1); mq.push(2); mq.push(3)
print(mq.pop(), mq.peek(), mq.empty())      # 1 2 False
mq.push(4)
print(mq.pop(), mq.pop(), mq.pop(), mq.empty())     # 2 3 4 True

ref, mine = deque(), MyQueue()
for _ in range(500):
    if ref and random.random() < 0.45:
        assert mine.peek() == ref[0]
        assert mine.pop() == ref.popleft()
    else:
        v = random.randint(0, 9); ref.append(v); mine.push(v)
    assert mine.empty() == (not ref)
print("queue via two stacks verified")
```

### 10.2 Implement a stack using queues

**Problem (the reverse exercise).** Build a LIFO stack using only queue operations.

**Idea.** Use one queue. After pushing a new element at the rear, **rotate** the queue so the new element ends up at the front: dequeue each of the *older* elements and enqueue it again.

```text
push 1: [1]
push 2: enqueue 2 → [1, 2]; rotate the 1 older element → [2, 1]   front = top = 2
push 3: enqueue 3 → [2, 1, 3]; rotate 2 older elements → [3, 2, 1]  front = top = 3
```

`push` is $O(n)$; `pop` and `top` are $O(1)$.

```python
class MyStack:
    def __init__(self):
        self.q = deque()

    def push(self, x):
        self.q.append(x)
        for _ in range(len(self.q) - 1):         # rotate the older elements behind x
            self.q.append(self.q.popleft())

    def pop(self):
        return self.q.popleft()

    def top(self):
        return self.q[0]

    def empty(self):
        return not self.q

ms = MyStack()
for x in [1, 2, 3]:
    ms.push(x)
print(ms.pop(), ms.top(), ms.empty())            # 3 2 False

ref, mine = [], MyStack()
for _ in range(500):
    if ref and random.random() < 0.45:
        assert mine.top() == ref[-1]
        assert mine.pop() == ref.pop()
    else:
        v = random.randint(0, 9); ref.append(v); mine.push(v)
print("stack via queue verified")
```

The lesson is the same as before: **a data structure is defined by its rules, not by its storage**.

### 10.3 Valid parentheses

**Problem.** A string contains only `()[]{}`. It is **valid** if every opening bracket is closed by the **same type**, in the **correct order**.

```text
"{[]}"  valid          "([)]"  invalid (the ] arrives while the top is "(")
"(("    invalid (never closed)      "())"  invalid (a ")" with nothing open)
```

**Idea.** The most recently opened bracket must be the first one closed. That is LIFO. Scan the string:
- Opening bracket → **push** it.
- Closing bracket → the stack must be non-empty and its **top must be the matching opener**; **pop** it. Otherwise return `False`.
- At the end the stack must be **empty**.

A quick early exit: an **odd length** can never be valid.

```python
def is_valid(s):
    if len(s) % 2:
        return False
    match = {")": "(", "]": "[", "}": "{"}
    stack = []
    for ch in s:
        if ch in "([{":
            stack.append(ch)
        else:
            if not stack or stack[-1] != match[ch]:
                return False
            stack.pop()
    return not stack

for t in ["()[]{}", "{[]}", "([)]", "((", "())", "", "]"]:
    print(repr(t), is_valid(t))
# '()[]{}' True / '{[]}' True / '([)]' False / '((' False / '())' False / '' True / ']' False

def brute_valid(s):                       # repeatedly delete matching neighbours
    prev = None
    while prev != s:
        prev = s
        s = s.replace("()", "").replace("[]", "").replace("{}", "")
    return s == ""
for _ in range(500):
    s = "".join(random.choice("()[]{}") for _ in range(random.randint(0, 10)))
    assert is_valid(s) == brute_valid(s)
print("valid parentheses verified")
```

$O(n)$ time, $O(n)$ space.

### 10.4 Backspace string compare

**Problem.** `#` means backspace. Compare two typed strings after applying all backspaces: `"ab#c"` and `"ad#c"` both become `"ac"`.

**Idea.** Simulate typing with a stack: push normal characters, pop on `#` (if anything is there). Compare the two final stacks.

```python
def build(s):
    stack = []
    for ch in s:
        if ch != "#":
            stack.append(ch)
        elif stack:
            stack.pop()
    return stack

def backspace_compare(s, t):
    return build(s) == build(t)

print(backspace_compare("ab#c", "ad#c"), backspace_compare("a##c", "#a#c"), backspace_compare("a#c", "b"))
# True True False
print("".join(build("ab#bcaa##d#e")))     # abce    (the example from the lecture)

def typed(s):                              # independent check using string slicing
    out = ""
    for ch in s:
        out = out[:-1] if ch == "#" else out + ch
    return out
for _ in range(400):
    a = "".join(random.choice("ab#") for _ in range(random.randint(0, 8)))
    b = "".join(random.choice("ab#") for _ in range(random.randint(0, 8)))
    assert backspace_compare(a, b) == (typed(a) == typed(b))
print("backspace compare verified")
```

$O(n + m)$ time and space. (An $O(1)$-space version scans both strings from the end with two pointers and skip counters.)

### 10.5 Next greater element (monotonic stack)

This pattern is one of the most valuable stack ideas.

**Problem.** For each element of `arr`, find the first **strictly greater** value to its **right**; use $-1$ if none.

```text
arr    = [3, 1, 7, 4, 9, 6, 8]
answer = [7, 7, 9, 9, -1, 8, -1]
```

**Brute force** is $O(n^2)$ (for each element scan to the right).

**Idea.** Traverse **from the right**. Keep a stack of *candidates*, values to the right that could still be somebody's next-greater, with the nearest on top. For the current value `x`:
1. **Pop** every candidate that is `<= x`. They are smaller than `x` and sit to the right of `x`, so for anything to the *left* of `x`, `x` itself blocks them (x is closer and at least as big). They are useless.
2. If the stack is now empty, the answer is $-1$; otherwise it is the **top**.
3. **Push `x`** as a candidate for elements further left.

The stack is always strictly decreasing from bottom to top (a **monotonic stack**).

**Dry run on `arr = [3, 1, 7, 4, 9, 6, 8]` (right to left):**

| `i` | `arr[i]` | popped (`<= arr[i]`) | `ans[i]` (new top) | stack after push |
|---|---|---|---|---|
| `6` | `8` | — | `-1` | `[8]` |
| `5` | `6` | — (`8 > 6`) | `8` | `[8, 6]` |
| `4` | `9` | `6, 8` | `-1` | `[9]` |
| `3` | `4` | — (`9 > 4`) | `9` | `[9, 4]` |
| `2` | `7` | `4` | `9` | `[9, 7]` |
| `1` | `1` | — (`7 > 1`) | `7` | `[9, 7, 1]` |
| `0` | `3` | `1` | `7` | `[9, 7, 3]` |

```python
def next_greater(arr):
    n = len(arr)
    ans = [-1] * n
    stack = []                                   # strictly decreasing candidates; nearest larger on top
    for i in range(n - 1, -1, -1):
        while stack and stack[-1] <= arr[i]:     # smaller elements can never beat arr[i]
            stack.pop()
        ans[i] = stack[-1] if stack else -1
        stack.append(arr[i])
    return ans

print(next_greater([3, 1, 7, 4, 9, 6, 8]))       # [7, 7, 9, 9, -1, 8, -1]

for _ in range(300):
    arr = [random.randint(0, 9) for _ in range(random.randint(0, 9))]
    brute = [next((y for y in arr[i + 1:] if y > arr[i]), -1) for i in range(len(arr))]
    assert next_greater(arr) == brute
print("next greater verified")
```

**Why $O(n)$?** The inner `while` looks like a nested loop, but every element is **pushed once and popped at most once**, so the total number of pops over the whole run is at most $n$.

**LeetCode "Next Greater Element I".** `nums1` is a subset of `nums2`. For each value of `nums1` return the next greater element *in `nums2`*. Compute the answer for **every** element of `nums2` into a dictionary (value → next greater; values are distinct), then look up each `nums1` value.

```python
def next_greater_element_1(nums1, nums2):
    result, stack = {}, []
    for i in range(len(nums2) - 1, -1, -1):
        while stack and stack[-1] <= nums2[i]:
            stack.pop()
        result[nums2[i]] = stack[-1] if stack else -1
        stack.append(nums2[i])
    return [result[x] for x in nums1]

print(next_greater_element_1([4, 1, 2], [1, 3, 4, 2]))        # [-1, 3, -1]
```

**Next Greater Element II (circular array).** After the last element the array wraps to its start. Trick: **pretend the array is written twice** (`arr + arr`), run the same algorithm, and keep the answers for the first half. In code, loop over $2n-1$ down to $0$ and use `i % n`.

```python
def next_greater_circular(nums):
    n = len(nums)
    ans = [-1] * n
    stack = []
    for i in range(2 * n - 1, -1, -1):
        x = nums[i % n]
        while stack and stack[-1] <= x:
            stack.pop()
        if i < n:
            ans[i] = stack[-1] if stack else -1
        stack.append(x)
    return ans

print(next_greater_circular([1, 2, 1]))              # [2, -1, 2]
print(next_greater_circular([3, 1, 7, 4, 9, 6, 8]))  # [7, 7, 9, 9, -1, 8, 9]
for _ in range(300):
    arr = [random.randint(0, 9) for _ in range(random.randint(1, 8))]
    n = len(arr)
    brute = [next((arr[(i + k) % n] for k in range(1, n) if arr[(i + k) % n] > arr[i]), -1) for i in range(n)]
    assert next_greater_circular(arr) == brute
print("next greater (circular) verified")
```

Still $O(n)$ overall.

### 10.6 Online stock span (assignment from the lecture)

**Problem.** Prices arrive one day at a time. For today's price, the **span** is the number of consecutive days up to and including today with price **less than or equal to** today's price.

```text
prices : 100  80  60  70  60  75  85
spans  :   1   1   1   2   1   4   6
```

**Idea.** This is "previous greater element" with distances. Keep a stack of `(price, span)` pairs representing strictly decreasing prices (bottom to top). When today's price arrives, every preceding consecutive day with price `<= today` gets absorbed into today's `span`—adding their saved spans lets us jump over entire past runs in $O(1)$!

| `price` | popped `(p, s)` (`p <= price`) | returned `span` | `stack` after push |
|---|---|---|---|
| `100` | — | `1` | `[(100,1)]` |
| `80` | — | `1` | `[(100,1), (80,1)]` |
| `60` | — | `1` | `[(100,1), (80,1), (60,1)]` |
| `70` | `(60,1)` | `1+1 = 2` | `[(100,1), (80,1), (70,2)]` |
| `60` | — | `1` | `[(100,1), (80,1), (70,2), (60,1)]` |
| `75` | `(60,1), (70,2)` | `1+1+2 = 4` | `[(100,1), (80,1), (75,4)]` |
| `85` | `(75,4), (80,1)` | `1+4+1 = 6` | `[(100,1), (85,6)]` |

```python
class StockSpanner:
    def __init__(self):
        self.stack = []                      # (price, span)

    def next(self, price):
        span = 1
        while self.stack and self.stack[-1][0] <= price:
            span += self.stack.pop()[1]       # absorb the spans of smaller-or-equal days
        self.stack.append((price, span))
        return span

sp = StockSpanner()
print([sp.next(p) for p in [100, 80, 60, 70, 60, 75, 85]])     # [1, 1, 1, 2, 1, 4, 6]

for _ in range(300):
    prices = [random.randint(1, 9) for _ in range(random.randint(1, 10))]
    sp, got = StockSpanner(), []
    for p in prices:
        got.append(sp.next(p))
    brute = []
    for i, p in enumerate(prices):
        k = 0
        while i - k >= 0 and prices[i - k] <= p:
            k += 1
        brute.append(k)
    assert got == brute
print("stock span verified")
```

Amortized $O(1)$ per day.

### 10.7 Bonus: Min Stack

**Problem.** A stack that also returns its **minimum** in $O(1)$.

**Idea.** Alongside every value, store "the minimum of the stack at the moment this value was pushed".

```python
class MinStack:
    def __init__(self):
        self.stack = []                       # (value, min so far)

    def push(self, x):
        cur_min = min(x, self.stack[-1][1]) if self.stack else x
        self.stack.append((x, cur_min))

    def pop(self):
        return self.stack.pop()[0]

    def top(self):
        return self.stack[-1][0]

    def get_min(self):
        return self.stack[-1][1]

ms = MinStack()
for x in [5, 3, 7, 3, 8]:
    ms.push(x)
print(ms.get_min()); ms.pop(); ms.pop(); print(ms.get_min()); ms.pop(); print(ms.get_min())   # 3 3 3
ms.pop(); print(ms.get_min())          # 5
```

### 10.8 When to think "stack" or "queue"

| Clue in the problem | Structure |
|---|---|
| matching / nesting, "most recent unresolved", undo, reverse order | **stack** |
| "next / previous greater (smaller) element", spans | **monotonic stack** |
| process in arrival order, level by level, shortest path in an unweighted graph | **queue** |
| depth-first search / recursion converted to a loop | **stack** |
| breadth-first search | **queue** |
| always take the best / smallest / largest available | **priority queue (heap)** |

---

## 11. Trees and binary trees

### 11.1 From sequences to hierarchies

Arrays, linked lists, stacks and queues are **linear**: each element has one "next". Real data is often **hierarchical**:

- a **folder** contains folders, which contain folders and files;
- a **family tree**: grandparents → parents → children;
- a company: CEO → managers → employees.

A **tree** stores such data: one starting node (the **root**) from which **branches** grow, each branch leading to **children** that may have their own children.

```text
              F1                  <- root
           /   |   \
         FA    FB    FC           <- children of F1
        /  \         |
      f1    f2      FD            <- FD is a child of FC
```

A tree is like a linked list in which a node may point to **several** nodes instead of one.

### 11.2 Terminology

```text
            ┌───┐
            │ 1 │            level 0 (depth 0)      <- root
            └─┬─┘
         ┌────┴────┐
       ┌─┴─┐     ┌─┴─┐
       │ 2 │     │ 3 │      level 1                <- 2 and 3 are siblings, children of 1
       └─┬─┘     └─┬─┘
      ┌──┴──┐      │
    ┌─┴─┐ ┌─┴─┐  ┌─┴──┐
    │ 4 │ │ 5 │  │ 10 │    level 2                 <- 4, 5, 10 are leaves
    └───┘ └───┘  └────┘
```

| Term | Meaning (for the tree above) |
|---|---|
| **Node** | one element; stores a value and links to its children |
| **Edge** | the link between a parent and a child |
| **Root** | the topmost node (1). Only one root. |
| **Parent / child** | 1 is the parent of 2 and 3 |
| **Siblings** | nodes with the same parent (2 and 3) |
| **Leaf** | a node with **no children** (4, 5, 10) |
| **Internal node** | a node with at least one child (1, 2, 3) |
| **Degree of a node** | its number of children (node 2 has degree 2) |
| **Subtree** | a node together with all its descendants. Node 2 is the root of the subtree {2, 4, 5}. |
| **Depth of a node** | number of **edges from the root down to it**. Root depth 0. Measured **top-down**. |
| **Height of a node** | number of edges on the **longest path down to a leaf**. Leaf height 0. Measured **bottom-up**. |
| **Height of a tree** | height of the root = depth of the deepest node |
| **Level** | all nodes of the same depth |

**Depth versus height** (the well analogy): the depth of a well is measured from the top down; the height of a wall is measured from the bottom up. For a single node, depth is "how far from the root", height is "how far to the farthest leaf below it".

> **Counting conventions differ.** Some books count height/depth in **edges** (a single node has height 0), while many problems (e.g. LeetCode's *Maximum Depth*) count in **nodes** (a single node has depth 1, an empty tree 0). Always read which one the problem uses. The code in §11.4 and §12 counts in *nodes* and says so.

**Basic properties of any tree**

1. **No cycles.** You can never walk away from a node and come back to it by a different route.
2. **Connected.** Every node can be reached from the root.
3. A tree with **$n$ nodes has exactly $n-1$ edges** (every node except the root has exactly one parent edge).
4. There is **exactly one path** between any two nodes.
5. Edges are **directed** parent → child (the usual `TreeNode` has no parent pointer).

### 11.3 Binary trees

A **binary tree** is a tree in which every node has **at most two children**, called the **left child** and **right child**. Zero, one or two children are all allowed; more than two is not.

Because the number of children is fixed at two, a node needs just three fields:

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left          # left child (None if absent)
        self.right = right        # right child (None if absent)

# build the example tree by hand
root = TreeNode(1)
root.left = TreeNode(2)
root.right = TreeNode(3)
root.left.left = TreeNode(4)
root.left.right = TreeNode(5)
root.right.left = TreeNode(10)
print(root.val, root.left.val, root.right.left.val)     # 1 2 10
```

In problems you are almost never asked to *build* the tree. As with linked lists you are handed a **root**, and the root *is* the whole tree (an empty tree is `None`).

**LeetCode-style input.** Trees are shown as a level-order list where `None` marks a missing child, e.g. `[1, 2, 3, 4, 5, None, None]`. This helper builds a tree from such a list (it also gives us an easy way to create trees for testing). It uses a queue, the same structure you will see in level-order traversal.

```python
from collections import deque

def build_tree(vals):
    if not vals or vals[0] is None:
        return None
    root = TreeNode(vals[0])
    q, i = deque([root]), 1
    while q and i < len(vals):
        node = q.popleft()
        if i < len(vals) and vals[i] is not None:
            node.left = TreeNode(vals[i]); q.append(node.left)
        i += 1
        if i < len(vals) and vals[i] is not None:
            node.right = TreeNode(vals[i]); q.append(node.right)
        i += 1
    return root

def serialize(root):
    """Tree -> level-order list with None for gaps (trailing Nones removed)."""
    out, q = [], deque([root])
    while q:
        node = q.popleft()
        if node is None:
            out.append(None)
        else:
            out.append(node.val)
            q.append(node.left); q.append(node.right)
    while out and out[-1] is None:
        out.pop()
    return out

t = build_tree([1, 2, 3, 4, 5, None, 10])
print(serialize(t))                 # [1, 2, 3, 4, 5, None, 10]
print(t.right.right.val)            # 10

import random
def random_tree(depth=4, p=0.75):
    """A random binary tree (used by the self-checks in this guide)."""
    if depth == 0 or random.random() > p:
        return None
    return TreeNode(random.randint(0, 9), random_tree(depth - 1, p), random_tree(depth - 1, p))
```

**Array representation.** A binary tree can be stored in an array by numbering nodes level by level starting at 0. For the node at index $i$:

$$\text{left child} = 2i + 1,\qquad \text{right child} = 2i + 2,\qquad \text{parent} = \lfloor (i-1)/2 \rfloor$$

(With 1-based numbering the formulas are $2i$ and $2i+1$.) This is how **heaps** (§14) are stored. Out-of-range indices mean "no child".

```text
tree:       1               array index:  0  1  2  3  4  5  6
          /   \             array value: [1, 2, 3, 4, 5, 6, 7]
         2     3            children of index 1 (value 2): 3 and 4 (values 4, 5)
        / \   / \
       4   5 6   7
```

### 11.4 Types of binary trees

These names are easy to mix up. The one-sentence tests:

| Type | Definition | Test |
|---|---|---|
| **Full** (strict) | every node has **0 or 2** children, never exactly 1 | no node with a single child |
| **Perfect** | all internal nodes have 2 children **and** all leaves are at the same level | $n = 2^h - 1$ for $h$ levels |
| **Complete** | every level is full **except possibly the last**, and the last level is filled **left to right with no gaps** | level-order has no gap before the last node |
| **Degenerate / skewed** | every node has only one child (it is a linked list) | height $= n$ |
| **Balanced** | for **every** node, the heights of its left and right subtrees differ by **at most 1** | see §12.7 |

```text
FULL (not perfect)     PERFECT              COMPLETE (not perfect)     DEGENERATE (right-skewed)
      1                    1                       1                          1
     / \                 /   \                    / \                          \
    2   3               2     3                  2   3                          2
       / \             / \   / \                / \ /                            \
      4   5           4   5 6   7              4  5 6                             3
```

Every perfect tree is full **and** complete. A tree can be full but not complete, or complete but not full (a last-level node whose parent has only a left child is complete but not full).

```python
def count_nodes(root):
    return 0 if root is None else 1 + count_nodes(root.left) + count_nodes(root.right)

def height_nodes(root):                      # height measured in NODES (empty tree = 0)
    return 0 if root is None else 1 + max(height_nodes(root.left), height_nodes(root.right))

def is_full(root):
    if root is None:
        return True
    if (root.left is None) != (root.right is None):      # exactly one child -> not full
        return False
    return is_full(root.left) and is_full(root.right)

def is_perfect(root):
    return count_nodes(root) == 2 ** height_nodes(root) - 1

def is_complete(root):
    q, seen_gap = deque([root]), False
    while q:
        node = q.popleft()
        if node is None:
            seen_gap = True                   # after the first gap, only gaps may follow
        else:
            if seen_gap:
                return False
            q.append(node.left); q.append(node.right)
    return True

samples = {
    "full":     [1, 2, 3, None, None, 4, 5],
    "perfect":  [1, 2, 3, 4, 5, 6, 7],
    "complete": [1, 2, 3, 4, 5, 6],
    "skewed":   [1, None, 2, None, 3],
    "gap":      [1, 2, 3, None, 5],
}
for name, vals in samples.items():
    tr = build_tree(vals)
    print(f"{name:9s} full={is_full(tr)!s:5} perfect={is_perfect(tr)!s:5} complete={is_complete(tr)!s:5}")
# full      full=True  perfect=False complete=False
# perfect   full=True  perfect=True  complete=True
# complete  full=False perfect=False complete=True
# skewed    full=False perfect=False complete=False
# gap       full=False perfect=False complete=False

def is_complete_by_index(root):               # independent check: heap-style indices must be 0..n-1
    idx = []
    def walk(node, i):
        if node:
            idx.append(i); walk(node.left, 2 * i + 1); walk(node.right, 2 * i + 2)
    walk(root, 0)
    return max(idx, default=-1) == len(idx) - 1
for _ in range(500):
    tr = random_tree()
    assert is_complete(tr) == is_complete_by_index(tr)
print("type checkers verified")
```

**Why balance matters.** A binary tree of height $h$ (in nodes) holds at least $h$ nodes (skewed chain) and at most $1 + 2 + 4 + \ldots + 2^{h-1} = 2^h - 1$ nodes (perfect tree). Inverting that gives $\lceil \log_2(n + 1) \rceil \le h \le n$: a balanced tree with $n$ nodes has height $O(\log n)$, whereas a skewed tree has height $n$. Searching, inserting and deleting in a BST cost $O(\text{height})$, so balance is the difference between $O(\log n)$ and $O(n)$ (§13). Also note why arrays store **complete** trees cleanly: `2i+1` and `2i+2` pack every level consecutively with **zero** wasted array slots.

### 11.5 Traversals: visiting every node

A **traversal** visits each node exactly once. For a linear structure there is one natural order; a tree needs a convention. There are two families:

- **Depth-first search (DFS):** go as deep as possible first. Three variants differ only in **when the node itself is processed** relative to its subtrees:

| DFS order | Order of work | Mnemonic |
|---|---|---|
| **Pre-order** | node, **left**, right | node **pre**-(before) children |
| **In-order** | **left**, node, right | node **in** the middle |
| **Post-order** | left, right, **node** | node **post**-(after) children |

- **Breadth-first search (BFS) / level-order:** visit level by level, left to right, using a **queue**.

For the tree

```text
        1
      /   \
     2     3
    / \   /
   4   5 10
```

| Traversal | Result |
|---|---|
| Pre-order | `1 2 4 5 3 10` |
| In-order | `4 2 5 1 10 3` |
| Post-order | `4 5 2 10 3 1` |
| Level-order | `1 2 3 4 5 10` |

**Doing it by hand (the "dot" trick).** Walk around the outside of the tree, hugging its edge, starting at the root's left. Put a dot on each node: pre-order puts the dot on the **left side** of the node (you record the node the first time you pass it); in-order puts it **underneath**; post-order puts it on the **right side**. Reading the dots in the order the walk meets them gives the traversal.

#### Recursive DFS

The code is three lines per variant; only the position of `visit` changes.

```python
def preorder(root):
    res = []
    def dfs(node):
        if node is None:
            return                     # base case: empty subtree
        res.append(node.val)           # 1. node
        dfs(node.left)                 # 2. left subtree
        dfs(node.right)                # 3. right subtree
    dfs(root)
    return res

def inorder(root):
    res = []
    def dfs(node):
        if node is None:
            return
        dfs(node.left)                 # 1. left subtree
        res.append(node.val)           # 2. node
        dfs(node.right)                # 3. right subtree
    dfs(root)
    return res

def postorder(root):
    res = []
    def dfs(node):
        if node is None:
            return
        dfs(node.left)                 # 1. left subtree
        dfs(node.right)                # 2. right subtree
        res.append(node.val)           # 3. node
    dfs(root)
    return res

t = build_tree([1, 2, 3, 4, 5, 10])
print(preorder(t), inorder(t), postorder(t))
# [1, 2, 4, 5, 3, 10] [4, 2, 5, 1, 10, 3] [4, 5, 2, 10, 3, 1]
```

> The recursion **is** a stack: each pending call waits on the call stack. That is why every recursive DFS can also be written with an explicit stack.

#### Iterative DFS with an explicit stack

**Pre-order:** pop a node, process it, push its **right** child first and then the **left** (so left is on top and is processed next).

**In-order:** go left as far as possible pushing nodes; pop one, process it, then move to its right child.

**Post-order:** do a modified pre-order (node, *right*, left) and **reverse** the result: reversing swaps `(node, right, left)` into `(left, right, node)`, which is exact post-order! (Think of flipping the mirror-preorder output backwards.)

```python
def preorder_iter(root):
    res, stack = [], [root] if root else []
    while stack:
        node = stack.pop()
        res.append(node.val)
        if node.right:
            stack.append(node.right)
        if node.left:
            stack.append(node.left)
    return res

def inorder_iter(root):
    res, stack, cur = [], [], root
    while cur or stack:
        while cur:                       # dive left
            stack.append(cur)
            cur = cur.left
        cur = stack.pop()
        res.append(cur.val)
        cur = cur.right
    return res

def postorder_iter(root):
    res, stack = [], [root] if root else []
    while stack:
        node = stack.pop()
        res.append(node.val)
        if node.left:
            stack.append(node.left)
        if node.right:
            stack.append(node.right)
    return res[::-1]

for _ in range(300):
    tr = random_tree()
    assert preorder(tr) == preorder_iter(tr)
    assert inorder(tr) == inorder_iter(tr)
    assert postorder(tr) == postorder_iter(tr)
print("iterative DFS verified")
```

#### Level-order (BFS) with a queue

Put the root in a queue. Repeatedly take the front node, process it, and enqueue its children (left first). The FIFO queue guarantees that all nodes of level $d$ leave the queue before any node of level $d+1$.

```python
def level_order_flat(root):
    res, q = [], deque([root] if root else [])
    while q:
        node = q.popleft()
        res.append(node.val)
        if node.left:
            q.append(node.left)
        if node.right:
            q.append(node.right)
    return res

print(level_order_flat(t))          # [1, 2, 3, 4, 5, 10]
```

#### Cost of traversals

| | Time | Extra space |
|---|---|---|
| DFS (any order) | $O(n)$ | $O(h)$ for the call stack / explicit stack. $h$ is $\log n$ for a balanced tree, up to $n$ for a skewed tree |
| BFS | $O(n)$ | $O(w)$ where $w$ is the widest level (up to about $n/2$ for a perfect tree) |

Both visit every node once. The shape of the tree decides which uses less memory. In general: **DFS for "explore every path / combine subtree answers" problems, BFS for "level by level / shortest distance" problems.**

---

## 12. Binary tree problems

Every problem below is one of two recipes:

1. **Recursion on subtrees:** answer for a node = combine(answer for left, answer for right). Always write the **base case** (`node is None`) first.
2. **BFS with a level loop:** process the queue **one level at a time** by reading `len(queue)` before the inner loop.

### 12.1 Level order traversal (list of levels)

**Problem.** Return the values level by level as a list of lists, for example `[[3], [9, 20], [15, 7]]`.

**Idea.** The queue always contains exactly one level at the start of each outer iteration. Take `size = len(queue)`, pop exactly `size` nodes (they all belong to this level), collect their values and enqueue their children (which form the next level).

```python
def level_order(root):
    res = []
    q = deque([root] if root else [])
    while q:
        level = []
        for _ in range(len(q)):          # exactly the nodes of the current level
            node = q.popleft()
            level.append(node.val)
            if node.left:
                q.append(node.left)
            if node.right:
                q.append(node.right)
        res.append(level)
    return res

tr = build_tree([3, 9, 20, None, None, 15, 7])
print(level_order(tr))                   # [[3], [9, 20], [15, 7]]

def levels_by_depth(root):               # independent method: DFS that records depth
    out = []
    def dfs(node, d):
        if node:
            if len(out) == d:
                out.append([])
            out[d].append(node.val)
            dfs(node.left, d + 1); dfs(node.right, d + 1)
    dfs(root, 0)
    return out
for _ in range(300):
    tr = random_tree()
    assert level_order(tr) == levels_by_depth(tr)
print("level order verified")
```

$O(n)$ time, $O(w)$ space. **Almost every other problem in this section is this function with a small tweak.**

### 12.2 Zigzag level order

**Problem.** Left→right on level 0, right→left on level 1, and so on.

**Idea.** Same function; **reverse every other level** before appending it.

```python
def zigzag_level_order(root):
    res = []
    q = deque([root] if root else [])
    while q:
        level = []
        for _ in range(len(q)):
            node = q.popleft()
            level.append(node.val)
            if node.left:
                q.append(node.left)
            if node.right:
                q.append(node.right)
        if len(res) % 2 == 1:              # odd levels (1, 3, ...) are right-to-left
            level.reverse()
        res.append(level)
    return res

tr = build_tree([3, 9, 20, 1, 2, 15, 7])
print(level_order(tr), zigzag_level_order(tr))
# [[3], [9, 20], [1, 2, 15, 7]] [[3], [20, 9], [1, 2, 15, 7]]
for _ in range(200):
    tr = random_tree()
    expected = [lv[::-1] if i % 2 else lv for i, lv in enumerate(level_order(tr))]
    assert zigzag_level_order(tr) == expected
```

### 12.3 Bottom-up level order

**Problem.** Same levels, but the **last level first**.

```python
def level_order_bottom(root):
    return level_order(root)[::-1]

print(level_order_bottom(build_tree([3, 9, 20, None, None, 15, 7])))     # [[15, 7], [9, 20], [3]]
```

### 12.4 Average of each level

```python
def average_of_levels(root):
    return [sum(level) / len(level) for level in level_order(root)]

print(average_of_levels(build_tree([3, 9, 20, None, None, 15, 7])))      # [3.0, 14.5, 11.0]
```

### 12.5 Right side view (and left side view)

**Problem.** Imagine standing to the right of the tree. Which node is visible on each level? Answer: the **last node of every level**. The left view is the **first node** of every level.

```text
        1            right view: [1, 3, 10]       (level 0: 1, level 1: 3, level 2: 10)
      /   \          left view : [1, 2, 4]
     2     3
    / \   /
   4   5 10
```

```python
def right_side_view(root):
    view = []
    q = deque([root] if root else [])
    while q:
        size = len(q)
        for i in range(size):
            node = q.popleft()
            if i == size - 1:                # last node of this level
                view.append(node.val)
            if node.left:
                q.append(node.left)
            if node.right:
                q.append(node.right)
    return view

def left_side_view(root):
    return [level[0] for level in level_order(root)]

tr = build_tree([1, 2, 3, 4, 5, 10])
print(right_side_view(tr), left_side_view(tr))        # [1, 3, 10] [1, 2, 4]
for _ in range(300):
    tr = random_tree()
    assert right_side_view(tr) == [lv[-1] for lv in level_order(tr)]
print("side views verified")
```

> **Pitfall.** When recording "the last node seen per level", store the *node or value* even when its value is `0`; testing `if value:` would wrongly skip a value of `0`. Compare with `None` explicitly.

**Top view and bottom view (BFS with horizontal column `col`).** Give the root horizontal coordinate `col = 0`; moving left gives `col - 1`, moving right gives `col + 1`. BFS guarantees levels arrive top-to-bottom:
- **Top view:** record the **first** node seen for each `col` (highest node in that vertical column).
- **Bottom view:** overwrite `col` every time a lower node lands there (so the **last** node seen at each `col` wins; level-order left-to-right ensures ties go to the rightmost node).

```text
col:   -2  -1   0   1
                1           top view   : [4, 2, 1, 3]
               / \          bottom view: [4, 2, 10, 3]  (10 at (level 2, col 0) covers 1)
              2   3
             / \ /
            4  5 10         (5 is at col 0 too; 10 comes after 5 on level 2 -> 10 wins!)
```

```python
def top_view(root):
    if root is None:
        return []
    first_in_col = {}
    q = deque([(root, 0)])
    while q:
        node, col = q.popleft()
        if col not in first_in_col:          # top view keeps ONLY the first (highest) node
            first_in_col[col] = node.val
        if node.left:
            q.append((node.left, col - 1))
        if node.right:
            q.append((node.right, col + 1))
    return [first_in_col[c] for c in sorted(first_in_col)]

def bottom_view(root):
    if root is None:
        return []
    last_in_col = {}
    q = deque([(root, 0)])
    while q:
        node, col = q.popleft()
        last_in_col[col] = node.val          # overwrite so the deepest (rightmost) node wins
        if node.left:
            q.append((node.left, col - 1))
        if node.right:
            q.append((node.right, col + 1))
    return [last_in_col[c] for c in sorted(last_in_col)]

tr_view = build_tree([1, 2, 3, 4, 5, 10])
print(top_view(tr_view), bottom_view(tr_view))   # [4, 2, 1, 3] [4, 2, 10, 3]
assert top_view(tr_view) == [4, 2, 1, 3] and bottom_view(tr_view) == [4, 2, 10, 3]
```

### 12.6 Maximum depth (height) of a binary tree

**Problem.** The number of nodes along the longest root-to-leaf path.

**Idea (recursion).** The depth of an empty tree is 0. For any other node:

$$\text{depth}(node) = 1 + \max(\text{depth}(left),\ \text{depth}(right))$$

Think of a table with legs of different lengths: its height is the longer leg plus the tabletop.

```text
        1            depth(4)=depth(5)=depth(10)=1
      /   \          depth(2)=1+max(1,1)=2,  depth(3)=1+max(1,0)=2
     2     3         depth(1)=1+max(2,2)=3
    / \   /
   4   5 10
```

```python
def max_depth(root):
    if root is None:
        return 0
    return 1 + max(max_depth(root.left), max_depth(root.right))

def max_depth_bfs(root):                     # count how many levels the BFS has
    return len(level_order(root))

tr = build_tree([1, 2, 3, 4, 5, 10])
print(max_depth(tr), max_depth_bfs(tr))        # 3 3
for _ in range(300):
    tr = random_tree(5)
    assert max_depth(tr) == max_depth_bfs(tr) == height_nodes(tr)
```

$O(n)$ time, $O(h)$ space. (In edge counting the same tree has height 2.)

### 12.7 Balanced binary tree

**Problem.** Is the tree **height-balanced**: for **every** node, $|\text{height(left)} - \text{height(right)}| \le 1$?

**Brute force.** For every node call `height` on both children: $O(n^2)$ in the worst case, because heights are recomputed again and again.

**Idea ($O(n)$).** Compute heights **bottom-up** and check balance **at the same time**. Let the helper return the height, or the special value $-1$ meaning "already found an unbalanced subtree". If either child is $-1$, or the heights differ by more than 1, return $-1$ immediately.

```python
def is_balanced(root):
    def check(node):                         # returns the height, or -1 if unbalanced
        if node is None:
            return 0
        left = check(node.left)
        if left == -1:
            return -1
        right = check(node.right)
        if right == -1 or abs(left - right) > 1:
            return -1
        return 1 + max(left, right)
    return check(root) != -1

def is_balanced_naive(root):                 # O(n^2) reference
    if root is None:
        return True
    return (abs(height_nodes(root.left) - height_nodes(root.right)) <= 1
            and is_balanced_naive(root.left) and is_balanced_naive(root.right))

print(is_balanced(build_tree([3, 9, 20, None, None, 15, 7])))         # True
print(is_balanced(build_tree([1, 2, 2, 3, 3, None, None, 4, 4])))     # False
for _ in range(500):
    tr = random_tree(5)
    assert is_balanced(tr) == is_balanced_naive(tr)
print("balanced verified")
```

Note that checking only the **root** is not enough: on `[1, 2, 2, 3, None, None, 3, 4, None, None, 4]`, the root's left and right subtrees both have height `3` (`|3 - 3| == 0`), yet both `2` nodes have height `2` on one side and `0` on the other (`False`). Each node must be checked, which the bottom-up recursion does in a single $O(n)$ pass.

### 12.8 Symmetric tree (assignment from the lecture)

**Problem.** Is the tree a mirror image of itself around its centre?

**Idea.** Two subtrees are mirrors if their roots have equal values, the **left of one mirrors the right of the other**, and the **right of one mirrors the left of the other**.

```python
def is_symmetric(root):
    def mirror(a, b):
        if a is None and b is None:
            return True
        if a is None or b is None:
            return False
        return a.val == b.val and mirror(a.left, b.right) and mirror(a.right, b.left)
    return root is None or mirror(root.left, root.right)

print(is_symmetric(build_tree([1, 2, 2, 3, 4, 4, 3])))         # True
print(is_symmetric(build_tree([1, 2, 2, None, 3, None, 3])))   # False

def mirror_copy(node):
    return None if node is None else TreeNode(node.val, mirror_copy(node.right), mirror_copy(node.left))
for _ in range(300):
    half = random_tree(3)
    sym = TreeNode(5, half, mirror_copy(half))                 # symmetric by construction
    assert is_symmetric(sym)
    tr = random_tree()
    assert is_symmetric(tr) == (serialize(tr) == serialize(mirror_copy(tr)))
print("symmetric verified")
```

---

## 13. Binary search trees

### 13.1 The BST property

A **binary search tree (BST)** is a binary tree in which, for **every** node:

- **all** values in its **left subtree** are **smaller** than the node's value, and
- **all** values in its **right subtree** are **larger**.

```text
          10
        /    \
       5      15            valid BST
      / \    /  \
     3   8  12   20
```

Note the word **all**. It is not enough that each node is bigger than its left child and smaller than its right child:

```text
          5
         / \
        1   6               INVALID: 3 is in the right subtree of 5 but 3 < 5
           / \              (every parent-child pair looks fine: 3 < 6 < 7,
          3   7             yet the subtree rule is broken)
```

**Two consequences you will use constantly:**

1. **In-order traversal of a BST visits the values in sorted (ascending) order.** (left < node < right)
2. At each node you can **discard half** of the remaining tree when searching, like binary search (this is where the name comes from).

### 13.2 Searching

To find `target`, compare with the current node: equal → found; smaller → go **left**; larger → go **right**; reaching `None` → not present.

```python
def search_bst(root, target):
    cur = root
    while cur:
        if target == cur.val:
            return cur
        cur = cur.left if target < cur.val else cur.right
    return None

def search_bst_rec(root, target):
    if root is None or root.val == target:
        return root
    return search_bst_rec(root.left if target < root.val else root.right, target)

bst = build_tree([10, 5, 15, 3, 8, 12, 20])
print(search_bst(bst, 8).val, search_bst(bst, 7), search_bst_rec(bst, 20).val)     # 8 None 20
```

**Cost is $O(h)$** where $h$ is the tree height. For a balanced tree $h \approx \log_2 n$ (searching a million values takes about 20 steps); for a skewed tree $h = n$ and a BST is no better than a linked list.

### 13.3 Insertion

Insertion is a search that **fails**: follow the search path until you fall off the tree (`None`) and attach the new node there. (Assume the value is not already present.)

```text
insert 7 into the tree above:  10 → left (7<10) → 5 → right (7>5) → 8 → left (7<8) → None: attach here
```

```python
def insert_bst(root, val):
    if root is None:
        return TreeNode(val)                   # fell off the tree: this is where the node goes
    if val < root.val:
        root.left = insert_bst(root.left, val)
    elif val > root.val:
        root.right = insert_bst(root.right, val)
    return root                                # unchanged subtree root (also ignores duplicates)

def insert_bst_iter(root, val):
    node = TreeNode(val)
    if root is None:
        return node
    cur = root
    while True:
        if val < cur.val:
            if cur.left is None:
                cur.left = node
                break
            cur = cur.left
        elif val > cur.val:
            if cur.right is None:
                cur.right = node
                break
            cur = cur.right
        else:
            break                               # already present
    return root

bst = None
for v in [10, 5, 15, 3, 8, 12, 20, 7]:
    bst = insert_bst(bst, v)
print(inorder(bst))                             # [3, 5, 7, 8, 10, 12, 15, 20]  (sorted!)
```

### 13.4 Deletion

Find the node, then handle **three cases**:

| Case | What to do |
|---|---|
| **Leaf** (no children) | remove it (return `None` to the parent) |
| **One child** | replace the node by that child (bypass it) |
| **Two children** | copy the value of the node's **in-order successor** (the **smallest value in its right subtree**) into the node, then delete that successor from the right subtree |

Why the in-order successor? It is the next larger value, so putting it in the node's place keeps everything on the left smaller and everything on the right larger (symmetrically, you could use the **in-order predecessor**, the largest value in the left subtree). The successor is the **leftmost node of the right subtree**, so it has no left child and its own deletion is one of the easy cases.

```text
delete 10 (two children):        successor = leftmost of right subtree = 12
       10                              12
      /  \                            /  \
     5    15      ───────►           5    15
    / \  /  \                       / \     \
   3  8 12   20                    3   8     20
```

```python
def delete_bst(root, key):
    if root is None:
        return None
    if key < root.val:
        root.left = delete_bst(root.left, key)
    elif key > root.val:
        root.right = delete_bst(root.right, key)
    else:                                      # found the node to delete
        if root.left is None:                  # no left child: promote the right (or None)
            return root.right
        if root.right is None:                 # no right child: promote the left
            return root.left
        succ = root.right                      # two children: find the in-order successor
        while succ.left:
            succ = succ.left
        root.val = succ.val                    # copy its value up
        root.right = delete_bst(root.right, succ.val)   # remove the successor node
    return root

bst = build_tree([10, 5, 15, 3, 8, 12, 20])
bst = delete_bst(bst, 10)
print(inorder(bst), bst.val)                   # [3, 5, 8, 12, 15, 20] 12
bst = delete_bst(bst, 3)                       # a leaf
bst = delete_bst(bst, 20)                      # a node with no left child
print(inorder(bst))                            # [5, 8, 12, 15]
```

Cost: $O(h)$.

### 13.5 Validate a BST

**Problem.** Is a given binary tree a valid BST?

**Idea.** Every node must lie within an **allowed range** inherited from its ancestors. The root may be anything. Going **left** tightens the **upper** bound to the parent's value; going **right** tightens the **lower** bound.

```text
         10                       node 5: allowed (-inf, 10)
        /  \                      node 15: allowed (10, +inf)
       5    15                    node 20 (right child of 15): allowed (15, +inf)
           /  \                   node 6 (left child of 15): allowed (10, 15)
          6    20                 but 6 is not between 10 and 15  -> VIOLATION
```

```python
def is_valid_bst(root, low=float("-inf"), high=float("inf")):
    if root is None:
        return True
    if not (low < root.val < high):             # strict: duplicates are not allowed
        return False
    return (is_valid_bst(root.left, low, root.val) and
            is_valid_bst(root.right, root.val, high))

print(is_valid_bst(build_tree([10, 5, 15, 3, 8, 12, 20])))      # True
print(is_valid_bst(build_tree([5, 1, 6, None, None, 3, 7])))    # False  (3 is in the right subtree of 5)
print(is_valid_bst(build_tree([10, 5, 15, None, None, 6, 20]))) # False  (6 is in the right subtree of 10)

def is_valid_by_inorder(root):                  # alternative: in-order must be strictly increasing
    vals = inorder(root)
    return all(a < b for a, b in zip(vals, vals[1:]))
for _ in range(1000):
    tr = random_tree(4, 0.8)
    assert is_valid_bst(tr) == is_valid_by_inorder(tr)
print("validate BST verified")
```

$O(n)$ time (each node checked once), $O(h)$ space.

### 13.6 Kth smallest element in a BST

**Problem (assignment).** Because in-order gives ascending order, the **k-th smallest** value is the $k$-th node visited in an in-order walk. Stop as soon as you reach it.

```python
def kth_smallest(root, k):
    stack, cur = [], root
    while cur or stack:
        while cur:
            stack.append(cur)
            cur = cur.left
        cur = stack.pop()
        k -= 1
        if k == 0:
            return cur.val
        cur = cur.right

bst = build_tree([5, 3, 6, 2, 4, None, None, 1])
print([kth_smallest(bst, k) for k in range(1, 7)])       # [1, 2, 3, 4, 5, 6]
```

$O(h + k)$ time.

### 13.7 Putting it together: random operations against a reference

```python
ref, root = set(), None
for _ in range(1500):
    v = random.randint(0, 40)
    op = random.choice(["ins", "ins", "del", "search"])
    if op == "ins":
        root = insert_bst(root, v); ref.add(v)
    elif op == "del":
        root = delete_bst(root, v); ref.discard(v)
    else:
        assert (search_bst(root, v) is not None) == (v in ref)
    assert inorder(root) == sorted(ref)            # in-order is always sorted
    assert is_valid_bst(root)
print("BST operations verified")
```

### 13.8 Balance: why the shape matters

The same values inserted in different orders give different shapes.

```python
def build_by_inserting(values):
    r = None
    for v in values:
        r = insert_bst(r, v)
    return r

n = 63
sorted_order = list(range(n))
shuffled = sorted_order[:]
random.shuffle(shuffled)

def balanced_order(lo, hi):                     # insert the middle first, then the halves
    if lo > hi:
        return []
    mid = (lo + hi) // 2
    return [mid] + balanced_order(lo, mid - 1) + balanced_order(mid + 1, hi)

print("height when inserting in sorted order:", height_nodes(build_by_inserting(sorted_order)))     # 63
print("height when inserting in random order:", height_nodes(build_by_inserting(shuffled)) < 20)    # True
print("height when inserting middle-first   :", height_nodes(build_by_inserting(balanced_order(0, n - 1))))  # 6
```

Sorted input turns the BST into a linked list (height $n$, every operation $O(n)$); a good order gives height $\lfloor\log_2 n\rfloor + 1$. Because you cannot control the input order, real systems use **self-balancing** BSTs.

**Self-balancing trees (conceptual).**

| Tree | Idea |
|---|---|
| **AVL tree** | after every insert/delete keep $\lvert \text{height(left)} - \text{height(right)} \rvert \le 1$ at every node; if violated, fix with **rotations** |
| **Red-black tree** | nodes are coloured red/black with rules that keep the longest path at most twice the shortest; fewer rotations than AVL |
| **B-tree / B+-tree** | many keys per node, shallow and wide; used by databases and file systems |

The **balance factor** of a node is $\text{height(left)} - \text{height(right)}$ and must be $-1$, $0$ or $+1$. A **rotation** is a local re-linking of three nodes that fixes the imbalance **without breaking the BST ordering**:

```text
Single right rotation at z (Left-Left case):     Double Left-Right rotation (zig-zag):
        z                  y                       z                 z               x
       / \                / \                     / \               / \             / \
      y   T4    ──►      x   z                   y   T4  rotate    x   T4  rotate  y   z
     / \                / \ / \                   \      left(y)  /         right     / \
    x   T3             T1 T2 T3 T4                 x     ──────► y          (z)►    ... ...
   / \                                            (y < x < z)   (now straight Left-Left)
  T1  T2
```

```python
def rotate_right(z):
    y = z.left
    z.left = y.right            # y's right subtree T3 becomes z's left subtree
    y.right = z                 # z becomes y's right child
    return y                    # y is the new subtree root

def rotate_left(z):             # mirror image (right-heavy case)
    y = z.right
    z.right = y.left
    y.left = z
    return y

skew = build_by_inserting([30, 20, 10])               # left-heavy chain: 30 -> 20 -> 10
print(preorder(skew), height_nodes(skew))             # [30, 20, 10] 3
fixed = rotate_right(skew)
print(preorder(fixed), height_nodes(fixed), inorder(fixed))   # [20, 10, 30] 2 [10, 20, 30]
```

The in-order sequence is unchanged by a rotation (the tree is still a valid BST) while the height shrinks. An AVL tree applies one of four cases after an insertion: **Left-Left** (rotate right), **Right-Right** (rotate left), **Left-Right** (rotate left at the child, then right), **Right-Left** (mirror). You are rarely asked to code a full AVL tree in interviews; know the idea and the $O(\log n)$ guarantee.

> Python has no built-in BST. For "sorted collection" needs use a **sorted list with `bisect`**, or the third-party `sortedcontainers` library.

### 13.9 BST versus hash table

| Need | Hash set / dict | Balanced BST |
|---|---|---|
| lookup, insert, delete | $O(1)$ average | $O(\log n)$ |
| keep keys **sorted**, iterate in order | no | **yes** (in-order) |
| min / max | $O(n)$ | $O(\log n)$ |
| predecessor / successor, range queries ("all keys between a and b") | no | **yes** |
| worst case | $O(n)$ (many collisions) | $O(\log n)$ guaranteed |

---

## 14. Heaps and priority queues

### 14.1 The problem a heap solves

Sometimes you keep adding items and repeatedly need **the smallest** (or **largest**) one right now:

- an airport boarding line where business-class passengers go first (**priority queue**),
- a scheduler that always runs the most urgent task,
- "give me the 3rd largest number among a million" without sorting everything.

| Structure | find min | insert | remove min |
|---|---|---|---|
| unsorted list | $O(n)$ | $O(1)$ | $O(n)$ |
| sorted list | $O(1)$ | $O(n)$ | $O(1)$ (from the right end) |
| balanced BST | $O(\log n)$ | $O(\log n)$ | $O(\log n)$ |
| **heap** | **$O(1)$** | **$O(\log n)$** | **$O(\log n)$** |

A **priority queue** is the *abstract idea* ("the highest-priority element leaves first, not the oldest"); a **heap** is the standard *implementation*. People use the two words interchangeably.

### 14.2 What a heap is

A **heap** is a **complete binary tree** that satisfies the **heap property**:

- **Min-heap:** every node is **$\le$ both its children**, so the **smallest value is at the root**.
- **Max-heap:** every node is **$\ge$ both its children**, so the **largest value is at the root**.

```text
MIN-HEAP                                  MAX-HEAP
        2                                         12
      /   \                                     /    \
     5     3                                   9      10
    / \   / \                                 / \    /  \
   8   6 7   9                               4   8  7    3
```

Important points:
- The rule relates a node to its **children only**. There is **no order between siblings** and the heap is **not sorted** (a heap can only guarantee the extreme value at the top).
- The shape is always **complete** (filled level by level, left to right with no gaps). That is what lets us store it in a plain **array** without pointers.

Not a heap: the tree below breaks the heap property (parent 3 is larger than child 2 in a min-heap) and the second tree breaks completeness (a gap in the middle):

```text
   1                    1
  / \                  / \
 3   4                2   3
/                    /     \
2                   4       5          <- 4 is a left child but 3 has no left child: not complete
```

**Array layout** (0-based): for index $i$, **left child $= 2i+1$**, **right child $= 2i+2$**, **parent $= \lfloor (i-1)/2 \rfloor$**.

```text
min-heap above:   index :  0  1  2  3  4  5  6
                  value : [2, 5, 3, 8, 6, 7, 9]
children of index 1 (value 5): indices 3 and 4 (values 8 and 6)  -> both >= 5   OK
```

### 14.3 The operations

**Peek** the minimum: `a[0]`, $O(1)$.

**Push (insert): sift up.** Append the new value at the end (this keeps the tree complete), then while it is **smaller than its parent**, swap it with the parent. At worst it climbs one root-to-leaf path: $O(\log n)$.

```text
push 0 into [1, 2, 8, 3, 5]
append:       [1, 2, 8, 3, 5, 0]        0 is at index 5, parent index 2 holds 8  → 0 < 8, swap
              [1, 2, 0, 3, 5, 8]        0 is at index 2, parent index 0 holds 1 → 0 < 1, swap
              [0, 2, 1, 3, 5, 8]        reached the root: done
```

**Pop (extract min): sift down.** The minimum is the root. Remove it, move the **last element** into the root (keeps the shape complete), then while it is **larger than a child**, swap it with the **smaller child**. Also $O(\log n)$.

```text
pop from [0, 2, 1, 3, 5, 8]
return 0; move last element 8 to the root:   [8, 2, 1, 3, 5]
children of 8: 2 and 1 → smaller is 1, swap  [1, 2, 8, 3, 5]
index 2 has no children: done
```

**Why swap with the *smaller* child?** After the swap the smaller child becomes the parent of the other child, so it must be the smaller of the two to keep the property.

**Heapify (build a heap from an array): $O(n)$.** Start at the **last internal node** (index $\lfloor n/2 \rfloor - 1$) and **sift down** each node, going backwards to the root. Leaves are already valid heaps, so we skip them.

```text
heapify [5, 3, 8, 1, 2]   (n = 5, last internal index = 1)
i=1 (3): children 1, 2 → swap with 1       [5, 1, 8, 3, 2]
i=0 (5): children 1, 8 → swap with 1       [1, 5, 8, 3, 2]
          continue sinking 5 at index 1: children 3, 2 → swap with 2   [1, 2, 8, 3, 5]
```

**Why heapify is $O(n)$ and not $O(n \log n)$.** A node at height $h$ above the bottom leaves sifts down at most $h$ levels, and there are at most $\lceil n / 2^{h+1} \rceil$ nodes at height $h$ (half the nodes are leaves at $h=0$ doing $0$ work, a quarter at $h=1$ move $\le 1$ step, an eighth at $h=2$ move $\le 2$ steps):

$$\sum_{h=0}^{\lfloor \log_2 n \rfloor} \frac{n}{2^{h+1}} \cdot h \;<\; \frac{n}{2} \sum_{h=1}^{\infty} \frac{h}{2^h}$$

Using the series identity $S = \sum_{h=1}^{\infty} \frac{h}{2^h}$ (where $S - \frac{1}{2}S = \sum_{h=1}^{\infty} \frac{1}{2^h} = 1$, so $S = 2$), total sift work is bounded by $\frac{n}{2} \cdot 2 = n$, giving **$O(n)$** overall! Inserting the $n$ values **one by one** from top-down pushes instead costs $O(n \log n)$.

**Heap sort.** Heapify ($O(n)$), then pop the minimum $n$ times ($n \cdot O(\log n)$) into a result list: **$O(n \log n)$ time**. It can be done **in place** (see below) with $O(1)$ extra space by using a *max*-heap and repeatedly swapping the root to the end of the array.

### 14.4 A heap from scratch

```python
class MinHeap:
    def __init__(self, items=None):
        self.a = list(items) if items else []
        for i in range(len(self.a) // 2 - 1, -1, -1):      # heapify: sift down from the last internal node
            self._sift_down(i)

    def __len__(self):
        return len(self.a)

    def peek(self):
        if not self.a:
            raise IndexError("peek from empty heap")
        return self.a[0]

    def push(self, x):
        self.a.append(x)
        self._sift_up(len(self.a) - 1)

    def pop(self):
        if not self.a:
            raise IndexError("pop from empty heap")
        top = self.a[0]
        last = self.a.pop()
        if self.a:
            self.a[0] = last                  # move the last element to the root ...
            self._sift_down(0)                # ... and let it sink
        return top

    def _sift_up(self, i):
        a, x = self.a, self.a[i]
        while i > 0:
            parent = (i - 1) // 2
            if a[parent] <= x:
                break
            a[i] = a[parent]                  # pull the parent down
            i = parent
        a[i] = x

    def _sift_down(self, i):
        a, n, x = self.a, len(self.a), self.a[i]
        while True:
            left = 2 * i + 1
            if left >= n:
                break
            right = left + 1
            child = right if right < n and a[right] < a[left] else left     # the smaller child
            if a[child] >= x:
                break
            a[i] = a[child]                   # pull the smaller child up
            i = child
        a[i] = x

h = MinHeap([5, 3, 8, 1, 2])
print(h.a)                                    # [1, 2, 8, 3, 5]
h.push(0); print(h.a)                         # [0, 2, 1, 3, 5, 8]
print(h.pop(), h.a)                           # 0 [1, 2, 8, 3, 5]

import heapq
def is_heap(a):
    return all(a[(i - 1) // 2] <= a[i] for i in range(1, len(a)))
mine, ref = MinHeap(), []
for _ in range(1000):
    if ref and random.random() < 0.4:
        assert mine.pop() == heapq.heappop(ref)
    else:
        v = random.randint(0, 50); mine.push(v); heapq.heappush(ref, v)
    assert is_heap(mine.a) and len(mine) == len(ref)
    if ref:
        assert mine.peek() == ref[0]
print("MinHeap verified against heapq")

def heap_sort(arr):                            # simple version: O(n) extra space
    h = MinHeap(arr)
    return [h.pop() for _ in range(len(h))]

def heap_sort_inplace(a):                      # O(1) extra space: build a MAX-heap, then move the max to the end
    n = len(a)
    def sift(i, size):
        while True:
            left = 2 * i + 1
            if left >= size:
                return
            child = left + 1 if left + 1 < size and a[left + 1] > a[left] else left
            if a[child] <= a[i]:
                return
            a[i], a[child] = a[child], a[i]
            i = child
    for i in range(n // 2 - 1, -1, -1):
        sift(i, n)
    for end in range(n - 1, 0, -1):
        a[0], a[end] = a[end], a[0]            # the largest goes to its final place
        sift(0, end)                           # restore the heap on the shrunken front part
    return a

print(heap_sort([12, -4, 7, 0, 9, 3, 7]))     # [-4, 0, 3, 7, 7, 9, 12]
for _ in range(300):
    arr = [random.randint(-20, 20) for _ in range(random.randint(0, 12))]
    assert heap_sort(arr) == sorted(arr) == heap_sort_inplace(arr[:])
print("heap sort verified")
```

### 14.5 Python's `heapq` module

`heapq` works on a **plain list** and implements a **min-heap**.

| Function | Meaning | Time |
|---|---|---|
| `heapq.heapify(lst)` | turn a list into a heap **in place** | $O(n)$ |
| `heapq.heappush(h, x)` | insert | $O(\log n)$ |
| `heapq.heappop(h)` | remove and return the **smallest** | $O(\log n)$ |
| `h[0]` | peek at the smallest | $O(1)$ |
| `heapq.heappushpop(h, x)` | push `x`, then pop the smallest (faster than the two calls) | $O(\log n)$ |
| `heapq.heapreplace(h, x)` | pop the smallest, then push `x` | $O(\log n)$ |
| `heapq.nlargest(k, it)` / `nsmallest(k, it)` | the $k$ largest / smallest | $O(n \log k)$ |
| `len(h)` | size | $O(1)$ |

```python
import heapq
h = []
for x in [5, 3, 8, 1, 2]:
    heapq.heappush(h, x)
print(h[0], len(h))                  # 1 5          (the minimum is always h[0])
print(h)                             # a heap-ordered list, NOT sorted; e.g. [1, 2, 8, 5, 3]
print([heapq.heappop(h) for _ in range(len(h))])      # [1, 2, 3, 5, 8]  (pops come out sorted)

data = [-4, 12, 0, 7, 3, 9, 1]
heapq.heapify(data)                  # in place, O(n)
print(data[0], is_heap(data))        # -4 True
print(heapq.nlargest(2, data), heapq.nsmallest(2, data))   # [12, 9] [-4, 0]
print(heapq.heappushpop(data, 100), data[0])               # -4 0      (pushes 100, pops -4, the min is now 0)
```

> `h[0]` is the minimum, but `h[1]`, `h[2]`, ... are **not** the next smallest values. Do not index or print a heap expecting sorted order.

**Max-heap with `heapq`.** There is no max-heap, so **store negated values** and negate again when you pop.

```python
vals = [4, 9, 1, 7]
mh = [-v for v in vals]
heapq.heapify(mh)
print(-mh[0])                         # 9        (peek the maximum)
print(-heapq.heappop(mh))             # 9        (pop the maximum)
heapq.heappush(mh, -20)               # push 20 into the max-heap
print(-mh[0])                         # 20
```

**Heaps of tuples (key-value pairs).** Python compares tuples element by element, so a heap of `(priority, item)` pops the smallest priority first and carries the data with it.

```python
tasks = []
heapq.heappush(tasks, (3, "write report"))
heapq.heappush(tasks, (1, "fix bug"))
heapq.heappush(tasks, (2, "reply to email"))
while tasks:
    print(heapq.heappop(tasks))
# (1, 'fix bug')  (2, 'reply to email')  (3, 'write report')
```

If two priorities tie, Python compares the **second** element. If those items cannot be compared (dictionaries, custom objects), you get a `TypeError`. Add a unique **tie-breaker counter**:

```python
import itertools
counter = itertools.count()
pq = []
heapq.heappush(pq, (1, next(counter), {"job": "a"}))
heapq.heappush(pq, (1, next(counter), {"job": "b"}))      # same priority: the counter decides, dicts are never compared
print(heapq.heappop(pq)[2], heapq.heappop(pq)[2])         # {'job': 'a'} {'job': 'b'}  (first in, first out among ties)

try:
    bad = [(1, {"x": 1})]
    heapq.heappush(bad, (1, {"y": 2}))                    # tie on priority -> compares the dicts
except TypeError as e:
    print("TypeError:", e)       # '<' not supported between instances of 'dict' and 'dict'
```

**Frequency heap.** Combine `Counter` (§5.7) with a heap by pushing `(frequency, value)`; the smallest frequency sits on top.

### 14.6 Heap problems

#### Kth largest element in an array

**Problem.** Return the $k$-th largest value (counting duplicates). Example: `[3, 2, 1, 5, 6, 4]`, `k = 2` → `5`.

**Method 1 (sort).** `sorted(nums)[-k]`: $O(n \log n)$. Fine for small input, wasteful when $n$ is huge and $k$ is tiny.

**Method 2 (min-heap of size $k$).** Why a **min**-heap for $k$-th **largest**? Think of the heap as an exclusive club of the $k$ largest numbers seen so far: the root `h[0]` is the **weakest (smallest) member currently in the top $k$**—the cutoff bar! Whenever a new number beats the bar (or after pushing the $(k+1)$-th element and popping the weakest), the root shrinks the group back to the top $k$. At the end, the weakest of the top $k$ is literally the $k$-th largest overall.

```text
nums = [3, 2, 1, 5, 6, 4], k = 3
push 3 → [3]; push 2 → [2,3]; push 1 → [1,2,3]; push 5 → [1,2,3,5] → pop 1 → [2,3,5]
push 6 → pop 2 → [3,5,6];  push 4 → pop 3 → [4,5,6]       answer: root = 4 (3rd largest)
```

```python
def find_kth_largest(nums, k):
    h = []
    for x in nums:
        heapq.heappush(h, x)
        if len(h) > k:
            heapq.heappop(h)          # drop the smallest of the k+1 candidates
    return h[0]

print(find_kth_largest([3, 2, 1, 5, 6, 4], 2))             # 5
print(find_kth_largest([3, 2, 3, 1, 2, 4, 5, 5, 6], 4))    # 4
for _ in range(300):
    arr = [random.randint(-9, 9) for _ in range(random.randint(1, 12))]
    k = random.randint(1, len(arr))
    assert find_kth_largest(arr, k) == sorted(arr)[-k]
print("kth largest verified")
```

**Time** $O(n \log k)$, **space** $O(k)$. When $k \ll n$ (the fifth largest of ten million numbers) this is much cheaper than sorting. (`heapq.nlargest(k, nums)[-1]` does the same.)

#### Last stone weight

**Problem.** Repeatedly take the **two heaviest** stones $x \ge y$ and smash them: if $x = y$ both vanish, otherwise a stone of weight $x - y$ remains. Return the weight of the last stone (or 0).

**Idea.** "Repeatedly take the two largest" = a **max-heap** (negate values in `heapq`).

```text
[2, 7, 4, 1, 8, 1]
8,7 → 1: [2,4,1,1,1]    4,2 → 2: [2,1,1,1]    2,1 → 1: [1,1,1]    1,1 → gone: [1]   answer 1
```

```python
def last_stone_weight(stones):
    h = [-s for s in stones]                    # max-heap by negation
    heapq.heapify(h)
    while len(h) > 1:
        a = -heapq.heappop(h)                   # heaviest
        b = -heapq.heappop(h)                   # second heaviest
        if a != b:
            heapq.heappush(h, -(a - b))         # the remainder goes back
    return -h[0] if h else 0

print(last_stone_weight([2, 7, 4, 1, 8, 1]))    # 1
print(last_stone_weight([1, 1]))                # 0

def last_stone_sim(stones):                     # reference: re-sort every round
    s = sorted(stones)
    while len(s) > 1:
        a, b = s.pop(), s.pop()
        if a != b:
            s.append(a - b); s.sort()
    return s[0] if s else 0
for _ in range(300):
    arr = [random.randint(1, 12) for _ in range(random.randint(1, 8))]
    assert last_stone_weight(arr) == last_stone_sim(arr)
print("last stone weight verified")
```

$O(n \log n)$ (each stone is pushed/popped a bounded number of times). Re-sorting every round, as in the reference, would be $O(n^2 \log n)$.

#### Top K frequent elements

**Problem.** Return the $k$ most frequent values.

**Idea.** Count with `Counter`, then pick the $k$ largest counts. Either use `heapq.nlargest(k, ..., key=count.get)` or keep a min-heap of size $k$ of `(frequency, value)`.

```python
from collections import Counter

def top_k_frequent(nums, k):
    count = Counter(nums)
    return heapq.nlargest(k, count.keys(), key=count.get)

def top_k_frequent_heap(nums, k):
    h = []
    for val, freq in Counter(nums).items():
        heapq.heappush(h, (freq, val))
        if len(h) > k:
            heapq.heappop(h)                    # drop the least frequent of the k+1
    return [val for freq, val in h]

print(sorted(top_k_frequent([1, 1, 1, 2, 2, 3], 2)), sorted(top_k_frequent_heap([1, 1, 1, 2, 2, 3], 2)))   # [1, 2] [1, 2]
for _ in range(300):
    arr = [random.randint(0, 5) for _ in range(random.randint(1, 15))]
    k = random.randint(1, len(set(arr)))
    c = Counter(arr)
    best = sorted(c.values(), reverse=True)[:k]            # ties make the exact values ambiguous, so compare frequencies
    for result in (top_k_frequent(arr, k), top_k_frequent_heap(arr, k)):
        assert len(result) == k and sorted((c[v] for v in result), reverse=True) == best
print("top k frequent verified")
```

$O(n + m \log k)$ for $m$ distinct values.

#### Bonus: merge $k$ sorted lists

A heap of the **current front element of each list** always knows the next smallest overall value.

```python
def merge_k_sorted(lists):
    h = [(lst[0], i, 0) for i, lst in enumerate(lists) if lst]     # (value, which list, index in it)
    heapq.heapify(h)
    out = []
    while h:
        val, i, j = heapq.heappop(h)
        out.append(val)
        if j + 1 < len(lists[i]):
            heapq.heappush(h, (lists[i][j + 1], i, j + 1))       # next element from the same list
    return out

print(merge_k_sorted([[1, 4, 7], [2, 5], [0, 9]]))               # [0, 1, 2, 4, 5, 7, 9]
for _ in range(200):
    ls = [sorted(random.randint(0, 20) for _ in range(random.randint(0, 5))) for _ in range(random.randint(0, 5))]
    assert merge_k_sorted(ls) == sorted(x for l in ls for x in l)
print("merge k lists verified")
```

$O(N \log k)$ for $N$ total elements.

### 14.7 Heap versus BST versus sorted list

| | Heap | Balanced BST | Sorted array |
|---|---|---|---|
| min (or max) | $O(1)$ | $O(\log n)$ | $O(1)$ |
| insert | $O(\log n)$ | $O(\log n)$ | $O(n)$ |
| remove the min | $O(\log n)$ | $O(\log n)$ | $O(n)$ (front) |
| search a specific value | $O(n)$ | $O(\log n)$ | $O(\log n)$ |
| sorted iteration | pop repeatedly | in-order walk | direct |
| build from $n$ values | $O(n)$ | $O(n \log n)$ | $O(n \log n)$ |

Use a heap when you only ever need the **extreme** element.

---

## 15. Complexity summary

### 15.1 Data structure operations (average / typical case)

| Structure | Access by index | Search | Insert | Delete | Notes |
|---|---|---|---|---|---|
| Array / Python `list` | $O(1)$ | $O(n)$ | end: amortized $O(1)$; middle: $O(n)$ | end: $O(1)$; middle: $O(n)$ | `pop(0)` and `insert(0, x)` are $O(n)$ |
| Tuple / string | $O(1)$ | $O(n)$ | $O(n)$ (new object) | $O(n)$ (new object) | immutable |
| Singly linked list | $O(n)$ | $O(n)$ | head: $O(1)$; after a known node: $O(1)$; at index: $O(n)$ | same | tail insert $O(1)$ only with a tail pointer |
| Doubly linked list | $O(n)$ | $O(n)$ | both ends $O(1)$ | known node $O(1)$ | |
| Stack (list) | top only | $O(n)$ | push $O(1)$ | pop $O(1)$ | |
| Queue (`deque`) | ends only | $O(n)$ | enqueue $O(1)$ | dequeue $O(1)$ | `deque` index in the middle is $O(n)$ |
| Hash set / dict | n/a | **$O(1)$ avg** ($O(n)$ worst) | $O(1)$ avg | $O(1)$ avg | unordered (dict keeps insertion order) |
| Binary tree (unordered) | n/a | $O(n)$ | $O(n)$ to place | $O(n)$ | traversals are $O(n)$ |
| BST, balanced | n/a | $O(\log n)$ | $O(\log n)$ | $O(\log n)$ | in-order = sorted |
| BST, skewed | n/a | $O(n)$ | $O(n)$ | $O(n)$ | height $n$ |
| Heap | n/a | $O(n)$ | $O(\log n)$ | pop-min $O(\log n)$ | peek $O(1)$, build $O(n)$ |

### 15.2 Space

| Structure | Space |
|---|---|
| list, tuple, string, set, dict, stack, queue, tree, heap holding $n$ items | $O(n)$ |
| recursion (DFS) on a tree of height $h$ | $O(h)$ stack frames |
| BFS on a tree | $O(\text{max width})$ |
| two-pointer / in-place linked-list techniques | $O(1)$ extra |

### 15.3 Technique costs

| Technique | Time | Extra space |
|---|---|---|
| prefix sum (build / range query) | $O(n)$ / $O(1)$ | $O(n)$ |
| two pointers on a sorted array | $O(n)$ | $O(1)$ |
| sliding window | $O(n)$ | $O(k)$ or $O(1)$ |
| fast and slow pointers (middle / cycle) | $O(n)$ | $O(1)$ |
| monotonic stack | $O(n)$ (each element pushed and popped once) | $O(n)$ |
| BFS / DFS on a tree | $O(n)$ | $O(w)$ / $O(h)$ |
| top-$k$ with a size-$k$ heap | $O(n \log k)$ | $O(k)$ |
| heap sort | $O(n \log n)$ | $O(1)$ in place |

---

## 16. Choosing the right data structure

| If you need to... | Use | Why |
|---|---|---|
| read or write by position | `list` | $O(1)$ index |
| a fixed collection that must not change, or a dict key | `tuple` | immutable, hashable |
| text | `str` | immutable sequence; build big strings with `"".join` |
| check "have I seen this?", remove duplicates, set algebra | `set` | $O(1)$ membership |
| count things, map a key to a value, group items | `dict` / `Counter` / `defaultdict` | $O(1)$ average |
| undo / back, nesting and matching, DFS, "most recent first" | **stack** (`list`) | LIFO |
| process in arrival order, BFS, buffering | **queue** (`deque`) | FIFO with $O(1)$ at both ends |
| frequent insert/delete at a position you already hold, no random access | linked list | $O(1)$ relinking |
| cache with eviction (LRU) | dict + doubly linked list | $O(1)$ lookup and $O(1)$ reorder |
| hierarchical data | tree | natural shape |
| ordered data with fast search, insert, delete, range queries | balanced BST | $O(\log n)$, sorted order |
| repeatedly take the min or max, top $k$, scheduling by priority | **heap** (`heapq`) | $O(\log n)$ push/pop, $O(1)$ peek |

**A quick algorithm for deciding:** (1) what are the operations I need most? (2) which structure makes exactly those $O(1)$ or $O(\log n)$? (3) can I afford its memory?

---

## 17. Cheat sheet

### 17.1 Python idioms

```py
a[::-1]                       # reversed copy              a[:] / a.copy()   # shallow copy
a, b = b, a                   # swap                        enumerate(a)      # (index, value)
"".join(parts)                # build a string              s.split()         # words, any whitespace
sorted(a, key=lambda x: ...)  # sort by a key               Counter(a)        # frequencies
d.get(k, 0)                   # safe lookup                 set(a)            # unique values
for i, j in zip(a, b): ...    # walk two lists together     [[0]*c for _ in range(r)]   # a 2-D grid
```

### 17.2 Pointer and window templates

```py
# two pointers, opposite ends (sorted array / palindrome)
i, j = 0, len(a) - 1
while i < j:
    ...                                  # move i right or j left according to a condition

# read/write pointer (in-place filtering)
w = 0
for x in a:
    if keep(x):
        a[w] = x; w += 1

# variable sliding window
left = 0
for right, x in enumerate(a):
    add(x)
    while invalid():
        remove(a[left]); left += 1
    best = max(best, right - left + 1)

# linked list: dummy head, fast/slow, reverse
dummy = ListNode(0, head)
slow = fast = head
while fast and fast.next:
    slow, fast = slow.next, fast.next.next
prev, cur = None, head
while cur:
    cur.next, prev, cur = prev, cur, cur.next      # one-line reverse step
```

### 17.3 Stack / queue / tree / heap templates

```py
# monotonic stack: next greater element (scan from the right)
for i in range(n - 1, -1, -1):
    while stack and stack[-1] <= a[i]:
        stack.pop()
    ans[i] = stack[-1] if stack else -1
    stack.append(a[i])

# BFS by levels
q = deque([root])
while q:
    for _ in range(len(q)):          # exactly one level
        node = q.popleft()
        ...                          # process; enqueue children

# DFS recursion
def dfs(node):
    if node is None:                 # base case first
        return ...
    return combine(dfs(node.left), dfs(node.right))

# BST: go left if smaller, right if larger
# heap: heapq.heappush / heappop; max-heap = push negatives; keep size k to track top k
```

### 17.4 Frequent mistakes

- Using `b = a` and expecting a copy (aliasing); `[[0]*n]*m` sharing rows.
- Writing `cur + 1` to move in a linked list instead of `cur = cur.next`; moving `head` itself and losing the list.
- Rewiring in the wrong order and losing the rest of the list (save `nxt = cur.next` first).
- Forgetting `None` checks: `fast.next.next` when `fast.next` may be `None`.
- Forgetting `rear = None` after the queue becomes empty; calling `pop()` / `[-1]` on an empty list.
- `list.pop(0)` or `insert(0, x)` inside a loop ($O(n^2)$); use `deque`.
- Using a `list`/`dict` as a dictionary key or set element (unhashable).
- Checking a BST only against direct children instead of the full ancestor range.
- Checking balance only at the root instead of every node.
- Assuming a heap list is sorted (only `h[0]` is meaningful).
- `{}` is an empty **dict**, not an empty set.
- Mixing up **depth/height in nodes vs edges**.

---

## 18. Practice problems with solutions

### 18.1 Concept questions

**Q1. Why is `list.append` amortized $O(1)$ but `list.insert(0, x)` $O(n)$?**
Appending uses spare capacity at the end; the rare resize copies all elements but is spread over many appends. Inserting at the front shifts every existing element one place right.

**Q2. When would you choose a linked list over an array?**
When you do many insertions/deletions at the front or at positions you already hold references to, and you do not need random access. In Python a `deque` is usually the practical choice.

**Q3. Why can a list not be a dictionary key but a tuple can?**
Keys must be hashable; the hash must never change. A list is mutable (its contents, hence its hash, could change), a tuple of hashable items is not.

**Q4. What is a hash collision and how can it be handled?**
Two keys map to the same bucket. Separate chaining stores a small list per bucket; linear probing places the key in the next free slot (using tombstones when deleting).

**Q5. Why are hash operations only $O(1)$ on *average*?**
A bad hash function or an overloaded table puts many keys in the same bucket, making lookups scan a long chain: $O(n)$. Good hashing and resizing keep chains short.

**Q6. Why must a stack's `pop` and a queue's `dequeue` be $O(1)$?**
That is what makes them useful building blocks; if each took $O(n)$, algorithms built on them (DFS, BFS, monotonic stack) would degrade to $O(n^2)$.

**Q7. How do fast and slow pointers find the middle of a linked list, and how do they detect a cycle?**
Slow moves 1 step, fast 2. When fast reaches the end, slow is at the middle. In a cycle fast eventually laps slow and the two pointers meet.

**Q8. What is the difference between a full, complete and perfect binary tree?**
Full: every node has 0 or 2 children. Complete: all levels full except possibly the last, which is filled left to right. Perfect: all internal nodes have 2 children and all leaves are on the same level.

**Q9. What does an in-order traversal of a BST produce, and why?**
The values in ascending order: everything in the left subtree is smaller, then the node, then everything in the right subtree is larger, recursively.

**Q10. A BST has height $n$. How could that happen and what is the remedy?**
Inserting already-sorted data makes it a chain. Use a self-balancing tree (AVL, red-black) or a different structure (a sorted list with `bisect`, or a hash/heap if ordering is not needed).

**Q11. DFS vs BFS: which data structure does each use and when would you pick each?**
DFS uses a stack (or recursion): path problems, tree recursion. BFS uses a queue: level-by-level processing and shortest paths in unweighted graphs.

**Q12. Why is building a heap from $n$ items $O(n)$ but pushing $n$ items one by one $O(n \log n)$?**
`heapify` sifts down only the internal nodes, and most nodes are near the bottom where the sift is short. $n$ separate pushes may each sift up $\log n$ levels.

**Q13. Why does a heap not support efficient search?**
It only orders parent against child, not siblings. A value could be in either subtree, so searching is $O(n)$.

### 18.2 Coding problems

**P1. Contains duplicate.** Does the array contain any value twice?

**Idea.** Sets store unique values only, so any duplicate shrinks `len(set(nums))` below `len(nums)`.

```python
def contains_duplicate(nums):
    return len(set(nums)) != len(nums)

print(contains_duplicate([1, 2, 3, 1]), contains_duplicate([1, 2, 3, 4]))       # True False
```

**Complexity.** Time $O(n)$ average, space $O(n)$ (note: an early-exit loop `if x in seen: return True` uses less work when a duplicate appears near the start).

**P2. Move zeroes.** Move all zeros to the end in place, keeping the order of the other elements. *(write pointer)*

**Idea.** Compact all non-zero elements to the front using write pointer `w`, preserving their relative order, then fill the remaining `len(nums) - w` slots with `0`.

```python
def move_zeroes(nums):
    w = 0                                   # index where the next non-zero belongs
    for x in nums:
        if x != 0:
            nums[w] = x
            w += 1
    for i in range(w, len(nums)):           # zero out the leftover tail
        nums[i] = 0
    return nums

print(move_zeroes([0, 1, 0, 3, 12]))                    # [1, 3, 12, 0, 0]
for _ in range(200):
    arr = [random.choice([0, 0, 1, 2, 3]) for _ in range(random.randint(0, 10))]
    assert move_zeroes(arr[:]) == [x for x in arr if x] + [0] * arr.count(0)
```

**Trace (`[0, 1, 0, 3, 12]`):** non-zeros written at `0, 1, 2` -> `[1, 3, 12, ...]`, `w = 3`; slots `3, 4` set to `0` -> `[1, 3, 12, 0, 0]`.
**Complexity.** Time $O(n)$, space $O(1)$.

**P3. Daily temperatures.** For each day, how many days until a **warmer** temperature (0 if never)? *(monotonic stack of indices)*

**Idea.** Keep a decreasing stack of **indices** of colder days still waiting for a warmer day. When a warmer temperature `t` arrives at index `i`, pop every stacked day `j` colder than `t` and set its wait to `i - j`.

```python
def daily_temperatures(temps):
    ans = [0] * len(temps)
    stack = []                                   # indices with monotonically decreasing temps
    for i, t in enumerate(temps):
        while stack and temps[stack[-1]] < t:    # strictly warmer day resolves waiting indices
            j = stack.pop()
            ans[j] = i - j
        stack.append(i)
    return ans

print(daily_temperatures([73, 74, 75, 71, 69, 72, 76, 73]))     # [1, 1, 4, 2, 1, 1, 0, 0]
for _ in range(300):
    ts = [random.randint(60, 70) for _ in range(random.randint(0, 10))]
    brute = [next((k - i for k in range(i + 1, len(ts)) if ts[k] > ts[i]), 0) for i in range(len(ts))]
    assert daily_temperatures(ts) == brute
print("daily temperatures verified")
```

**Trace:** `i=0 (73)` waits -> `i=1 (74)` resolves `0` (`1-0=1`) -> `i=2 (75)` resolves `1` (`2-1=1`) -> `71, 69` stack up -> `i=5 (72)` resolves `4` (`69`) and stays -> `i=6 (76)` resolves `5, 3, 2`!
**Complexity.** Time $O(n)$ (each index is pushed and popped at most once), space $O(n)$.

**P4. Invert a binary tree.** Swap the left and right child of every node.

**Idea.** Recursively invert both subtrees and swap `root.left` and `root.right` simultaneously via tuple unpacking (important: sequential assignment `root.left = invert(root.right); root.right = invert(root.left)` would lose the original `root.left`!).

```python
def invert_tree(root):
    if root is None:
        return None
    root.left, root.right = invert_tree(root.right), invert_tree(root.left)
    return root

for _ in range(200):
    tr = random_tree()
    expected = serialize(mirror_copy(tr))
    assert serialize(invert_tree(tr)) == expected
print("invert verified")
```

**Complexity.** Time $O(n)$, space $O(h)$ recursion stack.

**P5. Lowest common ancestor in a BST.** The lowest node that has both `p` and `q` in its subtree. *(use the BST property)*

**Idea.** If both values are smaller than the node, the LCA must lie in the left subtree; if both are larger, go right. The **first** node where `p` and `q` split to different sides (or equals one of them) is the LCA.

```python
def lca_bst(root, p, q):
    while root:
        if p < root.val and q < root.val:        # both strictly left
            root = root.left
        elif p > root.val and q > root.val:      # both strictly right
            root = root.right
        else:                                    # split point (or root.val == p or q)
            return root
    return None

bst = build_tree([6, 2, 8, 0, 4, 7, 9, None, None, 3, 5])
print(lca_bst(bst, 2, 8).val, lca_bst(bst, 2, 4).val, lca_bst(bst, 3, 5).val)    # 6 2 4

def path_to(root, v):
    p = []
    while root:
        p.append(root.val)
        if v == root.val:
            break
        root = root.left if v < root.val else root.right
    return p
for _ in range(200):
    vals = random.sample(range(30), random.randint(2, 12))
    root = None
    for v in vals:
        root = insert_bst(root, v)
    a, b = random.sample(vals, 2)
    pa, pb = path_to(root, a), path_to(root, b)
    common = [x for x, y in zip(pa, pb) if x == y][-1]
    assert lca_bst(root, a, b).val == common
print("LCA verified")
```

**Trace (`p=3, q=5` on `6`):** `3, 5 < 6 -> go left to 2`; `3, 5 > 2 -> go right to 4`; `3 < 4 < 5` splits -> return `4`.
**Complexity.** Time $O(h)$ (from $O(\log n)$ balanced to $O(n)$ skewed), space $O(1)$ iterative.

**P6. LRU cache (capstone: hash map + doubly linked list).** Design a cache with capacity `cap`: `get(key)` returns the value (or $-1$) and marks it **most recently used**; `put(key, value)` inserts or updates, and when full evicts the **least recently used** key. Both operations must be $O(1)$.

**Idea.** A dict gives $O(1)$ lookup from key to **node**. A doubly linked list keeps nodes ordered from most recently used (`head.next`) to least recently used (`tail.prev`); moving or removing a node needs only the node itself ($O(1)$ in a doubly linked list). Dummy `head` and `tail` sentinels eliminate empty-list / boundary checks.

```text
head (MRU end) ◄═► [key=3, val=3] ◄═► [key=1, val=1] ◄═► tail (LRU end)
  new/accessed nodes attach right after head; eviction removes tail.prev
```

```python
class LRUCache:
    class _Node:
        def __init__(self, key=0, val=0):
            self.key, self.val = key, val
            self.prev = self.next = None

    def __init__(self, capacity):
        self.cap = capacity
        self.map = {}
        self.head, self.tail = self._Node(), self._Node()     # sentinel endpoints
        self.head.next, self.tail.prev = self.tail, self.head

    def _remove(self, node):
        node.prev.next, node.next.prev = node.next, node.prev

    def _add_front(self, node):
        node.next, node.prev = self.head.next, self.head
        self.head.next.prev = node
        self.head.next = node

    def get(self, key):
        if key not in self.map:
            return -1
        node = self.map[key]
        self._remove(node)
        self._add_front(node)                  # move to MRU position
        return node.val

    def put(self, key, value):
        if key in self.map:
            node = self.map[key]
            node.val = value
            self._remove(node)
            self._add_front(node)
            return
        if len(self.map) == self.cap:
            lru = self.tail.prev               # evict least recently used (closest to tail)
            self._remove(lru)
            del self.map[lru.key]
        node = self._Node(key, value)
        self.map[key] = node
        self._add_front(node)

c = LRUCache(2)
c.put(1, 1); c.put(2, 2)
print(c.get(1))                  # 1
c.put(3, 3)                      # evicts key 2
print(c.get(2), c.get(3))        # -1 3
c.put(4, 4)                      # evicts key 1
print(c.get(1), c.get(3), c.get(4))     # -1 3 4

from collections import OrderedDict
class RefLRU:
    def __init__(self, cap): self.cap, self.d = cap, OrderedDict()
    def get(self, k):
        if k not in self.d: return -1
        self.d.move_to_end(k); return self.d[k]
    def put(self, k, v):
        if k in self.d: self.d.move_to_end(k)
        self.d[k] = v
        if len(self.d) > self.cap: self.d.popitem(last=False)
for _ in range(100):
    cap = random.randint(1, 4)
    mine, ref = LRUCache(cap), RefLRU(cap)
    for _ in range(100):
        k = random.randint(0, 6)
        if random.random() < 0.5:
            v = random.randint(0, 99); mine.put(k, v); ref.put(k, v)
        else:
            assert mine.get(k) == ref.get(k)
print("LRU cache verified")
```

**Complexity.** Time $O(1)$ per `get` and `put`, space $O(\text{capacity})$.

### 18.3 Extra problems with solutions

#### Arrays, strings and hashing

**E1. Product of Array Except Self (LeetCode 238).** Return `ans` where `ans[i]` is the product of all elements except `nums[i]`, without division and in $O(1)$ extra space (beyond `ans`).
**Idea.** Pass 1 stores the product of everything to the **left** of `i` in `ans[i]`; Pass 2 walks backwards carrying a running `suffix` product of everything to the **right** of `i` and multiplies it in. (Works even when zeros exist.)

```python
def product_except_self(nums):
    n = len(nums)
    ans = [1] * n
    prefix = 1
    for i in range(n):
        ans[i] = prefix                      # product of nums[0..i-1]
        prefix *= nums[i]
    suffix = 1
    for i in range(n - 1, -1, -1):
        ans[i] *= suffix                     # multiply by product of nums[i+1..n-1]
        suffix *= nums[i]
    return ans

import math
print(product_except_self([1, 2, 3, 4]), product_except_self([-1, 1, 0, -3, 3]))
# [24, 12, 8, 6] [0, 0, 9, 0, 0]
for _ in range(200):
    arr = [random.randint(-4, 4) for _ in range(random.randint(2, 7))]
    exp = [math.prod(arr[j] for j in range(len(arr)) if j != i) for i in range(len(arr))]
    assert product_except_self(arr) == exp
```

**Complexity.** Time $O(n)$, extra space $O(1)$ excluding output.

**E2. Valid Sudoku (LeetCode 36).** Check whether a partially filled $9 \times 9$ Sudoku board has any duplicate digit `'1'..'9'` in any row, column, or $3 \times 3$ box.
**Idea.** Keep 9 sets each for rows, columns, and boxes; cell `(r, c)` belongs to box `(r // 3) * 3 + (c // 3)`.

```python
def is_valid_sudoku(board):
    rows = [set() for _ in range(9)]
    cols = [set() for _ in range(9)]
    boxes = [set() for _ in range(9)]
    for r in range(9):
        for c in range(9):
            ch = board[r][c]
            if ch == ".":
                continue
            b = (r // 3) * 3 + (c // 3)
            if ch in rows[r] or ch in cols[c] or ch in boxes[b]:
                return False
            rows[r].add(ch); cols[c].add(ch); boxes[b].add(ch)
    return True

sudoku = [
    list("53..7...."), list("6..195..."), list(".98....6."),
    list("8...6...3"), list("4..8.3..1"), list("7...2...6"),
    list(".6....28."), list("...419..5"), list("....8..79"),
]
print(is_valid_sudoku(sudoku))               # True
sudoku_bad = [r[:] for r in sudoku]; sudoku_bad[0][0] = "8"
print(is_valid_sudoku(sudoku_bad))           # False (two 8s in col 0 and box 0)
```

**Complexity.** Time $O(1)$ ($9 \times 9$ fixed), space $O(1)$.

**E3. Longest Consecutive Sequence (LeetCode 128).** Find the length of the longest consecutive integer sequence in an unsorted array in $O(n)$ time.
**Idea.** Put all values in a set `s`. Only start counting upward from `x` when `x - 1 not in s` (i.e. `x` is the true start of its streak). Each element enters the `while` loop at most once across the entire run.

```python
def longest_consecutive(nums):
    s = set(nums)
    best = 0
    for x in s:
        if x - 1 not in s:                   # start only at sequence beginnings
            cur = x
            while cur + 1 in s:
                cur += 1
            best = max(best, cur - x + 1)
    return best

print(longest_consecutive([100, 4, 200, 1, 3, 2]))        # 4 ([1, 2, 3, 4])
for _ in range(200):
    arr = [random.randint(-5, 10) for _ in range(random.randint(0, 12))]
    u = sorted(set(arr))
    brute = cur = 0
    for i, v in enumerate(u):
        cur = cur + 1 if i > 0 and v == u[i - 1] + 1 else 1
        brute = max(brute, cur)
    assert longest_consecutive(arr) == brute
```

**Complexity.** Time $O(n)$, space $O(n)$.

**E4. Subarray Sum Equals K (LeetCode 560).** Count contiguous subarrays summing to `k` (array may have negatives, so sliding window fails).
**Idea.** Subarray `(i, j]` sums to `k` iff `prefix[j] - prefix[i] == k`, i.e., `prefix[i] == prefix[j] - k`. Store frequencies of earlier prefix sums in a dict, initialized with `{0: 1}` for subarrays starting at index `0`.

```python
def subarray_sum(nums, k):
    count = defaultdict(int)
    count[0] = 1                             # empty prefix (handles subarrays from index 0)
    pref = ans = 0
    for x in nums:
        pref += x
        ans += count[pref - k]               # number of earlier splits giving sum k
        count[pref] += 1
    return ans

print(subarray_sum([1, 1, 1], 2), subarray_sum([1, -1, 0], 0))     # 2 3
for _ in range(300):
    arr = [random.randint(-3, 3) for _ in range(random.randint(0, 9))]
    k = random.randint(-4, 4)
    brute = sum(sum(arr[i:j]) == k for i in range(len(arr)) for j in range(i + 1, len(arr) + 1))
    assert subarray_sum(arr, k) == brute
```

**Complexity.** Time $O(n)$, space $O(n)$.

**E5. Minimum Window Substring (LeetCode 76).** Return the shortest substring of `s` containing every character of `t` (with multiplicities), or `""`.
**Idea.** Maintain `need = Counter(t)` and `missing = len(t)`. Expand `right` (decreasing `missing` when a needed char drops from positive count). Once `missing == 0`, shrink `left` as far as possible while keeping all required chars inside `[left, right]`, updating the shortest window.

```python
def min_window(s, t):
    if not t or len(s) < len(t):
        return ""
    need = Counter(t)
    missing = len(t)
    left = best_l = 0
    best_len = float("inf")
    for right, ch in enumerate(s):
        if need[ch] > 0:
            missing -= 1
        need[ch] -= 1                        # negative means surplus or irrelevant char
        while missing == 0:
            if right - left + 1 < best_len:
                best_len, best_l = right - left + 1, left
            out = s[left]
            need[out] += 1
            if need[out] > 0:                # removing a mandatory char breaks validity
                missing += 1
            left += 1
    return "" if best_len == float("inf") else s[best_l:best_l + best_len]

print(min_window("ADOBECODEBANC", "ABC"))    # BANC
for _ in range(300):
    s = "".join(random.choice("abca") for _ in range(random.randint(0, 9)))
    t = "".join(random.choice("abc") for _ in range(random.randint(1, 3)))
    cands = [s[i:j] for i in range(len(s)) for j in range(i + 1, len(s) + 1)
             if Counter(t) <= Counter(s[i:j])]
    exp = min(cands, key=len) if cands else ""
    got = min_window(s, t)
    assert len(got) == len(exp) and (not got or Counter(t) <= Counter(got))
```

**Complexity.** Time $O(|s| + |t|)$, space $O(|s| + |t|)$.

#### Linked lists

**E6. Reverse Nodes in k-Group (LeetCode 25).** Reverse nodes $k$ at a time; leave any final group shorter than $k$ untouched.
**Idea.** Use `dummy` and `group_prev`. Walk `k` steps to find `kth` (stop if fewer than `k` nodes remain). Reverse `[group_prev.next .. kth]` starting with `prev = kth.next` so the reversed tail connects straight to the next group, then update `group_prev`.

```python
def reverse_k_group(head, k):
    dummy = ListNode(0, head)
    group_prev = dummy
    while True:
        kth = group_prev
        for _ in range(k):
            kth = kth.next
            if kth is None:                  # fewer than k nodes left -> keep original order
                return dummy.next
        group_next = kth.next
        prev, cur = group_next, group_prev.next
        while cur is not group_next:         # standard in-place reversal for this group
            nxt = cur.next
            cur.next = prev
            prev = cur
            cur = nxt
        new_tail = group_prev.next           # old first node is now the tail of the group
        group_prev.next = kth
        group_prev = new_tail

display(reverse_k_group(build_list([1, 2, 3, 4, 5]), 2))   # 2 -> 1 -> 4 -> 3 -> 5 -> None
for _ in range(200):
    arr = list(range(random.randint(0, 10)))
    k = random.randint(1, 5)
    exp = [x for i in range(0, len(arr), k)
           for x in (arr[i:i+k][::-1] if i + k <= len(arr) else arr[i:i+k])]
    assert to_list(reverse_k_group(build_list(arr), k)) == exp
```

**Complexity.** Time $O(n)$, space $O(1)$.

**E7. Reorder List (LeetCode 143).** Reorder `L0 -> L1 -> ... -> Ln` into `L0 -> Ln -> L1 -> Ln-1 -> ...`.
**Idea.** Combine three patterns: (1) find the first middle using `fast = head.next`, (2) split and reverse the second half, (3) interleave the two halves node by node.

```python
def reorder_list(head):
    if head is None or head.next is None:
        return head
    slow, fast = head, head.next
    while fast and fast.next:
        slow, fast = slow.next, fast.next.next
    second = reverse_list(slow.next)
    slow.next = None                         # cut first half cleanly
    first = head
    while second:
        t1, t2 = first.next, second.next
        first.next = second
        second.next = t1
        first, second = t1, t2
    return head

display(reorder_list(build_list([1, 2, 3, 4, 5])))         # 1 -> 5 -> 2 -> 4 -> 3 -> None
for _ in range(200):
    arr = list(range(random.randint(0, 9)))
    exp, l, r = [], 0, len(arr) - 1
    while l <= r:
        exp.append(arr[l])
        if l != r:
            exp.append(arr[r])
        l += 1; r -= 1
    assert to_list(reorder_list(build_list(arr))) == exp
```

**Complexity.** Time $O(n)$, space $O(1)$.

**E8. Copy List with Random Pointer (LeetCode 138).** Deep copy a list where each node also has an arbitrary `random` pointer.
**Idea.** Keep a map `copy = {None: None}` mapping each original node to its new clone. Pass 1 allocates clones; Pass 2 wires `.next` and `.random` via `copy`.

```python
class RNode:
    def __init__(self, val, next=None, random=None):
        self.val, self.next, self.random = val, next, random

def copy_random_list(head):
    copy = {None: None}
    cur = head
    while cur:
        copy[cur] = RNode(cur.val)
        cur = cur.next
    cur = head
    while cur:
        copy[cur].next = copy[cur.next]
        copy[cur].random = copy[cur.random]
        cur = cur.next
    return copy[head]

r1, r2 = RNode(7), RNode(13)
r1.next = r2; r2.random = r1; r1.random = r2
rc = copy_random_list(r1)
assert rc is not r1 and rc.next is not r2 and rc.random.val == 13 and rc.next.random is rc
print("copy random list verified:", rc.val, rc.next.random.val)   # 7 7
```

**Complexity.** Time $O(n)$, space $O(n)$ for the map (an $O(1)$-extra-space trick weaves clones between original nodes `old -> copy -> old2` and splits them afterwards).

**E9. Swap Nodes in Pairs (LeetCode 24).** Swap every two adjacent nodes without modifying values.
**Idea.** Use `dummy` and `prev`; while two nodes `a = prev.next`, `b = a.next` exist ahead, relink `prev -> b -> a -> b.next` and advance `prev = a`.

```python
def swap_pairs(head):
    dummy = ListNode(0, head)
    prev = dummy
    while prev.next and prev.next.next:
        a, b = prev.next, prev.next.next
        prev.next = b
        a.next = b.next
        b.next = a
        prev = a
    return dummy.next

display(swap_pairs(build_list([1, 2, 3, 4, 5])))           # 2 -> 1 -> 4 -> 3 -> 5 -> None
assert to_list(swap_pairs(build_list([1, 2, 3, 4]))) == [2, 1, 4, 3]
```

**Complexity.** Time $O(n)$, space $O(1)$.

#### Stacks and queues

**E10. Evaluate Reverse Polish Notation (LeetCode 150).** Evaluate postfix expressions (`["2","1","+","3","*"] -> 9`).
**Idea.** Push numbers onto a stack; on an operator, pop right operand `b` then left operand `a` (order matters for `-` and `/`), and use `int(a / b)` so division truncates toward zero.

```python
def eval_rpn(tokens):
    stack = []
    for tok in tokens:
        if tok in {"+", "-", "*", "/"}:
            b, a = stack.pop(), stack.pop()
            if tok == "+": stack.append(a + b)
            elif tok == "-": stack.append(a - b)
            elif tok == "*": stack.append(a * b)
            else: stack.append(int(a / b))   # truncates toward zero (unlike // on negatives)
        else:
            stack.append(int(tok))
    return stack[0]

print(eval_rpn(["2", "1", "+", "3", "*"]), eval_rpn(["10", "6", "-9", "3", "/", "-", "*"]))  # 9 90
assert eval_rpn(["4", "13", "5", "/", "+"]) == 6
```

**Complexity.** Time $O(n)$, space $O(n)$.

**E11. Largest Rectangle in Histogram (LeetCode 84).** Find the largest rectangular area under bar heights.
**Idea.** Keep a monotonic **increasing** stack of `(start_idx, height)`. When a shorter bar `h` arrives at `i`, every taller bar popped can extend no further right—pop `(idx, ht)`, measure `ht * (i - idx)`, and inherit `idx` as the leftmost start where the new shorter bar `h` can also reach! Appending a sentinel `0` at the end flushes remaining bars.

```python
def largest_rectangle(heights):
    stack, best = [], 0                      # (leftmost_start_idx, bar_height)
    for i, h in enumerate(heights + [0]):    # sentinel 0 forces final flush
        start = i
        while stack and stack[-1][1] > h:
            idx, ht = stack.pop()
            best = max(best, ht * (i - idx))
            start = idx                      # h can extend left all the way to idx
        stack.append((start, h))
    return best

print(largest_rectangle([2, 1, 5, 6, 2, 3]))               # 10 (5 and 6 give 2 * 5)
for _ in range(300):
    hs = [random.randint(0, 8) for _ in range(random.randint(1, 9))]
    brute = max(min(hs[i:j]) * (j - i) for i in range(len(hs)) for j in range(i + 1, len(hs) + 1))
    assert largest_rectangle(hs) == brute
```

**Complexity.** Time $O(n)$ (each bar pushed and popped once), space $O(n)$.

**E12. Sliding Window Maximum (LeetCode 239).** Return the max in every contiguous window of size `k`.
**Idea.** Keep a monotonic **decreasing deque of indices**. Evict indices at the front once they leave `[i - k + 1 .. i]`, and evict smaller values from the back because a newer larger element dominates them forever. Front `dq[0]` is always the window's maximum.

```python
def max_sliding_window(nums, k):
    dq, ans = deque(), []                    # stores indices with strictly decreasing nums[idx]
    for i, x in enumerate(nums):
        while dq and dq[0] <= i - k:         # drop index that slid out on the left
            dq.popleft()
        while dq and nums[dq[-1]] <= x:      # drop smaller/older elements from the back
            dq.pop()
        dq.append(i)
        if i >= k - 1:
            ans.append(nums[dq[0]])
    return ans

print(max_sliding_window([1, 3, -1, -3, 5, 3, 6, 7], 3))   # [3, 3, 5, 5, 6, 7]
for _ in range(300):
    arr = [random.randint(-5, 9) for _ in range(random.randint(1, 10))]
    k = random.randint(1, len(arr))
    assert max_sliding_window(arr, k) == [max(arr[i:i+k]) for i in range(len(arr) - k + 1)]
```

**Complexity.** Time $O(n)$, space $O(k)$.

**E13. Implement Queue using a Circular Array (LeetCode 622).** Fixed-capacity circular queue supporting `Front`, `Rear`, `enQueue`, `deQueue`, `isEmpty`, `isFull` in $O(1)$.
**Idea.** Extends `CircularQueue` from §9.7: `head` tracks the front index, `count` tracks length (distinguishing empty from full), so the rear element sits at `(head + count - 1) % cap` and the next push lands at `(head + count) % cap`.

```python
class MyCircularQueue:
    def __init__(self, k):
        self.buf, self.cap = [0] * k, k
        self.head = self.count = 0

    def enQueue(self, value):
        if self.count == self.cap: return False
        self.buf[(self.head + self.count) % self.cap] = value
        self.count += 1
        return True

    def deQueue(self):
        if self.count == 0: return False
        self.head = (self.head + 1) % self.cap
        self.count -= 1
        return True

    def Front(self): return -1 if self.count == 0 else self.buf[self.head]
    def Rear(self):  return -1 if self.count == 0 else self.buf[(self.head + self.count - 1) % self.cap]
    def isEmpty(self): return self.count == 0
    def isFull(self):  return self.count == self.cap

mcq = MyCircularQueue(3)
assert mcq.enQueue(1) and mcq.enQueue(2) and mcq.enQueue(3) and not mcq.enQueue(4)
assert mcq.Rear() == 3 and mcq.isFull() and mcq.deQueue() and mcq.enQueue(4) and mcq.Rear() == 4
print("MyCircularQueue verified:", mcq.Front(), mcq.Rear())  # 2 4
```

**Complexity.** Time $O(1)$ per operation, space $O(k)$.

#### Trees

**E14. Diameter of Binary Tree (LeetCode 543).** Longest path length (in **edges**) between any two nodes in the tree.
**Idea.** At each node, the longest path peaking at that node equals `left_height + right_height` edges. Update a running `best` bottom-up while returning `1 + max(left_h, right_h)` to the parent.

```python
def diameter_of_binary_tree(root):
    best = 0
    def depth(node):                         # returns node-count height
        nonlocal best
        if node is None:
            return 0
        lh, rh = depth(node.left), depth(node.right)
        best = max(best, lh + rh)            # edges through node = lh + rh
        return 1 + max(lh, rh)
    depth(root)
    return best

print(diameter_of_binary_tree(build_tree([1, 2, 3, 4, 5])))   # 3 (4-2-1-3 or 5-2-1-3)
```

**Complexity.** Time $O(n)$, space $O(h)$.

**E15. Path Sum (LeetCode 112).** Does a root-to-leaf path sum to `target`?
**Idea.** Subtract `root.val` down the tree; check `root.val == target` **only at a true leaf** (`not root.left and not root.right`), so an internal node with one child never gets accepted prematurely.

```python
def has_path_sum(root, target):
    if root is None:
        return False
    if root.left is None and root.right is None:
        return root.val == target            # true leaf check
    rem = target - root.val
    return has_path_sum(root.left, rem) or has_path_sum(root.right, rem)

print(has_path_sum(build_tree([5, 4, 8, 11, None, 13, 4, 7, 2]), 22))   # True (5+4+11+2)
assert not has_path_sum(build_tree([1, 2]), 1)                          # node 1 is NOT a leaf!
```

**Complexity.** Time $O(n)$, space $O(h)$.

**E16. Construct a Binary Tree from Pre-order and In-order (LeetCode 105).** Rebuild the tree given distinct node values in `preorder` and `inorder` arrays.
**Idea.** `preorder[pre_l]` is always the subtree root. Find its index `mid` in `inorder` using an $O(1)$ lookup dict: everything to the left of `mid` in `inorder` (`left_size = mid - in_l` nodes) forms the left subtree; the rest forms the right subtree.

```python
def build_from_pre_in(preorder_vals, inorder_vals):
    pos = {v: i for i, v in enumerate(inorder_vals)}
    def helper(pre_l, pre_r, in_l, in_r):
        if pre_l > pre_r:
            return None
        root_val = preorder_vals[pre_l]
        mid = pos[root_val]
        left_size = mid - in_l
        return TreeNode(
            root_val,
            helper(pre_l + 1, pre_l + left_size, in_l, mid - 1),
            helper(pre_l + left_size + 1, pre_r, mid + 1, in_r),
        )
    return helper(0, len(preorder_vals) - 1, 0, len(inorder_vals) - 1)

rebuilt = build_from_pre_in([3, 9, 20, 15, 7], [9, 3, 15, 20, 7])
print(serialize(rebuilt))                                    # [3, 9, 20, None, None, 15, 7]
```

**Complexity.** Time $O(n)$, space $O(n)$ (index dict + recursion stack).

**E17. Serialize and Deserialize a Binary Tree (LeetCode 297).** Encode and reconstruct any binary tree via pre-order DFS. *(BFS version was shown in §11.3.)*
**Idea.** Emit values in pre-order using `#` for `None`; deserialize with an iterator that consumes root, then recursively builds left and right subtrees.

```python
def serialize_dfs(root):
    parts = []
    def walk(node):
        if node is None:
            parts.append("#")
            return
        parts.append(str(node.val))
        walk(node.left); walk(node.right)
    walk(root)
    return ",".join(parts)

def deserialize_dfs(data):
    it = iter(data.split(","))
    def build_node():
        tok = next(it)
        if tok == "#":
            return None
        return TreeNode(int(tok), build_node(), build_node())
    return build_node()

for _ in range(200):
    tr = random_tree()
    assert serialize(deserialize_dfs(serialize_dfs(tr))) == serialize(tr)
print("DFS serialize/deserialize verified")
```

**Complexity.** Time $O(n)$, space $O(n)$.

**E18. Top View of a Binary Tree.** See **§12.5** above for the full BFS `(node, col)` implementation (`top_view(root)`, $O(n)$ time and space) alongside `bottom_view`. Verify on a tree where a deeper right-going branch crosses back into `col = 0`:

```python
tr_cross = build_tree([1, 2, 3, None, 4, None, None, None, 5])   # 4 at col 0 stays hidden under 1
print(top_view(tr_cross), bottom_view(tr_cross))                 # [2, 1, 3] [2, 4, 5]
```

#### BST

**E19. Convert a Sorted Array to a Balanced BST (LeetCode 108).** Build a height-balanced BST from an ascending list.
**Idea.** Choose the middle index `mid = (lo + hi) // 2` as root so left and right halves differ in size by at most 1, and recurse on both halves.

```python
def sorted_array_to_bst(nums):
    def build_range(lo, hi):
        if lo > hi:
            return None
        mid = (lo + hi) // 2
        return TreeNode(nums[mid], build_range(lo, mid - 1), build_range(mid + 1, hi))
    return build_range(0, len(nums) - 1)

bal = sorted_array_to_bst([-10, -3, 0, 5, 9])
assert is_valid_bst(bal) and is_balanced(bal) and inorder(bal) == [-10, -3, 0, 5, 9]
print("sorted_array_to_bst verified:", preorder(bal))
```

**Complexity.** Time $O(n)$, space $O(\log n)$ recursion stack.

**E20. Recover a BST (LeetCode 99).** Two nodes of a BST were swapped by mistake; fix the tree in place.
**Idea.** Walk in-order: a valid BST is strictly increasing, so swapping two nodes causes 1 adjacent drop (e.g. `1 3 2 4`) or 2 drops (`1 5 3 4 2`). On the **first** drop `prev.val > cur.val`, `first = prev` is the out-of-place larger node; on **every** drop, `second = cur` captures the last out-of-place smaller node. Swap `first.val` and `second.val`.

```python
def recover_tree(root):
    first = second = prev = None
    def dfs(node):
        nonlocal first, second, prev
        if node is None:
            return
        dfs(node.left)
        if prev and prev.val > node.val:
            if first is None:
                first = prev                 # captured once on the 1st inversion
            second = node                    # updated on 1st and (if present) 2nd inversion
        prev = node
        dfs(node.right)
    dfs(root)
    first.val, second.val = second.val, first.val

for a, b in [(0, 1), (0, 2), (1, 3)]:        # swap adjacent and non-adjacent values
    t_bad = build_tree([2, 1, 4, None, None, 3])   # valid BST with inorder [1, 2, 3, 4]
    nodes_in = []
    def collect(n):
        if n: collect(n.left); nodes_in.append(n); collect(n.right)
    collect(t_bad)
    nodes_in[a].val, nodes_in[b].val = nodes_in[b].val, nodes_in[a].val   # create clean swapped pair
    recover_tree(t_bad)
    assert is_valid_bst(t_bad) and inorder(t_bad) == [1, 2, 3, 4]
print("recover_tree verified")
```

**Complexity.** Time $O(n)$, space $O(h)$.

**E21. Inorder Successor in BST (LeetCode 285).** Return the node with the smallest value strictly greater than `p_val` (or `None`).
**Idea.** Walk from `root`: whenever `root.val > p_val`, `root` is a candidate successor, so save `ans = root` and move left for a potentially closer candidate; otherwise move right (`root.val <= p_val`).

```python
def inorder_successor(root, p_val):
    ans = None
    while root:
        if root.val > p_val:
            ans = root                       # candidate; look left for an even smaller > p_val
            root = root.left
        else:
            root = root.right
    return ans

bst_s = build_tree([10, 5, 15, 3, 8, 12, 20])
print(inorder_successor(bst_s, 8).val, inorder_successor(bst_s, 20))   # 10 None
```

**Complexity.** Time $O(h)$, space $O(1)$.

#### Heaps

**E22. Kth Largest Element in a Stream (LeetCode 703).** Maintain a stream and return the $k$-th largest element after each insertion.
**Idea.** Keep a min-heap of size at most `k` (same cutoff trick as §14.6); `h[0]` is always the $k$-th largest.

```python
class KthLargest:
    def __init__(self, k, nums):
        self.k = k
        self.h = list(nums)
        heapq.heapify(self.h)
        while len(self.h) > k:
            heapq.heappop(self.h)

    def add(self, val):
        heapq.heappush(self.h, val)
        if len(self.h) > self.k:
            heapq.heappop(self.h)
        return self.h[0]

kl = KthLargest(3, [4, 5, 8, 2])
print([kl.add(v) for v in [3, 5, 10, 9, 4]])                # [4, 5, 5, 8, 8]
```

**Complexity.** Init $O(n + (n-k)\log n)$ (or $O(n\log k)$), `add` $O(\log k)$, space $O(k)$.

**E23. K Closest Points to the Origin (LeetCode 973).** Return the `k` points nearest `(0, 0)`.
**Idea.** Distance order matches squared distance $d^2 = x^2 + y^2$ (skip `sqrt`). Keep a **max-heap** of size `k` using negated `-(x*x + y*y)` so the farthest among the `k+1` candidates is evicted whenever the heap exceeds `k`.

```python
def k_closest(points, k):
    h = []
    for x, y in points:
        heapq.heappush(h, (-(x * x + y * y), x, y))
        if len(h) > k:
            heapq.heappop(h)
    return [[x, y] for _, x, y in h]

print(sorted(k_closest([[3, 3], [5, -1], [-2, 4]], 2)))     # [[-2, 4], [3, 3]]
```

**Complexity.** Time $O(n \log k)$, space $O(k)$.

**E24. Find Median from a Data Stream (LeetCode 295).** Support `add_num(num)` and `find_median()` efficiently.
**Idea.** Split numbers into two balanced heaps: a **max-heap** `small` (stored negated) for the lower half, and a **min-heap** `large` for the upper half, preserving `0 <= len(small) - len(large) <= 1`. Push every incoming value through `small -> large` so ordering stays sorted across the boundary, then rebalance sizes if `large` gets bigger.

```python
class MedianFinder:
    def __init__(self):
        self.small, self.large = [], []      # small = max-heap (negated), large = min-heap

    def add_num(self, num):
        heapq.heappush(self.small, -num)
        heapq.heappush(self.large, -heapq.heappop(self.small))   # ensure max(small) <= min(large)
        if len(self.large) > len(self.small):
            heapq.heappush(self.small, -heapq.heappop(self.large))

    def find_median(self):
        if len(self.small) > len(self.large):
            return float(-self.small[0])
        return (-self.small[0] + self.large[0]) / 2.0

mf = MedianFinder(); stream = []
for v in [5, 15, 1, 3, 8]:
    mf.add_num(v); stream.append(v); s = sorted(stream)
    exp = float(s[len(s)//2]) if len(s) % 2 else (s[len(s)//2 - 1] + s[len(s)//2]) / 2.0
    assert mf.find_median() == exp
print("MedianFinder verified, final median:", mf.find_median())   # 5.0
```

**Complexity.** `add_num` $O(\log n)$, `find_median` $O(1)$, space $O(n)$.

**E25. Task Scheduler (LeetCode 621).** Each task takes 1 interval; identical tasks need at least `n` cooldown intervals between runs. Return minimum total intervals.
**Idea.** Always greedily schedule the available task with the **highest remaining count** (using a max-heap) and park cooled tasks in a FIFO `deque` until `time + n`. Equivalently, placing the `f_max` copies of the most frequent task creates `f_max - 1` gaps of length `n + 1`, plus `k_max` tasks sharing `f_max` at the tail (`max(len(tasks), (f_max - 1) * (n + 1) + k_max)`).

```python
def least_interval(tasks, n):
    max_heap = [-cnt for cnt in Counter(tasks).values()]
    heapq.heapify(max_heap)
    cooldown = deque()                       # (ready_time, neg_remaining)
    time = 0
    while max_heap or cooldown:
        time += 1
        if max_heap:
            rem = heapq.heappop(max_heap) + 1
            if rem < 0:                      # still has copies left (stored negative)
                cooldown.append((time + n, rem))
        if cooldown and cooldown[0][0] == time:
            heapq.heappush(max_heap, cooldown.popleft()[1])
    return time

def least_interval_math(tasks, n):
    counts = Counter(tasks).values()
    f_max = max(counts)
    k_max = sum(1 for c in counts if c == f_max)
    return max(len(tasks), (f_max - 1) * (n + 1) + k_max)

print(least_interval(["A","A","A","B","B","B"], 2))          # 8
for _ in range(300):
    ts = [random.choice("ABCDE") for _ in range(random.randint(1, 12))]
    cd = random.randint(0, 4)
    assert least_interval(ts, cd) == least_interval_math(ts, cd)
print("task scheduler verified")
```

**Complexity.** Heap simulation $O(T \log 26) = O(T)$ time where $T$ is total intervals; closed-form $O(m)$ time for $m$ tasks, $O(1)$ space ($\le 26$ task types).
