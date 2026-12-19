# 02 — Trees, Heaps & Tries

Trees · Traversals · BST · Balanced trees · Heaps · Tries · Range-query trees

---

# 1. Trees — terminology first

A tree is a connected graph with **no cycles**: n nodes and exactly n−1 edges, one root,
every node having exactly one parent (except the root).

| Term | Meaning |
|---|---|
| Root | the top node, no parent |
| Leaf | a node with no children |
| Height (of tree) | longest root→leaf path, in edges |
| Depth (of node) | edges from root to that node |
| Balanced | left/right heights differ by ≤1 at every node → height O(log n) |
| Degenerate / skewed | every node has one child → it's a linked list, height O(n) |
| Complete | all levels full except possibly the last, filled left→right |
| Full | every node has 0 or 2 children |
| BST | left subtree < node < right subtree, recursively |

> **Everything good about trees depends on height being O(log n).** A BST that degenerates
> into a chain gives O(n) operations — that's the entire reason balanced trees exist.

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val, self.left, self.right = val, left, right
```

---

# 2. Traversals 🔥 (know all four cold)

### DFS — three orders, all just "when do I visit the node"
```python
def preorder(node):    # NODE, left, right   → copy/serialise a tree
    if not node: return
    visit(node); preorder(node.left); preorder(node.right)

def inorder(node):     # left, NODE, right   → BST gives SORTED order ⭐
    if not node: return
    inorder(node.left); visit(node); inorder(node.right)

def postorder(node):   # left, right, NODE   → delete a tree, compute heights bottom-up
    if not node: return
    postorder(node.left); postorder(node.right); visit(node)
```

### BFS — level order, uses a queue
```python
from collections import deque
def level_order(root):
    if not root: return []
    out, q = [], deque([root])
    while q:
        level = []
        for _ in range(len(q)):          # ← freeze the level size FIRST
            node = q.popleft()
            level.append(node.val)
            if node.left:  q.append(node.left)
            if node.right: q.append(node.right)
        out.append(level)
    return out
```
That `for _ in range(len(q))` is the trick that separates levels. Memorise the shape.

### When to use which
| Goal | Traversal |
|---|---|
| Sorted output from a BST | **inorder** |
| Copy / serialise the structure | **preorder** |
| Compute height, delete, aggregate from children up | **postorder** |
| Level-by-level, shortest path in edges, "right side view" | **BFS** |
| Path-from-root problems, "does any path sum to X" | **DFS** (preorder-ish, carry state) |

**Complexity:** all are O(n) time. Space: BFS is O(width) — up to O(n/2) at the widest level;
DFS is O(height) — O(log n) balanced, **O(n) skewed**.

---

# 3. Binary Search Tree (BST)

### How it works
Invariant: everything in the left subtree < node < everything in the right subtree.
Searching is binary search over pointers — compare, then discard half the tree.

```python
def search(node, target):
    while node:
        if target == node.val: return node
        node = node.left if target < node.val else node.right
    return None
```

### Complexity
| Operation | Balanced | Skewed (worst) |
|---|---|---|
| search / insert / delete | O(log n) | **O(n)** |
| min / max | O(log n) | O(n) |
| inorder traversal (sorted) | O(n) | O(n) |
| **range query** ("all keys in [a,b]") | O(log n + k) | O(n) |

Inserting **sorted** data into a plain BST produces the worst case — it becomes a linked list.
That's the classic "what breaks a BST?" answer.

**Deletion** is the fiddly one, three cases: leaf → just remove; one child → splice it in;
**two children → replace with the inorder successor** (leftmost node of the right subtree),
then delete that successor.

### When to use vs a hash map 🔥
| Need | Hash map | BST |
|---|---|---|
| lookup by exact key | **O(1)** ✅ | O(log n) |
| sorted iteration | ✗ (O(n log n) to sort) | **O(n)** ✅ |
| range query / "next larger key" | ✗ O(n) | **O(log n)** ✅ |
| min / max | ✗ O(n) | **O(log n)** ✅ |
| worst-case guarantee | O(n) | O(log n) *if balanced* |

**One-liner for interviews:** *"Hash map if I only need exact lookups; tree if I need order —
ranges, successors, or sorted traversal."*

### Interview questions
- *Validate a BST* — the trap is checking only parent-child; you must pass down (min, max) bounds.
- *Kth smallest in a BST* — inorder + counter, O(k).
- *Lowest common ancestor* — in a BST it's O(h) using values; in a general tree it's recursive.
- *Build a balanced BST from a sorted array* — middle element as root, recurse.

---

# 4. Balanced BSTs — AVL & Red-Black (know conceptually)

Self-balancing trees keep height at O(log n) by **rotating** after inserts/deletes.

| | AVL | Red-Black |
|---|---|---|
| Balance rule | heights differ by ≤ 1 | colour rules; longest path ≤ 2× shortest |
| Balance strictness | stricter | looser |
| Lookups | faster (shallower) | slightly slower |
| Insert/delete | more rotations | fewer rotations |
| Used by | read-heavy stores | Java `TreeMap`, C++ `map`, Linux kernel scheduler |

A **rotation** is a local pointer rearrangement that reduces height while preserving the BST
ordering — O(1) work.

**Related structures worth naming:**
- **B-tree / B+ tree** — high-branching-factor trees used by **databases and filesystems**;
  a node holds hundreds of keys so one disk/page read covers a whole level. Great SRE answer
  to *"why don't databases use binary trees for indexes?"* → **disk I/O, not comparisons, is
  the cost; wide nodes mean fewer page reads.**
- **Skip list** — probabilistic layered linked lists giving O(log n) expected; used by Redis
  sorted sets.

### 🔥 Python has no built-in balanced BST
This trips people up. Your options:
```python
import bisect
bisect.insort(sorted_list, x)     # keeps a list sorted: O(log n) search, but O(n) INSERT
bisect.bisect_left(a, x)          # first index where x could go — O(log n)

# For a real O(log n) ordered structure:
from sortedcontainers import SortedList, SortedDict   # 3rd-party, allowed on most platforms
```
In an interview: say *"Python has no built-in TreeMap; I'd use `bisect` on a sorted list if
inserts are rare, `sortedcontainers` if allowed, or a heap when I only need the extremes."*

---

# 5. 🔥 Heap / Priority Queue

### What it is
A **complete binary tree** where every parent ≤ its children (min-heap) or ≥ (max-heap).
It gives you the minimum (or maximum) in O(1) and maintains it in O(log n).
It is **partially ordered** — the root is the smallest, but the rest is *not* sorted. That
distinction is a favourite interview question.

### How it works internally 🔥
A heap is stored in a **flat array**, no pointers — because it's a complete tree, positions
are implied:
```
index:      0   1   2   3   4   5
array:     [1,  3,  5,  7,  9,  8]

            parent(i) = (i - 1) // 2
            left(i)   = 2i + 1
            right(i)  = 2i + 2
                    1
                  /   \
                 3     5
                / \   /
               7   9 8
```
- **push (sift-up):** append to the end, then swap upward while smaller than the parent → O(log n).
- **pop (sift-down):** take root (the answer), move the last element to the root, swap it
  downward with its smaller child until the heap property holds → O(log n).
- **heapify an existing array: O(n), not O(n log n)** ⚠️ — sift down from the last parent
  backwards. Most nodes are near the bottom and barely move; the sum converges to O(n).
  This is a genuinely common interview gotcha.

### Complexity
| Operation | Time |
|---|---|
| peek min/max | **O(1)** |
| push | O(log n) |
| pop | O(log n) |
| build from n items (`heapify`) | **O(n)** |
| search for an arbitrary value | O(n) |
| space | O(n) |

### Python — `heapq` is a MIN-heap
```python
import heapq
h = []
heapq.heappush(h, 5)
smallest = heapq.heappop(h)
h[0]                                   # peek, O(1)
heapq.heapify(lst)                     # in-place, O(n)
heapq.heappushpop(h, x)                # push then pop, cheaper than both
heapq.nlargest(k, nums)                # convenience

# MAX-heap: negate the values
heapq.heappush(h, -x); -heapq.heappop(h)

# Custom priority: push tuples (priority, tiebreaker, item)
heapq.heappush(h, (dist, node_id, node))   # tiebreaker avoids comparing unorderable objects
```

### When to use 🔥 — recognise these signals
- *"Top k / k largest / k closest / k most frequent"* → **min-heap of size k → O(n log k)**,
  better than sorting's O(n log n). This is *the* top-k answer.
- *"Median of a data stream"* → **two heaps** (max-heap for the lower half, min-heap for the upper).
- *"Merge k sorted lists/streams"* → heap of the k current heads → O(N log k).
- *"Always process the highest-priority item next"* → schedulers, task queues, **Dijkstra**, A\*, Huffman.
- *"Repeatedly take the largest, modify, put it back"* → e.g. Last Stone Weight, Task Scheduler.

### When NOT to use
- You need the data fully sorted → just sort it.
- You need to search for arbitrary elements or delete a specific one → O(n) in a heap
  (real systems use a heap + a hash map of positions, or lazy deletion with a "stale" marker).
- You only ever need the min **once** → `min()` is O(n) and simpler than building a heap.

### Interview questions
- *Heap vs sorted array?* → heap: O(n) build, O(log n) insert, but only the extreme is accessible.
- *Why is heapify O(n)?* → most nodes are shallow; the series sums to O(n).
- *Kth largest element* → min-heap of size k, or Quickselect (O(n) average).
- *Find the median of a stream* → two heaps, keep sizes balanced.
- *Is a heap sorted?* → **no**, only partially ordered.

---

# 6. Trie (Prefix Tree)

### What it is
A tree where each **edge** is a character and each path from the root spells a prefix.
Built for prefix queries — autocomplete, spellcheck, IP routing tables, word games.

```
        (root)
        /    \
       c      d
       |      |
       a      o
      / \     |
     t   r    g       words: cat, car, dog
```

### How it works
```python
class TrieNode:
    def __init__(self):
        self.children = {}         # char -> TrieNode
        self.is_word = False       # marks the END of a complete word

class Trie:
    def __init__(self):
        self.root = TrieNode()

    def insert(self, word):                 # O(L)
        node = self.root
        for ch in word:
            node = node.children.setdefault(ch, TrieNode())
        node.is_word = True

    def search(self, word):                 # O(L)
        node = self._walk(word)
        return node is not None and node.is_word

    def starts_with(self, prefix):          # O(L)  ← the reason tries exist
        return self._walk(prefix) is not None

    def _walk(self, s):
        node = self.root
        for ch in s:
            if ch not in node.children: return None
            node = node.children[ch]
        return node
```

### Complexity
insert / search / prefix-search: **O(L)** where L = word length — *independent of how many
words are stored*. Space: O(total characters × alphabet), which is the trie's weakness.

### When to use vs a hash set 🔥
| Need | Hash set | Trie |
|---|---|---|
| "is this exact word present?" | **O(L) to hash, simpler** ✅ | O(L) |
| "which words start with 'pre'?" | ✗ O(n) full scan | **O(L + matches)** ✅ |
| memory | compact | heavy (many small nodes) |
| shared prefixes | no benefit | compressed naturally |

So: **hash set for exact lookup, trie the moment prefixes matter.**

### Interview questions
- *Implement Trie (insert/search/startsWith).*
- *Word Search II* — trie + DFS on a grid, the classic combination.
- *Design an autocomplete / search typeahead* — trie + top-k per node.
- *Longest common prefix.* *Replace words.*
- Related: **compressed trie / radix tree** (used in IP routing and `etcd`).

---

# 7. Range-query trees (know they exist; implement only if targeting harder loops)

| Structure | Solves | Build | Query | Update |
|---|---|---|---|---|
| **Prefix sum array** | range **sum**, no updates | O(n) | O(1) | ✗ O(n) |
| **Fenwick / BIT** | range sum **with** point updates | O(n log n) | O(log n) | O(log n) |
| **Segment tree** | any associative range op (sum/min/max/gcd) + updates | O(n) | O(log n) | O(log n) |

Decision rule: **static array → prefix sums. Updates + sums → Fenwick. Updates + min/max/other
→ segment tree.** For SRE/backend loops, knowing this table and prefix sums is normally enough;
segment trees show up mainly in competitive programming and top-tier SDE loops.
