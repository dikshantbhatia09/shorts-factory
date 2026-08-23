# Chapter 9: Concurrency & Parallelism

**Estimated study time:** 3 hours

## Learning Objectives

- You'll be able to explain what the GIL actually serializes and why threaded CPU-bound code doesn't speed up while threaded I/O-bound code does.
- You'll be able to spot race conditions in reviewed code — unprotected shared mutable state, missing locks, and check-then-act bugs — even when the code "usually works."
- You'll be able to judge whether a piece of code should use `threading`, `multiprocessing`, or `asyncio` given its workload, and flag a mismatched choice in review.
- You'll be able to recognize the single most common `asyncio` bug — a blocking call inside a coroutine — and explain why it silently stalls the whole event loop instead of crashing.
- You'll be able to read `concurrent.futures` code and predict what gets pickled, what can share memory, and where a `ProcessPoolExecutor` call will fail at submission time versus at collection time.
- You'll be able to distinguish a coroutine object from a `Task` and explain when `await` alone is insufficient to get concurrency.

## The GIL: what it protects, what it doesn't

CPython has a Global Interpreter Lock: only one thread executes Python bytecode at a time, full stop. This is the fact every other fact in this chapter follows from, so get it precise before anything else.

The GIL protects CPython's internal state — reference counts, the object allocator, dict and list internals — from concurrent corruption. It does **not** protect *your* data structures from race conditions, and it does **not** give you parallelism for CPU-bound work.

Two threads doing pure Python computation (loops, arithmetic, string building) cannot run simultaneously on multiple cores. The interpreter switches between threads periodically (by default, roughly every 5ms of bytecode execution, or at I/O boundaries), but at any instant only one is actually running. So `threading` gives you *concurrency* (interleaved progress) but not *parallelism* (simultaneous execution) for CPU-bound Python code.

What the GIL releases for: any blocking I/O operation — socket reads, file reads, `time.sleep`, most database drivers, subprocess waits — releases the GIL while waiting. This is why threading is genuinely useful in Python despite the GIL: a thread blocked on a network call isn't holding up the other threads at all, since the underlying C-level wait doesn't need the interpreter.

```python
import threading
import time

def cpu_bound(n):
    total = 0
    for i in range(n):
        total += i * i
    return total

def io_bound():
    time.sleep(1)  # releases the GIL while sleeping

# Two CPU-bound threads: roughly the same wall time as one, because
# only one thread runs Python bytecode at a time.
start = time.perf_counter()
t1 = threading.Thread(target=cpu_bound, args=(20_000_000,))
t2 = threading.Thread(target=cpu_bound, args=(20_000_000,))
t1.start(); t2.start()
t1.join(); t2.join()
print(f"CPU-bound, 2 threads: {time.perf_counter() - start:.2f}s")

# Two I/O-bound threads: roughly 1s total, not 2s, because sleep
# releases the GIL and both threads wait "at once".
start = time.perf_counter()
t1 = threading.Thread(target=io_bound)
t2 = threading.Thread(target=io_bound)
t1.start(); t2.start()
t1.join(); t2.join()
print(f"I/O-bound, 2 threads: {time.perf_counter() - start:.2f}s")
```

The first block takes about as long with two threads as with one (maybe slightly longer, due to switching overhead). The second takes about one second total, not two. That asymmetry is the whole story: **threading buys you overlap during waiting, not extra compute throughput.**

One caveat worth knowing for review purposes: PEP 703 introduced an experimental free-threaded (no-GIL) build of CPython, available as an opt-in build starting with 3.13. If you see code or comments referencing `python3.13t` or "free-threaded," the GIL assumptions above may not hold on that specific build — but assume the standard GIL build unless a codebase says otherwise, since it's still the default.

## Threading for I/O-bound work and race conditions

Threading's sweet spot is many blocked-on-I/O tasks: web requests, database queries, file operations, waiting on subprocesses. The threads spend most of their time not holding the GIL, so the OS scheduler can genuinely overlap their waiting.

The danger threading introduces is **shared mutable state**. Because the GIL switches threads at arbitrary bytecode boundaries (not necessarily on logical statement boundaries for anything beyond a single simple bytecode op), even innocuous-looking code like `counter += 1` is not atomic — it's a read, an add, and a write, and a thread switch can land between any two of those.

```python
import threading

counter = 0

def increment():
    global counter
    for _ in range(200_000):
        counter += 1  # NOT atomic: read-modify-write

threads = [threading.Thread(target=increment) for _ in range(4)]
for t in threads:
    t.start()
for t in threads:
    t.join()

print(counter)  # expected 800_000 — usually prints something less
```

Run this and you'll typically get a number under 800,000, and it varies between runs. That's a race condition: two threads both read the old value before either writes back the incremented one, so one increment is lost. The fix is a `Lock`:

```python
import threading

counter = 0
lock = threading.Lock()

def increment():
    global counter
    for _ in range(200_000):
        with lock:
            counter += 1

threads = [threading.Thread(target=increment) for _ in range(4)]
for t in threads:
    t.start()
for t in threads:
    t.join()

print(counter)  # reliably 800_000
```

`Lock` is non-reentrant: if a thread that already holds it tries to acquire it again, it deadlocks against itself. `RLock` (reentrant lock) permits the same thread to acquire it multiple times, decrementing on each matching release — useful when a locked method calls another locked method on the same object.

```python
import threading

class Account:
    def __init__(self, balance):
        self.balance = balance
        self.lock = threading.RLock()

    def deposit(self, amount):
        with self.lock:
            self.balance += amount

    def transfer_in_and_log(self, amount):
        with self.lock:      # first acquire
            self.deposit(amount)  # deposit acquires again — fine with RLock
            print(f"new balance: {self.balance}")
```

If `Account.lock` were a plain `Lock`, `transfer_in_and_log` would deadlock the moment `deposit` tried to reacquire it on the same thread.

A subtler race is the **check-then-act** pattern: code that checks a condition, then acts on it, without holding a lock across both steps. A cache implemented as "if key not in dict, compute and insert" is a classic instance — two threads can both see the key missing, both compute, and one write clobbers the other's work (usually harmless for pure functions, but a real bug if the computation has side effects or is expensive and you wanted it done once).

```python
class Cache:
    def __init__(self):
        self._data = {}
        self._lock = threading.Lock()

    def get_or_compute(self, key, compute_fn):
        # BUG: check and act are two separate lock acquisitions
        if key not in self._data:
            value = compute_fn(key)
            with self._lock:
                self._data[key] = value
        return self._data[key]
```

Between the `if key not in self._data` check and the eventual write, another thread can run the same check, also see it missing, and also call `compute_fn`. If `compute_fn` has side effects (an API call that charges money, a file write), this duplicates work you meant to do once. The fix is to hold the lock across the whole check-and-act:

```python
    def get_or_compute(self, key, compute_fn):
        with self._lock:
            if key not in self._data:
                self._data[key] = compute_fn(key)
            return self._data[key]
```

Note this serializes `compute_fn` itself under the lock, which is correct here (it guarantees single computation) but would be a performance bug if `compute_fn` were slow and didn't need serializing — that's the kind of tradeoff a reviewer should be explicitly checking, not assuming.

Thread-safe alternatives to hand-rolled locking exist in the standard library: `queue.Queue` is safe for producer/consumer handoff without you managing a lock at all, and `collections.deque` has thread-safe `append`/`popleft` (guaranteed by the GIL for individual operations, though not for compound ones).

---
**🔍 AI Code Review Corner**

*An AI assistant wrote this counter for a multi-threaded request handler. Would you approve it?*

```python
import threading

class RequestCounter:
    def __init__(self):
        self.count = 0

    def increment(self):
        self.count += 1

    def get(self):
        return self.count

counter = RequestCounter()

def handle_request():
    # ... process request ...
    counter.increment()

threads = [threading.Thread(target=handle_request) for _ in range(50)]
for t in threads:
    t.start()
for t in threads:
    t.join()
```

<details>
<summary>What's wrong — click to reveal</summary>

`self.count += 1` is a read-modify-write with no lock, so concurrent calls to `increment` can lose updates — exactly the race condition shown above. It "looks" thread-safe because it's wrapped in a class, but a class boundary provides zero synchronization by itself.

```python
import threading

class RequestCounter:
    def __init__(self):
        self.count = 0
        self._lock = threading.Lock()

    def increment(self):
        with self._lock:
            self.count += 1

    def get(self):
        with self._lock:
            return self.count
```

</details>
---

## Multiprocessing for CPU-bound work

When the bottleneck is actual computation — number crunching, image processing, parsing large data — threading cannot help, because the GIL means only one thread runs Python bytecode at a time regardless of core count. `multiprocessing` sidesteps the GIL by using separate OS processes, each with its own interpreter and its own GIL. Real parallelism, at the cost of separate memory spaces.

```python
import time
from multiprocessing import Pool

def cpu_bound(n):
    total = 0
    for i in range(n):
        total += i * i
    return total

if __name__ == "__main__":
    start = time.perf_counter()
    with Pool(processes=4) as pool:
        results = pool.map(cpu_bound, [20_000_000] * 4)
    print(f"multiprocessing: {time.perf_counter() - start:.2f}s")
```

On a 4+ core machine this finishes in roughly a quarter of the time four sequential calls would take — the parallelism threading couldn't give you.

The `if __name__ == "__main__":` guard is not decoration — it's required on platforms that start processes via `spawn` (the default on Windows and macOS since 3.8), because the child process re-imports the launching module from scratch. Without the guard, importing the module in the child would re-trigger the `Pool(...)` creation and process spawning recursively.

The cost of separate memory spaces is that arguments and return values must be **pickled** to cross the process boundary — sent to the worker, and the result sent back. This has real consequences a reviewer should check for:

- Arguments and return values must be picklable. Lambdas, local closures, open file handles, database connections, and most generator objects are not.
- Every argument and every result is serialized and deserialized, which costs time and memory — passing a huge NumPy array to each of 8 workers copies it 8 times unless you deliberately avoid that.
- Changes a worker makes to an object are invisible to the parent and to other workers — there's no shared state by default.

```python
from multiprocessing import Pool

class Multiplier:
    def __init__(self, factor):
        self.factor = factor

    def __call__(self, x):
        return x * self.factor

def make_bad_worker(factor):
    # local closure — NOT picklable
    def worker(x):
        return x * factor
    return worker

if __name__ == "__main__":
    with Pool(2) as pool:
        # Works: instances of a top-level class are picklable if their
        # state is picklable.
        print(pool.map(Multiplier(3), [1, 2, 3]))

        # Fails with PicklingError: can't pickle local object
        bad = make_bad_worker(3)
        print(pool.map(bad, [1, 2, 3]))
```

For genuinely shared state across processes, `multiprocessing` offers `Value` and `Array` (raw ctypes-backed shared memory) and `Manager()` (a server process hosting shared, proxied Python objects like dicts and lists — more flexible, considerably slower per-access).

```python
from multiprocessing import Process, Value, Lock

def increment_many(shared_count, lock, times):
    for _ in range(times):
        with lock:
            shared_count.value += 1

if __name__ == "__main__":
    shared_count = Value("i", 0)  # 'i' = C int, in shared memory
    lock = Lock()
    procs = [Process(target=increment_many, args=(shared_count, lock, 100_000))
             for _ in range(4)]
    for p in procs:
        p.start()
    for p in procs:
        p.join()
    print(shared_count.value)  # 400_000
```

Notice the lock is still required — shared memory across processes has exactly the same race-condition hazard as shared memory across threads. Treat `Value`/`Array` as a narrow, low-level escape hatch; for most real work, design processes to take independent chunks of input and return independent results (map/reduce style) rather than sharing mutable state at all. That design avoids the synchronization problem entirely instead of solving it.

## `concurrent.futures`: the practical high-level API

Raw `threading.Thread` and `multiprocessing.Process` management — manual `start`/`join`, manual result collection — is rarely what you want to read or write. `concurrent.futures` gives you a pool with a uniform interface, and it's what most production and AI-generated code should be using for both threads and processes.

```python
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor, as_completed
import time

def fetch(url):
    time.sleep(0.5)  # stands in for a network call
    return f"content of {url}"

urls = [f"https://example.com/{i}" for i in range(10)]

# submit + as_completed: process results as they finish, in completion order
with ThreadPoolExecutor(max_workers=5) as pool:
    futures = {pool.submit(fetch, url): url for url in urls}
    for future in as_completed(futures):
        url = futures[future]
        try:
            result = future.result()
        except Exception as exc:
            print(f"{url} raised {exc!r}")
        else:
            print(f"{url} -> {result}")

# map: simpler when you just want results in input order
with ThreadPoolExecutor(max_workers=5) as pool:
    for result in pool.map(fetch, urls):
        print(result)
```

`ThreadPoolExecutor` and `ProcessPoolExecutor` are drop-in replacements for each other at the API level — same `submit`, `map`, `as_completed` — which is exactly why picking the wrong one is such an easy mistake for an AI code generator to make silently: the code runs either way, it's just slow or ineffective with the wrong choice.

A detail reviewers should catch: with `.map()`, exceptions raised inside worker functions are deferred until you iterate the results — they don't surface at the `map()` call itself. With `.submit()` + `.result()`, the exception surfaces when you call `.result()` on that specific future, and it's the *original* exception type and traceback, re-raised in the calling thread/process.

```python
from concurrent.futures import ThreadPoolExecutor

def risky(n):
    if n == 3:
        raise ValueError(f"bad value: {n}")
    return n * 2

with ThreadPoolExecutor() as pool:
    results = pool.map(risky, range(5))
    # No exception yet — map() returns a lazy iterator
    for r in results:      # raises ValueError here, on the 4th item
        print(r)
```

Also note: `ProcessPoolExecutor` inherits every pickling constraint from `multiprocessing` discussed above — functions passed to `submit`/`map` must be importable top-level functions, and arguments/results must be picklable.

| | `ThreadPoolExecutor` | `ProcessPoolExecutor` |
|---|---|---|
| Best for | I/O-bound work (network, disk, subprocess) | CPU-bound work (computation) |
| Bypasses the GIL? | No | Yes (separate interpreters) |
| Memory | Shared (same process) | Isolated (separate processes) |
| Arg/return constraint | None | Must be picklable |
| Startup cost per worker | Cheap | Relatively expensive (new interpreter) |
| Shared mutable state | Direct, needs locks | Needs `Value`/`Array`/`Manager`, needs locks |

## asyncio: cooperative concurrency in depth

`threading` and `multiprocessing` both rely on the OS or the interpreter to preemptively switch between tasks. `asyncio` is different: it's **single-threaded, cooperative** concurrency — one thread runs an event loop, and code only yields control at explicit `await` points. Nothing preempts a coroutine mid-statement; it runs until it hits an `await` (or returns), then the loop picks the next ready task.

This cooperative model is why `asyncio` scales to thousands of concurrent connections cheaply (no per-task OS thread, no context-switch overhead) and why plain data races of the threading kind mostly disappear — code between `await` points is effectively atomic with respect to other coroutines. It also means `asyncio` gives you *no* parallelism for CPU-bound work, same as threading, and for the same underlying reason: one thread, one thing running at a time.

```python
import asyncio
import time

async def fetch(name, delay):
    print(f"{name}: starting")
    await asyncio.sleep(delay)  # yields control to the event loop
    print(f"{name}: done")
    return f"{name} result"

async def main():
    start = time.perf_counter()
    # Sequential await: each call blocks the next from starting
    r1 = await fetch("A", 1)
    r2 = await fetch("B", 1)
    print(f"sequential: {time.perf_counter() - start:.2f}s")  # ~2.0s

    start = time.perf_counter()
    # Concurrent: gather schedules both, awaits both together
    r1, r2 = await asyncio.gather(fetch("A", 1), fetch("B", 1))
    print(f"gathered: {time.perf_counter() - start:.2f}s")   # ~1.0s

asyncio.run(main())
```

`asyncio.run(main())` creates an event loop, runs `main()` to completion, and tears the loop down — the standard entry point for a script. Calling `fetch("A", 1)` produces a **coroutine object**, not a running task; nothing happens until something awaits it or schedules it. `await fetch(...)` directly runs it in place, sequentially. `asyncio.gather(...)` wraps its arguments as tasks and runs them concurrently, which is why the second block takes ~1 second instead of ~2 — both sleeps overlap.

The distinction between a coroutine and a `Task` matters for review: `asyncio.gather(coro1(), coro2())` schedules both concurrently even though you never explicitly created a `Task`, because `gather` does that internally. But if you want a coroutine to start running in the background *before* you await it, you need `asyncio.create_task` explicitly:

```python
import asyncio

async def worker(name, delay):
    await asyncio.sleep(delay)
    return name

async def main():
    # This does NOT start worker("A") until awaited — sequential.
    result_a = await worker("A", 1)
    result_b = await worker("B", 1)

    # This starts both immediately, running concurrently in the background.
    task_a = asyncio.create_task(worker("A", 1))
    task_b = asyncio.create_task(worker("B", 1))
    # ... do other things here while they run ...
    result_a = await task_a
    result_b = await task_b

asyncio.run(main())
```

A coroutine object by itself is inert — it's a suspended function waiting to be driven. `await`ing it directly drives it in the current flow of control, one step at a time, with nothing else running concurrently with it. Wrapping it in `create_task` (or handing it to `gather`) schedules it on the event loop *now*, so it starts making progress the next time the loop gets a chance to run it — even before you `await` the task object to retrieve its result.

### The single most common asyncio bug

`asyncio` cooperative scheduling only works if every coroutine actually yields control at its `await` points. If a coroutine calls a **blocking** function — regular `time.sleep`, a synchronous `requests.get`, blocking file I/O, a CPU-heavy loop — that call does not yield to the event loop. It runs to completion on the single event-loop thread, and every other task, no matter how "concurrent" it looks in the code, is frozen until it returns.

```python
import asyncio
import time

async def bad_fetch(name):
    print(f"{name}: starting")
    time.sleep(1)  # BUG: blocking call, does not yield to the event loop
    print(f"{name}: done")
    return name

async def main():
    start = time.perf_counter()
    await asyncio.gather(bad_fetch("A"), bad_fetch("B"), bad_fetch("C"))
    print(f"total: {time.perf_counter() - start:.2f}s")  # ~3.0s, not ~1.0s

asyncio.run(main())
```

This is the bug you will see most often in AI-generated `asyncio` code: the function is declared `async def`, it's wrapped in `gather`, it *looks* concurrent — but because it uses `time.sleep` instead of `await asyncio.sleep`, or a synchronous HTTP client instead of an async one, there's no actual yield point. It doesn't crash. It doesn't raise a warning by default. It just silently runs everything sequentially while looking like it's running concurrently, and the only way to catch it is to check that every I/O call inside an `async def` is itself awaited and backed by a genuinely async implementation (`aiohttp`/`httpx`'s async client instead of `requests`, `aiofiles` instead of built-in `open`, `asyncio.sleep` instead of `time.sleep`).

The general fix, when you genuinely must call a blocking or CPU-bound function from async code, is to run it off the event loop thread:

```python
import asyncio
import time

def blocking_io():
    time.sleep(1)
    return "done"

async def main():
    loop = asyncio.get_running_loop()
    # Runs blocking_io in a thread pool, awaiting it without blocking the loop
    result = await loop.run_in_executor(None, blocking_io)
    print(result)

    # For CPU-bound work, pass a ProcessPoolExecutor instead of None
    # to actually bypass the GIL.

asyncio.run(main())
```

`run_in_executor(None, ...)` uses `asyncio`'s default `ThreadPoolExecutor`, which is correct for blocking I/O (releases the GIL while waiting, same as regular threading) but useless for CPU-bound work (still serialized by the GIL) — pass an explicit `ProcessPoolExecutor` instance instead when the work is genuinely CPU-bound.

---
**🔍 AI Code Review Corner**

*A generated "concurrent" scraper. Does it actually run concurrently?*

```python
import asyncio
import requests

async def fetch_page(url):
    response = requests.get(url)  # synchronous library call
    return response.text

async def scrape_all(urls):
    results = await asyncio.gather(*(fetch_page(url) for url in urls))
    return results
```

<details>
<summary>What's wrong — click to reveal</summary>

`requests.get` is a blocking synchronous call with no `await` point inside it, so despite `async def` and `asyncio.gather`, every request runs one after another on the event-loop thread — no concurrency at all, just added `asyncio` overhead. Either switch to an async HTTP client, or push the blocking call into a thread via `run_in_executor`.

```python
import asyncio
import httpx

async def fetch_page(url, client):
    response = await client.get(url)  # genuinely yields to the event loop
    return response.text

async def scrape_all(urls):
    async with httpx.AsyncClient() as client:
        return await asyncio.gather(*(fetch_page(url, client) for url in urls))
```

</details>
---

**Trace It**

```python
import asyncio

async def worker(n):
    print(f"worker {n} start")
    await asyncio.sleep(0)
    print(f"worker {n} end")

async def main():
    tasks = [asyncio.create_task(worker(i)) for i in range(3)]
    print("all tasks created")
    await asyncio.gather(*tasks)

asyncio.run(main())
```

Predict the exact order of the printed lines before revealing.

<details>
<summary>Reveal answer</summary>

```text
worker 0 start
worker 1 start
worker 2 start
all tasks created
worker 0 end
worker 1 end
worker 2 end
```

`asyncio.create_task` schedules each coroutine but does not run it immediately — the current coroutine (`main`) keeps running until it hits its own `await`. So `print("all tasks created")` executes... but wait: each `create_task` call, on the next scheduling opportunity, will run its worker up to its first `await`. Since `main` doesn't hit an `await` until `gather`, none of the workers actually start until `main` reaches `await asyncio.gather(*tasks)`. At that point, the loop runs the three tasks; each prints "start", hits `await asyncio.sleep(0)` and yields; the loop then resumes each in turn (FIFO) to print "end". So the real order is: all three "start" lines, then all three "end" lines, and "all tasks created" prints *before* any of them, right after the three `create_task` calls return — giving the order: `all tasks created`, `worker 0 start`, `worker 1 start`, `worker 2 start`, `worker 0 end`, `worker 1 end`, `worker 2 end`.

</details>

## Choosing threading vs multiprocessing vs asyncio

The three models solve different problems, and picking the wrong one is a common design smell in both hand-written and AI-generated code — usually because `asyncio` is reached for by default when the task is really CPU-bound, or `multiprocessing` is used for I/O-bound work that would be far cheaper as threads or coroutines.

| Workload | Best fit | Why |
|---|---|---|
| Many concurrent network/API calls, thousands of connections | `asyncio` | Cheapest per-task overhead, scales to very high concurrency, no thread/process startup cost |
| A handful of blocking I/O calls, using libraries with no async support | `threading` (via `ThreadPoolExecutor`) | GIL releases during I/O; no need to rewrite libraries as async |
| CPU-heavy computation (parsing, math, image/video processing) | `multiprocessing` (via `ProcessPoolExecutor`) | Only way to get true parallel execution across cores in CPython |
| Mixed: async I/O with occasional CPU-heavy steps | `asyncio` + `run_in_executor` with a `ProcessPoolExecutor` | Keeps the event loop responsive while offloading heavy compute |
| Simple script orchestrating a few independent, blocking subprocess calls | `threading` or `concurrent.futures.ThreadPoolExecutor` | Lower complexity than asyncio for small, ad hoc concurrency |

A few concrete tells to look for when reviewing a concurrency choice:

- **`asyncio` chosen for CPU-bound work.** If a codebase wraps number crunching in `async def` functions with no actual I/O, `asyncio` buys nothing — it's still one thread, one GIL. This should be `multiprocessing`.
- **`multiprocessing` chosen for I/O-bound work.** Spinning up separate processes to make network requests is enormously wasteful — the startup cost and IPC serialization dwarf the actual work. This should be `threading` or `asyncio`.
- **Threads used for CPU-bound work expecting a speedup.** If code spins up a `ThreadPoolExecutor` to "parallelize" a pure-Python computation and the reviewer sees no I/O anywhere inside, the code will not get faster — it may get slower from switching overhead. Flag it.
- **Shared state without synchronization**, in any of the three models except pure `asyncio` between `await` points — check every place multiple threads/processes touch the same mutable object.
- **Fire-and-forget tasks.** `asyncio.create_task(coro())` with the returned task never stored or awaited can be silently garbage-collected mid-execution, and any exception it raises is swallowed until Python's destructor warning fires (if it fires at all). Always keep a reference and eventually await or cancel it.

```python
import asyncio

async def background_job():
    await asyncio.sleep(1)
    raise RuntimeError("something failed")

async def main():
    # BUG: task reference is discarded; if it's GC'd before completion,
    # or if it raises, the exception is easy to lose entirely.
    asyncio.create_task(background_job())
    await asyncio.sleep(2)
    print("main done")

asyncio.run(main())
```

Keeping a reference to the task and awaiting or explicitly handling its result (or storing it in a set of "background tasks" the application tracks and drains at shutdown) is the fix — this pattern is common enough in production `asyncio` code that it's worth remembering as a standalone review item.

## Chapter Review Checklist

- [ ] Does CPU-bound code use `multiprocessing`/`ProcessPoolExecutor` rather than `threading` or `asyncio`, which cannot parallelize pure Python execution due to the GIL?
- [ ] Does I/O-bound code avoid `multiprocessing`, whose process-startup and pickling overhead outweighs the benefit for waiting-dominated work?
- [ ] Is every piece of shared mutable state accessed by multiple threads or processes protected by a `Lock` (or equivalent), including compound check-then-act sequences, not just individual reads/writes?
- [ ] Are locks non-reentrant (`Lock`) used only where the same thread never needs to re-acquire them, with `RLock` used when a locked method may call another locked method on the same object?
- [ ] Do every `async def` function's I/O calls use an async-native library or `await`, rather than a blocking call like `time.sleep`, `requests.get`, or synchronous file I/O that would silently stall the whole event loop?
- [ ] Are `asyncio.create_task` results stored and eventually awaited (or explicitly cancelled), rather than fired and discarded, so exceptions and lifecycle aren't silently lost?
- [ ] Does concurrent code that genuinely needs to run several coroutines in parallel use `asyncio.gather` or `create_task`, rather than sequential `await` calls that accidentally serialize everything?
- [ ] Are arguments and return values passed to a `ProcessPoolExecutor`/`multiprocessing.Pool` actually picklable — no lambdas, local closures, open file handles, or live connections?
- [ ] When `.map()` is used with `ThreadPoolExecutor`/`ProcessPoolExecutor`, is the caller aware that exceptions surface lazily during iteration, not at the `map()` call itself?
- [ ] Is there an `if __name__ == "__main__":` guard around code that creates a `multiprocessing.Pool` or `Process` on platforms using `spawn`?
- [ ] When a blocking or CPU-bound call is unavoidable inside async code, is it offloaded via `run_in_executor` with the correct executor type (thread pool for I/O, process pool for CPU)?

## Quick Recap

- The GIL lets only one thread run Python bytecode at a time; it's released during blocking I/O, which is why threading helps I/O-bound work but never speeds up CPU-bound work.
- `threading` gives concurrency, not parallelism; any shared mutable state across threads needs explicit locking, including compound check-then-act sequences.
- `multiprocessing` gives real parallelism by using separate processes with separate memory, at the cost of pickling every argument/result and needing explicit shared-memory primitives (`Value`, `Array`, `Manager`) for shared state.
- `concurrent.futures` (`ThreadPoolExecutor`, `ProcessPoolExecutor`) is the practical high-level API for both models — same interface, different execution semantics, and swapping one for the other is a common silent mistake.
- `asyncio` is single-threaded and cooperative: code only yields at `await` points, so it scales to huge I/O concurrency cheaply but gives zero parallelism for CPU work.
- The most common `asyncio` bug is a blocking call inside an `async def` function — it doesn't crash, it just silently serializes everything that looked concurrent.
- A coroutine object does nothing until awaited or scheduled; `asyncio.create_task` starts it running in the background immediately, while a direct `await` runs it in place, sequentially.
- Choosing the right concurrency model is a workload classification problem: I/O-bound and many tasks favors `asyncio`; I/O-bound with blocking libraries favors `threading`; CPU-bound favors `multiprocessing`.
