# Python — Daily Practice Question Bank

**For:** SRE automation + backend engineering + DSA readiness
**Format:** one question per day, gap-filling → advanced
**Total:** 60 questions
**Assumes:** you already know basic syntax (variables, if, for, def). This is not a beginner course — it's a *make-it-solid* course.

---

## How to use this

1. Do **one question per day**. Don't skip — tiers build on each other.
2. Attempt it fully on your own first. Blank file, no Google on attempt #1.
3. Save as `NN_day.py` in that tier's folder. Run it, break it, fix it.
4. Run `ruff check NN_day.py` and `black NN_day.py` before you call it done.
   From Day 36 also run `mypy NN_day.py`.
5. **Paste your attempt to me** — I'll review it, show the idiomatic version, and ask a
   follow-up the way an interviewer would.
6. Log what you learned in `learnings.md`, then commit.

Solutions are intentionally NOT included. Struggle first, review after. That's where
learning happens.

Each question lists the **concept** it tests and a **hint**.
Questions marked 🔥 are things interviewers genuinely ask.

---

# Tier 1 — Core Language & Data Model (Days 1–12)

*Goal: kill the gaps that bite people who "kind of know Python". By Day 12, lists, dicts,
sets and comprehensions should be automatic — because DSA runs entirely on them.*

**Day 1.** Write a script that greets a user. Take the name from `sys.argv` if given,
otherwise fall back to `input()`. Print with an f-string. Wrap the logic in
`if __name__ == "__main__":`.
*Concept:* script entry point, `sys.argv`, f-strings. *Hint:* `sys.argv[0]` is the script name.

**Day 2.** Take two numbers as arguments and print sum, difference, product, true division,
floor division, modulo and power. If either argument isn't a number, print usage and
`sys.exit(1)`.
*Concept:* `int`/`float`, `/` vs `//`, `%`, `**`, `ValueError`. *Hint:* `try: int(x) except ValueError`.

**Day 3.** Given a sentence, print it in upper/lower/title case, its word count, its reverse,
and whether it's a palindrome ignoring case, spaces and punctuation.
*Concept:* string methods, slicing. *Hint:* `[::-1]`, `.split()`, `.strip()`, `str.isalnum()`.

**Day 4.** Build a list of 20 numbers. Print: the first 5, the last 5, every 2nd element,
the list reversed, and the middle third. Do it all with slicing, no loops.
*Concept:* `start:stop:step`, negative indices. *Hint:* `lst[-5:]`, `lst[::2]`, `lst[::-1]`.

**Day 5.** Produce the squares of 1–20 twice: once with a `for` loop and `append`, once with
a list comprehension. Then filter to just the even squares and sum them — again both ways.
*Concept:* comprehensions vs loops. *Hint:* `[x**2 for x in range(1, 21) if x % 2 == 0]`.

**Day 6.** 🔥 Write `add_item(items)` that appends to a list passed in, and `add_one(n)` that
does `n = n + 1` on an int. Call both and print the caller's variables. Then write
`def bad(x, items=[])` that appends `x` to `items` and call it three times. Explain in
comments *exactly* why each behaves as it does.
*Concept:* names are references, mutable vs immutable, the mutable-default-argument trap.
*Hint:* `id()` is your friend. The fix is `items=None` then `if items is None: items = []`.

**Day 7.** Swap two variables in one line. Unpack a 3-tuple. Use `*rest` unpacking on a
6-element list. Write a function returning three values and unpack them at the call site.
*Concept:* tuples, star unpacking, multiple return. *Hint:* `a, b = b, a`; `first, *mid, last = lst`.

**Day 8.** 🔥 Count word frequency in a sentence three ways: (a) manual `if key in d`,
(b) `dict.get(key, 0)`, (c) `collections.Counter`. Then print the top 3 words.
*Concept:* dicts, `get`, `Counter`. *Hint:* `Counter(words).most_common(3)`. **This is the
single most-used pattern in DSA interviews.**

**Day 9.** Given two lists, find items in both, items only in the first, and all unique items.
Then dedupe a list *while preserving original order*.
*Concept:* set operations. *Hint:* `&`, `-`, `|`; order-preserving dedupe is `list(dict.fromkeys(lst))`.

**Day 10.** 🔥 Given a list of dicts `{"name", "age", "dept", "salary"}`, sort by age; then by
salary descending; then by dept ascending *and* salary descending together.
*Concept:* `sorted(key=...)`, lambda, multi-key sort. *Hint:* `key=lambda e: (e["dept"], -e["salary"])`.

**Day 11.** Given `hosts = [...]` and `ips = [...]`, print `1. web01 -> 10.0.0.1` for each pair.
Then build a `{host: ip}` dict from them. What happens if the lists are different lengths?
Handle it.
*Concept:* `enumerate`, `zip`, `dict(zip(...))`. *Hint:* `zip` stops at the shortest; `itertools.zip_longest` doesn't.

**Day 12.** **Mini-project.** Take a hardcoded multi-line log string (10–15 lines,
`2026-09-08 10:22:01 ERROR web01 connection refused`). Parse it into a list of dicts, count
lines per level, count errors per host, and print a summary table sorted by count descending.
No file I/O yet, no regex — string methods only.
*Concept:* everything in Tier 1. *Hint:* `text.strip().splitlines()`, `line.split(maxsplit=4)`.

---

# Tier 2 — Functions, Errors, Files & Modules (Days 13–25)

*Goal: write code that survives contact with the real world — bad input, missing files,
broken JSON. This is where your bash instincts transfer directly.*

**Day 13.** Write `greet(name, greeting="Hello", *args, **kwargs)` that prints all four
things it received. Call it five different ways, including with `*a_list` and `**a_dict`.
*Concept:* positional, keyword, default, variadic args. *Hint:* args is a tuple, kwargs a dict.

**Day 14.** Write `calculator(a, b, op)` supporting `+ - * /`. Raise `ValueError` for an
unknown op, and let the caller handle division by zero.
*Concept:* `raise`, exception propagation. *Hint:* a dict of `{"+" : operator.add}` beats if/elif.

**Day 15.** Ask the user for an integer. Retry up to 3 times on bad input, then give up with
a non-zero exit. Use `try/except/else/finally` and print something from *every* branch so
you can see the order they run in.
*Concept:* full exception flow. *Hint:* `else` runs only if no exception was raised.

**Day 16.** Define `class ConfigError(Exception)`. Write `validate_config(cfg: dict)` that
raises it with a useful message when a required key is missing or a port isn't 1–65535.
The caller catches it, logs it and exits non-zero.
*Concept:* custom exceptions, exit codes. *Hint:* inherit from `Exception`, not `BaseException`.

**Day 17.** Demonstrate local vs global vs enclosing scope in one file. Then write a counter
function using a closure and `nonlocal`.
*Concept:* LEGB rule, `global`, `nonlocal`. *Hint:* this is the foundation for decorators (Day 35).

**Day 18.** Create a file, write 10 lines to it, read it back line by line, then append 2 more
and re-read. Use `with open(...)` everywhere. Then read it into a list and into one string.
*Concept:* context managers, modes `r`/`w`/`a`, `readlines()` vs iteration. *Hint:* `"w"` truncates — know that before you lose data.

**Day 19.** Given a directory path, list every `.log` file with its name, size in KB and last
modified time (human readable), sorted by size descending.
*Concept:* `pathlib`, `stat()`, `datetime`. *Hint:* `Path(d).glob("*.log")`, `p.stat().st_size`, `datetime.fromtimestamp(p.stat().st_mtime)`.

**Day 20.** Generate a sample log file (100+ lines, mixed levels). Then write a script that
counts ERROR lines, extracts their timestamps, and prints the first and last error time and
the duration between them.
*Concept:* real file parsing. *Hint:* iterate the file object directly — don't `read()` the whole thing.

**Day 21.** Read a JSON config file into a dict, change a value, write it back pretty-printed
with sorted keys. Handle: file missing, file unreadable, invalid JSON — three distinct messages.
*Concept:* `json` module, `JSONDecodeError`. *Hint:* `json.dump(obj, f, indent=2, sort_keys=True)`.

**Day 22.** Given `servers.csv` (`name,env,cpu,mem`), print all prod servers with cpu > 80 and
write those rows to `alerts.csv` with a header.
*Concept:* `csv.DictReader` / `DictWriter`. *Hint:* CSV values are strings — cast before comparing.

**Day 23.** Same task as Day 22, but with a YAML file. Install PyYAML *into your venv*.
*Concept:* venv, `pip`, third-party libraries. *Hint:* always `yaml.safe_load`, never `yaml.load`. Explain why.

**Day 24.** Split Day 22's code into `parsers.py` (functions) and `main.py` (entry point).
Import across files. Add `if __name__ == "__main__":` to both and observe what runs when.
*Concept:* modules, imports, `__name__`. *Hint:* `from parsers import load_servers`.

**Day 25.** **Mini-project — `logstat.py`.** A CLI taking a log file path as `sys.argv[1]`:
prints counts per level, the top 5 noisiest hosts, and the time span covered. Exits `1` if
ERROR count exceeds a threshold. Handles missing/empty/malformed files cleanly.
*Concept:* all of Tier 2. *Note:* this is your bash log-parser, rewritten. Compare them side by side. You'll extend this file on Days 38 and 41.

---

# Tier 3 — OOP & Pythonic Idioms (Days 26–38)

*Goal: the tier that separates "writes scripts" from "writes software". Needed for backend
work, and Days 33/35 show up in interviews constantly.*

**Day 26.** Write a `Server` class with `name`, `ip`, `env`, an `__init__`, and an
`is_prod()` method. Create three instances and print them.
*Concept:* classes, `self`, instance attributes. *Hint:* `self` is just the instance, passed automatically.

**Day 27.** 🔥 Add a class-level `count` that increments per instance. Then add a class-level
`tags = []` and append to it from two different instances — explain the result.
*Concept:* class vs instance attributes, shared mutable state. *Hint:* same root cause as Day 6.

**Day 28.** Give `Server` a `__str__`, a `__repr__`, an `__eq__` and a `__hash__` so two
servers with the same name+ip compare equal and can live in a `set`.
*Concept:* dunder methods. *Hint:* `__repr__` is for developers, `__str__` for users. Define `__hash__` whenever you define `__eq__`.

**Day 29.** Add `Server.from_dict(d)` as a `@classmethod` alternate constructor and
`validate_ip(ip)` as a `@staticmethod`.
*Concept:* classmethod vs staticmethod vs instance method. *Hint:* classmethod gets `cls`, staticmethod gets nothing.

**Day 30.** Add a `cpu_percent` `@property` whose setter rejects anything outside 0–100 with
a `ValueError`.
*Concept:* properties, encapsulation. *Hint:* Python has no `private` — properties are how you enforce rules.

**Day 31.** Create `WebServer(Server)` and `DBServer(Server)`, each overriding `health_check()`.
Then rewrite the same thing using **composition** (a `HealthChecker` object passed in).
Write 3 comment lines on which you'd choose and why.
*Concept:* inheritance vs composition, polymorphism. *Hint:* `super().__init__(...)`.

**Day 32.** Rewrite `Server` as a `@dataclass`, with `env` as an `Enum`. Add ordering and a
computed field.
*Concept:* `dataclasses`, `Enum`, `field(default_factory=...)`. *Hint:* `default_factory` is the *real* fix for Day 6's trap.

**Day 33.** 🔥 Write a generator yielding lines from a large log file, and a second generator
that filters it to ERROR lines only. Chain them. Compare memory/time against reading the
whole file into a list (use a 100k-line file).
*Concept:* `yield`, lazy evaluation, generator expressions, iterator protocol. *Hint:* generators are how you process a 10 GB log on a 2 GB box.

**Day 34.** Write a `Timer` context manager two ways: as a class with `__enter__`/`__exit__`,
and with `@contextlib.contextmanager`. Use it to time Day 33's two approaches.
*Concept:* the `with` protocol. *Hint:* `__exit__` gets exception info — returning True swallows the exception.

**Day 35.** 🔥 Write `@log_calls` (prints name + args + return) and `@retry(times=3, delay=1)`
(a decorator *factory*). Apply both to a function that randomly fails.
*Concept:* closures, `functools.wraps`, decorator factories. *Hint:* three nested functions for the factory. This is Day 17 cashing in.

**Day 36.** Add full type hints to your Day 25 `logstat.py` and get `mypy` to pass clean.
*Concept:* `typing`, `Optional`, `list[str]`, `dict[str, int]`, static checking. *Hint:* `mypy --strict` when you're feeling brave.

**Day 37.** Solve five small tasks using: `collections` (`defaultdict`, `deque`, `namedtuple`),
`itertools` (`chain`, `groupby`, `islice`), `functools` (`lru_cache`, `partial`, `reduce`).
*Concept:* stdlib fluency. *Hint:* `defaultdict(list)` and `deque` are both heavily used in Phase 2 — `deque` *is* your queue for BFS.

**Day 38.** **Mini-project.** Refactor `logstat.py` into: dataclasses for records, generators
for the pipeline, a context manager for timing, `@retry` on any I/O, full type hints and
docstrings. Same behaviour, better structure.
*Concept:* all of Tier 3.

---

# Tier 4 — Automation / SRE Python (Days 39–50)

*Goal: your primary job skill. Every day here is a thing you'd actually do on-call, and most
of it is a direct upgrade of something in your bash repo.*

**Day 39.** 🔥 Run `df -h` via `subprocess`, capture and parse the output, and print any mount
above 80% used. Then write a comment explaining why `shell=True` with untrusted input is a
security hole.
*Concept:* `subprocess.run`, `capture_output=True`, `text=True`, `check=True`, shell injection.
*Hint:* pass a **list** of args, not a string.

**Day 40.** Pick a real script from `../../bash_scripting/Tier-3_Real-World_DevOps Patterns_(Days 36–50)/`
and rewrite it in Python. Compare line count, readability and error handling. Write down
which language you'd pick for that job and why.
*Concept:* bash → Python translation, tool choice. *Hint:* the honest answer is often "bash, it was 6 lines" — knowing when *not* to reach for Python is a senior signal.

**Day 41.** Convert `logstat.py` to `argparse` with subcommands: `check disk` and `check service`,
plus `--threshold`, `--json`, `-v/--verbose`. Make `--help` genuinely useful.
*Concept:* `argparse`, subparsers, `action="store_true"`, `type=`. *Hint:* `add_subparsers(dest="command", required=True)`.

**Day 42.** Replace every `print` with the `logging` module: console handler at INFO, rotating
file handler at DEBUG, timestamps + level + module in the format, and `-v` flipping console to DEBUG.
*Concept:* `logging`, handlers, formatters, `RotatingFileHandler`. *Hint:* configure logging **once** in `main()`; use `logger = logging.getLogger(__name__)` per module.

**Day 43.** Call a public JSON API with `requests`. Handle: timeout, connection error, non-200
status, and invalid JSON — each with its own message. Always pass an explicit timeout.
*Concept:* `requests`, `raise_for_status`, `Timeout`, `RequestException`. *Hint:* a request without a timeout can hang forever. That's an outage.

**Day 44.** Add retries with exponential backoff *and jitter* to Day 43 — first by hand
(reusing your Day 35 decorator), then with the `tenacity` library. Only retry on 5xx and
timeouts, never on 4xx. Explain why.
*Concept:* backoff, jitter, retry-safety, idempotency. *Hint:* retrying a 400 just DDoSes yourself.

**Day 45.** Parse timestamps out of a log, compute the gap between consecutive errors, and
convert UTC → IST for display.
*Concept:* `datetime`, `strptime`/`strftime`, `timedelta`, `zoneinfo`. *Hint:* `ZoneInfo("Asia/Kolkata")`. Store UTC, display local — always.

**Day 46.** 🔥 Using regex with **named groups**, extract IP, timestamp, method, path and status
from nginx access-log lines. Then report 5xx count per IP and the top 3 slowest paths.
*Concept:* `re`, named groups, `re.compile`, `finditer`. *Hint:* `(?P<ip>\S+)`. Compile the pattern once, outside the loop.

**Day 47.** Load configuration from four layers with this precedence:
CLI flags > env vars > YAML file > built-in defaults. Print the resolved config and where
each value came from. No secrets in the file.
*Concept:* config layering, `os.environ.get`, 12-factor. *Hint:* build the dict in precedence order, lowest first.

**Day 48.** 🔥 Fetch 20 URLs three ways: sequentially, with `ThreadPoolExecutor`, and with
`asyncio` + `httpx`. Time each. Then explain the GIL and state when you'd use processes instead.
*Concept:* threads vs async vs processes, the GIL, I/O-bound vs CPU-bound. *Hint:* threads win for I/O, processes for CPU. This is a guaranteed interview question.

**Day 49.** Write pytest tests for your `logstat` parser: happy path, empty file, malformed
line, and a threshold-breach case. Use the `tmp_path` fixture for files and mock
`subprocess.run` for the disk check.
*Concept:* `pytest`, fixtures, parametrize, `monkeypatch`, `unittest.mock`. *Hint:* `@pytest.mark.parametrize` turns 5 near-identical tests into 1.

**Day 50.** **Mini-project — `healthcheck`.** Reads a YAML list of HTTP endpoints and systemd
services, checks them concurrently, retries transient failures, logs to file + console,
prints a table or `--json`, and exits `0`/`1`/`2` by severity. Ships with tests.
*Concept:* all of Tier 4. This is a genuine portfolio piece — put it on GitHub.

---

# Tier 5 — Backend Engineering & Projects (Days 51–60)

*Goal: your backend/development goal, and the tier that makes your deployment agent
production-grade instead of a script.*

**Day 51.** Restructure `healthcheck` into a `src/` layout with a `pyproject.toml`. Install it
editable (`pip install -e .`) and add a console entry point so `healthcheck --help` works
from anywhere in the venv.
*Concept:* packaging, `pyproject.toml`, `[project.scripts]`. *Hint:* this is how every real Python tool you've ever installed works.

**Day 52.** Compare `venv` + `requirements.txt` against `uv` and `poetry`. Pin your deps,
delete the venv, recreate it from the lock, prove it reproduces exactly.
*Concept:* reproducible environments, pinning vs ranges, lock files. *Hint:* `pip freeze` is a snapshot, not a lock. Know the difference.

**Day 53.** 🔥 Using `sqlite3`: create a `checks` table, insert results from `healthcheck`,
query with **parameterised** statements, and use a transaction. Then write the same query
with string formatting and explain the SQL-injection hole you just created.
*Concept:* DB-API, parameter binding, transactions, SQL injection. *Hint:* `cur.execute("... WHERE env = ?", (env,))` — never f-strings in SQL.

**Day 54.** Redo Day 53 with SQLAlchemy: model class, session, insert, query, filter. Write
three lines on what the ORM bought you and what it cost.
*Concept:* ORM basics, sessions, models. *Hint:* the ORM is not a substitute for knowing SQL.

**Day 55.** FastAPI 1: `GET /health` and `GET /servers` returning JSON, with Pydantic models
for the responses. Run with `uvicorn`, open `/docs`.
*Concept:* FastAPI, Pydantic, ASGI, auto-generated OpenAPI. *Hint:* Pydantic validates at the boundary so your code never sees bad data.

**Day 56.** FastAPI 2: `POST /servers` persisting to SQLite, `GET /servers/{id}`, query params
for filtering, correct status codes (201/404/422) and a structured error response.
*Concept:* REST design, path/query params, status codes, dependency injection. *Hint:* `Depends()` for the DB session.

**Day 57.** Test the API with pytest + `TestClient`: 200, 404, 422, and a fixture giving each
test a fresh temp database.
*Concept:* API testing, test isolation. *Hint:* dependency override is how you swap in the test DB.

**Day 58.** 🔥 Async deep-dive: `async def`, `await`, the event loop, `asyncio.gather`. Make one
endpoint call two upstream APIs concurrently. Then deliberately put a blocking `time.sleep`
in an async handler and observe the damage.
*Concept:* asyncio mental model, blocking the event loop. *Hint:* `asyncio.sleep` yields, `time.sleep` freezes everything.

**Day 59.** Write a multi-stage `Dockerfile` for the API: slim base, non-root user, no dev
deps in the final image, `HEALTHCHECK`, and a `docker-compose.yml` with the database.
*Concept:* shipping Python, image layers, container security. *Hint:* copy `pyproject.toml` and install *before* copying source — layer caching.

**Day 60.** **Capstone.** Rebuild a real slice of your **deployment agent** properly:
argparse/Typer CLI + FastAPI endpoint + layered config + structured logging + retries +
SQLite state + pytest suite + Dockerfile + README. Then write `RETRO.md` — what you'd do
differently, and what you now know that you didn't on Day 1.
*Concept:* everything. This is the artifact you show in interviews.

---

## Tracker

Tick as you go.

**Tier 1** — [ ]1 [ ]2 [ ]3 [ ]4 [ ]5 [ ]6 [ ]7 [ ]8 [ ]9 [ ]10 [ ]11 [ ]12
**Tier 2** — [ ]13 [ ]14 [ ]15 [ ]16 [ ]17 [ ]18 [ ]19 [ ]20 [ ]21 [ ]22 [ ]23 [ ]24 [ ]25
**Tier 3** — [ ]26 [ ]27 [ ]28 [ ]29 [ ]30 [ ]31 [ ]32 [ ]33 [ ]34 [ ]35 [ ]36 [ ]37 [ ]38
**Tier 4** — [ ]39 [ ]40 [ ]41 [ ]42 [ ]43 [ ]44 [ ]45 [ ]46 [ ]47 [ ]48 [ ]49 [ ]50
**Tier 5** — [ ]51 [ ]52 [ ]53 [ ]54 [ ]55 [ ]56 [ ]57 [ ]58 [ ]59 [ ]60

Once Day 60 is ticked → open [`../dsa/dsa-roadmap.md`](../dsa/dsa-roadmap.md).
