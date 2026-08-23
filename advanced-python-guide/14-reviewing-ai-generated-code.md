# Chapter 14: Reading & Reviewing AI-Generated Python Code

**Estimated study time:** 2.5 hours

## Learning Objectives

- You'll be able to run a systematic review pass over any Python PR or diff, covering correctness, edge cases, security, performance, readability, and test coverage in a repeatable order.
- You'll be able to recognize the specific failure signatures that LLM-generated Python tends to produce — defensive-but-bug-hiding `except` blocks, over-engineered abstractions, hallucinated APIs, and plausible-but-wrong logic — faster than a generic "this looks off" instinct would find them.
- You'll be able to judge whether a piece of AI-written code has actually been verified to work, and know which verification step (run it, trace it, test it) closes which gap.
- You'll be able to spot the classic security red flags — injection, hardcoded secrets, unsafe deserialization — in a diff without needing a dedicated security tool.
- You'll be able to explain to a teammate *why* a subtly wrong piece of generated code is wrong, not just flag that it is.

## Why This Chapter Is Different

Every other chapter in this book taught you a piece of Python so you could recognize it in code someone — or something — else wrote. This chapter inverts the lens: it's about the *activity* of reviewing, specifically reviewing code produced by an LLM, which fails in different proportions and different ways than code produced by a tired human.

Human-written bugs cluster around fatigue, unfamiliarity with a library, and copy-paste drift. LLM-written bugs cluster around a different set of causes: the model is optimizing for "this looks like idiomatic, complete, professional code" rather than "this is provably correct for this exact codebase." That produces code that is syntactically flawless, stylistically confident, and often subtly wrong in ways that don't trigger a linter. A generated function will almost never have a typo in a variable name — but it might catch the wrong exception, silently swallow a real error, call a method that doesn't exist on that class, or handle the happy path perfectly while getting an edge case backwards. Your job as a reviewer shifts from "find the sloppy mistake" to "find the confident mistake."

## A General-Purpose Diff Review Checklist

Before getting into AI-specific patterns, here's the review order that should apply to *any* PR, human- or AI-authored. Run these passes roughly in this sequence — each pass has a different failure mode it's tuned to catch, and doing them out of order means you burn attention on style while missing a security hole.

**1. Correctness first, in isolation.** Read the new/changed function as if it were the only code in the world. What does it claim to do (name, docstring, type hints)? Does the body actually do that for every input the signature allows, not just the input the author had in mind?

**2. Edge cases and boundaries.** Empty collections, `None`, zero, negative numbers, duplicate keys, Unicode, very large inputs, and the boundary values of any range check (`<` vs `<=`). AI-generated code is disproportionately good at the middle of the input space and disproportionately bad at the edges, because the edges are where "looks right" and "is right" diverge.

**3. Integration with the rest of the codebase.** Does this function call things that actually exist, with the right argument order? Does it match the error-handling conventions used elsewhere in the file? Does it duplicate a helper that already exists two files over? This pass requires context the model didn't reliably have — the whole point of a human reviewer.

**4. Security.** Covered in depth below — treat it as a mandatory checkpoint, not something you'll "notice" incidentally.

**5. Performance.** Is there an obviously quadratic loop where a dict lookup would do (Chapter 2)? A generator that got materialized into a list for no reason (Chapter 6)? A synchronous network call inside an `async def` (Chapter 9)? Performance issues in AI code tend to come from picking the *first* correct approach that came to mind, not the appropriate one for the data scale in this codebase.

**6. Readability and consistency.** Does this new code match the surrounding style, or does it look like it was pasted in from a different project? Are names honest about what they hold?

**7. Tests.** Do tests exist, do they test behavior rather than mock everything into meaninglessness, and do they include at least one edge case and one failure case, not only the happy path?

Keep this list next to you as a literal checklist, not a mental gesture — the value of a checklist is that it makes you check the item even when the code "feels" fine, which is exactly when a plausible-looking bug slips through.

## Pattern 1: The Defensive `try/except` That Hides the Bug

The single most common AI-generated antipattern is wrapping code in a broad `try/except` that catches far more than it should and does something unhelpful with the failure — logs a vague message, returns a default value, or silently passes. It *looks* like robustness. It's usually the opposite: it converts a loud, traceable crash into a silent wrong answer.

```python
def get_user_age(user_data: dict) -> int:
    try:
        return int(user_data["age"])
    except Exception:
        return 0
```

This compiles, runs, and "handles errors." But it treats a missing key (`KeyError`), a malformed string (`ValueError`), and a `None` value (`TypeError`) identically, and it treats "we don't know this user's age" the same as "this user is zero years old" — a default that will silently corrupt any downstream calculation (billing eligibility, an age-restricted feature, an analytics average). A bare `except Exception` (or worse, bare `except:`) also swallows things you never intended to catch, like a `KeyboardInterrupt` subclassing `BaseException`... except that's not caught by `Exception` either, which is itself a fact worth knowing when you're auditing which exceptions a given `except` clause actually reaches (Chapter 7).

The reviewer's question is always: **if this `except` fires, does the caller find out, and does the failure mode make sense for this domain?** If the answer is "no, it just gets a fake success," reject it.

---
**🔍 AI Code Review Corner**

*Would you approve this in a PR?*

```python
def load_config(path: str) -> dict:
    try:
        with open(path) as f:
            return json.load(f)
    except Exception as e:
        print(f"Warning: could not load config: {e}")
        return {}
```

<details>
<summary>What's wrong — click to reveal</summary>

Three distinct failures are collapsed into one: the file doesn't exist (`FileNotFoundError`), the file exists but isn't valid JSON (`json.JSONDecodeError`), and the file exists but permissions block it (`PermissionError`). Falling back to an empty config for *any* of these means the application starts up "successfully" with no configuration, which typically fails much later and much more confusingly than a startup crash would have. `print` instead of `logging` also means this warning likely never reaches anyone who'd act on it in production.

```python
import logging

logger = logging.getLogger(__name__)

def load_config(path: str) -> dict:
    try:
        with open(path) as f:
            return json.load(f)
    except FileNotFoundError:
        logger.warning("Config file not found at %s; using defaults", path)
        return {}
    except json.JSONDecodeError as e:
        # A malformed config is almost always a real problem, not a
        # "use defaults" situation — fail loudly.
        raise RuntimeError(f"Config file at {path} is not valid JSON") from e
```

</details>
---

## Pattern 2: Unnecessary Complexity and Over-Engineering

LLMs are trained on a lot of "best practices" content, and left unconstrained they tend to reach for abstraction, configurability, and defensive layers that a five-line function doesn't need. You'll see a `class` where a function would do, a factory where a constructor would do, and a config object with fifteen tunable parameters for something called once with fixed inputs. This isn't wrong in the sense of producing incorrect output — it's wrong in the sense that it costs the next reader (human or AI) far more time to verify than the problem justifies, and every extra layer is another place a bug can hide.

```python
class StringReverserStrategy(ABC):
    @abstractmethod
    def reverse(self, s: str) -> str: ...

class SliceReverseStrategy(StringReverserStrategy):
    def reverse(self, s: str) -> str:
        return s[::-1]

class StringReverserContext:
    def __init__(self, strategy: StringReverserStrategy = None):
        self.strategy = strategy or SliceReverseStrategy()

    def reverse_string(self, s: str) -> str:
        return self.strategy.reverse(s)
```

If nothing in the codebase ever swaps the strategy, this is the Strategy pattern (Chapter 5) applied to a problem with one line of actual logic. A reviewer should ask: **is there a real, present need for this seam, or is it a hedge against a future that may never come?** Over-engineered AI code is dangerous specifically because it reads as "senior engineer, thorough" — reviewers tend to under-scrutinize code that *looks* careful, when in fact more code surface means more to get wrong and more to maintain.

## Pattern 3: Plausible but Subtly Wrong Logic

This is the hardest category to catch by skimming, because nothing about the code looks unusual — the bug is in the logic, not the syntax or the structure.

```python
def is_palindrome(s: str) -> bool:
    s = s.lower().replace(" ", "")
    return s == s[::-1]

def chunk_list(items: list, size: int) -> list[list]:
    return [items[i:i + size] for i in range(0, len(items), size)]

def get_discount(order_total: float, is_member: bool) -> float:
    if order_total > 100 and is_member:
        return 0.20
    elif order_total > 100 or is_member:
        return 0.10
    return 0.0
```

Each of these functions works on the example the author (or model) probably tested — `"racecar"`, a list of 10 split into chunks of 3, an order over $100 from a member. But `is_palindrome` silently drops punctuation-insensitivity ("A man, a plan, a canal: Panama" fails because of the comma and colon) while looking like it handles normalization. `chunk_list` is actually correct — but the reviewer needs to *verify* that by tracing `range(0, 10, 3)` by hand rather than trusting that it "looks like the standard chunking idiom," because an off-by-one here (`range(0, len(items), size + 1)` or `items[i:size]` instead of `items[i:i+size]`) is exactly the kind of thing that slips through unnoticed. `get_discount` has real, silent business-logic risk: is the second branch's threshold intentional, and does "member with a $50 order" really deserve the same 10% as "non-member with a $150 order"? Those are domain questions a model cannot answer from the code alone — and it will still write the `if`/`elif` with total confidence.

The defense against this pattern is **tracing, not reading**. Reading confirms the code parses as sensible English-adjacent logic. Tracing means picking concrete inputs — including boundary and adversarial ones — and manually running the code in your head or on paper, line by line, comparing the result against what should happen.

---
**🔍 AI Code Review Corner**

*Trace this before you approve it.*

```python
def merge_intervals(intervals: list[tuple[int, int]]) -> list[tuple[int, int]]:
    intervals.sort()
    merged = [intervals[0]]
    for start, end in intervals[1:]:
        last_start, last_end = merged[-1]
        if start < last_end:
            merged[-1] = (last_start, max(last_end, end))
        else:
            merged.append((start, end))
    return merged
```

<details>
<summary>What's wrong — click to reveal</summary>

Two bugs. First, `intervals[0]` crashes with an `IndexError` on an empty list — a very likely input if this is called on filtered data. Second, and more subtly, `start < last_end` should be `start <= last_end`: adjacent-but-touching intervals like `(1, 5)` and `(5, 10)` should merge into `(1, 10)`, but the strict `<` leaves them separate. This is exactly the class of off-by-one that a quick read won't catch — you have to trace `merge_intervals([(1, 5), (5, 10)])` by hand to see it return two intervals instead of one.

```python
def merge_intervals(intervals: list[tuple[int, int]]) -> list[tuple[int, int]]:
    if not intervals:
        return []
    intervals = sorted(intervals)
    merged = [intervals[0]]
    for start, end in intervals[1:]:
        last_start, last_end = merged[-1]
        if start <= last_end:
            merged[-1] = (last_start, max(last_end, end))
        else:
            merged.append((start, end))
    return merged
```

</details>
---

## Pattern 4: Hallucinated APIs

Models sometimes generate calls to functions, methods, or parameters that simply do not exist — a plausible name that fits the pattern of the real library but isn't real. This is one of the *easiest* bugs to catch, because it fails immediately at runtime with an `AttributeError` or `TypeError`, but it's also one of the easiest to miss in a pure code-review-without-running pass, because the name looks completely legitimate.

```python
import requests

response = requests.get(url, timeout=10)
response.raise_for_status()
data = response.json(strict=False)          # requests' .json() has no `strict` kwarg

import pandas as pd
df = pd.read_csv("data.csv")
df.drop_duplicate(subset=["id"])            # method is drop_duplicates (plural), and this call is missing inplace/reassignment anyway
```

Some hallucinations are near-misses on real names (`drop_duplicate` vs `drop_duplicates`), some are plausible-sounding kwargs bolted onto a real function that doesn't accept them, and some invent an entire helper module (`from datetime import parse_date` — no such thing; that's `dateutil.parser.parse` or `datetime.strptime`). None of these are catchable by "does this look like reasonable Python" — they're only catchable by knowing the actual API surface, or by running the code. That's the strongest single argument in this chapter for never approving generated code purely by reading it.

## Pattern 5: Inconsistent Style Within One File

A human who writes an entire module tends toward one internal style, even a mediocre one — because they never have to relearn what they were doing. A model regenerating or extending pieces of a file, especially across multiple prompts or edits, frequently produces visible seams: one function uses f-strings and another uses `.format()`, one class has full type hints and its neighbor has none, error handling switches from custom exceptions to bare returns halfway down the file, or naming convention flips between `snake_case` helpers and a `camelCase` one dropped in from a different context. None of this breaks correctness, but it's a strong *signal* worth reading as a signal: a sudden style shift often marks the exact boundary of what the model actually reasoned about carefully versus what it pattern-matched in from elsewhere, and that boundary is where subtler bugs cluster too. When you see a stylistic seam, increase your scrutiny of the code right around it rather than treating it as merely cosmetic.

## Verifying AI-Written Code Actually Works

Reading is necessary but not sufficient. Three concrete verification steps close the gap that reading alone leaves open, and none of them are optional for code you're about to merge:

**Run it.** Not "it compiles" — actually execute it against at least one realistic input and look at the real output, not the output you expect. If the code touches I/O, a database, or the network, run it against a throwaway/staging target. This alone catches every hallucinated API in the previous section.

**Ask for or write targeted tests, then read them as critically as the code.** A model asked to "write tests for this" will often write tests that mirror the function's own (possibly wrong) logic back at itself — asserting that `merge_intervals` behaves the way `merge_intervals` behaves, rather than the way merging intervals *should* behave. A test suite generated by the same process that generated the bug is not independent verification. Read each assertion and ask: is this checking a real invariant, or just echoing the implementation?

**Trace edge cases by hand.** Pick the empty case, the single-element case, the maximum/minimum boundary, and one adversarial case (duplicate keys, negative numbers, Unicode, `None`) and walk them through the code on paper before you trust a test suite's green checkmarks to have covered them. Test coverage percentage says nothing about whether the *right* edge cases were chosen — only a human deciding "what could plausibly go wrong here" catches that.

## Trace It

Predict the exact printed output before revealing the answer.

```python
def make_multipliers():
    multipliers = []
    for i in range(3):
        def multiply(x, i=i):
            return x * i
        multipliers.append(multiply)
    return multipliers

fns = make_multipliers()
print([fn(10) for fn in fns])
```

<details>
<summary>Reveal answer</summary>

`[0, 10, 20]`. The `i=i` default-argument trick captures the current value of `i` at each loop iteration by binding it as a default parameter, evaluated once when each `multiply` is defined — this is the standard fix for the classic late-binding closure bug (Chapter 3). If an AI-generated version of this omits `i=i` and instead does `def multiply(x): return x * i`, every closure shares the *same* cell for `i`, and the output becomes `[20, 20, 20]` because all three functions see `i`'s final value (`2`) at call time, not `[0, 10, 20]`. When you see a loop building closures, this is exactly the line to check first.

</details>

## Security Red Flags

Security issues in generated code are disproportionately dangerous because they're often syntactically indistinguishable from correct code — the vulnerability is in *what* the code trusts, not in a visible mistake. Scan every diff that touches external input, file paths, shell commands, or serialization for these specifically:

| Red flag | What it looks like | Why it's dangerous |
|---|---|---|
| String-built SQL | `f"SELECT * FROM users WHERE name = '{name}'"` | Classic SQL injection; always use parameterized queries (`cursor.execute(query, (name,))`). Covered in depth in Chapter 13. |
| Shell command built from input | `os.system(f"convert {filename} out.png")` | Command injection via a crafted filename (`; rm -rf ~`). Use `subprocess.run([...], shell=False)` with a list of args, never string interpolation into a shell. |
| `eval` / `exec` on external data | `eval(user_expression)` to "support a formula feature" | Arbitrary code execution. There is almost never a legitimate reason to `eval` untrusted input; use `ast.literal_eval` for literals, or a real parser for expressions. |
| `pickle.load` on untrusted data | Loading a "cache" or "session" file with `pickle` | `pickle` can execute arbitrary code during deserialization. Never unpickle data from a source you don't fully control; prefer JSON for anything crossing a trust boundary. |
| Hardcoded secrets | `API_KEY = "sk-abc123..."` committed in source | Models frequently generate a "working example" with a placeholder-looking-but-real-shaped key, or a real key gets pasted into a prompt and echoed back. Secrets belong in environment variables or a secrets manager, never in source. |
| Disabled TLS/cert verification | `requests.get(url, verify=False)` | Silently defeats protection against man-in-the-middle attacks; often added by a model "fixing" an SSL error without understanding why it occurred. |
| Weak or homemade crypto/hashing | `hashlib.md5(password.encode()).hexdigest()` for password storage | MD5/SHA1 are not appropriate for password hashing (no salt, too fast to brute-force). Use a purpose-built library (`bcrypt`, `argon2`). |
| Overly permissive deserialization of YAML | `yaml.load(data)` instead of `yaml.safe_load(data)` | Default `yaml.load` can construct arbitrary Python objects from the input, similar in spirit to the pickle risk. |

---
**🔍 AI Code Review Corner**

*This "caching layer" was added to speed up an internal tool. Approve?*

```python
import pickle

def get_cached_result(key: str):
    cache_path = f"/tmp/cache_{key}.pkl"
    if os.path.exists(cache_path):
        with open(cache_path, "rb") as f:
            return pickle.load(f)
    result = expensive_computation(key)
    with open(cache_path, "wb") as f:
        pickle.dump(result, f)
    return result
```

<details>
<summary>What's wrong — click to reveal</summary>

Two separate problems, either one enough to block the PR. First, unpickling is unsafe if anything other than this exact process can ever write to `/tmp` — on a shared machine or in a container with other tenants, an attacker who can place a crafted file at `cache_key.pkl` gets arbitrary code execution the moment this function reads it back. Second, `key` is interpolated straight into a filesystem path with no sanitization, so a `key` containing `../` can escape `/tmp` entirely (path traversal). Prefer JSON for the cache payload and validate or hash the key before using it in a path.

```python
import json
import hashlib
import os

def get_cached_result(key: str):
    safe_name = hashlib.sha256(key.encode()).hexdigest()
    cache_path = os.path.join("/tmp/mycache", f"{safe_name}.json")
    if os.path.exists(cache_path):
        with open(cache_path) as f:
            return json.load(f)
    result = expensive_computation(key)
    os.makedirs(os.path.dirname(cache_path), exist_ok=True)
    with open(cache_path, "w") as f:
        json.dump(result, f)
    return result
```

</details>
---

## Spot the Bug: A Gauntlet

Seven realistic, AI-style snippets spanning earlier chapters. Read each one, form your own verdict, then check it.

**1. Decorator**

```python
def cache_result(func):
    cache = {}
    def wrapper(*args):
        if args not in cache:
            cache[args] = func(*args)
        return cache[args]
    return wrapper

@cache_result
def get_report(user_id: int, as_of: datetime = None):
    as_of = as_of or datetime.now()
    return build_report(user_id, as_of)
```

<details>
<summary>Reveal explanation</summary>

`wrapper` doesn't accept or forward keyword arguments (`**kwargs`), so any call using `as_of=...` by keyword raises a `TypeError`. More seriously, even when called positionally, `datetime.now()` as an implicit default runs *inside* the cached function, but the cache key is just `args` — if `as_of` is omitted, every call with the same `user_id` gets cached against the same key and returns a stale report forever, since the "current time" that produced the first cached result is baked in and never recomputed. This also silently drops `functools.wraps`, so `get_report.__name__` and its docstring are lost — a problem for anything doing introspection (Chapter 3) or debugging. A correct version forwards `**kwargs`, includes them in the cache key, and uses `functools.wraps`.

</details>

**2. Async function**

```python
async def fetch_all_users(user_ids: list[int]) -> list[dict]:
    results = []
    for uid in user_ids:
        response = requests.get(f"https://api.example.com/users/{uid}")
        results.append(response.json())
    return results
```

<details>
<summary>Reveal explanation</summary>

This is `async def` in name only. `requests.get` is a blocking, synchronous call — it doesn't yield control back to the event loop, so calling this "concurrently" from multiple tasks provides zero concurrency benefit and can actually stall the entire event loop while each request blocks (Chapter 9). It also defeats the entire purpose of writing `async` code: sequential blocking calls inside an `async def` are strictly worse than just writing a normal synchronous function, because they hide the blocking behavior behind an `async` signature that implies non-blocking. A correct version uses `aiohttp` or `httpx.AsyncClient` with `await` and, ideally, `asyncio.gather` to run the requests concurrently.

</details>

**3. Class**

```python
class ShoppingCart:
    def __init__(self, items=[]):
        self.items = items

    def add(self, item):
        self.items.append(item)
```

<details>
<summary>Reveal explanation</summary>

The classic mutable-default-argument bug (Chapter 3). `[]` is created once, at function-definition time, and shared as the default across every call that doesn't pass `items` explicitly — so two `ShoppingCart()` instances created without arguments silently share the same underlying list, and adding to one cart adds to the other. This is one of the highest-frequency bugs in AI-generated Python precisely because the code looks completely idiomatic; nothing about `def __init__(self, items=[])` reads as wrong on a skim. Fix: `def __init__(self, items=None): self.items = items if items is not None else []`.

</details>

**4. Data pipeline**

```python
import pandas as pd

def load_and_clean(path: str) -> pd.DataFrame:
    df = pd.read_csv(path)
    df = df[df["amount"] > 0]
    df["amount_usd"] = df["amount"] * df["fx_rate"]
    return df
```

<details>
<summary>Reveal explanation</summary>

Filtering with `df[df["amount"] > 0]` returns a *view/copy* ambiguous slice, and the subsequent assignment `df["amount_usd"] = ...` on it is the textbook trigger for pandas' `SettingWithCopyWarning` — it may work, may silently fail to update the original, or may raise depending on pandas' internal bookkeeping for that particular DataFrame. It's also missing any handling for `NaN` in `fx_rate` (which would silently propagate `NaN` into every downstream sum) and doesn't validate that `fx_rate` is even present for every row. A correct version chains an explicit `.copy()` after filtering and validates/fills missing rates before doing the arithmetic: `df = df[df["amount"] > 0].copy()`.

</details>

**5. Iterator/generator**

```python
def get_active_users(users):
    active = (u for u in users if u.is_active)
    print(f"Found {sum(1 for _ in active)} active users")
    return list(active)
```

<details>
<summary>Reveal explanation</summary>

`active` is a generator, and generators are single-use (Chapter 6): the `sum(1 for _ in active)` call fully exhausts it while counting, so by the time `list(active)` runs, the generator has nothing left to yield and the function always returns an empty list — despite the print statement correctly reporting a nonzero count just one line earlier. This is a case where the bug is invisible from reading the code as English ("count them, then return them as a list" sounds fine) and only shows up by tracing what a generator actually does on a second iteration attempt. Fix: materialize once — `active = [u for u in users if u.is_active]` — then both operations reuse the same list.

</details>

**6. Context manager**

```python
class DatabaseConnection:
    def __init__(self, dsn):
        self.dsn = dsn
        self.conn = psycopg2.connect(dsn)

    def query(self, sql):
        cursor = self.conn.cursor()
        cursor.execute(sql)
        return cursor.fetchall()

def get_users():
    db = DatabaseConnection(DSN)
    return db.query("SELECT * FROM users")
```

<details>
<summary>Reveal explanation</summary>

`DatabaseConnection` opens a connection in `__init__` but never implements `__enter__`/`__exit__` (Chapter 7) and is never closed anywhere — `get_users` opens a fresh connection on every call and leaks it, since nothing calls `self.conn.close()`. Under any real load this exhausts the database's connection pool. There's also no `try`/`finally` or `with` around the cursor use, so a query exception leaks the cursor too. A correct version implements the context manager protocol (or uses the driver's own, e.g. `with psycopg2.connect(dsn) as conn:`) so the connection is guaranteed to close even when `query` raises.

</details>

**7. Concurrency**

```python
import threading

total = 0

def add_to_total(amount):
    global total
    total += amount

threads = [threading.Thread(target=add_to_total, args=(1,)) for _ in range(100_000)]
for t in threads:
    t.start()
for t in threads:
    t.join()

print(total)
```

<details>
<summary>Reveal explanation</summary>

`total += amount` is not atomic — it's a read, an add, and a write as three separate steps, and threads can interleave between them even under the GIL, because the GIL guarantees atomicity of individual bytecode instructions, not of compound operations like `+=` on a shared variable (Chapter 9). Running this reliably prints something less than `100000` because increments get lost when two threads read the same stale value before either writes back. It's also a poor tool choice at this scale regardless — 100,000 OS threads for a pure CPU-bound increment is enormous overhead for no parallelism benefit under the GIL. A correct version protects the shared state with a `threading.Lock`, or better, avoids shared mutable state entirely (accumulate per-thread and sum at the end, or use `concurrent.futures` with a reduction step).

</details>

## Chapter Review Checklist

- [ ] Does every `except` clause name a specific exception type instead of a bare `except:` or an unqualified `except Exception:`?
- [ ] When an `except` block swallows an error, does it log/re-raise with enough context for someone to diagnose it later, rather than silently returning a default?
- [ ] For every new class or function, has someone actually run it against a real input and inspected the output, not just read the code?
- [ ] Do the tests assert against independently-known-correct expected values, rather than re-deriving the expectation from the same logic being tested?
- [ ] Has at least one boundary/edge case (empty input, `None`, zero, negative, duplicate, max size) been traced by hand for any new logic?
- [ ] Does every method or function called in the diff actually exist on that object/module — verified by checking docs or running it, not by "it looks right"?
- [ ] Is any user-supplied or external data ever interpolated into SQL, a shell command, a file path, or `eval`/`exec` without sanitization or parameterization?
- [ ] Is anything using `pickle.load`, `yaml.load` (not `safe_load`), or similar deserialization on data that isn't fully trusted and controlled?
- [ ] Are there hardcoded credentials, API keys, or tokens anywhere in the diff, including in test fixtures or example code?
- [ ] Does the new code's style (naming, error handling, type-hint usage) match the surrounding file, or does it show a visible seam suggesting it wasn't reasoned through as carefully?
- [ ] If the code introduces a new abstraction (class hierarchy, strategy pattern, config object), is there a present, real need for that flexibility — or is it solving a problem nobody has yet?
- [ ] For any concurrent or async code, is shared mutable state actually protected, and are all I/O calls inside `async def` genuinely non-blocking?

## Quick Recap

- Review AI-generated code in a fixed order — correctness, edge cases, integration, security, performance, readability, tests — so you don't burn attention on style while missing a security hole.
- The most common AI failure mode isn't sloppy syntax, it's confident, plausible-looking code that is subtly wrong; catching it requires tracing specific inputs by hand, not just reading.
- Broad `try/except` blocks are the single most frequent AI antipattern — they convert loud, diagnosable failures into silent wrong answers.
- Watch for over-engineering (abstraction with no present need), hallucinated APIs (methods/kwargs that don't exist), and stylistic seams within one file — each is a signal to slow down and scrutinize harder.
- Verification has three distinct steps that each close a different gap: actually running the code, critically reading (not just requesting) tests, and manually tracing edge cases.
- Security review is a mandatory checkpoint, not an incidental catch — scan every diff touching external input, file paths, shell commands, or serialization for injection, hardcoded secrets, and unsafe deserialization.
- A green test suite proves nothing if the tests were generated by the same process that generated the bug — read the assertions, don't just trust the checkmark.
