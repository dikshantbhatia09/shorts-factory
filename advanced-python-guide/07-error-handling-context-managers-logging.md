# Chapter 7: Error Handling, Context Managers & Logging

**Estimated study time:** 1.5 hours

## Learning Objectives

- You'll be able to judge whether an `except` clause is catching the right thing, or silently swallowing bugs behind an overly broad exception type.
- You'll be able to explain what `else` and `finally` add to a `try` block that couldn't be expressed just as well with `try`/`except` alone.
- You'll be able to spot when a custom exception hierarchy is well-designed versus a pile of near-identical classes that add no information.
- You'll be able to read `raise X from Y` and `raise X from None` and explain exactly what each does to the traceback and to debuggability.
- You'll be able to recognize whether a context manager (class-based or `@contextmanager`-based) correctly releases its resource even when the body raises.
- You'll be able to tell shipped, reviewable code that uses `logging` correctly from code that leans on `print` and will be painful to operate.

## The Exception Hierarchy

Every exception in Python is a class, and every exception class descends from `BaseException`. Understanding the shape of that hierarchy is what lets you judge whether a piece of code is catching the right thing.

```text
BaseException
 ├── SystemExit
 ├── KeyboardInterrupt
 ├── GeneratorExit
 └── Exception
      ├── ArithmeticError
      │    ├── ZeroDivisionError
      │    └── OverflowError
      ├── LookupError
      │    ├── IndexError
      │    └── KeyError
      ├── OSError
      │    ├── FileNotFoundError
      │    ├── PermissionError
      │    └── ConnectionError
      ├── TypeError
      ├── ValueError
      ├── AttributeError
      ├── StopIteration
      └── RuntimeError
```

The split between `BaseException` and `Exception` matters more than most reviewers give it credit for. `SystemExit`, `KeyboardInterrupt`, and `GeneratorExit` inherit directly from `BaseException`, deliberately *outside* `Exception`, so that a blanket `except Exception:` does not accidentally intercept a `Ctrl-C` or `sys.exit()` call. A bare `except:` (no type at all) catches everything, including those three — which is almost never what the author wants. That's the first thing to check in review: a bare `except:` is a code smell nearly every time you see it, because it will also swallow `KeyboardInterrupt` and make a program that ignores Ctrl-C.

`LookupError` is a good example of *why* the hierarchy has multiple levels: `IndexError` and `KeyError` are semantically different (a bad sequence position vs. a missing mapping key) but share enough behavior — "you looked something up and it wasn't there" — that code generic over both (e.g., a caching decorator) can catch `LookupError` once instead of listing both types.

## try / except / else / finally

The four clauses have distinct, precise roles, and conflating them is a common review finding.

```python
def load_config(path):
    try:
        raw = open(path).read()
    except FileNotFoundError:
        return {}
    except PermissionError:
        logger.error("no permission to read %s", path)
        raise
    else:
        # Runs only if the try block raised nothing.
        # Keeping "risky" and "safe" code apart limits what
        # the except clauses can accidentally catch.
        return parse_toml(raw)
    finally:
        # Runs unconditionally: success, handled exception,
        # unhandled exception, even a return/break/continue above.
        logger.debug("load_config(%s) finished", path)
```

`else` exists specifically so that code which should run *only on success* isn't nested inside the `try` where it could be caught by the same `except` clauses guarding the risky operation. Without `else`, if `parse_toml` itself raised a `KeyError`, a reviewer would have to work out whether that was meant to be caught too — `else` removes the ambiguity by construction.

`finally` runs no matter what, including when the exception is re-raised or when a `return` happens inside `try` or `except`. This makes it the right place for cleanup that must happen regardless of outcome — though as you'll see below, a context manager is usually a better tool for that than `finally` because it's reusable and impossible to forget to write.

A subtlety worth tracing: if `finally` itself contains a `return`, it silently discards any exception that was propagating.

---
**🔍 AI Code Review Corner**

*An LLM asked to "make sure the connection always closes" produced this. Would you merge it?*

```python
def fetch(conn, query):
    try:
        return conn.execute(query)
    except Exception:
        return None
    finally:
        return conn.close()
```

<details>
<summary>What's wrong — click to reveal</summary>

The `return` inside `finally` unconditionally overrides *any* return value or exception from the `try`/`except` — including a real exception that should have propagated. `conn.close()` typically returns `None`, so every call to `fetch` silently returns `None`, masking both successful results and errors. `finally` should perform cleanup as a side effect, never `return` a value.

```python
def fetch(conn, query):
    try:
        return conn.execute(query)
    except Exception:
        logger.exception("query failed: %s", query)
        return None
    finally:
        conn.close()
```

</details>
---

## Specific Exceptions vs. a Bare `except`

Catching a specific type is a promise to the reader: "I understand exactly what can go wrong here, and this is my planned response to it." A bare `except:` (or `except Exception:` used as a catch-all reflex) breaks that promise — it hides `TypeError`s from typos, `AttributeError`s from `None` where an object was expected, and any other programmer error behind the same generic handling as a legitimately expected failure like a missing file.

```python
# Bad: hides bugs as if they were expected failures
try:
    result = risky_call(data)
except Exception:
    result = None

# Better: name what you actually expect, let everything else propagate
try:
    result = risky_call(data)
except (ValueError, KeyError) as exc:
    logger.warning("risky_call rejected input: %s", exc)
    result = None
```

There's a narrow, legitimate use for broad catching: a top-level request handler or worker loop that must not crash the whole process on an unexpected error, and that logs the full traceback before continuing. Even there, catch `Exception`, not bare `except:`, and always log with the traceback (`logger.exception(...)`) rather than discarding the information.

## Custom Exception Classes

A custom exception earns its place when callers need to catch it *specifically*, or when it carries structured data the generic message string can't. A hierarchy of custom exceptions lets callers choose their granularity:

```python
class OrderError(Exception):
    """Base class for all order-processing failures."""

class InsufficientStockError(OrderError):
    def __init__(self, sku: str, requested: int, available: int):
        super().__init__(
            f"{sku}: requested {requested}, only {available} available"
        )
        self.sku = sku
        self.requested = requested
        self.available = available

class PaymentDeclinedError(OrderError):
    pass
```

A caller who only cares that *something* went wrong with the order can write `except OrderError:`. A caller who needs to react differently to a stock problem versus a payment problem can catch the specific subclasses, and code that wants `sku` or `available` for a user-facing message can read them straight off the exception object instead of parsing a string. This is the pattern to look for in review: does the custom exception carry structured attributes, or is it just a renamed `Exception` with a fixed string — in which case it's adding a class definition without adding information.

Don't overdo the hierarchy, either. A separate exception class per function that could theoretically fail is noise; group by how a *caller* would plausibly want to handle the failure, not by which internal function raised it.

## Exception Chaining: `raise X from Y`

When you catch one exception and raise a different, more meaningful one, Python's implicit chaining already preserves the original as `__context__` and prints both tracebacks with "During handling of the above exception, another exception occurred." Explicit chaining with `raise ... from ...` makes the relationship deliberate and sets `__cause__`, which prints as the clearer "The above exception was the direct cause of the following exception."

```python
def parse_price(raw: str) -> float:
    try:
        return float(raw)
    except ValueError as exc:
        raise InvalidPriceError(f"cannot parse price {raw!r}") from exc
```

Without `from exc`, Python still chains automatically (via `__context__`) since the `raise` happens inside an `except` block — but being explicit documents intent and is what a reviewer expects to see when the new exception is *caused by* the old one, not merely raised while it happened to be active.

The other direction, `raise X from None`, explicitly suppresses the chain — use it when the original exception is implementation noise that would only confuse whoever reads the traceback:

```python
def get_setting(name: str) -> str:
    try:
        return _settings[name]
    except KeyError:
        raise KeyError(f"unknown setting: {name!r}") from None
```

Here the reader doesn't need to see the internal dict lookup's `KeyError` traceback — the re-raised `KeyError` with a clearer message is the whole story. Seeing `from None` in a diff is a signal to check *why*: is the original traceback truly irrelevant, or is this hiding a chain the reviewer actually needs to debug the failure?

---
**🔍 AI Code Review Corner**

*Generated for a data-loading utility. Looks tidy — what's missing?*

```python
def load_user(user_id: int) -> dict:
    try:
        return db.query_one("SELECT * FROM users WHERE id=?", user_id)
    except DatabaseError:
        raise UserNotFoundError(user_id)
```

<details>
<summary>What's wrong — click to reveal</summary>

`UserNotFoundError(user_id)` is raised inside the `except` block with no `from`, which still chains implicitly — but worse, it conflates *any* `DatabaseError* (connection lost, timeout, syntax error) with "the user doesn't exist," which is misleading and can hide real outages behind a 404-style error. It should catch the narrower case the driver actually raises for "no rows," and chain explicitly so the original cause is traceable rather than accidental.

```python
def load_user(user_id: int) -> dict:
    try:
        return db.query_one("SELECT * FROM users WHERE id=?", user_id)
    except NoRowsFoundError as exc:
        raise UserNotFoundError(user_id) from exc
```

</details>
---

**Trace It**

```python
def step_one():
    try:
        1 / 0
    except ZeroDivisionError:
        raise RuntimeError("step one failed") from None

try:
    step_one()
except RuntimeError as exc:
    print(exc)
    print(exc.__cause__)
    print(exc.__context__ is None)
```

<details>
<summary>Reveal answer</summary>

```text
step one failed
None
False
```

`from None` sets `__cause__` to `None` explicitly (so the traceback printer won't show "direct cause of"), but it does *not* erase `__context__` — Python still records that a `ZeroDivisionError` was active when the `RuntimeError` was raised. `__context__` is only unset if no exception was being handled at all. This is a common misconception: `from None` suppresses the printed chain, but the original exception object is still reachable via `__context__` for anyone who inspects it programmatically.

</details>

## Context Managers and the `with` Statement

A context manager guarantees setup and teardown around a block of code, and it guarantees the teardown runs even if the block raises — which is exactly the property `finally` gives you, but reusable and impossible to forget at the call site. Any object with `__enter__` and `__exit__` methods qualifies.

```python
class Timer:
    def __enter__(self):
        self.start = time.perf_counter()
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        self.elapsed = time.perf_counter() - self.start
        return False  # don't suppress exceptions

with Timer() as t:
    do_work()
print(f"{t.elapsed:.3f}s")
```

`__enter__`'s return value is what `as t` binds to — it does not have to be the context manager itself, though it often is. `__exit__` receives the exception type, value, and traceback if the block raised (all `None` if it didn't), and its return value matters enormously: returning a truthy value **suppresses** the exception, letting execution continue after the `with` block as if nothing happened. Returning `False` (or `None`, the implicit default) lets the exception propagate normally. Reviewers should treat any `__exit__` that returns `True` unconditionally as suspicious — it means every exception raised inside the block simply vanishes.

The far more common, and usually more readable, way to write a context manager is `contextlib.contextmanager`, which turns a generator function into one:

```python
from contextlib import contextmanager

@contextmanager
def db_transaction(conn):
    conn.begin()
    try:
        yield conn
    except Exception:
        conn.rollback()
        raise
    else:
        conn.commit()

with db_transaction(connection) as tx:
    tx.execute("UPDATE accounts SET balance = balance - 100 WHERE id = 1")
    tx.execute("UPDATE accounts SET balance = balance + 100 WHERE id = 2")
```

Everything before `yield` is `__enter__`; everything after is `__exit__`. If the `with` block raises, the exception is raised *at the `yield` line* inside the generator — which is why it needs its own `try`/`except` to roll back and then `raise` to propagate the failure onward. A generator-based context manager that omits the `try`/`except` around `yield` will leave the transaction open (never rolled back, never committed) on any error — this is one of the single most common review findings in code that uses `@contextmanager`.

---
**🔍 AI Code Review Corner**

*A file-writing context manager. Plausible at a glance — trace what happens on an exception.*

```python
@contextmanager
def open_report(path):
    f = open(path, "w")
    yield f
    f.close()
```

<details>
<summary>What's wrong — click to reveal</summary>

If the code inside the `with` block raises, execution never reaches `f.close()` — the exception propagates out of the generator at `yield` and the `finally`-equivalent cleanup never runs, leaking the file handle. Cleanup after `yield` must be in a `finally` block (or the whole body wrapped in `try`/`finally`) to run regardless of outcome.

```python
@contextmanager
def open_report(path):
    f = open(path, "w")
    try:
        yield f
    finally:
        f.close()
```

Note that in real code you'd typically just use the builtin `open(path, "w")` directly, since it's already a context manager with this behavior built in — this pattern matters most when wrapping something that isn't already one.

</details>
---

## contextlib Extras: `suppress` and `ExitStack`

`contextlib.suppress` replaces a common `try`/`except`/`pass` idiom with something more explicit about intent:

```python
from contextlib import suppress

with suppress(FileNotFoundError):
    os.remove(temp_path)
```

This is equivalent to wrapping `os.remove(temp_path)` in `try: ... except FileNotFoundError: pass`, but reads as "it's fine if this file is already gone" rather than looking like an accidentally-empty error handler. Like any broad-catch tool, it should only ever name specific exception types — `suppress(Exception)` is just a quieter bare `except:`.

`contextlib.ExitStack` is for when the number of context managers you need isn't known until runtime — a variable number of files, locks, or connections that all need to be cleaned up together, in reverse order, even if one of the later ones fails to open:

```python
from contextlib import ExitStack

def concatenate(paths, out_path):
    with ExitStack() as stack:
        files = [stack.enter_context(open(p)) for p in paths]
        out = stack.enter_context(open(out_path, "w"))
        for f in files:
            out.write(f.read())
    # every opened file is closed here, in reverse order,
    # even if one of the later open() calls raised
```

Each call to `stack.enter_context(cm)` both enters the context manager and registers its `__exit__` to run when the `ExitStack` itself exits — so if the third `open()` call fails, the first two files that already succeeded are still closed cleanly. Writing the equivalent by hand with nested `with` statements or manual `try`/`finally` bookkeeping is exactly the kind of code an LLM tends to over-complicate; `ExitStack` is the tell that a human (or a well-reviewed AI) knew the right tool existed.

## Logging vs. print-Debugging

`print` is fine for a scratch script you'll delete in five minutes. It is the wrong tool for anything that ships, and this is a real, substantive distinction, not a style preference:

| | `print` | `logging` |
|---|---|---|
| Destination | stdout only, fixed | configurable — file, stderr, network, rotating file, all at once |
| Severity | none — every message looks the same | `DEBUG`/`INFO`/`WARNING`/`ERROR`/`CRITICAL`, filterable at runtime |
| On/off control | must edit or delete the call | set a level; no code changes |
| Structure | plain string | timestamps, module, line number, and structured fields for free |
| Performance in hot paths | always formats the string | can skip formatting entirely below the active level |
| Multi-module coordination | no shared configuration | one root config controls every module's output |

The core idea is that a log **call** and a log **level** are decoupled. Code sprinkles `logger.debug(...)` liberally throughout, and whoever *runs* the program decides, without touching a line of code, whether those calls actually produce output:

```python
import logging

logger = logging.getLogger(__name__)

def process_batch(items):
    logger.debug("processing batch of %d items", len(items))
    for item in items:
        try:
            handle(item)
        except ValueError:
            logger.warning("skipping malformed item: %r", item)
    logger.info("batch complete")
```

`logging.getLogger(__name__)` is the standard pattern — it names the logger after the module, so log output can be traced back to where it came from, and so an application can turn up verbosity for one module (`myapp.database`) without drowning in noise from every other module. This is precisely what makes `print` unworkable at scale: there's no way to selectively silence one subsystem's prints without editing its source.

Note `logger.debug("processing batch of %d items", len(items))` uses `%`-style lazy formatting rather than an f-string. This matters for a subtle but real reason: with the `%s`/`%d` form, the string interpolation only happens if the log record is actually going to be emitted at the current level. `logger.debug(f"processing batch of {len(items)} items")` always builds the string, even when `DEBUG` logging is disabled — wasted work in a hot loop, and in cases where the interpolated value is expensive to compute (e.g., a repr of a large object), a real cost.

Levels have specific, conventional meanings a reviewer should hold code to:

| Level | Meaning |
|---|---|
| `DEBUG` | Detail useful only when actively diagnosing a problem |
| `INFO` | Normal operational milestones — "server started", "batch complete" |
| `WARNING` | Something unexpected but recoverable — a retried request, a skipped record |
| `ERROR` | An operation failed and could not complete |
| `CRITICAL` | The whole application or process is in danger |

For exceptions specifically, `logger.exception(msg)` — callable only from inside an `except` block — logs at `ERROR` level *and* automatically attaches the full traceback, which is what you want almost every time you log a caught exception:

```python
try:
    save_to_disk(payload)
except OSError:
    logger.exception("failed to save payload")
    raise
```

A minimal, practical handler setup for a script or small service:

```python
logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(name)s: %(message)s",
)
```

`basicConfig` attaches a `StreamHandler` to the root logger; every module's `getLogger(__name__)` calls flow up to it unless a module attaches its own handler. Larger applications typically configure a `RotatingFileHandler` or send structured JSON to a log aggregator instead — the point to check in review isn't which handler, but that configuration happens *once*, near the entry point, and that library-style code never calls `basicConfig` itself (which would clobber whatever configuration the application that imports it has already set up).

---
**🔍 AI Code Review Corner**

*A retry helper an LLM produced for a library module. What would break for a consumer of this library?*

```python
import logging

logging.basicConfig(level=logging.DEBUG)

def fetch_with_retry(url, attempts=3):
    for i in range(attempts):
        try:
            return http_get(url)
        except ConnectionError:
            print(f"attempt {i+1} failed, retrying...")
    raise ConnectionError(f"all {attempts} attempts failed for {url}")
```

<details>
<summary>What's wrong — click to reveal</summary>

Two issues, both about being a good citizen as a *library*. Calling `logging.basicConfig` at import time hijacks the root logger configuration for any application that imports this module, overriding whatever handlers/levels the application itself wanted. And the retry message uses `print`, which the consuming application has no way to filter, redirect, or turn off. Library code should only call `getLogger(__name__)` and log through it — never call `basicConfig`, which is the application's job.

```python
import logging

logger = logging.getLogger(__name__)

def fetch_with_retry(url, attempts=3):
    for i in range(attempts):
        try:
            return http_get(url)
        except ConnectionError:
            logger.warning("attempt %d failed for %s, retrying", i + 1, url)
    raise ConnectionError(f"all {attempts} attempts failed for {url}")
```

</details>
---

## Chapter Review Checklist

- [ ] Is every `except` clause naming a specific exception type instead of a bare `except:`?
- [ ] Where `except Exception:` is used broadly (e.g., a top-level handler), does it log the full traceback rather than discarding the error?
- [ ] Does any `finally` block contain a `return` or `break` that could silently discard a propagating exception?
- [ ] Do custom exception classes carry structured, useful attributes, or are they just renamed `Exception` with no added information?
- [ ] Is `raise X from Y` (or deliberate `from None`) used when re-raising a different exception, so the original cause is traceable rather than accidental?
- [ ] Does every class-based context manager's `__exit__` return `False`/`None` unless suppressing exceptions is genuinely intended?
- [ ] Does every `@contextmanager` generator wrap its `yield` in `try`/`finally` (or `try`/`except`/`else`) so cleanup runs on the exception path too?
- [ ] Is `contextlib.suppress` (or a `try`/`except`/`pass`) naming a specific exception type rather than swallowing everything?
- [ ] Does resource cleanup use a context manager (or `ExitStack` for a variable number of resources) instead of manual, easy-to-forget `close()` calls?
- [ ] Does shipped code use `logging` instead of `print` for anything beyond a throwaway script?
- [ ] Are log messages using lazy `%`-style formatting rather than eagerly building an f-string on every call, especially at `DEBUG` level in hot paths?
- [ ] Does library code avoid calling `logging.basicConfig` (or otherwise configuring handlers) at import time, leaving that to the application?

## Quick Recap

- `BaseException` sits above `Exception` specifically so `SystemExit`, `KeyboardInterrupt`, and `GeneratorExit` aren't accidentally caught by generic exception handling — a bare `except:` is almost always wrong.
- `else` runs only when `try` succeeds, keeping "risky" code separate from "only on success" code so `except` clauses can't accidentally catch the wrong failure; `finally` always runs, making it the natural home for unconditional cleanup — but never for a `return`.
- Custom exceptions earn their keep by carrying structured data or by giving callers a meaningful granularity to catch at, not by existing per function.
- `raise X from Y` records an explicit cause; `raise X from None` suppresses the printed chain (but not `__context__`) when the original traceback is pure noise.
- A context manager guarantees teardown even on failure; class-based ones need `__exit__` to return falsy to avoid swallowing exceptions, and `@contextmanager` generators need `try`/`finally` around `yield` for the same reason.
- `contextlib.suppress` and `ExitStack` replace common hand-rolled `try`/`except`/`pass` and manual multi-resource cleanup patterns.
- `logging` beats `print` in shipped code because severity, destination, and formatting cost are all runtime-configurable instead of hardcoded — and library code should never call `basicConfig`, leaving global configuration to the application.
