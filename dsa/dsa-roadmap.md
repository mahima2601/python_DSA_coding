# Phase 2 — DSA from Scratch, in Detail

**Two things happen in every block:** you *learn the structure/algorithm properly* (how it
works internally, its complexity, when to use it and when not to), then you *drill problems*
until you can recognise it in 60 seconds.

> **Looking for the questions?** Every question — concept, from-scratch implementation and
> coding problem — is numbered day by day in **[dsa-daily-practice.md](dsa-daily-practice.md)**.
> This file is the *schedule and theory index*; that one is the *question bank*.

## The theory library (read these — they are the course)

| File | Covers |
|---|---|
| [00_foundations.md](00_foundations.md) | ADTs, contiguous vs linked memory, Big-O, amortised analysis, Python's cost model, constraints→complexity |
| [01_linear_structures.md](01_linear_structures.md) | arrays, strings, linked lists, stacks, queues/deques, **hash tables (deep)** |
| [02_trees_and_heaps.md](02_trees_and_heaps.md) | trees, traversals, BST, balanced trees (AVL/RB/B-tree), **heaps**, tries, segment/Fenwick trees |
| [03_graphs.md](03_graphs.md) | representations, BFS/DFS, cycle detection, topological sort, union-find, Dijkstra/Bellman-Ford/Floyd-Warshall, MST |
| [04_algorithms.md](04_algorithms.md) | sorting (all of them + Timsort), binary search, two pointers, sliding window, recursion/backtracking, greedy, **DP**, bit tricks, maths |
| [05_when_to_use_what.md](05_when_to_use_what.md) | signal→technique table, structure decision tree, complexity cheat sheets, how to run the 45-min interview, the SRE angle |
| [dsa-daily-practice.md](dsa-daily-practice.md) | **the question bank** — 155 numbered days, ~190 questions, all structures and algorithms |
| [mistakes.md](mistakes.md) | your own log — the highest-value file here |

Every structure section follows the same shape: **what it is → how it works internally →
complexity table → Python → when to use → when NOT to use → interview questions.**

---

## Prerequisite

You need Python Tier 1 (Days 1–12) plus Days 33 & 37 from Tier 3 — that is the exact subset
DSA uses: lists/dicts/sets/comprehensions/sorting, plus generators, `deque`, `defaultdict`,
`Counter`, `heapq`, `bisect`. See the *DSA-focused track* in the main [README](../README.md).

---

## The method — non-negotiable

For **each structure**, before touching problems:
1. Read its section in the theory file.
2. **Implement it from scratch in Python** — no library. Dynamic array, linked list, stack,
   queue, hash map (with collision handling), BST, heap (sift-up/sift-down), trie, union-find.
   You do not understand a heap until you've written `sift_down` yourself.
3. Write out its complexity table **from memory**, then check it.
4. Say out loud: when would I use this, and when would I *not*?

For **each problem**:
1. Restate it; write your own input/output example.
2. **Brute force first**, out loud, with its complexity. Always. This is scored.
3. 25-minute timer. Stuck? Read the *editorial idea only* — one sentence, never the code —
   then close it and write it yourself.
4. Test: empty, single element, all-same, negatives, duplicates, max size.
5. State time **and space** complexity before checking anyone's solution.
6. Log it in [mistakes.md](mistakes.md).
7. **Re-solve from a blank file after 7 days.** 40 problems solved three times beats 100 once.

**Where:** LeetCode or NeetCode.io (already grouped by pattern). Keep solutions in
`dsa/solutions/bNN_<block>/NNN_problem_name.py`, with the approach and complexity in the docstring.

**Anti-patterns:** watching solution videos and feeling productive · random problems by
difficulty instead of by pattern · skipping the brute force · never revisiting.

---

## Two tracks

- **Full (~120 days)** — everything below. You end up genuinely good.
- **Express (~55 days)** — Blocks 0–8 and 11 only, ⭐ problems only. Do this if an interview is
  close. SRE loops lean on **hashing, arrays/strings, sliding window, stacks, binary search,
  heaps and BFS/DFS**; heavy DP is rarer there than in pure SDE loops.

---

# Block 0 — Foundations (Days 1–6)

📖 **[00_foundations.md](00_foundations.md)** — all of it.

- **Day 1** Big-O, best/average/worst, amortised. Compute complexity for 10 snippets.
- **Day 2** Memory model: contiguous vs linked, cache lines. Why arrays beat linked lists in practice.
- **Day 3** Python's cost model. **Measure it yourself:** `x in list` vs `x in set`;
  `s += c` vs `"".join`; `list.pop(0)` vs `deque.popleft()` — 100k operations each.
- **Day 4** Recursion: factorial, fib, list sum, string reverse, tree depth. Why naive fib is O(2ⁿ).
  Call stack and `sys.setrecursionlimit`.
- **Day 5** Memoisation: `@lru_cache` on naive fib. O(2ⁿ) → O(n). (This is DP, learned early and cheap.)
- **Day 6** Toolkit file: `deque`, `heapq` (+ the max-heap negation trick), `defaultdict`,
  `Counter`, `bisect`, `sorted(key=)`, 2-D grid init and the `[[0]*c]*r` bug.

---

# Block 1 — Arrays, Strings & Prefix Sums (Days 7–16)

📖 [01_linear_structures.md](01_linear_structures.md) §1–2

- **Day 7** Theory + implement a dynamic array from scratch (array + size + capacity + doubling).
  Explain amortised O(1) append in your own words.
- **Day 8** Strings: immutability, why `+=` in a loop is O(n²), frequency arrays vs `Counter`.

**Problems (Days 9–16):** ⭐ Two Sum · ⭐ Best Time to Buy and Sell Stock · ⭐ Contains Duplicate ·
⭐ Valid Anagram · Product of Array Except Self · ⭐ Maximum Subarray (Kadane) ·
Subarray Sum Equals K · Find Pivot Index · Rotate Array · Move Zeroes · Merge Sorted Array ·
Longest Common Prefix

**Key idea:** `prefix[i] = sum of the first i elements` → any range sum in O(1). Combine with a
hash map of seen prefix sums to count subarrays summing to k.

---

# Block 2 — Hash Tables (Days 17–25) 🔥 highest value per hour

📖 [01_linear_structures.md](01_linear_structures.md) §6 — read it twice.

- **Day 17** Theory: hash function → index → collisions → load factor → resize.
- **Day 18** **Implement a hash map from scratch** with chaining, then again with linear probing
  (including tombstones on delete). Test collisions deliberately with a bad hash function.

**Problems (Days 19–25):** ⭐ Two Sum · ⭐ Group Anagrams · ⭐ Top K Frequent Elements ·
Longest Consecutive Sequence · Intersection of Two Arrays · First Unique Character ·
Isomorphic Strings · Valid Sudoku · Subarray Sum Equals K · Ransom Note

**Key idea:** trading memory for time turns O(n²) into O(n). Say that sentence in interviews.

---

# Block 3 — Two Pointers (Days 26–32)

📖 [04_algorithms.md](04_algorithms.md) §3

⭐ Valid Palindrome · ⭐ Two Sum II (sorted) · ⭐ 3Sum · Container With Most Water ·
Remove Duplicates from Sorted Array · Sort Colors · Trapping Rain Water (hard, worth it)

**Recognise it:** sorted input + "find a pair", or "O(1) extra space", or you're about to write
a nested loop over sorted data.

---

# Block 4 — Sliding Window (Days 33–40)

📖 [04_algorithms.md](04_algorithms.md) §4 — memorise the variable-window template.

⭐ Longest Substring Without Repeating Characters · Longest Repeating Character Replacement ·
Minimum Size Subarray Sum · Permutation in String · Max Consecutive Ones III ·
Sliding Window Maximum (monotonic deque) · Minimum Window Substring (hard)

**Recognise it:** "longest/shortest **contiguous** subarray/substring such that…". The word
*contiguous* (or *substring*, vs *subsequence*) is the tell. Each element enters and leaves
once → O(n).

---

# Block 5 — Stacks & Monotonic Stacks (Days 41–48)

📖 [01_linear_structures.md](01_linear_structures.md) §4

- **Day 41** Theory + implement a stack, and a **min stack** with O(1) `get_min`.

**Problems:** ⭐ Valid Parentheses · ⭐ Min Stack · Evaluate Reverse Polish Notation ·
Daily Temperatures · Next Greater Element I · Generate Parentheses · Car Fleet ·
Simplify Path (it's `realpath`) · Largest Rectangle in Histogram (hard)

**Key idea:** a monotonic stack answers the whole "next greater/smaller element" family in O(n)
— each element is pushed and popped at most once.

---

# Block 6 — Queues & Deques (Days 49–52)

📖 [01_linear_structures.md](01_linear_structures.md) §5

- **Day 49** Theory + implement a **circular queue** over a fixed array (head/tail wrapping).
- **Day 50** Implement a queue using two stacks; explain why it's amortised O(1).

**Problems:** Design Circular Queue · Implement Queue using Stacks · Implement Stack using
Queues · Number of Recent Calls · Moving Average from Data Stream

---

# Block 7 — Linked Lists (Days 53–62)

📖 [01_linear_structures.md](01_linear_structures.md) §3

- **Day 53** Theory + implement singly and doubly linked lists with insert/delete/traverse.

**Problems:** ⭐ Reverse Linked List (iterative **and** recursive) · ⭐ Merge Two Sorted Lists ·
⭐ Linked List Cycle + find the cycle start · Remove Nth Node From End · Middle of the Linked List ·
Reorder List · Palindrome Linked List · Copy List with Random Pointer · Merge K Sorted Lists (heap) ·
**LRU Cache** 🔥

**Key ideas:** dummy head kills most edge cases; slow/fast finds the middle and detects cycles.
**LRU Cache** (hash map + doubly linked list) is asked constantly in infra/SRE loops — it *is*
cache eviction.

---

# Block 8 — Binary Search (Days 63–70)

📖 [04_algorithms.md](04_algorithms.md) §2

⭐ Binary Search · ⭐ Search in Rotated Sorted Array · Find Minimum in Rotated Sorted Array ·
Search a 2D Matrix · First Bad Version · Find First and Last Position ·
**Koko Eating Bananas** · **Capacity To Ship Packages Within D Days** · Median of Two Sorted Arrays (hard)

**Key idea:** write the same template every time (`lo <= hi`, `mid ± 1`) until it's muscle
memory. Then learn **binary search on the answer** — "smallest X that satisfies a monotonic
condition". That's capacity planning, and it's the version people fail.

---

# Block 9 — Sorting (Days 71–76)

📖 [04_algorithms.md](04_algorithms.md) §1

- **Day 71** Implement bubble, selection, insertion. Understand why they're O(n²).
- **Day 72** Implement **merge sort**. Understand the recurrence → O(n log n), O(n) space, stable.
- **Day 73** Implement **quicksort** + partition. Why O(n²) worst, how random pivots fix it.
- **Day 74** Implement **Quickselect** for the kth largest — O(n) average.
- **Day 75** Counting, radix and bucket sort; when O(n) sorting is possible and why it doesn't
  break the comparison lower bound. Timsort and stability.
- **Day 76** Problems: Sort an Array · Sort Colors · Largest Number · H-Index ·
  Kth Largest Element (heap **and** Quickselect) · **Sort List** (merge sort on a linked list) ·
  Insertion Sort List · Merge Sorted Array · Relative Sort Array

---

# Block 10 — Heaps & Priority Queues (Days 77–84)

📖 [02_trees_and_heaps.md](02_trees_and_heaps.md) §5

- **Day 77** Theory: array representation, parent/child index formulas, sift-up/sift-down.
- **Day 78** **Implement a min-heap from scratch**: push, pop, heapify. Prove to yourself why
  `heapify` is **O(n)**, not O(n log n). Then write **heapsort** on top of your `sift_down` —
  O(n log n) guaranteed *and* O(1) space.

**Problems:** ⭐ Kth Largest Element in an Array · ⭐ Top K Frequent Elements ·
K Closest Points to Origin · Task Scheduler · Last Stone Weight ·
Kth Largest Element in a Stream · Merge K Sorted Lists ·
**Find Median from Data Stream** (two heaps, hard)

**Key idea:** top-k = min-heap of size k → **O(n log k)**, better than sorting.

---

# Block 11 — Trees & BSTs (Days 85–98)

📖 [02_trees_and_heaps.md](02_trees_and_heaps.md) §1–4

- **Day 85** Terminology, height vs depth, balanced vs skewed.
- **Day 86** All four traversals — recursive **and** iterative (explicit stack).
- **Day 87** Implement a BST: insert, search, delete (all three delete cases).
- **Day 88** Read about AVL/Red-Black/B-trees. Be able to explain rotations conceptually and
  **why databases use B-trees, not binary trees** (disk pages, not comparisons).

**Problems (Days 89–98):** ⭐ Invert Binary Tree · ⭐ Maximum Depth · ⭐ Same Tree ·
⭐ Level Order Traversal (BFS) · Subtree of Another Tree · Validate BST · Diameter of Binary Tree ·
Balanced Binary Tree · Lowest Common Ancestor (BST + general) · Kth Smallest in a BST ·
Right Side View · Path Sum · Construct Tree from Preorder + Inorder ·
Serialize and Deserialize Binary Tree (hard)

**Key idea:** **inorder on a BST gives sorted order** — that alone solves half of BST problems.

---

# Block 12 — Tries (Days 99–102)

📖 [02_trees_and_heaps.md](02_trees_and_heaps.md) §6

- **Day 99** Implement a trie: insert, search, `starts_with`.

**Problems:** ⭐ Implement Trie · Design Add and Search Words · Longest Common Prefix ·
Replace Words · Word Search II (trie + grid DFS, hard)

**Key idea:** hash set for exact lookup; trie the moment **prefixes** matter.

---

# Block 13 — Graphs (Days 103–118) 🔥 highest value for SRE

📖 [03_graphs.md](03_graphs.md) — the whole file.

- **Day 103** Representations: adjacency list vs matrix vs edge list. Build all three.
- **Day 104** BFS and DFS from scratch, recursive and iterative. The "mark on enqueue" rule.
- **Day 105** Cycle detection: undirected (parent tracking) and directed (WHITE/GRAY/BLACK).
- **Day 106** **Topological sort** — Kahn's + DFS version. *Then map it to your deployment
  agent's service ordering, and note that each queue level is a parallel-deployable batch.*
- **Day 107** **Union-Find** with path compression and union by rank. Implement it.
- **Day 108** Dijkstra with a heap. Why it breaks on negative weights.
- **Day 109** Bellman–Ford (negative cycles) and Floyd–Warshall (all pairs). When each.
- **Day 110** MST: Kruskal (DSU) and Prim (heap).

**Problems (Days 111–118):** ⭐ Number of Islands · ⭐ Clone Graph · ⭐ Course Schedule ·
Course Schedule II · Rotting Oranges (multi-source BFS) · Max Area of Island ·
Pacific Atlantic Water Flow · Surrounded Regions · Number of Connected Components ·
Graph Valid Tree · Redundant Connection (DSU) · Network Delay Time (Dijkstra) ·
Word Ladder · Min Cost to Connect All Points (MST)

**Remember:** a 2-D grid *is* a graph. Shortest path unweighted → BFS; weighted → Dijkstra.

---

# Block 14 — Recursion & Backtracking (Days 119–126)

📖 [04_algorithms.md](04_algorithms.md) §5

⭐ Subsets · ⭐ Combination Sum · Permutations · Subsets II · Combination Sum II ·
Word Search · Palindrome Partitioning · Letter Combinations of a Phone Number ·
N-Queens · Sudoku Solver

**Key idea:** one template — **choose → explore → un-choose**. Forgetting `path.pop()` is the
classic bug. Draw the recursion tree on paper for the first three problems.

---

# Block 15 — Greedy (Days 127–131)

📖 [04_algorithms.md](04_algorithms.md) §7

⭐ Maximum Subarray · Jump Game · Jump Game II · Gas Station · Merge Intervals ·
Insert Interval · Non-overlapping Intervals · Meeting Rooms I & II · Partition Labels ·
Hand of Straights

**Key idea:** greedy is fast but only correct with proof. Be ready to justify it — or find the
counterexample and switch to DP. (Coin change with {1,3,4} making 6 is the standard counterexample.)

---

# Block 16 — Dynamic Programming (Days 132–150)

📖 [04_algorithms.md](04_algorithms.md) §8 — the three-step method.

**1-D (Days 132–139):** ⭐ Climbing Stairs · Min Cost Climbing Stairs · ⭐ House Robber ·
House Robber II · Coin Change · Word Break · Decode Ways · Longest Increasing Subsequence ·
Maximum Product Subarray

**2-D (Days 140–150):** Unique Paths · Minimum Path Sum · Longest Common Subsequence ·
Partition Equal Subset Sum (0/1 knapsack) · Target Sum · Edit Distance ·
Longest Palindromic Substring · Coin Change II · Best Time to Buy and Sell Stock with Cooldown

**Always:** (1) plain recursion → (2) `@lru_cache` → (3) tabulate → (4) optimise space.
Never write the table first. Everyone who "can't do DP" skipped step 1.

---

# Block 17 — Bit Manipulation & Maths (Days 151–155)

📖 [04_algorithms.md](04_algorithms.md) §9–10

Single Number (XOR) · Number of 1 Bits · Counting Bits · Reverse Bits · Missing Number ·
Sum of Two Integers · Happy Number · Plus One · Pow(x, n) · Count Primes (sieve)

---

# Block 18 — Interview Simulation (ongoing, from Block 8 onward)

📖 [05_when_to_use_what.md](05_when_to_use_what.md)

Once a week, from Block 8 on:
1. Pick a random problem you have **not** seen. 45-minute timer.
2. Run the full interview script from file 05 — clarify, brute force out loud, propose,
   agree, code, dry-run, complexity, follow-ups.
3. Talk the whole time. Record yourself; watch it back once. It's unpleasant and it works.
4. Log it in `mistakes.md`.

The gap between "can solve it" and "can solve it while talking, under time pressure, on a
whiteboard" is the entire remaining distance. Close it deliberately.

---

## Tracker

- [ ] B0 Foundations
- [ ] B1 Arrays, Strings & Prefix Sums
- [ ] B2 Hash Tables 🔥
- [ ] B3 Two Pointers
- [ ] B4 Sliding Window
- [ ] B5 Stacks
- [ ] B6 Queues & Deques
- [ ] B7 Linked Lists
- [ ] B8 Binary Search
- [ ] B9 Sorting
- [ ] B10 Heaps
- [ ] B11 Trees & BSTs
- [ ] B12 Tries
- [ ] B13 Graphs 🔥
- [ ] B14 Backtracking
- [ ] B15 Greedy
- [ ] B16 Dynamic Programming
- [ ] B17 Bits & Maths
- [ ] Revision pass — re-solve every ⭐ from a blank file
- [ ] 10 timed mock interviews completed

## From-scratch implementation checklist

Tick when you've written it yourself, no library, from memory:

- [ ] Dynamic array (with resize) · [ ] Singly linked list · [ ] Doubly linked list
- [ ] Stack · [ ] Min stack · [ ] Circular queue · [ ] Queue from two stacks
- [ ] **Hash map with chaining** · [ ] **Hash map with open addressing**
- [ ] BST (insert/search/**delete**) · [ ] All 4 traversals, recursive + iterative
- [ ] **Min-heap (sift-up/sift-down/heapify)** · [ ] Trie
- [ ] **Union-Find (path compression + union by rank)**
- [ ] Bubble/selection/insertion sort · [ ] **Merge sort** · [ ] **Quicksort** (Lomuto + Hoare)
- [ ] **Heapsort** · [ ] Quickselect · [ ] Counting sort · [ ] Radix sort · [ ] Bucket sort
- [ ] Binary search (standard + on-the-answer templates)
- [ ] BFS · [ ] DFS (recursive + iterative) · [ ] Topological sort (Kahn) · [ ] Dijkstra
- [ ] LRU cache
