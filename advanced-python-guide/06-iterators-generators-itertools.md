# Chapter 6: Iterators, Generators & Itertools

**Estimated study time:** 2 hours

## Learning Objectives

- You'll be able to explain what makes an object iterable versus an iterator, and spot code that confuses the two.
- You'll be able to trace a generator function's execution across multiple `next()` calls, including where it pauses and what state it retains.
- You'll be able to judge whether a piece of code should use a list, a generator expression, or a generator function, based on memory and reuse tradeoffs.
- You'll be able to recognize `yield from` delegation and explain what it does that a manual loop doesn't.
- You'll be able to read `itertools`-based pipelines and predict their output without running them, including where laziness changes behavior.
- You'll be able to spot common AI-generated bugs involving exhausted iterators, accidental eager evaluation, and infinite generators without a bound.

## The Iterator Protocol

Every `for` loop in Python is syntactic sugar over a two-method protocol. Understanding the protocol matters because a huge amount of "magic" — generators, comprehensions, `itertools`, async iteration in Chapter 9 — is just this protocol wearing different clothes.

An **iterable** is anything with an `__iter__` method that returns an **iterator**. An iterator is anything with a `__next__` method that returns the next value, and raises `StopIteration` when exhausted. Iterators are also required to implement `__iter__` returning `self`, which is what makes an iterator itself iterable — you can hand an iterator to a `for` loop directly.

```python
class Countdown:
    def __init__(self, start):
        self.start = start

    def __iter__(self):
        return CountdownIterator(self.start)


class CountdownIterator:
    def __init__(self, current):
        self.current = current

    def __iter__(self):
        return self

    def __next__(self):
        if self.current <= 0:
            raise StopIteration
        self.current -= 1
        return self.current + 1


for n in Countdown(3):
    print(n)  # 3, 2, 1
```

Notice the split: `Countdown` is the *iterable* — a reusable container-like object — and `CountdownIterator` is the *iterator* — a one-shot, stateful cursor. This separation is what lets you iterate over the same `Countdown` object twice and get fresh output both times, because each `for` loop calls `__iter__` again and gets a brand-new iterator with its own `current`.

The built-in `iter()` and `next()` functions are just thin wrappers that call `__iter__()` and `__next__()`:

```python
it = iter(Countdown(2))
print(next(it))  # 2
print(next(it))  # 1
print(next(it))  # raises StopIteration
```

A `for` loop is exactly this loop, written for you:

```python
def manual_for(iterable, body):
    it = iter(iterable)
    while True:
        try:
            item = next(it)
        except StopIteration:
            break
        body(item)
```

The single most common bug in AI-generated iterator code is collapsing the iterable/iterator distinction — making a class that is *only* an iterator (no separate `__iter__` that returns a new cursor), which works fine the first time it's looped over and then silently produces nothing the second time.

---
**🔍 AI Code Review Corner**

*Would you approve this in a PR? It "passes" the one test that iterates once.*

```python
class Batches:
    """Yields fixed-size batches from a list."""
    def __init__(self, data, size):
        self.data = data
        self.size = size
        self.index = 0

    def __iter__(self):
        return self

    def __next__(self):
        if self.index >= len(self.data):
            raise StopIteration
        batch = self.data[self.index:self.index + self.size]
        self.index += self.size
        return batch


batches = Batches(list(range(10)), 3)
for b in batches:
    print(b)
for b in batches:  # runs a second time, e.g. in another part of the pipeline
    print(b)
```

<details>
<summary>What's wrong — click to reveal</summary>

`Batches` merges the iterable and iterator roles: `__iter__` returns `self` instead of a fresh cursor, so `self.index` is mutated in place. The first loop exhausts it, and the second loop prints nothing at all — no error, just silent, wrong output. Any object meant to be iterated more than once needs `__iter__` to return a new iterator (or the class needs to be a generator function instead, which naturally supports this).

```python
class Batches:
    def __init__(self, data, size):
        self.data = data
        self.size = size

    def __iter__(self):
        index = 0
        while index < len(self.data):
            yield self.data[index:index + self.size]
            index += self.size
```

This version is also shorter: `__iter__` is now a generator function (see below), so it needs no separate iterator class at all.

</details>
---

## Generator Functions: Lazy by Construction

A function containing `yield` anywhere in its body is a **generator function**. Calling it doesn't run any of the body — it returns a generator object, which is an iterator that implements the protocol above automatically. The body only executes as you pull values via `next()`, and execution *pauses* at each `yield`, resuming exactly where it left off on the next call.

```python
def countdown(start):
    print(f"starting from {start}")
    while start > 0:
        yield start
        start -= 1
    print("done")


gen = countdown(3)
print("created, nothing has run yet")
print(next(gen))  # prints "starting from 3", then returns 3
print(next(gen))  # returns 2
print(next(gen))  # returns 1
print(next(gen))  # prints "done", then raises StopIteration
```

Trace this carefully: the `print("starting from 3")` line does not execute at call time — it executes on the *first* `next()`. This is the core distinction between a generator function and a regular function: a regular function's body runs to completion the instant you call it; a generator function's body is a suspended coroutine that advances one `yield` at a time, retaining every local variable across suspensions.

### Trace It

Predict exactly what this prints, in order, before expanding.

```python
def tracer():
    for i in range(3):
        x = yield i
        print(f"received: {x}")

gen = tracer()
print(next(gen))
print(gen.send("a"))
print(gen.send("b"))
```

<details><summary>Reveal answer</summary>

```text
0
received: a
1
received: b
2
```

`next(gen)` runs until the first `yield i`, which yields `0` — `x` is not assigned yet. `gen.send("a")` resumes execution *at* that `yield` expression, making it evaluate to `"a"`, so `x = "a"`, prints `received: a`, then loops to the next `yield i`, yielding `1`. The pattern repeats. `send()` is how you push a value *into* a generator, not just pull one out — it's the mechanism coroutine-style generators use, though for straightforward pipelines `next()`/iteration is all you need.

</details>

### Why laziness matters: memory

The entire reason to reach for a generator instead of building a list is that a generator produces values one at a time, on demand, and never holds the whole sequence in memory at once.

```python
def squares_list(n):
    return [i * i for i in range(n)]     # builds and holds n ints in memory

def squares_gen(n):
    for i in range(n):
        yield i * i                       # holds one int at a time
```

For `n = 10`, the difference is irrelevant. For `n = 100_000_000`, `squares_list` allocates a list holding a hundred million integers before returning anything, while `squares_gen` returns instantly and produces values as something consumes them. This is the difference between "can process a file that's larger than RAM" and "crashes the process." Any time you see code building a list purely to iterate over it once and discard it — `for x in [f(i) for i in huge_range]:` — that's a candidate for a generator.

### Generator expressions

The comprehension syntax you saw in Chapter 2 has a lazy sibling: drop the square brackets for parentheses, and you get a generator expression instead of a list.

```python
squares = (i * i for i in range(1_000_000))   # no memory allocated for the values yet
total = sum(squares)                           # values are produced and consumed one at a time
```

A generator expression is exactly equivalent to a small generator function, just spelled inline. It's the right choice when you need a one-off lazy sequence and don't need a name for the logic; a full generator function is better once the logic has multiple steps, needs a docstring, or is reused.

One easy-to-miss trap: passing a generator expression as the *sole* argument to a function doesn't need extra parentheses.

```python
total = sum(i * i for i in range(10))   # fine — one set of parens does double duty
max_val = max((i * i for i in range(10)), default=0)  # needs its own parens alongside `default`
```

### Generators are single-use

Because a generator is an iterator, not an iterable-that-produces-iterators, it can only be consumed once. This trips people up constantly:

```python
gen = (x for x in range(5))
print(list(gen))   # [0, 1, 2, 3, 4]
print(list(gen))   # [] — already exhausted, no error, just empty
```

If you need to iterate the same data multiple times, either keep it as a list/tuple, or keep a *callable* (function or class with `__iter__`) that produces a fresh generator each time it's invoked, as in the corrected `Batches` example above.

## `yield from`: Delegating to a Sub-Iterable

`yield from` hands control of a generator's yielding to another iterable, transparently forwarding every value it produces (and, more subtly, forwarding sent values and exceptions back in the other direction — relevant mainly for coroutine-style generators, out of scope here).

```python
def flatten(nested):
    for item in nested:
        if isinstance(item, list):
            yield from flatten(item)   # delegate to the recursive call
        else:
            yield item


list(flatten([1, [2, 3, [4, 5]], 6]))  # [1, 2, 3, 4, 5, 6]
```

Without `yield from`, you'd have to write the delegation manually:

```python
def flatten_manual(nested):
    for item in nested:
        if isinstance(item, list):
            for sub_item in flatten_manual(item):
                yield sub_item          # equivalent, but noisier and slower
        else:
            yield item
```

`yield from` is not just sugar for that inner loop — it's the idiomatic signal that "this generator's real job here is to defer entirely to another iterable," and it's what lets you compose generators cleanly: a generator that partly generates its own values and partly reuses another generator's output.

```python
def numbered_lines(path):
    with open(path) as f:
        yield from enumerate(f, start=1)   # delegate straight to enumerate's iterator
```

## Infinite Generators

Because generators are lazy, nothing stops one from producing values forever — the only thing that matters is whether the *consumer* stops asking for more.

```python
def naturals():
    n = 1
    while True:
        yield n
        n += 1
```

`naturals()` never raises `StopIteration` on its own. It's only usable if paired with something that limits consumption — `itertools.islice`, a `break` inside a `for` loop, or `zip` with a finite iterable (`zip` stops at the shortest input). An infinite generator with no bound anywhere in the calling code is a hang waiting to happen, and it's a pattern worth specifically scanning for in AI-generated code, since infinite generators are a natural, "clean-looking" way to model counters, ID sequences, or retry backoff schedules — and just as natural a place to forget the bound.

```python
from itertools import islice

first_five = list(islice(naturals(), 5))   # [1, 2, 3, 4, 5] — the only thing bounding it
```

## A Tour of `itertools`

`itertools` is the standard library's toolbox of composable, lazy iterator building blocks — every function returns an iterator, none of them build an intermediate list, and they're designed to be chained together. Fluency here is largely about pattern recognition: knowing which tool matches which shape of problem when you're reading someone else's pipeline.

| Function | Shape | What it does |
|---|---|---|
| `chain(*iterables)` | many → one | Concatenates iterables lazily, one after another |
| `islice(it, stop)` / `islice(it, start, stop, step)` | slice | Slices any iterator like `it[start:stop:step]`, without indexing support |
| `groupby(it, key)` | one → groups | Groups *consecutive* runs of equal keys |
| `product(*iterables, repeat=1)` | cartesian | All combinations across multiple iterables |
| `permutations(it, r)` | ordered subsets | All orderings of length `r`, no repeats |
| `combinations(it, r)` | unordered subsets | All length-`r` subsets, order-independent, no repeats |
| `tee(it, n)` | fork | Splits one iterator into `n` independent ones |
| `accumulate(it, func)` | running fold | Running totals (or running result of any binary function) |

### `chain` and `islice`

```python
from itertools import chain, islice

logs_today = ["error: disk full", "warn: retry"]
logs_yesterday = ["info: startup"]
all_logs = chain(logs_yesterday, logs_today)   # lazy concatenation, no copy
print(list(all_logs))  # ['info: startup', 'error: disk full', 'warn: retry']

# islice bounds an otherwise-infinite or huge iterator without indexing it
first_three_errors = islice((l for l in all_logs if "error" in l), 3)
```

`islice` does *not* support negative indices — it can't, because it never knows how long the underlying iterator is until it's exhausted it, and by then it's too late to go backward. If you see `islice(it, -1, None)` in generated code, that's a bug: it will raise `ValueError`.

### `groupby` — the one everyone gets wrong

`groupby` only groups *consecutive* equal keys, exactly like the Unix `uniq` command. It does not group by key across the whole sequence the way a `dict`-building loop or `pandas.groupby` would.

```python
from itertools import groupby

data = [("a", 1), ("b", 2), ("a", 3)]
for key, group in groupby(data, key=lambda pair: pair[0]):
    print(key, list(group))
```

```text
a [('a', 1)]
b [('b', 2)]
a [('a', 3)]
```

The `"a"` key appears twice because the two `"a"` entries aren't adjacent. The fix, almost always, is to sort by the same key first:

```python
data_sorted = sorted(data, key=lambda pair: pair[0])
for key, group in groupby(data_sorted, key=lambda pair: pair[0]):
    print(key, list(group))
# a [('a', 1), ('a', 3)]
# b [('b', 2)]
```

There's a second trap layered on top: the `group` object `groupby` yields is itself a lazy iterator tied to the *outer* iteration — it becomes invalid once you advance to the next group. Collecting groups into a list of lists eagerly (`list(group)` inside the loop, not after it) is mandatory if you need to keep them around.

---
**🔍 AI Code Review Corner**

*This looks like standard `groupby` usage — trace what `results` actually holds.*

```python
from itertools import groupby

events = [("gpu", 12), ("cpu", 5), ("gpu", 9), ("cpu", 3)]

results = {}
for key, group in groupby(events, key=lambda e: e[0]):
    results[key] = list(group)

print(results)
```

<details>
<summary>What's wrong — click to reveal</summary>

`events` isn't sorted by key, so `groupby` sees four separate runs: `gpu`, `cpu`, `gpu`, `cpu`. The dict assignment `results[key] = ...` overwrites each key's earlier entry, so `results` ends up with only the *last* run for each key — `{'gpu': [('gpu', 9)], 'cpu': [('cpu', 3)]}` — silently dropping the first `gpu` and `cpu` entries. This is exactly the "looks like `groupby`" bug: it runs without error and produces a plausible-looking dict that is quietly wrong.

```python
events_sorted = sorted(events, key=lambda e: e[0])
results = {
    key: [count for _, count in group]
    for key, group in groupby(events_sorted, key=lambda e: e[0])
}
# {'cpu': [5, 3], 'gpu': [12, 9]}
```

</details>
---

### `product`, `permutations`, `combinations`

These three cover the combinatorics you'd otherwise write nested loops for.

```python
from itertools import product, permutations, combinations

sizes = ["S", "M", "L"]
colors = ["red", "blue"]
list(product(sizes, colors))
# [('S','red'), ('S','blue'), ('M','red'), ('M','blue'), ('L','red'), ('L','blue')]

list(permutations([1, 2, 3], 2))
# [(1,2), (1,3), (2,1), (2,3), (3,1), (3,2)]  -- order matters, (1,2) != (2,1)

list(combinations([1, 2, 3], 2))
# [(1,2), (1,3), (2,3)]  -- order doesn't matter, no (2,1) duplicate
```

`product(iterable, repeat=n)` is the idiom for "every possible combination of `n` slots drawn from the same set" — e.g. `product(range(10), repeat=3)` for every 3-digit combination — and is a common, correct replacement for three nested `for` loops.

### `tee` — forking an iterator

`tee(it, n)` splits one iterator into `n` iterators that each yield the same sequence independently.

```python
from itertools import tee

original = (x for x in range(5))
evens_src, odds_src = tee(original, 2)
evens = (x for x in evens_src if x % 2 == 0)
odds = (x for x in odds_src if x % 2 != 0)
```

The catch: `tee` works by buffering internally. If one branch is consumed far ahead of the other, that buffer grows — potentially without bound — because `tee` has to hold every value the slower branch hasn't reached yet. `tee` is for feeding two consumers that advance at roughly the same pace, not for "look ahead a lot on one branch." And once you call `tee` on `original`, you should stop using `original` directly — its position is now shared, undefined territory.

### `accumulate` — running folds

```python
from itertools import accumulate
import operator

balances = [100, -20, 50, -30]
running_total = list(accumulate(balances))            # [100, 80, 130, 100]
running_max = list(accumulate(balances, operator.mul)) # products: [100, -2000, -100000, 3000000]
running_peak = list(accumulate(balances, max))          # running maximum: [100, 100, 100, 100]
```

`accumulate` is `functools.reduce`'s lazy, incremental cousin — `reduce` gives you only the final result, `accumulate` gives you every intermediate result along the way, which is exactly what you want for things like running balances, cumulative distributions, or progress percentages.

## Composable, Lazy Pipelines

The payoff for understanding all of the above is being able to read (and write) a chain of generators as a single, memory-flat pipeline — data flows through stage by stage, one item at a time, with nothing fully materialized until something forces it to be.

```python
def read_lines(path):
    with open(path) as f:
        for line in f:
            yield line.rstrip("\n")

def parse_csv_row(lines):
    for line in lines:
        yield line.split(",")

def filter_valid(rows):
    for row in rows:
        if len(row) == 3 and row[2].isdigit():
            yield row

def to_records(rows):
    for row in rows:
        name, category, amount = row
        yield {"name": name, "category": category, "amount": int(amount)}

def total_by_category(records):
    totals = {}
    for r in records:
        totals[r["category"]] = totals.get(r["category"], 0) + r["amount"]
    return totals


pipeline = to_records(filter_valid(parse_csv_row(read_lines("sales.csv"))))
totals = total_by_category(pipeline)   # only this line forces any actual reading
```

Nothing in this pipeline reads a byte of `sales.csv` until `total_by_category` starts pulling values, and at any instant only one line is "in flight" through all four stages — the file can be gigabytes and peak memory stays flat. This is the generator equivalent of a Unix pipe (`cat file | cut | grep | awk`), and it's worth reading it that way: each stage is a filter that consumes an iterator and produces one, and the whole thing does no work until the final consumer (here, the `dict`-building loop) starts asking for values.

The reviewing judgment call is knowing when *not* to do this. If a downstream stage needs to iterate the data more than once (e.g., compute a mean, which needs a sum and a count, or needs the max before it can normalize), a generator pipeline forces an awkward choice — buffer it into a list anyway (losing the memory benefit) or recompute the source. When multiple passes are needed, materializing early with a list is usually the more honest, more readable design.

## Chapter Review Checklist

- [ ] Does a custom iterable class implement `__iter__` returning a *new* iterator each time, rather than acting as its own single-use iterator?
- [ ] Is a generator being iterated more than once anywhere, expecting it to "reset" — it won't, and the second pass silently yields nothing?
- [ ] Is a large, one-time-use sequence being built as a list (`[... for ... in ...]`) when a generator expression `(... for ... in ...)` would avoid materializing it?
- [ ] Does every infinite generator (`while True: yield ...`) have a clear, present bound at its call site — `islice`, a `break`, or a finite co-iterable?
- [ ] Is `itertools.groupby` used on unsorted data, or on data sorted by a different key than the one passed to `groupby`?
- [ ] Are the group iterators from `groupby` consumed (e.g. via `list()`) before the loop advances to the next group, not stashed for later?
- [ ] Does `islice` get used with a negative stop/start, which it doesn't support?
- [ ] Is `itertools.tee` used where one branch will run far ahead of the other, risking unbounded internal buffering?
- [ ] Where a pipeline needs more than one pass over the data (mean, normalization, sorting by a computed value), has it been correctly materialized into a list instead of staying lazy?
- [ ] Does `yield from` appear where it should — delegating cleanly to a sub-generator or sub-iterable — rather than a manual `for ... yield` loop that adds nothing?
- [ ] Is a generator function's side effect (a `print`, a file write, a mutation) assumed to run at call time, when it actually only runs once iteration begins?

## Quick Recap

- Iterables produce iterators via `__iter__`; iterators produce values via `__next__` and signal completion with `StopIteration` — a `for` loop is this protocol automated.
- A function with `yield` in its body becomes a generator function: calling it does nothing until iterated, and execution pauses/resumes at each `yield`, retaining local state.
- Generators are lazy — they hold one value at a time in memory instead of a whole sequence — which is what makes them viable for huge or infinite data.
- Generators (and iterators generally) are single-use; iterate one twice and the second pass silently yields nothing.
- `yield from` delegates yielding to another iterable, the idiomatic way to compose or recurse through generators.
- `itertools` provides lazy, composable building blocks — `chain`, `islice`, `groupby`, `product`/`permutations`/`combinations`, `tee`, `accumulate` — each with a specific shape and specific gotchas (`groupby` needs pre-sorted input, `islice` has no negative indices, `tee` can buffer unboundedly).
- Chaining generator functions builds a lazy pipeline that processes one item at a time end-to-end, flat in memory — but multi-pass operations need an intentional, honest materialization point instead.
