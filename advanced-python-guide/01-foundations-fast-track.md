# Chapter 1: Python Foundations, Fast-Track

**Estimated study time:** 2 hours

## Learning Objectives

- You'll be able to explain why a variable in Python is a name bound to an object rather than a container holding a value, and predict aliasing behavior from that model.
- You'll be able to judge when `is` is correct and when `==` is required, and spot code that confuses the two.
- You'll be able to recognize the mutable-default-argument trap in a function signature and explain why it produces stateful, buggy behavior across calls.
- You'll be able to read `match`/`case` structural pattern matching and explain what each pattern binds and matches.
- You'll be able to evaluate whether code follows PEP 8 conventions and articulate why a specific deviation hurts readability or correctness.
- You'll be able to trace truthiness, membership, and loop `else` clauses to predict exact program output without running the code.

## The Interpreter, the REPL, and Scripts

Python code reaches the CPython interpreter through two front doors, and reviewers need to recognize which one a given piece of code assumes. The REPL (`python` or `python3` with no arguments) evaluates one expression or statement at a time and echoes the `repr()` of any expression result — this is why `>>> 3 + 4` prints `7` but `>>> x = 3 + 4` prints nothing. It's a scratchpad for exploring an API, not where production code lives.

Running a `.py` file (`python script.py`) executes the module top to bottom with no automatic echoing — every `print()` call is deliberate. A file can do double duty as both a script and an importable module, which is why you'll see this guard constantly:

```python
def main() -> None:
    print("doing the actual work")

if __name__ == "__main__":
    main()
```

`__name__` is `"__main__"` only when the file is the one Python was invoked on directly; when the same file is imported from elsewhere, `__name__` is the module's dotted name instead, and the `main()` call is skipped. When you review AI-generated scripts, a missing `if __name__ == "__main__":` guard around top-level side effects (network calls, file writes, argument parsing) is a red flag — it means importing the module for testing or reuse will silently re-run those side effects.

## PEP 8, in the Amount You Actually Need

PEP 8 is Python's official style guide, and tooling (formatters like `black`, linters like `ruff`) enforces most of it automatically now — so as a reviewer you're mainly checking for the parts tools *don't* catch: naming conventions that carry meaning.

| Construct | Convention | Example |
|---|---|---|
| Variables, functions | `snake_case` | `user_count`, `parse_config()` |
| Classes | `PascalCase` | `HttpClient` |
| Constants (module-level) | `UPPER_SNAKE_CASE` | `MAX_RETRIES = 3` |
| "Private" attributes | leading underscore | `self._cache` |
| Name-mangled attributes | leading double underscore | `self.__internal` |

The single-underscore prefix is a convention, not enforcement — Python does not stop external code from touching `obj._cache`. The double-underscore prefix on a class attribute *does* trigger real name mangling (`self.__x` inside class `Foo` becomes `self._Foo__x`), which is mostly used to avoid attribute-name collisions in subclasses, not for privacy. If you see AI-generated code using `__x` and expecting it to be inaccessible from outside the class, that's a misunderstanding worth flagging — it's still reachable via `obj._Foo__x`, just deliberately awkward.

Line length (79 or a team's chosen limit like 88 or 100), whitespace around operators, and import ordering are formatter territory — don't spend review time on them if a formatter runs in CI. Spend review time on whether names are truthful: a variable named `users` holding a single `User` object, or a function named `get_user` that also mutates the database, are PEP 8-compliant and still wrong.

## Variables Are Names, Not Boxes

This is the single most important mental model in the chapter, and getting it wrong causes real bugs in AI-generated code. In languages like C, a variable is a labeled box: `x = 5` puts the value 5 into the box named `x`. In Python, every value is an object living somewhere in memory, and a variable is a **name bound to that object**. Assignment doesn't copy a value into a box — it points a name at an object.

```python
a = [1, 2, 3]
b = a          # b is bound to the SAME list object as a
b.append(4)
print(a)       # [1, 2, 3, 4]  <- a "saw" the change, because a and b name the same object
print(a is b)  # True: same object identity
```

Nothing was copied. `a` and `b` are two labels on one list. This is why passing a mutable object into a function and mutating it in place affects the caller's copy too — there is no "the caller's copy," there is one object with (potentially) many names pointing at it.

Rebinding is a different operation from mutating, and confusing the two is a common source of bugs:

```python
def rebind(lst):
    lst = lst + [99]   # creates a NEW list, binds the local name `lst` to it
    return lst

def mutate(lst):
    lst.append(99)      # mutates the EXISTING list in place
    return lst

original = [1, 2, 3]
rebind(original)
print(original)          # [1, 2, 3]  <- unaffected; only the local name changed

mutate(original)
print(original)          # [1, 2, 3, 99]  <- affected; same object was mutated
```

`rebind` reassigns what the local parameter name `lst` points to; the caller's `original` name never moves. `mutate` calls a method that changes the object itself, and every name pointing at that object sees the change.

## Mutability vs. Immutability

Whether an object can be changed in place after creation determines whether it's safe to share, use as a dict key, or hold as default state.

| Type | Mutable? | Notes |
|---|---|---|
| `int`, `float`, `complex`, `bool`, `str`, `tuple`, `frozenset`, `bytes`, `NoneType` | No | Any "modification" produces a new object |
| `list`, `dict`, `set`, `bytearray` | Yes | In-place methods (`.append`, `.update`, `.add`) mutate the same object |
| Most user-defined classes | Yes, by default | Unless you explicitly freeze them (e.g., `frozen=True` dataclasses, covered in Chapter 4) |

Immutable objects give you a useful guarantee for free: if you have a reference to a `str` or `tuple`, no other part of the program can change it out from under you. That's why strings, tuples, and frozensets are hashable and safe as dictionary keys, while lists and dicts are not:

```python
cache = {}
cache[("user", 42)] = "cached result"   # tuple key: fine, tuples are immutable
cache[["user", 42]] = "cached result"   # TypeError: unhashable type: 'list'
```

A tuple's immutability is shallow, though — it locks the *slots*, not what they point to:

```python
t = ([1, 2], "x")
t[0].append(3)     # legal: mutating the LIST inside the tuple
print(t)            # ([1, 2, 3], 'x')
t[0] = [9]           # TypeError: can't reassign a tuple slot
```

This shallow-immutability gap is worth watching for in reviews: code that treats `tuple(some_list_of_lists)` as a deep freeze is wrong.

---
**🔍 AI Code Review Corner**

*This helper function ships as a utility for accumulating results across repeated calls. Would you approve it in a PR?*

```python
def add_log_entry(entry, log=[]):
    log.append(entry)
    return log
```

<details>
<summary>What's wrong — click to reveal</summary>

Default argument values are evaluated **once**, when the `def` statement runs, not on every call. `log=[]` creates a single list object that becomes the default for every call that doesn't pass `log` explicitly — so `add_log_entry("a")` and a later, unrelated `add_log_entry("b")` share and mutate the *same* list, silently accumulating state across calls that look independent. This is one of the most common bugs in AI-generated Python: the model reaches for `[]`/`{}` defaults reflexively because that's idiomatic in other contexts. The fix is the `None`-sentinel pattern:

```python
def add_log_entry(entry, log=None):
    if log is None:
        log = []
    log.append(entry)
    return log
```

Now every call that omits `log` gets a fresh list, because the list construction happens inside the function body, which runs fresh each call — only the default *value* `None` (immutable, harmless to share) is created once.

</details>
---

## Core Built-in Types

You already know what integers, floats, and strings are conceptually; the parts worth being precise about are Python-specific.

`int` has arbitrary precision — no silent overflow, `2 ** 1000` just works and returns an exact integer. `float` is a 64-bit IEEE 754 double, which means it has the usual binary floating-point surprises:

```python
print(0.1 + 0.2)          # 0.30000000000000004
print(0.1 + 0.2 == 0.3)   # False
```

This isn't a Python bug — it's true in essentially every language using IEEE 754 floats — but reviewers should flag direct `==` comparisons between computed floats. The idiomatic check uses a tolerance, or `math.isclose()`:

```python
import math
math.isclose(0.1 + 0.2, 0.3)   # True
```

`bool` is a subclass of `int` — `True == 1` and `False == 0` are both `True`, and `True + True` legally evaluates to `2`. This matters when reading code like `sum(x > 0 for x in values)`, which counts truthy comparisons by summing the resulting booleans as integers — a very common, very Pythonic idiom that looks strange until you know `bool` is an `int` subtype.

`complex` (`3 + 4j`) shows up rarely outside scientific code but is a real built-in type with `.real` and `.imag` attributes — recognize the `j` suffix syntax so it doesn't read as a typo.

`NoneType` has exactly one instance, `None`, which is why identity checks against it are idiomatic (more on that below).

## `is` vs. `==`: Identity vs. Equality

This is the classic Python gotcha, and it follows directly from the names-not-boxes model. `==` asks "do these objects have equal *value*" (by calling `__eq__`, which a class can customize). `is` asks "are these names bound to the *exact same object in memory*" (identity, backed by `id()`).

```python
a = [1, 2, 3]
b = [1, 2, 3]
print(a == b)   # True: same contents
print(a is b)   # False: two distinct list objects
print(a is a)   # True: same object, trivially

x = 1000
y = 1000
print(x == y)   # True
print(x is y)   # Implementation-defined — often False for large ints (see below)
```

The correct rule: **use `==` for value comparison (almost always what you want), and `is` only for identity comparison against singletons** — most commonly `None`, and less commonly `True`/`False` or sentinel objects you've defined yourself.

```python
if value is None:      # idiomatic and correct
    ...
if value == None:       # works, but non-idiomatic, and can misbehave if
                         # value's class overrides __eq__ in a way that
                         # doesn't handle None sensibly
    ...
```

The reason `is None` is preferred over `== None` isn't just style: `None` is a singleton, so identity is the semantically precise question ("is this literally the absence-of-value object?"), and it sidesteps any custom `__eq__` a class might define that could produce a surprising truth value against `None`.

The small-integer trap is worth knowing so you don't over-trust `is` on numbers: CPython caches and reuses integer objects in the range -5 to 256 as a memory optimization, so `x = 5; y = 5; x is y` often prints `True` by implementation accident — but this is **not a language guarantee**, and larger integers, floats, and strings built dynamically (e.g., via concatenation) frequently do *not* share identity even when equal. Never rely on `is` for numeric or string value comparison; treat any code that does as a bug waiting to surface on a different input or a different Python build.

## Truthiness

Every object has a truth value used implicitly in `if`, `while`, and boolean operators, governed by `__bool__` (or `__len__` as a fallback — "empty means falsy"). The falsy set is fixed and worth memorizing exactly:

```python
# All of these are falsy:
bool(None)      # False
bool(False)     # False
bool(0)          # False
bool(0.0)        # False
bool("")         # False
bool([])          # False
bool({})          # False
bool(set())       # False
bool(())          # False
```

Everything else — including a list containing only `[False]`, a string `"0"`, and a nonzero float — is truthy. This is why `if my_list:` (checking emptiness) is preferred over `if len(my_list) > 0:` — it's shorter, and it works uniformly across any type that defines truthiness, not just sized containers.

The membership operators `in` / `not in` test containment and, for `dict`, test key presence (not value presence):

```python
d = {"a": 1, "b": 2}
print("a" in d)        # True: checks keys
print(1 in d)            # False: 1 is a value, not a key
print(1 in d.values())   # True
```

## Control Flow

Standard `if`/`elif`/`else` and `while` need no introduction for an experienced reader. Two Python-specific control-flow features are worth being precise about because AI-generated code uses them in ways that are easy to misread.

**The `for`/`while` ... `else` clause.** The `else` block on a loop runs if the loop completes *without* hitting a `break`. It's rarely used, but when you see it, it's usually implementing a search-and-fallback pattern:

```python
def find_first_negative(numbers):
    for n in numbers:
        if n < 0:
            print(f"found: {n}")
            break
    else:
        print("no negative number found")
```

The `else` here reads naturally as "if the `for` didn't break." It's equivalent to setting a `found = False` flag and checking it after the loop, but more compact — and a reviewer who doesn't know this construct will misread it as "always runs after the loop," which is wrong.

**Structural pattern matching (`match`/`case`, 3.10+).** This is not a switch statement — it matches *structure*, not just equality, and it can bind names as a side effect of a successful match.

```python
def handle(command):
    match command:
        case ["move", direction]:
            print(f"moving {direction}")
        case ["attack", target, *rest] if rest:
            print(f"attacking {target}, with extras {rest}")
        case ["quit"]:
            print("quitting")
        case {"action": "heal", "amount": amount}:
            print(f"healing for {amount}")
        case str() as s if s.startswith("say:"):
            print(f"saying: {s[4:]}")
        case _:
            print("unrecognized command")

handle(["move", "north"])                  # moving north
handle(["attack", "goblin", "sword"])      # attacking goblin, with extras ['sword']
handle({"action": "heal", "amount": 10})   # healing for 10
handle("say:hello")                        # saying: hello
handle(42)                                   # unrecognized command
```

Each `case` pattern can destructure a list or dict, bind a variable (`direction`, `amount`), capture the remainder (`*rest`), guard with an `if` clause, and combine type-checking with binding (`str() as s`). The `_` wildcard is not a variable — it matches anything and binds nothing, and must come last since patterns are tried top to bottom, first match wins. Common misreadings: expecting `case _:` to work as a fallthrough if placed earlier (it would shadow everything after it), and forgetting that a bare name in a pattern (like `direction` above) always *binds*, it never compares — to match against an existing variable's value, you need a guard (`if direction == expected`) or a dotted/enum pattern.

**`Trace It`**

```python
def classify(items):
    for item in items:
        match item:
            case int() | float() as n if n < 0:
                print(f"negative number: {n}")
            case int() | float():
                print("non-negative number")
            case str() as s if not s:
                print("empty string")
            case str():
                print(f"string: {item}")
            case _:
                print("other")

classify([3, -2.5, "", "hi", None])
```

<details>
<summary>Reveal answer</summary>

```text
non-negative number
negative number: -2.5
empty string
string: hi
other
```

Trace: `3` matches `int() | float()` but fails the `n < 0` guard on the first case, so it falls through to the second, unguarded `int() | float()` case. `-2.5` matches the first case and satisfies the guard, binding `n`. `""` matches `str()` with the empty-check guard. `"hi"` matches `str()` (second string case). `None` matches nothing above `_`.

</details>

## Functions: The Essentials

`def` introduces a function; parameters can be positional, have defaults, and the function returns `None` implicitly if no `return` statement executes (this is easy to miss when reading code — a function with conditional `return`s and no final `else` may silently return `None` on some path).

```python
def greet(name, greeting="Hello", punctuation="!"):
    """Return a greeting string for `name`.

    Defaults are used for `greeting` and `punctuation` when omitted.
    """
    return f"{greeting}, {name}{punctuation}"

print(greet("Ada"))                          # Hello, Ada!
print(greet("Ada", "Hi"))                     # Hi, Ada!
print(greet("Ada", punctuation="?"))          # Hello, Ada?
print(greet(name="Ada", greeting="Yo"))       # Yo, Ada!
```

Arguments can be passed positionally (matched by order) or by keyword (matched by name), and defaults let callers omit trailing parameters. The docstring (triple-quoted string immediately inside the function body) is not a comment — it's stored as `greet.__doc__` and is what `help(greet)` displays; tools and IDEs read it programmatically, so treat a missing or stale docstring on a public function as a real defect, not a nitpick. Chapter 3 goes deep on `*args`, `**kwargs`, keyword-only parameters, and closures — here, just recognize the basic shape and the mutable-default trap already covered above, which is the single most important function-signature bug to catch in review.

## The Zen of Python

Running `import this` in any Python session prints the Zen of Python, a set of 19 design aphorisms by Tim Peters that underlie most of Python's own design decisions and a huge amount of idiomatic-code judgment:

```text
>>> import this
Beautiful is better than ugly.
Explicit is better than implicit.
Simple is better than complex.
...
There should be one-- and preferably only one --obvious way to do it.
...
```

Two lines are worth internalizing as review heuristics specifically: "Explicit is better than implicit" is the reasoning behind preferring `is None` over relying on truthiness for a value that could legitimately be `0` or `""`, and behind naming things clearly rather than cleverly. "There should be one — and preferably only one — obvious way to do it" is why Python code that reinvents a stdlib feature (a hand-rolled loop counting items instead of `len()`, manual string building instead of an f-string) tends to be a smell rather than an equally-valid alternative: the reviewer's question isn't just "does this work" but "does this match how idiomatic Python solves this," because deviation often signals the author (human or AI) doesn't know the idiom rather than made a deliberate choice.

---
**🔍 AI Code Review Corner**

*A generated helper that checks whether a user-supplied config value was left unset. Approve?*

```python
def get_timeout(config):
    timeout = config.get("timeout")
    if not timeout:
        return 30  # default timeout
    return timeout
```

<details>
<summary>What's wrong — click to reveal</summary>

`if not timeout:` treats `0` as "not set," but a caller who explicitly configures `timeout=0` (e.g., "no timeout, wait forever" in some APIs, or a deliberate fail-fast setting) gets silently overridden to `30`. This conflates truthiness with "was this key present/explicitly set," which is exactly the kind of implicit behavior the Zen warns against. The fix checks identity against a real "not present" sentinel:

```python
def get_timeout(config):
    timeout = config.get("timeout")
    if timeout is None:
        return 30  # default timeout
    return timeout
```

`dict.get` returns `None` when the key is absent, so `is None` distinguishes "key missing" from "key present with a falsy value" — the check the original code needed but didn't make.

</details>
---

## Chapter Review Checklist

- [ ] Does every `is`/`is not` comparison target a real singleton (`None`, `True`, `False`, or a defined sentinel) rather than a value type like `int`, `str`, or `list`?
- [ ] Do any function or method defaults use a mutable literal (`[]`, `{}`, `set()`) instead of `None` with an inside-the-body fallback?
- [ ] Does code compare floats with `==` instead of `math.isclose()` or an explicit tolerance?
- [ ] When checking "was this value provided/set," does the code use `is None` (or a real sentinel) rather than plain truthiness that would also reject `0`, `""`, or `[]`?
- [ ] Do `match`/`case` blocks list a catch-all `case _:` last, and are guard clauses (`if ...`) used instead of assuming a bare name pattern compares against an existing value?
- [ ] Are functions that pass or return mutable objects (lists, dicts, custom objects) doing so intentionally, with the caller aware that mutation is shared rather than copied?
- [ ] Does a `for`/`while` loop's `else` clause (if present) get read correctly as "ran because no `break` occurred," not "always runs after the loop"?
- [ ] Do public functions have accurate docstrings, and does every code path through the function return a meaningful value (no accidental implicit `None`)?
- [ ] Are private/internal attributes marked with a single leading underscore by convention, with no false assumption that this enforces real access control?
- [ ] Does variable, function, and class naming follow `snake_case`/`PascalCase`/`UPPER_SNAKE_CASE` consistently enough that a reader can tell a constant from a variable from a class at a glance?

## Quick Recap

- A variable is a name bound to an object, not a box holding a value — assignment rebinds a name, mutation changes the object every bound name can see.
- `==` compares value/equality (customizable via `__eq__`); `is` compares object identity. Use `is` only against singletons like `None`.
- Mutable default arguments (`def f(x=[])`) are evaluated once at definition time and shared across calls — always default to `None` and construct fresh inside the function.
- Immutable types (`int`, `str`, `tuple`, `frozenset`) are safe to share and usable as dict keys; mutability of a container is shallow — a tuple of lists still lets you mutate the lists.
- Falsy values are a fixed, memorizable set (`None`, `False`, `0`, `0.0`, `""`, and empty containers); everything else is truthy.
- `match`/`case` matches structure and can bind names inside a pattern; a bare name in a pattern always binds, it never compares against an existing variable.
- A loop's `else` clause runs only when the loop finishes without `break` — it is not an unconditional "after the loop" block.
- The Zen of Python's "explicit over implicit" and "one obvious way" aphorisms are practical review heuristics, not just philosophy.
