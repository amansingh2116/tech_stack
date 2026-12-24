# Searching and Sorting in Python

> **Reference Videos:** [Video 1](https://www.youtube.com/watch?v=HL8PfjJda4E) · [Video 2](https://www.youtube.com/watch?v=9nmrkG6QtpQ) · [Video 3](https://www.youtube.com/watch?v=gcRUIO-8r3U) · [Playlist](https://www.youtube.com/playlist?list=PLKYEe2WisBTH7I9sCPjSZCs-iBAH4ybmS)

## Table of Contents

- [1. The Big Picture](#1-the-big-picture)
- [2. Sorting Basics](#2-sorting-basics)
- [3. Bubble Sort](#3-bubble-sort)
- [4. Selection Sort](#4-selection-sort)
- [5. Insertion Sort](#5-insertion-sort)
- [6. Merge Sort](#6-merge-sort)
- [7. Quick Sort](#7-quick-sort)
- [8. Counting Sort](#8-counting-sort)
- [9. Sorting in Real Python](#9-sorting-in-real-python)
- [10. Sorting Problems](#10-sorting-problems)
- [11. Linear Search](#11-linear-search)
- [12. Binary Search](#12-binary-search)
- [13. Boundaries: First True, Lower Bound, Upper Bound](#13-boundaries-first-true-lower-bound-upper-bound)
- [14. Binary Search Problems on Sorted Data](#14-binary-search-problems-on-sorted-data)
- [15. Binary Search on Unsorted Shapes](#15-binary-search-on-unsorted-shapes)
- [16. Binary Search on the Answer](#16-binary-search-on-the-answer)
- [17. Complexity Summary](#17-complexity-summary)
- [18. Cheat Sheet and Templates](#18-cheat-sheet-and-templates)
- [19. Practice Problems](#19-practice-problems)

---

## 1. The Big Picture

**Sorting** means arranging items in an order (usually ascending). **Searching** means finding an item, or a position, inside a collection.

Why care? Imagine a site with 80 crore ($8 \times 10^8$) users. Checking names one by one could take 80 crore comparisons. If the names are kept sorted, you can throw away half of them with every comparison:

$$\log_2(8 \times 10^8) \approx 29.6$$

So about **30 steps** instead of 800,000,000. (Real databases use more elaborate index structures, but the idea is the same.)

**Reading Big O.** It describes how the work grows as the input size $n$ grows.

| Big O | Name | Work for n = 1,000,000 (roughly) |
|---|---|---|
| $O(1)$ | constant | 1 |
| $O(\log n)$ | logarithmic | 20 |
| $O(n)$ | linear | 1,000,000 |
| $O(n \log n)$ | linearithmic | 20,000,000 |
| $O(n^2)$ | quadratic | 1,000,000,000,000 |

```text
Steps
  ^    O(n^2)      O(n log n)    O(n)
  |     |             /          /
  |     |           /          /
  |     |         /          /       . - '  O(log n)
  |     |       /          /   . - '
  |-----/-----/----------/-.-'--------------  O(1)
  +-----------------------------------------> Input size (n)
```

**Time complexity** counts steps. **Space complexity** here means *extra* memory beyond the input.

---

## 2. Sorting Basics

Three words you will use to compare algorithms:

- **In-place:** rearranges the given array using very little extra memory.
- **Stable:** items with equal keys keep their original relative order.
- **Adaptive:** runs faster when the input is already (nearly) sorted.

Why stability matters:

```text
Input (sorted by name):    (Asha, 90)  (Bala, 80)  (Charu, 90)

Sort by marks, stable:     (Bala, 80)  (Asha, 90)  (Charu, 90)   Asha still before Charu
Sort by marks, unstable:   (Bala, 80)  (Charu, 90) (Asha, 90)    may also happen
```

Why so many algorithms? Each one trades something: speed, memory, stability, simplicity, or assumptions about the data.

The swap idiom in Python needs no temporary variable:

```python
a = [3, 2]
a[0], a[1] = a[1], a[0]
print(a)  # [2, 3]
```

---

## 3. Bubble Sort

**Intuition.** Imagine bubbles rising in water—the biggest bubble floats to the top first. Bubble Sort scans the array left to right, comparing each pair of adjacent elements `a[j]` and `a[j + 1]`. Whenever they are out of order (`a[j] > a[j + 1]`), it swaps them. After the first full pass, the **largest** element is guaranteed to sit at the very end (`a[n - 1]`). After the second pass, the **second-largest** sits at `a[n - 2]`, and so on.

**Loop invariant:** After `i` completed passes, the last `i` elements (`a[n - i : n]`) are already in their final sorted positions, and every element before them is $\le$ all of them.

```text
Pass 1 on [3, 2, 8, 1, 7, 6, 4]:
  j=0: [3, 2, 8, 1, 7, 6, 4]   3 > 2 -> swap -> [2, 3, 8, 1, 7, 6, 4]
  j=1: [2, 3, 8, 1, 7, 6, 4]   3 < 8 -> keep
  j=2: [2, 3, 8, 1, 7, 6, 4]   8 > 1 -> swap -> [2, 3, 1, 8, 7, 6, 4]
  j=3: [2, 3, 1, 8, 7, 6, 4]   8 > 7 -> swap -> [2, 3, 1, 7, 8, 6, 4]
  j=4: [2, 3, 1, 7, 8, 6, 4]   8 > 6 -> swap -> [2, 3, 1, 7, 6, 8, 4]
  j=5: [2, 3, 1, 7, 6, 8, 4]   8 > 4 -> swap -> [2, 3, 1, 7, 6, 4 | 8]  (8 is final!)
```

**Why two optimisations matter:**

1. **Shrink the inner loop (`n - 1 - i`):** After `i` passes, the last `i` elements are already locked in place, so comparing them again is wasted work.
2. **Early-exit `swapped` flag:** If an entire pass makes **zero swaps**, then `a[0] <= a[1] <= ... <= a[n - 1 - i]` holds everywhere—the array is completely sorted, so we `break` immediately instead of running useless remaining passes.

```python
def bubble_sort(a):
    n = len(a)
    # After n - 1 elements are placed at the end, the 1st element is automatically sorted
    for i in range(n - 1):
        swapped = False                  # tracks whether this pass changed anything
        # Compare adjacent pairs in the unsorted prefix a[0 .. n - 1 - i]
        for j in range(n - 1 - i):
            # Strict ">" (not ">=") guarantees equal items never swap -> keeps sort STABLE
            if a[j] > a[j + 1]:          # flip to "<" for descending order
                a[j], a[j + 1] = a[j + 1], a[j]
                swapped = True
        if not swapped:                  # zero swaps -> array is already sorted -> exit early
            break
    return a

print(bubble_sort([3, 2, 8, 1, 7, 6, 4]))  # [1, 2, 3, 4, 6, 7, 8]
print(bubble_sort([1, 2, 3, 4]))           # [1, 2, 3, 4] (exits after 1 pass, 3 comparisons)
```

**Full pass-by-pass dry run on `[3, 2, 8, 1, 7, 6, 4]`:**

```text
start : [3, 2, 8, 1, 7, 6, 4]
pass 1: [2, 3, 1, 7, 6, 4 | 8]           (6 comparisons, 5 swaps; 8 locked)
pass 2: [2, 1, 3, 6, 4 | 7, 8]           (5 comparisons, 3 swaps; 7 locked)
pass 3: [1, 2, 3, 4 | 6, 7, 8]           (4 comparisons, 2 swaps; 6 locked)
pass 4: [1, 2, 3 | 4, 6, 7, 8]           (3 comparisons, 0 swaps -> swapped=False -> STOP!)
```

**Detailed Complexity Analysis:**

- **Exact comparison count (no early exit):** Pass `0` does $n - 1$ comparisons, pass `1` does $n - 2$, ..., last pass does $1$:

$$\text{Comparisons} = (n - 1) + (n - 2) + ... + 1 = \frac{n(n - 1)}{2} = \frac{n^2}{2} - \frac{n}{2}$$

- **Worst case — $O(n^2)$ time & $O(n^2)$ swaps:** Reverse-sorted array (e.g. `[5, 4, 3, 2, 1]`). Every comparison triggers a swap, so both comparisons and swaps equal $\frac{n(n-1)}{2}$.
- **Average case — $O(n^2)$ time:** Random permutations have $\frac{n(n-1)}{4}$ inversions on average, so roughly $\frac{n(n-1)}{4}$ swaps and $\Theta(n^2)$ comparisons.
- **Best case — $O(n)$ time (with `swapped` flag):** Already-sorted array. Pass `0` performs $n - 1$ comparisons, makes `0` swaps, and immediately breaks. *(Without the `swapped` flag, even the best case is $O(n^2)$.)*
- **Space — $O(1)$:** Only loop variables `i`, `j`, and `swapped` (in-place).
- **Stability:** **Stable**—only swaps when `a[j] > a[j + 1]`, never on `==`, so equal keys preserve their original order.

---

## 4. Selection Sort

**Intuition.** Divide the array into two regions: a **sorted left prefix** (initially empty) and an **unsorted right suffix** (initially the whole array). On each step `i`, scan the entire unsorted suffix to *select* the index of the smallest element, and swap it once into position `i`.

**Loop invariant:** At the start of iteration `i`, `a[0 : i]` holds the `i` smallest elements of the array in sorted order, and every item in `a[i : n]` is $\ge$ every item in `a[0 : i]`.

```text
[ sorted prefix | unsorted suffix ]
  0 .. i-1        i .. n-1
                  ^ find min_idx in i..n-1, then swap a[i] <-> a[min_idx]
```

```python
def selection_sort(a):
    n = len(a)
    # After placing the smallest n - 1 items at indices 0..n-2, the last item is the max
    for i in range(n - 1):
        min_idx = i                       # assume first item of unsorted suffix is smallest
        for j in range(i + 1, n):         # scan EVERY remaining item to find true minimum
            if a[j] < a[min_idx]:
                min_idx = j               # store index (not value!) so we know where to swap
        # Place the minimum into index i (skipping self-swap if min_idx == i is optional)
        a[i], a[min_idx] = a[min_idx], a[i]
    return a

print(selection_sort([3, 2, 8, 1, 7, 6, 4]))  # [1, 2, 3, 4, 6, 7, 8]
```

**Full pass-by-pass dry run on `[3, 2, 8, 1, 7, 6, 4]`:**

```text
start:     [3, 2, 8, 1, 7, 6, 4]
i=0 (6 cmp): min is 1 (idx 3) -> swap idx 0 & 3 -> [1 | 2, 8, 3, 7, 6, 4]
i=1 (5 cmp): min is 2 (idx 1) -> swap idx 1 & 1 -> [1, 2 | 8, 3, 7, 6, 4]
i=2 (4 cmp): min is 3 (idx 3) -> swap idx 2 & 3 -> [1, 2, 3 | 8, 7, 6, 4]
i=3 (3 cmp): min is 4 (idx 6) -> swap idx 3 & 6 -> [1, 2, 3, 4 | 7, 6, 8]
i=4 (2 cmp): min is 6 (idx 5) -> swap idx 4 & 5 -> [1, 2, 3, 4, 6 | 7, 8]
i=5 (1 cmp): min is 7 (idx 5) -> swap idx 5 & 5 -> [1, 2, 3, 4, 6, 7 | 8]
```

**Detailed Complexity Analysis:**

- **Exact comparison count (ALL cases):** Iteration `i` always scans `i + 1` to `n - 1` ($n - 1 - i$ comparisons), with **no early exit** possible because you cannot know an element is the minimum without checking every other unsorted element:

$$\text{Comparisons} = (n - 1) + (n - 2) + ... + 1 = \frac{n(n - 1)}{2} = \Theta(n^2)$$

- **Best / Average / Worst case:** All **$O(n^2)$** comparisons (so **not adaptive**).
- **Exact swap count:** At most **$n - 1$ swaps total** ($O(n)$ writes)—much fewer than Bubble Sort or Insertion Sort, making Selection Sort useful when **memory writes are very expensive** (e.g. flash/EEPROM writes).
- **Space — $O(1)$:** In-place.
- **Why it is NOT stable (counterexample):** Long-distance swaps can jump an equal element over another. Trace `[5a, 5b, 1]`:
  - `i = 0`: minimum is `1` (index `2`). Swap `a[0]` (`5a`) with `a[2]` (`1`) → `[1, 5b, 5a]`. `5a` jumped behind `5b`!

---

## 5. Insertion Sort

**Intuition.** Imagine sorting playing cards in your hand one by one. Your left hand holds sorted cards; each time you pick up a new card (`key = a[i]`), you compare it right-to-left against cards in your hand, shifting larger cards one slot right until you find the gap where `key` belongs, and drop `key` in.

**Loop invariant:** At the start of iteration `i`, the subarray `a[0 : i]` contains the original first `i` elements, already sorted.

```text
Step i=3 on [2, 3, 8 | 1, 7, 6, 4]:   save key = a[3] = 1
  j=2: a[2]=8 > 1 -> shift 8 right:  [2, 3, _, 8, 7, 6, 4]
  j=1: a[1]=3 > 1 -> shift 3 right:  [2, _, 3, 8, 7, 6, 4]
  j=0: a[0]=2 > 1 -> shift 2 right:  [_, 2, 3, 8, 7, 6, 4]
  j=-1 (stopped): drop key at a[j+1]=a[0]: [1, 2, 3, 8 | 7, 6, 4]
```

```python
def insertion_sort(a):
    # Single-element prefix a[0:1] is trivially sorted, so start at index 1
    for i in range(1, len(a)):
        key = a[i]                      # save a[i] before shifting overwrites that slot
        j = i - 1
        # Shift elements > key one slot right; strict ">" keeps equal items in original order (stable!)
        while j >= 0 and a[j] > key:
            a[j + 1] = a[j]             # shift right instead of full swap (1 write vs 3!)
            j -= 1
        a[j + 1] = key                  # j stopped 1 step past the insertion point, so place at j+1
    return a

print(insertion_sort([3, 2, 8, 1, 7, 6, 4]))  # [1, 2, 3, 4, 6, 7, 8]
```

**Full pass-by-pass dry run on `[3, 2, 8, 1, 7, 6, 4]`:**

```text
start : [3 | 2, 8, 1, 7, 6, 4]
i=1 key=2: shift 3             -> [2, 3 | 8, 1, 7, 6, 4]     (1 shift)
i=2 key=8: 3 <= 8, no shift    -> [2, 3, 8 | 1, 7, 6, 4]     (0 shifts)
i=3 key=1: shift 8, 3, 2       -> [1, 2, 3, 8 | 7, 6, 4]     (3 shifts)
i=4 key=7: shift 8             -> [1, 2, 3, 7, 8 | 6, 4]     (1 shift)
i=5 key=6: shift 8, 7          -> [1, 2, 3, 6, 7, 8 | 4]     (2 shifts)
i=6 key=4: shift 8, 7, 6       -> [1, 2, 3, 4, 6, 7, 8]      (3 shifts)
```

You can also write it with repeated neighbour swaps (same comparisons, though each shift takes 3 assignments instead of 1):

```python
def insertion_sort_swaps(a):
    for i in range(1, len(a)):
        for j in range(i, 0, -1):       # walk backwards: j = i, i-1, ..., 1
            if a[j - 1] > a[j]:
                a[j - 1], a[j] = a[j], a[j - 1]
            else:
                break                   # a[0..j] is sorted, so stop immediately
    return a

print(insertion_sort_swaps([5, 3, 2, 1, 7]))  # [1, 2, 3, 5, 7]
```

**Detailed Complexity Analysis:**

- **Best case — $O(n)$ (already sorted):** For every `i`, `a[i - 1] <= key`, so the `while` loop fails on its very first check and performs `0` shifts: exactly $n - 1$ comparisons total.
- **Worst case — $O(n^2)$ (reverse sorted):** Element `i` shifts all `i` preceding elements right:

$$\text{Shifts} = 1 + 2 + ... + (n - 1) = \frac{n(n - 1)}{2} = \Theta(n^2)$$

- **Average case — $O(n^2)$:** Each element travels halfway back on average ($\frac{n(n-1)}{4}$ shifts). More precisely, Insertion Sort runs in **$O(n + I)$** where $I$ is the number of **inversions** (pairs with `i < j` and `a[i] > a[j]`), making it super fast on nearly sorted data ($I = O(n)$).
- **Space — $O(1)$:** In-place.
- **Stability:** **Stable**—the condition `a[j] > key` stops shifting when it hits an equal element (`a[j] == key`), placing the newer element *after* the older one.
- **Real-world note:** Because Insertion Sort has tiny constant overhead and $O(n)$ speed on nearly-sorted or small inputs ($n \le 32$), hybrid sorts like Python's Timsort and C++ Introsort use Insertion Sort on small subarrays!

---

## 6. Merge Sort

**Intuition: divide and conquer.** Sorting a huge array from scratch feels hard, because every element might need to move far. *Merging two already-sorted arrays*, however, is trivial and takes one linear pass: since both halves are sorted, the overall smallest remaining element MUST be at the very front of either the left half or the right half!

So Merge Sort splits the array in half recursively until every piece has length `1` (a 1-element list is already sorted by definition), then merges adjacent sorted pieces back up from bottom to top.

```text
                   [5, 1, 6, 2, 4, 3]
                  /                  \            DIVIDE (halve until size 1)
           [5, 1, 6]                [2, 4, 3]
           /      \                 /      \
        [5]      [1, 6]          [2]      [4, 3]
                 /    \                   /    \
               [1]    [6]               [4]    [3]
                 \    /                   \    /
        [5]      [1, 6]          [2]      [3, 4]   CONQUER (merge sorted pairs)
           \      /                 \      /
           [1, 5, 6]                [2, 3, 4]
                  \                  /
                   [1, 2, 3, 4, 5, 6]
```

**How merging works (two-finger scan).** Place pointer `i` at the start of `left` and pointer `j` at the start of `right`. Compare `left[i]` and `right[j]`, append the smaller one to `result`, and advance that pointer. When one list finishes, copy all remaining items from the other list directly.

```text
left [1, 5, 6]   right [2, 3, 4]   result
      ^i                ^j         1 <= 2 -> take 1, i++ -> [1]
         ^i             ^j         5 >  2 -> take 2, j++ -> [1, 2]
         ^i                ^j      5 >  3 -> take 3, j++ -> [1, 2, 3]
         ^i                   ^j   5 >  4 -> take 4, j++ -> [1, 2, 3, 4]
         ^i          (right empty) copy left[i:] -> [1, 2, 3, 4, 5, 6]
```

> **Key idea:** merging two sorted lists of total length $k$ takes $O(k)$ time because every comparison appends 1 element permanently—neither pointer ever moves backwards.

```python
def merge(left, right):
    result = []
    i = j = 0
    while i < len(left) and j < len(right):
        # Use "<=" (NOT "<") so ties pick from the left half first -> preserves original order (STABLE!)
        if left[i] <= right[j]:
            result.append(left[i])
            i += 1
        else:
            result.append(right[j])
            j += 1
    # At most one of left[i:] or right[j:] is non-empty; append remaining sorted tail
    result.extend(left[i:])
    result.extend(right[j:])
    return result

def merge_sort(a):
    if len(a) <= 1:                 # base case: 0 or 1 element is already sorted
        return a
    mid = len(a) // 2
    left_sorted = merge_sort(a[:mid])    # recursively sort left half
    right_sorted = merge_sort(a[mid:])   # recursively sort right half
    return merge(left_sorted, right_sorted)

print(merge_sort([-5, 3, 2, 1, -3, -3, 7, 2, 2]))  # [-5, -3, -3, 1, 2, 2, 2, 3, 7]
```

**Index-range version (sorts `a` in place using temporary merge buffers).** Instead of allocating new half-arrays at every recursive call via `a[:mid]`, pass boundaries `l` and `r`, and write the merged output back into `a[l..r]`.

```python
def merge_sort_range(a, l, r):
    if l >= r:                       # base case: 0 or 1 item in range [l, r]
        return
    mid = (l + r) // 2
    merge_sort_range(a, l, mid)      # sort a[l..mid]
    merge_sort_range(a, mid + 1, r)  # sort a[mid+1..r]

    # Copy sorted subarrays so overwriting a[l..r] doesn't clobber unread elements
    left, right = a[l:mid + 1], a[mid + 1:r + 1]
    i = j = 0
    for k in range(l, r + 1):        # fill a[l..r] in ascending order
        # Take from left if right is exhausted OR left[i] <= right[j]
        if j >= len(right) or (i < len(left) and left[i] <= right[j]):
            a[k] = left[i]
            i += 1
        else:
            a[k] = right[j]
            j += 1

nums = [5, 1, 6, 2, 4, 3]
merge_sort_range(nums, 0, len(nums) - 1)
print(nums)  # [1, 2, 3, 4, 5, 6]
```

**Detailed Complexity Analysis:**

- **Time — $O(n \log n)$ in ALL cases (best, average, worst):** Every split halves the array (`log_2 n` levels), and across each level every element participates in exactly one merge ($O(n)$ total work per level):

```text
Level 0:  [  n  ]                  -> 1 merge of size n       = n work
Level 1:  [n/2] [n/2]              -> 2 merges of size n/2    = n work
Level 2:  [n/4][n/4][n/4][n/4]     -> 4 merges of size n/4    = n work
  ...                                 (log2 n + 1 levels total)
Level k:  [1] [1] ... [1]          -> n base cases            = O(n)
```

$$T(n) = 2\,T(n/2) + \Theta(n) \quad \to \quad \Theta(n \log n)$$

- **Space — $O(n)$ auxiliary:** Even though many recursive calls exist, merges execute one after another (depth-first), and temporary buffers are freed when each `merge` returns. The largest temporary buffer created at any moment has size $n$ (at the top merge), plus $O(\log n)$ call stack frames, giving $O(n + \log n) = O(n)$ total extra space.
- **Properties:** **Stable** (`<=` keeps equal items from left before right), **not in-place** ($O(n)$ extra memory), **not adaptive** (always splits and merges even if already sorted).

---

## 7. Quick Sort

**Intuition.** Pick one element as the **pivot**. Rearrange the array so every element $\le \text{pivot}$ sits to its left and every element $> \text{pivot}$ sits to its right. After that single *partition* step, **the pivot is permanently in its final sorted index**, even before the left and right sides are sorted! Recursively Quick Sort the left and right sides.

*(Unlike Merge Sort, which does easy splitting and hard combining, Quick Sort does hard splitting (`partition`) and zero combining!)*

### 7.1 The easy version (new lists — great for understanding)

```python
def quick_sort_simple(a):
    if len(a) <= 1:                        # base case: 0 or 1 item
        return a
    pivot = a[-1]                          # pick last element as pivot
    left = [x for x in a[:-1] if x <= pivot]
    right = [x for x in a[:-1] if x > pivot]
    return quick_sort_simple(left) + [pivot] + quick_sort_simple(right)

print(quick_sort_simple([-5, 3, 2, 1, -3, -3, 7, 2, 2]))  # [-5, -3, -3, 1, 2, 2, 2, 3, 7]
```

No merge step is needed: everything in `left` is $\le \text{pivot}$ and everything in `right` is $> \text{pivot}$, so concatenating `sorted(left) + [pivot] + sorted(right)` gives the sorted array.

### 7.2 The in-place version (Lomuto partition)

To partition `a[l..r]` without creating new lists, maintain a boundary pointer `s` (for "small").

**Loop invariant during `partition`:**
- `a[l .. s - 1]` holds elements $\le \text{pivot}$
- `a[s .. i - 1]` holds elements $> \text{pivot}$
- `a[i .. r - 1]` are unseen elements
- `a[r]` holds `pivot`

Whenever `a[i] <= pivot`, swap it into `a[s]` and advance `s` by `1`. At the end, swap `a[s]` with `pivot` (`a[r]`), putting `pivot` directly between the two regions!

```text
array [3, 2, 8, 1, 7, 6, 4]   pivot = 4 (at r=6), s=0

i=0  3 <= 4  swap a[0],a[0], s=1   [3 | 2, 8, 1, 7, 6, 4]
i=1  2 <= 4  swap a[1],a[1], s=2   [3, 2 | 8, 1, 7, 6, 4]
i=2  8 >  4  skip                  [3, 2 | 8 | 1, 7, 6, 4]
i=3  1 <= 4  swap a[2],a[3], s=3   [3, 2, 1 | 8 | 7, 6, 4]
i=4  7 >  4  skip                  [3, 2, 1 | 8, 7 | 6, 4]
i=5  6 >  4  skip                  [3, 2, 1 | 8, 7, 6 | 4]
final swap a[s=3], a[r=6]:         [3, 2, 1, 4, 7, 6, 8]
                                             ^ pivot index 3 is now final!
```

```python
import random

def partition(a, l, r):
    # Pick a RANDOM pivot and move it to the end so sorted inputs don't hit worst-case O(n^2)
    p = random.randint(l, r)
    a[p], a[r] = a[r], a[p]
    pivot = a[r]
    s = l                           # s = boundary: everything before s is <= pivot
    for i in range(l, r):
        if a[i] <= pivot:           # belongs on the left side
            a[s], a[i] = a[i], a[s]
            s += 1
    a[s], a[r] = a[r], a[s]         # move pivot into its final sorted position s
    return s

def quick_sort(a, l=0, r=None):
    if r is None:
        r = len(a) - 1
    if l < r:                       # base case: stop when subarray has <= 1 element (l >= r)
        p = partition(a, l, r)
        quick_sort(a, l, p - 1)     # sort left of pivot (p itself is already final!)
        quick_sort(a, p + 1, r)     # sort right of pivot
    return a

print(quick_sort([3, 2, 8, 1, 7, 6, 4]))  # [1, 2, 3, 4, 6, 7, 8]
```

**Good pivots vs. Bad pivots:**

```text
Balanced pivot (splits near n/2)     Worst-case pivot (splits n-1 and 0)
        n                                    n
      /   \                                   \
    n/2   n/2                                 n-1
    / \   / \                                   \
  ~log2(n) levels -> O(n log n)                 n-2  ... n levels -> O(n^2)
```

**Detailed Complexity Analysis:**

- **Best & Average case — $O(n \log n)$ time:** Even an uneven $9:1$ split every step gives depth $\log_{10/9} n = O(\log n)$ and $O(n \log n)$ total work! With a random pivot, the expected split produces $T(n) = O(n \log n)$.
- **Worst case — $O(n^2)$ time:** Occurs if every pivot is the minimum or maximum ($T(n) = T(n-1) + \Theta(n) \to \Theta(n^2)$). Randomizing the pivot makes this astronomically unlikely on distinct data, **but** notice two-way Lomuto `<= pivot` STILL degrades to $O(n^2)$ when almost all elements are equal (e.g. `[5, 5, 5, 5]`: every element satisfies `<= pivot`, putting `n - 1` elements on the left and `0` on the right!). The three-way partition in [section 10.1](#101-sort-an-array-leetcode-912) solves this by grouping `== pivot` in the middle.
- **Space complexity:** Partition version is **in-place** for array elements, using $O(\log n)$ call-stack space on average ($O(n)$ stack in the worst case unless tail-recursing on the smaller half). The simple list-comprehension version uses $O(n)$ extra memory.
- **Stability:** **Not stable**—long-distance swaps across the pivot can reorder equal elements.

---

## 8. Counting Sort

**Why comparison sorts can't beat $O(n \log n)$ — and how Counting Sort does:** Any algorithm that sorts only by comparing pairs (`a[i] < a[j]`) can be modelled as a binary decision tree. Since there are $n!$ possible orderings, the tree needs at least $n!$ leaves, so its height (worst-case comparisons) is at least $\log_2(n!) = \Omega(n \log n)$. **Counting Sort breaks this barrier because it never compares two elements**—instead, it uses each integer value directly as an array index!

**Intuition.** If the values are integers in a **small range** `[0..k-1]`, count how many times each value appears in a `counts` array, then write each value back `counts[value]` times in order.

```text
input : [5, 3, 2, 1, 3, 3, 7, 2, 2]

value : 0  1  2  3  4  5  6  7       (range k = max + 1 = 8)
count : 0  1  3  3  0  1  0  1       (counts sum to 9 = n)

write back: 1 (x1), 2 (x3), 3 (x3), 5 (x1), 7 (x1) -> [1, 2, 2, 2, 3, 3, 3, 5, 7]
```

```python
def counting_sort(a):
    """For non-negative integers. Sorts in place."""
    if not a:                        # guard against max([]) ValueError
        return a
    counts = [0] * (max(a) + 1)      # step 1: allocate frequency array of size k = max + 1
    for x in a:                      # step 2: count frequency of each value -> O(n)
        counts[x] += 1
    i = 0
    for value, c in enumerate(counts):   # step 3: overwrite original array in sorted order -> O(n + k)
        for _ in range(c):
            a[i] = value
            i += 1
    return a

print(counting_sort([5, 3, 2, 1, 3, 3, 7, 2, 2]))  # [1, 2, 2, 2, 3, 3, 3, 5, 7]
```

**Handling negative numbers (offset shifting):** Arrays cannot have negative indices, so subtract `low = min(a)` from every number. That shifts the range `[low .. high]` cleanly into `[0 .. high - low]`, and when writing back we add `low` back!

```text
Values [-5, -3, 7]  (low = -5, high = 7, range k = 7 - (-5) + 1 = 13)
  -5 -> index (-5) - (-5) = 0
  -3 -> index (-3) - (-5) = 2
   7 -> index   7  - (-5) = 12
```

```python
def counting_sort_any(a):
    if not a:
        return a
    low = min(a)
    counts = [0] * (max(a) - low + 1)        # size k = max - min + 1
    for x in a:
        counts[x - low] += 1                 # shift by -low so min maps to index 0
    a[:] = [i + low for i, c in enumerate(counts) for _ in range(c)]  # shift back by +low
    return a

print(counting_sort_any([-5, 3, 2, 1, -3, -3, 7, 2, 2]))  # [-5, -3, -3, 1, 2, 2, 2, 3, 7]
```

**Stable version (for objects/records with keys).** Simply overwriting numbers destroys attached payloads (e.g. student names on `(name, score)` tuples). To preserve both payloads and **stability**, convert `counts` into **starting output indices** via a prefix sum, then place items left-to-right into `out`:

```python
def counting_sort_stable(items, key):
    if not items:
        return []
    keys = [key(x) for x in items]
    low = min(keys)
    counts = [0] * (max(keys) - low + 1)
    for k in keys:
        counts[k - low] += 1
    # Convert frequencies into starting positions via running prefix sum
    total = 0
    for i in range(len(counts)):
        counts[i], total = total, total + counts[i]
    out = [None] * len(items)
    # Scanning left-to-right places earlier ties at lower indices -> STABLE!
    for x, k in zip(items, keys):
        out[counts[k - low]] = x
        counts[k - low] += 1                 # advance next slot for this key
    return out

data = [("a", 2), ("b", 1), ("c", 2)]
print(counting_sort_stable(data, key=lambda t: t[1]))  # [('b', 1), ('a', 2), ('c', 2)]
```

**Dry run of prefix-sum positioning for `[("a", 2), ("b", 1), ("c", 2)]` (`low = 1`):**
1. Raw counts for keys `1, 2`: `counts = [1, 2]`.
2. Prefix start indices: `counts = [0, 1]` (key `1` starts at index `0`, key `2` starts at index `1`).
3. Scan left to right:
   - `("a", 2)` → placed at `out[1]`, `counts[1]` becomes `2`
   - `("b", 1)` → placed at `out[0]`, `counts[0]` becomes `1`
   - `("c", 2)` → placed at `out[2]`, `counts[1]` becomes `3`
Result: `[('b', 1), ('a', 2), ('c', 2)]` — `("a", 2)` stays before `("c", 2)`!

**Detailed Complexity Analysis:** Let $k = \max - \min + 1$ (the value range).
- **Time — $O(n + k)$** in ALL cases: building `counts` takes $O(n)$, prefix sum takes $O(k)$, writing output takes $O(n + k)$ (or $O(n)$ in the stable version).
- **Space:** $O(k)$ for the in-place rewrite (`counting_sort`), $O(n + k)$ for the stable version (`out` + `counts`).

> **When Counting Sort fails:** Counting Sort only beats $O(n \log n)$ when $k = O(n)$ (small range). Sorting just two numbers `[1, 10_000_000]` needs an array of 10 million counters ($k = 10^7 \gg n = 2$)! For large ranges of integers, use **Radix Sort** (Counting Sort digit-by-digit).

---

## 9. Sorting in Real Python

In everyday code, use the built-ins. They use **Timsort** (CPython 3.11 and later use a refined merge strategy called Powersort): stable, $O(n \log n)$ worst case, $O(n)$ on already sorted data, up to $O(n)$ extra space.

```python
h = [5, 2, 9, 1]
new = sorted(h)              # returns a new list, h is unchanged
print(h, new)  # [5, 2, 9, 1] [1, 2, 5, 9]
h.sort(reverse=True)         # sorts h itself and returns None
print(h)  # [9, 5, 2, 1]
```

**Custom order with `key`.** The `key` function says what to compare for each item.

```python
pairs = [(-5, 3), (2, 1), (-3, -3), (7, 2)]
print(sorted(pairs))  # [(-5, 3), (-3, -3), (2, 1), (7, 2)]
print(sorted(pairs, key=lambda t: t[1]))  # [(-3, -3), (2, 1), (7, 2), (-5, 3)]
print(sorted(pairs, key=lambda t: -t[1]))  # [(-5, 3), (7, 2), (2, 1), (-3, -3)]

words = ["bb", "a", "ccc", "aa"]
print(sorted(words, key=lambda w: (len(w), w)))  # ['a', 'aa', 'bb', 'ccc']
```

By default, tuples and lists compare by the first element, then the second, and so on.

**Which algorithm should I choose?**

| Situation | Good choice |
|---|---|
| Normal Python code | `sorted()` or `.sort()` |
| Tiny or nearly sorted data | Insertion sort |
| Guaranteed $O(n \log n)$ and stability | Merge sort |
| Fast on average, little extra memory | Quick sort |
| Integers in a small range | Counting sort |
| Writes are very expensive | Selection sort |

---

## 10. Sorting Problems

### 10.1 Sort an Array (LeetCode 912)

**Statement.** Sort an integer array in ascending order without built-in sort functions, in $O(n \log n)$.

**Example.** `[5, 2, 3, 1]` gives `[1, 2, 3, 5]`.

**Intuition.** $O(n^2)$ sorts are too slow for large inputs. Use merge sort, or quick sort with a random pivot and **three-way partitioning** so duplicates don't hurt.

```text
during partitioning:
[ < pivot | == pivot | not yet seen | > pivot ]
  l        lt         i              gt      r
```

**Steps**

1. Pick a random pivot value.
2. Scan with `i`. Smaller items swap to the `lt` side (advance both `lt` and `i`), larger items swap to `gt` (decrement `gt` **without** advancing `i`, because the element swapped from `gt` hasn't been inspected yet!).
3. Recurse only on the `<` and `>` blocks. The `==` block is finished.
4. **Tail-call stack trick:** recurse on the *smaller* side and loop iteratively on the *larger* side—this guarantees $O(\log n)$ stack depth even in the worst case!

```python
import random

def sort_array(nums):
    def sort(l, r):
        while l < r:
            pivot = nums[random.randint(l, r)]
            lt, i, gt = l, l, r
            while i <= gt:
                if nums[i] < pivot:
                    nums[lt], nums[i] = nums[i], nums[lt]
                    lt += 1
                    i += 1
                elif nums[i] > pivot:
                    nums[i], nums[gt] = nums[gt], nums[i]
                    gt -= 1          # don't move i: the new item is unchecked
                else:
                    i += 1
            # recurse on the smaller side, loop on the bigger one
            if lt - l < r - gt:
                sort(l, lt - 1)
                l = gt + 1
            else:
                sort(gt + 1, r)
                r = lt - 1
    sort(0, len(nums) - 1)
    return nums

print(sort_array([5, 1, 1, 2, 0, 0]))  # [0, 0, 1, 1, 2, 5]
```

**Trace** (suppose the pivot chosen is 1 for `[5, 1, 1, 2, 0, 0]`)

```text
after partition: [0, 0 | 1, 1 | 2, 5]   (order inside the side blocks may differ)
recurse on [0, 0] and on [2, 5]
```

**Complexity.** Expected $O(n \log n)$, worst $O(n^2)$ (very unlikely with random pivots). Stack $O(\log n)$. If you need a guaranteed bound, submit the merge sort from section 6.

**Variations.** K-th largest element (partition only one side), sorting a linked list (merge sort).

### 10.2 Sort Array By Parity (LeetCode 905)

**Statement.** Move all even numbers before all odd numbers. Any order within each group is accepted.

**Example.** `[5, 4, 2, 7, 6, 9]` may become `[4, 2, 6, 7, 5, 9]`.

**Brute force.** Build a new list: evens first, then odds. $O(n)$ time, $O(n)$ space.

**Optimised.** Keep `start`, the next slot for an even number. Each time you see an even number, swap it into that slot.

```text
[5, 4, 2, 7, 6, 9]   start=0
 i=1: 4 even -> swap with a[0]  [4, 5, 2, 7, 6, 9] start=1
 i=2: 2 even -> swap with a[1]  [4, 2, 5, 7, 6, 9] start=2
 i=4: 6 even -> swap with a[2]  [4, 2, 6, 7, 5, 9] start=3
```

```python
def parity_brute(nums):
    return [x for x in nums if x % 2 == 0] + [x for x in nums if x % 2]

def sort_by_parity(nums):
    start = 0
    for i in range(len(nums)):
        if nums[i] % 2 == 0:
            nums[start], nums[i] = nums[i], nums[start]
            start += 1
    return nums

print(parity_brute([5, 4, 2, 7, 6, 9]))  # [4, 2, 6, 5, 7, 9]
print(sort_by_parity([5, 4, 2, 7, 6, 9]))  # [4, 2, 6, 7, 5, 9]
```

**Complexity.** $O(n)$ time, $O(1)$ space. Not stable.

**Variations.** Move zeros to the end; put evens at even indices (LeetCode 922).

### 10.3 Sort Colors (LeetCode 75)

**Statement.** An array holds only 0, 1 and 2. Sort it in place without the library sort.

**Example.** `[2, 0, 2, 1, 1, 0]` gives `[0, 0, 1, 1, 2, 2]`.

**Approach 1: counting.** Count the three values and rewrite. Two passes.

**Approach 2: Dutch National Flag.** One pass, three pointers.

```text
[ 0 0 0 | 1 1 1 | ? ? ? ? | 2 2 2 ]
          ^left   ^i      ^right
```

- `nums[i] == 0`: swap with `left`, move both `left` and `i`.
- `nums[i] == 1`: move `i`.
- `nums[i] == 2`: swap with `right`, move `right` only. The item that arrived has not been checked yet.

```python
def sort_colors_count(nums):
    zeros, ones = nums.count(0), nums.count(1)
    nums[:] = [0] * zeros + [1] * ones + [2] * (len(nums) - zeros - ones)
    return nums

def sort_colors(nums):
    left, i, right = 0, 0, len(nums) - 1
    while i <= right:
        if nums[i] == 0:
            nums[left], nums[i] = nums[i], nums[left]
            left += 1
            i += 1
        elif nums[i] == 2:
            nums[right], nums[i] = nums[i], nums[right]
            right -= 1
        else:
            i += 1
    return nums

print(sort_colors_count([2, 0, 2, 1, 1, 0]))  # [0, 0, 1, 1, 2, 2]
print(sort_colors([2, 0, 2, 1, 1, 0]))  # [0, 0, 1, 1, 2, 2]
```

**Trace**

```text
left i right   array
 0   0   5    [2,0,2,1,1,0]  see 2: swap with right
 0   0   4    [0,0,2,1,1,2]  see 0: swap with left
 1   1   4    [0,0,2,1,1,2]  see 0: swap with left
 2   2   4    [0,0,2,1,1,2]  see 2: swap with right
 2   2   3    [0,0,1,1,2,2]  see 1
 2   3   3    [0,0,1,1,2,2]  see 1
 2   4   3    i > right: stop
```

**Complexity.** $O(n)$ time, $O(1)$ space.

**Variations.** Three-way partition in quick sort; partition around any value.

### 10.4 Merge Sorted Array (LeetCode 88)

**Statement.** `nums1` has length $m+n$: its first $m$ items are sorted values and the rest are placeholder zeros. `nums2` has $n$ sorted items. Merge into `nums1`.

**Example.** `nums1 = [1,2,3,0,0,0], m = 3, nums2 = [2,5,6], n = 3` gives `[1,2,2,3,5,6]`.

**Brute force.** Copy `nums2` into the zeros and sort: $O((m+n)\log(m+n))$.

**Key idea:** fill from the **back**, where the empty space is, so nothing useful gets overwritten.

```text
nums1 [1, 2, 3, _, _, _]      nums2 [2, 5, 6]
             ^i       ^k                   ^j
larger of nums1[i], nums2[j] goes to nums1[k]
```

```python
def merge_sorted(nums1, m, nums2, n):
    i, j, k = m - 1, n - 1, m + n - 1
    while j >= 0:                           # done once nums2 is placed
        if i >= 0 and nums1[i] > nums2[j]:  # "i >= 0" guards against running out
            nums1[k] = nums1[i]
            i -= 1
        else:
            nums1[k] = nums2[j]
            j -= 1
        k -= 1
    return nums1

print(merge_sorted([1, 2, 3, 0, 0, 0], 3, [2, 5, 6], 3))  # [1, 2, 2, 3, 5, 6]
print(merge_sorted([0], 0, [1], 1))  # [1]
```

**Trace**

```text
compare 3,6 -> place 6   [1,2,3,0,0,6]
compare 3,5 -> place 5   [1,2,3,0,5,6]
compare 3,2 -> place 3   [1,2,3,3,5,6]
compare 2,2 -> place 2 (from nums2)   [1,2,2,3,5,6]   nums2 empty, stop
```

**Complexity.** $O(m+n)$ time, $O(1)$ space.

**Variations.** Squares of a sorted array (fill from the back); merge k sorted lists.

### 10.5 Non-overlapping Intervals (LeetCode 435)

**Statement.** Given intervals `[start, end]`, return the minimum number to remove so the rest don't overlap. Touching ends, such as `[1,2]` and `[2,3]`, do **not** overlap.

**Example.** `[[1,2],[2,3],[3,4],[1,3]]` gives `1`.

**Brute force.** Try every subset and keep the largest non-overlapping one: $O(2^n \cdot n \log n)$.

**Intuition (greedy).** Keep as many as possible. Among the candidates, the interval that **ends earliest** leaves the most room for the others. So sort by end.

```text
time   1    2    3    4    5    6    7    8    9
A           [2---3]
B      [1-------------------5]                        overlaps A: remove
C                                    [6---7]
D                                    [6-------------9] overlaps C: remove
E                                         [7---8]
kept: A, C, E     removed: 2
```

```python
def erase_overlap_intervals(intervals):
    removed = 0
    last_end = float("-inf")
    for start, end in sorted(intervals, key=lambda x: x[1]):
        if start >= last_end:    # no overlap: keep it
            last_end = end
        else:                    # overlap: remove it
            removed += 1
    return removed

print(erase_overlap_intervals([[1, 2], [2, 3], [3, 4], [1, 3]]))  # 1
print(erase_overlap_intervals([[2, 3], [1, 5], [6, 7], [6, 9], [7, 8]]))  # 2
```

**Trace** (first example, sorted by end: `[1,2] [2,3] [1,3] [3,4]`)

```text
[1,2]  1 >= -inf  keep    last_end=2
[2,3]  2 >= 2     keep    last_end=3
[1,3]  1 <  3     remove  removed=1
[3,4]  3 >= 3     keep    last_end=4
```

**Complexity.** $O(n \log n)$ time, $O(n)$ space for the sorted copy.

**Variations.** Merge intervals (LeetCode 56), minimum arrows to burst balloons (452), meeting rooms.

---

## 11. Linear Search

**Statement.** Given an array `a` (which may be completely unsorted) and a `target`, return the index of the first occurrence of `target`, or `-1` if it is absent.

**Intuition.** Because elements have no guaranteed order, knowing that `a[0]` is smaller or larger than `target` tells us **nothing** about the rest of the array. Every element could still be `target`, so we must inspect elements sequentially from index `0` to `n - 1` until we find a match or reach the end.

```text
[5, 1, 8, 2, 6, 4]   target = 6
 x  x  x  x  ^ found at index 4   (5 comparisons)

[5, 1, 8, 2, 6, 4]   target = 9
 x  x  x  x  x  x -> end of list, return -1  (6 comparisons)
```

```python
def linear_search(a, target):
    for i, x in enumerate(a):      # enumerate gives (index, value) pairs from 0 to n-1
        if x == target:
            return i               # stop immediately on the first match
    return -1                      # reached end without finding target

print(linear_search([5, 1, 8, 2, 6, 4], 6))  # 4
print(linear_search([5, 1, 8, 2, 6, 4], 9))  # -1
print(8 in [5, 1, 8])                        # True (built-in `in` also scans linearly)
```

**Detailed Complexity Analysis:**

- **Best case — $O(1)$:** `target` is at index `0` (1 comparison).
- **Average case — $O(n)$:** If `target` is equally likely to be at any index $0 ... n - 1$, average comparisons = $\frac{1 + 2 + ... + n}{n} = \frac{n + 1}{2} = \Theta(n)$.
- **Worst case — $O(n)$:** `target` is at the last index or absent ($n$ comparisons).
- **Space — $O(1)$:** Only uses loop variables `i` and `x`.
- **When Linear Search beats Binary Search:** If you have an **unsorted** list and only need to search **once**, Linear Search ($O(n)$) is faster than sorting first ($O(n \log n)$) and then Binary Searching ($O(\log n)$)! Also for tiny arrays ($n \le 10$), sequential scan has zero branch/cache penalty.

---

## 12. Binary Search

**Intuition.** Imagine looking up a word in a dictionary or guessing a number in `1..100` where a friend tells you "too high" or "too low". You don't start at page 1—you open right to the **middle**. Because the array is **sorted**, comparing `a[m]` against `target` tells you with 100% certainty which entire half can never contain `target`:

- If `a[m] == target`: found it!
- If `a[m] < target`: since everything at or left of `m` is $\le a[m] < \text{target}$, the entire left half `a[l..m]` is ruled out! Move `l = m + 1`.
- If `a[m] > target`: since everything at or right of `m` is $\ge a[m] > \text{target}$, the entire right half `a[m..r]` is ruled out! Move `r = m - 1`.

> **Key idea:** binary search needs a rule that lets you safely discard half the search space in $O(1)$ time. Sorted order is the most common such rule.

```text
index    0    1    2    3    4    5
value  [-5,  -2,   1,   3,   6,   9]      target = 3
         L         M              R       a[2] = 1 < 3 -> discard [0..2], set L = M + 1 = 3
                        L    M    R       a[4] = 6 > 3 -> discard [4..5], set R = M - 1 = 3
                      L,M,R               a[3] = 3 == 3 -> FOUND at index 3!
```

**Loop invariant & termination:**
- At the start of every `while l <= r:` check, if `target` exists anywhere in `a`, it **must** lie inside the closed interval `[l, r]`.
- Because `m` is always inside `[l, r]`, both `l = m + 1` and `r = m - 1` strictly shrink the length `r - l + 1` by at least half (guaranteed termination, never loops forever!).
- Using `while l <= r:` (not `l < r`) ensures that when `l == r` (1 element left, e.g. `[3]` above), that final element is still checked!

```python
def binary_search(a, target):
    l, r = 0, len(a) - 1           # closed search interval [l, r]
    while l <= r:                  # "<=" ensures a 1-element interval (l == r) is still checked
        m = l + (r - l) // 2       # safe midpoint (prevents overflow in 32-bit C++/Java)
        if a[m] == target:
            return m               # exact match found
        elif a[m] < target:
            l = m + 1              # a[l..m] are all < target, so discard them
        else:
            r = m - 1              # a[m..r] are all > target, so discard them
    return -1                      # l > r -> interval is empty -> target does not exist

print(binary_search([-5, -2, 1, 3, 6, 9], 3))   # 3
print(binary_search([-5, -2, 1, 3, 6, 9], -6))  # -1
```

**Full dry run (present vs. absent):**

```text
target = 3 (present)                 target = -6 (absent)
L  R  M  a[M]  action                L  R   M  a[M]  action
0  5  2   1    1 < 3  -> L = 3       0  5   2   1    1 > -6 -> R = 1
3  5  4   6    6 > 3  -> R = 3       0  1   0  -5   -5 > -6 -> R = -1
3  3  3   3    match! return 3       0 -1  --  --    L > R -> return -1
```

**Why `l + (r - l) // 2` instead of `(l + r) // 2`?** Suppose `l = 1_500_000_000` and `r = 2_000_000_000` in 32-bit C++ or Java (max `int` is `2,147,483,647`). Then `l + r = 3,500,000,000` overflows to a **negative** number, crashing array indexing! Subtracting first (`r - l = 500_000_000`) stays safely within bounds. Python integers have arbitrary precision so `(l + r) // 2` never overflows, but `l + (r - l) // 2` is great cross-language muscle memory.

**Recursive version:**

```python
def binary_search_rec(a, target, l, r):
    if l > r:                      # base case: search interval is empty
        return -1
    m = l + (r - l) // 2
    if a[m] == target:
        return m
    if a[m] < target:
        return binary_search_rec(a, target, m + 1, r)   # search right half
    return binary_search_rec(a, target, l, m - 1)       # search left half

print(binary_search_rec([2, 3, 8, 12, 20, 23, 40], 20, 0, 6))  # 4
```

**Detailed Complexity Analysis:**

- **Best case — $O(1)$:** `target` sits right at the first midpoint.
- **Average & Worst case — $O(\log n)$:** Each comparison shrinks the remaining interval size from $n \to \lfloor n/2 \rfloor \to \lfloor n/4 \rfloor \to ... \to 1$. After $k$ steps at most $n / 2^k$ items remain; stopping at $1$ item gives $2^k \approx n$, so $k \le \lfloor \log_2 n \rfloor + 1$ probes!

```text
n = 1000 -> 500 -> 250 -> 125 -> 62 -> 31 -> 15 -> 7 -> 3 -> 1   (at most 10 probes!)
```

```text
Steps
  ^             /  Linear search O(n)
  |            /
  |           /
  |          /
  |         /       . - '  Binary search O(log n)
  |        /   . - '       (n = 800,000,000 -> ~30 steps)
  |       /. -'
  +------------------------> n
```

- **Space:** **$O(1)$** for the iterative loop; **$O(\log n)$** call-stack frames for the recursive version.

---

## 13. Boundaries: First True, Lower Bound, Upper Bound

Exact Binary Search answers *"does `target` exist?"*. Often we have **duplicates** or a **range condition**, and need *"where does the FIRST match (or first `True`) start?"* or *"where does it END?"*.

### 13.1 First True (the "over-under" / monotonic predicate pattern)

Suppose a boolean condition `cond(x)` switches **at most once** across `[lo, hi]`: all `False` on the left, then all `True` on the right (`F F F ... T T T`). We want the **smallest** `x` where `cond(x)` is `True`.

```text
index       0  1  2  3  4  5  6
condition   F  F  F  F  T  T  T
                        ^ first True (index 4)
```

**Why `r = m` (not `r = m - 1`) and `while l < r:`?**
- If `cond(m)` is `True`, `m` *might already be* the very first `True`! Discarding `m` with `r = m - 1` could jump past the answer, so we keep `m` inside the search interval by setting `r = m`.
- If `cond(m)` is `False`, `m` is definitely NOT the answer, so we discard `m` safely via `l = m + 1`.
- Because `r = m` keeps `m`, using `while l <= r:` would spin forever when `l == r` (since `m = (l + r) // 2 = l`, setting `r = l` again and again). So we use `while l < r:` and stop the moment `l == r`!
- **Why `r = hi + 1` initially?** If *every* item in `[lo, hi]` is `False`, `l` walks past `hi` and converges to `hi + 1`—a clean "no element matched" sentinel!
- **Why no infinite loop here?** Since `l < r`, `m = (l + r) // 2` rounds **down**, meaning `m < r` is ALWAYS strictly true! Thus `r = m` strictly shrinks `r`, and `l = m + 1` strictly increases `l`.

```python
def first_true(lo, hi, cond):
    """Smallest x in [lo, hi] with cond(x) True; returns hi + 1 if none."""
    l, r = lo, hi + 1            # r = hi + 1 handles "all False" cleanly
    while l < r:                 # stop when l == r (converged to a single point)
        m = l + (r - l) // 2     # rounds down -> m < r always holds
        if cond(m):
            r = m                # m is True, so answer is m or further left
        else:
            l = m + 1            # m is False, so discard [l..m]
    return l

b = [False, False, False, False, True, True, True]
print(first_true(0, len(b) - 1, lambda i: b[i]))   # 4  (first True)
print(first_true(0, 2, lambda i: False))           # 3  (hi + 1 -> none True)
```

This works on a **range of numbers** too, with no array at all. That is the basis of [section 16](#16-binary-search-on-the-answer).

For a `T T T ... F F F` pattern (find the **last True**), either search for the first `False` with `lambda i: not b[i]` and subtract `1`, or use Template C in [section 18](#18-cheat-sheet-and-templates).

### 13.2 Lower bound and upper bound

In a sorted array `a` (possibly with duplicates):
- **Lower bound (`bisect_left`):** first index `i` where `a[i] >= target` (where `target` can be inserted *before* existing copies).
- **Upper bound (`bisect_right`):** first index `i` where `a[i] > target` (where `target` can be inserted *after* existing copies).
- If every element is smaller than `target`, both return `len(a)` (`n`).

```text
index   0  1  2  3   4   5   6
a     [ 2, 3, 8, 12, 20, 23, 40 ]
```

| target | lower bound (`>=`) | upper bound (`>`) | interpretation |
|---|---|---|---|
| `12` (present) | `3` | `4` | `12` occupies `[3, 4)` → index `3` |
| `21` (absent) | `5` | `5` | `lower == upper` → `21` is absent, insert at `5` |
| `1` (smaller than all) | `0` | `0` | insert at front (index `0`) |
| `50` (larger than all) | `7` | `7` | insert at end (index `n = 7`) |

For any value `t` (even with duplicates), its first index is `lower_bound(t)`, its last index is `upper_bound(t) - 1`, and its count is `upper_bound(t) - lower_bound(t)`!

```python
def lower_bound(a, target):
    l, r, ans = 0, len(a) - 1, len(a)   # default ans = n if all items < target
    while l <= r:
        m = l + (r - l) // 2
        if a[m] >= target:              # m is a valid candidate; save it and try earlier
            ans = m
            r = m - 1
        else:
            l = m + 1
    return ans

def upper_bound(a, target):
    l, r, ans = 0, len(a) - 1, len(a)
    while l <= r:
        m = l + (r - l) // 2
        if a[m] > target:               # ONLY difference: strictly ">" instead of ">="
            ans = m
            r = m - 1
        else:
            l = m + 1
    return ans

a = [2, 3, 8, 12, 20, 23, 40]
print(lower_bound(a, 12), upper_bound(a, 12))  # 3 4
print(lower_bound(a, 21), upper_bound(a, 21))  # 5 5
print(lower_bound(a, 50), upper_bound(a, 50))  # 7 7
```

*(Note: `lower_bound(a, target)` is literally `first_true(0, len(a) - 1, lambda m: a[m] >= target)`! Both the `ans` style above and the `while l < r` style run in $O(\log n)$ time and $O(1)$ space.)*

**Dry run:** `lower_bound([2, 3, 8, 12, 20, 23, 40], 15)`

```text
L  R  M  a[M]  check (>= 15?)        action             ans
0  6  3   12   12 >= 15 is False     go right (L = 4)   7
4  6  5   23   23 >= 15 is True      save 5, left (R=4) 5
4  4  4   20   20 >= 15 is True      save 4, left (R=3) 4
4  3 --   --   L > R -> loop ends    return ans = 4
```

**Python's built-in `bisect` module:**

```python
from bisect import bisect_left, bisect_right, insort

a = [1, 3, 3, 3, 7]
print(bisect_left(a, 3), bisect_right(a, 3))  # 1 4  (3 occupies indices 1, 2, 3 -> count = 4 - 1 = 3)
insort(a, 5)        # finds insertion index in O(log n), shifts list in O(n)
print(a)            # [1, 3, 3, 3, 5, 7]
```

`bisect_left` is `lower_bound`, and `bisect_right` is `upper_bound`. Both take $O(\log n)$ time and $O(1)$ space (whereas `insort` takes $O(n)$ overall because shifting array elements right costs $O(n)$).

---

## 14. Binary Search Problems on Sorted Data

### 14.1 Binary Search (LeetCode 704)

**Statement.** Given a sorted array of distinct integers and a target, return its index or `-1`, in $O(\log n)$.

**Examples.** `[-1,0,3,5,9,12]`, target 9 gives `4`; target 2 gives `-1`.

**Brute force.** Linear search, $O(n)$. **Optimised:** the template from section 12.

```python
def search(nums, target):
    l, r = 0, len(nums) - 1
    while l <= r:
        m = (l + r) // 2
        if nums[m] == target:
            return m
        if nums[m] < target:
            l = m + 1
        else:
            r = m - 1
    return -1

print(search([-1, 0, 3, 5, 9, 12], 9))  # 4
print(search([-1, 0, 3, 5, 9, 12], 2))  # -1
```

**Trace** (target 9): `L=0 R=5 M=2` (3 < 9), then `L=3 R=5 M=4` (9, found).

**Complexity.** $O(\log n)$ time, $O(1)$ space. **Variations:** descending arrays (flip the comparisons), lower bound, count occurrences.

### 14.2 Search Insert Position (LeetCode 35)

**Statement.** In a sorted array of distinct integers, return the target's index, or the index where it would be inserted.

**Examples.** `[1,3,5,6]`: target 5 gives `2`, target 2 gives `1`, target 7 gives `4`.

**Intuition.** The insert position is the first index whose value is `>= target`. That is exactly the **lower bound**.

```text
[1, 3, 5, 6]  insert 2
    ^ first value >= 2, so index 1
```

```python
def search_insert(nums, target):
    l, r = 0, len(nums)          # r = n: inserting at the end is allowed
    while l < r:
        m = (l + r) // 2
        if nums[m] >= target:
            r = m
        else:
            l = m + 1
    return l

print(search_insert([1, 3, 5, 6], 5))  # 2
print(search_insert([1, 3, 5, 6], 2))  # 1
print(search_insert([1, 3, 5, 6], 7))  # 4
```

**Trace** (target 2): `l=0 r=4 m=2` (5 >= 2, r=2), `m=1` (3 >= 2, r=1), `m=0` (1 < 2, l=1). Answer 1.

**Complexity.** $O(\log n)$, $O(1)$. **Variations:** insert after duplicates (upper bound).

### 14.3 First Bad Version (LeetCode 278)

**Statement.** Versions `1..n`. Once one is bad, all later ones are bad. Using `isBadVersion(v)`, find the first bad one with few calls.

**Example.** `n = 5`, first bad is 4: answer `4`.

**Brute force.** Try 1, 2, 3, ...: $O(n)$ calls.

```text
version  1  2  3  4  5
bad?     F  F  F  T  T
```

This is **first True** on a range of numbers.

```python
def first_bad_version(n, is_bad):   # on LeetCode, call isBadVersion(m)
    l, r = 1, n
    while l < r:
        m = l + (r - l) // 2
        if is_bad(m):
            r = m                   # m may be the first bad one
        else:
            l = m + 1
    return l

print(first_bad_version(5, lambda v: v >= 4))  # 4
print(first_bad_version(1, lambda v: True))  # 1
```

**Trace:** `l=1 r=5 m=3` good, `l=4`; `m=4` bad, `r=4`. Answer 4.

**Complexity.** $O(\log n)$ calls, $O(1)$ space. **Variations:** finding the commit that introduced a bug (`git bisect`).

### 14.4 Find First and Last Position (LeetCode 34)

**Statement.** In a sorted array with duplicates, return `[first, last]` index of the target, or `[-1, -1]`, in $O(\log n)$.

**Example.** `[5,7,7,8,8,10]`: target 8 gives `[3,4]`, target 6 gives `[-1,-1]`.

**Brute force.** Scan and record the first and last match: $O(n)$. Finding one match and walking outwards is also $O(n)$ when all values are equal.

**Optimised.** `first = lower_bound(target)`, `last = upper_bound(target) - 1`. For integers, the upper bound of `t` equals the lower bound of `t + 1`.

```text
index  0  1  2  3  4  5
      [5, 7, 7, 8, 8, 10]
                ^     ^
                LB=3  UB=5   ->  [3, 4]
```

```python
from bisect import bisect_left, bisect_right

def search_range(nums, target):
    first = bisect_left(nums, target)
    last = bisect_right(nums, target) - 1
    return [first, last] if first <= last else [-1, -1]

print(search_range([5, 7, 7, 8, 8, 10], 8))  # [3, 4]
print(search_range([5, 7, 7, 8, 8, 10], 6))  # [-1, -1]
print(search_range([], 0))  # [-1, -1]
```

In interviews, be ready to write the two bound functions from section 13 yourself.

**Trace** (target 6): lower bound 1, upper bound 1, so `last = 0 < first = 1`: absent.

**Complexity.** $O(\log n)$, $O(1)$. **Variations:** count occurrences is `upper - lower`.

### 14.5 Valid Perfect Square (LeetCode 367)

**Statement.** Is a positive integer `num` a perfect square? Don't use a square-root function.

**Examples.** 16 gives `True`, 14 gives `False`.

**Brute force.** Try $i = 1, 2, ...$ while $i^2 \le num$: $O(\sqrt{n})$.

**Intuition.** $i^2$ only increases as $i$ increases, so binary search for $i$ in `[1, num]`.

```text
i      1  2  3  4   5   ...
i*i    1  4  9  16  25  ...     sorted, so we can binary search it
```

```python
def is_perfect_square(num):
    l, r = 1, num
    while l <= r:
        m = (l + r) // 2
        if m * m == num:
            return True
        if m * m < num:
            l = m + 1
        else:
            r = m - 1
    return False

print(is_perfect_square(16))  # True
print(is_perfect_square(14))  # False
```

**Trace** (14): `m=7` (49, too big), `m=3` (9, too small), `m=5` (25), `m=4` (16), then `l=4 > r=3`: False.

**Complexity.** $O(\log n)$, $O(1)$. **Variations:** integer square root (next problem), perfect cube.

### 14.6 Sqrt(x) (LeetCode 69)

**Statement.** Return $\lfloor \sqrt{x} \rfloor$ for $x \ge 0$ without using a power or square-root function.

**Examples.** 16 gives `4`, 8 gives `2`, 0 gives `0`.

**Intuition.** We want the **largest** `m` with `m * m <= x`. When `m` works, save it and try bigger.

```text
x = 20
m      1  2  3  4  |  5  6 ...
m*m<=x T  T  T  T  |  F  F
                ^ last True
```

```python
def my_sqrt(x):
    l, r, ans = 0, x, 0          # starting at 0 handles x = 0
    while l <= r:
        m = (l + r) // 2
        if m * m <= x:
            ans = m              # valid, try a bigger one
            l = m + 1
        else:
            r = m - 1
    return ans

print(my_sqrt(16), my_sqrt(8), my_sqrt(20), my_sqrt(0))  # 4 2 4 0
```

**Trace** (20): `m=10` too big, `m=4` valid (`ans=4`), `m=7` too big, `m=5` too big. Answer 4.

**Complexity.** $O(\log x)$, $O(1)$. **Variations:** square root to a decimal precision (binary search on floats for a fixed number of iterations).

---

## 15. Binary Search on Unsorted Shapes

The array need not be fully sorted. It only needs a structure that tells us which half to discard.

### 15.1 Peak Index in a Mountain Array (LeetCode 852)

**Statement.** A mountain array strictly increases, then strictly decreases. Return the peak's index.

**Example.** `[2,5,9,12,7,6]` gives `3`.

**Brute force.** Find the maximum by scanning: $O(n)$.

```text
           12
          /  \
         9    7
        /      \
       5        6
      /
     2
  slope up: a[m] < a[m+1]   -> peak is to the right
  slope down: a[m] > a[m+1] -> peak is m or to the left
```

```python
def peak_index(arr):
    l, r = 0, len(arr) - 1
    while l < r:
        m = (l + r) // 2          # m < r, so m + 1 is always valid
        if arr[m] < arr[m + 1]:
            l = m + 1
        else:
            r = m
    return l

print(peak_index([2, 5, 9, 12, 7, 6]))  # 3
print(peak_index([0, 1, 0]))  # 1
```

**Trace:** `l=0 r=5 m=2` (9 < 12, l=3); `m=4` (7 > 6, r=4); `m=3` (12 > 7, r=3). Answer 3.

**Complexity.** $O(\log n)$, $O(1)$. **Variations:** search for a value in a mountain array (find the peak, then binary search both sides).

### 15.2 Find Peak Element (LeetCode 162)

**Statement.** A peak is strictly greater than its neighbours. Treat `nums[-1]` and `nums[n]` as $-\infty$. Adjacent items are never equal. Return **any** peak index in $O(\log n)$.

**Examples.** `[1,2,3,1]` gives `2`. `[1,2,1,3,5,6,4]` may give `1` or `5`.

**Intuition.** Walk uphill. If `a[m] < a[m+1]`, the right side starts by rising and ends at $-\infty$, so it must contain a peak.

```text
index   0  1  2  3  4  5  6
value   1  2  1  3  5  6  4
           ^           ^      two peaks
```

```python
def find_peak_element(nums):
    l, r = 0, len(nums) - 1
    while l < r:
        m = (l + r) // 2
        if nums[m] < nums[m + 1]:
            l = m + 1             # a peak exists on the right
        else:
            r = m                 # a peak exists at m or on the left
    return l

print(find_peak_element([1, 2, 3, 1]))  # 2
print(find_peak_element([1, 2, 1, 3, 5, 6, 4]))  # 5
```

**Trace** (second example): `m=3` (3 < 5, l=4); `m=5` (6 > 4, r=5); `m=4` (5 < 6, l=5). Answer 5.

**Complexity.** $O(\log n)$, $O(1)$. **Variations:** peak in a 2D grid (LeetCode 1901).

### 15.3 Find Minimum in Rotated Sorted Array (LeetCode 153)

**Statement.** A sorted array of **distinct** values has been rotated. Return the minimum in $O(\log n)$.

**Examples.** `[3,4,5,1,2]` gives `1`. `[11,13,15,17]` gives `11`.

**Intuition.** A rotated array is two rising runs. Compare the middle with the **right end**.

```text
        7
      6
    5
  4
                  2
                1
              0 <- minimum
a[m] > a[r]  : m is in the left run, the minimum is to the right
a[m] <= a[r] : m is in the right run, the minimum is m or to the left
```

> **Why compare `nums[m]` with `nums[r]`, not `nums[l]`?** Look at a *non-rotated* array `[1, 2, 3, 4, 5]`: here `nums[m] > nums[l]` (`3 > 1`) is true, which would wrongly push `l` to the right past the minimum! Comparing against `nums[r]` handles both rotated and unrotated arrays cleanly.

```python
def find_min(nums):
    l, r = 0, len(nums) - 1
    while l < r:
        m = (l + r) // 2
        if nums[m] > nums[r]:
            l = m + 1
        else:
            r = m
    return nums[l]

print(find_min([4, 5, 6, 7, 0, 1, 2]))  # 0
print(find_min([3, 4, 5, 1, 2]))  # 1
print(find_min([11, 13, 15, 17]))  # 11
```

**Trace** (`[4,5,6,7,0,1,2]`): `m=3` (7 > 2, l=4); `m=5` (1 <= 2, r=5); `m=4` (0 <= 1, r=4). Minimum is 0.

**Complexity.** $O(\log n)$, $O(1)$. **Variations:** the minimum's index equals the number of rotations; with duplicates (LeetCode 154), shrink with `r -= 1` on ties, giving $O(n)$ worst case.

### 15.4 Search in Rotated Sorted Array (LeetCode 33)

**Statement.** Find `target` in a rotated sorted array of distinct values. Return its index or `-1`, in $O(\log n)$.

**Example.** `[4,5,6,7,0,1,2]`: target 0 gives `4`, target 3 gives `-1`.

**Intuition.** Cut anywhere and **at least one half is properly sorted**. Check whether the target lies inside that sorted half's range. If yes, go there; otherwise go to the other half.

```text
[4, 5, 6, 7, 0, 1, 2]
 L        M        R
 \__sorted__/          a[L] <= a[M], so the left half is sorted
```

```python
def search_rotated(nums, target):
    l, r = 0, len(nums) - 1
    while l <= r:
        m = (l + r) // 2
        if nums[m] == target:
            return m
        if nums[l] <= nums[m]:                 # left half is sorted (<= handles l == m on 2-elem subarray!)
            if nums[l] <= target < nums[m]:
                r = m - 1
            else:
                l = m + 1
        else:                                  # right half is sorted
            if nums[m] < target <= nums[r]:
                l = m + 1
            else:
                r = m - 1
    return -1

print(search_rotated([4, 5, 6, 7, 0, 1, 2], 0))  # 4
print(search_rotated([4, 5, 6, 7, 0, 1, 2], 3))  # -1
```

**Trace** (target 0)

```text
l=0 r=6 m=3 (7)  left 4..7 sorted, 0 not inside -> l=4
l=4 r=6 m=5 (1)  left 0..1 sorted, 0 inside     -> r=4
l=4 r=4 m=4 (0)  found
```

**Complexity.** $O(\log n)$, $O(1)$. **Variations:** duplicates (LeetCode 81, see practice); find the minimum first, then binary search one run.

### 15.5 Search a 2D Matrix (LeetCode 74)

**Statement.** Each row is sorted, and each row's first value is larger than the previous row's last. Does `target` exist?

**Example.**

```text
        col 0  col 1  col 2  col 3
row 0 [    1      3      5      7 ]
row 1 [   10     11     16     20 ]
row 2 [   23     30     34     60 ]
target 3 -> True,  target 13 -> False
```

**Brute force.** Check every cell: $O(rows \times cols)$.

**Better.** Pick the right row, then search inside it.

**Cleanest.** Read the matrix as one sorted array of length $rows \times cols$, **without building it**:

$$row = mid \,//\, cols \qquad col = mid \bmod cols$$

Example: `mid = 5` with 4 columns is row 1, column 1, value 11.

```python
def search_matrix(matrix, target):
    rows, cols = len(matrix), len(matrix[0])
    l, r = 0, rows * cols - 1
    while l <= r:
        m = (l + r) // 2
        value = matrix[m // cols][m % cols]
        if value == target:
            return True
        if value < target:
            l = m + 1
        else:
            r = m - 1
    return False

grid = [[1, 3, 5, 7], [10, 11, 16, 20], [23, 30, 34, 60]]
print(search_matrix(grid, 3))  # True
print(search_matrix(grid, 13))  # False
```

**Trace** (target 3)

```text
l=0 r=11 m=5  (1,1)=11  too big   r=4
l=0 r=4  m=2  (0,2)=5   too big   r=1
l=0 r=1  m=0  (0,0)=1   too small l=1
l=1 r=1  m=1  (0,1)=3   found
```

**Complexity.** $O(\log(rows \times cols))$, $O(1)$.

**Variations.** LeetCode 240 (rows and columns sorted separately): start at the top-right corner and move left or down, $O(rows + cols)$.

---

## 16. Binary Search on the Answer

Here we don't search an array. We search the **range of possible answers**.

Use it when:

1. The answer is a number in a known range `[low, high]`.
2. You can write a check `feasible(x)`.
3. It is monotonic: once `x` works, every bigger (or every smaller) value also works.

```text
x             1  2  3  4  5  6  7  8 ...
feasible(x)   F  F  F  F  F  T  T  T
                             ^ smallest feasible answer
```

**Guessing game.** Someone picks a number from 1 to 100 and answers "is it bigger than $m$?". Each question halves the range, so at most 7 questions are needed.

### 16.1 Koko Eating Bananas (LeetCode 875)

**Statement.** `piles[i]` bananas in each pile, and `h` hours ($h \ge$ number of piles). Each hour Koko picks one pile and eats up to `k` bananas from it. Find the minimum `k` that finishes all piles within `h` hours.

**Examples.** `piles = [3,6,7,11], h = 8` gives `4`. `piles = [12,8,5,1,7], h = 8` gives `6`.

**Hours for a speed `k`.** A part-filled hour still counts as an hour:

$$hours(k) = \sum_i \left\lceil \frac{p_i}{k} \right\rceil, \qquad \left\lceil \frac{p}{k} \right\rceil = (p + k - 1) \,//\, k$$

*(Why `(p + k - 1) // k` instead of `math.ceil(p / k)`? Integer arithmetic avoids floating-point rounding inaccuracies when `p` is huge.)*

**Brute force.** Try `k = 1, 2, 3, ...`: $O(n \cdot M)$, where $M$ is the largest pile.

**Optimised.** `k` lies in `[1, M]`, and a faster speed never needs more hours. Find the first feasible `k`.

```text
piles [12, 8, 5, 1, 7], h = 8
k=5 : 3+2+1+1+2 = 9 hours   too slow
k=6 : 2+2+1+1+2 = 8 hours   OK  <- smallest
```

```python
def min_eating_speed(piles, h):
    l, r = 1, max(piles)
    while l < r:
        k = (l + r) // 2
        hours = sum((p + k - 1) // k for p in piles)
        if hours <= h:
            r = k            # works, try slower
        else:
            l = k + 1        # too slow
    return l

print(min_eating_speed([3, 6, 7, 11], 8))  # 4
print(min_eating_speed([12, 8, 5, 1, 7], 8))  # 6
```

**Trace** (second example)

```text
l=1 r=12 k=6  hours 8  <= 8  r=6
l=1 r=6  k=3  hours 13 >  8  l=4
l=4 r=6  k=5  hours 9  >  8  l=6
answer 6
```

**Complexity.** $O(n \log M)$ time, $O(1)$ space.

**Variations.** Ship packages within D days (practice P3), smallest divisor (LeetCode 1283), split array largest sum (410).

### 16.2 Time Based Key-Value Store (LeetCode 981)

**Statement.** Design `set(key, value, timestamp)` and `get(key, timestamp)`. `get` returns the value with the largest stored timestamp `<=` the given one, or `""`. For each key, timestamps arrive in strictly increasing order.

This searches a history of timestamps rather than a range of answers, but it is the same "last True" boundary.

**Example.** `set("foo","bar",1)`, `get("foo",3)` gives `"bar"`; `set("foo","bar2",4)`, `get("foo",5)` gives `"bar2"`.

**Brute force.** Scan the key's history: $O(n)$ per `get`.

**Intuition.** Appending keeps each history sorted by time automatically.

```text
store["foo"]  times  [1,     4     ]
              values ["bar", "bar2"]
get at 3: upper bound of 3 is index 1, step back one -> "bar"
```

```python
from bisect import bisect_right
from collections import defaultdict

class TimeMap:
    def __init__(self):
        self.times = defaultdict(list)
        self.values = defaultdict(list)

    def set(self, key, value, timestamp):
        self.times[key].append(timestamp)
        self.values[key].append(value)

    def get(self, key, timestamp):
        i = bisect_right(self.times.get(key, []), timestamp)
        return self.values[key][i - 1] if i else ""

tm = TimeMap()
tm.set("foo", "bar", 1)
print(tm.get("foo", 1), tm.get("foo", 3))  # bar bar
tm.set("foo", "bar2", 4)
print(tm.get("foo", 4), tm.get("foo", 5))  # bar2 bar2
print(repr(tm.get("foo", 0)))  # ''
```

**Trace:** `get("foo", 0)`: upper bound is 0, meaning nothing is old enough, so return `""`.

**Complexity.** `set` is $O(1)$ amortised, `get` is $O(\log n)$, space $O(n)$.

**Variations.** If timestamps arrived out of order, you would need ordered insertion (`insort` costs $O(n)$) or a balanced-tree structure.

---

## 17. Complexity Summary

### Sorting

| Algorithm | Best | Average | Worst | Extra space | Stable | Adaptive | In-place |
|---|---|---|---|---|---|---|---|
| Bubble (with flag) | $O(n)$ | $O(n^2)$ | $O(n^2)$ | $O(1)$ | Yes | Yes | Yes |
| Selection | $O(n^2)$ | $O(n^2)$ | $O(n^2)$ | $O(1)$ | No | No | Yes |
| Insertion | $O(n)$ | $O(n^2)$ | $O(n^2)$ | $O(1)$ | Yes | Yes | Yes |
| Merge | $O(n \log n)$ | $O(n \log n)$ | $O(n \log n)$ | $O(n)$ | Yes | No | No |
| Quick (partition, random pivot, distinct values) | $O(n \log n)$ | $O(n \log n)$ | $O(n^2)$ | $O(\log n)$ average, $O(n)$ worst | No | No | Yes |
| Counting (stable form) | $O(n+k)$ | $O(n+k)$ | $O(n+k)$ | $O(n+k)$ | Yes | No | No |
| Timsort / Powersort | $O(n)$ | $O(n \log n)$ | $O(n \log n)$ | $O(n)$ | Yes | Yes | No |

Stability depends on the implementation. The table describes the versions written above (stable counting form for counting sort). Comparison-based sorts cannot beat $O(n \log n)$ in the worst case; counting sort can because it does not compare.

### Searching

| Method | Needs | Time | Space |
|---|---|---|---|
| Linear search | nothing | $O(n)$ | $O(1)$ |
| Binary search (loop) | sorted or monotonic structure | $O(\log n)$ | $O(1)$ |
| Binary search (recursive) | same | $O(\log n)$ | $O(\log n)$ |
| Search on answer | monotonic `feasible` | $O(\log(\text{range}) \times \text{check cost})$ | depends on check |

For a **single** search of unsorted data, linear search ($O(n)$) beats sorting first ($O(n \log n)$). Sort first when you will search many times.

---

## 18. Cheat Sheet and Templates

```text
Which tool?
  find exact value in sorted data ............ template A
  first index with a property ................ template B
  smallest / largest feasible number ......... template B / C
  rotated array .............................. one half is always sorted
  peak ....................................... compare a[m] with a[m+1]
  sorted 2D matrix ........................... row = m // cols, col = m % cols
```

```python
# A: exact match
def find_exact(a, t):
    l, r = 0, len(a) - 1
    while l <= r:
        m = (l + r) // 2
        if a[m] == t:
            return m
        if a[m] < t:
            l = m + 1
        else:
            r = m - 1
    return -1

# B: smallest x in [l, r] that is feasible (at least one must be)
def smallest_feasible(l, r, feasible):
    while l < r:
        m = (l + r) // 2          # rounds down
        if feasible(m):
            r = m
        else:
            l = m + 1
    return l

# C: largest x in [l, r] that is feasible (at least one must be)
def largest_feasible(l, r, feasible):
    while l < r:
        m = (l + r + 1) // 2      # rounds UP, or l = m can loop forever
        if feasible(m):
            l = m
        else:
            r = m - 1
    return l

print(find_exact([1, 4, 9], 9))  # 2
print(smallest_feasible(1, 100, lambda x: x * x >= 50))  # 8
print(largest_feasible(1, 100, lambda x: x * x <= 50))  # 7
```

**Common mistakes**

- Using `l = m` with a rounded-down middle: infinite loop!
  ```text
  Why Template C needs (l + r + 1) // 2:
    Suppose l = 3, r = 4 and feasible(3) is True:
      - Round DOWN: m = (3 + 4) // 2 = 3 -> l = m = 3 -> l=3, r=4 forever!
      - Round UP:   m = (3 + 4 + 1) // 2 = 4 -> either l=4 (done) or r=3 (done).
  ```
- Mixing `while l <= r` with `r = m`: infinite loop.
- Forgetting edge cases: empty array, one item, target outside the range, all duplicates.
- Binary searching data with no monotonic structure.
- Writing `x = nums.sort()`: `x` is `None`.

---

## 19. Practice Problems

Try each one before reading the answer.

### Concept questions

1. Why must the data be sorted for ordinary binary search?
2. Which of bubble, selection, insertion, merge and quick sort are stable as written here?
3. Why is insertion sort good for nearly sorted data?
4. What input makes last-element-pivot quick sort slow?
5. When is counting sort a bad choice?
6. At most how many probes does binary search need for 1,000 items?
7. What is the difference between lower and upper bound?
8. Why do we merge `nums1` from the back in LeetCode 88?
9. Why does selection sort take $O(n^2)$ even on sorted input?
10. What makes "binary search on the answer" valid?

**Answers**

1. Order is what tells us a whole half cannot contain the target.
2. Bubble, insertion and merge. Selection and quick are not.
3. Each item moves only a short distance, so the inner loop barely runs.
4. Already sorted or reverse sorted data (and, with this kind of partition, many equal values).
5. When the value range is huge compared with $n$, or values aren't integer-like.
6. 10, because $2^{10} = 1024 > 1000$.
7. Lower: first item `>= target`. Upper: first item `> target`.
8. The free space is at the back, so no unread value gets overwritten.
9. It cannot know the minimum without scanning the whole unsorted part.
10. The feasibility check changes from False to True (or back) only once.

### Coding questions

**P1. Count occurrences.** How many times does `t` appear in a sorted array? Target $O(\log n)$.

```python
from bisect import bisect_left, bisect_right

def count_occurrences(a, t):
    return bisect_right(a, t) - bisect_left(a, t)

print(count_occurrences([1, 2, 2, 2, 5], 2))  # 3
print(count_occurrences([1, 2, 2, 2, 5], 4))  # 0
```

**P2. Single element in a sorted array (LeetCode 540).** Every value appears twice except one. Find it in $O(\log n)$.

*Why `m -= m % 2` works:* Before the single element, every pair occupies `(even, odd)` indices (`(0,1), (2,3), ...`). After the single element, pairs shift to `(odd, even)`. Forcing `m` to be even lets us check `nums[m] == nums[m + 1]`: if equal, the single element is to the right (`l = m + 2`); if not, the pairing is already broken at or before `m` (`r = m`).

*Dry run on `[1, 1, 2, 3, 3, 4, 4, 8, 8]` (indices `0..8`):*
- `l=0, r=8`: `m=4` (even). `nums[4]=3 != nums[5]=4` → broken! `r = 4`.
- `l=0, r=4`: `m=2` (even). `nums[2]=2 != nums[3]=3` → `r = 2`.
- `l=0, r=2`: `m=1` → forced even `m=0`. `nums[0]=1 == nums[1]=1` → intact! `l = 2`.
- `l=2 == r=2` → return `nums[2] = 2`.

```python
def single_non_duplicate(nums):
    l, r = 0, len(nums) - 1
    while l < r:
        m = (l + r) // 2
        m -= m % 2                  # force m to be even (start of an expected pair)
        if nums[m] == nums[m + 1]:  # pairing still intact -> single element is to the right
            l = m + 2
        else:                       # pairing broken -> single element is at m or to the left
            r = m
    return nums[l]

print(single_non_duplicate([1, 1, 2, 3, 3, 4, 4, 8, 8]))  # 2
```

**Complexity:** $O(\log n)$ time, $O(1)$ space.

**P3. Ship packages within D days (LeetCode 1011).** Packages are loaded in order. Find the smallest ship capacity that finishes within `days`.

*Bounds:* The minimum capacity is `max(weights)` (a single package cannot be split); the maximum needed is `sum(weights)` (ship everything in 1 day). With `weights = [1..10], days = 5`, `cap = 15` splits into `[1..5]=15`, `[6,7]=13`, `[8]=8`, `[9]=9`, `[10]=10` (5 days), whereas `cap = 14` needs 6 days.

```python
def ship_within_days(weights, days):
    def days_needed(cap):
        used, load = 1, 0
        for w in weights:
            if load + w > cap:
                used += 1
                load = 0
            load += w
        return used

    l, r = max(weights), sum(weights)
    while l < r:
        m = (l + r) // 2
        if days_needed(m) <= days:
            r = m
        else:
            l = m + 1
    return l

print(ship_within_days([1, 2, 3, 4, 5, 6, 7, 8, 9, 10], 5))  # 15
```

**Complexity:** $O(n \log S)$ time (where $S = \sum \text{weights}$), $O(1)$ space.

**P4. Merge intervals (LeetCode 56).** Combine all overlapping intervals (here touching ones do merge). Sort by start.

```python
def merge_intervals(intervals):
    out = []
    for start, end in sorted(intervals):
        if out and start <= out[-1][1]:
            out[-1][1] = max(out[-1][1], end)
        else:
            out.append([start, end])
    return out

print(merge_intervals([[1, 3], [8, 10], [2, 6], [15, 18]]))  # [[1, 6], [8, 10], [15, 18]]
```

**Complexity:** $O(n \log n)$ time, $O(n)$ space.

**P5. Search in a rotated array with duplicates (LeetCode 81).** Return `True` or `False`.

When `nums[l] == nums[m] == nums[r]` (for example searching for `0` in `[1, 0, 1, 1, 1]`: `l=0, m=2, r=4` are all `1`), we cannot tell which half is sorted, so safely shrink both ends (`l += 1; r -= 1`).

```python
def search_rotated_dup(nums, target):
    l, r = 0, len(nums) - 1
    while l <= r:
        m = (l + r) // 2
        if nums[m] == target:
            return True
        if nums[l] == nums[m] == nums[r]:
            l += 1
            r -= 1
        elif nums[l] <= nums[m]:
            if nums[l] <= target < nums[m]:
                r = m - 1
            else:
                l = m + 1
        else:
            if nums[m] < target <= nums[r]:
                l = m + 1
            else:
                r = m - 1
    return False

print(search_rotated_dup([2, 5, 6, 0, 0, 1, 2], 0))  # True
print(search_rotated_dup([2, 5, 6, 0, 0, 1, 2], 3))  # False
```

**Complexity:** Average $O(\log n)$, worst $O(n)$ (all duplicates), $O(1)$ space.

**P6. Count inversions.** Count pairs `i < j` with `a[i] > a[j]`. Brute force is $O(n^2)$; merge sort does it in $O(n \log n)$.

When an item `right[j]` is smaller than `left[i]`, it is also smaller than **every** remaining item in `left[i:]` (since `left` is sorted), adding `len(left) - i` inversions in one $O(1)$ step!

*Trace on `[2, 4, 1, 3, 5]`* (`left = [1, 2, 4]` with 2 inversions `(2,1), (4,1)`, `right = [3, 5]` with 0 inversions):
- Compare `1 < 3`: take `1`.
- Compare `2 < 3`: take `2`.
- Compare `4 > 3`: take `3`, and since `left[i:] = [4]` has length `1`, add `1` more inversion `(4, 3)` → total **3 inversions**.

```python
def count_inversions(a):
    def solve(x):
        if len(x) <= 1:
            return x, 0
        mid = len(x) // 2
        left, c1 = solve(x[:mid])
        right, c2 = solve(x[mid:])
        out, i, j, count = [], 0, 0, c1 + c2
        while i < len(left) and j < len(right):
            if left[i] <= right[j]:
                out.append(left[i])
                i += 1
            else:
                out.append(right[j])
                j += 1
                count += len(left) - i    # right[j] is smaller than all remaining left[i:]
        return out + left[i:] + right[j:], count
    return solve(a)[1]

print(count_inversions([2, 4, 1, 3, 5]))  # 3
```

**Complexity:** $O(n \log n)$ time, $O(n)$ space.
