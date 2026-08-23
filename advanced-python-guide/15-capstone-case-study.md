# Chapter 15: Capstone Case Study: Reading a Real Codebase

**Estimated study time:** 2 hours

## Learning Objectives

- You'll be able to navigate an unfamiliar module by finding entry points and following imports outward, before judging whether any single line is correct.
- You'll be able to separate "build a mental model of what this code is trying to do" from "judge whether it does that correctly" as two distinct passes, and explain why collapsing them produces sloppy reviews.
- You'll be able to spot a generator silently exhausted before the code that needs it runs, producing a pipeline that "succeeds" while doing nothing.
- You'll be able to recognize unsafe SQL string interpolation on sight and explain why parameterized queries are non-negotiable even in throwaway scripts.
- You'll be able to judge whether a docstring, type hint, or test suite is trustworthy documentation or a stale artifact that actively misleads a reviewer.
- You'll be able to map what you've learned across this book onto next steps — web frameworks, the data/ML stack, or packaging a real library — and approach any of them with the same critical eye.

## How to Read Code You Didn't Write

Every chapter so far has handed you a concept and a snippet that demonstrates it. Real code doesn't arrive that way. It arrives as a pull request, a cloned repository, or a file someone pastes into a chat with "can you check this before I merge it?" — with no roadmap, and often thousands of lines you didn't ask for. The skill this final chapter builds is the one the rest of the book was preparing you for: approaching an unfamiliar codebase fast enough to be useful, and forming a judgment you can defend.

**Don't start at the top of the file.** Reading a module start to finish, line by line, is the slowest possible way to understand it, because the first function you hit is rarely the one that matters most. Instead:

**1. Find the entry points first.** An entry point is where execution actually begins: a `if __name__ == "__main__":` block, a CLI defined with `argparse` or `click`, a `main()` referenced in `pyproject.toml`'s `[project.scripts]`, a web framework's route decorators, or — often the fastest route in — the test suite. Tests call the public API the way a real caller would, which makes `tests/` frequently the best "documentation" a project has, stale docstrings notwithstanding. If you can't find where a program starts, you can't yet know which of its functions are load-bearing and which are dead weight.

**2. Follow imports outward from there, not downward through the file.** Once you know where execution starts, trace the calls it makes: what does it import, what does *that* import, and so on. This builds a dependency graph in your head — which modules are leaves (no further internal dependencies, usually the safest to reason about in isolation) and which are hubs that many other modules route through (usually where bugs have the widest blast radius, and where you should scrutinize interface changes hardest).

**3. Build the mental model before you critique anything.** Resist the urge to flag the first thing that looks off. Your first pass through unfamiliar code should answer: What are the layers? Where does data enter the system and where does it leave (files, network calls, a database, a queue)? What are the invariants the author seems to be assuming — is an ID always a string, can a list ever be empty, is this function guaranteed to run inside a transaction? Only once you can answer those does a second, evaluative pass make sense. Judging correctness before you understand intent produces reviews that nitpick style while missing the fact that the function silently does nothing under a common input — exactly the kind of bug this chapter's worked example plants.

This two-pass discipline matters more, not less, with AI-generated code. A generated module is often internally consistent and confidently commented, which makes it easy to accept the author's framing of what the code does instead of independently verifying it against what the code *actually* does.

---
**🔍 AI Code Review Corner**

*The docstring reads fine. Does the code underneath it actually match?*

```python
def get_active_users(users: list[User]) -> list[User]:
    """Return users who logged in within the last 30 days."""
    return [u for u in users if u.is_active]
```

<details>
<summary>What's wrong — click to reveal</summary>

The docstring promises a time-based filter ("last 30 days"), but the implementation checks a boolean `is_active` flag that has nothing to do with login recency. This is a common AI-generated pattern: the docstring is written to match the function *name*, and the body is a plausible-looking but different implementation. A reviewer who trusts the docstring instead of tracing the code will approve a function that doesn't do what every caller will assume it does.

```python
from datetime import datetime, timedelta

def get_active_users(
    users: list[User], now: datetime | None = None
) -> list[User]:
    """Return users who logged in within the last 30 days."""
    now = now or datetime.now()
    cutoff = now - timedelta(days=30)
    return [u for u in users if u.last_login is not None and u.last_login >= cutoff]
```

The corrected version also takes an injectable `now` — a small habit that makes the function deterministically testable (Chapter 11) instead of dependent on wall-clock time.

</details>
---

## Worked Walkthrough: A Small Ingestion Pipeline

Below is a complete, realistic module — the kind of thing that shows up in a PR titled "nightly signup ingest." It streams signup events out of a JSON-lines export, validates and normalizes them, and writes the clean records into SQLite. Read it once for structure before you read it for bugs.

```python
"""
customer_ingest.py — nightly pipeline: fetch raw signup events from a JSONL
export, validate them into typed records, normalize a couple of fields, and
persist the clean rows into SQLite for the reporting layer to query.
"""
from __future__ import annotations

import json
import logging
import sqlite3
from dataclasses import dataclass
from pathlib import Path
from typing import Iterator

logger = logging.getLogger(__name__)


@dataclass(frozen=True)
class SignupEvent:
    user_id: str
    email: str
    plan: str
    referral_code: str | None


class ValidationError(Exception):
    """Raised when a raw record fails schema validation."""


def fetch_events(path: Path) -> Iterator[dict]:
    """Stream raw JSON objects out of a newline-delimited export file."""
    with path.open("r", encoding="utf-8") as fh:
        for line_number, line in enumerate(fh, start=1):
            line = line.strip()
            if not line:
                continue
            try:
                yield json.loads(line)
            except json.JSONDecodeError:
                logger.warning("Skipping malformed JSON on line %d", line_number)


def validate(raw: dict) -> SignupEvent:
    """Coerce and check one raw record. Raises ValidationError on any problem."""
    required = ("user_id", "email", "plan")
    missing = [key for key in required if key not in raw]
    if missing:
        raise ValidationError(f"missing fields: {missing}")
    if "@" not in raw["email"]:
        raise ValidationError(f"malformed email: {raw['email']!r}")
    return SignupEvent(
        user_id=str(raw["user_id"]),
        email=raw["email"].strip().lower(),
        plan=raw.get("plan", "free"),
        referral_code=raw.get("referral_code"),
    )


def validate_all(raw_events: Iterator[dict]) -> Iterator[SignupEvent]:
    """Validate a stream of raw dicts, logging and dropping bad ones."""
    for raw in raw_events:
        try:
            yield validate(raw)
        except ValidationError as exc:
            logger.warning("Dropping invalid record: %s", exc)


def persist(events: Iterator[SignupEvent], db_path: Path) -> int:
    """Insert validated events into SQLite. Returns the number of rows written."""
    conn = sqlite3.connect(db_path)
    conn.execute(
        """
        CREATE TABLE IF NOT EXISTS signups (
            user_id TEXT PRIMARY KEY,
            email TEXT NOT NULL,
            plan TEXT NOT NULL,
            referral_code TEXT
        )
        """
    )
    written = 0
    for event in events:
        conn.execute(
            f"INSERT OR REPLACE INTO signups VALUES "
            f"('{event.user_id}', '{event.email}', '{event.plan}', '{event.referral_code}')"
        )
        written += 1
    conn.commit()
    conn.close()
    return written


def run_pipeline(export_path: Path, db_path: Path) -> None:
    raw_events = fetch_events(export_path)
    validated = validate_all(raw_events)
    validated_list = list(validated)
    logger.info("Validated %d events", len(validated_list))
    written = persist(validated, db_path)
    logger.info("Persisted %d rows", written)


if __name__ == "__main__":
    logging.basicConfig(level=logging.INFO)
    run_pipeline(Path("signups.jsonl"), Path("warehouse.db"))
```

### Forming the mental model

Before judging this, name what it's doing and why it's structured this way.

- **Entry point:** the `if __name__ == "__main__":` block calls `run_pipeline`, which is the top of the dependency graph — everything else is called from there, directly or transitively. That's where to start reading, not `fetch_events` just because it's defined first.
- **Three-stage generator pipeline:** `fetch_events` → `validate_all` → `persist` each take and return an `Iterator`, not a list. This is a deliberate, Chapter-6-style choice: for a large export file, materializing every raw dict, then every validated record, in memory at once would be wasteful. Chaining generators means each record flows through fetch → validate → persist one at a time, with only one record's worth of work in flight.
- **A dedicated exception type (`ValidationError`)** instead of raising `ValueError` or returning `None` on bad input. This lets `validate_all` catch precisely the failure mode it knows how to handle (a bad record) without accidentally swallowing an unrelated bug that happens to also raise `ValueError`.
- **`frozen=True` on the dataclass** signals that a `SignupEvent` is a value, not a mutable object passed around and edited in place — appropriate for something that's about to become a row in a database.
- **Logging, not `print`**, for both the "skip and continue" cases and the summary counts — the right call for anything meant to run unattended (Chapter 7).

That's the architecture, and it's sound. Now the second pass: does the implementation actually deliver what this design promises? Before reading on, trace `run_pipeline` by hand — what is `validated` at each line, and what happens when `persist` iterates it? Then look closely at how the `INSERT` statement in `persist` is built. There are two real, separate defects here.

<details>
<summary>What's wrong — click to reveal</summary>

**Bug 1 — the generator is exhausted before `persist` ever sees it.** `validated = validate_all(raw_events)` is a generator, not a collection — it can be iterated exactly once. `validated_list = list(validated)` fully drains it in order to log a count. Two lines later, `persist(validated, db_path)` receives the *same, now-exhausted* generator object; its `for event in events:` loop runs zero times. `written` stays `0`. Nothing raises — `persist` returns `0`, `run_pipeline` logs `"Persisted 0 rows"`, and the process exits with status 0. In a nightly cron job, this fails silently forever: no exception, no crash, no rows, no alert. This is exactly the class of bug that trips up an AI-generated or AI-reviewed pipeline, because every individual function is correct in isolation — the defect is only visible in how the caller wires two generators together, which requires tracing execution, not reading each function on its own.

**Bug 2 — the `INSERT` is built with an f-string instead of parameters.** `persist` interpolates `event.email`, `event.plan`, and friends directly into the SQL text. Beyond the obvious injection risk if any of this data ever originates from user input (it does — it's a signup form), it breaks on ordinary data: an email or referral code containing a single quote (`o'brien@example.com`) produces malformed SQL and a runtime `sqlite3.OperationalError`. `sqlite3.Cursor.execute` accepts parameters for exactly this reason.

```python
def persist(events: Iterator[SignupEvent], db_path: Path) -> int:
    """Insert validated events into SQLite. Returns the number of rows written."""
    written = 0
    with sqlite3.connect(db_path) as conn:
        conn.execute(
            """
            CREATE TABLE IF NOT EXISTS signups (
                user_id TEXT PRIMARY KEY,
                email TEXT NOT NULL,
                plan TEXT NOT NULL,
                referral_code TEXT
            )
            """
        )
        for event in events:
            conn.execute(
                "INSERT OR REPLACE INTO signups VALUES (?, ?, ?, ?)",
                (event.user_id, event.email, event.plan, event.referral_code),
            )
            written += 1
    return written


def run_pipeline(export_path: Path, db_path: Path) -> None:
    raw_events = fetch_events(export_path)
    validated_list = list(validate_all(raw_events))
    logger.info("Validated %d events", len(validated_list))
    written = persist(iter(validated_list), db_path)
    logger.info("Persisted %d rows", written)
```

The fix materializes the validated records into a list exactly once and reuses that list for both the count and the persist step, and switches the `INSERT` to a parameterized query. As a bonus, wrapping the connection in a `with` block (Chapter 7) means the transaction commits on success and rolls back automatically if `persist` raises partway through — the original manual `conn.commit(); conn.close()` never ran either of those on an exception.

</details>

---
**🔍 AI Code Review Corner**

*A `try`/`except` that "handles" the error. Does it handle the right one?*

```python
def load_config(path: str) -> dict:
    try:
        with open(path) as f:
            return json.load(f)
    except Exception:
        logger.warning("Could not load config, using defaults")
        return {}
```

<details>
<summary>What's wrong — click to reveal</summary>

`except Exception:` catches a missing file and a genuinely corrupt config file identically, silently falling back to defaults either way. A missing file is often fine to default around; a corrupt file usually means something is actively broken and the operator needs to know — running silently on wrong defaults in production is worse than crashing loudly at startup. Catch what you can actually recover from, and let the rest propagate (Chapter 7).

```python
def load_config(path: str) -> dict:
    try:
        with open(path) as f:
            return json.load(f)
    except FileNotFoundError:
        logger.warning("No config at %s, using defaults", path)
        return {}
    except json.JSONDecodeError:
        logger.error("Config at %s is corrupt", path)
        raise
```

</details>
---

**Trace It**

This one isn't from the pipeline above, but the same "trace before you judge" discipline catches it instantly — and it's the kind of thing that hides in plausible-looking helper functions everywhere, including AI-generated ones. Predict the exact output before revealing it.

```python
def add_referral(events, code="signup", seen=[]):
    seen.append(code)
    events.append({"code": code, "count": len(seen)})
    return events

first = add_referral([])
second = add_referral([])
print(first)
print(second)
```

<details>
<summary>Reveal answer</summary>

```text
[{'code': 'signup', 'count': 1}]
[{'code': 'signup', 'count': 2}]
```

`seen=[]` is a mutable default argument, evaluated once when the function is defined, not once per call (as you saw in Chapter 3). Both calls share the exact same list object, so it keeps growing across calls that look independent. `events`, by contrast, is fresh each time because the caller passes a new `[]` explicitly. The fix is the standard one: default to `None` and create the list inside the function body.

</details>

## Where to Go Next

You now have the full toolkit this book set out to build: you can read a class hierarchy and know why it's shaped that way (Chapters 4–5), trace a generator pipeline and know when it's been drained out from under you (Chapter 6, and just now), judge whether error handling actually protects anything (Chapter 7), read type hints skeptically instead of trusting them (Chapter 8), spot a concurrency bug before it ships (Chapter 9), and recognize when AI-generated code's confidence outstrips its correctness (Chapter 14). That's a general-purpose reading skill, not a fixed body of trivia — it transfers to code you've never seen written in a style you've never seen before.

Three directions make sense from here, and each rewards exactly the muscle you've been building:

- **A web framework in depth** (Django, FastAPI, Flask). You already understand decorators, context managers, and async/await well enough to read a route handler critically instead of copying it. What's new is framework-specific convention: request lifecycles, dependency injection systems, ORMs with their own lazy-loading gotchas (an ORM query is a generator-like object with its own exhaustion pitfalls, much like `persist` above).
- **The data/ML stack** (NumPy, pandas, polars, PyTorch). The core shift is thinking in vectorized array operations instead of loops, and learning to distrust silent broadcasting the way you now distrust silent generator exhaustion — a shape mismatch can produce a wrong-but-plausible number instead of a crash.
- **Packaging and shipping a real library.** Chapter 11 covered the essentials — this direction goes deeper: build backends and `pyproject.toml` internals, semantic versioning discipline, private package registries, and the operational side of maintaining something other people depend on in production.

Pick based on what you'll actually be reviewing most. Whichever it is, the method from this chapter is the same: find the entry point, follow the imports outward, build the mental model, and only then start judging.

## Chapter Review Checklist

- [ ] Before reviewing, did you locate the actual entry point (`__main__`, CLI command, route handler, test file) rather than starting at the top of the first file opened?
- [ ] Does every generator get consumed exactly once, or is it passed to two consumers (e.g., a count *and* a processing step) that will silently starve the second one?
- [ ] Does any SQL, shell command, or file path get built by string formatting/concatenation with data that could contain untrusted or unusual characters, instead of using parameterized queries or safe path APIs?
- [ ] Does a docstring's description match what the function body actually computes, or does it describe the function's name rather than its implementation?
- [ ] Does every `except` clause name a specific exception type, and does the handler's behavior (log-and-continue vs. log-and-reraise) match how serious that specific failure actually is?
- [ ] Are database/file connections and transactions wrapped in context managers, so a mid-operation exception can't leave a connection open or a partial write uncommitted?
- [ ] Do any function signatures use a mutable default argument (`[]`, `{}`, or a custom mutable object) that will be shared and silently mutated across calls?
- [ ] Does the test suite for this module actually exercise its public entry points, and can you use it as a faster source of truth than the docstrings?
- [ ] Are "fetch," "validate," and "persist" (or their equivalents) kept as separate, independently testable stages, or tangled together so a bug in one is hard to isolate?
- [ ] If the code is async, does every I/O call inside it actually await a non-blocking operation, rather than calling a blocking library function that stalls the event loop?
- [ ] Does the module log enough at each stage (counts in, counts dropped, counts out) that a silent-failure scenario like the zero-rows-written bug above would show up in the logs even without an exception?

## Quick Recap

- Read unfamiliar code by finding entry points and following imports outward — not top to bottom — to build a dependency map before evaluating anything.
- Separate the two passes explicitly: first understand what the code is trying to do and how it's laid out, then judge whether it actually does that correctly.
- Test suites are often the fastest, most trustworthy documentation available, because they show real calling conventions instead of possibly-stale prose.
- A multi-stage generator pipeline is memory-efficient but fragile: a generator can only be iterated once, and code that both counts and processes the same generator object is a classic silent-failure bug.
- Never build SQL, shell commands, or paths via string interpolation with data that isn't a hardcoded literal — use parameterized queries and the standard library's path/subprocess APIs instead.
- Docstrings, type hints, and comments are claims, not proof — verify them against the actual implementation rather than trusting them as ground truth, especially in AI-generated code.
- The reading discipline built across this book — trace before judging, distrust confident-looking code until verified — transfers directly to any specialization you pursue next: web frameworks, the data/ML stack, or packaging a library for real users.
