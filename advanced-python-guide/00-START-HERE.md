# Advanced Python, End to End — A 34-Hour Reading Path

This is a complete, advanced-level Python curriculum built for one specific way of learning: you
are not going to type most of this code yourself. An AI is going to write a large share of the
Python you ship from now on. Your job is to be the person in the room who actually understands
what it wrote — the variables, the control flow, the logic, the tradeoffs — well enough to approve
it, fix it, or reject it with a specific reason. That is a real, distinct skill, and it is
learnable without grinding through typing exercises. This guide is built around reading, tracing,
and judging code, not producing it from a blank file.

Fifteen chapters, sequenced to build on each other, totaling **34 hours** of focused study.

## The schedule

| # | Chapter | Hours | Cumulative |
|---|---|---|---|
| 1 | [Python Foundations, Fast-Track](01-foundations-fast-track.md) | 2.0 | 2.0 |
| 2 | [Core Data Structures & Pythonic Idioms](02-data-structures-and-idioms.md) | 2.0 | 4.0 |
| 3 | [Functions Deep Dive](03-functions-deep-dive.md) | 2.0 | 6.0 |
| 4 | [Object-Oriented Python: Fundamentals](04-oop-fundamentals.md) | 2.5 | 8.5 |
| 5 | [Advanced OOP, Metaprogramming & Design Patterns](05-advanced-oop-metaprogramming-patterns.md) | 2.5 | 11.0 |
| 6 | [Iterators, Generators & Itertools](06-iterators-generators-itertools.md) | 2.0 | 13.0 |
| 7 | [Error Handling, Context Managers & Logging](07-error-handling-context-managers-logging.md) | 1.5 | 14.5 |
| 8 | [The Type System & Static Analysis](08-type-system-and-static-analysis.md) | 2.0 | 16.5 |
| 9 | [Concurrency & Parallelism](09-concurrency-and-parallelism.md) | 3.0 | 19.5 |
| 10 | [Standard Library Tour](10-standard-library-tour.md) | 2.5 | 22.0 |
| 11 | [Testing, Linting, Packaging & Project Hygiene](11-testing-linting-packaging.md) | 3.0 | 25.0 |
| 12 | [Performance & the Memory Model](12-performance-and-memory-model.md) | 2.0 | 27.0 |
| 13 | [Data, APIs & Databases](13-data-apis-and-databases.md) | 2.5 | 29.5 |
| 14 | [Reading & Reviewing AI-Generated Python Code](14-reviewing-ai-generated-code.md) | 2.5 | 32.0 |
| 15 | [Capstone Case Study: Reading a Real Codebase](15-capstone-case-study.md) | 2.0 | 34.0 |

Chapters 1–3 are a fast-track through core syntax (you likely won't linger here). Chapters 4–10
are the advanced language core — OOP, generators, types, concurrency, the standard library.
Chapters 11–13 are what surrounds the language in any real project — tests, tooling, performance,
data. Chapters 14–15 are the payoff: turning everything before it into the specific skill of
reviewing code you didn't write.

## How every chapter is built

Each chapter follows the same shape, on purpose — once you know the pattern, you spend your energy
on the content, not on figuring out the format:

- **Learning Objectives** — stated as things you can *recognize, explain, or judge*, not things
  you can type from memory.
- **The body** — prose plus complete, correct, runnable code examples. Read every code block
  slowly enough to trace through it in your head before moving on; that tracing is the actual
  study activity in this book, not a side note.
- **🔍 AI Code Review Corner** — several times per chapter, a short realistic snippet (the kind of
  thing a model actually generates) with one real bug or smell hiding in it. Stop and decide what
  you'd flag *before* opening the `<details>` reveal underneath it. This is the closest thing this
  book has to an exercise, and it's the one that matters most for your stated goal.
- **Trace It** — a snippet plus "what does this print?" Predict it, then reveal the answer.
- **Chapter Review Checklist** — a concrete, reusable checklist for that topic. These are worth
  bookmarking; they're built to be useful again months from now, on a real PR.
- **Quick Recap** — a tight summary to consolidate before moving on.

Skipping the reveal boxes without first committing to an answer is the one way to get less out of
this than you should — the value is in judging the snippet *before* you know if you're right.

## One honest note on "34 hours continuous"

If you genuinely mean one unbroken 34-hour sitting: the material will hold up (every chapter is
self-contained and dense, not padded), but your retention won't — working memory and pattern
recognition both degrade hard past the 3–4 hour mark without a break, and code review is exactly
the kind of pattern-matching skill that suffers most. A short break every 90–120 minutes (even five
minutes away from the screen) costs you almost nothing against a 34-hour budget and measurably
protects what you retain. If "34 hours" instead means *34 hours of total study time*, spread across
several sittings — that's the version learning science actually favors, and nothing about this
guide assumes otherwise. Either way, the hour figures per chapter are your unit for planning
sessions and breaks.

## Prerequisites

A terminal, a text editor or IDE to open these files and any Python installed for the (optional)
hands-on tracing, and comfort with computers in general. No prior Python required, though the pace
in Chapters 1–3 assumes you pick up unfamiliar syntax quickly. You will not be asked to write a
program from scratch anywhere in this book.

## Where this lives

This guide is `advanced-python-guide/` — a standalone addition to this repository, unrelated to
the Shorts Factory application itself beyond sharing the codebase for convenience.

Start with [Chapter 1](01-foundations-fast-track.md).
