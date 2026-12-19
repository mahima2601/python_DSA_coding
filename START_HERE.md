# START HERE

You want to learn DSA from scratch. This page is the first two weeks, concretely.
Everything else in this repo is reference; this is the order of operations.

---

## Step 1 — Set up (today, 30 minutes)

```bash
cd /Users/admin/Documents/study/python_coding
python3 -m venv .venv
source .venv/bin/activate            # every new terminal
pip install --upgrade pip
pip install ruff black mypy pytest ipython
which python                         # must print a path inside .venv
```

Make a LeetCode account (free tier is enough). Bookmark neetcode.io — its problems are
already grouped by the same patterns this repo uses.

---

## Step 2 — The Python readiness gate (today, 20 minutes)

DSA is written *in* Python. If you're still thinking about syntax, you'll blame yourself for
being bad at algorithms when you're actually just fighting the language.

**Open a blank file. Write each of these from memory, no Google. Time yourself: 20 minutes.**

| # | Task | If you can't → do this Python day |
|---|---|---|
| 1 | From a list of 20 numbers: print the first 5, last 5, every 2nd, and it reversed — using slicing only | [Day 4](python/python-daily-practice.md) |
| 2 | A list comprehension giving the squares of the even numbers 1–20 | Day 5 |
| 3 | Explain why `b = a; b.append(4)` changes `a`, and what `def f(x, items=[])` does wrong | **Day 6** ⚠️ |
| 4 | Count word frequency in a sentence three ways: manual `if`, `dict.get`, `Counter` | **Day 8** ⚠️ |
| 5 | Dedupe a list *while preserving order* | Day 9 |
| 6 | Sort a list of dicts by `dept` ascending **and** `salary` descending, in one `sorted()` | **Day 10** ⚠️ |
| 7 | Zip two lists into a dict, and print `1. web01 -> 10.0.0.1` with `enumerate` | Day 11 |
| 8 | A generator that yields only the ERROR lines of a file — and why it uses less memory | Day 33 |
| 9 | Use `defaultdict(list)`, `deque.popleft()`, `heapq` (min **and** the max trick), `bisect`, `@lru_cache` | **Day 37** ⚠️ |
| 10 | Build a 2-D grid correctly, and say why `[[0]*c]*r` is a bug | Day 6 |

**Scoring:**
- **8–10 correct** → skip the sprint. Go straight to Step 3.
- **5–7** → do only the specific days you failed. One or two evenings.
- **0–4** → do Python Days 1–12 properly (~2 weeks), plus Days 33 and 37. It will feel like a
  detour. It isn't — you'd otherwise pay that cost on every single DSA problem for four months.

The ⚠️ rows are non-negotiable regardless of score. Dicts, sorting-with-key, mutability and
the `collections`/`heapq` toolkit *are* DSA in Python.

---

## Step 3 — DSA Block 0: Foundations (your first 6 days)

📖 Read: [dsa/00_foundations.md](dsa/00_foundations.md)
📝 Questions: [dsa/dsa-daily-practice.md](dsa/dsa-daily-practice.md), Days 1–6
💾 Code goes in: `dsa/solutions/b00_foundations/`

| Day | What you do |
|---|---|
| **1** | Big-O properly. State time **and** space complexity for 10 given snippets. |
| **2** | Draw contiguous vs linked memory on paper. Write why `a[i]` is O(1) for one, O(n) for the other. |
| **3** | 🔥 **Measure Python's cost model yourself** — `x in list` vs `x in set`, `s += c` vs `join`, `pop(0)` vs `popleft()`. Write down the ratios. |
| **4** | Recursion: 5 functions, each with base case, recursive case and stack depth. Trigger a `RecursionError` on purpose. |
| **5** | Time naive `fib(35)`, add `@lru_cache`, time again. That's DP in miniature. |
| **6** | Build your toolkit file: `deque`, `heapq`, `defaultdict`, `Counter`, `bisect`, `sorted(key=)`, 2-D grid init. |

**Do not skip Day 3.** Measuring it yourself is what turns the cost table from something you
read into something you believe — and it prevents the three bugs that silently make solutions
quadratic.

---

## Step 4 — Then Block 1, and keep going

After Block 0 the order is fixed and each block builds on the last:

**B1** Arrays & Prefix Sums → **B2 Hash Tables** 🔥 → **B3** Two Pointers → **B4** Sliding Window →
**B5** Stacks → **B6** Queues → **B7** Linked Lists → **B8** Binary Search → **B9** Sorting →
**B10** Heaps → **B11** Trees & BSTs → **B12** Tries → **B13 Graphs** 🔥 → **B14** Backtracking →
**B15** Greedy → **B16** DP → **B17** Bits & Maths

Block 2 (hash tables) is the highest value per hour in the whole plan. Block 13 (graphs) is the
highest value for an SRE role specifically.

---

## The loop, every single day

**Theory / 🔨 implement day:**
1. Read the section. 2. Implement the structure from scratch, no library.
3. Write its complexity table from memory, then check it.
4. Say out loud: when would I use this, and when would I *not*?

**💻 problem day:**
1. Restate the problem; write your own example.
2. **Brute force out loud first, with its complexity.** Always. This is scored in real interviews.
3. 25-minute timer. Stuck at 25? Read the *editorial idea only* — one sentence, never the code —
   then close it and write it yourself.
4. Test: empty, single element, all-same, duplicates, negatives, max size.
5. State time **and** space complexity before looking at anyone's solution.
6. Log it in [dsa/mistakes.md](dsa/mistakes.md).
7. **Paste it to me** — I'll review it, show the idiomatic version, and ask the follow-up an
   interviewer would.

**Weekly:** re-solve every ⭐ problem from 7 days ago, from a blank file. This one habit is the
difference between "I've seen this" and "I can do this".

---

## Rules

- One day at a time. Blocks build on each other.
- Never copy code you don't understand. If you did, delete it and retype it from memory.
- A day taking three days is fine. Days are units of *concept*, not of time.
- Watching solution videos is not studying. Writing code is studying.
- Track progress in the checkboxes at the bottom of
  [dsa/dsa-daily-practice.md](dsa/dsa-daily-practice.md).

---

**Right now:** Step 1, then Step 2. Paste me your readiness-gate answers and I'll tell you
honestly whether to sprint or skip.
