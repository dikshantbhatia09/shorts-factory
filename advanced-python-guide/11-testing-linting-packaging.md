# Chapter 11: Testing, Linting, Packaging & Project Hygiene

**Estimated study time:** 3 hours

## Learning Objectives

- You'll be able to judge whether a pytest test suite actually exercises the behavior it claims to, or just re-asserts implementation details.
- You'll be able to spot mocks that have replaced the thing under test, producing a green suite that verifies nothing.
- You'll be able to read a coverage report and tell the difference between "covered" and "correctly tested."
- You'll be able to interpret ruff/black/isort output and pre-commit configuration, and recognize when lint suppression is hiding a real problem instead of a false positive.
- You'll be able to evaluate a project's dependency and packaging setup (`requirements.txt` vs `pyproject.toml`, lockfiles, `src` layout) for reproducibility and correctness.
- You'll be able to explain what `__init__.py` does and doesn't do, and recognize when a project's import structure is fragile.

## Why Tests Matter More When You Didn't Write the Code

When you write code yourself, you build a mental model as you go — you know which branches you tested manually, which edge cases you thought about and dismissed, which lines you're nervous about. That mental model is a form of test coverage that never got written down.

When an AI writes the code, that mental model doesn't exist. You're reviewing output, not recalling a process. The code might be subtly wrong in a way that's invisible on read-through — an off-by-one in a slice, a mutable default argument (Chapter 3), a comparison that should be `is` and is `==`, an exception silently swallowed. AI-generated code is also, structurally, extremely plausible: it uses idiomatic names, sensible structure, and confident docstrings, all of which make careful reading *harder*, not easier, because your pattern-matching brain says "this looks like code that works."

Automated tests are how you convert "this looks right" into "this is verified to behave correctly for these specific inputs." A test suite is not just a safety net for future changes — for AI-assisted work it is the primary evidence that the code does what it claims. If you can't point to a test that would fail if the logic were wrong, you haven't reviewed the logic, you've reviewed the prose.

This reframes what to look for as a reviewer: not just "are there tests" but "do these tests fail if I mentally break the implementation." A useful exercise when reviewing any AI-generated function-plus-tests pair is to imagine flipping a condition, off-by-one-ing a bound, or removing error handling, and ask whether any test in the suite would go red. If the answer is no, the suite is decorative.

## pytest Essentials

pytest is the de facto standard test runner. Three properties make it dominant over the standard library's `unittest`: plain `assert` statements (no `self.assertEqual` ceremony), a rich fixture system for setup/teardown and dependency injection, and near-zero boilerplate for simple cases.

### Discovery and plain assert

pytest finds tests by convention: files named `test_*.py` or `*_test.py`, functions named `test_*` inside them, classes named `Test*` with methods named `test_*` (and no `__init__`). No registration, no base class required for function-style tests.

```python
# test_math_utils.py
from math_utils import clamp

def test_clamp_within_range():
    assert clamp(5, low=0, high=10) == 5

def test_clamp_below_range():
    assert clamp(-3, low=0, high=10) == 0

def test_clamp_above_range():
    assert clamp(15, low=0, high=10) == 10
```

pytest rewrites `assert` at import time so failures show the actual values of subexpressions (`assert clamp(...) == 5` failing prints what `clamp(...)` actually returned), without you needing `assertEqual`-style helper methods.

### Fixtures

A fixture is a function decorated with `@pytest.fixture` that provides setup (and optional teardown) for tests. Tests request fixtures by naming them as parameters — pytest resolves this by name matching, which is the main thing to watch for when reading test code: the connection between a test and its fixture is implicit, not an explicit call.

```python
import pytest

class Database:
    def __init__(self):
        self.records = {}
        self.connected = True

    def close(self):
        self.connected = False

@pytest.fixture
def db():
    conn = Database()
    yield conn          # value handed to the test
    conn.close()         # teardown, runs after the test regardless of pass/fail

def test_insert_and_read(db):
    db.records["a"] = 1
    assert db.records["a"] == 1
    assert db.connected
```

The `yield` splits the fixture into setup (before) and teardown (after) — this is the same generator-as-context-manager pattern from Chapter 7's `@contextmanager`. Teardown runs even if the test raises, which is why fixtures are preferred over ad hoc setup at the top of a test for anything that owns a resource (files, connections, temp directories).

Fixture **scope** controls how often it's recreated: `scope="function"` (default, one per test), `"class"`, `"module"`, or `"session"` (created once for the whole test run). A reviewer should notice when a fixture with session or module scope is *mutable state shared across tests* — that's a common source of test order-dependence: test A passes alone but fails when run after test B because B mutated the shared fixture.

```python
@pytest.fixture(scope="module")
def shared_cache():
    return {}  # DANGER: same dict object handed to every test in the module

def test_one(shared_cache):
    shared_cache["x"] = 1
    assert shared_cache["x"] == 1

def test_two(shared_cache):
    # passes only because test_one ran first and left "x" behind —
    # this test is not actually independent
    assert "x" in shared_cache
```

Built-in fixtures worth recognizing on sight: `tmp_path` (a unique `pathlib.Path` per test, auto-cleaned), `monkeypatch` (safely set/unset attributes, env vars, dict entries, with automatic revert), and `capsys` (capture stdout/stderr).

### Parametrize

`@pytest.mark.parametrize` runs one test body against many input/output pairs, which is both more concise and more thorough than copy-pasting near-identical test functions.

```python
import pytest
from math_utils import clamp

@pytest.mark.parametrize("value, low, high, expected", [
    (5, 0, 10, 5),
    (-3, 0, 10, 0),
    (15, 0, 10, 10),
    (0, 0, 10, 0),      # boundary: exactly at low
    (10, 0, 10, 10),    # boundary: exactly at high
])
def test_clamp(value, low, high, expected):
    assert clamp(value, low=low, high=high) == expected
```

Each row becomes its own reported test case (`test_clamp[5-0-10-5]`, etc.), so a failure points at exactly which input broke. When reviewing parametrized tests, check the *boundary* cases specifically — a suite that only exercises "comfortably inside the range" values proves nothing about off-by-one errors at the edges, which is exactly where AI-generated boundary logic tends to be wrong.

### Testing exceptions

`pytest.raises` is a context manager that asserts a specific exception type is raised inside its block — and the block should fail the test if the exception *doesn't* occur.

```python
import pytest

def parse_positive_int(s: str) -> int:
    n = int(s)
    if n <= 0:
        raise ValueError(f"expected a positive integer, got {n}")
    return n

def test_parse_positive_int_rejects_zero():
    with pytest.raises(ValueError, match="expected a positive"):
        parse_positive_int("0")

def test_parse_positive_int_accepts_valid():
    assert parse_positive_int("42") == 42
```

`match` runs a regex search against `str(exception)`, which additionally verifies you raised the exception *for the reason you think*, not merely that some `ValueError` occurred somewhere in the call. This distinction matters: a bug that raises `ValueError` from an unrelated line inside the function would still pass a bare `pytest.raises(ValueError)` — Chapter 7 covered why overly broad exception handling is risky, and overly broad exception *assertions* have the same failure mode in reverse.

---
**🔍 AI Code Review Corner**

*Would you approve this test in a PR?*

```python
import pytest
from orders import apply_discount

@pytest.mark.parametrize("price, pct, expected", [
    (100, 10, 90),
    (200, 25, 150),
])
def test_apply_discount(price, pct, expected):
    try:
        result = apply_discount(price, pct)
        assert result == expected
    except Exception:
        pass
```

<details>
<summary>What's wrong — click to reveal</summary>

The bare `except Exception: pass` swallows *any* failure, including the `assert` itself — `AssertionError` is a subclass of `Exception`. This test passes whether `apply_discount` works, raises, or returns garbage. It's not testing anything; it's a suite entry that can never turn red. This pattern shows up in AI-generated tests surprisingly often, usually introduced while "handling" an unrelated exception the author was worried about.

```python
import pytest
from orders import apply_discount

@pytest.mark.parametrize("price, pct, expected", [
    (100, 10, 90),
    (200, 25, 150),
])
def test_apply_discount(price, pct, expected):
    assert apply_discount(price, pct) == expected
```

</details>
---

## Mocking with unittest.mock

`unittest.mock` lets you replace a real object with a stand-in that records calls and returns canned values, so a test can isolate the unit under test from slow, flaky, or external dependencies (networks, databases, the filesystem, the clock).

### Mock and patch

A `Mock` (or `MagicMock`, which additionally supports dunder methods like `__len__`) auto-creates any attribute or method you access on it, and records every call.

```python
from unittest.mock import Mock

def send_notification(user, notifier):
    notifier.send(user.email, "Welcome!")
    return True

notifier = Mock()
user = Mock(email="a@example.com")

send_notification(user, notifier)

notifier.send.assert_called_once_with("a@example.com", "Welcome!")
```

`patch` temporarily replaces an object at a given import path for the duration of a test, then restores it — used to swap out a real dependency (an HTTP client, a database session) that the code under test imports and calls directly.

```python
from unittest.mock import patch
import requests

def fetch_status(url: str) -> int:
    response = requests.get(url, timeout=5)
    return response.status_code

@patch("requests.get")
def test_fetch_status(mock_get):
    mock_get.return_value.status_code = 200
    assert fetch_status("https://example.com") == 200
    mock_get.assert_called_once_with("https://example.com", timeout=5)
```

The critical detail: `patch` targets the name *as looked up in the module under test*, not where the object is originally defined. If `fetch_status` lives in `myapp/client.py` and does `import requests; requests.get(...)`, you patch `"requests.get"` (or, more robustly, `"myapp.client.requests.get"`). If instead `client.py` did `from requests import get`, you'd need to patch `"myapp.client.get"` — patching `"requests.get"` in that case does nothing, because `client.py` already holds its own reference to the original function. This is the single most common reason a mock silently fails to intercept anything and a test ends up making a real network call.

### What should and shouldn't be mocked

Mock things that are slow, nondeterministic, external, or destructive: network calls, database writes, `time.time()`/`datetime.now()`, file system access, subprocess calls, third-party paid APIs. Don't mock the thing you're actually trying to test, and don't mock so deep into your own code that the test stops exercising real logic.

| Mock this | Don't mock this |
|---|---|
| An HTTP client hitting a real API | Your own pure functions (parsing, validation, math) |
| A database session/connection | The ORM model classes themselves, usually |
| `datetime.now()` for deterministic time-based logic | Standard library data structures (`list`, `dict`) |
| A third-party SDK client | The function under test's own internal helper calls, generally |

### The "testing the mock" failure mode

The most important judgment skill here: a test that mocks so much of the code under test that all it verifies is "the mock was called with the arguments I told it to expect" — which is circular. This is extremely common in AI-generated tests because it's the easiest kind of test to write and it always passes.

```python
from unittest.mock import Mock

class OrderService:
    def __init__(self, repo, pricing):
        self.repo = repo
        self.pricing = pricing

    def checkout(self, order_id):
        order = self.repo.get(order_id)
        total = self.pricing.calculate(order)
        self.repo.save(order_id, total=total)
        return total

def test_checkout_bad():
    repo = Mock()
    pricing = Mock()
    pricing.calculate.return_value = 42

    service = OrderService(repo, pricing)
    result = service.checkout("order-1")

    # This only proves calculate() returns whatever we told it to return,
    # and that checkout() passes that value through. It proves nothing
    # about whether the real pricing logic, or the wiring between
    # repo.get() and pricing.calculate(), is correct.
    assert result == 42
```

This test will pass even if `checkout` never calls `self.repo.get` at all, as long as it calls `pricing.calculate` and returns its result — because `pricing` is fully faked, the assertion says nothing about real behavior. A stronger version verifies the *interactions*, and pairs the mocked-collaborator unit test with a separate integration test that exercises real `pricing.calculate` logic unmocked:

```python
def test_checkout_calls_pricing_with_fetched_order():
    order = {"id": "order-1", "items": [...]}
    repo = Mock()
    repo.get.return_value = order
    pricing = Mock()
    pricing.calculate.return_value = 42

    service = OrderService(repo, pricing)
    result = service.checkout("order-1")

    repo.get.assert_called_once_with("order-1")
    pricing.calculate.assert_called_once_with(order)   # right argument, not just any call
    repo.save.assert_called_once_with("order-1", total=42)
    assert result == 42

def test_pricing_calculate_applies_tax():   # exercises real pricing logic, unmocked
    from pricing import PricingEngine
    order = {"items": [{"price": 100, "qty": 2}]}
    assert PricingEngine(tax_rate=0.1).calculate(order) == 220
```

As a reviewer, the question to ask of every mocked test is: "if I introduced a real bug in the un-mocked collaboration — the wiring between these objects, or the real logic inside the mocked-out class — would any test in this suite catch it?" If every test that touches a component mocks that component, the answer is no, and there's a coverage gap even though the percentage number looks fine.

## Coverage Basics

Coverage tools (`coverage.py`, typically run via `pytest-cov`) instrument code execution and report which lines ran during the test suite.

```bash
pip install pytest-cov
pytest --cov=myapp --cov-report=term-missing
```

A typical report:

```text
Name                 Stmts   Miss  Cover   Missing
--------------------------------------------------
myapp/orders.py         42      6    86%   57-59, 71-73
myapp/pricing.py        30      0   100%
myapp/notify.py         18     12    33%   5-9, 14-24
--------------------------------------------------
TOTAL                    90     18    80%
```

The `Missing` column names exact line numbers never executed by any test — that's the single most actionable piece of information here, more useful than the percentage. Read those lines: are they an error-handling branch nobody tests? An `else` clause? A whole untested module?

The critical thing to internalize as a reviewer: **coverage measures execution, not verification.** A line can be "covered" by a test that calls the function and asserts nothing about the result, or asserts something trivially true. 100% coverage is consistent with a test suite that catches zero real bugs.

```python
def divide(a, b):
    if b == 0:
        raise ZeroDivisionError("cannot divide by zero")
    return a / b

def test_divide():
    divide(10, 2)   # line covered — but no assertion at all
```

This test gives `divide` 100% line coverage for its main path (though not the `b == 0` branch) while verifying nothing. Coverage percentage is a *lower bound signal* — low coverage reliably tells you there are untested paths; high coverage does not reliably tell you the tests are good. Treat a coverage report as a map of where to go read the actual test assertions, not as a quality score by itself. `--cov-report=term-missing` with branch coverage (`--cov-branch`) is more informative than statement coverage alone, since it also flags an `if` whose `else` never ran even if every line individually executed.

## Linting and Formatting

Linters catch classes of bugs and style issues without running the code; formatters make style a non-issue by removing it from human judgment entirely.

| Tool | Role | Notes |
|---|---|---|
| `black` | Formatter | Opinionated, no configuration for style choices — deliberately not "customizable" so nobody argues about it |
| `isort` | Import sorting | Groups stdlib / third-party / local imports; largely subsumed by `ruff` now |
| `ruff` | Linter (+ formatter) | Rust-based, extremely fast, reimplements most of flake8/pyflakes/pycodestyle/isort/pyupgrade rule sets in one tool |
| `mypy` / `pyright` | Type checker | Covered in depth in Chapter 8 |

Most new projects converge on `ruff` for both linting and import sorting (and increasingly its own formatter, `ruff format`, as a black-compatible alternative), because running one fast tool beats running four slower ones with overlapping config.

### Reading lint output

```text
myapp/orders.py:12:1: F401 'datetime' imported but unused
myapp/orders.py:34:5: B006 Do not use mutable data structures for argument defaults
myapp/orders.py:41:9: E712 comparison to True should be 'if cond is True:' or 'if cond:'
myapp/orders.py:58:1: C901 'process_order' is too complex (14 > 10)
```

Each line is `file:line:col: CODE message`. The code prefix tells you the rule family: `F` codes are pyflakes (correctness — unused imports, undefined names), `E`/`W` are pycodestyle (style), `B` is bugbear (common bug patterns — the `B006` above is exactly the mutable-default-argument trap from Chapter 3), `C901` is cyclomatic complexity. `F` and `B` codes are worth taking seriously every time; they usually point at real bugs, not taste. `E`/`W` codes are almost always auto-fixable and not worth debating.

The reviewer skill here is distinguishing a **suppressed warning that's actually fine** from one that's hiding a real problem:

```python
import os  # noqa: F401  — re-exported for backward compatibility, used by callers via `from myapp.orders import os`
```

versus

```python
def handler(request, response=[]):  # noqa: B006
    response.append(request.id)
    return response
```

The first suppression explains *why* the rule doesn't apply here. The second suppresses a genuine bug (Chapter 3's mutable default argument trap) with no justification — a `# noqa` with no comment, or a comment that just restates the rule, is a signal to actually look at the flagged line rather than trust that it was reviewed.

### pre-commit hooks

`pre-commit` runs configured checks automatically before each commit, so lint/format problems never reach the repository history in the first place.

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.6.9
    hooks:
      - id: ruff
        args: [--fix]
      - id: ruff-format
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.6.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-added-large-files
```

Installed once with `pre-commit install`, this makes `git commit` run each hook against changed files, blocking the commit if a hook modifies files or fails. When reviewing a repo's setup, check whether CI *also* runs these checks (`pre-commit run --all-files` in the CI pipeline) — a pre-commit config that only runs locally is easy to bypass with `git commit --no-verify`, so CI enforcement is what actually guarantees the invariant for a team.

## Environments and Packaging

### venv and pip, the baseline

```bash
python -m venv .venv
source .venv/bin/activate      # .venv\Scripts\activate on Windows
pip install -r requirements.txt
```

A virtual environment isolates a project's installed packages from the system Python and from other projects. `requirements.txt` is the traditional dependency list, but plain `pip freeze > requirements.txt` output has a well-known weakness: it pins exact versions with no distinction between "this is a direct dependency I chose" and "this is a transitive dependency pip pulled in," which makes the file hard to maintain by hand and easy to let drift.

### pyproject.toml, the modern standard

`pyproject.toml` (standardized by PEP 517/518/621) is now the single place for project metadata, dependencies, and tool configuration, replacing the old scatter of `setup.py`, `setup.cfg`, and tool-specific config files.

```toml
[project]
name = "myapp"
version = "0.3.0"
description = "Order processing service"
requires-python = ">=3.11"
dependencies = [
    "requests>=2.31,<3",
    "pydantic>=2.5",
]

[project.optional-dependencies]
dev = ["pytest>=8", "pytest-cov", "ruff", "mypy"]

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[tool.ruff]
line-length = 100

[tool.pytest.ini_options]
testpaths = ["tests"]
```

Version specifiers like `>=2.31,<3` express intent (compatible with 2.x, upgrade freely within it) in a way a frozen `==2.31.0` pin doesn't. But specifiers alone don't guarantee reproducibility across machines or time — for that you need a **lockfile** that pins the exact resolved versions of every direct and transitive dependency. This is where modern tooling diverges from raw pip.

| Tool | Model |
|---|---|
| `pip` + `requirements.txt` | Manual, no built-in lockfile or dependency resolution guarantees; `pip-tools`' `pip-compile` bolts on locking |
| `poetry` | Full project + dependency manager; `poetry.lock` is the lockfile, `pyproject.toml` holds declared ranges |
| `uv` | Rust-based, extremely fast; drop-in replacement for pip/pip-tools/venv workflows, plus its own `uv.lock` project mode compatible with standard `pyproject.toml` |

The thing to check in review: does the project have a **lockfile checked into version control** (`poetry.lock`, `uv.lock`, or a `pip-compile`-generated fully-pinned requirements file), separate from the human-editable range specifiers? Without one, "works on my machine" and "works in CI" can silently diverge as transitive dependencies release new versions — a bug class that has nothing to do with the application code and everything to do with an unreproducible environment.

## Project Structure: src Layout and `__init__.py`

### Flat vs src layout

```text
# flat layout                    # src layout
myapp/                           myapp/
├── myapp/                       ├── src/
│   ├── __init__.py              │   └── myapp/
│   └── orders.py                │       ├── __init__.py
├── tests/                       │       └── orders.py
│   └── test_orders.py           ├── tests/
└── pyproject.toml                │   └── test_orders.py
                                  └── pyproject.toml
```

In a flat layout, the package directory sits at the repo root alongside `tests/`, which means the package is importable simply because the current working directory is on `sys.path` when you run `pytest` from the repo root — even if it was never actually installed. That can mask a packaging bug: code that works when you run tests from the repo root but fails once actually installed (missing files in the built wheel, an incorrect `package_dir`), because the test run was never exercising the installed package at all.

The `src` layout forces the package under `src/myapp/`, which is *not* automatically on `sys.path`. This means the test suite can only import `myapp` if it's actually installed (typically via `pip install -e .`, an "editable install"), which makes the test run a real proxy for "does the built package work," not just "does the source tree work when the working directory happens to be right." This is why `src` layout has become the recommended default for anything meant to be packaged and distributed — it's a project-structure choice that exists specifically to catch a class of packaging bug earlier.

### What `__init__.py` actually does

An `__init__.py` file (even empty) marks a directory as a regular package and is the module that runs when the package is first imported — code placed there executes once, and names assigned there become attributes of the package. It is commonly used to curate a package's public surface:

```python
# myapp/__init__.py
from myapp.orders import OrderService
from myapp.pricing import PricingEngine

__all__ = ["OrderService", "PricingEngine"]
```

This lets callers write `from myapp import OrderService` instead of `from myapp.orders import OrderService`, decoupling the public API from internal file layout. `__all__` additionally controls what `from myapp import *` exports (Chapter 2 territory, but worth restating: `import *` is still generally discouraged in application code regardless of `__all__`).

What it does *not* do, contrary to a common assumption: it is not strictly required for a directory to be importable. Since Python 3.3, **namespace packages** let a directory without any `__init__.py` still be imported, using an implicit mechanism intended mainly for splitting a single logical package across multiple distributions. For ordinary application and library code, you almost always still want an explicit `__init__.py` — its absence is easy to mistake for an oversight rather than a deliberate namespace-package design, and it forfeits the chance to curate the package's public API. When reviewing a project, an empty `__init__.py` is normal and fine; a *missing* one on a directory that's clearly meant to be an ordinary package is worth asking about.

---
**🔍 AI Code Review Corner**

*A generated `pyproject.toml` snippet — anything missing?*

```toml
[project]
name = "myapp"
version = "0.1.0"
dependencies = [
    "requests",
    "pydantic",
]
```

<details>
<summary>What's wrong — click to reveal</summary>

No version constraints at all on either dependency means `pip install` can resolve to literally any version ever published, including a future major version with breaking changes — there's no lockfile shown either, so nothing here is reproducible. `requires-python` is also missing, so the project doesn't declare which interpreter versions it actually supports.

```toml
[project]
name = "myapp"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = [
    "requests>=2.31,<3",
    "pydantic>=2.5,<3",
]
```

And a lockfile (`uv.lock`, `poetry.lock`, or a pip-compile'd fully-pinned file) should be committed alongside this so CI and every developer resolve to identical versions.

</details>
---

**Trace It**

```python
from unittest.mock import patch

# billing.py contains:
#     from payments import charge
#     def process(amount):
#         return charge(amount)

@patch("billing.charge")
def test_process(mock_charge):
    mock_charge.return_value = "ok"
    result = process(100)
    print(result)
```

What does this print — `"ok"`, or does it fail?

<details><summary>Reveal answer</summary>

It prints `"ok"`. Because `billing.py` did `from payments import charge`, the name `charge` lives directly in the `billing` module's namespace — `billing.charge` — not as `payments.charge` accessed through `billing`. Patching `"billing.charge"` correctly replaces the reference that `process` actually calls. Had the test instead patched `"payments.charge"`, it would silently do nothing: `billing.process` would still call the *original* `charge` function, because `billing` already holds its own bound reference to it from the `from ... import` statement.

</details>

## Chapter Review Checklist

- [ ] Does every test assert something meaningful, or does it just call the function and let a bare `except: pass` (or no assertion at all) swallow the result?
- [ ] For mocked tests, would a real bug in the un-mocked collaboration between components actually cause any test to fail?
- [ ] Are `pytest.raises` blocks paired with a `match=` (or equivalent) check that verifies *why* the exception was raised, not just that some exception of that type occurred?
- [ ] Do parametrized tests include boundary values (empty input, zero, exactly-at-limit), not only comfortable mid-range cases?
- [ ] Are fixtures with `module` or `session` scope free of mutable shared state that could make tests order-dependent?
- [ ] Does `patch(...)` target the name as imported in the module under test, not the name's original definition location?
- [ ] Is the coverage report being read for *which lines are missing*, rather than treated as a single pass/fail percentage?
- [ ] Are `# noqa` / lint-suppression comments accompanied by a reason, and do any suppress genuine bug-pattern rules (like bugbear's mutable-default check) rather than cosmetic ones?
- [ ] Does CI actually run the same lint/format checks as any local pre-commit hooks, so they can't be silently bypassed with `--no-verify`?
- [ ] Does the project pin dependency ranges in `pyproject.toml` and commit an actual lockfile, rather than relying on unpinned installs or a hand-maintained `requirements.txt`?
- [ ] If the project uses a flat layout instead of `src`, is there a reason to trust that tests exercise the installed package and not just the source tree via working-directory imports?
- [ ] Is `__init__.py` present (even if empty) on ordinary package directories, or is a namespace package being used deliberately rather than by accident?

## Quick Recap

- Tests matter more for AI-generated code because you lack the mental model that comes from having typed it yourself — a test that would fail on a broken implementation is your actual evidence of correctness, not the code's readability.
- pytest's fixtures (`yield`-based setup/teardown, scope), `parametrize` (including boundary cases), and `pytest.raises` (with `match`) are the core toolkit; watch for shared mutable state in wide-scoped fixtures.
- Mock external, slow, or nondeterministic dependencies — not the logic under test itself; `patch` targets the name as imported into the module under test, not its original definition site.
- A test suite where every collaborator is mocked can pass while verifying nothing about real wiring or logic — always ask what real bug would make the suite fail.
- Coverage percentage is a lower-bound signal (low coverage reliably means untested paths exist) but not a quality score — 100% coverage is compatible with assertion-free tests.
- `ruff` now covers most of what flake8/isort/pyupgrade used to do separately; `F`/`B`-family lint codes usually indicate real bugs and deserve more scrutiny than style codes, and unexplained `# noqa` suppressions are a review flag.
- `pyproject.toml` with version-range dependencies plus a committed lockfile (from `uv`, `poetry`, or `pip-compile`) is what makes an environment reproducible — ranges alone are not enough.
- The `src` layout plus an editable install makes tests exercise the actually-installed package rather than an accidental working-directory import; `__init__.py` marks a package and curates its public API via imports and `__all__`, but isn't strictly required for importability since namespace packages exist.
