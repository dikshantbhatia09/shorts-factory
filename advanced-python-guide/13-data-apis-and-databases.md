# Chapter 13: Data, APIs & Databases

**Estimated study time:** 2.5 hours

## Learning Objectives

- You'll be able to spot file-handling code that silently corrupts data on non-UTF-8 systems or leaks file handles, and explain why `with open(...)` beats manual `open`/`close`.
- You'll be able to judge whether HTTP client code (via `requests` or `httpx`) is production-safe — timeouts, error handling, retry logic, and auth — versus a demo that will hang or fail silently in the real world.
- You'll be able to read pagination and retry/backoff logic for a JSON API and tell whether it terminates correctly and handles partial failures.
- You'll be able to recognize SQL injection vulnerabilities in `sqlite3` code and explain why parameterized queries close that hole while string formatting doesn't.
- You'll be able to explain, at a conceptual level, what an ORM like SQLAlchemy buys you and what it costs, so you can judge whether raw SQL or ORM code is the right tool for a given piece of AI-generated code.
- You'll be able to read a Flask or FastAPI route handler someone else wrote and identify what triggers it, what validates its input, and what it returns — without needing to write one from scratch.

## Files: Encodings and the `with` Pattern

Every file is bytes on disk. Text mode decodes those bytes into `str` using an encoding, and if you don't say which one, Python guesses — and the guess is platform-dependent. On Linux and macOS the default is usually UTF-8; on Windows it's often the system's active code page (e.g., `cp1252`). Code that opens a file without specifying `encoding=` works fine on the author's machine and silently mangles non-ASCII text (accented letters, emoji, curly quotes) on someone else's.

```python
# BAD: relies on platform-default encoding
with open("notes.txt") as f:
    text = f.read()

# GOOD: explicit, portable, reproducible
with open("notes.txt", encoding="utf-8") as f:
    text = f.read()
```

The `with open(...) as f:` pattern is a context manager (mechanics covered in Chapter 7). What matters here is *why* it's non-negotiable for files specifically: an unhandled exception between `open()` and a manual `f.close()` leaks the file descriptor, and on a long-running process (a web server, a batch job) enough leaked descriptors will eventually raise `OSError: Too many open files`. The `with` block guarantees `close()` runs even if the body raises.

```python
# Leaks the handle if json.load() raises (e.g. malformed JSON)
f = open("config.json", encoding="utf-8")
data = json.load(f)
f.close()

# Handle is always closed, even on exception
with open("config.json", encoding="utf-8") as f:
    data = json.load(f)
```

Writing has its own footgun: forgetting `newline=""` when writing CSV on Windows produces doubled line endings, because the `csv` module already writes `\r\n` and text mode translates `\n` to `\r\n` again. And for binary data — images, pickles, arbitrary byte streams — use `"rb"`/`"wb"` mode, where `encoding` doesn't apply at all and passing it is an error. A quick mental checklist when reviewing file code: text or binary mode? Encoding specified for text mode? Is the file guaranteed to close on the error path?

```python
import csv

# On Windows, omitting newline="" produces blank lines between rows
with open("out.csv", "w", newline="", encoding="utf-8") as f:
    writer = csv.writer(f)
    writer.writerow(["id", "name"])
    writer.writerow([1, "Ada"])
```

## HTTP Basics: `requests` and `httpx`

`requests` is the long-standing synchronous HTTP library; `httpx` offers the same ergonomic API plus native `async`/`await` support (useful alongside the `asyncio` code from Chapter 9). For reading AI-generated code, treat their synchronous APIs as interchangeable — `requests.get(url)` and `httpx.get(url)` look and behave almost identically.

```python
import httpx

response = httpx.get(
    "https://api.example.com/v1/users",
    params={"active": "true"},
    headers={"Accept": "application/json"},
    auth=("api_user", "api_token"),   # HTTP Basic auth
    timeout=10.0,                      # seconds
)
response.raise_for_status()            # raises HTTPStatusError on 4xx/5xx
data = response.json()
```

Walk through what each piece is doing, because reviewers need to check all of them:

- `params` builds the query string safely (handles URL-encoding), which is why you should never see `url = base + "?active=" + value` in reviewed code.
- `headers` is where content negotiation and most token-based auth (`Authorization: Bearer <token>`) live.
- `auth` is a shortcut for HTTP Basic; bearer tokens usually go in `headers` instead.
- `raise_for_status()` converts a 404 or 500 into a Python exception instead of letting a caller silently treat an error page's HTML as JSON.

**The missing timeout is the single most common production bug in AI-generated HTTP code**, and it's worth understanding precisely why. Without `timeout=`, `requests` waits *forever* by default — there is no timeout at all. `httpx` is slightly better (a default connect/read timeout), but relying on the library default instead of setting one explicitly is still a smell, because defaults change between versions and libraries. If the remote server hangs — a stalled TCP connection, a load balancer that swallows the response, a server-side deadlock — your process blocks on that one call indefinitely. In a single-threaded web request handler, that one hung call can exhaust your entire worker pool: every worker gets stuck waiting on the same slow dependency, and your service goes down even though *your* code has no bug in it. A timeout turns "the whole service hangs" into "one request fails after 10 seconds," which is a problem you can retry or degrade gracefully from.

```python
import requests

def get_user(user_id: str) -> dict:
    try:
        resp = requests.get(
            f"https://api.example.com/v1/users/{user_id}",
            timeout=(3.05, 10),  # (connect timeout, read timeout)
        )
        resp.raise_for_status()
        return resp.json()
    except requests.exceptions.Timeout:
        raise  # or return a sentinel / fall back to cache
    except requests.exceptions.HTTPError as exc:
        # resp.status_code, resp.text are still available on exc.response
        raise RuntimeError(f"user lookup failed: {exc}") from exc
    except requests.exceptions.RequestException as exc:
        # covers connection errors, DNS failures, etc.
        raise RuntimeError(f"network error: {exc}") from exc
```

Note the exception hierarchy: `Timeout` and `HTTPError` are both subclasses of `RequestException`, so ordering matters — catch the specific ones first if you need to handle them differently, and let the general `RequestException` catch anything else network-related. A bare `except Exception:` around an HTTP call is a review smell for the same reason it always is (Chapter 7): it will also swallow a `KeyboardInterrupt`-adjacent bug in your own code.

POST requests follow the same shape, with the body usually going through `json=` rather than manually calling `json.dumps`:

```python
resp = httpx.post(
    "https://api.example.com/v1/orders",
    json={"item_id": "sku_123", "quantity": 2},
    headers={"Authorization": f"Bearer {token}"},
    timeout=10.0,
)
resp.raise_for_status()
```

Passing `json=` sets the `Content-Type: application/json` header automatically and serializes the dict — a handwritten `data=json.dumps(...)` with a manually set header is functionally equivalent but is extra surface area for a mismatch (e.g., forgetting the header, or double-encoding).

---
**🔍 AI Code Review Corner**

*Would you approve this API client in a PR?*

```python
import requests

def fetch_all_orders(customer_id):
    resp = requests.get(f"https://api.shop.com/customers/{customer_id}/orders")
    return resp.json()
```

<details>
<summary>What's wrong — click to reveal</summary>

Two separate problems. First, no `timeout=` — a hung upstream will block this call forever. Second, no error check before `.json()` — if the customer doesn't exist and the API returns a 404 with an HTML error page, `.json()` raises a confusing `JSONDecodeError` instead of a clear "customer not found," hiding the real failure from whoever debugs this later.

```python
import requests

def fetch_all_orders(customer_id: str) -> list[dict]:
    resp = requests.get(
        f"https://api.shop.com/customers/{customer_id}/orders",
        timeout=10.0,
    )
    resp.raise_for_status()
    return resp.json()
```

</details>
---

## Pagination and Retry/Backoff

Real APIs rarely return everything in one response; they paginate. Two common styles: page-number based (`?page=2`) and cursor-based (`?cursor=abc123`, where the server hands you an opaque token for "the next page"). Cursor-based pagination is more robust against data changing mid-fetch (inserts don't shift page boundaries), which is why most modern APIs (Stripe, GitHub, Slack) use it.

```python
def fetch_all_pages(base_url: str, headers: dict) -> list[dict]:
    results = []
    cursor = None
    while True:
        params = {"limit": 100}
        if cursor:
            params["cursor"] = cursor
        resp = httpx.get(base_url, params=params, headers=headers, timeout=10.0)
        resp.raise_for_status()
        payload = resp.json()
        results.extend(payload["data"])
        cursor = payload.get("next_cursor")
        if not cursor:
            break
    return results
```

The loop-termination condition is the thing to scrutinize when reviewing pagination code: it must terminate on an *absence* signal from the server (`next_cursor` is `None`/missing), not on an assumption like "stop after 10 pages" (silently drops data) or "stop when the page is non-empty" inverted incorrectly (infinite loop on an API quirk). Watch for AI-generated code that pattern-matches on `page += 1` with a hardcoded upper bound "just in case" — that's a sign the model didn't actually reason about the termination condition, it just added a safety valve to *look* correct.

Retry/backoff is the other piece: transient failures (a 503, a timeout, a dropped connection) shouldn't necessarily fail the whole operation, but retrying immediately in a tight loop just hammers a struggling server harder. **Exponential backoff** — wait 1s, then 2s, then 4s, then 8s between retries, often with random jitter added to avoid many clients retrying in lockstep — is the standard pattern. You rarely hand-roll this; libraries like `tenacity` or `urllib3`'s built-in `Retry` adapter implement it, but you should be able to recognize the shape and judge whether a hand-rolled version is correct.

```python
import time
import random

def get_with_retry(url: str, *, max_attempts: int = 5, **kwargs) -> httpx.Response:
    for attempt in range(max_attempts):
        try:
            resp = httpx.get(url, timeout=10.0, **kwargs)
            if resp.status_code < 500:
                resp.raise_for_status()  # 4xx: don't retry, it's a client error
                return resp
        except httpx.TransportError:
            pass  # connection-level failure: eligible for retry
        # exponential backoff with jitter, capped
        delay = min(2 ** attempt, 30) + random.uniform(0, 1)
        time.sleep(delay)
    raise RuntimeError(f"gave up after {max_attempts} attempts: {url}")
```

The key judgment call embedded here: retry on 5xx and connection errors (the server or network is likely having a transient issue), but *not* on 4xx (a 404 or 400 will still be a 404 or 400 on attempt two — retrying just wastes time and load). Code that retries on every non-2xx response indiscriminately is a smell.

## JSON APIs, `sqlite3`, and SQL Injection

`json.dumps`/`json.loads` round-trip Python dicts/lists to/from JSON text; `requests`/`httpx` do this for you via `.json()` and `json=`, but you'll see raw `json` module calls when reading from files or message queues.

```python
import json

with open("payload.json", encoding="utf-8") as f:
    config = json.load(f)  # str -> dict

serialized = json.dumps({"status": "ok", "count": 3}, indent=2)
```

`sqlite3` is in the standard library and is the workhorse for local/embedded storage — a single file on disk, no server process. The connection/cursor pattern:

```python
import sqlite3

conn = sqlite3.connect("app.db")
conn.row_factory = sqlite3.Row  # rows behave like dicts, not just tuples
cur = conn.cursor()

cur.execute("""
    CREATE TABLE IF NOT EXISTS users (
        id INTEGER PRIMARY KEY,
        username TEXT NOT NULL UNIQUE,
        email TEXT NOT NULL
    )
""")
conn.commit()
```

Now the part that matters most for code review: **parameterized queries**. Any time user-controlled data flows into a SQL statement, it must go through `?` placeholders (or named placeholders `:name`), never through string formatting.

```python
username = get_untrusted_input()  # e.g. from an HTTP request

# CATASTROPHIC: SQL injection. An attacker submits
# username = "x'; DROP TABLE users; --"
cur.execute(f"SELECT * FROM users WHERE username = '{username}'")

# SAFE: the driver escapes/binds the value; it can never be
# interpreted as SQL syntax, no matter what it contains
cur.execute("SELECT * FROM users WHERE username = ?", (username,))
row = cur.fetchone()
```

Understand *why* this works, not just that it's the rule: with an f-string or `%`-formatting, the value becomes part of the SQL text before the database ever sees it — the database has no way to tell "data" from "code." With a placeholder, the query structure and the data are sent to the database separately; the driver guarantees the value is treated purely as a value, so quote characters, semicolons, or SQL keywords inside it are inert. This is the single most common and most dangerous thing to check in AI-generated database code, because f-strings are the *natural*, idiomatic-looking way to build a query, and LLMs generate them constantly. Any `execute()` call built with an f-string, `.format()`, or `%` where a variable sits inside the SQL text is a finding — full stop, regardless of how "trusted" the source of that variable looks in context. Inserting multiple rows uses `executemany` with the same placeholder discipline, and always close the loop with `conn.commit()` (writes aren't durable until committed) and eventually `conn.close()` — or, better, wrap the connection itself in a `with` block, which commits on success and rolls back on exception.

```python
with sqlite3.connect("app.db") as conn:
    conn.execute("INSERT INTO users (username, email) VALUES (?, ?)",
                 ("ada", "ada@example.com"))
    # commits automatically on clean exit, rolls back on exception
```

---
**🔍 AI Code Review Corner**

*This search function looks reasonable at a glance. Would you merge it?*

```python
def find_orders_by_status(conn, status):
    query = "SELECT * FROM orders WHERE status = '%s'" % status
    return conn.execute(query).fetchall()
```

<details>
<summary>What's wrong — click to reveal</summary>

Classic SQL injection via `%`-formatting — functionally identical to the f-string case even though it doesn't "look like" string interpolation at first glance. A `status` value of `x' OR '1'='1` returns every row in the table; a more deliberate payload can delete data. The fix is always the same regardless of formatting style used to build the string: use a placeholder.

```python
def find_orders_by_status(conn, status: str):
    return conn.execute(
        "SELECT * FROM orders WHERE status = ?", (status,)
    ).fetchall()
```

</details>
---

**Trace It**

```python
import sqlite3

with sqlite3.connect(":memory:") as conn:
    conn.execute("CREATE TABLE t (n INTEGER)")
    conn.execute("INSERT INTO t VALUES (?)", (1,))
    try:
        conn.execute("INSERT INTO t VALUES (?)", (2,))
        raise ValueError("simulated failure mid-transaction")
    except ValueError:
        pass
    rows = conn.execute("SELECT * FROM t").fetchall()
    print(len(rows))
```

<details>
<summary>Reveal answer</summary>

`2`. The `with sqlite3.connect(...)` context manager only commits or rolls back *when the `with` block itself exits* — it does not wrap each `execute()` call, and it does not react to an exception that's caught *inside* the block before the block ends. Here the `ValueError` is caught by the local `try/except`, so it never propagates out of the `with` block; both inserted rows remain in the (uncommitted, but still visible within the same connection) transaction, and the final `SELECT` sees both. This is a common misreading of what the connection context manager actually guards — it protects the transaction boundary at the `with` statement, not every individual statement inside it.

</details>

## ORMs: The Idea, via SQLAlchemy

Writing raw SQL strings scattered through application code has two costs: it doesn't compose well with Python's type system, and hand-built query strings are exactly where injection bugs creep in. An **ORM** (Object-Relational Mapper) maps database rows to Python objects and lets you build queries with Python expressions instead of SQL text. SQLAlchemy is the dominant Python ORM; you don't need production fluency in it to review code, but you need the mental model.

```python
from sqlalchemy import create_engine, String, ForeignKey
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column, relationship, Session

class Base(DeclarativeBase):
    pass

class User(Base):
    __tablename__ = "users"
    id: Mapped[int] = mapped_column(primary_key=True)
    username: Mapped[str] = mapped_column(String(50), unique=True)
    orders: Mapped[list["Order"]] = relationship(back_populates="user")

class Order(Base):
    __tablename__ = "orders"
    id: Mapped[int] = mapped_column(primary_key=True)
    user_id: Mapped[int] = mapped_column(ForeignKey("users.id"))
    status: Mapped[str] = mapped_column(String(20))
    user: Mapped["User"] = relationship(back_populates="orders")

engine = create_engine("sqlite:///app.db")
Base.metadata.create_all(engine)

with Session(engine) as session:
    user = session.query(User).filter_by(username="ada").first()
    for order in user.orders:            # lazy-loaded on first access
        print(order.status)
```

Two things worth pointing out for review purposes. First, `filter_by(username="ada")` is parameterized under the hood — the ORM never string-formats your values into SQL, so the injection risk from the previous section largely disappears *as long as you stay within the query-building API* (an escape hatch like `session.execute(text(f"..."))` reintroduces the exact same risk, so raw-text ORM queries deserve the same scrutiny as raw `sqlite3` code). Second, `user.orders` above triggers a *separate* database query the moment it's accessed (lazy loading) — inside a loop over many users, `for user in users: print(user.orders)` silently issues one query per user, the classic **N+1 query problem**. It's invisible in the code (it just looks like attribute access) and only shows up as a performance cliff in production with real data volumes. Reviewing ORM code means asking: is this relationship access inside a loop, and if so, was it eagerly loaded (e.g., via `joinedload`) to fetch it in one query up front?

| | Raw SQL (`sqlite3`) | ORM (SQLAlchemy) |
|---|---|---|
| Injection risk | High if hand-formatted; safe with `?` placeholders | Low, as long as you stay in the query API |
| Readability for complex joins | SQL is explicit but verbose | Python expressions, but hides the generated SQL |
| Performance visibility | What you write is what runs | N+1 queries and other cost can be hidden |
| Portability across DB engines | Low — SQL dialects differ | Higher — same Python code, different `create_engine` URL |
| Learning curve to *read* | Just SQL | SQL + the mapping layer's conventions |

The takeaway for a reviewer: an ORM doesn't eliminate the need to understand SQL — it *hides* the SQL, which means you should be more suspicious of performance, not less, and you should still check that any raw-text escape hatches are parameterized.

## Flask vs. FastAPI: Reading Someone Else's Route

You don't need to have built a service in either framework to review a route handler — you need to recognize the shape. Both map an HTTP method + URL path to a Python function; the differences that matter for reading code are validation and async support.

```python
# Flask
from flask import Flask, request, jsonify

app = Flask(__name__)

@app.route("/users/<int:user_id>", methods=["GET"])
def get_user(user_id):
    user = db.get_user(user_id)
    if user is None:
        return jsonify({"error": "not found"}), 404
    return jsonify(user)

@app.route("/users", methods=["POST"])
def create_user():
    payload = request.get_json()          # no automatic validation
    username = payload.get("username")
    if not username:
        return jsonify({"error": "username required"}), 400
    new_user = db.create_user(username)
    return jsonify(new_user), 201
```

```python
# FastAPI
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

app = FastAPI()

class UserCreate(BaseModel):
    username: str
    email: str

@app.get("/users/{user_id}")
def get_user(user_id: int):
    user = db.get_user(user_id)
    if user is None:
        raise HTTPException(status_code=404, detail="not found")
    return user

@app.post("/users", status_code=201)
def create_user(payload: UserCreate):     # validated automatically
    return db.create_user(payload.username, payload.email)
```

What to notice reading each: in Flask, `request.get_json()` returns a plain dict with no guarantees about shape — every field has to be manually checked (`payload.get("username")`, then a truthiness check), and a missing or wrong-typed field is the handler's responsibility to catch. This is where AI-generated Flask handlers most often fall short: they assume the payload is well-formed and skip the manual validation, so a malformed request produces a raw `KeyError` or `TypeError` traceback (a 500) instead of a clean 400.

FastAPI's `UserCreate(BaseModel)` (built on Pydantic — the same validation library that underlies runtime type checking discussed in Chapter 8) does that validation *automatically* based on the function's type-hinted parameter: if the request body doesn't have a `username` string and an `email` string, FastAPI returns a 422 with a structured error before your function body ever runs. Path parameters (`user_id: int` in the URL) are similarly coerced and validated from the type hint — a non-numeric `user_id` in the URL never reaches the function. This is the main reason to prefer FastAPI-shaped signatures when reviewing: the type hints in the function signature *are* the validation contract, so you can read the signature and know exactly what's guaranteed true inside the function body without hunting for manual checks.

Both frameworks let a raised error become an HTTP response — `HTTPException` in FastAPI, an `(json, status_code)` tuple or `abort()` in Flask — and both support middleware for cross-cutting concerns (auth, logging, CORS) that wraps every route, which is worth knowing so you don't assume a route handler is validating something that's actually handled upstream by middleware you haven't seen. When reading either, ask: what HTTP method and path trigger this, what's guaranteed about the input by the time the body executes, what's the success response shape, and what's the error response shape for each failure mode.

---
**🔍 AI Code Review Corner**

*A quick FastAPI handler for fetching a resource. Approve as-is?*

```python
@app.get("/orders/{order_id}")
def get_order(order_id: int):
    order = db.query(f"SELECT * FROM orders WHERE id = {order_id}")
    return order
```

<details>
<summary>What's wrong — click to reveal</summary>

Two layered issues. The type-annotated `order_id: int` gives real validation at the FastAPI layer (a non-numeric path segment is rejected before this function runs), but the handler then throws that safety away by string-interpolating the value straight into SQL — reintroducing injection risk even though, in this specific case, FastAPI's coercion happens to make it hard to exploit for `int`-typed params. The habit itself is the finding: the same pattern with a `str`-typed parameter elsewhere would be directly exploitable. Use a parameterized query regardless of what validation happens upstream — defense in depth, not sequential trust.

```python
@app.get("/orders/{order_id}")
def get_order(order_id: int):
    order = db.query("SELECT * FROM orders WHERE id = ?", (order_id,))
    if order is None:
        raise HTTPException(status_code=404, detail="order not found")
    return order
```

</details>
---

## Chapter Review Checklist

- [ ] Does every `open()` call for text files specify `encoding="utf-8"` (or another explicit encoding) rather than relying on the platform default?
- [ ] Does file-handling code use `with open(...) as f:` rather than manual `open`/`close`, so the handle closes even on an exception?
- [ ] Does every outbound HTTP call (`requests`/`httpx`) set an explicit `timeout=`?
- [ ] Is the HTTP response checked (`raise_for_status()` or a manual status check) before `.json()` or other body parsing is attempted?
- [ ] Are HTTP exceptions caught by specific type (`Timeout`, `HTTPError`, `RequestException`) rather than a bare `except Exception:`?
- [ ] Does pagination logic terminate on an explicit "no more pages" signal from the API rather than a hardcoded page-count guess?
- [ ] Does retry logic use backoff (ideally with jitter) and skip retrying on 4xx client errors, retrying only on 5xx/transport failures?
- [ ] Does every SQL statement built with any user- or externally-derived value use `?`/named placeholders — with zero f-strings, `%`-formatting, or `.format()` building the SQL text?
- [ ] For `sqlite3` code, are writes wrapped in a transaction (`with conn:` or explicit `commit()`) so partial writes can't be left uncommitted?
- [ ] In ORM code, is a relationship accessed inside a loop over many parent objects — a potential N+1 query problem — and if so, is eager loading used?
- [ ] In a Flask handler, is the parsed JSON body manually validated (presence and type) before use, rather than assumed well-formed?
- [ ] In a FastAPI handler, do the type-hinted parameters (path params, and a Pydantic `BaseModel` body) actually match what the function body needs guaranteed — and does a raw-text escape hatch (if any) still use parameters, not string interpolation?

## Quick Recap

- Always open text files with an explicit `encoding=`, and always use `with open(...) as f:` so handles close on every exit path, including exceptions.
- A missing `timeout=` on an HTTP call is a production outage waiting to happen — an unbounded wait can exhaust an entire worker pool, not just fail one request.
- Check the HTTP response (`raise_for_status()`) before parsing the body, and catch specific exception types so timeouts, HTTP errors, and network errors can be handled differently.
- Robust pagination terminates on an explicit "no next page" signal; robust retries use exponential backoff (with jitter) and skip retrying non-retryable 4xx errors.
- Parameterized queries (`?` placeholders) are the entire defense against SQL injection — any SQL built via f-string, `%`, or `.format()` on external data is a bug, no exceptions.
- ORMs like SQLAlchemy hide SQL behind Python objects and are safe from injection within their query API, but they can hide performance problems like N+1 queries behind innocuous-looking attribute access.
- Flask hands you a raw parsed body you must validate by hand; FastAPI encodes the validation contract directly in the function signature via type hints and Pydantic models, so a 422 happens before your code runs.
- Whichever framework you're reading, identify the trigger (method + path), the input guarantees at the top of the function body, and the success/error response shapes before judging the handler's logic.
