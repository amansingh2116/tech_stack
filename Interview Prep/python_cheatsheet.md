# Python Cheatsheet — Syntax + DSA + OOP

A concise reference covering core Python syntax, data-structures-and-algorithms (DSA) patterns useful for competitive programming, and object-oriented programming.

> **Reference Videos:** [Video 1: All Python Syntax](https://www.youtube.com/watch?v=PNSIWjWAA7o) · [Video 2: Object Oriented Programming in Python](https://www.youtube.com/watch?v=OemVdsibSFQ) · [Video 3: Python Cheat Sheet for DSA & CP](https://www.youtube.com/watch?v=L0SIbVlYgfg)

---

# Part 1 — Core Python Syntax

## Variables & Printing

```python
spam = "hello"          # variable, dynamically typed
a = 1                    # no need to declare type
print("hello world")
print("value:", spam)    # comma -> adds a space
name = input("Name? ")   # reads a string from user
print(f"Hi {name}")      # f-string (preferred way to inject variables)
print("{} is {}".format("Bob", 25))  # .format() — older style
```

## Comments

```python
# single line comment
"""
multi-line comment
(really just a string literal used as a comment)
"""
```

## Numbers, Strings, Booleans

```python
int("5") + 1        # 6   -> str to int
str(5) + "!"         # "5!" -> int to str
int(3.9)             # 3    -> float to int (truncates)
len("hello")         # 5
"hello" == "Hello"   # False (case sensitive)
5 == 5.0             # True (int/float compared by value)
"dog" != "cat"       # True
# Use `is`/`is not` for identity, `==`/`!=` for value equality.
# Prefer implicit truthy checks (`if x:`) over `if x == True:`
```

## Operators

```python
True and False   # False — both sides must be True
True or False    # True  — either side True
not True         # False
5 in [1, 5, 9]    # True  — membership
5 not in [1, 9]   # True
x = 10
x += 5   # x = x + 5  (also -=, *=, /=, //=, %=, **=)
```

## Conditionals

```python
name = "Alice"
if name == "Alice":
    print("Hi Alice")
elif name == "Bob":
    print("Hi Bob")
else:
    print("Hello stranger")
# Indentation (not braces) defines blocks in Python.

# Ternary (conditional expression)
age = 10
label = "kid" if age < 18 else "adult"   # "kid"
```

## Loops

```python
spam = 0
while spam < 5:
    print(spam)
    spam += 1
# while True: ...  runs forever unless a `break` is hit

for i in range(5):           # 0 1 2 3 4
    print(i)
for i in range(0, 10, 2):    # 0 2 4 6 8  (start, stop, step)
    print(i)
for i in range(5, 0, -1):    # 5 4 3 2 1  (counting down)
    print(i)

for i, val in enumerate(["a", "b"]):   # index + value together
    print(i, val)                       # 0 a / 1 b

for name, age in zip(["A", "B"], [1, 2]):   # loop multiple lists together
    print(name, age)                         # A 1 / B 2

# continue -> skip to next iteration
# break    -> exit the loop immediately
# for...else / while...else -> `else` block runs only if loop finished WITHOUT break
for i in range(3):
    pass
else:
    print("loop completed without break")
```

## Functions

```python
def greet(name):
    return f"Hello {name}"

greet("Alice")   # "Hello Alice"

def add(a, b=10):      # b has a default value
    return a + b
add(5)          # 15
add(5, 1)        # 6

def many_returns(n):
    if n == 1:
        return "one"
    return "other"

# *args -> arbitrary positional args packed into a tuple
# **kwargs -> arbitrary keyword args packed into a dict
def total(*nums, **info):
    print(nums, info)
total(1, 2, 3, city="Delhi")   # (1, 2, 3) {'city': 'Delhi'}

# lambda -> anonymous one-line function
add2 = lambda x, y: x + y
add2(2, 3)   # 5

# closures -> a function returning a customized function
def make_adder(n):
    return lambda x: x + n
plus5 = make_adder(5)
plus5(10)   # 15

# `global` keyword lets a function modify a module-level variable
x = "spam"
def change():
    global x
    x = "eggs"
```

## Strings

Strings are **immutable** — every "change" method returns a new string.

```python
s = "  Hello World  "
s.strip()          # "Hello World"   (also .lstrip(), .rstrip())
s.lower(); s.upper()
"Hello".startswith("He")   # True
"Hello".endswith("lo")     # True
"py" in "python"           # True — substring membership
"a.b.c".split(".")          # ['a', 'b', 'c']   (default split: whitespace)
"-".join(["a", "b", "c"])   # "a-b-c"
"abc123".isalnum()          # True
"abc".isalpha(); "123".isdigit()
ord("A")   # 65   char -> Unicode code point
chr(65)    # 'A'  code point -> char
"hello"[1:4]     # "ell"   slicing
"hello"[::-1]    # "olleh" reverse via slicing
sorted("dcba")            # ['a','b','c','d']
sorted("dcba", reverse=True)
r"C:\new"          # raw string — ignores escape chars like \n
"line1\nline2"     # \n = newline, \t = tab, \\ = backslash, \' = quote
```

## Lists — ordered, mutable

```python
L = [1, 2, 3]
L.append(4)          # [1, 2, 3, 4]      add to end
L.extend([5, 6])      # [1,2,3,4,5,6]    add each item of another list
L.insert(1, 99)       # insert 99 at index 1 (shifts rest right)
L.pop()               # removes & returns LAST item (or L.pop(i) for index i)
L.remove(99)          # removes FIRST occurrence of value 99
L[0] = "x"            # update by index
L[1:3]                # slice -> sub-list
L[:]                  # full-slice copy (new list, not a reference)
L + [7, 8]            # concatenation
L * 2                 # repetition
del L[0]              # delete by index
10 in L               # membership check
L.index(5)             # first index of value 5
L.sort()               # in-place sort (ascending)
L.sort(reverse=True)   # in-place, descending
sorted(L)               # returns a NEW sorted list, original untouched
sorted(L, key=len)       # custom key, e.g. sort strings by length
sorted(L, key=lambda t: t[1])   # sort list of tuples by 2nd element
# Python's sort is STABLE: equal-key items keep their original relative order.
```

### List / Set / Dict Comprehensions

```python
nums = [1, 2, 3]
[x + 1 for x in nums]              # [2, 3, 4]      list comprehension
{x.upper() for x in "ab"}            # {'A','B'}      set comprehension
{x: x * x for x in range(3)}         # {0:0, 1:1, 2:4} dict comprehension
```

## Tuples — ordered, **immutable**

```python
t = ("a", "b", "c")
t[0]            # 'a'
t[1:3]          # ('b', 'c')
len(t)
list(t)          # convert tuple -> list
tuple([1, 2])    # convert list -> tuple
# A function returning multiple values actually returns a tuple:
def minmax(a, b):
    return (min(a, b), max(a, b))
lo, hi = minmax(3, 9)    # unpacking: lo=3, hi=9
# Immutable -> hashable -> usable as a dict key / set element (unlike lists).
```

## Dictionaries — key/value pairs

```python
d = {"size": "fat", "color": "gray"}
d["color"]                 # "gray"
d.get("height", "N/A")     # "N/A" — safe access with a default, no KeyError
d["height"] = 180           # add/update a key
d.setdefault("color", "black")   # only sets if key is missing
del d["size"]                     # delete a key
d.pop("color")                    # remove & return value
"size" in d                        # membership check (checks keys)
for k in d.keys(): ...
for v in d.values(): ...
for k, v in d.items(): ...
{**d, **{"size": "xl"}}            # merge two dicts (2nd overrides 1st)
dict(sorted(d.items()))            # sort a dict by key
```

## Sets — unordered, unique elements

```python
s = {1, 2, 2, 3}       # {1, 2, 3} — duplicates auto-removed
s.add(4)
s.update([5, 6])        # add multiple
s.remove(1)              # KeyError if missing
s.discard(99)             # safe — no error if missing
a, b = {1, 2, 3}, {2, 3, 4}
a | b     # union               {1,2,3,4}
a & b     # intersection        {2,3}
a - b     # difference          {1}
a ^ b     # symmetric difference{1,4}
a <= b    # subset test
a >= b    # superset test
```

## Exceptions

```python
try:
    1 / 0
except ZeroDivisionError:
    print("can't divide by zero")
except Exception as e:
    print("other error:", e)
else:
    print("runs only if NO exception occurred")
finally:
    print("always runs, error or not")

raise ValueError("custom error message")   # manually raise an error
assert 1 + 1 == 2, "math is broken"         # AssertionError if condition is False
```

## Modules, Scripts & Misc

```python
import random
random.randint(1, 10)        # random int in [1, 10]
from random import choice
choice(["a", "b", "c"])       # random element from a sequence

import sys
sys.exit()                    # end program early

if __name__ == "__main__":
    # code here runs only when this file is executed directly,
    # NOT when it's imported as a module elsewhere
    main()
```

---

# Part 2 — Python for DSA & Competitive Programming

## String Methods for DSA

Strings are immutable — every method below returns a **new** string, the original is untouched.

```python
s = "  Hello World  "
s.strip()                  # "Hello World"        remove blanks both ends
s.lstrip(); s.rstrip()      # remove from left-only / right-only
"a.b.c".strip(".")           # strip a specific char from both ends (not just space)

# Concatenation
"Hello" + " " + "World"      # "Hello World"   -> with +
"Hello" " " "World"           # "Hello World"   -> adjacent literals auto-join
"Ab" * 3                        # "AbAbAb"       -> repeat a string

# Case conversion
"Hello".upper(); "Hello".lower()

# Classification checks (each returns True/False)
"Python123".isalnum()    # True  -> only letters+digits
"Python".isalpha()        # True  -> only letters
"123".isdigit()            # True  -> only digits
"   ".isspace()             # True  -> only whitespace

# Unicode <-> character
ord("A")    # 65   char -> code point
chr(65)     # 'A'  code point -> char

# Iterating a string
for ch in "abc":
    print(ch)                     # a, b, c
for i, ch in enumerate("abc"):      # index + char together
    print(i, ch)                    # 0 a / 1 b / 2 c

# Split & Join (inverse of each other)
"Learning python is fun".split()         # ['Learning','python','is','fun']  default: any whitespace
"a.b..c".split(".")                        # ['a', 'b', '', 'c']  splits on every literal '.'
"-".join(["2024", "01", "01"])              # "2024-01-01"
" ".join(["python", "is", "cool"])           # "python is cool"

# Prefix / Suffix / Substring search
"unhappy".startswith("un")     # True
"unhappy".endswith("py")        # True
"needle" in "haystack-needle"    # True  -> substring membership
"sentence".find("programming")    # -1 if NOT found, else the index of first occurrence
# find() never raises an error -- unlike index(), which raises ValueError if missing

# Sorting the characters of a string
sorted("banana")                 # ['a','a','a','b','n','n']  -> list of sorted chars (ascending)
sorted("banana", reverse=True)    # descending
"".join(sorted("banana"))          # "aaabnn" -> turn it back into a string
```

### `Counter` on Strings — frequency table

```python
from collections import Counter
cc = Counter("programming")
# Counter({'r':2,'g':2,'m':2,'p':1,'o':1,'a':1,'i':1,'n':1}) - behaves like a dict
cc.items(); cc.keys(); cc.values()   # same methods as a dict
'g' in cc                   # True  -> membership check (checks keys)
cc['g'] = 5                  # update the frequency of an existing/new key
del cc['p']                   # delete a key, same as a dict
cc.most_common(2)              # [('r/g/m', 2), (...)] -- top-2 most frequent
```

## Mathematical Operations

```python
min(3, 1, 2); max(3, 1, 2)       # also works on a list: min([3,1,2])
sum([1, 2, 3])                     # 6
abs(-42)                            # 42  -> only the positive part

import math
math.pow(3, 3)        # 27.0  -> math.pow(base, exponent), always returns float
3 ** 3                  # 27    -> operator form of power (int, if inputs are int)
math.ceil(4.2)            # 5   -> just-above integer
math.floor(4.2)            # 4   -> just-below integer
math.sqrt(16)                # 4.0
math.factorial(5)             # 120  (5*4*3*2*1)
math.perm(5, 2)                 # 20  -> nPr = n! / (n-r)!   (arrangement, order matters)
math.comb(5, 2)                   # 10  -> nCr = n! / (r!*(n-r)!) (selection, order doesn't matter)

# Swap two variables without a temp variable
x, y = 8, 15
x, y = y, x      # x=15, y=8
```

### `random` module

```python
import random
random.randint(1, 10)         # random int in [1, 10] -- every number equally likely
random.choice(["apple", "banana", "cherry"])   # random single item from any container
random.sample([1,2,3,4,5], 2)   # 2 unique random items, no repeats
random.shuffle(my_list)          # shuffles a list IN PLACE
```

## Bitwise Operators

Bits work at the binary-representation level (0s and 1s) — identical syntax to C/C++.

```python
5 & 3    # 1   AND  (0101 & 0011 = 0001)
5 | 3    # 7   OR   (0101 | 0011 = 0111)
5 ^ 3    # 6   XOR  (0101 ^ 0011 = 0110)
~5       # -6  NOT  (bitwise complement)
5 << 1   # 10  left shift  (multiply by 2)
5 >> 1   # 2   right shift (integer-divide by 2)

# Trick: check even/odd by inspecting the last bit
# An even number's binary representation always ends in 0.
n = 8
print("even" if n & 1 == 0 else "odd")   # even  -> n & 1 isolates the rightmost bit
```

## Division & Modulo (including negatives — a common CP gotcha)

```python
7 / 3     # 2.3333333333333335  -> TRUE division, exact value, always float
7 // 3    # 2        -> FLOOR division: true division, THEN rounded down (toward -inf)
8 // 4    # 2.0 if either operand is float, else 2 (int)
7 % 3     # 1        -> remainder

-7 // 3   # -3   (NOT -2! Floors toward -infinity, not toward zero)
-7 % 3    # 2    (sign of result follows the DIVISOR, not the dividend)
7 // -3   # -3
7 % -3    # -2

# Getting quotient & remainder together
29 // 7, 29 % 7     # (4, 1)
```

## Common List-Creation Tricks

```python
[0] * 10                     # [0,0,0,0,0,0,0,0,0,0]  -- list of n repeated values
list(range(10))                # [0,1,2,...,9]           -- list from a range
list(range(0, 10, 2))            # [0,2,4,6,8]            -- custom step
list({3, 1, 2})                    # convert a SET -> list (order not guaranteed pre-3.7 logic)
list({"a": 1, "c": 2})               # ['a','c']   -- passing a dict gives its KEYS by default
list({"a": 1, "c": 2}.keys())          # same as above, explicit
list({"a": 1, "c": 2}.values())          # [1, 2]
list({"a": 1, "c": 2}.items())             # [('a',1), ('c',2)]  -> list of tuples
```

### List/Dict/Set Comprehensions

```python
nums = [1, 2, 3]
[x + 1 for x in nums]                  # [2, 3, 4]
[x for x in nums if x % 2 == 0]          # filter while building: [2]
{x.upper() for x in "ab"}                  # set comprehension: {'A','B'}
{x: x * x for x in range(3)}                 # dict comprehension: {0:0, 1:1, 2:4}
{n: (n % 2 == 0) for n in [1,2,3,4]}           # dict comprehension w/ condition as value
```

## List Iteration Techniques

```python
nums = [10, 20, 30]

for x in nums:                     # simplest -- values only
    print(x)

for i, x in enumerate(nums):        # index + value together
    print(f"Index {i}: {x}")

for i in range(len(nums)):           # index-only; access via nums[i]
    print(nums[i])

for name, age in zip(["A","B"], [1,2]):   # loop MULTIPLE lists together, pairwise
    print(name, age)

# Reverse iteration -- 2 common ways
for x in reversed(nums):                        # cleanest
    print(x)
for i in range(len(nums) - 1, -1, -1):            # manual: start at n-1, stop before -1, step -1
    print(nums[i])
nums[::-1]                                          # reversed COPY via slicing
```

## Sorting — `sort()` vs `sorted()`, custom keys, stability

```python
nums = [5, 2, 9, 1]
nums.sort()                 # IN-PLACE -- mutates `nums` itself, returns None
nums.sort(reverse=True)       # in-place, descending

sorted(nums)                  # returns a NEW sorted list; ORIGINAL untouched
sorted(nums, reverse=True)      # new list, descending

# Custom key -- sort by absolute value (ignore sign)
sorted([-2, 1, -1], key=abs)      # [1, -1, -2]

# Custom key -- sort strings by length
sorted(["banana", "kiwi", "fig"], key=len)   # ['fig', 'kiwi', 'banana']

# Sort a list of TUPLES by a specific element (not the first)
pairs = [(0, 1), (3, 1), (1, 2)]
sorted(pairs, key=lambda x: x[1])    # sort by index 1 of each tuple

# Sort a list of DICTS by a specific field
people = [{"age": 18}, {"age": 12}]
sorted(people, key=lambda p: p["age"])

# STABILITY: Python's sort is a stable sort -- equal-key elements
# keep their ORIGINAL relative order. This matters when keys tie:
sorted([1, -1], key=abs)    # [1, -1]  -- both abs()==1, original order (1 before -1) preserved
```

## `bisect` — Binary Search on a SORTED list

Binary search only works correctly on an **already-sorted** list.

```python
import bisect
a = [1, 2, 2, 2, 5, 8]

bisect.bisect_left(a, 2)     # 1  -> index of the FIRST occurrence (where 2 could be inserted, leftmost)
bisect.bisect_right(a, 2)     # 4  -> one PAST the LAST occurrence (rightmost insertion point)

# If the value is NOT present, both return the index where it
# WOULD be inserted to keep the list sorted:
bisect.bisect_left(a, 4)       # 4  (between the 2s-block end and 5)
bisect.bisect_left(a, -1)       # 0  (smaller than everything -> insert at start)
bisect.bisect_left(a, 100)        # 6  (larger than everything -> insert at len(a))

bisect.insort(a, 4)                 # inserts 4 directly, keeping `a` sorted in-place

# Practical use: find first & last occurrence of a target in a sorted list
target = 2
first = bisect.bisect_left(a, target)
last = bisect.bisect_right(a, target) - 1   # -1 because bisect_right overshoots by one
```

## `any()` / `all()` — concise boolean checks

```python
nums = [2, 4, 6, 8]
all(n % 2 == 0 for n in nums)    # True  -> EVERY element satisfies the condition
any(n == 0 for n in nums)          # False -> AT LEAST ONE satisfies the condition

# These replace a 3-4 line manual for-loop with a single line.
# `all(bool_list)` / `any(bool_list)` also work directly on a list of booleans.
```

## `itertools` — Permutations & Combinations

```python
from itertools import permutations, combinations
elements = ['x', 'y', 'z']

list(permutations(elements, 2))
# [('x','y'),('x','z'),('y','x'),('y','z'),('z','x'),('z','y')]  -- ORDER matters, 6 results
list(combinations(elements, 2))
# [('x','y'),('x','z'),('y','z')]                                  -- order doesn't matter, 3 results

# Relationship: for each combination of size r, there are r! permutations of it.
# e.g. 3 combinations of size 2, each with 2! = 2 arrangements -> 6 permutations total.
```

## Dictionaries — Creation, Access, Update, Deletion

```python
# Two ways to create
d1 = {"a": 1, "b": 2}       # literal syntax
d2 = dict(a=1, b=2)          # dict() constructor

d1["a"]                        # 1 -- direct access; raises KeyError if missing
d1.get("z")                      # None -- safe access, no error
d1.get("z", "N/A")                 # "N/A" -- safe access with a custom default

"a" in d1                            # True -- membership check (checks KEYS)
d1["c"] = 3                            # add/update a key
d1.setdefault("d", 0)                    # only sets d1["d"]=0 if "d" is not already present

val = d1.pop("a")                          # remove key "a" & return its value
del d1["b"]                                  # remove key "b" (no return value)

sorted_d = dict(sorted(d1.items()))            # new dict, sorted by key

# Popping the FIRST-inserted key (relies on Python 3.7+ insertion-order guarantee)
it = iter(d1)
first_key = next(it)
d1.pop(first_key)

# Safely deleting WHILE iterating -- iterate over a snapshot (list) of the keys,
# never the live dict itself (that raises RuntimeError: dict changed size).
for k in list(d1.keys()):
    if k == "target":
        del d1[k]

# Merging two dicts (right-hand dict's keys win on conflict)
merged = {**d1, **d2}
```

### Iterating a Dictionary

```python
d = {"a": 1, "b": 2}
for k in d:                  # iterates over KEYS by default
for k, v in d.items():         # key AND value together
for v in d.values():             # values only
for k in d.keys():                  # keys only, explicit
for i, (k, v) in enumerate(d.items()):   # index + key + value
```

### `defaultdict` — never raises `KeyError`

```python
from collections import defaultdict
dd1 = defaultdict(int)             # missing key -> default 0
dd1["x"] += 1                        # no need to initialize first -> {'x': 1}

dd2 = defaultdict(list)              # missing key -> default []
dd2["x"].append(1)                     # {'x': [1]}

dd3 = defaultdict(lambda: 1)           # missing key -> default 1 (custom default via lambda)
dd3["missing"]                           # 1

dd4 = defaultdict(dict)                    # missing key -> default {} (empty dict)
dd4["missing"]                               # {}

# Building a dict/grouping via a condition (works like dict comprehension too)
nums = [1, 2, 3, 4]
is_even = {n: (n % 2 == 0) for n in nums}      # {1:False, 2:True, 3:False, 4:True}
```

## Tuples

```python
t = (1, 2, 3)
single = (5,)          # single-element tuple NEEDS the trailing comma; (5) is just int 5
t[0]; t[1:3]             # indexing & slicing work like a list
# t[0] = 99              # TypeError -- tuples are IMMUTABLE

list(t); tuple([1, 2])     # convert between list <-> tuple

# Immutable -> hashable -> usable as a dict key or set element (unlike a list)
d = {(1, 2): "point"}

# A function returning multiple values actually returns a TUPLE:
def minmax(a, b):
    return min(a, b), max(a, b)     # implicitly packed into a tuple
lo, hi = minmax(3, 9)                 # unpacked back into variables: lo=3, hi=9
```

## Sets — unique, unordered, `O(1)` membership checks

```python
s = set()                  # empty set -- NOT {} (that's an empty dict!)
s.add(1)
s.update([2, 3, 4])          # add MULTIPLE items at once from any iterable
s.remove(1)                    # KeyError if the item doesn't exist
s.discard(99)                    # SAFE -- no error even if the item doesn't exist

1 in s                              # membership check -- O(1) average, the main use-case for sets

for i, val in enumerate(s):           # iterate with index, same pattern as a list
    print(i, val)

# Creating a set from other data types
set([1, 2, 2, 3])      # {1, 2, 3} -- from a list
set((1, 2, 2))            # {1, 2}    -- from a tuple
set({"a": 1, "b": 2})       # {'a','b'} -- from a dict -> keys only

a, b = {1, 2, 3}, {2, 3, 4}
a | b      # union               {1,2,3,4}
a & b      # intersection        {2,3}
a - b      # difference          {1}       -- items in a but NOT in b
a ^ b      # symmetric difference{1,4}     -- items unique to EITHER set, not common to both
a <= b     # subset test   -- is every element of a also in b?
a >= b     # superset test -- does a contain every element of b?
```

## `collections.deque` — O(1) operations at BOTH ends

```python
from collections import deque
dq = deque([10, 20, 30])

dq.append(40)         # add to the RIGHT/rear  -> [10,20,30,40]
dq.appendleft(5)         # add to the LEFT/front  -> [5,10,20,30,40]
dq.pop()                   # remove from RIGHT/rear -> returns 40
dq.popleft()                  # remove from LEFT/front -> returns 5
dq.extend([50, 60])              # append multiple items (from the rear, one by one)

dq[0]; dq[-1]; dq[2]               # supports indexing -- front, rear, middle (a flexibility
                                      # NOT found in the pure theoretical deque data structure)
len(dq) == 0; not dq                   # check if empty
99 in dq                                 # membership check
sorted(dq)                                 # returns a LIST (deque has no in-place .sort())
# deque does NOT support slicing (dq[1:3] -> error)

# Use as a STACK (LIFO): append() + pop()        -- both from the same end
# Use as a QUEUE (FIFO): append() + popleft()     -- opposite ends
```

## Stack using a plain list

```python
stack = []
stack.append(10)       # push
stack.append(20)
top = stack[-1]           # peek -- see the top item without removing it
stack.pop()                 # pop -- removes & returns the LAST (top) item
len(stack)                    # size check
if not stack:                   # check if the stack is empty
    print("stack is empty")
```

## `heapq` — Min-Heap / Priority Queue

Python's `heapq` only implements a **min-heap** (smallest item always at index 0).

```python
import heapq
nums = [5, 1, 8, 2, 9]
heapq.heapify(nums)             # rearranges the list IN PLACE into valid heap order
heapq.heappush(nums, 0)           # push a new value, maintaining heap order
heapq.heappop(nums)                 # pops & returns the SMALLEST value
heapq.nlargest(2, [5, 1, 8, 2, 9])    # [9, 8]  -- top-2 largest, without a full sort
heapq.nsmallest(2, [5, 1, 8, 2, 9])     # [1, 2]  -- top-2 smallest
# For a MAX-heap: push negated values, e.g. heapq.heappush(h, -val), then negate on pop.
```

## Putting It Together — Common DSA Patterns

```python
# Palindrome check (two approaches)
s = "madam"
s == s[::-1]                            # simplest: compare full reverse

# half-length comparison (how it's done conceptually under the hood)
all(s[i] == s[-i - 1] for i in range(len(s) // 2))
# i tracks 0th/1st/2nd... index from the front, -i-1 tracks the matching index from the back

# Check if ALL numbers in a list are even -- one line instead of a 3-4 line loop
nums = [2, 4, 6]
all(n % 2 == 0 for n in nums)

# Check if ANY number in a list equals 0
any(n == 0 for n in nums)
```
# Part 3 — Object-Oriented Programming (OOP) in Python

## Why OOP? (The Restaurant Analogy)

Imagine running a restaurant alone: taking orders, cooking, serving, cleaning — it works only while the restaurant is tiny. The moment it gets busy, one person doing everything breaks down. The fix isn't "work harder" — it's **structure**: hire a waiter, a chef, a cleaner. Each has **one job** and **its own data** (the waiter knows their tables; the chef knows the menu).

Code has the exact same problem. One giant function that orders + cooks + cleans becomes **spaghetti code** — change one part, something else quietly breaks. OOP fixes this by bundling related **data** and **behavior** into self-contained objects, each responsible for its own piece, that collaborate without stepping on each other.

## Class & Object

A **class** is a blueprint (the "role", e.g. *Waiter*). An **object** is one specific instance built from that blueprint (e.g. *Raj the waiter*, *Siman the waiter*).

```python
class Waiter:
    pass

raj = Waiter()      # an object/instance — "a real staff member"
siman = Waiter()     # a different object, same blueprint
print(type(raj))      # <class '__main__.Waiter'>
```

To model something, ask two questions: **what does it have?** (→ attributes) and **what does it do?** (→ methods).

## Attributes: Class vs. Instance

- **Class attribute** — defined in the class body, **shared** by every object unless overridden.
- **Instance attribute** — set per-object (usually in `__init__`), accessed via `self`, independent per object.

```python
class Waiter:
    restaurant = "Olive Garden"      # CLASS attribute — one copy, shared by ALL objects

raj = Waiter()
siman = Waiter()
print(raj.restaurant, siman.restaurant)   # Olive Garden, Olive Garden (both see the SAME value)

raj.tables = [4]        # creates an INSTANCE attribute on raj only (shadows nothing — new name)
print(raj.tables)         # [4]
# print(siman.tables)      # AttributeError -- siman never got its own `tables`
```

**Attribute lookup order:** Python checks the **object itself first**, then falls back to the **class** if not found there. This explains a classic bug:

```python
class Waiter:
    tables = []          # ⚠️ a MUTABLE class attribute — a trap!

raj = Waiter()
siman = Waiter()
raj.tables.append(4)      # Python looks in raj -> not found -> falls back to Waiter.tables
                             # ... and MUTATES the SHARED list (no new object was created)
print(raj.tables, siman.tables)   # [4] [4]  <-- BUG: siman "inherited" raj's data!
```

**Fix: initialize mutable attributes inside `__init__`**, so each object truly gets its own:

```python
class Waiter:
    def __init__(self, name):
        self.name = name
        self.tables = []        # a FRESH empty list for every single object

raj = Waiter("Raj")
siman = Waiter("Siman")
raj.tables.append(4)
print(raj.tables, siman.tables)    # [4] []  -- correctly independent now
```

## `__init__` — the Constructor

`__init__` runs **automatically** the moment an object is created. It's the right place to set up attributes every object needs from birth.

```python
class Waiter:
    def __init__(self, name, tables=None):     # default arg avoids the mutable-default trap
        self.name = name
        self.tables = tables if tables is not None else []

raj = Waiter("Raj")          # __init__ runs automatically here
print(raj.name, raj.tables)    # Raj []
```

## `self` — "this particular object"

`self` is how a method knows *which* object's data to use. Python passes it automatically — `raj.take_order()` is really `Waiter.take_order(raj)` under the hood.

```python
class Waiter:
    def __init__(self, name):
        self.name = name
        self.tables = []

    def take_order(self, table):      # method -- first param is ALWAYS self
        self.tables.append(table)       # self.tables -> THIS object's tables
        print(f"{self.name} took order from table {table}")

raj = Waiter("Raj")
raj.take_order(4)      # "Raj took order from table 4"
print(raj.tables)        # [4]

# Forgetting `self` in the method signature but calling it normally causes an error:
# def broken(): ...   then raj.broken() -> TypeError: takes 0 positional arguments but 1 was given
# (Python silently passes `raj` as the first argument no matter what you name the parameter.)
```

## Encapsulation — the Object Controls Its Own Data

By default, every attribute/method is public — `raj.tables = "oops"` works just fine, which can corrupt data or bypass validation logic. Python has no true `private` keyword; instead it uses **name mangling**: a `__double_underscore` prefix (and no trailing double underscore) renames the attribute internally to `_ClassName__attr`.

```python
class Account:
    def __init__(self, balance):
        self.__balance = balance      # "private by convention" -- becomes _Account__balance

    def get_balance(self):             # GETTER -- controlled read access
        return self.__balance

    def deposit(self, amount):          # SETTER-like method -- validates before mutating
        if amount > 0:
            self.__balance += amount
        else:
            raise ValueError("Deposit must be positive")

acc = Account(100)
acc.deposit(50)
print(acc.get_balance())        # 150
print(acc._Account__balance)      # 150 -- still technically reachable; "private" is a CONVENTION, not a wall
```

### Cleaner Encapsulation with `@property`

`@property` lets a method be **accessed like a plain attribute** (no parentheses), while still running validation logic behind the scenes — the idiomatic Python way to write getters/setters.

```python
class Temperature:
    def __init__(self, celsius):
        self._celsius = celsius          # single underscore = "internal use" convention

    @property
    def fahrenheit(self):                 # read-only computed property
        return self._celsius * 9 / 5 + 32

    @property
    def celsius(self):                      # getter
        return self._celsius

    @celsius.setter
    def celsius(self, value):                 # setter -- runs on `obj.celsius = value`
        if value < -273.15:
            raise ValueError("Below absolute zero!")
        self._celsius = value

t = Temperature(25)
print(t.fahrenheit)    # 77.0        -- called WITHOUT parentheses, looks like an attribute
t.celsius = 100          # uses the setter -> validated assignment
print(t.celsius, t.fahrenheit)   # 100 212.0
# t.celsius = -300        # raises ValueError -- validation kicked in
```

## Inheritance — `is-a` relationship

A child class reuses a parent's attributes/methods and can add its own. Use `super()` to call the parent's version of a method (commonly its `__init__`).

```python
class Staff:                       # parent / base class
    def __init__(self, name, shift):
        self.name = name
        self.shift = shift
    def start_work(self):
        print(f"{self.name} has started the {self.shift} shift.")

class Waiter(Staff):                 # child class — "a Waiter IS A Staff"
    def __init__(self, name, shift, tables=None):
        super().__init__(name, shift)   # delegate shared setup to the parent
        self.tables = tables or []
    def take_order(self, table):          # NEW behavior, specific to Waiter
        self.tables.append(table)

class Chef(Staff):                       # another child, reusing the SAME parent
    def __init__(self, name, shift, specialty):
        super().__init__(name, shift)
        self.specialty = specialty
    def cook(self, dish):
        print(f"{self.name} cooks {dish} ({self.specialty} style)")

raj = Waiter("Raj", "evening")
raj.start_work()          # inherited from Staff -- "Raj has started the evening shift."
raj.take_order(4)           # defined in Waiter itself
# We never wrote `name`/`shift`/`start_work` inside Waiter or Chef --
# they come for free from Staff. This is reuse, not copy-paste.
```

## Method Overriding & Polymorphism

A child class can **redefine** ("override") a parent method with its own implementation. Calling the **same method name** on different objects runs **different code**, chosen automatically based on the object's actual class — that's polymorphism ("many forms").

```python
class Vehicle:
    def __init__(self, name):
        self.name = name
    def move(self):
        print(f"{self.name} is moving in a generic way.")

class Car(Vehicle):
    def move(self):                  # OVERRIDES Vehicle.move
        print(f"{self.name} is driving on the road.")

class Bicycle(Vehicle):
    def move(self):                  # OVERRIDES Vehicle.move, differently
        print(f"{self.name} is pedaling along.")

fleet = [Vehicle("Generic"), Car("Ford"), Bicycle("MTB")]
for v in fleet:
    v.move()
# Generic is moving in a generic way.
# Ford is driving on the road.
# MTB is pedaling along.
# -- SAME call `v.move()`, resolved differently per object. That's polymorphism.
```

**Lookup rule:** Python first checks the **object's own class** for the method; only if it's missing there does it walk up to the parent. The object always prefers its own behavior over the inherited one.

## Abstraction — Enforcing a Contract (`abc` module)

Abstraction isn't about hiding code — it's about **requiring** that certain methods exist before an object is allowed to be created. An **abstract class** cannot be instantiated directly.

```python
from abc import ABC, abstractmethod

class Staff(ABC):                  # inherits ABC -> becomes abstract
    def __init__(self, name):
        self.name = name
    def start_work(self):            # a NORMAL (non-abstract) shared method
        print(f"{self.name} has started work.")
    @abstractmethod
    def experience(self):              # NO implementation -- just a required contract
        pass                              # subclasses MUST override this, or stay abstract too

class Waiter(Staff):
    def experience(self):                # fulfills the contract
        return "2 years"

raj = Waiter("Raj")           # works -- contract fulfilled
raj.start_work()                # "Raj has started work." (inherited normal method)
print(raj.experience())           # "2 years"

# Staff("x")                      # TypeError: Can't instantiate abstract class Staff
                                     # without an implementation for abstract method 'experience'
```

## Composition — `has-a` relationship

Instead of inheriting, an object can simply **hold a reference** to another object and delegate work to it. Prefer composition when the relationship is "works with" rather than "is a" — e.g. a waiter isn't a chef, but needs one.

```python
class Chef:
    def cook(self, dish):
        print(f"Chef cooking {dish}")

class Waiter:                          # "a Waiter HAS A Chef" (not IS A)
    def __init__(self, name, chef):
        self.name = name
        self.chef = chef                 # composed-in object
    def take_order(self, dish):
        print(f"{self.name} takes order: {dish}")
        self.chef.cook(dish)               # delegate the actual work

amit = Chef()
raj = Waiter("Raj", amit)
raj.take_order("Pasta")
# Raj takes order: Pasta
# Chef cooking Pasta
```

> **Inheritance vs. Composition:** Inheritance = "is a" (Car *is a* Vehicle). Composition = "has a" (Waiter *has a* Chef). When in doubt, composition is usually more flexible — it avoids deep, rigid class hierarchies.

## Static Methods & Class Methods

```python
class MathUtils:
    pi = 3.14159                      # class attribute

    @staticmethod                      # no self/cls — a plain utility function living in the class
    def add(a, b):
        return a + b

    @classmethod                        # takes `cls` — operates on the CLASS, not an instance
    def get_pi(cls):
        return cls.pi

MathUtils.add(2, 3)     # 5   — callable without creating any object
MathUtils.get_pi()        # 3.14159
```

### `@classmethod` as an Alternate Constructor (Factory Pattern)

A very common real use-case for `@classmethod`: offering multiple named ways to build an object.

```python
class Pizza:
    def __init__(self, toppings):
        self.toppings = toppings
    def __repr__(self):
        return f"Pizza({self.toppings})"

    @classmethod
    def margherita(cls):                      # factory: a ready-made "recipe"
        return cls(["mozzarella", "tomato"])
    @classmethod
    def pepperoni(cls):
        return cls(["mozzarella", "pepperoni"])

print(Pizza.margherita())    # Pizza(['mozzarella', 'tomato'])
print(Pizza.pepperoni())       # Pizza(['mozzarella', 'pepperoni'])
```

## Dunder (Magic) Methods — Hooking Into Python's Built-in Syntax

Special `__double_underscore__` methods let custom objects work with `+`, `len()`, `print()`, `[]`, `in`, `for`, function-call syntax, and more.

```python
class Vector:
    def __init__(self, x, y):
        self.x, self.y = x, y

    def __repr__(self):                  # "official" string repr -- used by repr(), debugging, lists
        return f"Vector({self.x}, {self.y})"

    def __add__(self, other):              # defines `+`
        return Vector(self.x + other.x, self.y + other.y)

    def __eq__(self, other):                # defines `==`
        return self.x == other.x and self.y == other.y

    def __len__(self):                       # defines len(obj)
        return int((self.x ** 2 + self.y ** 2) ** 0.5)

v1, v2 = Vector(1, 2), Vector(3, 4)
print(v1 + v2)             # Vector(4, 6)   -> uses __add__
print(v1 == Vector(1, 2))    # True          -> uses __eq__
print(len(v2))                 # 5            -> uses __len__
```

### Making an Object Callable: `__call__`

```python
class Multiplier:
    def __init__(self, factor):
        self.factor = factor
    def __call__(self, x):          # lets the OBJECT itself be "called" like a function
        return x * self.factor

double = Multiplier(2)
print(double(5))       # 10  -- double(5) is really double.__call__(5)
```

### Making an Object Work with `in` and `for`: `__contains__`, `__iter__`, `__next__`

```python
class Range3:
    def __init__(self, start, end):
        self.start, self.end = start, end

    def __contains__(self, item):          # powers the `in` operator
        return self.start <= item < self.end

    def __iter__(self):                      # makes the object ITERABLE (for a `for` loop)
        self.current = self.start
        return self

    def __next__(self):                        # defines what each loop step returns
        if self.current >= self.end:
            raise StopIteration                  # signals "no more items"
        val = self.current
        self.current += 1
        return val

r = Range3(1, 4)
print(2 in r)        # True   -> uses __contains__
for x in r:            # uses __iter__ then __next__ repeatedly
    print(x, end=" ")     # 1 2 3
```

### Indexing Support: `__getitem__`, `__setitem__`, `__delitem__`

```python
class Matrix:
    def __init__(self, rows, cols):
        self.data = [[0] * cols for _ in range(rows)]
    def __getitem__(self, pos):        # powers obj[row, col]
        r, c = pos
        return self.data[r][c]
    def __setitem__(self, pos, value):   # powers obj[row, col] = value
        r, c = pos
        self.data[r][c] = value

m = Matrix(2, 2)
m[0, 1] = 5          # calls __setitem__((0,1), 5)
print(m[0, 1])          # 5  -- calls __getitem__((0,1))
```

### Common Dunder Reference Table

| Dunder | Triggered by |
|---|---|
| `__init__` | object creation (constructor) |
| `__str__` / `__repr__` | `print(obj)` / `repr(obj)` — user-friendly vs. official representation |
| `__add__`, `__sub__`, `__mul__`, `__truediv__` | `+`, `-`, `*`, `/` |
| `__eq__`, `__lt__` | `==`, `<` (and the rest of the comparison family) |
| `__len__` | `len(obj)` |
| `__call__` | `obj(...)` — making an object directly callable |
| `__contains__` | `item in obj` |
| `__iter__` / `__next__` | `for x in obj` — makes the object an iterator |
| `__getitem__`, `__setitem__`, `__delitem__` | `obj[k]`, `obj[k] = v`, `del obj[k]` |
| `__enter__` / `__exit__` | the `with obj:` context-manager protocol |
| `__del__` | object destruction (rarely needed — the GC handles most cleanup) |

## Quick Summary

| Concept | One-line idea |
|---|---|
| Encapsulation | Object controls its own data; access via methods/properties, not direct edits |
| Inheritance | Child reuses + extends a parent's attributes/methods (`is-a`) |
| Polymorphism | Same method name, different behavior, chosen by the object's actual class |
| Abstraction | Enforce *what* must exist before a subclass is allowed to be instantiated |
| Composition | One object uses another to get work done (`has-a`), instead of inheriting |
