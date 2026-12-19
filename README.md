# Python + DSA — Learning Roadmap

> 👉 **New here, or wondering what to do today? Open [START_HERE.md](START_HERE.md).**
> This file is the full plan; that one is the first two weeks, step by step.

**Owner:** Mahima
**Starting point:** basic Python known; strong bash/DevOps background (see `../bash_scripting`)
**Goals (all three):** DSA for interviews · SRE automation in Python · backend engineering

---

## 🔥 Choose your track

You said DSA is the focus and you already know basic Python. So take **Track B**.

### Track A — Python first, DSA after (the original plan)
60 days of Python, then ~150 days of DSA. Safest, slowest to reach DSA.

### Track B — DSA-focused ✅ recommended for you
A short Python sprint covering **only** what DSA needs, then straight into DSA, with the
remaining Python tiers running alongside.

| Stage | What | Days |
|---|---|---|
| **1. Python sprint** | [python/python-daily-practice.md](python/python-daily-practice.md) Days **1–12**, plus Days **33** (generators) and **37** (`deque`, `defaultdict`, `Counter`, `heapq`, `bisect`, `lru_cache`) | ~14 |
| **2. DSA main phase** | [dsa/dsa-roadmap.md](dsa/dsa-roadmap.md), Blocks 0–18 | the focus |
| **3. Python, in parallel** | 2 days/week on Tiers 2, 4 and 5 while DSA runs on the other days | ongoing |

**Why the sprint isn't skippable:** DSA in Python *is* lists, dicts, sets, comprehensions,
sorting-with-key, `deque`, `Counter` and `heapq`. Twelve days now saves you fighting syntax
during every problem for the next four months. If you already know Days 1–12 cold, do them as
a single speed-run in 2–3 days and move on — but Day 6 (mutability/references) and Days 8–10
(dicts, sets, sorting) are load-bearing, don't skim those.

**Don't drop Python entirely.** Tier 4 (SRE Python) and Tier 5 (backend) are your *job*
skills — DSA only gets you through the coding round. Two days a week keeps them moving.

---

## Phase 2 — DSA, in detail

This is now a proper course on the structures themselves, not just a problem list.
Every structure gets: **what it is → how it works internally → complexity → Python →
when to use → when NOT to use → interview questions.**

| File | Covers |
|---|---|
| [dsa/00_foundations.md](dsa/00_foundations.md) | ADT vs data structure, contiguous vs linked memory, Big-O, amortised analysis, Python's cost model, **constraints→complexity** |
| [dsa/01_linear_structures.md](dsa/01_linear_structures.md) | arrays, strings, linked lists, stacks, queues/deques, **hash tables (deep)** |
| [dsa/02_trees_and_heaps.md](dsa/02_trees_and_heaps.md) | trees, traversals, BST, AVL/Red-Black/**B-trees**, **heaps**, tries, segment/Fenwick trees |
| [dsa/03_graphs.md](dsa/03_graphs.md) | representations, BFS/DFS, cycle detection, **topological sort**, union-find, Dijkstra/Bellman-Ford/Floyd-Warshall, MST |
| [dsa/04_algorithms.md](dsa/04_algorithms.md) | all the sorts + Timsort, binary search (**incl. on the answer**), two pointers, sliding window, backtracking, greedy, **DP**, bit tricks, maths |
| [dsa/05_when_to_use_what.md](dsa/05_when_to_use_what.md) | signal→technique table, **structure decision tree**, complexity cheat sheets, the 45-minute interview script, the SRE angle |
| [dsa/dsa-daily-practice.md](dsa/dsa-daily-practice.md) | 🔥 **the question bank** — 155 numbered days, ~190 questions: concept questions (🧠), from-scratch implementations (🔨) and coding problems (💻), across every structure and algorithm |
| [dsa/dsa-roadmap.md](dsa/dsa-roadmap.md) | the day-by-day schedule: 18 blocks, theory + problems interleaved |
| [dsa/mistakes.md](dsa/mistakes.md) | your own log — the highest-value file in the repo |

**The rule that makes this stick:** for every structure, **implement it from scratch before
solving problems with it**. There's a from-scratch checklist at the bottom of the roadmap —
hash map with collision handling, heap with sift-down, BST delete, union-find, Dijkstra, LRU
cache. You do not understand a heap until you've written `sift_down` yourself.

---

## Phase 1 — Python (60 days, 5 tiers)

Questions: **[python/python-daily-practice.md](python/python-daily-practice.md)** · Your notes: **[python/learnings.md](python/learnings.md)**

| Tier | Days | Focus | Track B timing |
|------|------|-------|----------------|
| 1 | 1–12 | Core language & data model | **sprint, do first** |
| 2 | 13–25 | Functions, exceptions, files, JSON/CSV/YAML, modules, venv | in parallel |
| 3 | 26–38 | OOP, dataclasses, generators, context managers, decorators, typing | **Days 33 & 37 in the sprint**; rest in parallel |
| 4 | 39–50 | SRE Python — subprocess, argparse, logging, requests, regex, concurrency, pytest | in parallel |
| 5 | 51–60 | Backend — packaging, SQL, SQLAlchemy, FastAPI, async, Docker, capstone | after DSA blocks 0–8 |

Tier 5 ends by rebuilding a slice of your **deployment agent** properly (CLI + API + config +
logging + tests + Docker). Tier 4 Day 40 is *"rewrite one of your bash scripts in Python"*.

---

## The daily loop

**On a Python day:**
1. Read the concept (10–15 min, no bingeing).
2. Attempt the question alone — blank file, no Google on attempt #1. Save as `NN_day.py`.
3. Run it, break it, fix it.
4. `ruff check NN_day.py` · `black NN_day.py` · `mypy` (from Day 36).
5. **Paste it to me** — I review it, show the idiomatic version, and ask an interviewer follow-up.
6. Write it up in `learnings.md`, in your own words. Commit.

**On a DSA day:**
1. If it's a theory day: read the section, implement the structure from scratch, write its
   complexity table from memory.
2. If it's a problem day: restate → **brute force + its complexity, out loud** → 25-min timer →
   code → test edge cases → state time *and* space complexity.
3. Log it in `dsa/mistakes.md`.
4. **Re-solve it from a blank file 7 days later.** This is the step that separates "I've seen
   this" from "I can do this".
5. Paste it to me for review.

---

## Setup (Day 0 — do this first)

```bash
cd /Users/admin/Documents/study/python_coding

python3 -m venv .venv
source .venv/bin/activate          # every new terminal
pip install --upgrade pip
pip install ruff black mypy pytest ipython
which python                       # must point inside .venv
pip freeze > requirements-dev.txt
```

`ruff` is your `shellcheck`; `black` is your `shfmt`; `pytest` is your `bats`.
**Editor:** VS Code + Python + Ruff extensions, format-on-save on.

> You're on **Python 3.14.3** (very new). If a third-party library refuses to install, that's
> why — tell me and we'll pin a version or drop to 3.12.

---

## Repo layout

```
python_coding/
├── START_HERE.md                    <- first two weeks, step by step
├── README.md                        <- this file: the plan and both tracks
│
├── python/
│   ├── python-daily-practice.md     <- 60 Python questions, 5 tiers
│   ├── learnings.md                 <- your Python theory log (Day 0 primer written)
│   └── tier_1.. tier_5/             <- your NN_day.py solutions
│
└── dsa/
    ├── 00_foundations.md            <- complexity & the machine underneath
    ├── 01_linear_structures.md      <- arrays, strings, lists, stacks, queues, hash tables
    ├── 02_trees_and_heaps.md        <- trees, BST, balanced trees, heaps, tries
    ├── 03_graphs.md                 <- traversal, topo sort, union-find, shortest paths, MST
    ├── 04_algorithms.md             <- sorting, searching, backtracking, greedy, DP, bits
    ├── 05_when_to_use_what.md       <- decision guide + interview craft
    ├── dsa-daily-practice.md        <- THE QUESTION BANK: 155 days, ~190 questions
    ├── dsa-roadmap.md               <- the day-by-day schedule
    ├── mistakes.md                  <- your log
    └── solutions/b00.. b17/         <- your solutions, one folder per block
```

**Everything Python is under `python/`, everything DSA under `dsa/`.** The only shared file is
this README.

---

## What "done" looks like

**DSA:** you read an unseen problem, name the pattern within a minute, state the brute force
and its complexity, then reason to the optimal one out loud — and you've implemented every
core structure from scratch at least once.

**Python:** you read any codebase without Googling syntax, rewrite bash scripts as proper CLIs
with argparse + logging + tests, and ship a FastAPI service in a container.

---

## Progress tracker

- [ ] Day 0 — venv + tooling working
- [ ] Python sprint — Tier 1 (Days 1–12) + Days 33, 37
- [ ] DSA Block 0 — Foundations
- [ ] DSA Blocks 1–4 — arrays/strings, **hash tables**, two pointers, sliding window
- [ ] DSA Blocks 5–8 — stacks, queues, linked lists, binary search
- [ ] DSA Blocks 9–12 — sorting, heaps, trees/BSTs, tries
- [ ] DSA Block 13 — **graphs**
- [ ] DSA Blocks 14–17 — backtracking, greedy, **DP**, bits/maths
- [ ] From-scratch implementation checklist complete (see roadmap)
- [ ] 10 timed mock interviews done
- [ ] Python Tier 2 · [ ] Tier 3 · [ ] Tier 4 · [ ] Tier 5 capstone
