# 00 — Foundations: Complexity & The Machine Underneath

> Read this before anything else. Every later decision ("array or linked list?", "dict or
> sorted list?") is answered by the ideas in this file.

---

## 1. Data structure vs abstract data type (ADT)

Interviewers use these loosely; knowing the difference makes you sound senior.

- **ADT** = the *contract*: what operations exist. "A Stack supports push, pop, peek."
- **Data structure** = the *implementation*: how it's actually stored. "This Stack is backed
  by a dynamic array." A Stack could equally be backed by a linked list.

So "what's the difference between a stack and an array?" → *"A stack is an ADT — a discipline
of access (LIFO). An array is a concrete storage layout. You implement the former with the latter."*

| ADT | Usual implementation in Python |
|---|---|
| List / sequence | dynamic array (`list`) |
| Stack | `list` (append/pop at end) |
| Queue | `collections.deque` |
| Map / dictionary | hash table (`dict`) |
| Set | hash table (`set`) |
| Priority queue | binary heap (`heapq`) |
| Graph | dict of lists (adjacency list) |

---

## 2. The machine underneath: contiguous vs linked memory

Almost every data-structure trade-off comes from **one** fact: RAM is a giant numbered array
of bytes, and the CPU reads it in **cache lines** (~64 bytes at a time), not one byte at a time.

**Contiguous (arrays):** elements sit next to each other.
```
index:   0     1     2     3     4
memory: [10] [20] [30] [40] [50]      <- one block
```
- Address of element `i` = `base + i * size` → **O(1) random access**, one arithmetic op.
- Reading element 0 pulls elements 1–15 into cache for free → **iteration is very fast**.
- But inserting in the middle means **shifting everything after it** → O(n).
- Growing means allocating a bigger block and **copying** everything.

**Linked (nodes + pointers):** elements scattered, each holding the address of the next.
```
[10|•]--->[20|•]--->[30|•]--->[40|None]
```
- Insert/delete given the node = repoint two pointers → **O(1)**.
- But to reach element `i` you must **walk** from the head → **O(n) access**.
- Every element costs an extra pointer (memory overhead), and jumping around memory
  **destroys cache locality** — this is why linked lists are far slower in practice than
  their Big-O suggests.

> **The trade is always the same:** contiguous buys you *access speed*, linked buys you
> *cheap insertion*. Everything in Part 1 is a variation on this.

---

## 3. Big-O properly

Big-O describes how runtime **grows** as input grows. It's about the *shape* of the curve,
not the actual seconds.

**Rules:**
1. Drop constants: O(2n) → O(n). O(n/2) → O(n).
2. Drop lower-order terms: O(n² + n) → O(n²).
3. Different inputs get different letters: two loops over different arrays is **O(a + b)**, not O(n).
4. Nested loops multiply; sequential loops add.

| Notation | Name | n=10 | n=1,000 | n=1,000,000 | Typical source |
|---|---|---|---|---|---|
| O(1) | constant | 1 | 1 | 1 | dict/set lookup, arithmetic |
| O(log n) | logarithmic | 3 | 10 | 20 | binary search, balanced tree, heap push/pop |
| O(n) | linear | 10 | 1,000 | 10⁶ | one pass over the data |
| O(n log n) | linearithmic | 33 | 10,000 | 2×10⁷ | sorting, heap-based passes |
| O(n²) | quadratic | 100 | 10⁶ | 10¹² 💀 | nested loops, naive pair-checking |
| O(2ⁿ) | exponential | 1,024 | ∞ | ∞ | naive recursion over subsets |
| O(n!) | factorial | 3.6M | ∞ | ∞ | permutations, brute-force TSP |

**Best / average / worst.** Say which you mean. Quicksort is O(n log n) average, O(n²) worst.
Hash lookup is O(1) average, O(n) worst. Interviewers almost always want **worst case**,
except for hash tables where "O(1) amortised average" is the accepted answer.

**Amortised** = averaged over a *sequence* of operations. `list.append` is O(1) **amortised**:
usually free, but occasionally the array is full and it copies everything (O(n)). Because it
doubles capacity each time, those copies are rare enough that the *average per append* is O(1).
This is the classic "explain amortised analysis" question — use exactly this example.

---

## 4. How to actually compute complexity

**Loops:** count how many times the innermost statement runs.
```python
for i in range(n):          # n
    for j in range(n):      # × n
        do_something()      # = O(n²)

for i in range(n):          # n
    for j in range(i, n):   # n + (n-1) + ... + 1 = n(n+1)/2
        ...                 # = O(n²) — still quadratic, constants dropped

i = n
while i > 1:                # i halves each time → log₂n iterations
    i //= 2                 # = O(log n)
```

**Recursion:** work out (a) how many calls, (b) work per call.
- `fib(n)` makes 2 calls per level, depth n → 2ⁿ calls → **O(2ⁿ)**.
- Merge sort: splits in half (log n levels), does O(n) merging per level → **O(n log n)**.
- Binary search: 1 call per level, depth log n → **O(log n)**.

**Master theorem, the version worth memorising** — for `T(n) = a·T(n/b) + O(nᵈ)`:
| Case | Result | Example |
|---|---|---|
| a < bᵈ | O(nᵈ) | — |
| a = bᵈ | O(nᵈ log n) | merge sort: a=2, b=2, d=1 → O(n log n) |
| a > bᵈ | O(n^(log_b a)) | naive fib-style branching |

---

## 5. Space complexity — don't forget the call stack

Space = **extra** memory you allocate, beyond the input.
- A loop with 3 variables → O(1).
- A `visited` set over n nodes → O(n).
- **Recursion costs O(depth) stack space**, even with no explicit data structure. DFS on a
  degenerate (chain-shaped) tree of n nodes is O(n) space. Saying "O(1) space" about a
  recursive solution is a classic miss.
- Python's default recursion limit is ~1000 (`sys.setrecursionlimit` raises it, at your peril).
  If depth could hit 10⁵, use an **explicit stack** instead — mention this and interviewers notice.

---

## 6. 🔥 Python's real cost model

You cannot choose the right structure without knowing what your language charges you.

| Operation | `list` | `dict` / `set` | `deque` | `str` |
|---|---|---|---|---|
| index `a[i]` | **O(1)** | – | O(n) middle | O(1) |
| key lookup `d[k]` | – | **O(1)** avg | – | – |
| `x in c` | **O(n)** ⚠️ | **O(1)** avg | O(n) | O(n·m) substring |
| append / add | O(1) amort. | O(1) avg | O(1) | – (immutable) |
| insert / pop at **front** | **O(n)** ⚠️ | – | **O(1)** ✅ | – |
| pop at end | O(1) | – | O(1) | – |
| delete by key/value | O(n) | O(1) avg | O(n) | – |
| min / max | O(n) | O(n) | O(n) | – |
| sort | O(n log n) | – | – | – |
| `s += x` in a loop | – | – | – | **O(n²)** ⚠️ use `"".join` |
| slice `a[i:j]` | O(j−i) copy | – | – | O(j−i) copy |
| `len()` | O(1) | O(1) | O(1) | O(1) |

**The three mistakes that silently make your solution quadratic:**
1. `if x in my_list:` inside a loop → use a `set`.
2. `lst.pop(0)` or `lst.insert(0, x)` in a loop → use a `deque`.
3. `result += char` building a string in a loop → collect a list, then `"".join(parts)`.

---

## 7. 🔥 Constraints → expected complexity

The interviewer's constraints tell you the answer they want. Memorise this table — it is the
single most practical thing on this page. (Rule of thumb: ~10⁸ simple operations ≈ 1 second.)

| Input size n | Expected complexity | Likely technique |
|---|---|---|
| n ≤ 10 | O(n!) / O(2ⁿ) | permutations, brute-force backtracking |
| n ≤ 20 | O(2ⁿ) | subsets, bitmask DP |
| n ≤ 100 | O(n³) | Floyd–Warshall, 3 nested loops |
| n ≤ 1,000 | O(n²) | nested loops, most 2-D DP |
| n ≤ 10⁵ | **O(n log n)** | sorting, heap, binary search, divide & conquer |
| n ≤ 10⁶ | **O(n)** | single pass, two pointers, sliding window, hashing |
| n ≥ 10⁹ | O(log n) / O(1) | binary search, maths, closed form |

So: *"n is up to 10⁵"* → they do **not** want your O(n²) nested loop; they want sorting,
a heap, or hashing. Say this out loud in the interview: **"n is 10⁵, so I need at least
O(n log n) — that rules out the brute force."** That single sentence signals experience.

---

## 8. Practice for this file

1. State the complexity of 10 snippets (time **and** space) before running them.
2. Time `x in list` vs `x in set` for 100,000 lookups. See the difference yourself.
3. Time `s += c` vs `"".join(parts)` for 100,000 characters.
4. Time `lst.pop(0)` vs `deque.popleft()` for 100,000 pops.
5. Write naive `fib(35)`, time it, add `@lru_cache`, time it again. Explain the change.

> Doing #2–#4 by hand converts this file from "stuff I read" into "stuff I believe".
