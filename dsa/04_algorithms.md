# 04 — Algorithms

Sorting · Searching · Two pointers · Sliding window · Recursion & backtracking ·
Divide & conquer · Greedy · Dynamic programming · Bit manipulation · Maths

---

# 1. 🔥 Sorting

You will rarely implement a sort in an interview, but you **will** be asked to compare them.

| Algorithm | Best | Average | Worst | Space | Stable? | How it works |
|---|---|---|---|---|---|---|
| Bubble | O(n) | O(n²) | O(n²) | O(1) | ✅ | repeatedly swap adjacent out-of-order pairs |
| Selection | O(n²) | O(n²) | O(n²) | O(1) | ✗ | repeatedly pick the min, put it at the front |
| Insertion | **O(n)** | O(n²) | O(n²) | O(1) | ✅ | insert each element into the sorted prefix |
| **Merge** | O(n log n) | **O(n log n)** | **O(n log n)** | **O(n)** | ✅ | split in half, sort each, merge |
| **Quick** | O(n log n) | **O(n log n)** | **O(n²)** | O(log n) | ✗ | partition around a pivot, recurse both sides |
| **Heap** | O(n log n) | O(n log n) | **O(n log n)** | **O(1)** | ✗ | build a heap, pop the max n times |
| Counting | O(n+k) | O(n+k) | O(n+k) | O(k) | ✅ | count occurrences of each value |
| Radix | O(d(n+k)) | O(d(n+k)) | O(d(n+k)) | O(n+k) | ✅ | sort digit by digit with counting sort |
| Bucket | O(n+k) | O(n+k) | O(n²) | O(n) | ✅ | scatter into buckets, sort each, concatenate |

**Stability** = equal elements keep their original relative order. It matters when you sort by
one key after already sorting by another (sort by salary, then stably by department → grouped
by department, salary order preserved within). `sorted()` in Python **is stable**.

### The three answers to memorise
- **Merge sort:** guaranteed O(n log n), stable, but needs O(n) extra space. Used for
  linked lists (no random access needed) and **external sorting** of data too big for RAM.
- **Quicksort:** fastest in practice (great cache behaviour, in-place), but O(n²) if pivots are
  bad — fixed with random or median-of-three pivot selection.
- **Heapsort:** guaranteed O(n log n) *and* O(1) space, but poor cache locality and unstable,
  so it's usually slower than quicksort in practice.
  *Mechanically:* `heapify` the array into a **max**-heap in O(n), then repeatedly swap the root
  with the last element, shrink the heap by one, and sift down — the sorted tail grows from the
  right. It reuses the exact `sift_down` you write in Block 10, which is why it's scheduled there.

**The O(n) sorts and their price:** counting, radix and bucket sort beat O(n log n) only by
*not comparing* — they exploit the structure of the keys. Counting sort needs a small integer
range k (it allocates an array of size k); radix needs fixed-width keys; bucket sort needs
values spread roughly uniformly, or it degrades to O(n²). The O(n log n) comparison lower
bound is not violated — these simply aren't comparison sorts. Say that if asked "can you sort
faster than n log n?".

### 🔥 Python's `sorted()` is Timsort
A hybrid of **merge sort + insertion sort**. It finds already-sorted "runs" in the data,
extends short ones with insertion sort, and merges them. **O(n) on already-sorted input**,
O(n log n) worst case, stable. Real data is often partially sorted, which is why it wins.
Saying "Python uses Timsort, a hybrid merge/insertion sort that exploits existing runs" is a
strong, cheap signal in an interview.

```python
sorted(a)                                   # new list, stable, O(n log n)
a.sort()                                    # in place
sorted(people, key=lambda p: (p.dept, -p.salary))   # multi-key, desc on the second
sorted(words, key=len, reverse=True)
```

### When to sort at all
Sorting costs O(n log n) — worth it when it makes the *rest* O(n): two pointers, greedy
interval scheduling, deduplication, grouping. **Not** worth it if a hash map solves it in O(n).
> *"Should I sort?"* — only if you need **order**, or sorting unlocks two pointers/greedy.
> If you just need lookups or counts, hashing is strictly better.

### Quickselect — top-k in O(n) average
Quicksort's partition step, but recursing into only **one** side. Finds the kth smallest in
O(n) average (O(n²) worst). The alternative to a heap for "kth largest" — mention both, and
note the heap gives O(n log k) with better worst-case behaviour.

---

# 2. 🔥 Binary Search

### The template — write it the same way every time
```python
def binary_search(a, target):
    lo, hi = 0, len(a) - 1
    while lo <= hi:                       # <= because lo == hi is still a valid candidate
        mid = lo + (hi - lo) // 2         # avoids overflow in other languages; habit
        if a[mid] == target: return mid
        if a[mid] < target:  lo = mid + 1
        else:                hi = mid - 1
    return -1
```
O(log n) time, O(1) space. **Requires sorted input.**

The off-by-one bugs all come from mixing conventions. Pick `lo <= hi` with `mid ± 1` and never
deviate. For "leftmost/rightmost occurrence", use the half-open form or just use `bisect`:
```python
import bisect
bisect.bisect_left(a, x)     # first index where x could be inserted (leftmost)
bisect.bisect_right(a, x)    # last such index
```

### 🔥 Binary search on the ANSWER — the version that catches people out
When the problem says *"find the minimum X such that a condition holds"* and the condition is
**monotonic** (false, false, …, false, true, true, …), you binary search the *answer space*,
not an array.

```python
def min_feasible(lo, hi, feasible):
    while lo < hi:
        mid = (lo + hi) // 2
        if feasible(mid):  hi = mid       # mid works — try smaller
        else:              lo = mid + 1   # mid too small
    return lo
```
Classic problems: *Koko Eating Bananas* (min eating speed), *Capacity to Ship Packages in D
Days*, *Split Array Largest Sum*, *Minimum Time to Complete Trips*.

**This is capacity planning.** "What's the smallest instance size that keeps p99 under 200 ms?"
is literally this algorithm. Great thing to say in an SRE interview.

### Recognise it
- Input is **sorted** (or rotated-sorted).
- "Find the minimum/maximum value such that…"
- Constraints show n up to 10⁹ but you must be fast → answer is O(log n) or O(n log n).
- A monotonic predicate exists: once true, always true.

---

# 3. Two Pointers

Two indices moving over the data, replacing a nested loop. **O(n) time, O(1) space.**

**Variant A — opposite ends (needs sorted input):**
```python
l, r = 0, len(a) - 1
while l < r:
    s = a[l] + a[r]
    if s == target: return (l, r)
    if s < target:  l += 1        # need bigger → move left pointer right
    else:           r -= 1        # need smaller
```
Used for: two-sum on sorted input, 3Sum (fix one, two-point the rest), container with most
water, palindrome checks, reversing in place.

**Variant B — slow/fast from the same end:** in-place removal/dedup, linked-list cycle
detection, moving zeroes.

**Recognise it:** sorted array + "find a pair/triplet", or "do it in O(1) extra space",
or you're about to write a nested loop over a sorted array.

---

# 4. Sliding Window

A two-pointer specialisation for **contiguous** subarrays/substrings. Each element enters and
leaves the window once → **O(n)**.

**Fixed size k:**
```python
window_sum = sum(a[:k])
best = window_sum
for i in range(k, len(a)):
    window_sum += a[i] - a[i - k]     # add the new, drop the old
    best = max(best, window_sum)
```

**Variable size — the template worth memorising:**
```python
from collections import defaultdict

def longest_valid(s):
    count, left, best = defaultdict(int), 0, 0
    for right, ch in enumerate(s):
        count[ch] += 1                       # 1. expand
        while INVALID(count):                # 2. shrink until valid again
            count[s[left]] -= 1
            if count[s[left]] == 0: del count[s[left]]
            left += 1
        best = max(best, right - left + 1)   # 3. record
    return best
```

**Recognise it:** "longest/shortest/maximum **contiguous** subarray or substring such that…".
The word *contiguous* (or *substring*, as opposed to *subsequence*) is the tell.
Non-contiguous → that's usually DP, not a window.

---

# 5. Recursion & Backtracking

### Recursion checklist
1. **Base case** — when do I stop?
2. **Recursive case** — how do I shrink the problem?
3. **Combine** — what do I do with the sub-answer?
4. Trust the recursion. Don't trace the whole tree in your head; assume the sub-call is correct.

Cost: O(depth) stack space. Python's limit is ~1000 frames — if the input could be deeper,
convert to an explicit stack.

### 🔥 Backtracking — one template for a whole problem family
Build a candidate incrementally; when it can't lead to a solution, undo the last choice and try
the next ("choose → explore → **un-choose**").

```python
def backtrack(path, choices, res):
    if is_solution(path):
        res.append(path[:])            # ⚠️ COPY — path keeps mutating
        return
    for i, choice in enumerate(choices):
        if not is_valid(choice, path):
            continue                   # PRUNE — this is what makes it tractable
        path.append(choice)            # choose
        backtrack(path, next_choices(choices, i), res)   # explore
        path.pop()                     # UN-CHOOSE ← forgetting this is THE classic bug
```

Complexity is exponential by nature: subsets O(2ⁿ·n), permutations O(n!·n). That's expected —
constraints will be small (n ≤ 20). **Pruning** is where you win.

**Recognise it:** "find **all** combinations/permutations/subsets/partitions", "generate every
valid X", constraint puzzles (N-Queens, Sudoku), word search in a grid.

**Subsets vs permutations vs combinations:**
- Subsets → at each index, take it or skip it (2ⁿ).
- Permutations → order matters, track which items are used (n!).
- Combinations → order doesn't matter, only recurse forward from index `i` (avoids duplicates).

---

# 6. Divide & Conquer

Split into independent subproblems, solve recursively, combine. Merge sort, quicksort, binary
search, Quickselect, "maximum subarray" (D&C version), fast exponentiation.

Distinguish it from DP: **D&C subproblems don't overlap; DP's do** (which is why DP memoises
and D&C doesn't need to).

---

# 7. Greedy

Take the locally best option at each step and never reconsider.

**Fast (usually O(n log n) because you sort first), but only correct when the problem has the
right structure** — a "greedy choice property" (a local optimum is part of a global optimum)
and "optimal substructure". The interviewer will ask you to **justify** why greedy is safe here.
If you can't, it's a DP problem.

**Classic greedy problems:** interval scheduling (sort by *end* time), merge intervals (sort by
*start*), Jump Game, Gas Station, Huffman coding, Dijkstra and Prim/Kruskal (greedy at heart),
coin change **with canonical coin systems** (greedy works for ₹/$ denominations, but **fails**
for arbitrary sets like {1, 3, 4} making 6 — greedy gives 4+1+1, optimal is 3+3. Use that
example; it's the standard "when does greedy break" answer).

**Greedy vs DP:** greedy commits and never revisits; DP explores all choices but caches. Try
greedy, find a counterexample, and if you find one — switch to DP.

---

# 8. 🔥 Dynamic Programming

### What it is
Solve a problem by combining answers to overlapping subproblems, **computing each one once**.
Two prerequisites: **optimal substructure** (the optimal answer is built from optimal
sub-answers) and **overlapping subproblems** (the same sub-answer is needed repeatedly).

### The method — always these three steps, in this order
Everyone who "can't do DP" skipped step 1.

**Step 1 — plain recursion (brute force).** Get it correct, ignore speed.
```python
def rob(i):                                   # House Robber
    if i >= len(nums): return 0
    return max(nums[i] + rob(i + 2), rob(i + 1))   # take it, or skip it
```
**Step 2 — memoise (top-down).** One decorator turns O(2ⁿ) into O(n).
```python
from functools import lru_cache
@lru_cache(maxsize=None)
def rob(i): ...
```
**Step 3 — tabulate (bottom-up), then optimise space.**
```python
prev = curr = 0
for n in nums:
    prev, curr = curr, max(curr, prev + n)    # O(n) time, O(1) space
return curr
```

### Designing the state — the actual skill
Ask three questions:
1. **What does `dp[i]` mean?** Write it as a full English sentence. *"dp[i] = the max money
   robbable from the first i houses."* If you can't write that sentence, you don't have a
   solution yet.
2. **What's the recurrence?** How does `dp[i]` follow from smaller states?
3. **What are the base cases**, and what's the answer — `dp[n]`, or `max(dp)`?

### The families worth recognising
| Family | Signal | Examples |
|---|---|---|
| **1-D linear** | decisions along a sequence | Climbing Stairs, House Robber, Decode Ways |
| **Kadane / running** | best contiguous run | Maximum Subarray, Max Product Subarray |
| **Knapsack (0/1)** | pick items under a capacity | Partition Equal Subset Sum, Target Sum |
| **Unbounded knapsack** | items reusable | Coin Change, Combination Sum IV |
| **Two sequences (2-D)** | compare/align two strings | LCS, Edit Distance, Distinct Subsequences |
| **Grid** | paths through a matrix | Unique Paths, Minimum Path Sum |
| **Interval** | merge/split ranges | Burst Balloons, Matrix Chain Multiplication |
| **Subsequence** | non-contiguous ordering | Longest Increasing Subsequence |
| **Bitmask** | n ≤ 20, subsets as state | Travelling Salesman |

### Recognise it
- "How many **ways**…", "**minimum/maximum** cost to…", "is it **possible** to reach…"
- Your recursion recomputes the same arguments (draw two levels of the tree — you'll see it).
- Choices at each step, with future choices depending on earlier ones.
- **Contiguous → often sliding window. Non-contiguous with choices → often DP.**

**Memoisation vs tabulation:** top-down is easier to write (just add `@lru_cache` to your
recursion) and only computes states you actually need; bottom-up avoids recursion depth limits
and allows space optimisation. Say both, then pick.

---

# 9. Bit Manipulation

| Op | Meaning | Use |
|---|---|---|
| `x & 1` | last bit | odd/even check |
| `x >> 1` / `x << 1` | divide / multiply by 2 | fast arithmetic |
| `x & (x - 1)` | clears the lowest set bit | count set bits (Brian Kernighan) |
| `x & -x` | isolates the lowest set bit | Fenwick trees |
| `a ^ b` | XOR | **`x ^ x == 0`, `x ^ 0 == x`** |
| `x & (1 << i)` | test bit i | bitmask/subset state |
| `x \| (1 << i)` | set bit i | build a subset mask |

**The XOR trick** is the one that shows up most: XOR of all elements cancels every pair, so
"find the single number that appears once while all others appear twice" is O(n) time, O(1)
space. Also: swap without a temp, find a missing number.
Python: `bin(x)`, `x.bit_count()` (3.10+), and ints are arbitrary precision (no overflow —
worth mentioning since it differs from Java/C++).

---

# 10. Maths you actually need

```python
import math
math.gcd(a, b)                      # Euclid: gcd(a,b) = gcd(b, a % b)
lcm = a * b // math.gcd(a, b)

def is_prime(n):                    # O(√n) — check only up to the square root
    if n < 2: return False
    return all(n % i for i in range(2, int(n**0.5) + 1))

def sieve(n):                       # all primes up to n, O(n log log n)
    is_p = [True] * (n + 1)
    is_p[0] = is_p[1] = False
    for i in range(2, int(n**0.5) + 1):
        if is_p[i]:
            for j in range(i*i, n + 1, i):
                is_p[j] = False
    return [i for i, p in enumerate(is_p) if p]

pow(base, exp, mod)                 # fast modular exponentiation, O(log exp)
```
Also know: why `%` on negatives differs between Python and C (Python follows the divisor's
sign), and that `10**9 + 7` is the standard modulus in "answer may be large" problems.

---

# 11. Technique selection — the short version

| Signal in the problem | Reach for |
|---|---|
| sorted array, find a pair | two pointers |
| longest/shortest **contiguous** run | sliding window |
| "have I seen it", counts, grouping | hash map / set |
| next greater/smaller, nesting, matching | stack (monotonic) |
| repeated min/max, "top k" | heap |
| sorted input, or "min X such that…" | binary search (incl. on the answer) |
| all combinations/permutations | backtracking |
| count ways / min cost / overlapping subproblems | DP |
| connectivity, dependencies, grids | graph (BFS/DFS/topo/DSU) |
| range sums on a static array | prefix sums |
| locally-optimal choice provably safe | greedy |
