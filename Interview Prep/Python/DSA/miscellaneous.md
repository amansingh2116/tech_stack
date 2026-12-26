# Two Pointers, Sliding Window and Bit Manipulation in Python

> Resources: https://www.youtube.com/watch?v=H_NCHm3wAMI
https://www.youtube.com/watch?v=syTs9_w-pwA
https://www.youtube.com/watch?v=GaXwHThEgGk

## Table of Contents

- [1. Two Pointers](#1-two-pointers)
- [2. Two Pointers Problems](#2-two-pointers-problems)
- [3. Sliding Window](#3-sliding-window)
- [4. Fixed Length Window Problems](#4-fixed-length-window-problems)
- [5. Variable Length Window Problems](#5-variable-length-window-problems)
- [6. Binary Numbers](#6-binary-numbers)
- [7. Bit Operators](#7-bit-operators)
- [8. Bit Manipulation Problems](#8-bit-manipulation-problems)
- [9. Complexity Summary](#9-complexity-summary)
- [10. Cheat Sheet and Templates](#10-cheat-sheet-and-templates)
- [11. Practice Problems](#11-practice-problems)

---

## 1. Two Pointers

A "pointer" here is just an **index**. The technique keeps two indices and moves them by a rule, so you avoid checking every pair.

Checking all pairs of $n$ items costs $O(n^2)$:

$$\binom{n}{2} = \frac{n(n-1)}{2}$$

Two pointers often does the job in $O(n)$, because each pointer only moves forward (or inward) and never goes back.

```text
1) Opposite ends ("squeeze")      2) Same direction               3) Two arrays
   L ->          <- R                slow ->  fast ->                i ->  [.....]
  [. . . . . . . . . .]             [. . . . . . . . . .]            j ->  [.....]
```

| Pattern | Typical use |
|---|---|
| Opposite ends | sorted pair sum, palindrome, reverse, container |
| Slow and fast | remove or move items in place |
| One per array | merging two sorted arrays |

Sliding window (section 3) is a special kind of two pointers. In common speech, "two pointers" usually means the squeeze.

> **Key idea:** you may move a pointer only if you can argue that everything you skip cannot be the answer.

---

## 2. Two Pointers Problems

### 2.1 Squares of a Sorted Array (LeetCode 977)

**Statement.** Given an integer array sorted in non-decreasing order (duplicates allowed), return the squares, also sorted.

**Example.** `[-4,-1,0,3,10]` gives `[0,1,9,16,100]`.

**Brute force.** Square everything, then sort: $O(n \log n)$.

**Intuition.** The largest square comes from one of the two **ends** (very negative or very positive). So take the larger end each time, building the answer from biggest to smallest.

```text
[-4, -1, 0, 3, 10]
  L              R      |10| > |-4|  -> 100
  L          R          |-4| > |3|   -> 16
      L      R          |3|  > |-1|  -> 9
      L   R             |-1| > |0|   -> 1
          LR            0            -> 0
```

Continue while `left <= right`; `<=` makes sure the last item is used.

```python
def sorted_squares_brute(nums):
    return sorted(x * x for x in nums)

def sorted_squares(nums):
    left, right = 0, len(nums) - 1
    result = []
    while left <= right:                 # <= ensures the single middle element isn't skipped
        if abs(nums[left]) > abs(nums[right]):
            result.append(nums[left] ** 2)
            left += 1
        else:                           # right is bigger, or a tie
            result.append(nums[right] ** 2)
            right -= 1
    result.reverse()                    # built largest -> smallest; flip once in O(n)
    return result

print(sorted_squares_brute([-4, -1, 0, 3, 10]))  # [0, 1, 9, 16, 100]
print(sorted_squares([-4, -1, 0, 3, 10]))  # [0, 1, 9, 16, 100]
```

The trace is the diagram above: the list is built as `100, 16, 9, 1, 0`, then reversed.

**Complexity.** $O(n)$ time. Extra space is $O(1)$ apart from the output, which is $O(n)$.

**Variations.** Fill a pre-sized list from the back to skip the reverse; sort by $ax^2+bx+c$ (LeetCode 360).

### 2.2 Reverse String (LeetCode 344)

**Statement.** Reverse a list of characters in place.

**Example.** `['h','e','l','l','o']` becomes `['o','l','l','e','h']`.

**Brute force.** Copy in reverse order into a new list: $O(n)$ extra space.

**Optimised.** Swap the two ends and move inward.

```text
h e l l o  ->  o e l l h  ->  o l l e h  (pointers meet: stop)
```

```python
def reverse_string(s):
    l, r = 0, len(s) - 1
    while l < r:
        s[l], s[r] = s[r], s[l]
        l += 1
        r -= 1
    return s

print(reverse_string(list("hello")))  # ['o', 'l', 'l', 'e', 'h']
```

**Trace:** swap indices (0,4), then (1,3), then `l = r = 2`.

**Complexity.** $O(n)$ time, $O(1)$ space. **Variations:** reverse words; rotate an array with three reversals.

### 2.3 Valid Palindrome (LeetCode 125)

**Statement.** Ignoring case and non-alphanumeric characters, does the string read the same both ways?

**Examples.** `"A man, a plan, a canal: Panama"` gives `True`; `"race a car"` gives `False`.

**Brute force.** Clean the string and compare with its reverse: $O(n)$ extra space.

**Optimised.** Skip unwanted characters with each pointer and compare.

```text
"ra,ce car"    r=r   a=a   (skip ',' and ' ')   c=c   -> True
 ^       ^
```

```python
def is_palindrome(s):
    l, r = 0, len(s) - 1
    while l < r:
        if not s[l].isalnum():
            l += 1
        elif not s[r].isalnum():
            r -= 1
        elif s[l].lower() != s[r].lower():
            return False
        else:
            l += 1
            r -= 1
    return True

print(is_palindrome("A man, a plan, a canal: Panama"))  # True
print(is_palindrome("race a car"))  # False
```

**Trace** (`"race a car"`, cleaned view `raceacar`): r=r, a=a, c=c, then `e` differs from `a`: `False`.

**Complexity.** $O(n)$ time, $O(1)$ space. **Variations:** allow deleting one character (LeetCode 680).

### 2.4 Two Sum II (LeetCode 167)

**Statement.** In a sorted array, find two numbers adding to `target`. Return their **1-based** positions. Exactly one solution exists.

**Example.** `[2,7,11,15]`, target 9 gives `[1,2]`.

**Brute force.** Try all pairs: $O(n^2)$.

**Intuition (why pointer moves never miss the answer).** Because the array is sorted:
- If `numbers[l] + numbers[r] < target`, since `numbers[r]` is already the **largest** candidate available, `numbers[l]` paired with *anything* in `[l+1..r]` is strictly too small. Thus `numbers[l]` can never be part of the solution -> safe to move `l += 1`.
- Symmetrically, if `numbers[l] + numbers[r] > target`, `numbers[l]` is already the **smallest** remaining value, so `numbers[r]` exceeds `target` with every remaining partner -> safe to move `r -= 1`.

```text
[2, 7, 11, 15]  target 9
 L          R   17 > 9, R--
 L      R       13 > 9, R--
 L  R            9 = 9, found
```

```python
def two_sum_sorted(numbers, target):
    l, r = 0, len(numbers) - 1
    while l < r:
        total = numbers[l] + numbers[r]
        if total == target:
            return [l + 1, r + 1]
        if total < target:
            l += 1
        else:
            r -= 1
    return []

print(two_sum_sorted([2, 7, 11, 15], 9))  # [1, 2]
```

The diagram is the trace.

**Complexity.** $O(n)$ time, $O(1)$ space. **Variations:** unsorted input uses a hash map (LeetCode 1).

### 2.5 Container With Most Water (LeetCode 11)

**Statement.** `height[i]` is a vertical line at `i`. Choose two lines that hold the most water.

**Example.** `[1,8,6,2,5,4,8,3,7]` gives `49`.

$$area = \min(h_l, h_r) \times (r - l)$$

**Brute force.** All pairs, $O(n^2)$.

**Intuition (why moving the shorter wall is always safe).** Start at the widest pair `(0, n - 1)`. Any inward step shrinks width `(r - l)` by $1$, so a narrower pair can beat the current area **only** if its limiting height `min(h[l], h[r])` is strictly taller. Suppose `h[l] < h[r]`: every possible partner `k` between `l` and `r` satisfies $\min(h[l], h[k]) \le h[l]$, and its width `(k - l) < (r - l)` is strictly smaller! So `l` has already achieved its best possible container with `r` — discarding `l` (`l += 1`) can never miss the global optimum.

```text
      8 |~~~~~~~~~~~~~~~~~~~~| 7
        |   water, level 7   |        width 7, area 7 * 7 = 49
        |____________________|
      index 1              index 8
```

```python
def max_area(height):
    l, r = 0, len(height) - 1
    best = 0
    while l < r:
        # Water height is capped by the shorter wall
        best = max(best, min(height[l], height[r]) * (r - l))
        # Discard the shorter wall: keeping it can never yield a larger area with smaller width
        if height[l] < height[r]:
            l += 1
        else:
            r -= 1
    return best

print(max_area([1, 8, 6, 2, 5, 4, 8, 3, 7]))  # 49
```

**Trace** (first steps)

```text
l=0 r=8  area 8    left is shorter   -> l=1
l=1 r=8  area 49   right is shorter  -> r=7
l=1 r=7  area 18   right is shorter  -> r=6
l=1 r=6  area 40   tie, move right   -> r=5   ... best stays 49
```

**Complexity.** $O(n)$ time, $O(1)$ space. **Variations:** Trapping Rain Water (practice P6).

### 2.6 3Sum (LeetCode 15)

**Statement.** Return all **unique** triplets that add to zero.

**Example.** `[-1,0,1,2,-1,-4]` gives `[[-1,-1,2],[-1,0,1]]`.

**Brute force.** All triples, $O(n^3)$, using a set to remove duplicates.

**Optimised.** Sort first so duplicates sit together and Two Sum II works on the suffix `[i+1 .. n-1]`. Fixing `nums[i]` at a duplicate `nums[i] == nums[i-1]` would repeat triplets, so skip it; once a match `[nums[i], nums[l], nums[r]]` is recorded, advancing `l` past equal values ensures no repeated `(nums[i], nums[l])` pair (and hence `nums[r]` is uniquely forced too!).

```text
sorted: [-4, -1, -1, 0, 1, 2]
              i   L        R
```

```python
def three_sum(nums):
    nums = sorted(nums)
    result = []
    n = len(nums)
    for i in range(n - 2):
        if nums[i] > 0:
            break                               # sorted: all remaining elements > 0, sum cannot be 0
        if i > 0 and nums[i] == nums[i - 1]:
            continue                            # avoid duplicate triplets starting with nums[i]
        l, r = i + 1, n - 1
        while l < r:
            total = nums[i] + nums[l] + nums[r]
            if total < 0:
                l += 1
            elif total > 0:
                r -= 1
            else:
                result.append([nums[i], nums[l], nums[r]])
                l += 1
                r -= 1
                while l < r and nums[l] == nums[l - 1]:   # skip duplicate second values
                    l += 1
    return result

print(three_sum([-1, 0, 1, 2, -1, -4]))  # [[-1, -1, 2], [-1, 0, 1]]
```

**Trace**

```text
i=0 (-4): no pair reaches 4
i=1 (-1): (-1,-1,2) found, then (-1,0,1) found
i=2 (-1): duplicate, skip
i=3 (0):  1 + 2 > 0, nothing
```

**Complexity.** $O(n^2)$ time; $O(n)$ for the sorted copy, plus the output. **Variations:** 3Sum Closest (16), 4Sum (18).

### 2.7 Remove Duplicates from Sorted Array (LeetCode 26)

**Statement.** Keep one copy of each value at the front of a sorted array, in place. Return the count `k`.

**Example.** `[0,0,1,1,1,2,2,3,3,4]` gives `k = 5`, front `[0,1,2,3,4]`.

**Brute force.** Build a new list of unique values: $O(n)$ space.

**Optimised.** `slow` marks where to write; `fast` reads.

```text
[0, 0, 1, 1, 2]        write 1 at slow=1, then 2 at slow=2
    s     f            result front: [0, 1, 2]
```

```python
def remove_duplicates(nums):
    if not nums:
        return 0
    slow = 1
    for fast in range(1, len(nums)):
        if nums[fast] != nums[slow - 1]:
            nums[slow] = nums[fast]
            slow += 1
    return slow

a = [0, 0, 1, 1, 1, 2, 2, 3, 3, 4]
k = remove_duplicates(a)
print(k, a[:k])  # 5 [0, 1, 2, 3, 4]
```

**Trace:** writes happen at `fast` = 2, 5, 7 and 9 (values 1, 2, 3, 4).

**Complexity.** $O(n)$ time, $O(1)$ space. **Variations:** allow two copies (LeetCode 80); move zeroes (practice P1).

---

## 3. Sliding Window

A **window** is a contiguous block `s[l..r]` of an array or string. Instead of recomputing each block from scratch, you **slide** it: add what enters on the right and remove what leaves on the left.

**Terms.** A *substring* or *subarray* is contiguous. A *subsequence* keeps order but may skip items.

```text
string "ABCAB"
substrings:    "A", "BCA", "CAB"      (contiguous)
subsequence:   "ACB"                  (skips letters, NOT a substring)
```

Seeing "subarray" or "substring" in a problem is a strong hint to **try** sliding window, though it is not always right.

$$\text{window length} = r - l + 1$$

The `+1` is because both ends are included: when `l == r` the window has one item.

| Type | Size | Example question |
|---|---|---|
| Fixed | always `k` | best average of `k` items |
| Variable | grows and shrinks | longest or shortest block satisfying a rule |

**Fixed template:** build the first window, then repeatedly add `a[i]` and remove `a[i-k]`.

```text
k = 4     [1, 12, -5, -6] 50, 3
           1 [12, -5, -6, 50] 3        +50, -1
           1, 12 [-5, -6, 50, 3]       +3, -12
```

**Variable template:** `r` expands; while the window is invalid, `l` shrinks it.

```text
for r in range(n):
    while adding a[r] would break the rule:
        remove a[l];  l += 1
    add a[r]
    update the answer
```

**Why is a loop inside a loop still $O(n)$?** `l` only moves forward, so across the whole run the inner loop executes at most $n$ times in total. That is $n$ additions plus at most $n$ removals.

**When it fails:** the variable window requires **monotonicity** — expanding must push the window toward "more invalid" (or "more valid") and shrinking must reverse that direction. For "shortest subarray with sum $\ge$ target", negative numbers break monotonicity: on `[2, -5, 4]` with `target = 4`, the running total `[2, -3, 1]` *drops* below `4` after `-5`, so expanding `r` to index 2 has sum `1 < 4` and never triggers shrinking `l` forward to isolate `[4]`! With negatives, use prefix sums + a monotonic deque (LeetCode 862) or hash map (LeetCode 560).

---

## 4. Fixed Length Window Problems

### 4.1 Maximum Average Subarray I (LeetCode 643)

**Statement.** Find the largest average of any contiguous subarray of length exactly `k`.

**Example.** `[1,12,-5,-6,50,3]`, `k=4` gives `12.75`. `[5]`, `k=1` gives `5.0`.

**Brute force.** Sum each window separately: $O(nk)$.

**Optimised.** Keep a running sum.

```python
def max_average_brute(nums, k):
    return max(sum(nums[i:i + k]) for i in range(len(nums) - k + 1)) / k

def find_max_average(nums, k):
    cur = sum(nums[:k])                  # first window
    best = cur
    for i in range(k, len(nums)):
        cur += nums[i] - nums[i - k]     # one enters, one leaves
        best = max(best, cur)
    return best / k                      # k is fixed, so divide once at the end

print(max_average_brute([1, 12, -5, -6, 50, 3], 4))  # 12.75
print(find_max_average([1, 12, -5, -6, 50, 3], 4))  # 12.75
print(find_max_average([5], 1))  # 5.0
```

**Trace**

```text
window             sum   average
[1,12,-5,-6]        2     0.5
[12,-5,-6,50]      51    12.75   <- best
[-5,-6,50,3]       42    10.5
```

**Complexity.** $O(n)$ time. The loop version uses $O(1)$ space apart from the temporary `nums[:k]` slice, which is $O(k)$; use a loop to sum if that matters.

**Variations.** Maximum vowels in a substring of length `k` (LeetCode 1456).

### 4.2 Permutation in String (LeetCode 567)

**Statement.** Does `s2` contain a substring that is a rearrangement of `s1`?

**Examples.** `"ab"`, `"eidbaooo"` gives `True`; `"ab"`, `"eidboaoo"` gives `False`.

**Brute force.** Sort every substring of length `len(s1)` and compare: $O(n \cdot m \log m)$.

**Intuition.** Two strings are permutations if their letter counts match. Slide a window of length `m` and update the counts.

```text
s1 = "ab" needs {a:1, b:1}
e i d [b a] o o o      window counts {b:1, a:1}  match
```

```python
from collections import Counter

def check_inclusion(s1, s2):
    m = len(s1)
    need = Counter(s1)
    window = Counter()
    for r, ch in enumerate(s2):
        window[ch] += 1
        if r >= m:                       # window reached size m+1 -> drop outgoing char at r - m
            left = s2[r - m]
            window[left] -= 1
            if window[left] == 0:        # remove zero-count keys so dict equality works
                del window[left]
        if window == need:               # compares at most 26 letter keys -> O(1) for fixed alphabet
            return True
    return False

print(check_inclusion("ab", "eidbaooo"))  # True
print(check_inclusion("ab", "eidboaoo"))  # False
```

**Trace** (first example): windows `e, ei, id, db, ba`; `ba` matches.

**Complexity.** $O(n + m)$ time for a fixed alphabet, $O(\text{alphabet})$ space.

**Variations.** All anagram start positions (LeetCode 438).

---

## 5. Variable Length Window Problems

### 5.1 Longest Substring Without Repeating Characters (LeetCode 3)

**Statement.** Return the length of the longest substring with all characters different.

**Example.** `"abcabcbb"` gives `3`.

**Brute force.** Check every substring: $O(n^3)$, or $O(n^2)$ with a growing set.

**Intuition.** Keep a set of the characters in the window. A set answers "is it already there?" in $O(1)$. If the new character is already present, remove from the left until it is gone. One removal may not be enough.

```text
"abcabcbb"
 [abc]abcbb     len 3
 a[bca]bcbb     'a' repeated: drop left 'a'
 ...
 abcab[cb]b     'b' repeated: drop 'a', then drop 'b'
```

```python
def longest_unique_brute(s):
    best = 0
    for i in range(len(s)):
        seen = set()
        for ch in s[i:]:
            if ch in seen:
                break
            seen.add(ch)
        best = max(best, len(seen))
    return best

def length_of_longest_substring(s):
    seen = set()
    l = best = 0
    for r in range(len(s)):
        while s[r] in seen:          # window would be invalid
            seen.remove(s[l])
            l += 1
        seen.add(s[r])
        best = max(best, r - l + 1)
    return best

print(longest_unique_brute("abcabcbb"))  # 3
print(length_of_longest_substring("abcabcbb"))  # 3
print(length_of_longest_substring(""))  # 0
```

**Dry run**

```text
r  char  removed    window   best
0   a      -         a        1
1   b      -         ab       2
2   c      -         abc      3
3   a      a         bca      3
4   b      b         cab      3
5   c      c         abc      3
6   b      a, b      cb       3
7   b      c, b      b        3
```

**Complexity.** $O(n)$ time, $O(\min(n, \text{alphabet}))$ space.

**Variations.** At most `k` distinct characters; store last positions in a dictionary and jump `l` directly.

### 5.2 Minimum Size Subarray Sum (LeetCode 209)

**Statement.** Array of **positive** integers. Find the shortest subarray with sum at least `target`, or 0.

**Example.** `target=7, [2,3,1,2,4,3]` gives `2` (`[4,3]`).

**Brute force.** Every start, extend until the sum is large enough: $O(n^2)$.

**Intuition.** Here the pattern flips: expand until the window is **valid**, then shrink **while it stays valid**, recording each length.

```text
2 3 1 [2 4 3]   sum 9 >= 7
2 3 1 2 [4 3]   sum 7 >= 7, length 2
```

```python
def min_subarray_len(target, nums):
    l = total = 0
    best = float("inf")
    for r, x in enumerate(nums):
        total += x
        while total >= target:            # valid: try to shorten
            best = min(best, r - l + 1)
            total -= nums[l]
            l += 1
    return 0 if best == float("inf") else best

print(min_subarray_len(7, [2, 3, 1, 2, 4, 3]))  # 2
print(min_subarray_len(11, [1, 1, 1]))  # 0
```

**Trace**

```text
r=3  [2,3,1,2]  sum 8  best 4, shrink
r=4  [3,1,2,4]  sum 10 best 4, shrink to [1,2,4] sum 7 best 3, shrink
r=5  [2,4,3]    sum 9  best 3, shrink to [4,3]   sum 7 best 2, shrink
```

**Complexity.** $O(n)$ time, $O(1)$ space. **Variations:** with negative numbers, use prefix sums and a deque (LeetCode 862).

### 5.3 Longest Repeating Character Replacement (LeetCode 424)

**Statement.** Uppercase string. You may change at most `k` characters. Find the longest substring that can be made of one repeated letter.

**Examples.** `"ABAB", k=2` gives `4`; `"AABABBA", k=1` gives `4`.

**Brute force.** For each substring count the most common letter: $O(n^2)$ substrings or more.

**Intuition.** Any substring can be unified by keeping its **most frequent letter** (`maxCount`) and replacing every other letter (`length - maxCount` replacements). Thus a window is valid iff:

$$\text{length} - \text{maxCount} \le k$$

```text
window "AABA": length 4, A appears 3 times -> 4 - 3 = 1 <= k changes needed
```

**Trace (`"AABABBA", k=1`):**

| `r` | char | window `s[l..r]` | `maxCount` | replacements needed | action | `best` |
|---|---|---|---|---|---|---|
| `0..2` | `A,A,B` | `"AAB"` | `2` (`A`) | `3 - 2 = 1 <= 1` | valid | `3` |
| `3` | `A` | `"AABA"` | `3` (`A`) | `4 - 3 = 1 <= 1` | valid | `4` |
| `4` | `B` | `"AABAB"` | `3` (`A`) | `5 - 3 = 2 > 1` | shrink to `"BAB"` (`3-2=1`) | `4` |
| `5..6` | `B,A` | `"BABB"` -> `"ABBA"` | `3` / `2` | shrinks to len 3 | stays $\le 4$ | `4` |

*(Note: you can also maintain a non-decreasing `max_freq` variable instead of `max(count.values())` to drop the 26-key scan—an older smaller `max_freq` can never produce a strictly longer valid window than `best`.)*

```python
from collections import Counter

def character_replacement(s, k):
    count = Counter()
    l = best = 0
    for r, ch in enumerate(s):
        count[ch] += 1
        # Shrink from the left until non-majority characters fit inside k replacements
        while (r - l + 1) - max(count.values()) > k:
            count[s[l]] -= 1
            l += 1
        best = max(best, r - l + 1)
    return best

print(character_replacement("ABAB", 2))  # 4
print(character_replacement("AABABBA", 1))  # 4
```

**Trace** (`"AABABBA"`, k=1): the window grows to `AABA` (length 4). Adding `B` needs 2 changes, so it shrinks. No later window exceeds 4.

**Complexity.** $O(26n) = O(n)$ time, $O(26) = O(1)$ space. **Variations:** Max Consecutive Ones III (practice P2).

### 5.4 Minimum Window Substring (LeetCode 76)

**Statement.** Return the shortest substring of `s` containing every character of `t`, including repeats, or `""`.

**Example.** `s="ADOBECODEBANC", t="ABC"` gives `"BANC"`.

**Brute force.** Check all substrings: at least $O(n^2)$.

**Intuition.** Expand until the window covers `t`, then shrink while it still covers it. Track `missing`, the number of required characters not yet covered, so the check is $O(1)$.

```text
A D O B E C O D E B A N C
[_________]                 first cover "ADOBEC" (6)
                  [_____]   best "BANC" (4)
```

```python
from collections import Counter

def min_window(s, t):
    need = Counter(t)                 # can go negative: spare copies
    missing = len(t)
    l = start = 0
    best = float("inf")
    for r, ch in enumerate(s):
        if need[ch] > 0:
            missing -= 1
        need[ch] -= 1
        while missing == 0 and l <= r:
            if r - l + 1 < best:
                best, start = r - l + 1, l
            need[s[l]] += 1
            if need[s[l]] > 0:        # we just lost a required character
                missing += 1
            l += 1
    return "" if best == float("inf") else s[start:start + int(best)]

print(min_window("ADOBECODEBANC", "ABC"))  # BANC
print(repr(min_window("a", "aa")))  # ''
```

**Trace:** covers are found ending at the `C` in `ADOBEC`, at the second `A` (`CODEBA`), and at the last `C`, where shrinking reaches `BANC`.

**Complexity.** $O(|s| + |t|)$ time, $O(\text{alphabet})$ space.

---

## 6. Binary Numbers

### 6.1 Place value

In base 10 each position is a power of 10. In **binary** (base 2) each position is a power of 2, and each digit, a **bit**, is 0 or 1.

$$33 = 3 \times 10^1 + 3 \times 10^0$$

$$33 = 1 \times 2^5 + 1 \times 2^0 = 32 + 1$$

```text
power   2^7  2^6  2^5  2^4  2^3  2^2  2^1  2^0
value   128   64   32   16    8    4    2    1
33   =    0    0    1    0    0    0    0    1
```

Bits are usually grouped in widths of 8, 16, 32 or 64. Extra zeros on the left (padding) don't change the value.

### 6.2 Decimal to binary: divide by 2

Keep dividing by 2 and record the remainders. Read them **from last to first**.

```text
33 / 2 = 16  r 1   ^
16 / 2 =  8  r 0   |
 8 / 2 =  4  r 0   |  read upwards: 100001
 4 / 2 =  2  r 0   |
 2 / 2 =  1  r 0   |
 1 / 2 =  0  r 1   |
```

To go back, add the powers of 2 where the bit is 1.

```python
def to_binary(n):                 # n >= 0
    if n == 0:
        return "0"
    bits = []
    while n:
        n, rem = divmod(n, 2)
        bits.append(str(rem))
    return "".join(reversed(bits))

def to_decimal(bits):
    value = 0
    for b in bits:
        value = value * 2 + int(b)
    return value

print(to_binary(33))  # 100001
print(to_decimal("100001"))  # 33
print(bin(5), bin(5)[2:])  # 0b101 101
print(int("101", 2))  # 5
print(format(33, "08b"))  # 00100001
```

### 6.3 Hexadecimal (base 16)

Digits are `0-9` then `A=10, B=11, C=12, D=13, E=14, F=15`. One hex digit is exactly 4 bits, so hex is a short way to write binary.

$$\text{0x37A} = 3 \times 16^2 + 7 \times 16^1 + 10 \times 16^0 = 890$$

```python
print(hex(5), hex(11), hex(25), hex(890))  # 0x5 0xb 0x19 0x37a
print(int("37a", 16))  # 890
print(3 * 16**2 + 7 * 16 + 10)  # 890
```

In Python `**` is power. `^` is **not** power; it is XOR.

### 6.4 Signed and unsigned numbers

- **Unsigned:** every bit is value. 8 bits hold 0 to 255.
- **Signed:** the leftmost bit tells the sign (0 positive, 1 negative). Computers use **two's complement**, where 8 bits hold -128 to 127.

**To write a negative number in two's complement:**

1. Write the positive value.
2. Flip every bit.
3. Add 1.

```text
 33        0010 0001
 flip      1101 1110
 add 1     1101 1111   = -33
```

To read a negative pattern, flip and add 1 again to get its size, then put a minus sign. Equivalently, the leftmost bit is worth $-128$:

$$1101\,1111 = -128 + 64 + 16 + 8 + 4 + 2 + 1 = -33$$

**Why two's complement?** Notice that flipping all $w$ bits of $x$ gives `~x = (2^w - 1) - x`, so adding `1` gives `(~x + 1) + x = 2^w`, which wraps back to $0$ when ignoring the carry out of bit $w-1$ (like a car odometer rolling from `9999` back to `0000`)! Ordinary addition works for both signs, so hardware needs no separate subtraction circuit, and there is only one representation of zero.

```text
4-bit signed wheel (range -8 .. 7):
  0000 = 0,  0001 = 1, ...,  0111 = +7
  1000 = -8, 1001 = -7, ..., 1111 = -1  (adding 0001 to 1111 wraps to 0000 = 0!)
```

### 6.5 Adding and subtracting

Add column by column from the right: $1+1 = 0$ carry 1, and $1+1+1 = 1$ carry 1.

```text
    0000 0101   (5)              0000 0101   (5)
  + 0000 0111   (7)            + 1111 1001   (-7)
  -----------                  -----------
    0000 1100   (12)             1111 1110   (-2)
```

Subtraction is adding the negative: $5 - 7 = 5 + (-7)$. A carry out of the leftmost bit is thrown away.

```python
def twos_complement(n, width=8):
    return format(n & ((1 << width) - 1), f"0{width}b")

def from_twos_complement(bits):
    value = int(bits, 2)
    return value - (1 << len(bits)) if bits[0] == "1" else value

print(twos_complement(-33))  # 11011111
print(twos_complement(-7))  # 11111001
print(from_twos_complement("11111110"))  # -2
```

> **Python note:** Python integers have unlimited size, so they never overflow. `bin(-33)` shows `-0b100001`. To see a fixed-width pattern, mask with `& 0xFF` (8 bits) or `& 0xFFFFFFFF` (32 bits).

---

## 7. Bit Operators

| Operator | Symbol | Result bit is 1 when | `5 op 7` |
|---|---|---|---|
| AND | `&` | both are 1 | 5 |
| OR | `\|` | at least one is 1 | 7 |
| XOR | `^` | exactly one is 1 | 2 |
| NOT | `~x` | flips the bit | `~5` = -6 |
| Left shift | `x << n` | moves bits left | `5 << 2` = 20 |
| Right shift | `x >> n` | moves bits right | `5 >> 1` = 2 |

Truth table:

```text
a b | a&b  a|b  a^b
0 0 |  0    0    0
0 1 |  0    1    1
1 0 |  0    1    1
1 1 |  1    1    0
```

```text
  5 = 0000 0101
  7 = 0000 0111
  &   0000 0101 = 5
  |   0000 0111 = 7
  ^   0000 0010 = 2
 ~5   1111 1010 = -6
```

**NOT.** In two's complement, since `-x = ~x + 1`, flipping all bits without adding 1 always gives **one less** than `-x`: $\sim x = -x - 1$ (so `~5 = -6`, `~(-1) = 0`, and `~(-6) = 5`).

**Shifts.**

$$x \ll n = x \cdot 2^n \qquad x \gg n = \lfloor x / 2^n \rfloor$$

```text
5        0000 0101
5 << 2   0001 0100   = 20   (zeros enter on the right)
5 >> 1   0000 0010   = 2    (the rightmost bit falls off)
```

For right shifts there are two kinds:

- **Arithmetic (signed):** copies the sign bit in from the left. Python's `>>` does this.
- **Logical (unsigned):** always fills with 0. Python has no operator for it; mask first.

```python
print(5 & 7, 5 | 7, 5 ^ 7, ~5)  # 5 7 2 -6
print(5 << 2, 5 >> 1)  # 20 2
print(-8 >> 1)  # -4
print((-8 & 0xFF) >> 1)  # 124
```

The last line is a logical shift of the 8-bit pattern for -8.

### Useful tricks

| Goal | Expression |
|---|---|
| Is `x` odd? | `x & 1` |
| Read bit `i` | `(x >> i) & 1` |
| Set bit `i` | `x \| (1 << i)` |
| Clear bit `i` | `x & ~(1 << i)` |
| Toggle bit `i` | `x ^ (1 << i)` |
| Remove the lowest 1 bit | `x & (x - 1)` |
| Keep only the lowest 1 bit | `x & -x` |

```python
x = 0b101100
print(x & 1, (x >> 2) & 1)  # 0 1
print(bin(x | 1), bin(x & ~(1 << 2)), bin(x ^ (1 << 5)))  # 0b101101 0b101000 0b1100
print(bin(x & (x - 1)), bin(x & -x))  # 0b101000 0b100
```

**Why `x & (x - 1)` and `x & -x` work (bit-level picture):**
- Subtracting `1` from `x` borrows across all trailing zeros until the **lowest `1` bit** becomes `0` and all trailing `0`s after it become `1`s: e.g. `101100 - 1 = 101011`. ANDing `101100 & 101011 = 101000` cancels that tail, clearing the lowest `1` bit!
- Since `-x = ~x + 1`, negating flips the prefix above that lowest `1` bit (`101 -> 010`), turns that `1` to `0`, and flips trailing `00 -> 11`; adding `1` carries right back into that lowest `1` bit (`010100`). ANDing `101100 & 010100 = 000100` cancels every bit *except* the lowest `1`!

**XOR facts:** $a \oplus a = 0$, $a \oplus 0 = a$, and XOR is both **commutative** and **associative** (order doesn't matter). Equal pairs cancel out completely regardless of where they sit in an array.

---

## 8. Bit Manipulation Problems

The lecture teaches the operators; these classic problems show them in use.

### 8.1 Single Number (LeetCode 136)

**Statement.** Every element appears twice except one. Find it.

**Example.** `[4,1,2,1,2]` gives `4`.

**Brute force.** Count with a dictionary: $O(n)$ space.

**Optimised.** XOR everything. Pairs cancel.

```text
4 ^ 1 ^ 2 ^ 1 ^ 2 = 4 ^ (1^1) ^ (2^2) = 4
running value: 4, 5, 7, 6, 4
```

```python
def single_number(nums):
    result = 0
    for x in nums:
        result ^= x
    return result

print(single_number([4, 1, 2, 1, 2]))  # 4
```

**Complexity.** $O(n)$ time, $O(1)$ space. **Variations:** two singles (practice P5); others appear three times (LeetCode 137).

### 8.2 Number of 1 Bits (LeetCode 191)

**Statement.** Count the 1 bits of a non-negative integer.

**Example.** `11` (binary `1011`) gives `3`.

**Brute force.** Check every bit with `n & 1` and shift: one step per bit.

**Optimised.** `n & (n - 1)` removes the lowest 1, so loop once per 1 bit.

```text
1011 & 1010 = 1010
1010 & 1001 = 1000
1000 & 0111 = 0000      three steps
```

```python
def hamming_weight(n):
    count = 0
    while n:
        n &= n - 1                           # drops the lowest 1 bit on each step
        count += 1
    return count                             # in Python 3.10+, n.bit_count() does this in C

print(hamming_weight(11))  # 3
print(hamming_weight(128))  # 1
```

**Complexity.** $O(\text{number of 1 bits})$, $O(1)$ space. **Variations:** Hamming distance is the count for `a ^ b`.

### 8.3 Counting Bits (LeetCode 338)

**Statement.** Return the number of 1 bits for every number from 0 to `n`.

**Example.** `n=5` gives `[0,1,1,2,1,2]`.

**Brute force.** Count each number separately: $O(n \log n)$.

**Optimised (DP).** `i >> 1` is `i` without its last bit (which we already computed!), and `i & 1` tells whether that dropped last bit was `1`:

$$bits[i] = bits[i \gg 1] + (i \,\&\, 1)$$

| `i` | binary | `i >> 1` | `bits[i >> 1]` | `i & 1` | `bits[i]` |
|---|---|---|---|---|---|
| `0` | `000` | — | — | — | `0` |
| `1` | `001` | `0` | `0` | `1` | `1` |
| `2` | `010` | `1` | `1` | `0` | `1` |
| `3` | `011` | `1` | `1` | `1` | `2` |
| `4` | `100` | `2` | `1` | `0` | `1` |
| `5` | `101` | `2` | `1` | `1` | `2` |

```python
def count_bits(n):
    bits = [0] * (n + 1)
    for i in range(1, n + 1):
        bits[i] = bits[i >> 1] + (i & 1)
    return bits

print(count_bits(5))  # [0, 1, 1, 2, 1, 2]
```

**Trace:** `bits[5] = bits[2] + 1 = 2`.

**Complexity.** $O(n)$ time, $O(1)$ space besides the output.

### 8.4 Missing Number (LeetCode 268)

**Statement.** An array holds `n` distinct numbers from `0..n`. Find the missing one.

**Example.** `[3,0,1]` gives `2`.

**Brute force.** Sort and scan: $O(n \log n)$.

**Optimised.** XOR all indices `0..n` with all values. Everything pairs up except the missing number.

```text
indices 0 1 2 3   values 3 0 1     unpaired: 2
```

```python
def missing_number(nums):
    result = len(nums)
    for i, x in enumerate(nums):
        result ^= i ^ x
    return result

print(missing_number([3, 0, 1]))  # 2
```

**Trace:** start 3; `^0^3` = 0; `^1^0` = 1; `^2^1` = 2.

**Complexity.** $O(n)$ time, $O(1)$ space. **Variations:** the sum formula $n(n+1)/2 - \sum nums$.

### 8.5 Reverse Bits (LeetCode 190)

**Statement.** Reverse the bits of a 32-bit unsigned integer.

**Example.** `43261596` gives `964176192`.

**Brute force.** Format as a 32-character string, reverse, parse.

**Bit version.** Take the lowest bit of `n` and push it onto the result, 32 times.

```text
(4-bit picture)  n=0011   result 0000 -> 0001 -> 0011 -> 0110 -> 1100
```

```python
def reverse_bits_string(n):
    return int(format(n, "032b")[::-1], 2)

def reverse_bits(n):
    result = 0
    for _ in range(32):                      # shift all 32 bit positions explicitly
        result = (result << 1) | (n & 1)     # make room at bottom of result, copy n's LSB
        n >>= 1                              # advance to next bit of n
    return result

print(reverse_bits_string(43261596))  # 964176192
print(reverse_bits(43261596))  # 964176192
```

**Complexity.** $O(32) = O(1)$.

### 8.6 Sum of Two Integers (LeetCode 371)

**Statement.** Add two integers without `+` or `-`.

**Examples.** `5, 7` gives `12`; `5, -7` gives `-2`.

**Intuition (half-adder in a loop).** Adding bit by bit has two parts: `a ^ b` gives the **sum without carries** (`1+1=0`, `1+0=1`), and `(a & b) << 1` shifts the **carries** left by 1 into the next higher bit column (`1+1` produces a carry of `1` one column left). Repeating `(sum_no_carry, carry)` stops when `carry == 0`.

**Why Python needs the `0xFFFFFFFF` mask:** C/Java have 32-bit fixed ints, so carries past bit 31 disappear automatically. Python ints have arbitrary width—a negative carry bit would keep propagating left to bits 32, 33, 34, $\ldots$ forever! Masking with `0xFFFFFFFF` simulates 32-bit hardware; afterwards, if bit 31 is set (`a >= 0x80000000`), subtracting `0x100000000` ($2^{32}$) restores the negative two's-complement value.

```text
a=0101 b=0111
a=0010 b=1010
a=1000 b=0100
a=1100 b=0000   -> 12
```

```python
def get_sum(a, b):
    mask = 0xFFFFFFFF
    while b & mask:
        a, b = a ^ b, (a & b) << 1
    a &= mask
    return a if a < 0x80000000 else a - 0x100000000   # restore the sign

print(get_sum(5, 7))  # 12
print(get_sum(5, -7))  # -2
```

**Complexity.** At most about 32 rounds, so $O(1)$.

---

## 9. Complexity Summary

| Problem or technique | Brute force | Optimised | Extra space |
|---|---|---|---|
| Squares of sorted array | $O(n \log n)$ | $O(n)$ | $O(1)$ + output |
| Reverse, palindrome | $O(n)$ with copy | $O(n)$ | $O(1)$ |
| Two Sum II | $O(n^2)$ | $O(n)$ | $O(1)$ |
| Container With Most Water | $O(n^2)$ | $O(n)$ | $O(1)$ |
| 3Sum | $O(n^3)$ | $O(n^2)$ | $O(n)$ + output |
| Remove duplicates | $O(n)$ with copy | $O(n)$ | $O(1)$ |
| Max average subarray | $O(nk)$ | $O(n)$ | $O(1)$ with a loop sum |
| Permutation in string | $O(nm \log m)$ | $O(n+m)$ | $O(1)$ alphabet |
| Longest unique substring | $O(n^2)$ to $O(n^3)$ | $O(n)$ | $O(\min(n, a))$ |
| Min size subarray sum | $O(n^2)$ | $O(n)$ | $O(1)$ |
| Character replacement | $O(n^2)$ | $O(n)$ | $O(1)$ |
| Minimum window | $O(n^2)$ or worse | $O(n+m)$ | $O(a)$ |
| Single / missing number | $O(n)$ space or sort | $O(n)$ | $O(1)$ |
| Count 1 bits | $O(\text{bits})$ | $O(\text{ones})$ | $O(1)$ |

Here $a$ is the alphabet size.

---

## 10. Cheat Sheet and Templates

```text
sorted array, find a pair ................. opposite-end pointers
compare both ends (palindrome) ............ opposite-end pointers
edit an array in place .................... slow / fast pointers
"subarray of size k" ...................... fixed window
"longest ... such that" ................... variable window: shrink while INVALID
"shortest ... such that" .................. variable window: shrink while VALID
"appears twice except one" ................ XOR
"all subsets", n <= about 20 .............. bitmask
```

```python
def fixed_window_max_sum(a, k):
    cur = best = sum(a[:k])
    for i in range(k, len(a)):
        cur += a[i] - a[i - k]
        best = max(best, cur)
    return best

def longest_window(a, limit):          # longest with sum <= limit (positive numbers)
    l = total = best = 0
    for r, x in enumerate(a):
        total += x
        while total > limit:           # invalid
            total -= a[l]
            l += 1
        best = max(best, r - l + 1)
    return best

def shortest_window(a, target):        # shortest with sum >= target (positive numbers)
    l = total = 0
    best = len(a) + 1
    for r, x in enumerate(a):
        total += x
        while total >= target:         # valid
            best = min(best, r - l + 1)
            total -= a[l]
            l += 1
    return best if best <= len(a) else 0

print(fixed_window_max_sum([2, 1, 5, 1, 3, 2], 3))  # 9
print(longest_window([3, 1, 2, 1, 4], 4))  # 3
print(shortest_window([3, 1, 2, 1, 4], 6))  # 3
```

**Common mistakes**

- Window length is `r - l + 1`, not `r - l`.
- Using `if` where `while` is needed to shrink.
- Using two pointers on unsorted data when the logic needs order.
- Using a sum-based window with negative numbers.
- Writing `^` for power.
- Forgetting that shifts bind more loosely than `+` and `-`: `1 << n - 1` means `1 << (n - 1)`.

---

## 11. Practice Problems

### Concept questions

1. What does "two pointers" really store?
2. Why can Two Sum II move `l` right when the sum is too small?
3. What is the length of the window from `l=3` to `r=7`?
4. Why is the variable window $O(n)$ despite a nested loop?
5. Is `"ace"` a substring of `"abcde"`?
6. Write -5 in 8-bit two's complement.
7. What range does a signed 8-bit number cover?
8. What is `13 ^ 13 ^ 9`?
9. What does `x & (x - 1) == 0` test, and which edge case does it miss?
10. What is `3 << 4`?

**Answers**

1. Indices, not memory addresses.
2. The smallest remaining number cannot reach the target even with the largest, so it can be discarded.
3. 5.
4. `l` only increases, so the inner loop runs at most $n$ times in total.
5. No. It is a subsequence.
6. `11111011`.
7. -128 to 127.
8. 9.
9. Power of two, but it is also true for 0, so add `x > 0`. (Python evaluates `&` before `==`, unlike C, though brackets make it clearer.)
10. 48.

### Coding questions

**P1. Move Zeroes (LeetCode 283).** Move all zeros to the end in place, keeping the order of the rest.

**Idea.** Same-direction two pointers: `slow` marks where the next non-zero belongs; `fast` scans ahead. Swapping every non-zero into `slow` moves zeros rightwards without altering relative order of non-zeros.

```python
def move_zeroes(nums):
    slow = 0                                 # index where next non-zero should land
    for fast in range(len(nums)):
        if nums[fast] != 0:
            nums[slow], nums[fast] = nums[fast], nums[slow]
            slow += 1
    return nums

print(move_zeroes([0, 1, 0, 3, 12]))  # [1, 3, 12, 0, 0]
```

**Trace (`[0, 1, 0, 3, 12]`):** `fast=1 (1)` swaps with `0` -> `[1, 0, 0, 3, 12], slow=1`; `fast=3 (3)` swaps with `1` -> `[1, 3, 0, 0, 12], slow=2`; `fast=4 (12)` swaps with `2` -> `[1, 3, 12, 0, 0]`.
**Complexity.** $O(n)$ time, $O(1)$ space.

**P2. Max Consecutive Ones III (LeetCode 1004).** Longest run of 1s if you may flip at most `k` zeros.

**Idea.** Variable sliding window counting zeros inside `[l..r]`. Expand `r`; whenever `zeros > k`, shrink `l` from the left until at most `k` zeros remain.

```python
def longest_ones(nums, k):
    l = zeros = best = 0
    for r, x in enumerate(nums):
        zeros += x == 0                      # count 0s currently flipped to 1
        while zeros > k:                     # invalid (> k flips used): shrink left
            zeros -= nums[l] == 0
            l += 1
        best = max(best, r - l + 1)
    return best

print(longest_ones([1,1,1,0,0,0,1,1,1,1,0], 2))  # 6 (flip the two zeros at indices 4,5 -> len 6)
for k_val, exp in [(0, 4), (2, 6), (3, 10)]:
    assert longest_ones([1,1,1,0,0,0,1,1,1,1,0], k_val) == exp
```

**Trace:** the window stays `[0..4]` (len 5, two 0s) until `r=5` brings a 3rd zero, pushing `l` past index `3` (`l=4`, `[0,0]`) so `[4..9]` reaches length `6`.
**Complexity.** $O(n)$ time, $O(1)$ space.

**P3. Power of Two (LeetCode 231).** Return whether `n` is a power of two ($1, 2, 4, 8, \ldots$).

**Idea.** A positive power of two has **exactly one `1` bit** (`n = 16 = 10000`, `n - 1 = 01111`), so `n & (n - 1)` zeroes out that single bit and evaluates to `0`. Guard `n > 0` because `0 & -1 == 0` too (and negatives are never powers of two).

```python
def is_power_of_two(n):
    return n > 0 and (n & (n - 1)) == 0      # positive AND only one 1-bit set

print(is_power_of_two(16), is_power_of_two(12), is_power_of_two(0))  # True False False
```

**Complexity.** $O(1)$ time, $O(1)$ space.

**P4. Add Binary (LeetCode 67).** Add two binary strings.

**Idea.** Two pointers `i, j` walking right-to-left (least significant bit first) just like grade-school base-2 addition, keeping `carry`. Continuing while `i >= 0 or j >= 0 or carry:` catches any final overflow bit (`"11" + "1" -> "100"`).

```python
def add_binary(a, b):
    i, j, carry, out = len(a) - 1, len(b) - 1, 0, []
    while i >= 0 or j >= 0 or carry:         # continue even after both strings end if carry == 1
        total = carry
        if i >= 0:
            total += int(a[i])
            i -= 1
        if j >= 0:
            total += int(b[j])
            j -= 1
        out.append(str(total % 2))           # current bit (0 or 1)
        carry = total // 2                   # 1 if total >= 2 else 0
    return "".join(reversed(out))

print(add_binary("11", "1"))  # 100
print(add_binary("1010", "1011"))  # 10101
```

**Trace (`"1010" + "1011"`):** right-to-left sums `0+1=1 (c=0)`, `1+1=2 -> 0 (c=1)`, `0+0+1=1 (c=0)`, `1+1=2 -> 0 (c=1)`, final `carry=1` -> reversed `"10101"`.
**Complexity.** $O(\max(|a|, |b|))$ time and space.

**P5. Single Number III (LeetCode 260).** Exactly two values appear once, the rest twice.

**Idea.** XORing everything yields `both = a ^ b` (non-zero since $a \ne b$). Any `1` bit in `both`—say the lowest differing bit `low = both & -both`—is guaranteed to be `1` in one single and `0` in the other. Partitioning all numbers by `(x & low)` isolates `a` in one bucket (duplicates still cancel!) and gives `b = both ^ a`.

```python
def single_number_iii(nums):
    both = 0
    for x in nums:
        both ^= x                            # all paired numbers cancel -> both = a ^ b
    low = both & -both                       # isolate lowest differing bit between a and b
    a = 0
    for x in nums:
        if x & low:                          # group with bit `low` set: pairs cancel, leaving a
            a ^= x
    return sorted([a, both ^ a])

print(single_number_iii([1, 2, 1, 3, 2, 5]))  # [3, 5]
```

**Trace (`[1, 2, 1, 3, 2, 5]`):** `3 = 011`, `5 = 101` -> `both = 110 (6)`, `low = 110 & -110 = 010 (2)`. Numbers with bit `2` set: `[2, 3, 2]` -> XOR gives `a = 3`; other number `both ^ a = 6 ^ 3 = 5`.
**Complexity.** $O(n)$ time, $O(1)$ space.

**P6. Trapping Rain Water (LeetCode 42).** Find how much water sits above elevation bars `height` after rain.

**Idea.** Water above index `i` equals $\max(0, \min(\text{max\_left}[i], \text{max\_right}[i]) - \text{height}[i])$. With opposite-end pointers `l, r`, suppose `left_max < right_max`. Although bars between `l` and `r` might raise `true_right_max` even higher than `right_max`, the true right max is already $\ge \text{right\_max} > \text{left\_max}$! So $\min(\text{left\_max}, \text{true\_right\_max})$ is **guaranteed** to equal `left_max`, letting us finalize bar `l` immediately in $O(1)$ space.

```python
def trap(height):
    l, r = 0, len(height) - 1
    left_max = right_max = water = 0
    while l < r:
        left_max = max(left_max, height[l])
        right_max = max(right_max, height[r])
        if left_max < right_max:             # left_max is strictly smaller, so it bottlenecks bar l
            water += left_max - height[l]
            l += 1
        else:                                # right_max bottlenecks bar r
            water += right_max - height[r]
            r -= 1
    return water

print(trap([0,1,0,2,1,0,1,3,2,1,2,1]))  # 6
import random
for _ in range(200):
    hs = [random.randint(0, 6) for _ in range(random.randint(1, 10))]
    brute = sum(min(max(hs[:i+1]), max(hs[i:])) - hs[i] for i in range(len(hs)))
    assert trap(hs) == brute
```

**Complexity.** $O(n)$ time, $O(1)$ space.

**P7. Subsets with a bitmask (LeetCode 78).** Each number `mask` from $0$ to $2^n - 1$ represents one subset: bit `i` of `mask` is `1` iff element `nums[i]` is included (`(mask >> i) & 1`).

```text
nums = [1, 2, 3],  n = 3 -> masks 000..111 (8 subsets):
  000 -> []      010 -> [2]      100 -> [3]      110 -> [2, 3]
  001 -> [1]     011 -> [1, 2]   101 -> [1, 3]   111 -> [1, 2, 3]
```

```python
def subsets(nums):
    n = len(nums)
    # 1 << n equals 2^n; test bit i of mask via (mask >> i) & 1
    return [[nums[i] for i in range(n) if (mask >> i) & 1] for mask in range(1 << n)]

print(subsets([1, 2, 3]))  # [[], [1], [2], [1, 2], [3], [1, 3], [2, 3], [1, 2, 3]]
```

**Complexity.** $O(n \cdot 2^n)$ time ($2^n$ subsets, up to $n$ bit checks/copies each), $O(n \cdot 2^n)$ space for the output ($O(1)$ auxiliary).
