# Graphs and Graph Algorithms in Python

> **Reference Videos:** [Video 1](https://www.youtube.com/watch?v=qSQa_VxJe8s) · [Video 2](https://www.youtube.com/watch?v=4jyESQDrpls) · [Playlist](https://www.youtube.com/playlist?list=PLKYEe2WisBTHCmJ6IfEMjg8o--Bvfc5gt)

## Table of Contents

- [1. What Is a Graph](#1-what-is-a-graph)
- [2. Storing a Graph](#2-storing-a-graph)
- [3. Breadth-First Search](#3-breadth-first-search)
- [4. Depth-First Search](#4-depth-first-search)
- [5. Connectivity Problems](#5-connectivity-problems)
- [6. Grids as Graphs](#6-grids-as-graphs)
- [7. BFS for Shortest Paths](#7-bfs-for-shortest-paths)
- [8. Cycle Detection](#8-cycle-detection)
- [9. Topological Sorting](#9-topological-sorting)
- [10. Weighted Shortest Paths](#10-weighted-shortest-paths)
- [11. Minimum Spanning Trees](#11-minimum-spanning-trees)
- [12. Complexity Summary](#12-complexity-summary)
- [13. Cheat Sheet and Templates](#13-cheat-sheet-and-templates)
- [14. Practice Problems](#14-practice-problems)

---

## 1. What Is a Graph

A **graph** is a set of **vertices** (also called nodes) and **edges** that connect pairs of them. It is written $G = (V, E)$.

```text
      Toronto -------- New York
          \              /
           \            /
                  UK -------> Egypt -------> India
                  ^                            |
                  +----------------------------+          Bermuda  (no edges)
```

**Where graphs appear:** maps (places and roads), social networks (people and follows), course prerequisites (courses and dependencies), computer networks, and puzzles (states and moves).

> **Key idea:** if your problem has "things" and "relationships between things", it is probably a graph problem.

### Terminology

| Term | Meaning |
|---|---|
| Adjacent / neighbour | Two nodes joined by an edge |
| Undirected edge | Works both ways, like a two-way road |
| Directed edge | Works one way, like a one-way road |
| Weighted edge | Carries a number: distance, time, cost |
| Degree | Number of edges at a node (undirected) |
| In-degree / out-degree | Edges coming in / going out (directed) |
| Path | A sequence of nodes joined by edges |
| Cycle | A path that returns to its start without reusing an edge |
| Connected | Every node can reach every other node (undirected) |
| Connected component | A maximal connected piece of an undirected graph |
| DAG | Directed acyclic graph |

A node may have no edges at all, and a graph need not be connected.

### Trees and linked lists are graphs

A **tree** is a connected, acyclic, undirected graph. A rooted tree is often drawn with its edges pointing away from the root. A **linked list** is a tree with no branching.

```text
tree (yes)        not a tree (cycle)       not a tree (disconnected)
    1                 1 --- 2                  1 --- 2
   / \                |   /                    3     4
  2   3               | /
      |               3
      4
```

A tree with $n$ nodes has exactly $n - 1$ edges. Fewer cannot connect everything; one more creates a cycle. The reverse also helps: a graph is a tree if it is connected **and** has $n - 1$ edges.

A simple undirected graph has at most $\frac{n(n-1)}{2}$ edges (choosing 2 distinct vertices out of $n$: $\binom{n}{2} = \frac{n(n-1)}{2}$; in a simple directed graph each pair $(u,v)$ can go both ways, giving at most $n(n-1)$ edges). When $E$ is close to $V^2$ the graph is **dense**; when $E \approx V$ (or $E \ll V^2$) it is **sparse**.

---

## 2. Storing a Graph

We will use this **directed** graph with `n = 8` for the first few sections:

```text
      0 ----> 1 ----> 2 <----------+
      |               ^            |
      v               |            |
      3 ------------> 4 <------->  5
     / \
    v   v
    6   7

edges: (0,1) (1,2) (0,3) (3,4) (3,6) (3,7) (4,2) (4,5) (5,4) (5,2)
```

**Edge list.** Just the list of pairs. Compact, but finding a node's neighbours means scanning every edge.

**Adjacency matrix.** An $n \times n$ table where `M[u][v] = 1` means there is an edge from `u` to `v`.

```text
     0 1 2 3 4 5 6 7
 0 [ 0 1 0 1 0 0 0 0 ]
 1 [ 0 0 1 0 0 0 0 0 ]
 2 [ 0 0 0 0 0 0 0 0 ]
 3 [ 0 0 0 0 1 0 1 1 ]
 ...
```

**Adjacency list.** For each node, a list of its neighbours. This is the usual choice.

```text
0: [1, 3]     1: [2]     2: []     3: [4, 6, 7]
4: [2, 5]     5: [4, 2]  6: []     7: []
```

```python
from collections import defaultdict

n = 8
edges = [[0,1],[1,2],[0,3],[3,4],[3,6],[3,7],[4,2],[4,5],[5,4],[5,2]]

# Build n x n matrix with independent rows.
# Pitfall: [[0] * n] * n creates n references to the SAME list object,
# so editing matrix[0][1] would mutate matrix[k][1] for every row k.
matrix = [[0] * n for _ in range(n)]
for u, v in edges:
    matrix[u][v] = 1                   # for undirected graphs, also set matrix[v][u] = 1

# Adjacency list: maps each node u to a list of its outgoing neighbors
graph = defaultdict(list)
for u, v in edges:
    graph[u].append(v)                 # for undirected graphs, also append u to graph[v]

print(matrix[3])  # [0, 0, 0, 0, 1, 0, 1, 1]
print(graph[3])  # [4, 6, 7]
print(graph.get(2, []))  # []
```

Reading `graph[x]` on a `defaultdict` creates an empty entry. Use `graph.get(x, [])` if you must not change the dictionary.

**Weighted graphs** store the weight with the neighbour:

```python
edges = [(0, 1, 4), (0, 2, 4), (1, 2, 2)]   # (u, v, weight), undirected
n = 3
adj = [[] for _ in range(n)]
for u, v, w in edges:
    adj[u].append((v, w))
    adj[v].append((u, w))

print(adj)  # [[(1, 4), (2, 4)], [(0, 4), (2, 2)], [(0, 4), (1, 2)]]
```

In a weighted matrix, store the weight in the cell and use `float("inf")` (or `None`) for "no edge", since 0 or -1 could be real weights.

**Node objects.** Like linked lists and trees, a graph can be made of objects that hold references to their neighbours.

```python
class Node:
    def __init__(self, value):
        self.value = value
        self.neighbors = []          # references to other Node objects

    def __str__(self):
        return f"Node({self.value})"

    def display(self):
        print(f"{self.value} -> {[x.value for x in self.neighbors]}")

a, b = Node("A"), Node("B")
a.neighbors.append(b)
b.neighbors.append(a)
a.display()
print(a.neighbors[0])  # Node(B)
```

Calling `a.display()` prints `A -> ['B']`.

| Operation | Edge list | Matrix | Adjacency list |
|---|---|---|---|
| Space | $O(E)$ | $O(V^2)$ | $O(V+E)$ |
| Is there an edge (u, v)? | $O(E)$ | $O(1)$ | $O(\deg u)$ |
| List neighbours of u | $O(E)$ | $O(V)$ | $O(\deg u)$ |

Use a matrix for dense graphs ($E \approx V^2$) or when $O(1)$ edge lookup `matrix[u][v]` is critical. Otherwise use an adjacency list — for a sparse graph with $V = 10^5$ nodes and $E = 10^5$ edges, an adjacency list uses $\sim 2 \times 10^5$ entries whereas a matrix needs $10^{10}$ cells (instant memory limit exceeded). Note: $\deg(u)$ is the degree of $u$ (number of incident edges; in directed graphs, out-degree).

---

## 3. Breadth-First Search

**Intuition.** Explore like ripples in water: first the start (distance 0), then all nodes 1 edge away, then 2 edges away, and so on. A **queue** (FIFO: first in, first out) enforces this level-by-level order because every newly discovered neighbor is placed at the back behind all nodes of the current layer. In Python use `collections.deque`, whose `popleft()` is $O(1)$ (`list.pop(0)` shifts all remaining elements and costs $O(n)$).

The `seen` set is essential. Without it, a cycle like `0 - 1 - 0` would bounce nodes back into the queue forever.

> **Key idea (Mark on Push, not Pop):** mark a node as `seen` **when you enqueue it**, not when you dequeue it. Consider a diamond graph `0 -> 1`, `0 -> 2`, `1 -> 3`, `2 -> 3`:
>
> ```text
>     0          Mark on pop bug:
>    / \         - 0 pops, pushes 1 and 2
>   1   2        - 1 pops, sees 3 not marked yet -> pushes 3
>    \ /         - 2 pops, sees 3 STILL not marked -> pushes 3 AGAIN!
>     3          (On dense graphs this causes exponential duplicate queue entries.)
> ```
>
> Marking on enqueue ensures each node enters the queue **at most once**.

```text
5 ----- 1 ----- 2
        |       |
        0 ----- 4
        |       |
        +-- 3 --+

levels from 0:   {0}   {1, 3, 4}   {2, 5}
edges: 0-1 0-3 0-4 1-2 1-5 2-4 3-4   (undirected)
```

```python
from collections import deque

def bfs(graph, source):
    seen = {source}                      # mark source immediately so nothing re-queues it
    queue = deque([source])              # FIFO queue holds the current and next frontier
    order = []
    while queue:
        node = queue.popleft()           # O(1) pop from front guarantees level-order
        order.append(node)
        for nei in graph[node]:
            if nei not in seen:
                seen.add(nei)            # mark BEFORE appending to avoid duplicates
                queue.append(nei)
    return order

g = [[1, 3, 4], [0, 2, 5], [1, 4], [0, 4], [0, 2, 3], [1]]
print(bfs(g, 0))  # [0, 1, 3, 4, 2, 5]

directed = [[1, 3], [2], [], [4, 6, 7], [2, 5], [4, 2], [], []]
print(bfs(directed, 0))  # [0, 1, 3, 2, 4, 6, 7, 5]
```

**Dry run** on the undirected graph `g`

```text
pop   newly queued   queue after      order
 -        0          [0]
 0     1, 3, 4       [1, 3, 4]        0
 1     2, 5          [3, 4, 2, 5]     0 1
 3     -             [4, 2, 5]        0 1 3
 4     -             [2, 5]           0 1 3 4
 2     -             [5]              0 1 3 4 2
 5     -             []               0 1 3 4 2 5
```

A traversal order is not unique: it depends on the start node and the order of the neighbour lists.

---

## 4. Depth-First Search

**Intuition.** Follow one path as far as possible, then **backtrack** and try the next branch, like exploring a maze.

### 4.1 Recursive

```python
def dfs_recursive(graph, source):
    seen, order = set(), []

    def visit(node):
        seen.add(node)
        order.append(node)
        for nei in graph[node]:
            if nei not in seen:
                visit(nei)

    visit(source)
    return order

directed = [[1, 3], [2], [], [4, 6, 7], [2, 5], [4, 2], [], []]
print(dfs_recursive(directed, 0))  # [0, 1, 2, 3, 4, 5, 6, 7]

g = [[1, 3, 4], [0, 2, 5], [1, 4], [0, 4], [0, 2, 3], [1]]
print(dfs_recursive(g, 0))  # [0, 1, 2, 4, 3, 5]
```

**Dry run** on the directed graph

```text
visit 0
  visit 1
    visit 2        dead end, back to 1, back to 0
  visit 3
    visit 4        (2 already seen)
      visit 5      (4 and 2 already seen)
    visit 6
    visit 7
```

### 4.2 Iterative with a stack

Replace the call stack with your own list. Mark a node when you **pop** it to get a true depth-first order. Push neighbours in reverse so the first neighbour is handled first.

```python
def dfs_iterative(graph, source):
    seen, order = set(), []
    stack = [source]
    while stack:
        node = stack.pop()               # LIFO: dive deep along most recently pushed branch
        if node in seen:                 # mark-on-pop: node may have been pushed by an earlier branch
            continue
        seen.add(node)
        order.append(node)
        # Push neighbors in reverse so the first neighbor is on top of the stack,
        # matching the traversal order of recursive DFS.
        for nei in reversed(graph[node]):
            if nei not in seen:
                stack.append(nei)
    return order

directed = [[1, 3], [2], [], [4, 6, 7], [2, 5], [4, 2], [], []]
print(dfs_iterative(directed, 0))  # [0, 1, 2, 3, 4, 5, 6, 7]
```

A shorter version marks nodes when they are **pushed**. It still visits every reachable node once, but the order is not a strict depth-first order:

```python
def traverse_with_stack(graph, source):
    seen, order, stack = {source}, [], [source]
    while stack:
        node = stack.pop()
        order.append(node)
        for nei in graph[node]:
            if nei not in seen:
                seen.add(nei)
                stack.append(nei)
    return order

directed = [[1, 3], [2], [], [4, 6, 7], [2, 5], [4, 2], [], []]
print(traverse_with_stack(directed, 0))  # [0, 3, 7, 6, 4, 5, 2, 1]
```

That is fine for reachability and counting. Do not use it where DFS order matters (cycle detection, topological sort).

### BFS or DFS?

| Need | Use |
|---|---|
| Fewest edges from the start | BFS |
| Reachability, components | Either |
| Cycle detection, ordering by dependencies | DFS (or Kahn's BFS) |
| Very deep graph in Python | BFS or iterative DFS (recursion limit is about 1000) |

**Why iterative DFS marks on pop (unlike BFS):** On a diamond `0 -> 1, 0 -> 2, 1 -> 3, 2 -> 3`, if iterative DFS marked `seen` on push, `0` would mark both `1` and `2` immediately; then `1` visits `3` (fine), but in graphs where a neighbor pushed early gets reached along a longer path before being popped (e.g. `0 -> [1, 3]`, `1 -> [2]`, `2 -> [3]`), marking on push lets `0` claim `3` prematurely before `0 -> 1 -> 2 -> 3` runs, breaking true depth-first discovery order. Marking on pop guarantees true DFS order at the cost of `if node in seen: continue`.

**BFS vs DFS on the same graph (`0 -> 1, 0 -> 2, 1 -> 3, 2 -> 3`):**

```text
Graph:       0           BFS (Queue):  0 -> 1, 2 -> 3   (wavefront by distance)
            / \          DFS (Stack):  0 -> 1 -> 3 -> 2 (plunge down first branch)
           1   2
            \ /
             3
```

**Complexity (adjacency list).** Each reachable node is popped and processed once (iterative DFS pushes at most $O(E)$ times total), and each edge is inspected once in a directed graph (twice in an undirected graph, once from each endpoint): $O(V + E)$ time. Extra space for `seen` and the queue/stack/recursion frame is $O(V)$ (plus $O(V+E)$ to store the graph). With an adjacency matrix, scanning a row for neighbors takes $O(V)$ per vertex, so total time becomes $O(V^2)$.

---

## 5. Connectivity Problems

### 5.1 Find if Path Exists in Graph (LeetCode 1971)

**Statement.** Given an undirected graph with `n` nodes, is there a path from `source` to `destination`?

**Examples.** `n=3, edges=[[0,1],[1,2],[2,0]], 0 to 2` gives `True`.

```text
0 --- 1        3 --- 5        0 to 5 ?  No: they are in
 \                \  |                   different pieces
  2                 4
```

**Brute force.** Repeatedly scan the whole edge list to grow the reachable set until nothing changes: $O(V \cdot E)$.

**Optimised.** Build an adjacency list and run one DFS from the source.

```python
def valid_path(n, edges, source, destination):
    graph = [[] for _ in range(n)]
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)
    seen, stack = {source}, [source]
    while stack:
        node = stack.pop()
        if node == destination:
            return True
        for nei in graph[node]:
            if nei not in seen:
                seen.add(nei)
                stack.append(nei)
    return False

print(valid_path(3, [[0,1],[1,2],[2,0]], 0, 2))  # True
print(valid_path(6, [[0,1],[0,2],[3,5],[5,4],[4,3]], 0, 5))  # False
```

**Trace** (second example): pop 0, push 1 and 2; pop 2; pop 1; stack empty, 5 never reached.

**Complexity.** $O(V+E)$ time and space. **Variations:** BFS; Union-Find (section 11) when there are many queries.

### 5.2 Number of Provinces (LeetCode 547): counting connected components

**Statement.** `isConnected[i][j] = 1` means cities `i` and `j` are directly linked. A province is a connected group. Count the provinces.

**Example.** `[[1,1,0],[1,1,0],[0,0,1]]` gives `2`.

**Intuition.** One traversal covers exactly one component. So loop over all nodes and start a new traversal at every node not yet seen. **The number of starts is the answer.**

```text
0 --- 1 --- 5      2 --- 3 --- 4      7
                    \
                     6
start at 0 covers {0,1,5}; start at 2 covers {2,3,4,6}; start at 7 covers {7}
=> 3 components
```

The input is an adjacency **matrix**, so finding neighbours means scanning a row.

```python
def find_circle_num(is_connected):
    n = len(is_connected)
    seen = set()

    def visit(i):
        seen.add(i)
        for j in range(n):
            if is_connected[i][j] == 1 and j not in seen:
                visit(j)

    provinces = 0
    for i in range(n):
        if i not in seen:
            provinces += 1
            visit(i)
    return provinces

def count_components(n, edges):          # same idea with an edge list
    graph = [[] for _ in range(n)]
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)
    seen, count = set(), 0
    for start in range(n):
        if start in seen:
            continue
        count += 1
        seen.add(start)
        stack = [start]
        while stack:
            for nei in graph[stack.pop()]:
                if nei not in seen:
                    seen.add(nei)
                    stack.append(nei)
    return count

print(find_circle_num([[1,1,0],[1,1,0],[0,0,1]]))  # 2
print(count_components(8, [[0,1],[1,5],[2,3],[3,4],[2,6]]))  # 3
```

**Trace** (first example): `i=0` new, count 1, visits 0 and 1. `i=1` seen. `i=2` new, count 2.

**Complexity.** Matrix version: $O(n^2)$ time, $O(n)$ space. Edge-list version: $O(V+E)$.

**Variations.** Size of the largest component; Union-Find.

---

## 6. Grids as Graphs

A grid is a graph in disguise: **each cell is a node**, and its up, down, left and right cells are its neighbours. No adjacency list is needed.

```text
          (r-1,c)
(r,c-1)    (r,c)    (r,c+1)
          (r+1,c)
```

Always check the bounds before using a neighbour. For an $R \times C$ grid, $V = RC$ and $E \le 4RC$, so traversal is $O(RC)$. The code below uses an explicit stack or queue to avoid Python's recursion limit.

### 6.1 Number of Islands (LeetCode 200)

**Statement.** In a grid of `"1"` (land) and `"0"` (water), count the islands (land joined up, down, left or right).

**Example.**

```text
1 1 0 0 0
1 1 0 0 0
0 0 1 0 0        answer: 3
0 0 0 1 1        (diagonal touching does not join)
```

**Intuition.** This is "count connected components". Each time you find unvisited land, count 1 and flood the whole island.

```python
def num_islands(grid):
    rows, cols = len(grid), len(grid[0])
    seen = set()
    count = 0
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] != "1" or (r, c) in seen:
                continue
            count += 1
            seen.add((r, c))
            stack = [(r, c)]
            while stack:
                x, y = stack.pop()
                for nx, ny in ((x+1, y), (x-1, y), (x, y+1), (x, y-1)):
                    if (0 <= nx < rows and 0 <= ny < cols
                            and grid[nx][ny] == "1" and (nx, ny) not in seen):
                        seen.add((nx, ny))
                        stack.append((nx, ny))
    return count

grid = [list("11000"), list("11000"), list("00100"), list("00011")]
print(num_islands(grid))  # 3
```

**Trace:** flood from (0,0) covers 4 cells (count 1); (2,2) is alone (count 2); (3,3) and (3,4) (count 3).

**Complexity.** $O(RC)$ time and space. **Variations:** modify the grid instead of using `seen`; count distinct island shapes.

### 6.2 Max Area of Island (LeetCode 695)

**Statement.** Grid of `1` and `0`. Return the size of the largest island, or 0.

**Example.** `[[1,1,0],[1,0,0],[0,0,1]]` gives `3`.

**Approach.** Same flood fill, but count the cells in each island and keep the maximum.

```text
[1 1] 0
[1] 0 0        island A: 3 cells
 0  0 [1]      island B: 1 cell
```

```python
def max_area_of_island(grid):
    rows, cols = len(grid), len(grid[0])
    seen = set()
    best = 0
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] != 1 or (r, c) in seen:
                continue
            seen.add((r, c))
            stack, area = [(r, c)], 0
            while stack:
                x, y = stack.pop()
                area += 1
                for nx, ny in ((x+1, y), (x-1, y), (x, y+1), (x, y-1)):
                    if (0 <= nx < rows and 0 <= ny < cols
                            and grid[nx][ny] == 1 and (nx, ny) not in seen):
                        seen.add((nx, ny))
                        stack.append((nx, ny))
            best = max(best, area)
    return best

print(max_area_of_island([[1,1,0],[1,0,0],[0,0,1]]))  # 3
print(max_area_of_island([[0,0]]))  # 0
```

**Trace:** from (0,0): pop it (area 1), push (1,0) and (0,1); pop both (area 3). From (2,2): area 1. Best 3.

**Complexity.** $O(RC)$. **Variations:** island perimeter; make one water cell land to get the biggest island (LeetCode 827).

### 6.3 Surrounded Regions (LeetCode 130)

**Statement.** In a board of `"X"` and `"O"`, turn every `O` region that is fully surrounded by `X` into `X`. Regions touching the border survive. Modify in place.

**Brute force.** Flood each region, check whether it touched the border, then flip it or not. This works but needs extra bookkeeping.

**Key idea:** think in reverse. An `O` is safe only if it connects to a **border** `O`. Mark those, flip everything else.

```text
before          mark safe (S)       after
X X X X         X X X X             X X X X
X O O X         X O O X             X X X X
X X O X         X X O X             X X X X
X O X X         X S X X             X O X X
```

```python
def solve(board):
    rows, cols = len(board), len(board[0])
    stack = [(r, c) for r in range(rows) for c in range(cols)
             if (r in (0, rows-1) or c in (0, cols-1)) and board[r][c] == "O"]
    while stack:
        r, c = stack.pop()
        if board[r][c] != "O":
            continue
        board[r][c] = "S"                  # safe
        for nr, nc in ((r+1, c), (r-1, c), (r, c+1), (r, c-1)):
            if 0 <= nr < rows and 0 <= nc < cols and board[nr][nc] == "O":
                stack.append((nr, nc))
    for r in range(rows):
        for c in range(cols):
            board[r][c] = "O" if board[r][c] == "S" else "X"
    return board

b = [list("XXXX"), list("XOOX"), list("XXOX"), list("XOXX")]
print(["".join(row) for row in solve(b)])  # ['XXXX', 'XXXX', 'XXXX', 'XOXX']
```

**Trace:** the only border `O` is (3,1); it has no `O` neighbour. The three inner `O`s are flipped.

**Complexity.** $O(RC)$ time and space. **Variations:** number of enclaves (LeetCode 1020).

### 6.4 Pacific Atlantic Water Flow (LeetCode 417)

**Statement.** `heights[r][c]` is land height. The Pacific touches the top and left edges, the Atlantic the bottom and right. Water flows to a neighbour of **equal or lower** height. List the cells that can reach **both** oceans.

**Example.** For the grid below the answer is the cells marked `*`.

```text
            Pacific
        1   2   2   3   5*
      P 3   2   3   4*  4*
      a 2   4   5*  3   1     Atlantic
      c 6*  7*  1   4   5
        5*  1   1   2   4
```

**Brute force.** DFS from every cell: $O((RC)^2)$.

**Key idea:** reverse the flow. Start at each ocean's edge and climb to neighbours that are **equal or higher**. The answer is the intersection of the two reachable sets.

```python
def pacific_atlantic(heights):
    rows, cols = len(heights), len(heights[0])

    def climb(starts):
        seen = set(starts)
        stack = list(seen)
        while stack:
            r, c = stack.pop()
            for nr, nc in ((r+1, c), (r-1, c), (r, c+1), (r, c-1)):
                if (0 <= nr < rows and 0 <= nc < cols and (nr, nc) not in seen
                        and heights[nr][nc] >= heights[r][c]):
                    seen.add((nr, nc))
                    stack.append((nr, nc))
        return seen

    pacific = climb([(0, c) for c in range(cols)] + [(r, 0) for r in range(rows)])
    atlantic = climb([(rows-1, c) for c in range(cols)] +
                     [(r, cols-1) for r in range(rows)])
    return sorted([r, c] for r, c in pacific & atlantic)

h = [[1,2,2,3,5],[3,2,3,4,4],[2,4,5,3,1],[6,7,1,4,5],[5,1,1,2,4]]
print(pacific_atlantic(h))  # [[0, 4], [1, 3], [1, 4], [2, 2], [3, 0], [3, 1], [4, 0]]
```

**Trace** (cell (2,2), height 5): from the Pacific, climb 1, 2, 2 along the top, down to (1,2)=3, then to (2,2)=5. From the Atlantic, climb from (2,4)=1 to (2,3)=3, then to (2,2)=5. It is in both sets.

**Complexity.** $O(RC)$ time and space. **Variations:** any "which cells can reach the boundary" question.

---

## 7. BFS for Shortest Paths

In an **unweighted** graph, BFS reaches every node by the fewest possible edges, because it finishes all nodes at distance $d$ before expanding any node at distance $d+1$.

**Why BFS guarantees shortest paths (Queue Invariant):** At any point in the `while` loop, the queue contains at most two consecutive distance layers: nodes at distance $d$ in front, followed by newly pushed nodes at distance $d+1$ at the back. Therefore distances leave the queue in non-decreasing order ($0, 1, 1, 2, 2, \ldots$), so the **very first** time BFS discovers a vertex `v` (`dist[v] == -1`), that path is guaranteed to have the minimum possible edge count.

> **Key idea:** "minimum number of steps / moves / minutes", where every step costs the same, means BFS.

Process the queue level by level (using `for _ in range(len(queue)):`), or store the distance array `dist` / tuple `(node, d)`.

```python
from collections import deque

def bfs_distances(graph, source):
    dist = [-1] * len(graph)             # -1 serves double duty: "unvisited" and "unreachable"
    dist[source] = 0
    queue = deque([source])
    while queue:
        u = queue.popleft()              # smallest distances are always popped first
        for v in graph[u]:
            if dist[v] == -1:            # first visit is guaranteed to be shortest
                dist[v] = dist[u] + 1
                queue.append(v)
    return dist

g = [[1, 3, 4], [0, 2, 5], [1, 4], [0, 4], [0, 2, 3], [1]]
print(bfs_distances(g, 0))  # [0, 1, 2, 1, 1, 2]
```

### 7.1 Rotting Oranges (LeetCode 994): multi-source BFS

**Statement.** `0` empty, `1` fresh, `2` rotten. Each minute, rot spreads to the four neighbours. Return the minutes until no fresh orange remains, or `-1`.

**Example.** `[[2,1,1],[1,1,0],[0,1,1]]` gives `4`.

```text
t=0      t=1      t=2      t=3      t=4
2 1 1    2 2 1    2 2 2    2 2 2    2 2 2
1 1 0    2 1 0    2 2 0    2 2 0    2 2 0
0 1 1    0 1 1    0 1 1    0 2 1    0 2 2
```

**Brute force.** Every minute, scan the whole grid and rot neighbours: $O((RC)^2)$.

**Optimised.** Put **all** rotten oranges in the queue at time 0. BFS then spreads from all of them at once.

```python
from collections import deque

def oranges_rotting(grid):
    grid = [row[:] for row in grid]          # keep the input unchanged
    rows, cols = len(grid), len(grid[0])
    queue, fresh = deque(), 0
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == 2:
                queue.append((r, c))
            elif grid[r][c] == 1:
                fresh += 1
    minutes = 0
    while queue and fresh:
        minutes += 1
        for _ in range(len(queue)):          # exactly one level
            r, c = queue.popleft()
            for nr, nc in ((r+1, c), (r-1, c), (r, c+1), (r, c-1)):
                if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == 1:
                    grid[nr][nc] = 2
                    fresh -= 1
                    queue.append((nr, nc))
    return -1 if fresh else minutes

print(oranges_rotting([[2,1,1],[1,1,0],[0,1,1]]))  # 4
print(oranges_rotting([[2,1,1],[0,1,1],[1,0,1]]))  # -1
print(oranges_rotting([[0,2]]))  # 0
```

**Trace:** the grids above are the trace. Fresh count goes 6, 4, 2, 1, 0.

**Complexity.** $O(RC)$ time and space. **Variations:** distance to the nearest 0 (practice P3); walls and gates.

### 7.2 Snakes and Ladders (LeetCode 909)

**Statement.** An $n \times n$ board is numbered $1..n^2$ from the bottom-left, changing direction each row. A die moves you 1 to 6 squares. If you land on a square with a snake or ladder, you must take it (only once per move). Return the fewest rolls to reach $n^2$, or `-1`.

```text
36 35 34 33 32 31
25 26 27 28 29 30      board[r][c] = -1 means nothing,
24 23 22 21 20 19      otherwise it is the destination square
13 14 15 16 17 18
12 11 10  9  8  7
 1  2  3  4  5  6
```

**Intuition.** Squares are nodes, each die roll is an edge of cost 1, so use BFS. The only tricky part is converting a square number to row and column.

$$q, rem = \text{divmod}(s-1,\ n) \qquad row = n-1-q$$

The column is `rem` on even `q` and `n-1-rem` on odd `q`.

```python
from collections import deque

def snakes_and_ladders(board):
    n = len(board)

    def jump(s):
        q, rem = divmod(s - 1, n)
        r, c = n - 1 - q, rem if q % 2 == 0 else n - 1 - rem
        return s if board[r][c] == -1 else board[r][c]

    queue, seen = deque([(1, 0)]), {1}
    while queue:
        square, rolls = queue.popleft()
        if square == n * n:
            return rolls
        for nxt in range(square + 1, min(square + 6, n * n) + 1):
            dest = jump(nxt)
            if dest not in seen:
                seen.add(dest)
                queue.append((dest, rolls + 1))
    return -1

board = [[-1]*6, [-1]*6, [-1]*6,
         [-1, 35, -1, -1, 13, -1],
         [-1]*6,
         [-1, 15, -1, -1, -1, -1]]
print(snakes_and_ladders(board))  # 4
```

**Trace of one best route:** 1, roll to 2 (ladder to 15), roll to 17 (snake to 13), roll to 14 (ladder to 35), roll to 36. Four rolls.

**Complexity.** $O(n^2)$ time and space. **Variations:** different die sizes; weighted moves would need Dijkstra.

### 7.3 Minimum Genetic Mutation (LeetCode 433)

**Statement.** Genes are 8-letter strings over `A C G T`. One mutation changes one letter, and every intermediate gene must be in `bank`. Return the fewest mutations from `start` to `end`, or `-1`.

**Example.** `AACCGGTT` to `AAACGGTA` with bank `[AACCGGTA, AACCGCTA, AAACGGTA]` gives `2`.

```text
AACCGGTT -> AACCGGTA -> AAACGGTA
                  \
                   -> AACCGCTA
```

**Intuition.** The graph is **implicit**: nodes are genes, edges join genes one letter apart. Generate neighbours on the fly ($8 \times 3 = 24$ candidates) and BFS.

```python
from collections import deque

def min_mutation(start, end, bank):
    bank = set(bank)
    queue, seen = deque([(start, 0)]), {start}
    while queue:
        gene, steps = queue.popleft()
        if gene == end:
            return steps
        for i in range(len(gene)):
            for ch in "ACGT":
                nxt = gene[:i] + ch + gene[i+1:]
                if nxt in bank and nxt not in seen:
                    seen.add(nxt)
                    queue.append((nxt, steps + 1))
    return -1

print(min_mutation("AACCGGTT", "AAACGGTA",
                   ["AACCGGTA", "AACCGCTA", "AAACGGTA"]))  # 2
print(min_mutation("AACCGGTT", "AACCGGTA", []))  # -1
```

**Trace:** step 0 `AACCGGTT`; step 1 `AACCGGTA`; step 2 finds `AAACGGTA` and `AACCGCTA`.

**Complexity.** With bank size $B$ and gene length $L$, $O(B \cdot 4L \cdot L)$ time (building each string costs $L$), $O(B)$ space.

### 7.4 Word Ladder (LeetCode 127)

**Statement.** Change `begin` into `end` one letter at a time, each new word being in `word_list`. Return the number of **words** in the shortest chain, or `0`.

**Example.** `hit` to `cog` with `[hot,dot,dog,lot,log,cog]` gives `5`.

```text
hit - hot - dot - dog
             |     |  \
            lot - log - cog
```

**Brute force.** For each word, compare with every other word to find neighbours: $O(N^2 L)$.

**Optimised.** Group words by **patterns** with one letter blanked: `hot` belongs to `*ot`, `h*t` and `ho*`. Words sharing a pattern are neighbours.

```python
from collections import defaultdict, deque

def ladder_length(begin, end, word_list):
    if end not in word_list:             # impossible if target is not even in the dictionary
        return 0
    patterns = defaultdict(list)
    for w in set(word_list) | {begin}:   # deduplicate word_list; begin may not be in word_list
        for i in range(len(w)):
            # Map each wildcard pattern (e.g., "*ot") to all matching words
            patterns[w[:i] + "*" + w[i+1:]].append(w)
    queue, seen = deque([(begin, 1)]), {begin}
    while queue:
        word, length = queue.popleft()
        if word == end:
            return length
        for i in range(len(word)):
            pat = word[:i] + "*" + word[i+1:]
            for nxt in patterns[pat]:
                if nxt not in seen:
                    seen.add(nxt)
                    queue.append((nxt, length + 1))
            # Pruning: all words matching `pat` are now in `seen`,
            # so clearing the bucket drops search time from O(N^2 L) to O(N L^2).
            patterns[pat] = []
    return 0

words = ["hot", "dot", "dog", "lot", "log", "cog"]
print(ladder_length("hit", "cog", words))  # 5
print(ladder_length("hit", "cog", words[:-1]))  # 0
```

**Trace:** level 1 `hit`; 2 `hot`; 3 `dot, lot`; 4 `dog, log`; 5 `cog`.

**Complexity.** $O(N L^2)$ to build, and $O(N^2 L)$ in the worst case for the search if many words share patterns (clearing a pattern list after its first use brings the search to $O(N L^2)$). Space $O(N L^2)$.

**Variations.** Bidirectional BFS; return all shortest chains (LeetCode 126).

### 7.5 Clone Graph (LeetCode 133)

**Statement.** Given a node of a connected undirected graph, return a **deep copy**: new node objects with the same structure.

**Example.** The square `1-2-3-4-1` is copied into four new nodes with the same links.

```text
original          copy
 1 --- 2          1' --- 2'
 |     |          |      |
 4 --- 3          4' --- 3'
```

**Intuition.** Keep a map `old -> new`. It does two jobs: it is the `seen` set, and it lets us connect new nodes to each other. Without it, cycles would cause endless copying.

```python
class Node:
    def __init__(self, val=0, neighbors=None):
        self.val = val
        self.neighbors = neighbors if neighbors is not None else []

def clone_graph(node):
    if node is None:
        return None
    copies = {node: Node(node.val)}
    stack = [node]
    while stack:
        old = stack.pop()
        for nei in old.neighbors:
            if nei not in copies:
                copies[nei] = Node(nei.val)
                stack.append(nei)
            copies[old].neighbors.append(copies[nei])
    return copies[node]

a, b, c, d = Node(1), Node(2), Node(3), Node(4)
a.neighbors, b.neighbors = [b, d], [a, c]
c.neighbors, d.neighbors = [b, d], [a, c]
x = clone_graph(a)
print(x.val, [v.val for v in x.neighbors])  # 1 [2, 4]
print(x is a, x.neighbors[0] is b)  # False False
```

**Trace:** copy 1; expand 1 (create 2, 4); expand 4 (create 3); expand 3 and 2 (only add links).

**Complexity.** $O(V+E)$ time, $O(V)$ extra space besides the copy. **Variations:** copy a linked list with random pointers (LeetCode 138).

---

## 8. Cycle Detection

### 8.1 Undirected graphs

**Intuition.** During DFS, if you meet a visited node that is **not the one you just came from**, you have found a second route to it: a cycle.

```text
has a cycle          no cycle
  0 --- 1              0 --- 1
  |     |              |     |
  4 --- 2              4     2
```

Remember the `(node, parent)` pair, and start a DFS in every component.

**Why `nei != parent` is needed:** Because undirected edges are stored in both `graph[u]` and `graph[v]`, stepping from `u` to `v` immediately exposes `u` in `graph[v]`. Stepping back to your direct parent is just the edge you walked in on, not a cycle; meeting any *other* already-`seen` neighbor means two distinct paths reached it, forming a cycle.

```python
def has_cycle_undirected(n, edges):
    graph = [[] for _ in range(n)]
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)
    seen = set()
    for start in range(n):                   # loop handles disconnected components
        if start in seen:
            continue
        seen.add(start)
        stack = [(start, -1)]                # (current_node, parent_we_came_from)
        while stack:
            node, parent = stack.pop()
            for nei in graph[node]:
                if nei not in seen:
                    seen.add(nei)
                    stack.append((nei, node))
                elif nei != parent:          # seen before AND not our parent -> cycle!
                    return True
    return False

print(has_cycle_undirected(6, [[0,1],[0,3],[0,4],[1,2],[1,5],[2,4],[3,4]]))  # True
print(has_cycle_undirected(5, [[0,1],[0,3],[0,4],[1,2]]))  # False
```

This assumes a simple graph (no self-loops or repeated edges between the same pair).

**Trace** (second example): pop 0, push 1, 3, 4; pop 4 and 3 (only parent seen); pop 1, push 2; pop 2 (only parent). No cycle.

**Complexity.** $O(V+E)$.

### 8.2 Directed graphs

The parent trick fails here. Consider:

```text
0 ------> 1        1 is reached twice (0->1 and 0->2->1),
 \        ^        but there is NO cycle.
  \       |
   +----> 2
```

A directed cycle exists only if DFS meets a node that is **still on the current recursion path** (a **back edge** to an active ancestor). In the diamond DAG above, `1` turns black (`2`) when `0 -> 1` finishes, so when `0 -> 2 -> 1` later meets `1`, seeing state `2` tells us `1` is already safe (a **cross/forward edge**, not a cycle). Use three states:

| State | Meaning |
|---|---|
| `0` (white) | not visited yet |
| `1` (grey) | currently on the active DFS recursion stack (ancestor of current path) |
| `2` (black) | fully explored and popped off stack (known cycle-free) |

```python
def has_cycle_directed(n, edges):
    graph = [[] for _ in range(n)]
    for u, v in edges:
        graph[u].append(v)
    state = [0] * n                          # 0 = unvisited, 1 = visiting, 2 = done

    def visit(u):
        state[u] = 1                         # enter u: push onto active path
        for v in graph[u]:
            if state[v] == 1:                # back edge to an active ancestor -> cycle!
                return True
            if state[v] == 0 and visit(v):   # skip state 2 (already proven cycle-free)
                return True
        state[u] = 2                         # leave u: all outgoing paths finished cleanly
        return False

    return any(state[u] == 0 and visit(u) for u in range(n))

print(has_cycle_directed(3, [[0,1],[0,2],[2,1]]))  # False
print(has_cycle_directed(3, [[0,1],[1,2],[2,0]]))  # True
```

**Trace** (second example): 0 grey, 1 grey, 2 grey, edge 2 to 0 hits grey: cycle.

**Complexity.** $O(V+E)$. This recursive version can exceed Python's recursion limit on very long chains; Kahn's algorithm below avoids that.

---

## 9. Topological Sorting

A **topological order** lists the nodes of a **directed acyclic graph** so that for every edge $u \to v$, `u` comes before `v`.

```text
      +------> 1 <------+
      |                 |
0 ----+------> 4 -------+
      |        |
      |        v
      +------> 3 ------> 2

edges: 0->1  0->3  0->4  4->3  4->1  3->2
valid orders include: 0 4 3 1 2  and  0 4 1 3 2
```

A cycle makes it impossible: in $1 \to 2 \to 3 \to 1$ each node must come before itself.

### 9.1 Kahn's algorithm (BFS)

**Intuition.** A course with no unmet prerequisite (in-degree 0) can be taken now. Taking it lowers the in-degree of the courses that depend on it. Nodes inside (or downstream of) a cycle depend on each other so their `indegree` can never drop to `0`—meaning `len(order) < n` guarantees a cycle exists.

```python
from collections import deque

def topo_kahn(n, edges):                     # edge [u, v] means u must come before v
    graph = [[] for _ in range(n)]
    indegree = [0] * n                       # number of unresolved prerequisites per node
    for u, v in edges:
        graph[u].append(v)
        indegree[v] += 1
    # Start with all nodes having zero unmet prerequisites
    queue = deque(i for i in range(n) if indegree[i] == 0)
    order = []
    while queue:
        u = queue.popleft()
        order.append(u)
        for v in graph[u]:
            indegree[v] -= 1                 # u is completed, so v loses one dependency
            if indegree[v] == 0:             # all prerequisites for v are now satisfied
                queue.append(v)
    return order if len(order) == n else []  # leftover nodes with indegree > 0 imply a cycle

edges = [[0,1],[0,3],[0,4],[4,3],[4,1],[3,2]]
print(topo_kahn(5, edges))  # [0, 4, 3, 1, 2]
print(topo_kahn(4, [[0,1],[1,2],[2,3],[3,1]]))  # []
```

**Dry run**

```text
indegree [0, 2, 1, 2, 1]   queue [0]
pop 0 -> indegree [0,1,1,1,0]   queue [4]
pop 4 -> indegree [0,0,1,0,0]   queue [3,1]
pop 3 -> indegree [0,0,0,0,0]   queue [1,2]
pop 1, pop 2
```

### 9.2 DFS method

A node is finished only after everything it points to is finished. So for every directed edge `u -> v`, `v` is appended to `finished` *before* `u` is appended. Reversing `finished` (`finished[::-1]`) flips this order so `u` appears *before* `v`.

```python
def topo_dfs(n, edges):
    graph = [[] for _ in range(n)]
    for u, v in edges:
        graph[u].append(v)
    state, finished = [0] * n, []            # 0=unvisited, 1=visiting, 2=done

    def visit(u):
        if state[u] == 1:
            return False                     # back edge -> cycle, no valid topo order
        if state[u] == 2:
            return True                      # already explored and recorded
        state[u] = 1
        if not all(visit(v) for v in graph[u]):
            return False
        state[u] = 2
        finished.append(u)                   # post-order: all reachable dependents finish first
        return True

    if not all(visit(u) for u in range(n)):
        return []
    return finished[::-1]                    # reverse post-order = topological order

print(topo_dfs(5, [[0,1],[0,3],[0,4],[4,3],[4,1],[3,2]]))  # [0, 4, 3, 2, 1]
```

Both methods are $O(V+E)$ time and space. Several valid orders usually exist.

### 9.3 Course Schedule (LeetCode 207)

**Statement.** There are `n` courses. `[a, b]` means you must take `b` **before** `a`. Can you finish them all?

**Example.** `2, [[1,0]]` gives `True`. `2, [[1,0],[0,1]]` gives `False`.

```text
0 ---> 1    fine            0 <---> 1    circular dependency
```

**Brute force.** From each course, search whether it can reach itself: $O(V(V+E))$.

**Optimised.** This is directed cycle detection. Kahn's algorithm can finish all nodes only if there is no cycle. Note the edge direction: `b -> a`.

```python
from collections import deque

def can_finish(num_courses, prerequisites):
    graph = [[] for _ in range(num_courses)]
    indegree = [0] * num_courses
    for a, b in prerequisites:
        graph[b].append(a)
        indegree[a] += 1
    queue = deque(i for i in range(num_courses) if indegree[i] == 0)
    taken = 0
    while queue:
        u = queue.popleft()
        taken += 1
        for v in graph[u]:
            indegree[v] -= 1
            if indegree[v] == 0:
                queue.append(v)
    return taken == num_courses

print(can_finish(2, [[1, 0]]))  # True
print(can_finish(2, [[1, 0], [0, 1]]))  # False
```

**Trace** (second example): both in-degrees are 1, the queue starts empty, 0 courses taken.

**Complexity.** $O(V+E)$. **Variations:** minimum number of semesters (count BFS levels).

### 9.4 Course Schedule II (LeetCode 210)

**Statement.** Same input; return one valid course order, or `[]`.

**Example.** `4, [[1,0],[2,0],[3,1],[3,2]]` gives `[0,1,2,3]` (or `[0,2,1,3]`).

```text
      -> 1 -
     /      \
    0        -> 3
     \      /
      -> 2 -
```

**Approach.** Kahn's algorithm, keeping the order.

```python
def find_order(num_courses, prerequisites):
    graph = [[] for _ in range(num_courses)]
    indegree = [0] * num_courses
    for a, b in prerequisites:
        graph[b].append(a)
        indegree[a] += 1
    order = [i for i in range(num_courses) if indegree[i] == 0]
    for u in order:                  # the list doubles as the queue
        for v in graph[u]:
            indegree[v] -= 1
            if indegree[v] == 0:
                order.append(v)
    return order if len(order) == num_courses else []

print(find_order(4, [[1,0],[2,0],[3,1],[3,2]]))  # [0, 1, 2, 3]
print(find_order(2, [[1,0],[0,1]]))  # []
print(find_order(1, []))  # [0]
```

**Trace:** start `[0]`; processing 0 appends 1 and 2; processing 2 (the last prerequisite of 3) appends 3.

**Complexity.** $O(V+E)$. **Variations:** build order, task scheduling, alien dictionary (LeetCode 269).

---

## 10. Weighted Shortest Paths

BFS counts edges. With different edge weights, the path with fewer edges may be longer.

```text
      10
  0 -------- 3          direct: 10
   \        /
  2 \      / 3          via 1: 2 + 3 = 5   (better)
     \    /
       1
```

| Problem | Algorithm |
|---|---|
| Single source, weights $\ge 0$ | Dijkstra |
| Single source, negative weights | Bellman-Ford |
| All pairs | Floyd-Warshall |

The basic step in all of them is **relaxation**:

$$\text{if } dist[u] + w < dist[v] \text{ then } dist[v] = dist[u] + w$$

### 10.1 Dijkstra's algorithm

**Intuition.** Among all unfinished nodes, take the one with the smallest known distance. With no negative weights, no later route can improve it. Then relax its edges. A **min-heap** (`heapq`) finds the smallest quickly.

```text
        4
   0 ------- 1
    \        |
   4 \       | 2
      \      |
       +---- 2 --------- 3
             | \    3    |
           1 |  \ 6      | 2
             |   \       |
             4 --- 5 ----+
                3
(the 3 just below the line from 2 to 3 is that edge's weight)

edges (u, v, w): (0,1,4) (0,2,4) (1,2,2) (2,3,3) (2,4,1) (2,5,6) (3,5,2) (4,5,3)
```

```python
import heapq

def dijkstra(n, edges, source):          # undirected, weights >= 0
    graph = [[] for _ in range(n)]
    for u, v, w in edges:
        graph[u].append((v, w))
        graph[v].append((u, w))
    dist = [float("inf")] * n
    dist[source] = 0
    heap = [(0, source)]                 # (distance, node): distance MUST be first for min-heap
    while heap:
        d, u = heapq.heappop(heap)
        if d > dist[u]:                  # lazy deletion: skip stale (older, worse) heap entries
            continue
        for v, w in graph[u]:
            if d + w < dist[v]:          # relaxation: found a strictly shorter path to v
                dist[v] = d + w
                heapq.heappush(heap, (dist[v], v))
    return dist

edges = [(0,1,4),(0,2,4),(1,2,2),(2,3,3),(2,4,1),(2,5,6),(3,5,2),(4,5,3)]
print(dijkstra(6, edges, 0))  # [0, 4, 4, 7, 5, 8]
```

**Dry run** (`inf` written as `-`)

```text
pop (d, node)    dist [0..5]
start            [0, -, -, -, -, -]
(0, 0)           [0, 4, 4, -, -, -]
(4, 1)           [0, 4, 4, -, -, -]     4+2=6 does not beat 4
(4, 2)           [0, 4, 4, 7, 5, 10]
(5, 4)           [0, 4, 4, 7, 5, 8]
(7, 3)           [0, 4, 4, 7, 5, 8]     7+2=9 does not beat 8
(8, 5)           no change
(10, 5)          outdated, skipped
```

**Why lazy deletion (`if d > dist[u]: continue`) works:** Python's `heapq` does not support updating an existing element's priority in $O(\log V)$ ("decrease-key"). Instead, whenever `dist[v]` improves, we simply push a new `(dist[v], v)` tuple and leave the old one in the heap. When the stale larger entry eventually pops, `d > dist[u]` catches and skips it in $O(1)$, so no separate `visited` set is needed.

**Complexity.** Each edge relaxation pushes at most once, so the heap holds $O(E)$ items and each push/pop costs $O(\log E) = O(\log V)$ (since $E \le V^2$). Total time is $O((V+E)\log V)$ ($O(E \log V)$ on connected graphs) and space is $O(V+E)$. An array-scan version without a heap takes $O(V^2)$ time, which beats a heap on very dense graphs ($E \approx V^2$).

**Why negative edges break it.** Dijkstra assumes that once `(d, u)` is the smallest distance left in the heap, no future path can reach `u` with a smaller total weight (true only when every extra edge adds $\ge 0$). Counterexample: `0 -> 1` (weight `4`), `0 -> 2` (weight `5`), `2 -> 1` (weight `-3`). Dijkstra pops `(4, 1)` *before* `(5, 2)` and locks `dist[1] = 4`, missing the shorter path `0 -> 2 -> 1` of weight `5 + (-3) = 2`. If there is a **negative cycle** (total cycle weight $< 0$), no shortest path exists at all, because looping around the cycle lowers the cost indefinitely.

**Variations.** Stop early when the target is popped; keep a `parent` array to rebuild the path; grid with cell costs (LeetCode 1631, 778).

### 10.2 Dijkstra: Shortest Reach 2 (HackerRank)

**Statement.** Undirected weighted graph with nodes `1..n` and start `s`. Return the distances to all **other** nodes in node order, with `-1` for unreachable ones. There may be several edges between the same pair.

**Example.** `n=4, edges=[[1,2,24],[1,4,20],[3,1,3],[4,3,12]], s=1` gives `[24, 3, 15]`.

```text
2 --24-- 1 --3-- 3
         |       |
         20      12
         |       |
         4 ------+
```

**Intuition.** Plain Dijkstra. Parallel edges need no special care, because relaxation keeps the best one.

```python
import heapq

def shortest_reach(n, edges, s):
    graph = [[] for _ in range(n + 1)]       # index 0 unused: nodes are 1..n
    for u, v, w in edges:
        graph[u].append((v, w))
        graph[v].append((u, w))
    dist = [float("inf")] * (n + 1)
    dist[s] = 0
    heap = [(0, s)]
    while heap:
        d, u = heapq.heappop(heap)
        if d > dist[u]:
            continue
        for v, w in graph[u]:
            if d + w < dist[v]:
                dist[v] = d + w
                heapq.heappush(heap, (dist[v], v))
    return [-1 if dist[i] == float("inf") else dist[i]
            for i in range(1, n + 1) if i != s]

print(shortest_reach(4, [[1,2,24],[1,4,20],[3,1,3],[4,3,12]], 1))  # [24, 3, 15]
print(shortest_reach(3, [[1,2,5]], 2))  # [5, -1]
```

**Trace:** pop 1 sets 2=24, 4=20, 3=3; pop 3 improves 4 to 15; pop 4 and 2 change nothing.

**Complexity.** $O((V+E)\log E)$ with parallel edges, $O(V+E)$ space.

### 10.3 Network Delay Time (LeetCode 743)

**Statement.** Directed edges `[u, v, w]`: a signal takes `w` time from `u` to `v`. Starting at node `k` (nodes are `1..n`), how long until **all** nodes receive it? Return `-1` if some never do.

**Example.** `times=[[2,1,1],[2,3,1],[3,4,1]], n=4, k=2` gives `2`.

```text
1 <--1-- 2 --1--> 3 --1--> 4
```

**Intuition.** The signal travels all paths at once, so each node receives it at its **shortest distance** from `k`. The answer is the **largest** of those distances.

```python
import heapq

def network_delay_time(times, n, k):
    graph = [[] for _ in range(n + 1)]
    for u, v, w in times:
        graph[u].append((v, w))            # directed: one way only
    dist = {}                              # final distances
    heap = [(0, k)]
    while heap:
        d, u = heapq.heappop(heap)
        if u in dist:
            continue
        dist[u] = d
        for v, w in graph[u]:
            if v not in dist:
                heapq.heappush(heap, (d + w, v))
    return max(dist.values()) if len(dist) == n else -1

print(network_delay_time([[2,1,1],[2,3,1],[3,4,1]], 4, 2))  # 2
print(network_delay_time([[1,2,1]], 2, 2))  # -1
```

**Trace:** pop (0,2); pop (1,1); pop (1,3); pop (2,4). Maximum is 2.

**Complexity.** $O((V+E)\log V)$. **Variations:** cheapest flights with a stop limit (practice P5).

### 10.4 Bellman-Ford

**Intuition.** A shortest path uses at most $V-1$ edges. Relax **every** edge $V-1$ times. If anything still improves after that, there is a negative cycle.

```text
0 --4--> 1
 \       ^
  5      | -3           0 to 1: direct 4, via 2: 5 - 3 = 2
   \--->  2
```

**Why $V - 1$ passes work:** Any shortest simple path (no repeated vertices) in a $V$-node graph uses at most $V - 1$ edges. By induction, pass $i$ guarantees all shortest paths using at most $i$ edges are found. So after $V - 1$ passes, every reachable node without a negative cycle has its true shortest distance. Checking all edges one extra ($V$-th) time detects a reachable negative cycle if any distance can still drop.

```python
def bellman_ford(n, edges, source):       # directed edges
    INF = float("inf")
    dist = [INF] * n
    dist[source] = 0
    for _ in range(n - 1):                # shortest simple path has at most n - 1 edges
        changed = False
        for u, v, w in edges:
            # Guard dist[u] != INF so unreachable nodes cannot relax edges
            if dist[u] != INF and dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
                changed = True
        if not changed:                   # early exit once distances stop changing
            break
    for u, v, w in edges:                 # n-th pass: improvement implies a negative cycle
        if dist[u] != INF and dist[u] + w < dist[v]:
            return None                   # reachable negative cycle
    return dist

print(bellman_ford(3, [(0,1,4),(0,2,5),(2,1,-3)], 0))  # [0, 2, 5]
print(bellman_ford(3, [(0,1,1),(1,2,-1),(2,1,-1)], 0))  # None
```

**Trace** (first example): pass 1 relaxes `0->1` (`dist[1]=4`), `0->2` (`dist[2]=5`), and `2->1` (`dist[1]=2`). Pass 2 changes nothing and breaks early.

**Complexity.** $O(VE)$ time ($V - 1$ passes over $E$ edges), $O(V)$ space.

### 10.5 Floyd-Warshall

**Intuition (dynamic programming).** Allow intermediate nodes one at a time. For each `k`, ask: is going from `i` to `j` through `k` shorter?

$$d[i][j] = \min(d[i][j],\ d[i][k] + d[k][j])$$

**Why `k` MUST be the outer loop:** After step `k`, `d[i][j]` stores the shortest path from `i` to `j` whose *intermediate* vertices belong only to `{0, ..., k}`. Each outer iteration expands the allowed intermediate pool by one vertex `k` using already-solved subproblems `d[i][k]` and `d[k][j]`. Putting `k` inside `(i, j)` would try to combine half-updated subpaths and miss multi-hop detours.

```python
def floyd_warshall(n, edges):             # directed edges
    INF = float("inf")
    d = [[0 if i == j else INF for j in range(n)] for i in range(n)]
    for u, v, w in edges:
        d[u][v] = min(d[u][v], w)         # keep lightest weight if parallel edges exist
    for k in range(n):                    # k MUST be the outer loop (intermediate vertex)
        for i in range(n):
            if d[i][k] == INF:            # minor speedup: skip if i cannot reach k
                continue
            for j in range(n):
                if d[k][j] != INF and d[i][k] + d[k][j] < d[i][j]:
                    d[i][j] = d[i][k] + d[k][j]
    return d

for row in floyd_warshall(3, [(0,1,4),(0,2,5),(2,1,-3),(1,0,6)]):
    print(row)
```

Output:

```text
[0, 2, 5]
[6, 0, 11]
[3, -3, 0]
```

**Trace:** with `k=0`, `d[1][2]` becomes 6+5=11. With `k=1`, `d[2][0]` becomes -3+6=3. With `k=2`, `d[0][1]` becomes 5-3=2.

**Complexity.** $O(V^3)$ time, $O(V^2)$ space. A negative value on the diagonal means a negative cycle.

---

## 11. Minimum Spanning Trees

A **spanning tree** of a connected undirected graph uses all $V$ nodes and exactly $V-1$ edges, with no cycle. A **minimum spanning tree (MST)** is the spanning tree with the smallest total weight.

```text
graph              a spanning tree      the MST
     A                  A                   A
    / \                  \                 /
  1/   \4                 \4             1/
  /     \                  \             /
 B ----- C           B ----- C          B ----- C
     2                   2                  2
                      total 6            total 3
```

**Use:** connect all cities or computers with the least cable.

An MST is **not** a shortest-path tree. MST minimises the total of all chosen edges; Dijkstra minimises each distance from one source. (MST also does not solve the travelling salesman problem, although it is used in approximations of it.)

**Why greedy works (Cut Property):** Split vertices into any two non-empty groups $S$ and $V \setminus S$. Among all edges crossing between $S$ and $V \setminus S$, the **lightest crossing edge** is always safe to put in an MST. (Proof idea: if an MST skipped it and connected the two sides using a heavier edge $e'$, swapping the lighter edge in and removing $e'$ gives a valid spanning tree with $\le$ total weight.) Both Prim and Kruskal repeatedly pick the lightest edge crossing some cut.

### 11.1 Prim's algorithm

**Intuition.** Grow one tree. Repeatedly add the **cheapest edge** that joins a node inside the tree to a node outside it.

```text
matrix (-1 means no edge)          edges
      0   1   2   3   4            0-1: 9    1-3: 19   2-3: 51
0 [  -1   9  75  -1  -1 ]          0-2: 75   1-4: 42   2-4: 66
1 [   9  -1  95  19  42 ]          1-2: 95             3-4: 31
2 [  75  95  -1  51  66 ]
3 [  -1  19  51  -1  31 ]
4 [  -1  42  66  31  -1 ]
```

**Dry run** from node 0

```text
in tree          candidate edges (weight)           picked
{0}              9, 75                              0-1  9
{0,1}            75, 95, 19, 42                     1-3  19
{0,1,3}          75, 95, 42, 51, 31                 3-4  31
{0,1,3,4}        75, 95, 51, 66                     3-2  51
total = 9 + 19 + 31 + 51 = 110
```

**Version A: plain loops** ($O(V^3)$), closest to the idea.

```python
def prim_simple(m):
    n = len(m)
    visited = [False] * n
    visited[0] = True
    total = 0
    for _ in range(n - 1):                 # an MST has n-1 edges
        best, best_node = float("inf"), -1
        for i in range(n):
            for j in range(n):
                if visited[i] and not visited[j] and m[i][j] != -1 and m[i][j] < best:
                    best, best_node = m[i][j], j
        if best_node == -1:
            return -1                      # graph is not connected
        visited[best_node] = True
        total += best
    return total

m = [[-1,9,75,-1,-1], [9,-1,95,19,42], [75,95,-1,51,66],
     [-1,19,51,-1,31], [-1,42,66,31,-1]]
print(prim_simple(m))  # 110
```

**Version B: min-heap** ($O((V+E)\log V)$ / $O(E \log E)$), best for sparse graphs.

```python
import heapq

def prim_heap(n, edges):
    graph = [[] for _ in range(n)]
    for u, v, w in edges:
        graph[u].append((w, v))
        graph[v].append((w, u))
    visited, total = set(), 0
    heap = [(0, 0)]                        # (single edge weight, node) to attach to tree
    while heap and len(visited) < n:
        w, u = heapq.heappop(heap)         # lightest edge connecting u to the current tree
        if u in visited:                   # stale entry: u is already in the tree
            continue
        visited.add(u)
        total += w
        for nxt_w, v in graph[u]:
            if v not in visited:
                heapq.heappush(heap, (nxt_w, v))
    return total if len(visited) == n else -1

edges = [(0,1,9),(0,2,75),(1,2,95),(1,3,19),(1,4,42),(2,3,51),(2,4,66),(3,4,31)]
print(prim_heap(5, edges))  # 110
```

**Prim vs Dijkstra:** Both use a min-heap, but Prim pushes `(w, v)` (the single edge weight connecting `v` to *any* visited node in the tree), whereas Dijkstra pushes `(d + w, v)` (the total distance all the way back to the `source`).

### 11.2 Kruskal's algorithm

**Intuition.** Sort all edges by weight. Take each edge unless its two ends are **already connected** (it would make a cycle). Stop after $V-1$ edges.

Using the graph from section 10.1:

```text
edge  weight   action
2-4     1      take
1-2     2      take
3-5     2      take
2-3     3      take
4-5     3      skip (4 - 2 - 3 - 5 already connects them)
0-1     4      take     -> 5 edges, done.  total = 12
```

**Version A: check connectivity with DFS** ($O(E \log E + EV)$).

```python
def kruskal_dfs(n, edges):
    tree = [[] for _ in range(n)]          # edges chosen so far

    def connected(a, b):
        seen, stack = {a}, [a]
        while stack:
            u = stack.pop()
            if u == b:
                return True
            for v in tree[u]:
                if v not in seen:
                    seen.add(v)
                    stack.append(v)
        return False

    total = used = 0
    for u, v, w in sorted(edges, key=lambda e: e[2]):
        if not connected(u, v):
            tree[u].append(v)
            tree[v].append(u)
            total += w
            used += 1
    return total if used == n - 1 else -1

edges = [(0,1,4),(0,2,4),(1,2,2),(2,3,3),(2,4,1),(2,5,6),(3,5,2),(4,5,3)]
print(kruskal_dfs(6, edges))  # 12
```

**Version B: Disjoint Set Union (Union-Find)**, the standard way.

Each component is a small tree with a representative (root). `find` climbs to the root; `union` attaches one root under another. Two optimizations keep trees almost flat:
- **Path compression (path halving):** `self.parent[x] = self.parent[self.parent[x]]` makes every node jump halfway to its root during `find`, flattening long chains.
- **Union by size:** always attach the smaller tree's root under the larger tree's root, bounding height to $O(\log V)$ even before compression.

Together, both operations run in **$O(\alpha(V))$ amortized time** (inverse Ackermann function, $\le 4$ for every practical $V$, practically $O(1)$).

```text
union(2,4)    union(1,2)     parent pointers
   2              2
   |             / \
   4            4   1        find(1) == find(4) == 2  -> connected
```

```python
class DSU:
    def __init__(self, n):
        self.parent = list(range(n))       # initially every node is its own root
        self.size = [1] * n                # size of component rooted at i

    def find(self, x):
        while self.parent[x] != x:
            self.parent[x] = self.parent[self.parent[x]]   # path halving compression
            x = self.parent[x]
        return x

    def union(self, a, b):
        ra, rb = self.find(a), self.find(b)
        if ra == rb:
            return False                   # already in the same component -> would form cycle
        if self.size[ra] < self.size[rb]:  # union by size: keep larger root as parent
            ra, rb = rb, ra
        self.parent[rb] = ra
        self.size[ra] += self.size[rb]
        return True

def kruskal(n, edges):
    dsu = DSU(n)
    total = used = 0
    for u, v, w in sorted(edges, key=lambda e: e[2]):
        if dsu.union(u, v):                # true iff u and v were in separate components
            total += w
            used += 1
    return total if used == n - 1 else -1

edges = [(0,1,4),(0,2,4),(1,2,2),(2,3,3),(2,4,1),(2,5,6),(3,5,2),(4,5,3)]
print(kruskal(6, edges))  # 12
```

**Complexity.** Sorting $E$ edges dominates at $O(E \log E)$ ($= O(E \log V)$ since $E \le V^2$). Processing all $E$ edges in DSU takes $O(E \cdot \alpha(V))$. Space is $O(V + E)$ (or $O(V)$ for DSU alone).

### 11.3 Min Cost to Connect All Points (LeetCode 1584)

**Statement.** Connect all points. The cost of joining two points is the Manhattan distance $|x_1-x_2| + |y_1-y_2|$. Return the minimum total.

**Example.** `[[0,0],[2,2],[3,10],[5,2],[7,0]]` gives `20`.

```text
(0,0) --4-- (2,2) --3-- (5,2) --4-- (7,0)
              |
              9
              |
            (3,10)                         4 + 3 + 4 + 9 = 20
```

**Brute force.** Try every set of $n-1$ edges: exponential.

**Optimised.** It is an MST on a **complete** graph, with about $n^2/2$ edges. For dense graphs use array-based Prim, $O(n^2)$: keep `cost[i]`, the cheapest way to attach point `i` to the tree.

```python
def min_cost_connect_points(points):
    n = len(points)
    cost = [float("inf")] * n
    cost[0] = 0
    used = [False] * n
    total = 0
    for _ in range(n):
        u = min((i for i in range(n) if not used[i]), key=cost.__getitem__)
        used[u] = True
        total += cost[u]
        for v in range(n):
            if not used[v]:
                d = abs(points[u][0]-points[v][0]) + abs(points[u][1]-points[v][1])
                cost[v] = min(cost[v], d)
    return total

print(min_cost_connect_points([[0,0],[2,2],[3,10],[5,2],[7,0]]))  # 20
print(min_cost_connect_points([[3,12],[-2,5],[-4,1]]))  # 18
```

**Trace** (first example): add (0,0); then (2,2) for 4; (5,2) for 3; (7,0) for 4; (3,10) for 9.

**Complexity.** $O(n^2)$ time, $O(n)$ space. **Variations:** Kruskal on all pairs, $O(n^2 \log n)$.

### 11.4 Evaluate Division (LeetCode 399): weights that multiply

**Statement.** Given equations `a / b = value`, answer queries `c / d`. Return `-1.0` if it cannot be determined.

**Example.** With `a/b = 2` and `b/c = 3`: `a/c = 6`, `b/a = 0.5`, `a/e = -1`.

```text
      x2           x3
  a -------> b -------> c        reverse edges carry 1/value
  a <------- b <------- c
     x0.5         x1/3
```

**Intuition.** `a / c = (a / b) * (b / c)`. Each variable is a node; the answer is the **product of weights along any path**. (This is not an MST or shortest-path problem; it is a weighted traversal.)

```python
from collections import defaultdict

def calc_equation(equations, values, queries):
    graph = defaultdict(dict)
    for (a, b), v in zip(equations, values):
        graph[a][b] = v
        graph[b][a] = 1 / v

    def solve(src, dst):
        if src not in graph or dst not in graph:
            return -1.0
        stack, seen = [(src, 1.0)], {src}
        while stack:
            node, product = stack.pop()
            if node == dst:
                return product
            for nei, w in graph[node].items():
                if nei not in seen:
                    seen.add(nei)
                    stack.append((nei, product * w))
        return -1.0

    return [solve(a, b) for a, b in queries]

q = [["a","c"], ["b","a"], ["a","e"], ["a","a"], ["x","x"]]
print(calc_equation([["a","b"],["b","c"]], [2.0, 3.0], q))  # [6.0, 0.5, -1.0, 1.0, -1.0]
```

**Trace** for `a/c`: start (a, 1.0), push (b, 2.0), push (c, 6.0).

**Complexity.** $O(Q(V+E))$ time, $O(V+E)$ space. **Variations:** weighted Union-Find for many queries; currency conversion.

---

## 12. Complexity Summary

| Algorithm | Use | Time | Extra space |
|---|---|---|---|
| BFS / DFS | traversal, components | $O(V+E)$ | $O(V)$ |
| BFS / DFS on a grid | islands, regions | $O(RC)$ | $O(RC)$ |
| Cycle detection | DFS | $O(V+E)$ | $O(V)$ |
| Topological sort | Kahn or DFS | $O(V+E)$ | $O(V)$ |
| Dijkstra (heap) | non-negative weights | $O((V+E)\log V)$ | $O(V+E)$ |
| Bellman-Ford | negative weights | $O(VE)$ | $O(V)$ |
| Floyd-Warshall | all pairs | $O(V^3)$ | $O(V^2)$ |
| Prim (array) | MST, dense | $O(V^2)$ | $O(V)$ |
| Prim (heap) | MST, sparse | $O(E \log E)$ | $O(E)$ |
| Kruskal + DSU | MST | $O(E \log E)$ | $O(V+E)$ |

Extra space excludes the stored graph. The graph itself is $O(V+E)$ as a list and $O(V^2)$ as a matrix.

---

## 13. Cheat Sheet and Templates

```text
Is A reachable from B?  how many groups?  ........ DFS / BFS / DSU
Fewest steps (equal cost) ........................ BFS
Spreading from many starts ....................... multi-source BFS
"Can reach the border" ........................... start FROM the border
Prerequisites / dependency order ................. topological sort
Cheapest path, weights >= 0 ...................... Dijkstra
Negative weights ................................. Bellman-Ford
Every pair, small V .............................. Floyd-Warshall
Connect everything as cheaply as possible ........ MST (Prim / Kruskal)
Edges arrive one by one, "same group?" ........... DSU
```

```python
from collections import deque
import heapq

def build(n, edges, directed=False):
    graph = [[] for _ in range(n)]
    for u, v in edges:
        graph[u].append(v)
        if not directed:
            graph[v].append(u)
    return graph

def bfs_template(graph, s):
    dist, q = {s: 0}, deque([s])
    while q:
        u = q.popleft()
        for v in graph[u]:
            if v not in dist:
                dist[v] = dist[u] + 1
                q.append(v)
    return dist

def dfs_template(graph, u, seen):
    seen.add(u)
    for v in graph[u]:
        if v not in seen:
            dfs_template(graph, v, seen)
    return seen

def dijkstra_template(graph, s):      # graph[u] = [(v, w), ...]
    dist, heap = {s: 0}, [(0, s)]
    while heap:
        d, u = heapq.heappop(heap)
        if d > dist[u]:
            continue
        for v, w in graph[u]:
            if d + w < dist.get(v, float("inf")):
                dist[v] = d + w
                heapq.heappush(heap, (d + w, v))
    return dist

g = build(4, [(0, 1), (1, 2), (2, 3)])
print(bfs_template(g, 0))  # {0: 0, 1: 1, 2: 2, 3: 3}
print(sorted(dfs_template(g, 0, set())))  # [0, 1, 2, 3]
print(dijkstra_template([[(1, 5), (2, 1)], [], [(1, 2)]], 0))  # {0: 0, 1: 3, 2: 1}
```

**Common mistakes**

- Forgetting the `seen` set.
- Marking a BFS node when popped instead of when queued.
- Adding only one direction for an undirected edge.
- Traversing from one node when the graph may be disconnected.
- Mixing up 0-based and 1-based node labels.
- Reversing the edge direction for prerequisites.
- Using Dijkstra with negative weights.

---

## 14. Practice Problems

### Concept questions

1. How many edges does a tree with 10 nodes have?
2. Which structure does BFS use, and which does DFS use?
3. Why do graphs need a `seen` set but trees traversed from the root do not?
4. When is a matrix better than an adjacency list?
5. Why does BFS give shortest paths only for unweighted (equal-weight) graphs?
6. Can a graph with a cycle be topologically sorted?
7. Why is the parent check not enough for directed cycle detection?
8. How does Prim differ from Dijkstra?
9. Why can't Dijkstra handle negative edges?
10. A graph has 6 nodes, 4 edges and no cycle. How many components?

**Answers**

1. 9.
2. Queue; stack or recursion.
3. A graph can reach a node by several routes or loop back. A tree has exactly one route from the root.
4. Dense graphs, or when you need $O(1)$ edge checks.
5. It minimises the number of edges, not their total weight.
6. No.
7. A node can be reached twice without any cycle. Only an edge to a node on the current path is a cycle.
8. Prim's priority is the single edge weight; Dijkstra's is the total distance from the source.
9. It finalises a node when popped, and a negative edge could later improve it.
10. 2. In a forest, components = nodes minus edges.

### Coding questions

**P1. Graph Valid Tree (LeetCode 261).** Do `n` nodes and these undirected edges form a tree?

A tree on `n` nodes has two equivalent defining properties: (1) **connected** with no cycles, or (2) **exact edge count $n - 1$** with no cycles. Checking `len(edges) == n - 1` first plus ensuring DSU never merges two already-connected nodes proves both connectedness and acyclicity at once (since $n - 1$ acyclic merges reduce $n$ components down to $1$).

```python
def valid_tree(n, edges):
    if len(edges) != n - 1:             # fewer -> disconnected; more -> guaranteed cycle
        return False
    parent = list(range(n))

    def find(x):
        while parent[x] != x:
            parent[x] = parent[parent[x]]   # path halving
            x = parent[x]
        return x

    for u, v in edges:
        ru, rv = find(u), find(v)
        if ru == rv:
            return False                # endpoints already connected -> cycle found
        parent[ru] = rv                 # merge two components into one
    return True

print(valid_tree(5, [[0,1],[0,2],[0,3],[1,4]]))  # True
print(valid_tree(5, [[0,1],[1,2],[2,0],[3,4]]))  # False
```

**Trace (second example):** `len(edges) == 4 == n - 1`, so edge count passes. Merging `[0,1]` connects `{0,1}`; `[1,2]` connects `{0,1,2}`; `[2,0]` finds `find(2) == find(0)`, exposing the cycle and returning `False`.
**Complexity.** $O(V \cdot \alpha(V))$ time (since $E = n - 1$), $O(V)$ space.

**P2. Is Graph Bipartite? (LeetCode 785).** Can the nodes be split into two groups so every edge crosses between them? `graph[u]` lists the neighbours of `u`.

Two-colour the graph via DFS (or BFS): give each unvisited component start colour `0`, then force every neighbour to take `1 - colour[u]`. If an already-coloured neighbour shares `colour[u]`, an **odd-length cycle** exists and the graph is not bipartite.

```python
def is_bipartite(graph):
    colour = {}                         # node -> 0 or 1; serves as visited map too
    for start in range(len(graph)):     # loop handles disconnected components
        if start in colour:
            continue
        colour[start] = 0
        stack = [start]
        while stack:
            u = stack.pop()
            for v in graph[u]:
                if v not in colour:
                    colour[v] = 1 - colour[u]   # force neighbour into opposite group
                    stack.append(v)
                elif colour[v] == colour[u]:
                    return False        # same-colour edge = odd cycle -> not bipartite
    return True

print(is_bipartite([[1,3],[0,2],[1,3],[0,2]]))  # True
print(is_bipartite([[1,2,3],[0,2],[0,1,3],[0,2]]))  # False
```

**Trace:** Square `0-1-2-3-0` colours `0:0, 1:1, 2:0, 3:1` cleanly (`True`). Adding diagonal `0-2` creates triangle `0-1-2` where `0` and `2` both get `0` (`False`).
**Complexity.** $O(V + E)$ time, $O(V)$ space.

**P3. 01 Matrix (LeetCode 542).** For each cell, find the distance to the nearest 0 (at least one exists).

Start a multi-source BFS from **all zeros simultaneously** (`dist = 0`), leaving all `1` cells unvisited (`-1`). Each wave assigns `dist + 1` on first touch, guaranteeing the distance from the closest `0`.

```python
from collections import deque

def update_matrix(mat):
    rows, cols = len(mat), len(mat[0])
    dist = [[0 if mat[r][c] == 0 else -1 for c in range(cols)] for r in range(rows)]
    q = deque((r, c) for r in range(rows) for c in range(cols) if mat[r][c] == 0)
    while q:
        r, c = q.popleft()
        for nr, nc in ((r+1, c), (r-1, c), (r, c+1), (r, c-1)):
            if 0 <= nr < rows and 0 <= nc < cols and dist[nr][nc] == -1:
                dist[nr][nc] = dist[r][c] + 1
                q.append((nr, nc))
    return dist

print(update_matrix([[0,0,0],[0,1,0],[1,1,1]]))  # [[0, 0, 0], [0, 1, 0], [1, 2, 1]]
```

**Trace:** Wave 0 queues all `0` cells (`dist=0`); wave 1 fills adjacent `1` cells (`(1,1),(2,0),(2,2)` get `dist=1`); wave 2 fills `(2,1)` with `dist=2`.
**Complexity.** $O(RC)$ time, $O(RC)$ space.

**P4. Redundant Connection (LeetCode 684).** A tree with nodes `1..n` got one extra edge. Return an edge that can be removed (the last such edge in the input).

Process edges in order using DSU: every tree edge connects two *separate* components. Because only **one** extra edge was added, the very first edge `[u, v]` whose ends already share a root closes the unique cycle (and is guaranteed to be the last edge in the cycle present in the input).

```python
def find_redundant_connection(edges):
    parent = list(range(len(edges) + 1))    # nodes are 1-indexed (1..n), and len(edges) == n

    def find(x):
        while parent[x] != x:
            parent[x] = parent[parent[x]]   # path halving
            x = parent[x]
        return x

    for u, v in edges:
        ru, rv = find(u), find(v)
        if ru == rv:
            return [u, v]                   # u and v already connected -> cycle-closing edge
        parent[ru] = rv

print(find_redundant_connection([[1,2],[1,3],[2,3]]))  # [2, 3]
print(find_redundant_connection([[1,2],[2,3],[3,4],[1,4],[1,5]]))  # [1, 4]
```

**Trace (first example):** `[1,2]` merges `{1,2}`; `[1,3]` merges `{1,2,3}`; `[2,3]` finds `find(2) == find(3)`, returning `[2, 3]`.
**Complexity.** $O(V \cdot \alpha(V))$ time (using $E = V$), $O(V)$ space.

**P5. Cheapest Flights Within K Stops (LeetCode 787).** Find the cheapest price from `src` to `dst` with at most `k` stops, or `-1`.

At most `k` intermediate stops equals at most `k + 1` flight edges. Run Bellman-Ford for `k + 1` rounds, reading strictly from a snapshot `cost` of the previous round while writing to `new`. Copying `new = cost[:]` is essential: mutating `cost` in place would let a node relax and pass its updated price to its neighbours *within the same round*, illegally taking more than 1 edge in a single round.

```python
def find_cheapest_price(n, flights, src, dst, k):
    INF = float("inf")
    cost = [INF] * n
    cost[src] = 0
    for _ in range(k + 1):                  # k stops -> at most k + 1 flights (edges)
        new = cost[:]                       # snapshot prevents cascading multiple hops in 1 round
        for u, v, price in flights:
            if cost[u] != INF:
                new[v] = min(new[v], cost[u] + price)
        cost = new
    return -1 if cost[dst] == INF else cost[dst]

flights = [[0,1,100],[1,2,100],[0,2,500]]
print(find_cheapest_price(3, flights, 0, 2, 1))  # 200
print(find_cheapest_price(3, flights, 0, 2, 0))  # 500
```

**Trace (`k=1`):** Before rounds: `[0, inf, inf]`. Round 1 (up to 1 edge): `[0, 100, 500]`. Round 2 (up to 2 edges): reading `cost[1]=100`, `0->1->2` updates `new[2] = min(500, 100 + 100) = 200`. With `k=0` only Round 1 runs, returning `500`.
**Complexity.** $O(k \cdot (V + E))$ time (copying `cost` of size $V$ and scanning $E$ flights per round), $O(V)$ space.
