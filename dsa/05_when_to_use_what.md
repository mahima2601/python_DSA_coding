# 05 — When To Use What (Interview Decision Guide)

The file to re-read the night before an interview. Everything here is decision-making, not
theory — the theory is in files 00–04.

---

# 1. 🔥 Problem signal → technique

Interviewers phrase problems in a limited number of ways. Learn the mapping.

| What the problem says | What it means | Technique |
|---|---|---|
| "sorted array", "find a pair/triplet" | binary structure exists | **two pointers** / binary search |
| "**contiguous** subarray/substring", "longest/shortest with condition" | window slides | **sliding window** |
| "have I seen this", "duplicate", "count occurrences", "group by" | need O(1) lookup | **hash map / set / Counter** |
| "two sum", "pair summing to k" | complement lookup | **hash map** |
| "top k", "k largest/closest/most frequent" | partial order enough | **heap of size k** |
| "median of a stream" | two halves | **two heaps** |
| "next greater/smaller element", "valid parentheses", "nesting" | LIFO history | **stack** (monotonic) |
| "shortest path", "minimum steps", unweighted | uniform cost | **BFS** |
| "cheapest/fastest path", weights | non-uniform cost | **Dijkstra** |
| "prerequisites", "build/deploy order", "dependencies" | DAG | **topological sort** |
| "circular dependency?", "cycle?" | | **cycle detection / DSU** |
| "number of islands/provinces/regions" | grid or graph components | **DFS/BFS/DSU** |
| "connected as edges arrive", "merge groups" | dynamic connectivity | **union-find** |
| "all combinations/permutations/subsets" | enumerate a space | **backtracking** |
| "how many ways", "min/max cost to reach" | overlapping subproblems | **DP** |
| "range sum queries", static array | precompute | **prefix sums** |
| "min X such that condition holds" | monotonic predicate | **binary search on the answer** |
| "in-place", "O(1) extra space" | no aux structure | **two pointers** / index tricks |
| "the list is given as `head`" | | **linked list** techniques |
| "prefix", "autocomplete", "starts with" | | **trie** |
| "intervals", "meetings", "merge ranges" | | **sort by start/end + greedy** |
| "k-th smallest/largest" | | **heap** or **Quickselect** |
| n ≤ 20, "subsets as state" | | **bitmask DP** |

---

# 2. 🔥 Which data structure? A decision tree

```
Do I need to look things up by key?
├── YES → do I also need ORDER (sorted iteration, ranges, next-larger)?
│        ├── NO  → HASH MAP / SET            O(1) lookup
│        └── YES → BALANCED BST / sorted list + bisect   O(log n) + ordered
└── NO
    ├── Do I only care about the MIN or MAX, repeatedly?      → HEAP
    ├── Do I need first-in-first-out?                          → DEQUE (queue)
    ├── Do I need last-in-first-out / nesting / history?       → STACK (list)
    ├── Do I need index access + iteration?                    → LIST (array)
    ├── Do I need prefix matching over strings?                → TRIE
    ├── Do I need "are these two connected" as edges arrive?   → UNION-FIND
    └── Do I need O(1) insert/remove given a node?             → DOUBLY LINKED LIST
```

### The four comparisons you'll actually be asked
| Question | Answer |
|---|---|
| **Array vs linked list** | Array: O(1) access, cache-friendly, O(n) insert in the middle. List: O(1) insert *given the node*, O(n) access, pointer overhead. In Python, prefer `list`/`deque` in real code. |
| **Hash map vs BST** | Hash: O(1) exact lookup, unordered, O(n) worst. BST: O(log n) but **ordered** — ranges, successors, sorted traversal. |
| **Heap vs sorted array** | Heap: O(n) to build, O(log n) insert, but only the extreme is accessible and it is *not* sorted. Sorted array: O(n log n) to build, O(log n) search, O(n) insert. |
| **BFS vs DFS** | BFS: shortest path (unweighted), level order, O(width) space. DFS: all paths, cycles, topo sort, O(height) space, easier recursively. |

---

# 3. Complexity master cheat sheet

### Data structures
| Structure | Access | Search | Insert | Delete | Space |
|---|---|---|---|---|---|
| Array / list | **O(1)** | O(n) | O(n) / O(1) end | O(n) / O(1) end | O(n) |
| Linked list | O(n) | O(n) | **O(1)*** | **O(1)*** | O(n) |
| Stack / queue (deque) | O(n) | O(n) | **O(1)** | **O(1)** | O(n) |
| Hash table | – | **O(1)** avg, O(n) worst | O(1) avg | O(1) avg | O(n) |
| BST (balanced) | O(log n) | O(log n) | O(log n) | O(log n) | O(n) |
| BST (skewed) | O(n) | O(n) | O(n) | O(n) | O(n) |
| Heap | O(1) min/max | O(n) | O(log n) | O(log n) | O(n) |
| Trie | – | O(L) | O(L) | O(L) | O(chars) |
| Union-Find | – | O(α)≈O(1) | O(α) | – | O(n) |

\* given the node / at the head.

### Algorithms
| Algorithm | Time | Space |
|---|---|---|
| Binary search | O(log n) | O(1) |
| Merge / heap sort | O(n log n) | O(n) / O(1) |
| Quicksort | O(n log n) avg, O(n²) worst | O(log n) |
| Timsort (Python) | O(n log n), **O(n) if nearly sorted** | O(n) |
| Quickselect (kth) | O(n) avg | O(1) |
| BFS / DFS | O(V + E) | O(V) |
| Topological sort | O(V + E) | O(V) |
| Dijkstra (heap) | O((V+E) log V) | O(V) |
| Bellman–Ford | O(V·E) | O(V) |
| Floyd–Warshall | O(V³) | O(V²) |
| Kruskal / Prim | O(E log E) / O(E log V) | O(V) |
| Subsets / permutations | O(2ⁿ·n) / O(n!·n) | O(n) |
| Typical 1-D / 2-D DP | O(n) / O(n·m) | O(n) / O(n·m) |

### Constraints → target complexity
| n | Aim for |
|---|---|
| ≤ 10 | O(n!) |
| ≤ 20 | O(2ⁿ) |
| ≤ 100 | O(n³) |
| ≤ 1,000 | O(n²) |
| ≤ 10⁵ | **O(n log n)** |
| ≤ 10⁶ | **O(n)** |
| ≥ 10⁹ | O(log n) / O(1) |

---

# 4. 🔥 How to run the 45-minute interview

Being good at DSA and being good at DSA *interviews* are different skills. The second one is
mostly process, and process is learnable.

**Minutes 0–5 — Understand. Do not start coding.**
- Restate the problem in your own words. Get confirmation.
- Ask about: input size (**this tells you the target complexity**), duplicates, negatives,
  empty input, sortedness, value ranges, memory limits.
- Work through one example by hand, then one edge case.

**Minutes 5–12 — Approach. Talk before typing.**
- **State the brute force and its complexity.** Always. "The naive approach is to check every
  pair, O(n²) time, O(1) space." This establishes a baseline and buys thinking time.
- Say what's wasteful about it. *"I'm re-scanning what I've already seen."*
- Propose the improvement and **name the technique**: *"If I store what I've seen in a hash
  map, each lookup is O(1) and this becomes a single pass, O(n) time and O(n) space."*
- Check the constraints support it, then **get agreement before coding**.

**Minutes 12–32 — Code.**
- Narrate briefly, don't monologue. Meaningful names. Handle edge cases explicitly.
- If you get stuck, say what you're stuck on — silence is the only real failure mode.

**Minutes 32–40 — Verify.**
- **Dry-run your own code on the example, out loud, line by line.** Interviewers weight this
  heavily; finding your own bug scores better than not having one.
- Test: empty, single element, all-duplicates, negatives, max size.
- State final time **and space** complexity (remember recursion stack space).

**Minutes 40–45 — Extend.**
- Offer improvements: *"If this were called repeatedly I'd precompute…"*, *"If the input
  didn't fit in memory I'd stream it / shard it."*
- Ask a question about the team. Yes, it counts.

---

# 5. Common follow-ups and the answers they want

| Follow-up | What to say |
|---|---|
| "Can you do better on space?" | in-place two pointers, rolling DP variables, bit tricks |
| "What if the input doesn't fit in memory?" | streaming/generators, external merge sort, chunking, sharding |
| "What if it's called a million times?" | precompute/index, cache results (LRU), amortise the setup |
| "What if the data is sorted?" | binary search / two pointers, drop the hash map |
| "What if there are duplicates?" | say how your answer changes; usually a `Counter` instead of a set |
| "Make it thread-safe / concurrent" | locks vs partitioning by key; immutable data; in Python mention the GIL |
| "What's the worst case?" | for hash maps: collisions → O(n); for quicksort: bad pivots → O(n²) |
| "Can you do it in one pass?" | usually yes, with a hash map or two pointers |
| "How would you test this?" | happy path, empty, single, duplicates, max size, property-based tests |

---

# 6. Red flags to avoid

- **Coding before agreeing on an approach.** The single biggest killer.
- Going silent for more than ~20 seconds.
- Not asking about input size, then producing an O(n²) answer for n = 10⁵.
- Saying "O(1) space" about a recursive solution (the call stack is O(depth)).
- `x in some_list` inside a loop — an instant "doesn't know their complexities" signal.
- Using `list.pop(0)` for BFS.
- Forgetting `path.pop()` in backtracking.
- Not testing the empty input.
- Claiming a greedy solution without justifying why greedy is safe.
- Memorised code with no ability to explain it. They *will* probe.

---

# 7. The SRE angle 🔥

You're interviewing for SRE roles, so connect algorithms to systems whenever you can — it's a
differentiator most candidates don't have.

| DSA concept | The systems version |
|---|---|
| Topological sort | service dependency / deploy ordering — **what your deployment agent does** |
| Cycle detection | circular dependency between microservices or Terraform modules |
| Graph connectivity / DSU | network partitions, blast radius, cluster membership |
| Dijkstra | latency-based routing, cheapest path across regions |
| LRU cache (hash + DLL) | cache eviction — CDN, Redis, page cache |
| Heap / priority queue | task scheduling, alert prioritisation, rate limiter queues |
| Binary search on the answer | capacity planning — smallest instance size meeting an SLO |
| Sliding window | rate limiting, p99 over a rolling time window, alert dedup |
| Consistent hashing | shard/partition assignment, minimal reshuffling on scale events |
| Bloom filter | cheap "definitely not present" pre-check before an expensive lookup |
| Trie / radix tree | IP routing tables, `etcd` key prefixes |
| B-tree | database and filesystem indexes — *why indexes aren't binary trees* |
| Merge sort (external) | sorting logs larger than RAM |
| Timsort | why sorting mostly-sorted log data is nearly O(n) |

Worth knowing well enough to mention by name: **consistent hashing**, **Bloom filters**,
**rate limiters** (token bucket, leaky bucket, sliding window log/counter) and **LRU/LFU
eviction**. They straddle DSA and system design and come up constantly in SRE loops.
