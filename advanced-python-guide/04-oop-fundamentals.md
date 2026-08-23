# Chapter 4: Object-Oriented Python: Fundamentals

**Estimated study time:** 2.5 hours

## Learning Objectives

- You'll be able to trace attribute lookup on an instance and explain when Python reads from the instance `__dict__` versus the class.
- You'll be able to judge whether a class's `__eq__`, `__hash__`, and `__repr__` implementations are internally consistent and safe to put in a `set` or use as a `dict` key.
- You'll be able to spot when a mutable default argument or a shared class-level attribute has silently become a bug shared across instances.
- You'll be able to explain why a piece of code uses `@property` instead of a plain attribute, and recognize when a property hides expensive or side-effecting work it shouldn't.
- You'll be able to read an MRO-driven `super()` chain and predict which implementation actually runs.
- You'll be able to evaluate whether a generated `@dataclass` is a reasonable choice versus a hand-written class, and catch the classic dataclass mistakes (mutable defaults, missed `frozen`, misuse of `__post_init__`).

## Classes, Instances, and `self`

A class is a factory for objects that share a shape and a set of behaviors. `__init__` is not a constructor in the C++/Java sense — Python has already created the (mostly empty) object by the time `__init__` runs; `__init__` just initializes it. The real constructor is `__new__`, which you'll rarely override outside of metaclass work (Chapter 5) or immutable types.

```python
class Account:
    interest_rate = 0.01  # class attribute — shared by all instances

    def __init__(self, owner: str, balance: float = 0.0):
        self.owner = owner        # instance attribute
        self.balance = balance    # instance attribute

    def deposit(self, amount: float) -> None:
        self.balance += amount
```

`self` is not a keyword — it's just the conventional name for the first parameter of an instance method, which Python fills in automatically with the instance the method was called on. `account.deposit(50)` is sugar for `Account.deposit(account, 50)`. When you see a method defined without a first parameter, or `self` renamed to something else, that's a smell worth flagging in review — it works, but it fights every reader's expectations.

**Class attributes vs. instance attributes** is the single most common source of subtle AI-generated bugs in this chapter's territory. A class attribute is shared storage; an instance attribute shadows it per-object once assigned. Reading `self.interest_rate` walks up to the class if the instance has no such key in its own `__dict__`; *writing* `self.interest_rate = x` always creates a new instance attribute, never mutates the class one. That asymmetry is fine for immutable values but a trap for mutable ones:

```python
class Cart:
    items = []  # BUG: one list, shared by every Cart instance

    def add(self, item):
        self.items.append(item)  # mutates the shared class list
```

Every `Cart()` you construct points at the *same* list until someone does `self.items = self.items + [x]` or reassigns it outright. This is the class-level cousin of the "mutable default argument" bug from Chapter 3 — same root cause (a mutable object created once, at definition time, and reused), different location. The fix is to build the mutable container in `__init__`:

```python
class Cart:
    def __init__(self):
        self.items = []  # fresh list per instance

    def add(self, item):
        self.items.append(item)
```

---
**🔍 AI Code Review Corner**

*Would you approve this in a PR?*

```python
class Config:
    overrides = {}

    def set(self, key, value):
        self.overrides[key] = value

configs = [Config() for _ in range(3)]
configs[0].set("debug", True)
print(configs[1].overrides)  # what does this print?
```

<details>
<summary>What's wrong — click to reveal</summary>

`overrides = {}` is a class attribute, not per-instance state. All three `Config` instances share one dict, so `configs[1].overrides` prints `{'debug': True}` even though nobody touched `configs[1]` directly. This is easy to miss because `self.overrides[key] = value` *looks* instance-scoped — it mutates in place rather than rebinding `self.overrides`, so it never triggers the instance-attribute-creation path.

```python
class Config:
    def __init__(self):
        self.overrides = {}  # per-instance dict

    def set(self, key, value):
        self.overrides[key] = value
```

</details>
---

## Core Dunder Methods

Dunder ("double underscore") methods are how a class opts into Python's built-in protocols — `len()`, `==`, `str()`, iteration, arithmetic, function-call syntax. Reviewing a class means checking that its dunders behave the way callers will assume they do, because nothing in the type system stops you from writing a `__len__` that lies.

### `__repr__` vs. `__str__`

`__repr__` is for developers — it should be unambiguous, ideally something you could paste back into a REPL to reconstruct the object. `__str__` is for end users — friendlier, allowed to lose detail. If you define only one, define `__repr__`: `str()` falls back to `__repr__` when `__str__` is absent, but not the other way around, and `__repr__` is also what you see in a debugger, a traceback, or a list's printed contents.

```python
class Point:
    def __init__(self, x, y):
        self.x, self.y = x, y

    def __repr__(self):
        return f"Point(x={self.x!r}, y={self.y!r})"

    def __str__(self):
        return f"({self.x}, {self.y})"

p = Point(1, 2)
print(p)             # ( 1, 2 )  -> uses __str__
print([p])            # [Point(x=1, y=2)] -> uses __repr__ even though str() exists
```

A common AI-generated smell: a `__repr__` that returns a vague string like `f"<Point object>"`. It's technically valid but useless for debugging — you lose the exact state that produced a bug report.

### `__eq__` and `__hash__`

By default, objects compare equal only to themselves (identity comparison, inherited from `object`). Overriding `__eq__` to compare by value is common and correct — but it has a consequence reviewers must check: **defining `__eq__` sets `__hash__` to `None`** unless you also define `__hash__` explicitly. An unhashable object can't go in a `set` or be a `dict` key, which breaks silently at the call site far from the class definition.

```python
class Money:
    def __init__(self, cents: int):
        self.cents = cents

    def __eq__(self, other):
        if not isinstance(other, Money):
            return NotImplemented
        return self.cents == other.cents

    def __hash__(self):
        return hash(self.cents)
```

Two rules to check in review:

1. **`__eq__` must return `NotImplemented`**, not `False`, for a type it doesn't understand — that lets Python fall back to the other operand's `__eq__` (or `__req__`) instead of prematurely declaring inequality.
2. **If two objects are equal, their hashes must be equal.** The reverse isn't required (hash collisions are fine), but violating rule 2 corrupts sets and dicts — you can end up with duplicate "equal" keys living side by side because they hashed differently.

A mutable object that defines `__eq__` and `__hash__` based on mutable fields is a subtler trap: if you hash it, put it in a set, then mutate the field the hash depends on, you now can't find it in that set anymore — its hash bucket no longer matches its current value. That's why `frozen=True` dataclasses (below) pair so naturally with hashability.

### `__len__`, `__iter__`, and Operator Overloading

`__len__` backs `len(obj)` and also implicit truthiness — an object with `__len__` returning `0` is falsy in an `if obj:` check even without a `__bool__`. `__iter__` (usually returning `self` or a generator, see Chapter 6) backs `for x in obj`. Arithmetic dunders like `__add__`, `__radd__`, `__iadd__` let a class opt into `+`.

```python
class Vector:
    def __init__(self, x, y):
        self.x, self.y = x, y

    def __add__(self, other):
        if not isinstance(other, Vector):
            return NotImplemented
        return Vector(self.x + other.x, self.y + other.y)

    def __repr__(self):
        return f"Vector({self.x}, {self.y})"

v = Vector(1, 2) + Vector(3, 4)  # Vector(4, 6)
```

`__call__` makes an *instance* callable like a function — useful for stateful callables (memoizers, configurable strategies) without the ceremony of a full `Callable` protocol class:

```python
class Multiplier:
    def __init__(self, factor):
        self.factor = factor

    def __call__(self, x):
        return x * self.factor

double = Multiplier(2)
double(21)  # 42 — double is an object, but reads like a function call
```

When reviewing operator overloads, check for the `NotImplemented` (not `NotImplementedError` — a common typo/confusion) return on type mismatch, and check that in-place operators (`__iadd__` etc.) either mutate and return `self`, or are absent entirely so Python falls back to `__add__` + reassignment.

**Trace It**

```python
class Box:
    def __init__(self, items):
        self.items = items

    def __len__(self):
        return len(self.items)

b = Box([])
print("empty" if not b else "has items")
```

<details>
<summary>Reveal answer</summary>

Prints `empty`. `Box` defines no `__bool__`, so Python falls back to `__len__` for truthiness — `len(b) == 0` makes `not b` true, even though `b` itself is a perfectly real, non-`None` object. This is exactly why an empty container and `None`/`False` can get conflated in loosely-typed review: `if not container:` reads identically whether `container` is `None`, empty, or `False`.

</details>

## Properties: Controlled Attribute Access

`@property` lets you expose a method with attribute syntax — `obj.value` instead of `obj.value()` — which matters because it lets you *start* with plain attributes and migrate to computed or validated ones later without breaking every caller's syntax.

```python
class Temperature:
    def __init__(self, celsius: float):
        self._celsius = celsius

    @property
    def celsius(self) -> float:
        return self._celsius

    @celsius.setter
    def celsius(self, value: float) -> None:
        if value < -273.15:
            raise ValueError("Below absolute zero")
        self._celsius = value

    @property
    def fahrenheit(self) -> float:
        return self._celsius * 9 / 5 + 32
```

`t.celsius = -300` now raises immediately instead of storing a physically impossible value that surfaces as a bug three functions later. `t.fahrenheit` is read-only (no setter defined) and computed on the fly — no separate field to keep in sync, no risk of Fahrenheit and Celsius disagreeing.

The judgment call for reviewers: a `@property` getter should be cheap and side-effect-free, because call sites treat `obj.value` as attribute access, not a network call or a heavy computation — nothing in the syntax warns the caller. A property that hits a database or does non-trivial I/O is a design smell; make it an explicit method (`get_value()`) so the cost is visible at the call site.

---
**🔍 AI Code Review Corner**

*Would you approve this in a PR?*

```python
class User:
    def __init__(self, username):
        self.username = username

    @property
    def profile(self):
        return fetch_from_database(self.username)  # network call
```

<details>
<summary>What's wrong — click to reveal</summary>

`profile` looks like free attribute access but hits the database on every single read — `user.profile.name` and `user.profile.email` on the next line trigger two separate round trips, and nothing in the calling code hints at that cost. Either cache the result, or make the cost explicit with a method name.

```python
class User:
    def __init__(self, username):
        self.username = username
        self._profile = None

    def get_profile(self, *, refresh: bool = False):
        if self._profile is None or refresh:
            self._profile = fetch_from_database(self.username)
        return self._profile
```

</details>
---

## Encapsulation Conventions

Python has no `private` keyword — encapsulation is convention, enforced by agreement, not the interpreter. Two levels:

- **`_x`** (single leading underscore): "internal, not part of the public API, but nothing stops you." Purely a signal to readers and tools — `from module import *` skips single-underscore names by default, but direct access still works fine.
- **`__x`** (double leading underscore, no trailing underscores): triggers **name mangling** — inside class `Foo`, `self.__x` is rewritten to `self._Foo__x` at compile time. This isn't privacy either; it's collision avoidance for subclasses, so a subclass's own `__x` doesn't accidentally clobber a base class's `__x`.

```python
class Base:
    def __init__(self):
        self.__secret = "base"

    def reveal(self):
        return self.__secret  # rewritten to self._Base__secret

class Derived(Base):
    def __init__(self):
        super().__init__()
        self.__secret = "derived"  # rewritten to self._Derived__secret — no collision

d = Derived()
d.reveal()          # "base" — Base's method reads Base's mangled name
d._Base__secret      # "base" — still reachable, mangling isn't security
```

When reviewing, treat `__x` as a specific tool for "this must not collide across the inheritance chain," not a generic "make it private" habit — reaching for it on every internal attribute produces mangled names that are annoying to debug for no real safety benefit. Single underscore is the right default for "internal."

## Inheritance, `super()`, and a First Look at MRO

Inheritance models an "is-a" relationship and lets a subclass reuse and override base-class behavior.

```python
class Shape:
    def __init__(self, name):
        self.name = name

    def describe(self):
        return f"{self.name}: area={self.area():.2f}"

    def area(self):
        raise NotImplementedError

class Circle(Shape):
    def __init__(self, radius):
        super().__init__("Circle")
        self.radius = radius

    def area(self):
        return 3.14159 * self.radius ** 2
```

`super().__init__("Circle")` calls the parent's `__init__` without hardcoding `Shape.__init__(self, "Circle")` — the difference matters once multiple inheritance is involved, because `super()` doesn't mean "my parent class," it means "the next class in the **MRO** (Method Resolution Order) after the current class." Python computes the MRO with the C3 linearization algorithm, which you don't need to hand-compute, but you do need to be able to read:

```python
class A:
    def greet(self):
        return "A"

class B(A):
    def greet(self):
        return "B->" + super().greet()

class C(A):
    def greet(self):
        return "C->" + super().greet()

class D(B, C):
    def greet(self):
        return "D->" + super().greet()

print(D().greet())
print(D.__mro__)
```

**Trace It**

<details>
<summary>Reveal answer</summary>

Prints `D->B->C->A`, and `D.__mro__` is `(D, B, C, A, object)`. The intuitive-but-wrong answer is `D->B->A` (following "B's parent is A" naively) — but `super()` in `B` doesn't jump straight to `A`; it goes to *whatever's next in D's MRO after B*, which is `C`, because `D(B, C)` linearizes as D, B, C, A. This "cooperative" chaining is exactly why `super()` exists instead of calling `A.greet(self)` directly — each class defers to the next one in a single consistent order, so every class in a diamond gets visited exactly once.

</details>

For single inheritance, `super()` is simpler and mostly behaves as "call the parent's version," but the habit of using `super()` instead of naming the base class explicitly pays off the moment someone inserts another class into the hierarchy. Chapter 5 covers deeper metaclass and MRO edge cases; the takeaway here is: when reviewing a `super()` call in a multi-inheritance class, don't assume it goes where the class statement's parentheses visually suggest — check `__mro__`.

## Method Overriding and Overloading

Python doesn't have compile-time method overloading (multiple same-named methods differing by parameter types) — a later `def` with the same name simply replaces the earlier one in the class namespace. What looks like overloading in Python is usually done with default arguments, `*args`/`**kwargs`, `isinstance` branching, or `functools.singledispatch` (Chapter 6/10 territory). When you see an AI-generated class with two methods of the same name in the same class body, that's not overloading — it's a bug where the second silently shadows the first.

Overriding — a subclass redefining a method a base class already provides — is normal and expected. Watch for **overrides that change the signature's contract**: if `Shape.area()` returns a `float` and `Triangle.area()` returns `None` after printing the result, every piece of code written against `Shape` (like `describe()` above, which calls `f"{self.area():.2f}"`) breaks for that one subclass. This is a violation of the Liskov Substitution Principle — a subclass instance should be usable anywhere the base class is expected, without surprises.

## Dataclasses

`@dataclass` (from `dataclasses`, standard library since 3.7) generates `__init__`, `__repr__`, and `__eq__` for you from a list of annotated fields — it eliminates the most repetitive, error-prone class boilerplate, which is also why it's what AI code generators reach for constantly. Reviewing dataclasses well means knowing exactly what gets generated and what doesn't.

```python
from dataclasses import dataclass, field

@dataclass
class Point:
    x: float
    y: float
    label: str = "origin"

p1 = Point(1.0, 2.0)
p2 = Point(1.0, 2.0)
print(p1)          # Point(x=1.0, y=2.0, label='origin')
print(p1 == p2)     # True — generated __eq__ compares fields
```

**Mutable defaults need `default_factory`.** `x: list = []` in a dataclass raises `ValueError` at class-definition time — the library specifically forbids the plain-mutable-default trap discussed earlier, rather than letting it slip through silently the way it does in a regular `def __init__(self, items=[])`. That's a real safety win over hand-written `__init__`:

```python
@dataclass
class Cart:
    items: list = field(default_factory=list)  # correct: fresh list per instance
```

**`frozen=True`** makes instances immutable after `__init__` (attribute assignment raises `FrozenInstanceError`) and, as a side effect, generates a `__hash__` based on the fields — making frozen dataclasses natural, safe dict keys and set members, echoing the `__eq__`/`__hash__` consistency rule from earlier in this chapter.

```python
@dataclass(frozen=True)
class Coordinate:
    lat: float
    lon: float

locations = {Coordinate(40.7, -74.0), Coordinate(40.7, -74.0)}
len(locations)  # 1 — equal frozen instances hash equally and dedupe
```

**`__post_init__`** runs automatically right after the generated `__init__` finishes assigning fields — the place to put validation or derived fields that can't be expressed as a simple default:

```python
@dataclass
class Rectangle:
    width: float
    height: float
    area: float = field(init=False)  # not a constructor parameter

    def __post_init__(self):
        if self.width <= 0 or self.height <= 0:
            raise ValueError("Dimensions must be positive")
        self.area = self.width * self.height
```

Note `field(init=False)` — without it, `area` would become a required (or default-valued) constructor parameter, which is wrong for a value that's *derived* from the other two. This is a specific pattern worth recognizing on sight: a derived field always needs `init=False`, and usually a `__post_init__` (or a plain `@property`, if it should never be stored and recomputed) to populate it.

---
**🔍 AI Code Review Corner**

*Would you approve this in a PR?*

```python
from dataclasses import dataclass

@dataclass
class Order:
    id: int
    items: list = []
    total: float = 0.0
```

<details>
<summary>What's wrong — click to reveal</summary>

This doesn't even run — `@dataclass` inspects field defaults and raises `ValueError: mutable default <class 'list'> for field items is not allowed` at class-definition time, because a bare mutable default would be shared across every `Order` instance exactly like the earlier `Cart` example. The fix is `default_factory`.

```python
from dataclasses import dataclass, field

@dataclass
class Order:
    id: int
    items: list = field(default_factory=list)
    total: float = 0.0
```

</details>
---

## Composition vs. Inheritance

Inheritance answers "what *is* this thing" (a `Circle` is a `Shape`); composition answers "what does this thing *have* or *use*" (a `Car` has an `Engine`). Both are legitimate, and choosing wrong is one of the most common structural mistakes in generated code — especially inheritance used purely to reuse a chunk of code between two classes that aren't conceptually related.

```python
# Inheritance: Duck genuinely IS-A Bird (shares interface + substitutability)
class Bird:
    def fly(self):
        return "flying"

class Duck(Bird):
    def swim(self):
        return "swimming"

# Composition: Car HAS-A Engine — no meaningful "is-a" relationship
class Engine:
    def start(self):
        return "vroom"

class Car:
    def __init__(self):
        self.engine = Engine()  # composed, not inherited

    def start(self):
        return self.engine.start()
```

The classic failure mode: a generated `EmailNotifier` class inheriting from `Logger` just to reuse a `log()` method, when `Logger` has nothing to do with what an `EmailNotifier` conceptually *is*. That inheritance couples the two classes' lifecycles and MROs together for no real "is-a" reason, and it breaks the moment `EmailNotifier` also needs to reuse a `RetryPolicy` — Python allows multiple inheritance, but stacking together unrelated behaviors via MRO gets fragile fast (Chapter 5 covers mixins, which are the disciplined version of this). Composition — giving `EmailNotifier` a `self.logger = Logger()` — keeps the pieces independently testable and swappable, which is usually what you want.

| | Inheritance | Composition |
|---|---|---|
| Models | "is-a" | "has-a" / "uses-a" |
| Coupling | Tight — subclass depends on base's internals via MRO | Loose — depends only on the composed object's public interface |
| Reuse across unrelated types | Awkward, tempts multiple inheritance | Natural — swap in any object with the right interface |
| Runtime flexibility | Fixed at class definition | Can swap the composed object at runtime |
| Good fit | True substitutability (Liskov) needed | Reusing behavior with no "is-a" relationship |

When reviewing, ask: "would it make sense to say `X` *is a* `Y`, or is this just borrowing methods?" If it's the latter, composition (or, for shared partial behavior across true peers, a mixin) is the better call.

## Chapter Review Checklist

- [ ] Are mutable containers (lists, dicts, sets) initialized in `__init__` rather than as class-level attributes, unless sharing across all instances is genuinely intended?
- [ ] Does every custom `__eq__` return `NotImplemented` (not `False`) for unrecognized types?
- [ ] If `__eq__` is defined, is `__hash__` either defined consistently (equal objects, equal hashes) or explicitly set to `None` for intentionally-unhashable mutable types?
- [ ] Does `__repr__` produce an unambiguous, ideally reconstructable representation — not a vague placeholder string?
- [ ] Do `@property` getters avoid expensive work or I/O that a caller wouldn't expect from plain attribute syntax?
- [ ] In a multi-inheritance hierarchy, does every `super().__init__()` call chain properly instead of some class silently skipping initialization?
- [ ] When `super()` is used with multiple inheritance, has the actual `__mro__` been checked rather than assumed from the class statement's left-to-right order?
- [ ] Do dataclass fields with mutable types use `field(default_factory=...)` instead of a bare mutable default?
- [ ] Are derived/computed dataclass fields marked `field(init=False)` and populated in `__post_init__`, rather than accepted as ordinary constructor arguments?
- [ ] Is `frozen=True` used (or considered) for dataclasses meant to be hashable, used as dict keys, or treated as immutable value objects?
- [ ] Is inheritance used only where a genuine "is-a"/substitutability relationship exists, rather than as a shortcut to reuse unrelated methods?
- [ ] Does every overriding method preserve the base method's contract (return type, side effects, exceptions), so the subclass remains substitutable for the base?

## Quick Recap

- Class attributes are shared storage; instance attributes shadow them once assigned — mutable class attributes are a frequent, subtle shared-state bug.
- `__repr__` is for developers and should be unambiguous; `__str__` is for end users and falls back to `__repr__` if absent.
- Overriding `__eq__` sets `__hash__` to `None` unless you define it too — and equal objects must hash equally, or sets/dicts break.
- `@property` gives attribute syntax to computed or validated values; reserve it for cheap, side-effect-free reads, and use an explicit method for anything costly.
- `_x` signals "internal by convention"; `__x` triggers name mangling to avoid subclass attribute collisions — neither is real privacy.
- `super()` follows the MRO (C3 linearization), not naive parent-class lookup — check `__mro__` before trusting a multi-inheritance `super()` chain.
- `@dataclass` auto-generates `__init__`/`__repr__`/`__eq__`, forbids bare mutable defaults, and offers `frozen=True` for immutable/hashable value objects plus `__post_init__` for validation or derived fields.
- Prefer composition over inheritance unless a true "is-a" substitutability relationship exists — inheritance used purely for code reuse tightly couples unrelated classes.
