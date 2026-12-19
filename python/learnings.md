# My Python Learnings

A running log of what I learn each day. One section per day.
The actual code for each day lives in `NN_day.py` inside that tier's folder; this file is
the *theory*, in my own words.

> Same structure as `../../bash_scripting/learnings.md`. Day 0 below is the foundations primer —
> everything worth knowing *before* Day 1.

**Rule:** if I can't explain it here without looking it up, I haven't learned it yet.

---

## Day 0 — Foundations (read before Day 1)

The goal of Day 0 is the **mental model** and the **vocabulary**, plus a working environment.
Coming from bash, four things are genuinely different, and misunderstanding them causes most
early Python bugs.

### 1. What Python actually is

| Term | What it is |
|---|---|
| **Python** | The language (the rules/grammar). |
| **CPython** | The standard *implementation* — the `python3` binary you run. |
| **Interpreter** | The program that reads your `.py` file and executes it. |
| **REPL** | The interactive prompt you get by typing `python3`. Great for experiments. |
| **Module** | Any `.py` file. |
| **Package** | A directory of modules. |

Three ways to run code, all useful:
```bash
python3                 # REPL — try one-liners, inspect objects
python3 myscript.py     # run a file
python3 -c "print(1+1)" # one-off, like bash -c
```

**vs bash:** bash *orchestrates other programs* (grep, awk, sed). Python *is* the program —
the logic lives inside one process instead of being piped between five. That's why Python
wins the moment you need data structures, and bash wins when you're just gluing commands.

### 2. 🔥 Names are references, not boxes

This is the single most important idea in the language.

In bash, `x=5` puts the text `5` in a variable. In Python, `x = 5` makes the **name** `x`
point at an **object**. Assignment never copies — it re-points a label.

```python
a = [1, 2, 3]
b = a          # b is NOT a copy — both names point at the SAME list
b.append(4)
print(a)       # [1, 2, 3, 4]   <- a "changed" without being touched
```

Everything in Python is an object — ints, strings, functions, classes, modules. `id(x)` shows
you the object's identity; `is` compares identity, `==` compares value.

### 3. 🔥 Mutable vs immutable

| Immutable (cannot be changed in place) | Mutable (can) |
|---|---|
| `int`, `float`, `bool`, `str`, `tuple`, `frozenset` | `list`, `dict`, `set`, most objects |

Consequences worth burning in:
- Passing a list into a function lets that function modify your list. Passing an int doesn't.
- `s += "x"` on a string builds a **whole new string** every time → O(n²) in a loop.
  Build a list, then `"".join(parts)`.
- Only immutable (hashable) things can be dict keys or set members. `{[1,2]: "x"}` is an error.
- `def f(x, items=[])` — the default list is created **once**, when the function is defined,
  and then shared by every call. Use `items=None` and create it inside. (Phase 1, Day 6.)

### 4. Dynamically typed, but strongly typed

No `int x;` declarations — a name can point at anything, and types are checked at runtime.
But Python won't silently coerce nonsense: `"5" + 5` is a `TypeError`, unlike bash where
everything is a string. Type *hints* (`def f(n: int) -> str:`) are optional, ignored at
runtime, and checked by `mypy`. They're documentation with a linter attached — use them.

### 5. Indentation IS the syntax

There are no `fi`, `done`, `esac` or `{}`. A block is defined by indentation, and getting it
wrong is a syntax error or, worse, silently different logic. **4 spaces, never tabs.** Let
your editor do it.

### 6. Virtual environments (`venv`) — the bash equivalent doesn't exist

Python projects install libraries *per project*, into a `.venv/` folder, not system-wide.
Reasons: two projects can need different versions of the same library, and `sudo pip install`
can break OS tools that depend on the system Python.

```bash
python3 -m venv .venv          # create (once per project)
source .venv/bin/activate      # activate (EVERY new terminal)
pip install requests           # installs into .venv only
deactivate                     # leave
```
If `which python` doesn't point inside `.venv`, you are not in the venv.

### 7. Style and tooling

PEP 8 is the style guide: `snake_case` for functions/variables, `PascalCase` for classes,
`UPPER_CASE` for constants, 4-space indent, ~88-char lines.

| Tool | Purpose | Bash equivalent |
|---|---|---|
| `ruff` | linter — catches bugs and style issues | `shellcheck` |
| `black` | auto-formatter — ends all formatting arguments | `shfmt` |
| `mypy` | static type checker | (none) |
| `pytest` | test framework | `bats` |

### 8. The Zen

`python3 -c "import this"`. Two lines that actually change how you write code:
*"Explicit is better than implicit"* and *"Errors should never pass silently."*
The Python answer to bash's `2>/dev/null` is: catch the *specific* exception and say
something useful.

### 9. Reading errors

Read a traceback **bottom-up**: the last line is the error type and message, the lines above
are the call chain that got there. `NameError` = typo/undefined. `TypeError` = wrong type.
`AttributeError` = object doesn't have that method. `KeyError`/`IndexError` = missing key/index.
`IndentationError` = spacing. Learn these five and you can debug most of your own code.

### Day 0 checklist
- [ ] `.venv` created and activating cleanly
- [ ] `ruff`, `black`, `mypy`, `pytest`, `ipython` installed in it
- [ ] VS Code Python + Ruff extensions installed, format-on-save on
- [ ] I can explain, out loud, why `b = a` on a list is not a copy

---

## Day 1 — <topic>

**What I learned:**

**Gotcha I hit:**

**Idiom worth remembering:**

<!--
Template — copy this block for each new day:

## Day N — <topic>

**What I learned:**

**Gotcha I hit:**

**Idiom worth remembering:**

**Interview-style follow-up I got asked:**
-->
