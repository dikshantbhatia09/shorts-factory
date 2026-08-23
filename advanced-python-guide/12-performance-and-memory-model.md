# Chapter 12: Performance & the Memory Model

**Estimated study time:** 2 hours

## Learning Objectives

- You'll be able to explain what `id()` and `is` actually tell you about an object, and recognize when code incorrectly relies on identity instead of equality.
- You'll be able to read reference-counting and cyclic-GC behavior well enough to judge whether a piece of code risks memory growth from reference cycles or unbounded caches.
- You'll be able to interpret `timeit` and `cProfile` output — including `cumtime` vs `tottime` and call counts — to identify where time is actually going in a profile.
- You'll be able to spot the classic quadratic-blowup traps in Python code (string concatenation in loops, `in` on a list, accidental O(n²) nesting) by eye, without running anything.
- You'll be able to judge whether a slow piece of code calls for micro-optimization, vectorization (NumPy), or a rewrite in a compiled extension — and explain the tradeoff to someone who reaches for the wrong one.

## Reference Counting, `id()`, and Object Identity

CPython's primary memory management strategy is reference counting. Every object carries a count of how many references point to it; when that count hits zero, the object is deallocated immediately. This is why closing a file object or dropping the last reference to a large list frees memory *right away* in CPython, without waiting for a garbage collection pass — a behavior programmers coming from JVM or V8-backed languages often don't expect and that AI-generated code sometimes reasons about incorrectly (assuming a "later, sometime" GC model everywhere).

`id()` returns a unique integer for an object's identity — in CPython, this is the object's memory address for the object's lifetime. `is` compares identity (`id(a) == id(b)`), not value equality. This is the source of one of the most common category of subtle bugs in AI-written code: using `is` where `==` was meant.

```python
a = [1, 2, 3]
b = [1, 2, 3]
print(a == b)   # True — same contents
print(a is b)   # False — two distinct list objects
print(id(a), id(b))  # different addresses

c = a
print(a is c)   # True — c is the same object as a
```

`is` is correct for exactly a narrow set of cases: comparing against singletons (`None`, and by convention `True`/`False`), checking sentinel objects you constructed yourself, and identity-sensitive code like `functools.lru_cache` internals. Everywhere else, `is` is either a bug or an accident that happens to work.

### Small-int and string interning

CPython caches small integers (-5 to 256 inclusive) as singletons at startup, and it interns some string literals (short identifier-like strings, string constants in the same code object) to save memory and speed up comparisons. This produces a trap: code that appears to test `is` correctly in a REPL session can pass, then fail in production on values outside the cached range.

```python
x = 100
y = 100
print(x is y)   # True — small ints are cached

x = 1000
y = 1000
print(x is y)   # False (usually) — outside the interned range,
                # two separate int objects were built

s1 = "hello"
s2 = "hello"
print(s1 is s2)  # True — compile-time literal interning

s3 = "".join(["hel", "lo"])
print(s1 is s3)  # False — built at runtime, not interned
```

This is exactly the kind of code where an AI-generated snippet "happens to work" on the small test the model traced through mentally, then breaks on real data. Treat `is` used for value comparison as a bug regardless of whether the demo passes — the reviewer's job is to notice the fragile assumption, not just replicate the same in-range test.

### Mutability revisited through a memory lens

Chapter 2 covered mutable vs immutable types behaviorally. The memory-model version of that story: mutating an object in place changes what every reference to it sees, because there's still exactly one object — only its contents changed, `id()` is unchanged. Rebinding a name to a new value never affects other references, because a new object is created and only the one name is repointed.

```python
def append_item(lst, item):
    lst.append(item)   # mutates the object the caller passed in

def reassign(lst, item):
    lst = lst + [item]  # binds a NEW list to the local name `lst`;
                         # caller's list is untouched

original = [1, 2]
append_item(original, 3)
print(original)   # [1, 2, 3] — mutated in place

reassign(original, 4)
print(original)   # [1, 2, 3] — unchanged; reassign only rebound its local
```

Reviewing code for this distinction matters most at function boundaries: does a function mutate its argument (a side effect the caller must expect) or does it rebind a local (harmless to the caller, but easy to mistake for a mutation when skimming)? `id(lst)` before and after a call is the fastest way to check by hand.

## Reference Cycles and the Cyclic Garbage Collector

Reference counting alone cannot reclaim objects that reference each other in a cycle — their counts never reach zero even when nothing outside the cycle points to them. CPython's cyclic GC (the `gc` module) exists specifically to find and collect these cycles. It runs periodically, based on allocation thresholds, tracking "container" objects (things that can hold references to other objects: lists, dicts, class instances, etc.).

```python
import gc

class Node:
    def __init__(self, name):
        self.name = name
        self.parent = None
        self.children = []

    def __repr__(self):
        return f"Node({self.name})"

parent = Node("parent")
child = Node("child")
parent.children.append(child)
child.parent = parent          # cycle: parent -> child -> parent

del parent, child               # refcounts drop but don't reach 0 (cycle)
collected = gc.collect()        # cyclic GC finds and frees the cycle
print(collected)                # number of objects collected (> 0)
```

Two practical review implications. First, `__del__` methods interacting with cycles used to be a real hazard (pre-3.4, cyclic objects with `__del__` couldn't be collected at all); modern CPython handles this, but a `__del__` that has side effects (closing a socket, logging, releasing a lock) firing at a GC-determined, non-deterministic time is still worth flagging — prefer explicit cleanup via a context manager (Chapter 7) over relying on `__del__` for anything that matters. Second, long-lived caches and observer/listener patterns are the most common real-world source of cycles (a cache dict holding objects that hold a back-reference to the cache, or an object registered as an observer of something that also references it back) — when reviewing a service that leaks memory slowly, reference cycles combined with objects that also implement `__del__`, or objects large enough that waiting for a periodic GC pass matters, are the first thing to suspect. `gc.get_referrers()` and `sys.getrefcount()` are the tools for tracing a suspected leak by hand.

---
**🔍 AI Code Review Corner**

*This helper is meant to deduplicate items cheaply. Would you approve it?*

```python
def unique_ids(records):
    seen = []
    result = []
    for r in records:
        if r["id"] not in seen:
            seen.append(r["id"])
            result.append(r)
    return result
```

<details>
<summary>What's wrong — click to reveal</summary>

`r["id"] not in seen` is a linear scan of a list, run once per record — O(n) work inside an O(n) loop, so the whole function is O(n²). It looks correct and passes any small test case, which is exactly why AI-generated code produces this pattern so often. Swap `seen` for a `set`, whose membership test is O(1) average case.

```python
def unique_ids(records):
    seen = set()
    result = []
    for r in records:
        if r["id"] not in seen:
            seen.add(r["id"])
            result.append(r)
    return result
```

On 10,000 records this is the difference between a near-instant function and one that visibly hangs.

</details>
---

## Profiling: `timeit` and `cProfile`

Guessing where time goes is unreliable even for experienced engineers — profile before optimizing, always. Two tools cover almost every case: `timeit` for "which of these two snippets is faster," and `cProfile` for "where in this whole program is the time going."

### `timeit`: micro-benchmarks

`timeit` runs a snippet many times in a loop, minimizing the effect of one-off noise (cache warmup, other processes), and reports total or per-call time.

```python
import timeit

setup = "data = list(range(10_000))"

list_membership = timeit.timeit(
    "9999 in data", setup=setup, number=1000
)
set_membership = timeit.timeit(
    "9999 in data_set",
    setup=setup + "; data_set = set(data)",
    number=1000,
)
print(f"list: {list_membership:.4f}s  set: {set_membership:.4f}s")
# list: ~0.5-1s   set: ~0.0001s  — often several hundred times faster
```

From the command line, `python -m timeit -s "data=list(range(10_000))" "9999 in data"` does the same without writing a script — useful for a quick sanity check while reviewing a PR's claimed optimization. The key discipline: only trust a `timeit` comparison run on realistic input sizes; an optimization that wins on a 10-element list can lose on a 10-million-element one, and vice versa.

### `cProfile`: whole-program profiling

`cProfile` instruments every function call and reports counts and cumulative time, which is what you want when you don't already know where the bottleneck is.

```python
import cProfile
import pstats

def slow_join(strings):
    result = ""
    for s in strings:
        result += s          # quadratic — see next section
    return result

def fast_join(strings):
    return "".join(strings)

def run():
    data = [str(i) for i in range(20_000)]
    slow_join(data)
    fast_join(data)

profiler = cProfile.Profile()
profiler.enable()
run()
profiler.disable()

stats = pstats.Stats(profiler).sort_stats("cumulative")
stats.print_stats(5)
```

Reading the output correctly is the whole skill:

| Column | Meaning |
|---|---|
| `ncalls` | how many times the function was called |
| `tottime` | time spent *in this function alone*, excluding calls it made to other functions |
| `percall` (next to tottime) | `tottime / ncalls` |
| `cumtime` | time spent in this function *and everything it called* |
| `percall` (next to cumtime) | `cumtime / ncalls` |

A function with high `cumtime` but low `tottime` is a thin wrapper around expensive callees — look at what it calls. A function with high `tottime` is where the CPU actually spends its cycles — that's your optimization target. `ncalls` far higher than you'd intuitively expect (a helper called 2 million times for a 10,000-item input) is itself a red flag for an accidental quadratic algorithm — more on that below. For sorting output, `sort_stats("tottime")` surfaces the true hotspots; `sort_stats("cumulative")` surfaces where wall-clock time concentrates at a higher level, which is usually the better first view.

### A note on memory profiling

`cProfile` measures time, not memory. When the question is "why does this process use 4GB" rather than "why is this slow," reach for `tracemalloc` (standard library, tracks allocations and can diff two snapshots to show exactly which lines grew) or the third-party `memory_profiler` / `memray` for line-by-line or whole-process memory timelines. This chapter won't go deep on memory profiling workflow, but knowing it's a *separate axis* from CPU profiling — a function can be fast and memory-hungry, or slow and memory-light — is itself a review-relevant fact: don't accept "I profiled it" as proof of anything if the actual complaint was memory growth.

## Common Performance Traps

### String concatenation in a loop

Strings are immutable (Chapter 2). `result += s` in a loop doesn't extend `result` in place — it builds an entirely new string object every iteration, copying everything accumulated so far. Over `n` iterations that's O(n²) total character copies.

```python
# O(n^2): each += allocates a new string and copies everything so far
def build_bad(words):
    result = ""
    for w in words:
        result += w + " "
    return result

# O(n): one allocation, str.join does the accounting internally
def build_good(words):
    return " ".join(words)
```

`str.join` is not a stylistic preference — it changes the asymptotic complexity. This is one of the single most common patterns AI-generated code gets wrong, because `+=` reads as the "obvious" way to accumulate and is correct for lists (`list.append` is amortized O(1)) — the mistake is applying the same mental model to an immutable type.

### Membership checks against a list instead of a set/dict

Already shown above: `x in some_list` is O(n); `x in some_set` or `x in some_dict` is O(1) average case, because sets and dicts are hash tables (Chapter 2). Any code that does repeated membership testing against a collection built once and queried many times should build that collection as a `set` (or use a `dict` if it needs an associated value), never leave it as a `list`.

### Unnecessary copying

Slicing a list (`lst[:]`), concatenating with `+`, or calling `list(x)` all build a new list and copy every element. This is sometimes necessary (you genuinely need an independent copy to mutate safely) but AI-generated code frequently does it reflexively — "just to be safe" — inside a hot loop, turning an O(1) or O(n) operation into an O(n) one repeated n times.

```python
# Copies the whole list on every call — O(n) per call, O(n^2) total
# if called once per element of a loop over the same data.
def contains_negative(nums):
    snapshot = nums[:]          # unnecessary copy — nothing mutates it
    return any(n < 0 for n in snapshot)
```

The tell when reviewing: a copy (`[:]`, `.copy()`, `list(...)`, `dict(...)`) followed only by read operations, with nothing that mutates the copy. If nothing in the function needs an independent copy, the copy is pure waste. The opposite mistake — passing a mutable object around and having a distant function silently mutate the caller's data — is the reason copies get added defensively in the first place; the real fix is usually to make functions clearly either mutating or non-mutating (Chapter 3's discussion of function contracts), not to copy everywhere out of caution.

## Big-O Intuition Applied Directly to Code Review

The most valuable performance-review skill isn't running a profiler — it's reading nested loops and recognizing the shape of the work without executing anything. A `for` loop nested inside another `for` loop over the same or comparably-sized data is O(n²) unless one of the loops is bounded by a small constant. This shows up disguised in several common forms:

```python
# Disguised nested loop #1: membership test inside a loop over a list
def find_duplicates(items):
    dupes = []
    for i, item in enumerate(items):
        if item in items[i + 1:]:   # slices + scans — hidden inner loop
            dupes.append(item)
    return dupes

# Disguised nested loop #2: a function call that itself loops,
# called once per outer iteration
def total_matches(query_words, documents):
    total = 0
    for word in query_words:
        for doc in documents:
            if word in doc.split():   # doc.split() re-tokenizes every time
                total += 1
    return total
```

The second example has a further trap layered on: `doc.split()` re-does tokenization work on every pass through the outer loop, even though `documents` doesn't change — that's redundant O(n·m) work that could be precomputed once as O(m) and then reused, on top of the O(n·m) comparison structure that may be inherent to the problem.

The review habit to build: for any loop, ask "what is the size of what I'm iterating, and does anything inside this loop body itself scale with the size of the data?" A single loop calling an O(1) operation is O(n) — fine. A single loop calling something that is secretly O(n) (a list membership check, an unindexed `.find()` over another growing structure, a linear search through a file) is O(n²) — and it will look identical to the O(n) version in a code review unless you trace what the inner operation costs. This is precisely the failure mode of AI-generated code under a diff review: the diff shows one new loop, it looks small and local, and the reviewer approves it without asking what the *body* of that loop costs when multiplied by the loop's likely iteration count in production data, not test data.

---
**🔍 AI Code Review Corner**

*A logging helper deduplicates events before writing them out. Any concerns?*

```python
def dedupe_events(events, already_sent):
    """already_sent is a list of event ids sent in a previous batch."""
    new_events = []
    for event in events:
        if event["id"] not in already_sent:
            new_events.append(event)
            already_sent.append(event["id"])
    return new_events
```

<details>
<summary>What's wrong — click to reveal</summary>

Same quadratic shape as before, but harder to spot because `already_sent` is a parameter, not a local — a reviewer has to notice it's used with `in` and mutated with `.append()`, which only works efficiently as a `set`. If callers depend on `already_sent` staying a list (e.g., they persist it as JSON), convert it internally and let the caller keep whatever storage type it needs.

```python
def dedupe_events(events, already_sent):
    """already_sent is a list of event ids sent in a previous batch."""
    sent_set = set(already_sent)
    new_events = []
    for event in events:
        if event["id"] not in sent_set:
            new_events.append(event)
            sent_set.add(event["id"])
    already_sent[:] = sent_set   # update caller's list in place if required
    return new_events
```

</details>
---

**Trace It**

```python
import sys

a = [1, 2, 3]
b = a
c = a[:]

a.append(4)

print(len(a), len(b), len(c))
print(a is b, a is c, a == c)
```

<details>
<summary>Reveal answer</summary>

```text
4 4 3
True False False
```

`b = a` binds a second name to the *same* list object, so `b` sees the append. `c = a[:]` made an independent shallow copy at the time of slicing — three elements — so it does not see the later `append` and no longer equals `a` (which now has four elements). `a is c` is `False` because they are different objects; `a == c` is `False` because their contents now differ, not because of identity.

</details>

## When to Reach for NumPy or a C Extension

Pure-Python micro-optimization has a ceiling: the interpreter's per-operation overhead (bytecode dispatch, boxing every number as a full Python object, dynamic type checks) is roughly constant no matter how cleverly you arrange loops. When a workload is numeric and expressed as operations over large, uniformly-typed arrays, that overhead dominates, and no amount of loop restructuring in pure Python closes the gap to a vectorized implementation.

```python
import time

n = 2_000_000

# Pure Python loop
start = time.perf_counter()
squares = [x * x for x in range(n)]
python_time = time.perf_counter() - start

import numpy as np
# NumPy: the loop happens in compiled C, operating on a contiguous
# typed buffer instead of n separate PyObject ints.
start = time.perf_counter()
arr = np.arange(n)
squares_np = arr * arr
numpy_time = time.perf_counter() - start

print(f"python: {python_time:.4f}s  numpy: {numpy_time:.4f}s")
# numpy is typically 10-50x faster for this kind of bulk numeric work
```

The general decision rule:

| Situation | Reach for |
|---|---|
| Bottleneck is a small, localized hot loop; data isn't uniformly numeric | Restructure the algorithm first (fix the Big-O), then hand-optimize the loop |
| Bottleneck is bulk numeric/array computation (filtering, aggregating, linear algebra) | NumPy / pandas vectorized operations |
| Bottleneck is CPU-bound and vectorization doesn't apply (custom bit-twiddling, tight numeric kernels not expressible as array ops) | A compiled extension: Cython, a Rust extension via PyO3, or `ctypes`/`cffi` around existing C |
| Bottleneck is I/O-bound, not CPU-bound | Concurrency (Chapter 9), not any of the above — vectorizing I/O-bound code does nothing |

The review-relevant judgment call: hand-rolled "optimized" pure-Python numeric code — manual loops over lists of floats with accumulator variables, replicating what NumPy does — is a smell in itself when NumPy is already a dependency. It's usually slower than the vectorized equivalent *and* harder to verify correct, because the reviewer now has to trace loop logic instead of recognizing a standard array operation. Conversely, reaching for Cython or a Rust extension before establishing (via profiling, not guessing) that the bottleneck is genuinely CPU-bound Python-level work — and not, say, an accidental O(n²) algorithm that a five-line fix resolves — is solving the wrong problem with a much bigger tool. Fix the algorithm first; vectorize or drop to C only for the residual cost that a better algorithm can't remove.

## Chapter Review Checklist

- [ ] Is `is`/`is not` used anywhere for value comparison rather than identity comparison (singletons, sentinels)? Flag it even if a quick test with small ints or literal strings happens to pass.
- [ ] Does any function mutate a mutable argument (list, dict, set, custom object) without that being documented or obviously expected by its name/docstring?
- [ ] Are there long-lived caches or observer-style back-references that could form reference cycles, especially combined with a `__del__` method?
- [ ] Is string accumulation done with `+=` in a loop instead of `"".join(...)` or an f-string/list-based build?
- [ ] Is membership testing (`in`) done against a `list` that's built once and queried repeatedly, instead of a `set` or `dict`?
- [ ] Are there copies (`.copy()`, `[:]`, `list(x)`) made where nothing downstream mutates the copy?
- [ ] Does any loop contain, in its body, an operation whose own cost scales with the size of the data (a linear search, a re-computed `.split()`, another loop over comparable-sized data) — an accidental quadratic algorithm hiding behind a single visible `for`?
- [ ] If a PR claims a performance improvement, is there `timeit`/`cProfile` evidence at a realistic data size, not just an assertion?
- [ ] When reading `cProfile` output, does the review distinguish `tottime` (this function's own cost) from `cumtime` (this function plus everything it calls), rather than treating high `cumtime` alone as proof of a hotspot?
- [ ] Is a numeric bottleneck being hand-optimized in pure Python loops when a vectorized NumPy/pandas expression would be both faster and more readable?
- [ ] Is a compiled-extension rewrite being proposed before the algorithm's Big-O has actually been checked and profiling has confirmed CPU-bound Python-level cost as the bottleneck?

## Quick Recap

- CPython reclaims most objects via reference counting immediately on last-reference-drop; the cyclic GC exists specifically to catch reference cycles that counting alone can't free.
- `id()`/`is` test object identity, not value; small-int caching and string interning make `is` on plain values look correct in toy tests while being wrong in general — use `==` for values, `is` only for singletons/sentinels.
- Mutation changes the one object every reference sees; rebinding a name inside a function never affects the caller's reference — check this distinction at every function boundary.
- `timeit` answers "which snippet is faster" on realistic input sizes; `cProfile` answers "where does the time go," and reading it means separating `tottime` (this function alone) from `cumtime` (this function plus its callees).
- `tracemalloc` (or third-party tools) covers memory profiling, a distinct axis from `cProfile`'s time profiling — don't conflate "I profiled it" with either one automatically.
- String `+=` in a loop, list-based membership testing, and reflexive copying are the three most common Python performance traps, and all three are common in AI-generated code because each looks locally idiomatic.
- Spotting an accidental O(n²) means asking, for every loop, whether anything inside its body itself scales with the size of the data — this is a code-reading skill, not a profiling one.
- Fix the algorithm's Big-O first; reach for NumPy/vectorization for bulk numeric work and a compiled extension only for residual CPU-bound cost that a better algorithm and vectorization can't remove — never as the first move.
