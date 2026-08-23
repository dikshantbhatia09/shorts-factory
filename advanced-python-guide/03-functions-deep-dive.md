# Chapter 3: Functions Deep Dive

**Estimated study time:** 2 hours

## Learning Objectives

- You'll be able to recognize when a function is being used as a first-class object (passed, returned, stored) and judge whether that indirection is earning its keep.
- You'll be able to read any parameter signature — including `/` and `*` markers, `*args`, and `**kwargs` — and state exactly what call shapes it accepts and rejects.
- You'll be able to spot the classic late-binding closure bug in loop-generated callbacks and recognize the two standard fixes.
- You'll be able to judge whether a `lambda` in a code review should really be a named `def`.
- You'll be able to explain what `@decorator` desugars to, trace execution order through stacked decorators, and identify a decorator that's missing `functools.wraps`.
- You'll be able to evaluate whether `functools.lru_cache`, `partial`, or `singledispatch` is being applied correctly and safely in a given snippet.

## Functions as First-Class Objects

In Python, a function is just an object like any other — it has a type (`function`), it lives on the heap, it can be assigned to a variable, stored in a data structure, passed as an argument, or returned from another function. This is the foundation everything else in this chapter builds on: decorators, callbacks, strategy patterns, and the `functools` toolkit all exploit the fact that functions are values.

```python
def shout(text: str) -> str:
    return text.upper() + "!"

def whisper(text: str) -> str:
    return text.lower() + "..."

# Functions stored in a dict, dispatched by key — no if/elif chain needed.
STYLES = {"shout": shout, "whisper": whisper}

def render(text: str, style: str) -> str:
    return STYLES[style](text)

print(render("Hello", "shout"))    # HELLO!
print(render("Hello", "whisper"))  # hello...
```

A **higher-order function** either takes a function as an argument, returns one, or both. `sorted(key=...)`, `map`, `filter`, and every decorator you'll see later are higher-order functions. When reviewing code, the key question isn't "is this allowed?" — it always is — but "does passing a function here make the code clearer, or is it obfuscation for its own sake?" `sorted(people, key=lambda p: p.age)` is clear. A five-level chain of functions returning functions that return functions, with no docstring explaining the shape, is a review flag.

```python
def make_multiplier(factor: int):
    def multiply(x: int) -> int:
        return x * factor
    return multiply

double = make_multiplier(2)
triple = make_multiplier(3)
print(double(5), triple(5))  # 10 15
```

`make_multiplier` returns a function — this is the first hint of a **closure**, covered in detail below.

## `*args`, `**kwargs`, and Signature Design

`*args` collects extra positional arguments into a tuple; `**kwargs` collects extra keyword arguments into a dict. They let a function accept a variable number of inputs, and they're essential for wrapper functions (decorators, proxies) that need to forward an arbitrary call through unchanged.

```python
def trace_call(func_name: str, *args, **kwargs) -> None:
    arg_repr = ", ".join(repr(a) for a in args)
    kwarg_repr = ", ".join(f"{k}={v!r}" for k, v in kwargs.items())
    all_args = ", ".join(filter(None, [arg_repr, kwarg_repr]))
    print(f"{func_name}({all_args})")

trace_call("connect", "localhost", port=5432, timeout=30)
# connect('localhost', port=5432, timeout=30)
```

The unpacking operators work in reverse at the call site too: `*seq` spreads an iterable into positional arguments, `**mapping` spreads a dict into keyword arguments.

```python
def send(host: str, port: int, *, retries: int = 3) -> str:
    return f"sending to {host}:{port} (retries={retries})"

addr = ("localhost", 5432)
opts = {"retries": 5}
send(*addr, **opts)  # 'sending to localhost:5432 (retries=5)'
```

### Positional-only and keyword-only parameters

A signature can restrict *how* a parameter may be passed using two markers:

- Everything before `/` is **positional-only** — callers cannot use the parameter name.
- Everything after a bare `*` is **keyword-only** — callers must use the parameter name.

```python
def resize(image, /, width, height, *, keep_aspect=True):
    ...

resize(img, 800, 600)                       # OK — width, height positional
resize(img, width=800, height=600)          # OK too — width/height allow either
resize(image=img, width=800, height=600)    # TypeError — image is positional-only
resize(img, 800, 600, True)                 # TypeError — keep_aspect is keyword-only
```

Why bother? Two reasons that matter when you're *reviewing* library and API code rather than writing greenfield scripts:

1. **Positional-only** lets a library author rename an internal parameter later without breaking callers, since no one could have called it by name. `str.replace`, `len`, and most built-ins are positional-only for this reason — that's why `len(obj=x)` fails.
2. **Keyword-only** forces callers to be explicit at call sites where positional order would be ambiguous or dangerous — `retries=3` reads unambiguously, `resize(img, 800, 600, True)` does not tell you what `True` means without checking the signature.

| Marker | Parameters affected | Caller must use |
|---|---|---|
| (none) | any parameter without `/` or `*` | name or position, either works |
| `/` | everything before it | position only |
| `*` | everything after it | name only |

When you review a public function signature that takes several same-typed arguments (multiple `int` or `bool` flags, say), a missing `*` before those flags is worth flagging — it's an invitation for a caller to pass them in the wrong order silently.

## Closures, `nonlocal`, and the Late-Binding Trap

A **closure** is a function that remembers the variables from the enclosing scope in which it was defined, even after that scope has finished executing. `make_multiplier` above is a closure: `multiply` keeps a reference to `factor` long after `make_multiplier` has returned. Python implements this via **cell objects** — the compiler notices `factor` is used in a nested function and stores it in a shared cell that both scopes point to, rather than a plain local slot.

To *rebind* (not just read) an enclosing variable from within a nested function, you need `nonlocal`:

```python
def make_counter():
    count = 0
    def increment():
        nonlocal count
        count += 1
        return count
    return increment

counter = make_counter()
print(counter(), counter(), counter())  # 1 2 3
```

Without `nonlocal`, `count += 1` inside `increment` would raise `UnboundLocalError` — assigning to a name anywhere in a function body makes Python treat it as local to that function unless told otherwise, and it would try to read `count` before assigning it.

### The classic late-binding bug

This is one of the most common real-world Python bugs, and it shows up constantly in AI-generated code that builds callbacks or handlers in a loop:

```python
handlers = []
for i in range(3):
    def handler():
        return i
    handlers.append(handler)

print([h() for h in handlers])  # [2, 2, 2] — NOT [0, 1, 2]!
```

Every `handler` closure captures the *variable* `i`, not its value at definition time. By the time any handler is called, the loop has finished and `i` is `2` for all three. This is **late binding**: the name lookup happens at call time, not creation time.

Two standard fixes:

```python
# Fix 1: default-argument trick — evaluated once, at def time, per iteration.
handlers = []
for i in range(3):
    def handler(i=i):
        return i
    handlers.append(handler)
print([h() for h in handlers])  # [0, 1, 2]

# Fix 2: a factory function that creates a fresh scope per call.
def make_handler(i):
    def handler():
        return i
    return handler

handlers = [make_handler(i) for i in range(3)]
print([h() for h in handlers])  # [0, 1, 2]
```

Fix 1 works because default argument values are evaluated exactly once, when the `def` statement executes — so each loop iteration bakes in that iteration's `i`. Fix 2 works because each call to `make_handler` creates a brand-new local scope with its own `i`, so each returned closure captures a distinct cell.

---
**🔍 AI Code Review Corner**

*An AI assistant was asked to build a list of validator functions, one per field name. Would you approve this?*

```python
def build_validators(field_names):
    validators = []
    for name in field_names:
        def validate(value):
            if not value:
                raise ValueError(f"{name} is required")
        validators.append(validate)
    return validators

required_fields = build_validators(["email", "username", "password"])
required_fields[0]("")  # which field name shows up in the error?
```

<details>
<summary>What's wrong — click to reveal</summary>

Classic late binding: every `validate` closure shares the same `name` cell, which ends up holding `"password"` (the last value from the loop) by the time any validator runs. Calling `required_fields[0]("")` raises `ValueError: password is required` instead of `email is required`. Fix with a default-argument capture or a factory function.

```python
def build_validators(field_names):
    validators = []
    for name in field_names:
        def validate(value, name=name):   # capture name's current value now
            if not value:
                raise ValueError(f"{name} is required")
        validators.append(validate)
    return validators
```

</details>
---

**Trace It**

```python
multipliers = [lambda x: x * i for i in range(4)]
print([m(10) for m in multipliers])
```

<details>
<summary>Reveal answer</summary>

`[30, 30, 30, 30]`. Same late-binding trap, just with a list comprehension instead of a `for` loop — the comprehension still runs the loop body (here, the `lambda`) once per iteration, but all four lambdas close over the same `i`, which is `3` once the comprehension finishes. It has nothing to do with `lambda` specifically; any closure built this way behaves identically.

</details>

## Lambda: What It's For, and When It Isn't

`lambda` creates a small anonymous function restricted to a single expression — no statements, no annotations beyond the basics, no docstring. Its entire justification is inline use as a throwaway `key=` or `default=` argument where defining a named function elsewhere would separate the logic from its one use site.

```python
people = [("Ana", 34), ("Sam", 29), ("Kai", 41)]
people.sort(key=lambda person: person[1])   # sort by age
```

That's a legitimate use. Where `lambda` becomes a code smell:

```python
# Bad: named lambda — just use def, it gets a real name for tracebacks.
calculate_tax = lambda income: income * 0.21

# Bad: multi-purpose logic crammed into a lambda via and/or tricks.
classify = lambda score: "pass" if score >= 60 else "fail"

# Bad: lambda that's hard to read at the call site.
sorted(records, key=lambda r: (r.dept, -r.salary, r.name.lower()))
```

The first is a strict downgrade from `def calculate_tax(income): return income * 0.21` — a `def` gives you a proper `__name__` for stack traces and debuggers, supports a docstring, and is no more verbose in any way that matters. The third example isn't wrong, but a reviewer should ask whether a named `def sort_key(record)` with a comment would make the sort criteria more discoverable. The general review rule: **`lambda` for a genuinely trivial, disposable expression passed inline; `def` for anything you'd want to name, test, or debug independently.**

## `functools` Essentials

The `functools` module is where Python keeps its higher-order-function toolkit. Five members come up constantly in real code.

### `functools.wraps` — and why decorators need it

Before decorators, you need to see the problem `wraps` solves. A plain decorator that wraps a function loses its identity:

```python
def logged(func):
    def wrapper(*args, **kwargs):
        print(f"calling {func.__name__}")
        return func(*args, **kwargs)
    return wrapper

@logged
def add(a, b):
    """Add two numbers."""
    return a + b

print(add.__name__)  # 'wrapper'  <- wrong! lost the real name
print(add.__doc__)   # None      <- lost the docstring too
```

`functools.wraps` copies `__name__`, `__doc__`, `__module__`, and other metadata from the wrapped function onto the wrapper, and also sets `__wrapped__` so introspection tools (and `inspect.signature`) can see through the wrapper:

```python
from functools import wraps

def logged(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        print(f"calling {func.__name__}")
        return func(*args, **kwargs)
    return wrapper

@logged
def add(a, b):
    """Add two numbers."""
    return a + b

print(add.__name__, add.__doc__)  # add Add two numbers.
```

A decorator without `@wraps` is one of the single most common defects in AI-generated decorator code — it's easy to write, works fine in the happy path, and silently breaks debugging, documentation generation, and anything that inspects `__name__`.

### `functools.partial` — pre-filling arguments

`partial` returns a new callable with some arguments already bound, without writing a wrapper `def` by hand.

```python
from functools import partial

def power(base, exponent):
    return base ** exponent

square = partial(power, exponent=2)
cube = partial(power, exponent=3)
print(square(5), cube(5))  # 25 125
```

This is the idiomatic replacement for `lambda base: power(base, exponent=2)` — it's more efficient (no extra Python frame at call time), and it prints usefully in a traceback (`functools.partial(<function power>, exponent=2)`).

### `functools.reduce` — cumulative folding

`reduce(function, iterable, initializer)` applies a two-argument function cumulatively, left to right, collapsing an iterable to a single value.

```python
from functools import reduce

totals = [120, 45, 78, 200]
grand_total = reduce(lambda acc, x: acc + x, totals, 0)
print(grand_total)  # 443
```

For simple sums and products, prefer the builtins `sum()` and `math.prod()` — they're clearer and faster. `reduce` earns its place when the combining logic is genuinely custom (merging dictionaries, folding a pipeline of transformations) and a `for` loop with an accumulator would be less clear than the fold.

### `functools.lru_cache` / `functools.cache` — memoization

`lru_cache` memoizes a function's return value keyed by its arguments, trading memory for avoiding recomputation. `functools.cache` (3.9+) is `lru_cache(maxsize=None)` — an unbounded cache — under a shorter name.

```python
from functools import lru_cache

@lru_cache(maxsize=128)
def fibonacci(n: int) -> int:
    if n < 2:
        return n
    return fibonacci(n - 1) + fibonacci(n - 2)

fibonacci(35)  # fast — without caching this is exponential-time
print(fibonacci.cache_info())  # CacheInfo(hits=..., misses=..., maxsize=128, currsize=...)
```

The catches a reviewer should check for:

- **Arguments must be hashable.** `lru_cache` uses the arguments as a dict key; passing a `list` or `dict` raises `TypeError`.
- **It caches per-process, forever (or until `maxsize` evicts).** Decorating a method whose result depends on mutable object state, or a function whose result should expire (a price lookup, a token), is a bug — the cache will happily return stale data.
- **On instance methods, `self` becomes part of the cache key**, which means the cache holds a reference to `self` and keeps every cached instance alive — a subtle memory leak in long-running services. Prefer caching a module-level function or using an explicit cache keyed off immutable fields instead of decorating `self`-taking methods carelessly.

### `functools.singledispatch` — type-based overloading

Python doesn't have method overloading by argument type the way Java or C++ do, but `singledispatch` gives you a clean pattern for "do something different depending on the runtime type of the first argument," replacing an `isinstance` chain.

```python
from functools import singledispatch

@singledispatch
def render(value) -> str:
    return f"<unknown: {value!r}>"

@render.register
def _(value: int) -> str:
    return f"<int: {value}>"

@render.register
def _(value: list) -> str:
    return "<list: " + ", ".join(render(v) for v in value) + ">"

print(render(42))        # <int: 42>
print(render([1, "x"]))  # <list: <int: 1>, <unknown: 'x'>>
```

Each `@render.register` adds a specialized implementation keyed off a type annotation. This is more extensible than a hand-rolled `if isinstance(value, int): ... elif isinstance(value, list): ...` chain — new types can register a handler from *anywhere*, including other modules, without touching the original function.

## Decorators From First Principles

A decorator is just syntax sugar. `@decorator` above a `def` is exactly equivalent to reassigning the name after defining it:

```python
@decorator
def func():
    ...

# is exactly the same as:

def func():
    ...
func = decorator(func)
```

`decorator` is called with the original function as its only argument, and whatever it returns is bound to the name `func`. That's the entire mechanism — everything else (stacking, arguments, class-based decorators) is built from this one substitution rule.

### Stacking decorators

```python
@decorator_a
@decorator_b
def func():
    ...

# equivalent to:
func = decorator_a(decorator_b(func))
```

Decorators apply bottom-up: `decorator_b` wraps `func` first, then `decorator_a` wraps the result. But at *call time*, execution goes top-down through the wrappers before reaching the original body — `decorator_a`'s wrapper code runs first, then calls into `decorator_b`'s wrapper, which then calls the real `func`. This ordering matters for anything with side effects: a `@timed` decorator stacked outside a `@retry` decorator times the retries included; stacked inside, it times only the last attempt.

### Decorators that take arguments

A decorator factory is a function that *returns* a decorator. This adds one more layer of nesting: the outer function takes the decorator's own arguments, the middle function is the actual decorator (it takes the target function), and the inner function is the wrapper.

```python
from functools import wraps
import time

def retry(times: int, delay: float = 1.0):
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            last_exc = None
            for attempt in range(1, times + 1):
                try:
                    return func(*args, **kwargs)
                except Exception as exc:
                    last_exc = exc
                    print(f"attempt {attempt} failed: {exc}")
                    time.sleep(delay)
            raise last_exc
        return wrapper
    return decorator

@retry(times=3, delay=0.5)
def flaky_call():
    ...
```

`@retry(times=3, delay=0.5)` first calls `retry(3, 0.5)`, which returns `decorator`; *that* is what actually gets applied to `flaky_call`. This is why `retry(times=3)` needs the parentheses and a bare `retry` (without a call) would not work as a decorator here — `retry` itself takes `(times, delay)`, not a function.

### Class-based decorators

Any object with a `__call__` method can act as a decorator, and this is preferable when the decorator needs to hold state across calls (a counter, a cache, configuration) in a way that's clearer as attributes than as closure variables.

```python
class CountCalls:
    def __init__(self, func):
        self.func = func
        self.calls = 0
        functools.update_wrapper(self, func)  # like @wraps, for classes

    def __call__(self, *args, **kwargs):
        self.calls += 1
        return self.func(*args, **kwargs)

@CountCalls
def greet(name):
    return f"Hello, {name}"

greet("Ana"); greet("Sam")
print(greet.calls)  # 2
```

`@CountCalls` on `greet` is again just `greet = CountCalls(greet)` — `greet` is now an *instance* of `CountCalls`, and calling `greet("Ana")` invokes `CountCalls.__call__`. `functools.update_wrapper` is the function form of `@wraps`, used here because there's no inner function to decorate with `@wraps` directly.

---
**🔍 AI Code Review Corner**

*A generated caching decorator for expensive lookups. Would you ship this?*

```python
def cache_result(func):
    def wrapper(*args, **kwargs):
        key = str(args) + str(kwargs)
        if key not in wrapper.cache:
            wrapper.cache[key] = func(*args, **kwargs)
        return wrapper.cache[key]
    wrapper.cache = {}
    return wrapper

@cache_result
def get_user_profile(user_id):
    return fetch_from_database(user_id)
```

<details>
<summary>What's wrong — click to reveal</summary>

Two issues. First, no `@functools.wraps(func)` — `get_user_profile.__name__` becomes `'wrapper'`, breaking introspection and any logging that reports function names. Second, the cache never expires or bounds its size, so `get_user_profile.cache` grows without limit for the life of the process — a slow memory leak in a long-running server. `functools.lru_cache(maxsize=...)` solves both problems in one line and is battle-tested.

```python
from functools import lru_cache

@lru_cache(maxsize=1000)
def get_user_profile(user_id):
    return fetch_from_database(user_id)
```

</details>
---

---
**🔍 AI Code Review Corner**

*A quick "make it type-only" validator, generated on request. Would you approve this signature?*

```python
def create_report(title, start_date, end_date, format, include_charts, verbose):
    ...

create_report("Q3 Summary", "2026-07-01", "2026-09-30", "pdf", True, False)
```

<details>
<summary>What's wrong — click to reveal</summary>

Two trailing `bool` positional parameters (`True, False`) are unreadable at the call site — nothing tells a reader which flag is which without checking the signature. This is exactly the case keyword-only parameters exist for: force `include_charts` and `verbose` (and arguably `format`) to be passed by name so misordering them raises `TypeError` instead of silently swapping behavior.

```python
def create_report(title, start_date, end_date, *, format="pdf",
                   include_charts=True, verbose=False):
    ...

create_report("Q3 Summary", "2026-07-01", "2026-09-30",
               include_charts=True, verbose=False)
```

</details>
---

## Chapter Review Checklist

- [ ] Does every wrapper function inside a decorator use `*args, **kwargs` (or a signature that genuinely matches the wrapped function) so it forwards arbitrary calls correctly?
- [ ] Does every function-based decorator apply `@functools.wraps(func)` to the inner wrapper, preserving `__name__`, `__doc__`, and `__wrapped__`?
- [ ] Are functions defined inside a loop (for callbacks, handlers, or validators) checked for the late-binding closure bug — do they capture the loop variable by value, not by reference?
- [ ] Do multi-flag or same-typed-argument signatures use a `*` to force keyword-only calling, preventing silent positional mix-ups?
- [ ] Is a library-style function's first argument marked positional-only (`/`) where renaming it later shouldn't be a breaking change?
- [ ] Is every `lambda` genuinely a one-off, single-expression use — and would any of them read better as a named `def` with a docstring?
- [ ] Is `functools.reduce` used only where the combining logic is non-trivial, rather than reinventing `sum()`, `math.prod()`, or a simple loop?
- [ ] Are `functools.lru_cache`/`cache` applied only to functions with hashable arguments and pure (side-effect-free, non-expiring) results?
- [ ] Does an `lru_cache`-decorated method risk keeping `self` — and therefore whole object graphs — alive for the life of the cache?
- [ ] For type-based branching logic (an `isinstance` chain three or more cases deep), would `functools.singledispatch` be clearer and more extensible?
- [ ] When decorators are stacked, does the applied order (`@a` above `@b`) actually produce the intended runtime behavior (e.g., timing wrapping retries vs. retries wrapping timing)?
- [ ] Do decorator factories (decorators that take arguments) get called with parentheses at the use site — `@retry(times=3)`, not `@retry`?

## Quick Recap

- Functions are objects: they can be stored, passed, and returned, which is what makes decorators, callbacks, and dispatch-by-dict possible.
- `*args`/`**kwargs` collect and forward arbitrary arguments; the same `*`/`**` syntax unpacks a sequence or mapping at a call site.
- `/` in a signature marks positional-only parameters (protects internal names from becoming API); `*` marks keyword-only parameters (forces clarity at call sites).
- Closures capture variables by reference, not value — the late-binding bug (`for i in range(3): def f(): return i`) is the single most common closure mistake, fixed with a default-argument capture or a factory function.
- Use `lambda` only for genuinely disposable single-expression callbacks; anything you'd want to name, test, or debug should be a `def`.
- `functools` gives you `partial` (pre-bound arguments), `reduce` (custom folds), `wraps`/`update_wrapper` (preserve metadata through wrapping), `lru_cache`/`cache` (memoization — mind hashability, staleness, and `self` retention), and `singledispatch` (type-based overloading without an `isinstance` chain).
- `@decorator` above a `def` is literally `func = decorator(func)`; a decorator that takes arguments needs one extra layer — a factory function returning the actual decorator.
- Stacked decorators apply bottom-up but execute top-down at call time — the order changes what each wrapper actually observes.
