# Chapter 2: Core Data Structures & Pythonic Idioms

**Estimated study time:** 2 hours

## Learning Objectives

- You'll be able to judge whether a piece of code chose the right container (list, tuple, dict, set, deque) for its access pattern, and explain the Big-O consequence when it didn't.
- You'll be able to read slicing, unpacking, and comprehension syntax — including nested and walrus-augmented forms — and predict their exact output without running the code.
- You'll be able to tell EAFP from LBYL in review and explain why AI-generated code defaults to the wrong one in specific situations.
- You'll be able to spot the common string-formatting and mutable-default-argument traps that generated code slips into.
- You'll be able to recognize when `Counter`, `defaultdict`, or `deque` should have replaced a hand-rolled loop, and flag the missed idiom in review.

## Choosing a Container: The Decision That Precedes the Code

Every data structure bug you'll review traces back to one of two mistakes: the wrong container was chosen, or the right container was used incorrectly. Before looking at syntax, internalize the shape of the four built-ins.

| Structure | Ordered | Mutable | Duplicates | Typical lookup | Typical insert |
|---|---|---|---|---|---|
| `list` | yes | yes | yes | O(n) by value, O(1) by index | O(1) amortized at end, O(n) elsewhere |
| `tuple` | yes | no | yes | O(n) by value, O(1) by index | N/A (immutable) |
| `dict` | yes (insertion order, since 3.7) | yes | keys unique | O(1) average | O(1) average |
| `set` / `frozenset` | no | set: yes, frozenset: no | no | O(1) average | O(1) average |

The lookup column is the one reviewers should reflexively check. Generated code frequently does membership testing (`if x in collection`) against a `list` that's populated once and queried in a loop — that's an O(n) check repeated O(m) times, i.e. O(n·m), when a `set` would make it O(n+m).

```python
# Looks fine, scales badly: `blocked` is a list checked inside a loop.
blocked = load_blocked_ids()  # returns a list of ~50,000 ints
def is_allowed(user_id, blocked_ids):
    return user_id not in blocked_ids  # O(n) scan every call

# Reviewer fix: convert once, check many times.
blocked = set(load_blocked_ids())
def is_allowed(user_id, blocked_ids):
    return user_id not in blocked_ids  # O(1) average
```

`dict` and `set` get their O(1) average case from hashing — which is also why their keys/members must be hashable (immutable, in practice). This is why you'll see `tuple` used as a dict key or set element where a `list` would raise `TypeError: unhashable type`, and why `frozenset` exists at all: it's a set you can put inside another set or use as a dict key.

Common methods worth being able to read at a glance, since AI-generated code leans on all of them:

```python
nums = [3, 1, 4, 1, 5]
nums.append(9)          # O(1) amortized
nums.extend([2, 6])      # O(k) for k new items
nums.insert(0, -1)       # O(n) — shifts everything right
nums.pop()               # O(1) — removes/returns last
nums.pop(0)               # O(n) — removes/returns first, shifts everything left
nums.sort()               # O(n log n), in place, stable
sorted(nums)               # O(n log n), returns new list, stable

d = {"a": 1, "b": 2}
d.get("c", 0)              # 0, no KeyError
d.setdefault("c", []).append(1)  # inserts [] if missing, then mutates it
d.pop("a")                  # removes and returns, KeyError if absent and no default
d.update({"b": 20, "d": 4})  # merge in place
{**d, "e": 5}                 # merge into a new dict (3.5+)
d | {"e": 5}                    # merge into a new dict (3.9+), same result

s = {1, 2, 3}
s.add(4)               # O(1) average
s.discard(5)             # O(1) average, no error if absent
s.remove(5)                # O(1) average, KeyError if absent
s & {2, 3, 9}                 # intersection: {2, 3}
s | {9}                          # union
s - {1}                            # difference
```

`pop(0)` on a list is the single most common "silent O(n)" mistake in generated queue-like code — it looks like a one-liner but shifts every remaining element. If you see a list being used as a FIFO queue (repeated `append` + `pop(0)`), that's a `collections.deque` waiting to happen — more on that below.

## Slicing: Indices, Negatives, and Step

Slicing is `sequence[start:stop:step]`, and every parameter is optional. The mental model that avoids off-by-one confusion: think of indices as pointing *between* elements, not *at* them.

```python
letters = ['a', 'b', 'c', 'd', 'e', 'f']
#           0    1    2    3    4    5
#          -6   -5   -4   -3   -2   -1

letters[1:4]     # ['b', 'c', 'd']  — stop is exclusive
letters[:3]       # ['a', 'b', 'c']  — start defaults to 0
letters[3:]         # ['d', 'e', 'f']  — stop defaults to len()
letters[-2:]          # ['e', 'f']  — last two
letters[:-2]            # ['a', 'b', 'c', 'd']  — all but last two
letters[::2]               # ['a', 'c', 'e']  — every other element
letters[::-1]                 # ['f', 'e', 'd', 'c', 'b', 'a']  — reversed copy
letters[1:5:2]                   # ['b', 'd']
letters[10:20]                      # []  — out-of-range slices don't raise, they clamp
```

That last line matters in review: indexing out of range (`letters[10]`) raises `IndexError`, but *slicing* out of range silently returns an empty or truncated result. Generated code that assumes a slice failing loudly (to catch a bad offset) is wrong — it fails silently instead.

Slicing also works as an assignment target, which lets you replace, insert, or delete a sub-range in place without rebuilding the list:

```python
nums = [1, 2, 3, 4, 5]
nums[1:3] = [20, 30, 40]   # replace 2 elements with 3
# nums is now [1, 20, 30, 40, 4, 5]
nums[1:4] = []                # delete a slice
```

All slicing produces a **shallow copy** for lists — a new list object whose elements are references to the same underlying objects. That's a frequent source of aliasing bugs when the elements are themselves mutable (covered further with `copy`/`deepcopy` implications in later chapters, but recognize the shape now):

```python
matrix = [[0, 0], [0, 0]]
row_copy = matrix[:]        # new outer list, same inner list objects
row_copy[0][0] = 9
matrix[0][0]                  # 9 — the "copy" didn't protect the inner lists
```

## Unpacking

Multiple assignment and star-expressions let you destructure sequences without indexing, which is both more readable and less error-prone than manual index math.

```python
x, y = 1, 2
x, y = y, x                  # swap without a temp variable — tuple packing/unpacking

first, *rest = [1, 2, 3, 4]      # first = 1, rest = [2, 3, 4]
*init, last = [1, 2, 3, 4]         # init = [1, 2, 3], last = 4
a, *mid, z = [1, 2, 3, 4, 5]          # a = 1, mid = [2, 3, 4], z = 5

# Exactly one starred name is allowed per unpacking; it always binds a list.
a, *b, c = (1, 2)               # a = 1, b = [], c = 2 — b can be empty
```

Unpacking also drives idiomatic iteration over pairs — most commonly `dict.items()` and `enumerate()`:

```python
scores = {"alice": 90, "bob": 85}
for name, score in scores.items():
    print(name, score)

for index, value in enumerate(["x", "y", "z"], start=1):
    print(index, value)          # 1 x / 2 y / 3 z
```

A function call spreads a sequence into positional arguments with `*` and a mapping into keyword arguments with `**`:

```python
def greet(name, greeting="Hello"):
    return f"{greeting}, {name}!"

args = ("Ada",)
kwargs = {"greeting": "Hi"}
greet(*args, **kwargs)   # "Hi, Ada!"
```

---
**🔍 AI Code Review Corner**

*Would you approve this in a PR?*

```python
def parse_row(row):
    # row is a CSV line like "id,name,age,city,country"
    id, name, age, city, country = row.split(",")
    return {"id": id, "name": name, "age": int(age)}
```

<details>
<summary>What's wrong — click to reveal</summary>

Two issues. First, unpacking into exactly five names means any row with a different field count raises `ValueError: too many/not enough values to unpack` — brittle for real-world CSV data that might have an extra trailing field or a missing one. Second, `id` shadows the builtin `id()` function for the rest of the enclosing scope, which is a classic AI-generated naming smell. Use a star-target to be tolerant of extra columns, and rename the variable.

```python
def parse_row(row):
    row_id, name, age, city, *extra = row.split(",")
    return {"id": row_id, "name": name, "age": int(age)}
```

</details>
---

## Comprehensions

A comprehension is a `for` loop and (optionally) a filter, condensed into an expression. Reading one is a matter of mentally re-expanding it into the loop form.

```python
squares = [n * n for n in range(10)]                      # list
evens = {n for n in range(20) if n % 2 == 0}                  # set
lookup = {n: n * n for n in range(5)}                            # dict
lazy = (n * n for n in range(10))                                  # generator — see Chapter 6

# Re-expanded, `squares` is:
squares = []
for n in range(10):
    squares.append(n * n)
```

The generator form `(n * n for n in range(10))` looks almost identical to the list comprehension but builds nothing eagerly — it's an iterator, consumed once, covered in depth in Chapter 6. In review, the parenthesized form passed directly as a sole function argument doesn't even need extra parens: `sum(n * n for n in range(10))`.

Nested comprehensions read left-to-right in the same order you'd write nested `for` loops:

```python
pairs = [(x, y) for x in range(3) for y in range(2)]
# equivalent to:
pairs = []
for x in range(3):
    for y in range(2):
        pairs.append((x, y))

# Flattening a matrix — outer loop first, inner loop second, same order as written:
matrix = [[1, 2, 3], [4, 5, 6]]
flat = [value for row in matrix for value in row]   # [1, 2, 3, 4, 5, 6]
```

A comprehension that nests a *comprehension inside brackets* (rather than chaining `for` clauses) builds a structure, not a flat sequence — this is the form that trips people up in review because it looks similar but behaves completely differently:

```python
grid = [[r * 3 + c for c in range(3)] for r in range(3)]
# grid = [[0, 1, 2], [3, 4, 5], [6, 7, 8]]  — a list of lists
```

The walrus operator `:=` (assignment expression, Python 3.8+) lets a comprehension bind and reuse a computed value without calling the expensive function twice:

```python
# Without walrus: compute expensive() twice per item that passes the filter.
results = [expensive(x) for x in data if expensive(x) is not None]

# With walrus: compute once, bind to y, filter and use y.
results = [y for x in data if (y := expensive(x)) is not None]
```

That's the walrus's primary legitimate use in comprehensions — deduplicating a repeated call. Outside comprehensions it's often just a style choice (`if (n := len(items)) > 10:`), but inside one, catch the double-call pattern above as a real inefficiency, not just a style nit.

**Trace It**

```python
data = [1, 2, 3, 4, 5, 6]
result = {x: [y for y in data if y != x] for x in data if x % 2 == 0}
print(result[2])
```

<details>
<summary>Reveal answer</summary>

`[1, 3, 4, 5, 6]`

The outer comprehension builds a dict keyed by even numbers from `data` (2, 4, 6). For each such key `x`, the value is a list of every element in `data` except `x` itself. For `x = 2`, that's every element other than 2: `[1, 3, 4, 5, 6]`.

</details>

## String Formatting and Text vs. Bytes

Three formatting mechanisms coexist in Python codebases, and you need to recognize all three even though only one is preferred for new code.

```python
name, count = "widgets", 3

f"{name}: {count} in stock"          # f-string (3.6+) — preferred: inline, fast, readable
"{}: {} in stock".format(name, count)   # .format() — still common in older/generated code
"%s: %d in stock" % (name, count)          # %-formatting — legacy, still used for logging
```

f-strings support format specs and even inline expressions/calls, which is where review attention matters:

```python
pi = 3.14159265
f"{pi:.2f}"              # "3.14"
f"{pi:>10.2f}"             # "      3.14" — right-aligned, width 10
f"{count=}"                  # "count=3" — debug-print shortcut (3.8+), shows name AND value
f"{name.upper()}"               # method calls work inline
```

The `%-formatting` style survives specifically in logging calls (`logger.info("%s failed", name)`), and that survival is *intentional*, not legacy sloppiness — the logging module only formats the string if the log level is enabled, deferring the cost. An f-string passed to a logger call (`logger.info(f"{name} failed")`) always pays the formatting cost even when the log line is filtered out. This is a real, specific AI-code-review catch.

---
**🔍 AI Code Review Corner**

*Would you approve this in a PR?*

```python
import logging
logger = logging.getLogger(__name__)

def process(record):
    logger.debug(f"Processing record {record.id} with payload {record.large_payload}")
    ...
```

<details>
<summary>What's wrong — click to reveal</summary>

The f-string is evaluated eagerly — `record.large_payload` gets stringified on every call, even when `DEBUG` logging is disabled in production (the common case). That can be a significant, easily-missed cost for large payloads. Use the logging module's lazy `%`-style substitution instead, which only formats when the message will actually be emitted.

```python
def process(record):
    logger.debug("Processing record %s with payload %s", record.id, record.large_payload)
    ...
```

</details>
---

Text (`str`) and bytes (`bytes`) are distinct types in Python 3 and don't silently coerce — this is a frequent source of `TypeError` in generated I/O code. `str` is a sequence of Unicode code points; `bytes` is a sequence of integers (0-255), typically the raw form read from a file, socket, or subprocess opened without text mode.

```python
text = "café"
encoded = text.encode("utf-8")     # b'caf\xc3\xa9' — bytes, note é becomes 2 bytes
encoded.decode("utf-8")               # "café" — back to str

text + b"x"                              # TypeError: can only concatenate str (not "bytes") to str
```

`len()` diverges too — `len("café")` is 4 (code points) while `len("café".encode("utf-8"))` is 5 (bytes), because `é` is two UTF-8 bytes. Code that reads a file in binary mode (`open(path, "rb")`) and then does string operations on the result without decoding first is a very common generated-code bug, usually surfacing as `TypeError: a bytes-like object is required, not 'str'` or the reverse.

## Idiomatic Patterns Worth Recognizing on Sight

**EAFP vs. LBYL.** Python favors "Easier to Ask Forgiveness than Permission" — try the operation, catch the exception — over "Look Before You Leap" — check preconditions first. EAFP wins in Python largely because it avoids a race between the check and the use (another process could delete a file between an `os.path.exists()` check and the subsequent `open()`), and because the exception mechanism is fast for the common (success) path.

```python
# LBYL — has a race window, and does the lookup twice on the success path
if "key" in config:
    value = config["key"]
else:
    value = default

# EAFP — one lookup, no race window
try:
    value = config["key"]
except KeyError:
    value = default

# Idiomatic EAFP shortcut for this exact case:
value = config.get("key", default)
```

Reviewers should distinguish *legitimate* EAFP from a bare `try/except` used to paper over a bug — catching `Exception` broadly to suppress an error you haven't diagnosed is not the same idiom, even though it looks superficially similar (this distinction gets a full treatment in Chapter 7).

**`enumerate` over manual counters.**

```python
# Generated code sometimes does this:
i = 0
for item in items:
    print(i, item)
    i += 1

# Idiomatic:
for i, item in enumerate(items):
    print(i, item)
```

**`zip` for parallel iteration**, which stops at the shortest input — a detail worth checking when the inputs might be different lengths and silent truncation would hide a bug:

```python
names = ["a", "b", "c"]
scores = [1, 2]
list(zip(names, scores))         # [('a', 1), ('b', 2)] — 'c' silently dropped

from itertools import zip_longest
list(zip_longest(names, scores, fillvalue=None))   # [('a',1),('b',2),('c',None)]
```

**`sorted` with a `key` function** instead of a custom comparator — always prefer `key` over writing `cmp`-style logic, and recognize `key=lambda x: (a, b)` as sorting by multiple fields with tuple comparison:

```python
people = [{"name": "Bo", "age": 30}, {"name": "Al", "age": 30}, {"name": "Cy", "age": 25}]
sorted(people, key=lambda p: (p["age"], p["name"]))
# sorted by age first, then name — [Cy/25, Al/30, Bo/30]

sorted(people, key=lambda p: p["age"], reverse=True)   # descending, still stable
```

Stability matters here: Python's `sort` is guaranteed stable, so a second `sorted()` call on an already-sorted list, keyed on a different field, is a legitimate and common way to achieve a multi-level sort without a tuple key — recognize it rather than flagging it as redundant.

**Ternary expressions and chained comparisons** compress common conditionals, but only up to a point:

```python
status = "adult" if age >= 18 else "minor"     # ternary — fine at this complexity
0 < x < 100                                        # chained comparison: (0 < x) and (x < 100)
```

Nested ternaries (`"a" if x else "b" if y else "c"`) are technically valid but a real review smell — they read poorly and generated code produces them more than humans do because the model is optimizing for compactness, not clarity. Flag anything beyond one level.

## A Preview of `collections`: Counter, defaultdict, deque

Chapter 10 covers the standard library in depth; these three show up so often in idiomatic code that you need to recognize the pattern now.

```python
from collections import Counter, defaultdict, deque

# Counter — tallying without manual dict bookkeeping
words = ["a", "b", "a", "c", "b", "a"]
counts = Counter(words)              # Counter({'a': 3, 'b': 2, 'c': 1})
counts.most_common(2)                   # [('a', 3), ('b', 2)]

# defaultdict — grouping without checking "if key not in d"
groups = defaultdict(list)
for word in ["apple", "avocado", "banana", "blueberry"]:
    groups[word[0]].append(word)
# groups == {'a': ['apple', 'avocado'], 'b': ['banana', 'blueberry']}

# deque — O(1) appends/pops from BOTH ends, unlike list's O(n) pop(0)
queue = deque()
queue.append("task1")
queue.append("task2")
queue.popleft()          # "task1" — O(1), not O(n) like list.pop(0)
```

The pattern to catch in review: a hand-rolled `if key not in d: d[key] = []` immediately before `d[key].append(...)` is exactly what `defaultdict` exists to eliminate, and a list used purely as a two-ended queue (`append` + `pop(0)`) is exactly what `deque` exists to fix.

---
**🔍 AI Code Review Corner**

*Would you approve this in a PR?*

```python
def group_by_length(words):
    groups = {}
    for word in words:
        key = len(word)
        if key not in groups:
            groups[key] = []
        groups[key].append(word)
    return groups
```

<details>
<summary>What's wrong — click to reveal</summary>

Not a bug, but a missed idiom worth flagging in review of AI-generated code: this is the textbook `defaultdict` pattern, written out manually. It's correct but noisier than it needs to be, and the manual `if key not in groups` check is exactly the kind of boilerplate that signals the author (human or model) wasn't reaching for the standard-library tool built for this.

```python
from collections import defaultdict

def group_by_length(words):
    groups = defaultdict(list)
    for word in words:
        groups[len(word)].append(word)
    return groups
```

</details>
---

**Trace It**

```python
def add_item(item, bucket=[]):
    bucket.append(item)
    return bucket

a = add_item("x")
b = add_item("y")
print(a)
print(b)
print(a is b)
```

<details>
<summary>Reveal answer</summary>

```text
['x', 'y']
['x', 'y']
True
```

Default argument values are evaluated **once**, at function definition time, not on each call. `bucket=[]` creates a single list object that's reused across every call that doesn't pass its own `bucket` — so `a` and `b` are literally the same list, mutated twice. This is one of the most notorious Python gotchas, and it shows up in AI-generated code constantly because the syntax looks like it should mean "a fresh empty list each time." The fix is `bucket=None` with `if bucket is None: bucket = []` inside the function body.

</details>

## Chapter Review Checklist

- [ ] Is a `list` being used for repeated membership testing (`in`) where a `set` would turn an O(n) scan into O(1)?
- [ ] Is `list.pop(0)` or `list.insert(0, x)` being used in a loop, where a `collections.deque` would avoid the O(n) shift?
- [ ] Does a mutable default argument (`def f(x, items=[])` or `items={}`) appear anywhere? It's almost always a bug.
- [ ] Do slice-based "copies" of nested/mutable structures assume a deep copy when they're actually shallow?
- [ ] Does unpacking assume an exact element count (`a, b, c = seq`) against data whose length isn't guaranteed, without a star-target or length check?
- [ ] Are nested comprehensions (bracket-in-bracket, or more than 2 `for` clauses) readable at a glance, or should they be a loop instead?
- [ ] Is the walrus operator (`:=`) inside a comprehension eliminating a genuine duplicate computation, or just there for style?
- [ ] Are f-strings used inside `logger.debug`/`logger.info` calls, forcing eager formatting even when the log level would suppress the message?
- [ ] Is code mixing `str` and `bytes` without an explicit `.encode()`/`.decode()` boundary?
- [ ] Where a `try/except` appears, is it genuine EAFP (avoiding a check/use race, e.g. dict/file access) or a broad `except` hiding an undiagnosed bug?
- [ ] Does a hand-written "if key not in dict: dict[key] = default_value" pattern appear where `defaultdict` or `Counter` would be clearer?
- [ ] Does `sorted(..., key=...)` do the right thing when multiple sort fields matter — via a tuple key or successive stable sorts?

## Quick Recap

- Pick containers by access pattern: `set`/`dict` for O(1) membership and lookup, `list` for ordered/indexed access, `deque` for two-ended queues, `tuple`/`frozenset` when you need hashability or immutability.
- Slicing clamps instead of raising on out-of-range bounds, and produces shallow copies — both are common sources of silent bugs.
- Star-unpacking (`a, *b, c = seq`) is more robust than fixed-count unpacking against variable-length data.
- Comprehensions are loops in disguise; bracket-in-bracket nesting builds structure, chained `for` clauses flatten — read them by mentally re-expanding to loops.
- The walrus operator's best comprehension use is eliminating a duplicate expensive call inside a filter.
- Prefer f-strings for general formatting, but lazy `%`-style substitution for logging calls, and never mix `str` and `bytes` without an explicit encode/decode boundary.
- EAFP (`try`/`except`) beats LBYL (`if`/check-then-use`) in Python because it avoids check-then-use races and is fast on the success path — but a broad `except` used to mask an undiagnosed error is not the same idiom.
- `Counter`, `defaultdict`, and `deque` replace common hand-rolled loop patterns (tallying, grouping, two-ended queues) — recognize the manual version as a missed idiom in review.
