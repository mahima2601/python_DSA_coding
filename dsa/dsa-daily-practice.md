# DSA — Daily Practice Question Bank

**For:** SRE / backend interview coding rounds
**Format:** one numbered day at a time, foundations → advanced
**Total:** 155 days · ~190 questions covering **every** data structure and algorithm
**Companion theory:** files [00](00_foundations.md)–[05](05_when_to_use_what.md) in this folder

---

## How to use this

1. **One day per day.** Blocks build on each other — don't skip.
2. Attempt everything yourself first. Blank file, no Google on attempt #1.
3. Save solutions in `dsa/solutions/bNN_<block>/`, named `NNN_problem_name.py`, with your
   approach and complexity in the module docstring.
4. **Paste your attempt to me** — I review it, show the idiomatic version, and ask the
   follow-up an interviewer would.
5. Log every miss in [mistakes.md](mistakes.md).
6. **Re-solve every 💻 from a blank file 7 days later.** Non-negotiable.

### Legend

| | Meaning |
|---|---|
| 🧠 | **Concept question** — answer out loud, in your own words, before writing code. These are asked verbally in interviews. |
| 🔨 | **Implement from scratch** — no library. This is how you actually learn the structure. |
| 💻 | **Coding problem** — LeetCode/NeetCode. Brute force first, always. |
| ⭐ | Must-do. If you're short on time, do only these. |
| 🔥 | Very frequently asked. |

### The discipline for every 💻

Restate → **brute force + its complexity, out loud** → 25-minute timer → code →
test empty/single/duplicate/negative/max → **state time AND space complexity** → log it.

---

# Block 0 — Foundations (Days 1–6)

📖 [00_foundations.md](00_foundations.md)

**🧠 Concept questions for this block — be able to answer all of these before moving on:**
- What's the difference between an abstract data type and a data structure?
- Why do we drop constants in Big-O? When do constants actually matter in practice?
- What does *amortised* O(1) mean? Explain it using `list.append`.
- Why is an array faster to iterate than a linked list, even though both are O(n)?
- What's the difference between best, average and worst case? Give an example where they differ.
- Why does a recursive solution never have O(1) space?

**Day 1.** 🧠 Write out the complexity (time **and** space) of 10 code snippets before running
them: single loop, nested loop, `for j in range(i, n)`, halving while-loop, recursion on n/2,
recursion with two branches, loop over two different arrays, loop with a `list.pop(0)` inside,
loop with `x in a_list` inside, string building with `+=`.
*Concept:* complexity analysis. *Hint:* nested multiplies, sequential adds, different inputs get different letters.

**Day 2.** 🧠 Draw (on paper) how a Python list and a linked list of 5 elements sit in memory.
Then explain in writing why `a[i]` is O(1) for one and O(n) for the other, and why cache
locality makes the gap even bigger than Big-O suggests.
*Concept:* contiguous vs pointer-based memory. *Hint:* address = base + i × size.

**Day 3.** 🔥 **Measure Python's cost model yourself** with `time.perf_counter`, 100k operations each:
(a) `x in list` vs `x in set`; (b) `s += c` vs `"".join(parts)`; (c) `list.pop(0)` vs
`deque.popleft()`; (d) `list.insert(0, x)` vs `deque.appendleft(x)`.
Write down the ratios.
*Concept:* why the right structure matters. *Hint:* this single day prevents the three most common accidental-O(n²) bugs.

**Day 4.** 🔨 Write recursively: factorial, fibonacci, sum of a list, reverse a string, count
nodes in a nested list. For each, state the base case, the recursive case, and the stack depth.
Then trigger a `RecursionError` on purpose and explain it.
*Concept:* recursion, call stack. *Hint:* `sys.getrecursionlimit()`.

**Day 5.** Time naive `fib(35)`. Add `@lru_cache`. Time it again. Then write the iterative
O(1)-space version. Explain the three complexities.
*Concept:* memoisation — this is DP in miniature. *Hint:* `functools.lru_cache(maxsize=None)`.

**Day 6.** 🔨 One toolkit file demonstrating `deque`, `heapq` (min-heap + the max-heap negation
trick), `defaultdict(list)`, `Counter.most_common`, `bisect_left/insort`, `sorted(key=)` with a
tuple key, and 2-D grid init. Include the `[[0]*c]*r` bug and its fix, with a comment on why.
*Concept:* your standard library toolkit. *Hint:* you'll reuse this file all phase.

---

# Block 1 — Arrays, Strings & Prefix Sums (Days 7–16)

📖 [01_linear_structures.md](01_linear_structures.md) §1–2

**🧠 Concept questions:**
- How does a dynamic array grow? Why is append O(1) amortised despite the copying?
- Why is `insert(0, x)` O(n) but `append` O(1)?
- Why are Python strings immutable, and what does that cost you in a loop?
- When is a frequency array `[0]*26` better than a `Counter`?
- Array vs linked list — give me three differences.

**Day 7.** 🔨 Implement a `DynamicArray` class: `append`, `get(i)`, `insert(i, x)`, `delete(i)`,
with `size` and `capacity` tracked separately and doubling on overflow. Print capacity changes
as you append 20 items.
*Concept:* the structure under `list`. *Hint:* start capacity 1; on full, allocate 2×, copy, swap.

**Day 8.** 🔨 Implement `my_join(parts)` vs naive `+=` concatenation for 50,000 strings and time
both. Then write an anagram checker twice: with `sorted()` and with a `[0]*26` frequency array.
*Concept:* string immutability, frequency arrays. *Hint:* `ord(c) - ord('a')`.

**Day 9.** 💻 ⭐ **Two Sum** *(hash map)* — then also write the O(n²) brute force first.
*Hint:* store `target - num` as you go.
**Day 10.** 💻 ⭐ **Best Time to Buy and Sell Stock** · **Contains Duplicate**
*Hint:* track the min seen so far; a set for the second.
**Day 11.** 💻 ⭐ **Valid Anagram** · **Longest Common Prefix**
**Day 12.** 💻 ⭐ **Maximum Subarray** (Kadane's) — then explain why greedy works here.
*Hint:* at each element, extend or restart.
**Day 13.** 💻 **Product of Array Except Self** — no division, O(n).
*Hint:* prefix products left-to-right, then suffix right-to-left.
**Day 14.** 💻 **Find Pivot Index** · **Running Sum of 1d Array** *(prefix sums)*
**Day 15.** 💻 **Subarray Sum Equals K** 🔥 *(prefix sum + hash map)*
*Hint:* store counts of prefix sums seen; look for `prefix - k`.
**Day 16.** 💻 **Rotate Array** (three ways: extra array, reversal trick, cyclic) · **Move Zeroes**
*Hint:* the reversal trick is O(1) space — reverse all, then reverse each part.

---

# Block 2 — Hash Tables (Days 17–25) 🔥 highest value per hour

📖 [01_linear_structures.md](01_linear_structures.md) §6 — read it twice.

**🧠 Concept questions — the most commonly asked verbal set in the whole phase:**
- 🔥 Walk me through what happens internally when I do `d["key"] = 5`.
- What is a collision? Compare **chaining** vs **open addressing**.
- Why does deletion need tombstones in open addressing?
- What is the load factor, and what happens when it's exceeded?
- Why is lookup O(1) average but O(n) worst case?
- What makes a good hash function?
- 🔥 Why can't a list be a dict key, but a tuple can?
- Dict vs set — what's the actual difference?
- When would you use a BST instead of a hash map?
- How would you handle a billion keys that don't fit in memory?

**Day 17.** 🧠 Answer all ten questions above in writing, then check yourself against §6.
**Day 18.** 🔨 🔥 **Implement a hash map with chaining**: `put`, `get`, `delete`, resize at load
factor 0.75, and a `__len__`. Use a deliberately terrible hash (`hash(k) % 4`) to force
collisions and prove your chains work.
**Day 19.** 🔨 **Implement a hash map with open addressing** (linear probing), including
tombstones on delete. Explain why you can't just mark the slot empty.
**Day 20.** 💻 ⭐ **Group Anagrams** *(defaultdict + sorted-string or tuple-count key)*
**Day 21.** 💻 ⭐ **Top K Frequent Elements** — solve it three ways: sort O(n log n),
heap O(n log k), bucket sort O(n). Compare.
**Day 22.** 💻 **Longest Consecutive Sequence** 🔥 — O(n) with a set.
*Hint:* only start counting from numbers with no `n-1` in the set.
**Day 23.** 💻 **Valid Sudoku** *(sets per row/col/box)* · **First Unique Character**
**Day 24.** 💻 **Isomorphic Strings** · **Word Pattern** · **Ransom Note**
*Hint:* two-way mapping, not one.
**Day 25.** 💻 **Intersection of Two Arrays II** · **Happy Number** *(cycle detection with a set)*

---

# Block 3 — Two Pointers (Days 26–32)

📖 [04_algorithms.md](04_algorithms.md) §3

**🧠 Concept questions:**
- What property must the input have for opposite-end two pointers to work?
- Why is two pointers O(n) and not O(n²) — what's the argument?
- When do you use slow/fast pointers instead of opposite ends?

**Day 26.** 🧠🔨 Write both templates from memory: opposite-end, and slow/fast. Explain the
invariant each maintains.
**Day 27.** 💻 ⭐ **Valid Palindrome** (ignore non-alphanumeric, O(1) space)
**Day 28.** 💻 ⭐ **Two Sum II — Input Array Is Sorted**
*Hint:* sum too small → move left in; too big → move right in. Prove no pair is missed.
**Day 29.** 💻 ⭐ **3Sum** 🔥 — sort, fix one, two-point the rest. Handle duplicates carefully.
*Hint:* skip equal neighbours at every level. This is the classic.
**Day 30.** 💻 **Container With Most Water** — explain why moving the shorter side is safe.
**Day 31.** 💻 **Remove Duplicates from Sorted Array** · **Sort Colors** (Dutch national flag)
**Day 32.** 💻 **Trapping Rain Water** 🔥 (hard) — three ways: extra arrays, two pointers,
monotonic stack. Do all three.

---

# Block 4 — Sliding Window (Days 33–40)

📖 [04_algorithms.md](04_algorithms.md) §4

**🧠 Concept questions:**
- What word in a problem statement tells you it's a sliding window?
- Difference between a fixed and a variable window?
- Why is a variable window O(n) when there's a `while` loop inside a `for` loop?
- Sliding window vs two pointers — what's the distinction?
- Subarray vs subsequence — why does it change the technique?

**Day 33.** 🧠🔨 Write the fixed-size and variable-size templates from memory. Then solve
"max sum of any k consecutive elements" with the fixed one.
**Day 34.** 💻 ⭐ **Longest Substring Without Repeating Characters** 🔥
*Hint:* set or last-seen-index map; shrink from the left on a repeat.
**Day 35.** 💻 **Longest Repeating Character Replacement**
*Hint:* window is valid while `length - max_count <= k`.
**Day 36.** 💻 **Minimum Size Subarray Sum** (shortest, not longest — note the difference)
**Day 37.** 💻 **Permutation in String** · **Find All Anagrams in a String**
*Hint:* fixed window + frequency comparison.
**Day 38.** 💻 **Max Consecutive Ones III** · **Fruit Into Baskets**
**Day 39.** 💻 **Sliding Window Maximum** 🔥 *(monotonic deque, O(n))*
*Hint:* the deque holds indices in decreasing value order; pop from the front when out of window.
**Day 40.** 💻 **Minimum Window Substring** (hard) — the boss fight of this block.

---

# Block 5 — Stacks & Monotonic Stacks (Days 41–48)

📖 [01_linear_structures.md](01_linear_structures.md) §4

**🧠 Concept questions:**
- What is LIFO, and what real structure in your program is a stack? *(the call stack)*
- Why is `list.append`/`pop` a stack but `pop(0)` is not?
- What is a **monotonic** stack and why is it O(n) despite the inner while loop?
- How would you convert any recursive algorithm to an iterative one?
- Which problems are stack problems? Name four signals.

**Day 41.** 🔨 Implement `Stack` (push/pop/peek/is_empty/size) over a list, and then over a
linked list. Then implement 🔥 **Min Stack** with O(1) `get_min`.
*Hint:* push `(value, current_min)` pairs, or keep a second stack.
**Day 42.** 💻 ⭐ **Valid Parentheses** — then extend it to handle a `*` wildcard.
**Day 43.** 💻 **Evaluate Reverse Polish Notation** · **Baseball Game**
**Day 44.** 💻 **Simplify Path** — this is `realpath`. Very SRE.
**Day 45.** 💻 **Daily Temperatures** 🔥 *(monotonic decreasing stack of indices)*
**Day 46.** 💻 **Next Greater Element I & II** (II is circular — hint: loop twice mod n)
**Day 47.** 💻 **Generate Parentheses** *(stack thinking + backtracking)* · **Car Fleet**
**Day 48.** 💻 **Largest Rectangle in Histogram** 🔥 (hard) — the definitive monotonic-stack problem.

---

# Block 6 — Queues & Deques (Days 49–52)

📖 [01_linear_structures.md](01_linear_structures.md) §5

**🧠 Concept questions:**
- Why is `collections.deque` used for BFS instead of a list?
- How does a **circular buffer** avoid the O(n) shift on dequeue?
- What is a priority queue, and is it actually a queue? *(no — it's a heap)*
- Where have you used a queue in real infrastructure? *(task queues, rate limiters, buffers)*

**Day 49.** 🔨 Implement a **circular queue** over a fixed-size array with wrapping head/tail
indices, `enqueue`, `dequeue`, `is_full`, `is_empty`. Handle the full-vs-empty ambiguity.
*Hint:* keep a `count`, or leave one slot always empty.
**Day 50.** 🔨 🔥 **Implement a queue using two stacks** — then explain why it's amortised O(1),
not O(n). Also implement a stack using two queues.
**Day 51.** 💻 **Design Circular Queue** · **Moving Average from Data Stream**
**Day 52.** 💻 **Number of Recent Calls** *(sliding window over time — this is a rate limiter)*
· **Design Hit Counter**

---

# Block 7 — Linked Lists (Days 53–62)

📖 [01_linear_structures.md](01_linear_structures.md) §3

**🧠 Concept questions:**
- 🔥 Array vs linked list — access, insertion, memory, cache. When would you truly pick a list?
- Singly vs doubly vs circular — what does each extra pointer buy?
- Why does a **dummy head node** simplify so many problems?
- How do slow/fast pointers find the middle *and* detect a cycle?
- After Floyd's detects a cycle, how do you find where it starts? *(reset one pointer to head)*
- Why is a doubly linked list the right partner for a hash map in an LRU cache?

**Day 53.** 🔨 Implement a singly linked list: `insert_head`, `insert_tail`, `delete(value)`,
`find`, `__len__`, `__str__`. Then a doubly linked list with O(1) `remove(node)`.
**Day 54.** 💻 ⭐ **Reverse Linked List** 🔥 — iteratively **and** recursively. Draw the pointers.
**Day 55.** 💻 ⭐ **Merge Two Sorted Lists** *(dummy head)*
**Day 56.** 💻 ⭐ **Linked List Cycle** + **Linked List Cycle II** (find the start) 🔥
**Day 57.** 💻 **Middle of the Linked List** · **Remove Nth Node From End** *(two pointers with a gap)*
**Day 58.** 💻 **Remove Duplicates from Sorted List** · **Remove Linked List Elements**
**Day 59.** 💻 **Palindrome Linked List** — O(1) space *(find middle, reverse half, compare)*
**Day 60.** 💻 **Reorder List** · **Add Two Numbers**
**Day 61.** 💻 **Copy List with Random Pointer** · **Merge K Sorted Lists** (hard, heap → O(N log k))
**Day 62.** 💻 🔥 **LRU Cache** — hash map + doubly linked list, O(1) get and put.
*This is asked constantly in infra/SRE loops. Then read about LFU and describe the difference.*

---

# Block 8 — Binary Search (Days 63–70)

📖 [04_algorithms.md](04_algorithms.md) §2

**🧠 Concept questions:**
- What must be true of the input for binary search to work?
- Why `lo <= hi` and not `lo < hi`? What changes if you switch?
- Why write `mid = lo + (hi - lo) // 2` when Python ints don't overflow?
- 🔥 What is "binary search on the answer", and what property must the predicate have?
- How do you find the *first* vs the *last* occurrence of a value?
- How can you binary search a **rotated** sorted array in O(log n)?

**Day 63.** 🔨 Write the standard template from memory. Then `bisect_left` and `bisect_right`
by hand, and verify against the `bisect` module.
**Day 64.** 💻 ⭐ **Binary Search** · **Search Insert Position** · **First Bad Version**
**Day 65.** 💻 **Find First and Last Position of Element in Sorted Array**
**Day 66.** 💻 ⭐ **Search in Rotated Sorted Array** 🔥 · **Find Minimum in Rotated Sorted Array**
*Hint:* one half is always sorted — work out which, then decide.
**Day 67.** 💻 **Search a 2D Matrix** *(treat it as one flat sorted array)*
**Day 68.** 💻 🔥 **Koko Eating Bananas** — your first binary-search-on-the-answer.
*Hint:* the search space is speed 1..max(piles); the predicate is "can she finish in h hours?"
**Day 69.** 💻 **Capacity To Ship Packages Within D Days** · **Minimum Time to Complete Trips**
*This pattern is capacity planning — say that in the interview.*
**Day 70.** 💻 **Median of Two Sorted Arrays** (hard) · **Split Array Largest Sum**

---

# Block 9 — Sorting (Days 71–76)

📖 [04_algorithms.md](04_algorithms.md) §1

**🧠 Concept questions — you will be asked to compare sorts:**
- Compare merge, quick and heap sort on time, space, stability and real-world speed.
- What does **stable** mean and when does it matter?
- Why is quicksort O(n²) worst case, and how do you avoid it in practice?
- Why is merge sort preferred for linked lists and for external sorting?
- Can you sort faster than O(n log n)? *(yes — counting/radix, with constraints on the values)*
- 🔥 What sorting algorithm does Python use, and why is it fast on real data? *(Timsort)*
- Should you sort here, or use a hash map?

**Day 71.** 🔨 Implement bubble, selection and insertion sort. Add a swap counter. Explain why
insertion sort is O(n) on already-sorted input.
**Day 72.** 🔨 Implement **merge sort** (with the merge step separate). State the recurrence and
solve it. Verify stability.
**Day 73.** 🔨 Implement **quicksort** + `partition` (Lomuto and Hoare). Show the O(n²) case with
sorted input, then fix it with a random pivot.
**Day 74.** 🔨 Implement **Quickselect** for the kth smallest. O(n) average — explain why.
**Day 75.** 🔨 Implement **counting sort**, **radix sort** and **bucket sort**. State exactly
when each is allowed, and why they don't violate the O(n log n) comparison lower bound.
*Hint:* they never compare two elements — they exploit the keys' structure.
**Day 76.** 💻 **Sort an Array** *(implement, don't call `sorted`)* · **Sort Colors** ·
**Largest Number** *(custom comparator — in Python use `functools.cmp_to_key`)* · **H-Index** ·
**Kth Largest Element** (heap **and** Quickselect — compare them) ·
🔥 **Sort List** *(merge sort on a linked list — O(1) space, the classic "why merge sort here?" question)* ·
**Insertion Sort List** · **Merge Sorted Array** *(in-place, fill from the back)* ·
**Relative Sort Array** · **Custom Sort String**

---

# Block 10 — Heaps & Priority Queues (Days 77–84)

📖 [02_trees_and_heaps.md](02_trees_and_heaps.md) §5

**🧠 Concept questions:**
- What is the heap property? Is a heap sorted? *(no — partially ordered)*
- Why can a heap live in a flat array with no pointers? Give the index formulas.
- Walk me through sift-up and sift-down.
- 🔥 Why is `heapify` O(n) and not O(n log n)?
- Heap vs sorted array vs BST — when each?
- Why is top-k with a size-k heap better than sorting?
- How do you make a max-heap in Python?
- How would you delete an arbitrary element from a heap? *(lazy deletion, or a position map)*

**Day 77.** 🧠 Answer all of the above in writing. Draw a 7-element heap and its array form.
**Day 78.** 🔨 🔥 **Implement a MinHeap from scratch**: `push`, `pop`, `peek`, `heapify(list)`,
`_sift_up`, `_sift_down`. Then subclass or negate for a MaxHeap. Test against `heapq`.
Finally, reuse your `_sift_down` to write **heapsort** in-place: max-heapify the array, then
repeatedly swap the root with the last unsorted element and sift down. O(n log n) guaranteed,
**O(1) space** — the only sort that gives you both. Explain why it's still usually slower than
quicksort. *(cache locality)*
**Day 79.** 💻 ⭐ **Kth Largest Element in an Array** *(size-k min-heap)* · **Last Stone Weight**
**Day 80.** 💻 ⭐ **Top K Frequent Elements** *(heap version)* · **K Closest Points to Origin**
**Day 81.** 💻 **Kth Largest Element in a Stream** *(design)* · **Task Scheduler**
**Day 82.** 💻 **Merge K Sorted Lists** *(heap of heads, O(N log k))*
**Day 83.** 💻 🔥 **Find Median from Data Stream** (hard) — **two heaps**, kept balanced.
**Day 84.** 💻 **Reorganize String** · **Minimum Cost to Connect Sticks** ·
**Design Twitter** *(heap + hash map — a design-flavoured heap problem)*

---

# Block 11 — Trees & BSTs (Days 85–98)

📖 [02_trees_and_heaps.md](02_trees_and_heaps.md) §1–4

**🧠 Concept questions:**
- Height vs depth. What is a balanced tree, and why does balance matter so much?
- Give the four traversals and say when each is the right one.
- 🔥 What does an **inorder** traversal of a BST give you?
- What breaks a BST's O(log n)? *(sorted insertion → skewed → linked list)*
- How do you delete a node with two children? *(inorder successor)*
- BFS vs DFS on a tree — space complexity of each?
- What do AVL and Red-Black trees do, and how do they differ?
- 🔥 Why do databases use B-trees rather than binary search trees? *(disk pages, not comparisons)*
- Python has no built-in balanced BST — what do you use instead?

**Day 85.** 🧠 Terminology + draw balanced, complete, full and degenerate trees. Answer the above.
**Day 86.** 🔨 Implement all four traversals — preorder, inorder, postorder (recursive **and**
iterative with an explicit stack) and level-order BFS returning a list per level.
**Day 87.** 🔨 Implement a **BST**: `insert`, `search`, `delete` (all three cases), `min`, `max`,
`height`, `is_valid`. Insert sorted data on purpose and show it degenerates.
**Day 88.** 🧠 Read up on AVL rotations, Red-Black rules and B-trees. Write a paragraph each,
in your own words, plus a note on `bisect` / `sortedcontainers` as Python's substitute.
**Day 89.** 💻 ⭐ **Invert Binary Tree** · ⭐ **Maximum Depth of Binary Tree** · ⭐ **Same Tree**
**Day 90.** 💻 ⭐ **Binary Tree Level Order Traversal** · **Right Side View**
*Hint:* `for _ in range(len(q))` freezes the level.
**Day 91.** 💻 **Subtree of Another Tree** · **Balanced Binary Tree**
**Day 92.** 💻 **Diameter of Binary Tree** *(postorder, return height while tracking the best)*
**Day 93.** 💻 🔥 **Validate Binary Search Tree** — the trap is checking only parent/child.
*Hint:* pass down (min, max) bounds.
**Day 94.** 💻 **Kth Smallest Element in a BST** *(inorder + counter)* ·
**Convert Sorted Array to BST**
**Day 95.** 💻 **Lowest Common Ancestor** — the BST version *and* the general binary tree version.
**Day 96.** 💻 **Path Sum I & II** · **Binary Tree Maximum Path Sum** (hard)
**Day 97.** 💻 **Construct Binary Tree from Preorder and Inorder Traversal**
**Day 98.** 💻 **Serialize and Deserialize Binary Tree** (hard) · **Count Good Nodes**

---

# Block 12 — Tries (Days 99–102)

📖 [02_trees_and_heaps.md](02_trees_and_heaps.md) §6

**🧠 Concept questions:**
- How does a trie store words, and what is `is_word` for?
- What's the complexity of insert/search/prefix-search, and what is it *independent* of?
- 🔥 Trie vs hash set — when is each right?
- What's a trie's weakness? *(memory — many small nodes)*
- Where are tries used in real systems? *(autocomplete, IP routing, `etcd` prefixes)*

**Day 99.** 🔨 ⭐ **Implement Trie** — `insert`, `search`, `starts_with`. Then add
`delete(word)` and `count_words_with_prefix`.
**Day 100.** 💻 **Design Add and Search Words Data Structure** *(`.` wildcard → DFS in the trie)*
**Day 101.** 💻 **Replace Words** · **Longest Word in Dictionary** · **Index Pairs of a String**
**Day 102.** 💻 **Word Search II** 🔥 (hard) — trie + grid DFS. The classic combination.

---

# Block 13 — Graphs (Days 103–118) 🔥 highest value for SRE

📖 [03_graphs.md](03_graphs.md)

**🧠 Concept questions — expect several of these verbally in an SRE loop:**
- 🔥 Adjacency list vs matrix vs edge list — space, edge lookup, when each?
- 🔥 BFS vs DFS — when do you pick each? Space complexity of each?
- Why must you mark a node visited on *enqueue*, not on dequeue?
- How do you detect a cycle in an **undirected** graph? In a **directed** one?
- 🔥 What is a topological sort, when does it exist, and what does it solve in real systems?
- How does Kahn's algorithm detect a cycle for free?
- What does union-find do that BFS/DFS can't? *(handles edges arriving dynamically)*
- What do path compression and union by rank buy you?
- 🔥 Why does Dijkstra break on negative edge weights?
- When would you use Bellman–Ford or Floyd–Warshall instead?
- Kruskal vs Prim — which for sparse, which for dense?
- 🔥 How would you detect a circular dependency between microservices?

**Day 103.** 🔨 Build the same graph three ways — adjacency list, matrix, edge list — and write
`neighbours(u)` and `has_edge(u, v)` for each. Compare the code and the complexity.
**Day 104.** 🔨 Implement BFS and DFS from scratch (DFS both recursively and with an explicit
stack). Return visit order and distances. Test on a disconnected graph.
**Day 105.** 🔨 Implement cycle detection: undirected (parent tracking) and directed
(WHITE/GRAY/BLACK). Explain what GRAY means.
**Day 106.** 🔨 🔥 Implement **topological sort** — Kahn's (BFS) *and* the DFS/postorder version.
Then model your **deployment agent's service dependencies** as a graph and produce a deploy
order. Note that each queue level is a set of services deployable **in parallel**.
**Day 107.** 🔨 🔥 Implement **Union-Find** with path compression and union by rank, plus a
`components` count. Use it to detect a cycle in an undirected graph.
**Day 108.** 🔨 Implement **Dijkstra** with `heapq`. Then feed it a negative edge and show the
wrong answer it produces. Explain exactly why.
**Day 109.** 🔨 Implement **Bellman–Ford** (with negative-cycle detection) and
**Floyd–Warshall**. Write down when you'd choose each over Dijkstra.
**Day 110.** 🔨 Implement **Kruskal** (with your DSU) and **Prim** (with a heap) for MST.
**Day 111.** 💻 ⭐ **Number of Islands** 🔥 — DFS, BFS **and** union-find. All three.
**Day 112.** 💻 **Max Area of Island** · **Flood Fill** · **Surrounded Regions**
**Day 113.** 💻 ⭐ **Clone Graph** *(DFS + old→new hash map)*
**Day 114.** 💻 **Rotting Oranges** 🔥 *(multi-source BFS)* · **01 Matrix**
*Hint:* push all sources into the queue before the loop starts.
**Day 115.** 💻 ⭐ **Course Schedule** *(cycle detection)* · **Course Schedule II** *(topological order)*
**Day 116.** 💻 **Number of Connected Components** · **Graph Valid Tree** ·
**Redundant Connection** *(union-find)*
**Day 117.** 💻 **Pacific Atlantic Water Flow** · **Word Ladder** (hard, BFS on implicit graph)
**Day 118.** 💻 **Network Delay Time** *(Dijkstra)* · **Min Cost to Connect All Points** *(MST)* ·
**Cheapest Flights Within K Stops** *(Bellman–Ford)*

---

# Block 14 — Recursion & Backtracking (Days 119–126)

📖 [04_algorithms.md](04_algorithms.md) §5

**🧠 Concept questions:**
- What are the three parts of any backtracking solution? *(choose, explore, un-choose)*
- Why must you append a **copy** of the path to the results?
- What's the most common backtracking bug? *(forgetting to un-choose)*
- Subsets vs combinations vs permutations — how does the code differ?
- What is pruning, and why does it matter more than the Big-O suggests?
- Why are backtracking constraints always small? *(exponential — n ≤ 20)*

**Day 119.** 🧠🔨 Write the backtracking template from memory. Draw the recursion tree for
generating all subsets of `[1,2,3]` on paper before coding it.
**Day 120.** 💻 ⭐ **Subsets** · **Subsets II** *(handle duplicates — sort, then skip equal neighbours)*
**Day 121.** 💻 ⭐ **Combination Sum** · **Combination Sum II**
**Day 122.** 💻 **Permutations** · **Permutations II**
**Day 123.** 💻 **Letter Combinations of a Phone Number** · **Generate Parentheses**
**Day 124.** 💻 **Word Search** *(grid backtracking with a visited mark and restore)*
**Day 125.** 💻 **Palindrome Partitioning** · **Restore IP Addresses**
**Day 126.** 💻 **N-Queens** 🔥 (hard) · **Sudoku Solver** (hard) — pruning is the whole game.

---

# Block 15 — Greedy & Intervals (Days 127–131)

📖 [04_algorithms.md](04_algorithms.md) §7

**🧠 Concept questions:**
- What must be true for a greedy algorithm to be correct?
- 🔥 Give me a case where greedy **fails** and DP is required. *(coin change with {1,3,4} for 6)*
- Greedy vs DP — how do you decide?
- For interval problems, when do you sort by start and when by end?

**Day 127.** 💻 ⭐ **Merge Intervals** 🔥 · **Insert Interval**
*Hint:* sort by start; overlap when `current.start <= previous.end`.
**Day 128.** 💻 **Non-overlapping Intervals** · **Meeting Rooms I & II**
*Hint:* Meeting Rooms II is a min-heap of end times — or a sorted sweep of start/end events.
**Day 129.** 💻 **Jump Game** · **Jump Game II** — prove the greedy choice is safe.
**Day 130.** 💻 **Gas Station** · **Hand of Straights**
**Day 131.** 💻 **Partition Labels** · **Minimum Number of Arrows to Burst Balloons** ·
**Task Scheduler** *(greedy + counting)*

---

# Block 16 — Dynamic Programming (Days 132–150)

📖 [04_algorithms.md](04_algorithms.md) §8 — the three-step method.

**🧠 Concept questions:**
- What two properties must a problem have for DP to apply?
- 🔥 Memoisation vs tabulation — trade-offs of each?
- How do you *design the state*? What's the test for a good `dp[i]` definition?
- DP vs divide & conquer — what's the difference? *(overlapping subproblems)*
- DP vs greedy — when do you need DP?
- How do you reduce a 2-D DP to O(n) space?
- Why does `@lru_cache` turn O(2ⁿ) into O(n) for fibonacci?

**Every DP day, follow the four steps: (1) plain recursion → (2) `@lru_cache` → (3) tabulate →
(4) optimise space. Never write the table first.**

**Day 132.** 💻 ⭐ **Climbing Stairs** — all four steps, explicitly. This is your DP template.
**Day 133.** 💻 **Min Cost Climbing Stairs** · **Fibonacci / Tribonacci**
**Day 134.** 💻 ⭐ **House Robber** · **House Robber II** *(circular — run it twice)*
**Day 135.** 💻 🔥 **Coin Change** *(unbounded knapsack, minimise)* · **Coin Change II** *(count ways)*
**Day 136.** 💻 **Word Break** · **Decode Ways**
**Day 137.** 💻 **Longest Increasing Subsequence** — O(n²) DP, then the O(n log n) `bisect` version.
**Day 138.** 💻 **Maximum Product Subarray** *(track min **and** max — negatives flip)*
**Day 139.** 💻 **Partition Equal Subset Sum** 🔥 *(0/1 knapsack)* · **Target Sum**
**Day 140.** 💻 **Unique Paths** · **Unique Paths II** · **Minimum Path Sum**
**Day 141.** 💻 🔥 **Longest Common Subsequence** — the 2-D template. Draw the table by hand first.
**Day 142.** 💻 **Edit Distance** 🔥 (hard) — three operations, three transitions.
**Day 143.** 💻 **Longest Palindromic Substring** · **Palindromic Substrings**
**Day 144.** 💻 **Best Time to Buy and Sell Stock with Cooldown** *(state machine DP)*
**Day 145.** 💻 **Best Time to Buy and Sell Stock III / IV** *(k transactions)*
**Day 146.** 💻 **Longest Increasing Path in a Matrix** *(DP on a DAG + memoised DFS)*
**Day 147.** 💻 **Distinct Subsequences** · **Interleaving String**
**Day 148.** 💻 **Burst Balloons** (hard, interval DP) · **Matrix Chain Multiplication**
**Day 149.** 💻 **Regular Expression Matching** (hard) · **Wildcard Matching**
**Day 150.** 🧠 Revision: for each DP family in the table in §8, write the state definition and
recurrence from memory. This is the day it clicks.

---

# Block 17 — Bit Manipulation & Maths (Days 151–155)

📖 [04_algorithms.md](04_algorithms.md) §9–10

**🧠 Concept questions:**
- What are `x & (x-1)` and `x & -x` used for?
- 🔥 Why does XOR solve "find the number that appears once"?
- How do you use a bitmask to represent a subset?
- Why is trial division for primes only O(√n)?
- Why is `10**9 + 7` used as a modulus?

**Day 151.** 💻 ⭐ **Single Number** *(XOR)* · **Single Number II** · **Missing Number**
**Day 152.** 💻 **Number of 1 Bits** *(Brian Kernighan)* · **Counting Bits** · **Reverse Bits**
**Day 153.** 💻 **Sum of Two Integers** *(no `+`)* · **Power of Two** · **Subsets via bitmask**
**Day 154.** 💻 **Pow(x, n)** *(fast exponentiation)* · **Sqrt(x)** *(binary search)* · **Happy Number**
**Day 155.** 💻 **Count Primes** *(sieve)* · **GCD / LCM** · **Plus One** · **Excel Sheet Column Number**

---

# Rapid-fire concept revision (do the night before an interview)

Answer each in under 60 seconds, out loud. If you hesitate, go back to the theory file.

**Complexity**
1. What does amortised O(1) mean? 2. Best vs average vs worst — an example where they differ.
3. Space complexity of a recursive function. 4. n = 10⁵ — what complexity do they want?

**Arrays & strings**
5. Why is append amortised O(1)? 6. Why is `insert(0, x)` O(n)?
7. Why is `s += c` in a loop O(n²)? 8. Array vs linked list — three differences.

**Hash tables**
9. What happens internally on `d[k] = v`? 10. Chaining vs open addressing.
11. Why O(1) average, O(n) worst? 12. Why can't a list be a key? 13. Load factor and resizing.

**Stacks & queues**
14. Why is the call stack a stack? 15. What is a monotonic stack and why is it O(n)?
16. Why `deque` and not `list` for BFS? 17. How does a circular buffer work?

**Trees**
18. What does inorder on a BST give you? 19. What breaks a BST's O(log n)?
20. Deleting a node with two children. 21. What do AVL/Red-Black trees do?
22. Why do databases use B-trees? 23. BFS vs DFS space on a tree.

**Heaps**
24. Is a heap sorted? 25. Parent/child index formulas. 26. Why is heapify O(n)?
27. Max-heap in Python. 28. Why is top-k O(n log k) better than sorting?

**Tries**
29. Complexity of trie search, and what it's independent of. 30. Trie vs hash set.

**Graphs**
31. Adjacency list vs matrix. 32. BFS vs DFS — when each?
33. Detecting a cycle: directed vs undirected. 34. What is a topological sort for?
35. Why does Dijkstra fail on negative weights? 36. What does union-find do that DFS can't?
37. Kruskal vs Prim.

**Algorithms**
38. Compare merge, quick and heap sort. 39. What is stability and when does it matter?
40. What sort does Python use, and why is it fast on real data?
41. Binary search on the answer — what property is required?
42. The three parts of backtracking. 43. When does greedy fail?
44. Memoisation vs tabulation. 45. DP vs divide & conquer.

**Applied / SRE**
46. Design an LRU cache. 47. How would you detect a circular dependency between services?
48. How does consistent hashing work, and what problem does it solve?
49. What is a Bloom filter for? 50. How would you build a rate limiter?

---

## Tracker

- [ ] B0 Foundations (1–6) · [ ] B1 Arrays (7–16) · [ ] B2 **Hash Tables** (17–25)
- [ ] B3 Two Pointers (26–32) · [ ] B4 Sliding Window (33–40) · [ ] B5 Stacks (41–48)
- [ ] B6 Queues (49–52) · [ ] B7 Linked Lists (53–62) · [ ] B8 Binary Search (63–70)
- [ ] B9 Sorting (71–76) · [ ] B10 Heaps (77–84) · [ ] B11 Trees & BSTs (85–98)
- [ ] B12 Tries (99–102) · [ ] B13 **Graphs** (103–118) · [ ] B14 Backtracking (119–126)
- [ ] B15 Greedy (127–131) · [ ] B16 **DP** (132–150) · [ ] B17 Bits & Maths (151–155)
- [ ] All 🔨 from-scratch implementations done
- [ ] All 50 rapid-fire concept questions answerable in under 60 seconds
- [ ] Every ⭐ re-solved from a blank file
- [ ] 10 timed mock interviews
