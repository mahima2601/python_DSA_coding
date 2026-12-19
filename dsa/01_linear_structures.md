# 01 — Linear Data Structures

Arrays · Strings · Linked Lists · Stacks · Queues · Hash Tables

Each section: **what it is → how it works internally → complexity → Python → when to use →
when NOT to use → interview questions.**

---

# 1. Array / Dynamic Array (Python `list`)

### What it is
A block of contiguous memory holding elements, addressable by integer index.
A **static array** has fixed size (C, Java `int[]`). A **dynamic array** grows automatically
(Python `list`, Java `ArrayList`, C++ `vector`).

### How it works internally 🔥
A Python `list` is an array of **pointers** to objects, plus two numbers: `size` (how many
slots are used) and `capacity` (how many are allocated).

```
capacity = 8, size = 5
[ptr][ptr][ptr][ptr][ptr][ ][ ][ ]
                          ^ free space for cheap appends
```

- `a[i]` → compute `base + i * 8 bytes`, follow the pointer. **O(1)**, no searching.
- `append` when there's room → write into the next free slot, `size += 1`. **O(1)**.
- `append` when **full** → allocate a bigger block (CPython grows by ~1.125×, textbooks say 2×),
  **copy every element over**, free the old block. **O(n)** for that one call.
- Because growth is *geometric*, the expensive copies get rarer as the list grows. Total cost
  of n appends is O(n), so each append is **O(1) amortised**. ← standard interview answer.
- `insert(0, x)` / `pop(0)` → every later element shifts by one slot. **O(n)**.

### Complexity
| Operation | Time | Why |
|---|---|---|
| access by index | O(1) | address arithmetic |
| search (unsorted) | O(n) | must scan |
| search (sorted) | O(log n) | binary search |
| append | O(1) amortised | free slot, occasional resize |
| insert / delete at end | O(1) | |
| insert / delete at front or middle | **O(n)** | shifting |
| iterate | O(n), *cache-friendly* | contiguous memory |

**Space:** O(n), with some slack from over-allocation.

### Python
```python
a = [1, 2, 3]
a.append(4)            # O(1) amortised
a.pop()                # O(1)
a.insert(0, 0)         # O(n)  ⚠️
a.pop(0)               # O(n)  ⚠️  use deque
b = a[1:3]             # O(k) — slicing COPIES
grid = [[0] * cols for _ in range(rows)]   # correct 2-D init
bad  = [[0] * cols] * rows                 # ⚠️ BUG: rows are the same list object
```

### When to use
- Default choice. Index access, iteration, and "collect then process" work.
- Any time you need random access or you'll sort the data.
- Two pointers, sliding window, prefix sums, DP tables.

### When NOT to use
- Heavy insertion/removal at the **front** → `deque`.
- Membership testing in a loop → `set`.
- Repeatedly needing the min/max → `heap`.
- Needing sorted order maintained under inserts → `bisect` / `sortedcontainers`.

### Interview questions
- *Why is append O(1) if it sometimes copies the whole array?* → amortised analysis, geometric growth.
- *Array vs linked list?* → see the comparison table in §3.
- *How would you implement a dynamic array?* → array + size + capacity + double-and-copy.
- *Why is `list[0]` fast but `list.insert(0, x)` slow?* → address arithmetic vs shifting n elements.

---

# 2. Strings

### What it is
An **immutable** sequence of Unicode characters. Behaves like an array for reading.

### How it works internally
Contiguous storage, immutable. **Every "modification" creates a whole new string.**
So `s += c` inside a loop copies the entire string each iteration → **O(n²)** total.
Python also *interns* short/identifier-like strings, which is why `a is b` sometimes
surprisingly returns True for equal small strings — never rely on it; use `==`.

### Complexity
| Operation | Time |
|---|---|
| `s[i]` | O(1) |
| `len(s)` | O(1) |
| concatenation `s1 + s2` | O(n + m) — new string |
| `"".join(list_of_str)` | **O(total)** ✅ |
| slice `s[i:j]` | O(j − i) |
| `sub in s` | O(n·m) naive (KMP is O(n+m)) |
| `.split()`, `.strip()`, `.replace()` | O(n) |
| `sorted(s)` | O(n log n) |

### Python
```python
parts = []
for w in words:
    parts.append(w.upper())
result = " ".join(parts)          # ✅ O(n)

s[::-1]                            # reverse
sorted(s)                          # anagram key: sorted returns a list
"".join(sorted(s))                 # anagram key as a string
ord('a'), chr(97)                  # char <-> int
[0] * 26                           # frequency array for lowercase letters
```

### When to use / avoid
Use frequency arrays (`[0]*26`) over dicts when the alphabet is fixed and small — same
complexity, much lower constant, and interviewers like it. For heavy mutation, build a list
of chars and join at the end.

### Interview questions
- *Why are Python strings immutable?* → hashability (usable as dict keys), safe sharing/interning, thread safety.
- *Reverse a string / check a palindrome in O(1) space* → two pointers.
- *Anagram check* → sort (O(n log n)) or `Counter`/frequency array (O(n)).
- *Find a substring* → naive O(n·m), then mention **KMP** O(n+m) and Rabin–Karp (rolling hash).

---

# 3. Linked List

### What it is
Nodes scattered in memory, each holding a value and a reference to the next node.
**Singly** = `next` only. **Doubly** = `next` + `prev`. **Circular** = tail points to head.

```
head -> [10|•] -> [20|•] -> [30|None]
```

### How it works internally
```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next
```
There is no index arithmetic — to reach position `i` you follow `i` pointers. Inserting
between two nodes is just repointing references, so it's O(1) **provided you already hold
the node before it**. Finding that node is the O(n) part, which is why "O(1) insertion" is
only true when you were handed the node (that's exactly the LRU-cache trick: a hash map hands
you the node, the doubly linked list does the O(1) move).

### Complexity
| Operation | Singly | Doubly | Array |
|---|---|---|---|
| access index i | O(n) | O(n) | **O(1)** |
| search | O(n) | O(n) | O(n) |
| insert/delete at **head** | **O(1)** | **O(1)** | O(n) |
| insert/delete at tail | O(n)* | **O(1)** | O(1) |
| insert/delete **given the node** | O(n)** | **O(1)** | O(n) |
| memory overhead | 1 ptr/node | 2 ptrs/node | none |
| cache locality | poor | poor | **excellent** |

\* O(1) if you keep a tail pointer.  \** need the *previous* node, hence the O(n) walk.

### Core techniques 🔥
```python
# 1. DUMMY HEAD — removes almost every edge case around the head
dummy = ListNode(0, head)
prev = dummy
...
return dummy.next

# 2. REVERSE — the most-asked linked list question
def reverse(head):
    prev = None
    while head:
        nxt = head.next        # save
        head.next = prev       # flip
        prev = head            # advance
        head = nxt
    return prev                # new head

# 3. SLOW / FAST (Floyd) — middle node, cycle detection
slow = fast = head
while fast and fast.next:
    slow = slow.next
    fast = fast.next.next
    if slow is fast:
        return True            # cycle
# on exit, slow is the middle
```

### When to use
- The interview handed you `head` (that's the only reliable signal).
- LRU cache: doubly linked list + hash map.
- Implementing a queue/deque without a dynamic array.
- Situations needing O(1) splice of known nodes (schedulers, free lists, undo chains).

### When NOT to use
- **In real Python code, almost always.** `list` and `deque` are C-implemented and faster.
  Linked lists are an interview and OS/kernel topic, not a daily-driver structure.
- Anything needing random access or binary search.

### Interview questions
- *Reverse a linked list* — iteratively **and** recursively.
- *Detect a cycle, and find where it starts* — Floyd's; the second half needs the pointer-reset trick.
- *Find the middle / the nth-from-end* — slow-fast, and the two-pointer gap.
- *Merge two sorted lists.* *Merge k sorted lists* (heap → O(N log k)).
- *Design an LRU cache* 🔥 — hash map for O(1) find + doubly linked list for O(1) reorder.
- *Array vs linked list?* → array wins on access + cache; list wins on O(1) insert given the node.

---

# 4. Stack (LIFO)

### What it is
Last In, First Out. Only the top is reachable. Think a stack of plates.

### How it works
Backed by a dynamic array, using append/pop at the **end** — both O(1), no shifting.
The **call stack** is the same structure: each function call pushes a frame; returning pops it.
Recursion is therefore just implicit stack usage — which is why any recursive algorithm can be
rewritten iteratively with an explicit stack (the standard answer to "avoid stack overflow").

### Complexity
push O(1) · pop O(1) · peek O(1) · search O(n) · space O(n)

### Python
```python
stack = []
stack.append(x)        # push
stack.pop()            # pop (raises IndexError if empty)
stack[-1]              # peek
if not stack: ...      # empty check
```
Never use `list.pop(0)` — that's a queue, and it's O(n).

### When to use 🔥 — recognise these signals
- **Matching pairs / nesting:** brackets, HTML tags, directory paths (`Simplify Path` = `realpath`).
- **"Undo" / backtracking history:** editor undo, browser back button.
- **Expression evaluation:** RPN, infix→postfix, calculators.
- **Reversal** of anything.
- **DFS iteratively.**
- **Monotonic stack** — the big one: "next greater/smaller element", "largest rectangle in
  histogram", "daily temperatures", "trapping rain water". You keep the stack sorted by
  popping everything that breaks the order; each element is pushed and popped once → **O(n)**.

```python
# MONOTONIC DECREASING STACK — next greater element
def next_greater(nums):
    res, stack = [-1] * len(nums), []      # stack holds INDICES
    for i, n in enumerate(nums):
        while stack and nums[stack[-1]] < n:
            res[stack.pop()] = n           # n is the next greater for that index
        stack.append(i)
    return res
```

### Interview questions
- *Valid parentheses.* *Min stack* (O(1) `get_min` → push pairs or a second stack).
- *Implement a queue using two stacks* (amortised O(1) — explain why).
- *Evaluate RPN.* *Largest rectangle in histogram* (monotonic stack, hard but classic).
- *Why is recursion "a stack"?* → call frames.

---

# 5. Queue & Deque (FIFO)

### What it is
First In, First Out — a line at a counter. A **deque** (double-ended queue) allows push/pop
at both ends, so it's a queue and a stack at once.

### How it works internally
A naive array-backed queue is O(n) to dequeue (everything shifts). Two real fixes:
1. **Circular buffer** — a fixed array with `head`/`tail` indices that wrap with `% capacity`.
   O(1) both ends, no shifting. This is what you'd describe if asked to implement one.
2. **Doubly linked list of blocks** — what CPython's `collections.deque` actually does,
   giving O(1) appends and pops at both ends.

### Complexity
| Operation | `deque` | `list` used as a queue |
|---|---|---|
| append right / pop right | O(1) | O(1) |
| append left / pop left | **O(1)** | **O(n)** ⚠️ |
| access middle | O(n) | O(1) |

### Python
```python
from collections import deque
q = deque()
q.append(x)        # enqueue at right
q.popleft()        # dequeue from left   ← O(1); list.pop(0) is O(n)
q.appendleft(x); q.pop()
window = deque(maxlen=3)     # auto-evicting fixed window
```

### When to use 🔥
- **BFS — always.** Level-order tree traversal, shortest path in an unweighted graph,
  grid flood fill. If you write BFS with a `list` and `pop(0)`, you turned O(V+E) into O(V²).
- Producer/consumer buffers, task queues, rate limiters, sliding-window maxima
  (monotonic deque), fixed-size recent-history buffers.

### Variants worth naming
- **Priority queue** → not a queue at all internally; it's a heap (file 02).
- **Circular queue** → fixed-size ring buffer.
- **Monotonic deque** → sliding window maximum in O(n).

### Interview questions
- *Implement a queue with two stacks* / *a stack with two queues.*
- *Design a circular queue.*
- *Sliding window maximum* (monotonic deque).
- *Why deque over list for BFS?*

---

# 6. 🔥🔥 Hash Table (Python `dict` / `set`)

**The most important structure in interviews.** Roughly a third of easy/medium problems are
"use a hash map". Know its internals cold.

### What it is
Maps keys → values in **O(1) average** time, by computing an array index from the key.

### How it works internally
```
key "web01"
   │  hash("web01") = 8749203847
   │  index = hash % capacity  (CPython masks the low bits)
   ▼
buckets: [ ][ ][("web01", "10.0.0.1")][ ][ ][ ][ ][ ]
```
1. **Hash function** turns the key into an integer. Must be deterministic, fast, and spread
   values evenly. Only **immutable/hashable** objects qualify — that's why a `list` can't be a
   key but a `tuple` can, and why mutating a key would lose the entry.
2. **Index** = hash mod capacity.
3. **Collisions** — two keys landing in the same bucket. Two resolution strategies:
   - **Chaining:** each bucket holds a linked list/array of entries. Simple; degrades to O(n)
     if everything collides.
   - **Open addressing (probing):** on collision, look for another free slot — linear probing
     (`i+1`), quadratic (`i+k²`), or double hashing. **CPython uses open addressing** with a
     perturbation scheme. Better cache behaviour, but suffers *clustering* and needs care on delete
     (you leave a tombstone marker rather than a true empty).
4. **Load factor** = entries / capacity. When it passes a threshold (CPython ~2/3), the table
   **resizes** — allocate bigger, then **rehash every key** (O(n), amortised away like list append).

### Complexity
| Operation | Average | Worst | Why worst |
|---|---|---|---|
| insert | O(1) | O(n) | every key collides / resize |
| lookup | O(1) | O(n) | long probe chain |
| delete | O(1) | O(n) | same |
| iterate | O(n) | O(n) | |

**Space:** O(n), with slack — a hash table trades memory for speed.
**No ordering by key.** Python 3.7+ dicts preserve *insertion* order (an implementation detail
turned language guarantee) but that is not sorted order. Need sorted → tree or `bisect`.

### Python
```python
d = {}
d[k] = v
d.get(k, default)                   # no KeyError
d.setdefault(k, []).append(x)
k in d                              # O(1)  ← the whole point
for k, v in d.items(): ...

from collections import defaultdict, Counter
groups = defaultdict(list)          # group-by: groups[key].append(item)
counts = Counter(words)             # frequency map
counts.most_common(3)               # top-k by count

seen = set()                        # membership, dedupe, visited-tracking
seen.add(x); x in seen              # O(1)
a & b, a | b, a - b                 # intersection, union, difference
frozenset([1,2])                    # hashable set — usable as a dict key
```

### When to use 🔥 — recognise these signals
- *"Have I seen this before?"* → `set`
- *"How many times does X appear?"* → `Counter`
- *"Group these by something"* → `defaultdict(list)`
- *"Find a pair summing to k"* → store complements in a dict (Two Sum)
- *"Deduplicate"* → `set`, or `dict.fromkeys` to preserve order
- *"Is it an anagram / do these match by content?"* → frequency map
- **Turning an O(n²) nested loop into O(n)** by trading memory for lookup speed. That is the
  single most common optimisation in interviews — say it out loud when you do it.

### When NOT to use
- You need **sorted order** or range queries ("all keys between 10 and 50") → BST / sorted list.
- You need **min/max repeatedly** → heap.
- You need **prefix matching** → trie.
- Memory is tight, or keys aren't hashable.
- Worst-case guarantees are required (adversarial input can force collisions — this is a real
  DoS class, *hash flooding*; Python mitigates it with per-process hash randomisation. Good
  thing to mention in an SRE interview).

### Interview questions
- *How does a hash map work internally?* → hash → index → collision resolution → load factor → resize.
- *Chaining vs open addressing?* → memory & cache trade-off; deletion needs tombstones in probing.
- *Why O(1) average but O(n) worst?* → collisions; a good hash + resizing makes worst case rare.
- *What makes a good hash function?* → deterministic, uniform, fast, avalanche.
- *Why can't a list be a dict key?* → mutable ⇒ hash could change ⇒ entry becomes unfindable.
- *Dict vs set?* → same machinery; a set is a dict with no values.
- *How would you handle 1 billion keys?* → sharding, external storage, Bloom filter as a pre-filter.

---

## Choosing between them — quick table

| Need | Use | Why |
|---|---|---|
| Index access, iteration | `list` | O(1) access, cache-friendly |
| Membership / counting / grouping | `dict` / `set` / `Counter` | O(1) average |
| FIFO, BFS | `deque` | O(1) both ends |
| LIFO, nesting, next-greater | `list` as stack | O(1) at end |
| Repeated min/max | `heapq` | O(log n) push/pop |
| Sorted + range queries | `bisect` / balanced BST | O(log n) search |
| Prefix search | trie | O(length) |
| O(1) insert given a node | doubly linked list | pointer repointing |
