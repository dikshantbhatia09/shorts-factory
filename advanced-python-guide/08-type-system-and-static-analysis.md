# Chapter 8: The Type System & Static Analysis

**Estimated study time:** 2 hours

## Learning Objectives

- You'll be able to read a function signature's type hints and correctly predict what inputs are valid, what a checker will flag, and what Python itself will actually enforce (almost nothing).
- You'll be able to judge whether a `Union`, `Optional`, generic, or `Protocol` annotation in AI-generated code accurately models the real behavior of the function, or is just decoration copied from a similar-looking example.
- You'll be able to read mypy/pyright error output and map each message back to the specific line and assumption that caused it.
- You'll be able to distinguish `TypedDict`, `NamedTuple`, and `dataclass` usage and recognize when an AI tool picked the wrong one for the job.
- You'll be able to explain why a fully type-hinted function can still blow up at runtime, and identify the boundary points (I/O, deserialization, third-party calls) where that risk concentrates.

## Why Type Hints Matter More When You're Reviewing, Not Writing

When you write code yourself, type hints are a nice-to-have — your own mental model already tracks what a variable holds. When you're reviewing code an LLM produced, the situation flips: the hints are often the *only* explicit statement of intent you get, because the LLM had no persistent mental model between the moment it wrote line 12 and the moment it wrote line 40. A generative model will happily annotate a parameter as `list[str]` and then, three lines later, pass it a generator, or annotate a return type as `Optional[User]` and then forget to handle the `None` case in the caller. The annotations are the *claim*; the code is what actually happens. Your job as reviewer is to catch the gap between them.

This makes type hints a review tool in two distinct ways. First, they're a cheap way to get a machine (mypy or pyright) to check thousands of call sites for consistency in seconds — work that would take you an afternoon by eye. Second, and more subtly, the *shape* of the hints an AI chooses tells you something about whether it understood the problem. A function that takes `data: dict` with no key/value types, or `Any` sprinkled everywhere, or an `Optional[int]` return that's never actually `None` in any code path, is a signal the model was pattern-matching syntax rather than reasoning about the domain.

## The Basics, Quickly

You've likely seen these already, but precision matters for review:

```python
def clamp(value: int, low: int, high: int) -> int:
    return max(low, min(value, high))

def parse_tags(raw: str) -> list[str]:
    return [t.strip() for t in raw.split(",") if t.strip()]

def build_index(names: list[str]) -> dict[str, int]:
    return {name: i for i, name in enumerate(names)}
```

Since Python 3.9, `list[int]`, `dict[str, int]`, and `tuple[int, ...]` work directly as generics — no need to import `List`/`Dict`/`Tuple` from `typing` for these. If you see `from typing import List, Dict` in code written for a modern Python target, that's not wrong, just dated; it's a tell that the code (or the training data behind it) predates 3.9, or that a linter/formatter hasn't been run.

`Optional[X]` means "`X` or `None`" — nothing else. It is *not* a way to mark a parameter as having a default value; those are independent:

```python
from typing import Optional

def find_user(user_id: int, cache: Optional[dict] = None) -> Optional["User"]:
    ...
```

Since Python 3.10, the `X | None` syntax is preferred over `Optional[X]` — same meaning, no import needed:

```python
def find_user(user_id: int, cache: dict | None = None) -> "User | None":
    ...
```

Watch for code that mixes both styles inconsistently within one file — a common seam where an AI tool stitched together snippets from different eras of its training data.

---
**🔍 AI Code Review Corner**

*Does this signature tell the truth about what the function does?*

```python
def get_config_value(key: str, default: str = None) -> str:
    value = os.environ.get(key)
    if value is None:
        return default
    return value
```

<details>
<summary>What's wrong — click to reveal</summary>

`default: str = None` is a lie: `None` is not a `str`, so the annotation should be `str | None = None`. Worse, the return type `-> str` is also wrong when `default` is left as `None` and the env var is missing — the function can return `None`, but nothing in the signature admits it. A caller trusting the declared type will do `.upper()` on the result and crash. mypy with `--strict` catches the parameter mismatch immediately; it won't catch the return-type lie unless the default's `None`-ness is tracked into the return path, which it usually can if you annotate honestly.

```python
def get_config_value(key: str, default: str | None = None) -> str | None:
    value = os.environ.get(key)
    if value is None:
        return default
    return value
```

</details>
---

## The `typing` Module, in Depth

### Union and the pre-3.10 world

`Union[int, str]` means "either an `int` or a `str`." It predates the `|` syntax and you'll still see it in codebases that support Python 3.8–3.9, or in code an LLM generated without knowing your target version:

```python
from typing import Union

def to_display(value: Union[int, float, str]) -> str:
    return str(value)
```

A `Union` with more than two or three members is often a smell: it usually means the function's contract is genuinely ambiguous, or that several call sites with different needs got merged into one "flexible" function. When you review a wide `Union`, ask whether the branches inside the function actually handle every member — it's common for an AI-authored function to accept `Union[int, str, None]` in the signature but only branch on two of the three internally, silently mishandling the third.

### Callable

`Callable[[ArgTypes], ReturnType]` describes a function's shape — essential for reviewing decorators, callback parameters, and higher-order functions like the ones you saw in Chapter 3:

```python
from typing import Callable

def retry(fn: Callable[[], int], attempts: int = 3) -> int:
    last_error: Exception | None = None
    for _ in range(attempts):
        try:
            return fn()
        except Exception as e:
            last_error = e
    raise last_error  # type: ignore[misc]
```

Note the `# type: ignore[misc]` — mypy correctly worries that `last_error` could theoretically still be `None` at the `raise` (it can't, because the loop always runs at least once and always assigns on failure, but the checker can't prove that from the loop structure alone). This is a legitimate, narrowly-scoped suppression. When you see `# type: ignore` in reviewed code, the question is always: *is this comment explaining why the checker is wrong, or is it papering over a real bug?* An unqualified `# type: ignore` with no error code and no comment explaining why is a red flag — it silences everything mypy would say about that line, not just the one issue the author had in mind.

For variadic callables, `Callable[..., ReturnType]` accepts any argument list — useful, but it also means the checker gives up on checking the call site's arguments entirely. Seeing `...` in a `Callable` where the argument list is actually fixed and known is a sign the author (or the AI) didn't bother to spell it out.

### TypeVar and generics

A `TypeVar` lets a function or class be generic while still being checked precisely, instead of falling back to `Any`:

```python
from typing import TypeVar

T = TypeVar("T")

def first_or_default(items: list[T], default: T) -> T:
    return items[0] if items else default
```

The payoff: `first_or_default([1, 2, 3], 0)` is checked as returning `int`, while `first_or_default(["a"], "")` is checked as returning `str`. If instead the signature had used `Any`, both calls would type-check no matter what nonsense you passed — `Any` is not "this could be anything, checked carefully at each type," it's "stop checking this value entirely." That distinction is worth internalizing: `object` means "any type, but you must narrow before using it"; `Any` means "the type checker is now a no-op here." An AI-generated signature that reaches for `Any` where a `TypeVar` or a narrower `Union` would do is quietly disabling the safety net for that whole code path — worth flagging in review even though it "type-checks."

Python 3.12 introduced a terser generic syntax that avoids the separate `TypeVar` declaration:

```python
def first_or_default[T](items: list[T], default: T) -> T:
    return items[0] if items else default
```

Same semantics, less boilerplate — but only valid on 3.12+, so seeing it tells you the target runtime, and seeing the older `TypeVar` form in a fresh 3.12-only codebase is a mild style smell rather than a bug.

Bounded and constrained TypeVars restrict what `T` can be:

```python
from typing import TypeVar

Numeric = TypeVar("Numeric", int, float)          # constrained: int OR float, not a mix

def total(values: list[Numeric]) -> Numeric:
    return sum(values)  # type: ignore[return-value]
```

### Protocol: structural typing

`Protocol` is the tool most reviewers underuse, and it's disproportionately valuable for judging AI-generated abstractions. Instead of requiring a class to explicitly subclass some interface (nominal typing), a `Protocol` says: "anything with this shape satisfies this type" (structural typing) — closer to how Python actually works at runtime.

```python
from typing import Protocol

class SupportsClose(Protocol):
    def close(self) -> None: ...

def cleanup(resource: SupportsClose) -> None:
    resource.close()

class DatabaseConnection:
    def close(self) -> None:
        print("closing connection")

cleanup(DatabaseConnection())  # type-checks: DatabaseConnection has .close(), no inheritance needed
```

This matters for review because LLMs frequently invent an `ABC` with a single abstract method where a `Protocol` would express the same constraint with less ceremony and no forced inheritance chain on every implementer (see Chapter 5 for the deeper metaprogramming background on `ABC` and `__init_subclass__`). When you see an abstract base class whose only purpose is "things that have this one method," ask whether a `Protocol` would let unrelated, pre-existing classes satisfy the contract without modification — that's usually the more Pythonic and more maintainable choice, and its absence is a sign the code was written by rote rather than by weighing options.

### TypedDict vs. NamedTuple vs. dataclass

These three get confused constantly in generated code because they all "bundle named fields," but they have different runtime behavior:

| Feature | `TypedDict` | `NamedTuple` | `dataclass` |
|---|---|---|---|
| Runtime type | `dict` | `tuple` subclass | ordinary class instance |
| Mutability | mutable (it's a dict) | immutable | mutable by default (`frozen=True` for immutable) |
| Access syntax | `d["key"]` | `t.field` or `t[0]` | `obj.field` |
| Typical use | shaping JSON / external data | lightweight immutable record, tuple-compatible | general-purpose data object with methods, defaults, validation |
| Checked by type checkers | yes, key-by-key | yes | yes |

```python
from typing import TypedDict

class UserPayload(TypedDict):
    id: int
    name: str
    active: bool

def handle_webhook(payload: UserPayload) -> None:
    print(payload["name"])  # dict access — TypedDict is NOT a real class
```

`TypedDict` is purely a static-checking fiction: at runtime, a `UserPayload` *is* a plain `dict`, with no enforcement that the keys or value types are actually correct — it exists to give the checker something to verify against when you're deserializing JSON, which is exactly the kind of untyped boundary this chapter keeps coming back to. If you see code constructing a `TypedDict` with `UserPayload(id=1, name="x", active=True)` and expecting attribute access (`payload.name`), that's a bug — that's `NamedTuple`/dataclass syntax bleeding into `TypedDict`, and it'll fail at `payload.name` with an `AttributeError` at runtime even though nothing in the class definition warned you, because a checker never even saw that call.

```python
from typing import NamedTuple

class Point(NamedTuple):
    x: float
    y: float

p = Point(1.0, 2.0)
p.x          # 1.0 — attribute access works
p[0]         # 1.0 — tuple access also works
# p.x = 5.0  # AttributeError: immutable
```

The review question for any of these three: does the chosen tool match the *actual* usage? A `NamedTuple` being progressively mutated field-by-field in a loop (impossible — it'll raise) suggests the AI wanted a mutable record and grabbed the wrong primitive. A `dataclass` with every field re-derived from a raw `dict` argument, never mutated, with no methods, is probably better expressed as a `TypedDict` if it's shaping external data, or is fine as-is if it's an internal domain object — the tell is whether the surrounding code treats it as a value or as a document.

## Static Checkers: Reading mypy and pyright Output

Running a checker over unfamiliar code — especially AI-generated code you're reviewing rather than writing — is one of the highest-leverage five minutes you can spend. Here's a typical mypy run:

```bash
mypy src/orders.py
```

```text
src/orders.py:14: error: Argument "discount" to "apply_discount" has incompatible type "str"; expected "float"  [arg-type]
src/orders.py:22: error: Item "None" of "Optional[Order]" has no attribute "total"  [union-attr]
src/orders.py:31: error: Incompatible return value type (got "int", expected "str")  [return-value]
Found 3 errors in 1 file (checked 1 source file)
```

Each line follows the same shape: `file:line: error: <message> [error-code]`. The error code in brackets is your search key — `arg-type` means a call site passed the wrong type; `union-attr` means you're calling a method on a value that the checker knows might be `None` (or another union member) without narrowing it first; `return-value` means the function body doesn't actually return what the signature promises. That second one, `union-attr`, is the single most common real bug static checking surfaces in practice — it's the machine-checked version of "did you forget the `None` case?" and it's exactly the class of mistake LLMs make constantly, because generating the happy path is easier than generating the exhaustive one.

pyright (used by Pylance in VS Code, and standalone via `pyright`) reports similarly but with its own phrasing:

```text
src/orders.py:22:16 - error: "total" is not a known attribute of "None" (reportOptionalMemberAccess)
src/orders.py:31:5 - error: Type "int" is not assignable to return type "str" (reportReturnType)
```

Same underlying issues, different vocabulary (`reportOptionalMemberAccess` instead of `union-attr`). Both tools default to a permissive mode where untyped functions are simply skipped rather than flagged as errors. For reviewing AI output, run with strict settings — `mypy --strict` or pyright's `"strict"` type-checking mode in `pyrightconfig.json` — because the default mode's whole point is easing adoption into legacy codebases, and it will silently pass over exactly the sloppy, half-typed functions you most need flagged. A codebase with a clean `mypy` run in default mode and a wall of errors under `--strict` tells you the type hints are present for show, not for protection.

---
**🔍 AI Code Review Corner**

*This mypy output — before you look at the fix, what's the bug?*

```text
inventory.py:9: error: Incompatible types in assignment (expression has type "int", variable has type "str")  [assignment]
```

```python
def format_sku(prefix: str, number: int) -> str:
    sku: str = number  # line 9
    return f"{prefix}-{sku}"
```

<details>
<summary>What's wrong — click to reveal</summary>

`sku` is declared `str` but assigned the raw `int` parameter `number` — the author (or the model) meant to convert it. This kind of error is easy to miss by eye in a larger function because both lines "look like" they belong; the checker catches it instantly because it's tracking the declared type of `sku` against every assignment to it, not just reading top to bottom the way a human skims.

```python
def format_sku(prefix: str, number: int) -> str:
    sku: str = str(number)
    return f"{prefix}-{sku}"
```

</details>
---

## Trace It

```python
from typing import Optional

def describe(x: Optional[int]) -> str:
    if x:
        return f"value is {x}"
    return "no value"

print(describe(0))
print(describe(None))
```

What does each `print` output? Is `describe(0)` handled the way the `Optional[int]` annotation might lead you to assume?

<details>
<summary>Reveal answer</summary>

```text
no value
no value
```

`if x:` tests truthiness, not `x is None`. `0` is falsy, so `describe(0)` takes the same branch as `describe(None)` — even though `0` is a perfectly valid `int` and very much "a value." The `Optional[int]` annotation correctly describes the *type* the function accepts, but it says nothing about the *logic bug* of conflating "no value" with "the value zero." This exact pattern — `if x:` guarding against `None` — is one of the most common subtle bugs in both human- and AI-written code, because it reads as correct and passes every type check. The fix is `if x is not None:`.

</details>

## The Critical Misconception: Hints Are Not Enforced

This is the single most important fact in this chapter, and it is the one AI-generated code most reliably leans on without saying so: **Python does not check type hints at runtime.** They are metadata, inspectable via `__annotations__`, consumed by external tools (mypy, pyright, IDEs) and by libraries that explicitly choose to enforce them (Pydantic, `dataclasses` with validation, FastAPI). Left alone, the interpreter does nothing with them.

```python
def add(a: int, b: int) -> int:
    return a + b

print(add("hello", "world"))  # runs fine — prints "helloworld"
```

No `TypeError`, no warning, nothing. mypy would flag this call instantly (`Argument "a" has incompatible type "str"; expected "int"`), but if nobody ran mypy — or if the checker only runs in CI on a subset of the codebase, or the file was `# type: ignore`d wholesale — this ships and works "by accident" until it doesn't.

The practical consequence for reviewing AI-generated code: **fully annotated code gives you no runtime safety by itself.** It gives you two things, and you need to verify both separately:

1. A machine-checkable contract, *if and only if* a type checker actually ran against this code and passed cleanly under a reasonably strict configuration. Ask: is mypy/pyright in CI? What mode? Does it cover this file, or is it excluded?
2. A readability aid for you, the human reviewer — but only as trustworthy as the AI's understanding of the actual runtime behavior, which is exactly the thing you're supposed to be skeptical of.

This is why the real enforcement boundary in most systems sits at I/O: parsing a JSON API response, reading a config file, deserializing a database row. These are the places where a `str` your code assumed was there might actually be `None`, or an `int` might arrive as a `str` from a query parameter, and the type checker — which only reasons about your source code, not about what's actually in the payload at runtime — cannot save you. Libraries like Pydantic exist precisely to convert "hopeful annotation" into "runtime-validated guarantee" at exactly these boundaries, by raising a real exception when incoming data doesn't match the declared shape instead of silently trusting it. When you review AI-generated code that accepts external input, check whether the type hints are backed by that kind of validation at the boundary, or whether they're just optimistic labels on data nobody actually checked.

---
**🔍 AI Code Review Corner**

*This function is fully annotated. Is that enough to trust it in production?*

```python
def process_payment(amount: float, currency: str) -> dict[str, str]:
    response = external_api.charge(amount, currency)
    return {"status": "success", "transaction_id": response["id"]}
```

<details>
<summary>What's wrong — click to reveal</summary>

Every hint here is a hope, not a guarantee. `external_api.charge` returns whatever the API returns — if it's untyped (common for third-party clients) or the response shape changes, `response["id"]` can raise `KeyError` with zero warning from any type checker, because the checker only knows what the code *claims*, and `dict[str, str]` on the return type is simply asserted, not verified against what `external_api.charge` actually hands back. There's also no handling for a failed charge — the function assumes success unconditionally. Full type coverage on a function's own signature says nothing about the types actually flowing through unvalidated third-party or network boundaries.

```python
from typing import TypedDict

class ChargeResult(TypedDict):
    status: str
    transaction_id: str

def process_payment(amount: float, currency: str) -> ChargeResult:
    response = external_api.charge(amount, currency)
    if "id" not in response or response.get("status") != "succeeded":
        raise PaymentError(f"charge failed: {response}")
    return {"status": "success", "transaction_id": response["id"]}
```

</details>
---

## Chapter Review Checklist

- [ ] Does every `Optional[X]` / `X | None` parameter actually get a `None` check somewhere before it's used, rather than being dereferenced directly?
- [ ] Are there any `if x:` truthiness checks standing in for `if x is not None:` where zero, empty string, or empty collection are valid, meaningful values?
- [ ] Does any `# type: ignore` lack both an error code and an explanation — silencing more than the author likely intended?
- [ ] Is `Any` used where a `TypeVar`, `Union`, or `Protocol` would preserve actual checking?
- [ ] For generic functions, does the `TypeVar` usage make sense — same type in, same type out — or is a `TypeVar` used but never actually constrains anything?
- [ ] Is a `Protocol` a better fit than a custom `ABC` for interfaces that only need structural, not nominal, compliance?
- [ ] Is `TypedDict` being accessed with attribute syntax (`.field`) instead of item syntax (`["field"]`) — a sign of confusion with `NamedTuple`/dataclass?
- [ ] Is a `NamedTuple` being mutated after construction anywhere — an operation that will raise at runtime despite type-checking as fine at the definition site?
- [ ] Has a static checker (mypy or pyright) actually been run against this code, and in what mode — default (permissive) or strict?
- [ ] At every I/O or deserialization boundary (API response, file read, DB row, env var), is there real runtime validation, or do the type hints just assert a shape nobody checked?
- [ ] Do function signatures' declared return types match every actual `return` statement, including implicit `None` returns on paths that fall off the end of the function?
- [ ] Is a wide `Union` (3+ members) actually handled for every member inside the function body, or do some branches silently assume a subset?

## Quick Recap

- Type hints are documentation-grade metadata by default — Python does not check them at runtime unless a library (Pydantic, etc.) explicitly enforces them.
- `Optional[X]` / `X | None` means exactly "`X` or `None`," and it's the annotation most often paired with a missing `is None` check — `if x:` is not the same test.
- `Any` disables checking for that value entirely; `object` requires narrowing before use. Reach for a `TypeVar`, `Union`, or `Protocol` instead of `Any` whenever the code actually has structure to express.
- `Protocol` gives you structural typing — "anything with this shape qualifies" — often a better fit than a single-method `ABC` for interface-like constraints.
- `TypedDict` (dict at runtime, item access), `NamedTuple` (tuple at runtime, immutable, attribute *and* index access), and `dataclass` (ordinary mutable-by-default object) look similar in source but behave completely differently at runtime — the wrong choice fails at runtime, not at type-check time.
- mypy and pyright report `file:line: error: message [code]`; the bracketed code (`arg-type`, `union-attr`, `return-value`, etc.) is your fastest way to categorize what kind of mistake was found.
- Run checkers in strict mode when reviewing AI-generated code — default/permissive modes skip untyped or loosely-typed functions, which are exactly the ones most likely to hide a real bug.
- The real trust boundary is I/O: type hints on function signatures say nothing about whether the data flowing in from an API, file, or database actually matches the declared shape — that needs runtime validation, not just annotation.
