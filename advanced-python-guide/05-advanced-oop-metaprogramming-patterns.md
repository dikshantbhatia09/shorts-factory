# Chapter 5: Advanced OOP, Metaprogramming & Design Patterns

**Estimated study time:** 2.5 hours

## Learning Objectives

- You'll be able to trace Python's C3 linearization to predict the exact method resolution order for any multiple-inheritance hierarchy, including diamond shapes.
- You'll be able to judge whether a class should use `abc.ABC`, a `Protocol`, or neither, based on whether the code relies on nominal or structural typing.
- You'll be able to explain what `__slots__` actually changes at the memory and attribute-lookup level, and spot when a slotted class silently breaks (multiple inheritance, `__dict__` reappearing, weak references).
- You'll be able to read a descriptor implementation and predict what happens on attribute get/set/delete, and recognize `property`, `classmethod`, and `staticmethod` as descriptors themselves.
- You'll be able to recognize when AI-generated code reaches for a metaclass or a singleton where a simpler idiom (module-level state, a class decorator, `functools.lru_cache`) would do.
- You'll be able to identify which classic design pattern a piece of code is implementing and judge whether the Python-idiomatic version was used or whether it's a mechanical port from Java/C++.

## Multiple Inheritance and the C3 Linearization

Python resolves attribute lookups on instances by walking the class's **Method Resolution Order (MRO)** — a linear ordering of the class and all its ancestors. For single inheritance this is obvious (child, then parent, then grandparent). For multiple inheritance, Python uses the **C3 linearization** algorithm, which guarantees three properties: a class always appears before its parents, the local order of base classes you wrote is preserved, and the ordering is *monotonic* — consistent across the whole hierarchy.

```python
class A:
    def greet(self):
        return "A"

class B(A):
    def greet(self):
        return "B"

class C(A):
    def greet(self):
        return "C"

class D(B, C):
    pass

print(D.__mro__)
# (<class 'D'>, <class 'B'>, <class 'C'>, <class 'A'>, <class 'object'>)
print(D().greet())  # "B"
```

This is the classic "diamond": `D` inherits from `B` and `C`, both of which inherit from `A`. Naively you might expect `A` to be visited twice (once via `B`, once via `C`), but C3 merges the parent lists so each class appears exactly once, and *before* its own parents. The rule of thumb for reading an MRO by eye: list each base class's own MRO, then merge them left-to-right, always taking the next class that doesn't appear in the tail of any other list.

`super()` is where this matters in practice — it doesn't mean "my parent class," it means "the next class in the MRO after me." That distinction is the whole point of cooperative multiple inheritance:

```python
class Base:
    def process(self):
        print("Base.process")

class LoggingMixin(Base):
    def process(self):
        print("LoggingMixin: before")
        super().process()
        print("LoggingMixin: after")

class ValidationMixin(Base):
    def process(self):
        print("ValidationMixin: validating")
        super().process()

class Service(LoggingMixin, ValidationMixin):
    def process(self):
        print("Service: starting")
        super().process()

Service().process()
```

```text
Service: starting
LoggingMixin: before
ValidationMixin: validating
Base.process
LoggingMixin: after
```

Trace this by walking `Service.__mro__`: `Service → LoggingMixin → ValidationMixin → Base → object`. Each `super().process()` call hands off to whoever's *next in that list*, not to a hardcoded parent — which is why `LoggingMixin.process` reaches `ValidationMixin.process` even though `LoggingMixin` doesn't inherit from it directly. This cooperative chaining only works if every class in the chain calls `super()` and every method has a compatible signature; a mixin that forgets `super().process()` silently breaks the chain for everyone after it. When you review AI-generated mixin code, this is the single most common defect: a mixin's method does its work and returns without calling `super()`, quietly cutting off the rest of the MRO.

If the C3 algorithm cannot produce a consistent linearization (e.g., you inherit from two classes in an order that contradicts their own MRO), Python raises `TypeError: Cannot create a consistent method resolution order` at class definition time — a hard failure that's actually helpful, because it means the ambiguity was caught before any instance existed.

---
**🔍 AI Code Review Corner**

*Would you approve this in a PR?*

```python
class TimestampMixin:
    def save(self):
        self.updated_at = "now"
        print("timestamp set")

class AuditMixin:
    def save(self):
        print("audit logged")
        super().save()

class Record(TimestampMixin, AuditMixin):
    def save(self):
        super().save()
        print("record saved")

Record().save()
```

<details>
<summary>What's wrong — click to reveal</summary>

`TimestampMixin.save` does its work and returns without calling `super().save()`. Because `Record`'s MRO is `Record → TimestampMixin → AuditMixin → object`, the chain dies at `TimestampMixin`: `AuditMixin.save` (and its audit log) never runs. This is invisible from reading `Record` or `AuditMixin` alone — you have to check every mixin in the chain for a missing `super()` call.

```python
class TimestampMixin:
    def save(self):
        self.updated_at = "now"
        print("timestamp set")
        super().save()  # keep the chain alive
```

</details>
---

## Abstract Base Classes

`abc.ABC` (and the `@abstractmethod` decorator) let you define a class that cannot be instantiated until subclasses fill in specific methods — enforced at instantiation time, not just by convention or a docstring.

```python
from abc import ABC, abstractmethod

class PaymentProcessor(ABC):
    @abstractmethod
    def charge(self, amount: float) -> str:
        ...

    def refund(self, amount: float) -> str:
        # concrete method, shared by all subclasses
        return f"Refunded {amount}"

class StripeProcessor(PaymentProcessor):
    def charge(self, amount: float) -> str:
        return f"Charged {amount} via Stripe"

PaymentProcessor()      # TypeError: Can't instantiate abstract class
StripeProcessor().charge(10.0)  # works
```

The enforcement happens via `ABCMeta`, a metaclass that tracks which abstract methods remain unimplemented and blocks `__call__` (instantiation) until the set is empty. This is a nominal-typing tool: `StripeProcessor` is a `PaymentProcessor` because it says so via inheritance, and `isinstance`/`issubclass` checks follow that declared relationship.

Compare that to structural typing via `typing.Protocol`, previewed here and covered in full in Chapter 8:

```python
from typing import Protocol

class Chargeable(Protocol):
    def charge(self, amount: float) -> str: ...

def bill(processor: Chargeable, amount: float) -> str:
    return processor.charge(amount)
```

`StripeProcessor` satisfies `Chargeable` without inheriting from it at all — a static type checker (and, for `runtime_checkable` protocols, `isinstance`) matches by shape, not by declared ancestry. The judgment call for a reviewer: ABCs are right when you want a shared implementation, an enforced constructor-time contract, and a real "is-a" relationship. Protocols are right when you're describing "anything with this method" across unrelated class hierarchies — duck typing with static teeth, without forcing every implementer to import and subclass your base.

## `__slots__` and Memory Layout

By default, every instance carries a `__dict__` for arbitrary attribute storage — flexible, but it costs memory (a dict per instance, typically hundreds of bytes minimum) and a hash lookup per attribute access. `__slots__` replaces that per-instance dict with a fixed set of descriptor-backed slots.

```python
class PointDict:
    def __init__(self, x, y):
        self.x = x
        self.y = y

class PointSlots:
    __slots__ = ("x", "y")
    def __init__(self, x, y):
        self.x = x
        self.y = y

import sys
print(sys.getsizeof(PointDict(1, 2).__dict__))  # dict overhead, ~104+ bytes
p = PointSlots(1, 2)
p.z = 3  # AttributeError: 'PointSlots' object has no attribute 'z'
```

Slots buy you two things: lower memory per instance (meaningful when you have millions of them — think a graph node or a parsed CSV row), and slightly faster attribute access since it skips the dict hash lookup in favor of a fixed-offset descriptor. They cost you flexibility: no arbitrary attributes, and (unless you explicitly add `"__dict__"` back to the slots, which defeats the purpose) no monkey-patching new fields onto an instance at runtime.

The sharp edges reviewers should watch for:

```python
class Base:
    __slots__ = ("a",)

class Child(Base):
    __slots__ = ("b",)  # fine — no __dict__, both slots respected

class Mixin:
    pass  # no __slots__ declared — defaults to having __dict__

class Broken(Base, Mixin):
    __slots__ = ("c",)
    # Broken instances GET a __dict__ anyway, because Mixin has one —
    # the memory savings silently vanish
```

Also: a slotted class can't use `weakref.ref` on its instances unless `"__weakref__"` is explicitly in `__slots__`, and you can't set class-level default values for slotted attributes the way you might with a plain class attribute (a class-level value with the same name as a slot conflicts with the slot descriptor). If every base class in a hierarchy doesn't declare `__slots__`, the memory savings evaporate for the whole chain — this is exactly the kind of thing an AI code generator gets wrong, adding `__slots__` to one class in a mixin-heavy hierarchy and claiming a memory win that isn't real.

## Descriptors: What `property` Is Built On

A descriptor is any object whose class defines `__get__`, and optionally `__set__` and `__delete__`. When a descriptor instance is stored as a *class* attribute, Python's attribute lookup protocol intercepts instance attribute access and routes it through those methods instead of doing a plain dict lookup. This is the mechanism underneath `property`, `classmethod`, `staticmethod`, and (as you'll see in Chapter 8) much of how typed ORMs validate fields.

```python
class Celsius:
    def __get__(self, instance, owner):
        if instance is None:
            return self
        return instance._celsius

    def __set__(self, instance, value):
        if value < -273.15:
            raise ValueError("below absolute zero")
        instance._celsius = value

class Temperature:
    celsius = Celsius()  # descriptor lives on the CLASS

t = Temperature()
t.celsius = 25          # calls Celsius.__set__(t, 25)
print(t.celsius)        # calls Celsius.__get__(t, Temperature) -> 25
t.celsius = -300        # ValueError
```

`__get__`/`__set__` together make this a **data descriptor**, which takes priority over an instance's own `__dict__` entry during lookup — that's why setting `instance._celsius` directly doesn't shadow the descriptor for `t.celsius`. A descriptor with only `__get__` (a **non-data descriptor**) is lower priority than an instance `__dict__` entry, which is exactly how plain functions become bound methods: functions implement `__get__`, and an instance attribute of the same name would normally win.

`property` is just syntactic sugar over exactly this protocol:

```python
class Temperature2:
    def __init__(self):
        self._celsius = 0

    @property
    def celsius(self):
        return self._celsius

    @celsius.setter
    def celsius(self, value):
        if value < -273.15:
            raise ValueError("below absolute zero")
        self._celsius = value
```

`property(fget, fset, fdel)` builds an object implementing `__get__`/`__set__`/`__delete__` that dispatches to the functions you gave it — reading `Temperature2.celsius` on the class object (not an instance) returns the `property` object itself, which is what the `instance is None: return self` guard in the hand-rolled version was doing manually. Understanding this matters when you review a class with a hand-written descriptor instead of `@property`: the reviewer's question is whether the descriptor needs to be *reused across multiple classes or attributes* (a real reason to write one — e.g., a `TypedField` descriptor used for ten different attributes with the same validation logic) or whether it's solving a one-off problem `property` already solves more readably.

### Trace It

```python
class Counter:
    def __get__(self, instance, owner):
        instance.__dict__.setdefault("_count", 0)
        instance.__dict__["_count"] += 1
        return instance.__dict__["_count"]

class Widget:
    hits = Counter()

w1 = Widget()
w2 = Widget()
print(w1.hits, w1.hits, w2.hits)
```

<details><summary>Reveal answer</summary>

`1 2 1`. `Counter` is a non-data descriptor (only `__get__`) shared as a single class attribute on `Widget`, but it stores its state in *each instance's* `__dict__` under `_count`, not on itself — so `w1` and `w2` track independently. Each access to `w1.hits` increments and returns `w1`'s own counter; `w2.hits` starts fresh at 1. If `Counter` stored the count on `self` instead of `instance.__dict__`, all `Widget` instances would share one counter — a common bug when a descriptor writer forgets descriptors are class-level singletons.

</details>

## Metaclasses: `type` as a Class Factory

Classes in Python are themselves objects, created by calling a metaclass — normally `type`. `type(name, bases, namespace)` is literally how `class` statements work under the hood:

```python
def greet(self):
    return f"Hi, I'm {self.name}"

Person = type("Person", (), {"greet": greet, "species": "human"})
p = Person()
p.name = "Ada"
print(p.greet())  # "Hi, I'm Ada"
```

A custom metaclass is a subclass of `type` that overrides `__new__` or `__init__` to customize class *creation itself* — not instance creation. It runs once, when the class statement executes, not once per instance:

```python
class EnforceInterface(type):
    def __new__(mcs, name, bases, namespace):
        cls = super().__new__(mcs, name, bases, namespace)
        if bases and "run" not in namespace:
            raise TypeError(f"{name} must define run()")
        return cls

class Plugin(metaclass=EnforceInterface):
    pass  # base class is exempt (no bases)

class BadPlugin(Plugin):
    pass  # TypeError: BadPlugin must define run()
```

Real uses of custom metaclasses are narrower than most tutorials suggest: registering every subclass automatically in a lookup table, enforcing structural rules at class-definition time that `ABCMeta` doesn't cover, or building a DSL where the class body itself needs to be intercepted (this is roughly what ORMs like Django's models and dataclass-like libraries did before `__init_subclass__` existed). That last point matters for review: since Python 3.6, `__init_subclass__` handles the single most common metaclass use case — hooking into subclass creation — without the complexity of a metaclass, and without the sharp edge that two metaclasses from different libraries usually can't be combined on one class.

```python
class PluginBase:
    registry = []
    def __init_subclass__(cls, **kwargs):
        super().__init_subclass__(**kwargs)
        PluginBase.registry.append(cls)

class Alpha(PluginBase): pass
class Beta(PluginBase): pass

print(PluginBase.registry)  # [<class 'Alpha'>, <class 'Beta'>]
```

When you see a metaclass in AI-generated or reviewed code, the default posture should be skepticism: ask whether `__init_subclass__`, a class decorator, or a simple registry function would do the same job with less machinery. Metaclasses also compound badly — if a class needs to inherit from two unrelated classes with different metaclasses, Python requires a third metaclass that's a subclass of both, which is exactly the kind of thing nobody wants to debug in a code review.

## Class Decorators: The Lighter-Weight Alternative

A class decorator receives the finished class object and can modify or wrap it — it runs after the class body executes, unlike a metaclass which participates in *creating* the class. For most "do something to every class of this kind" needs, a class decorator is simpler to write, simpler to read, and composes freely with other decorators.

```python
def add_repr(cls):
    def __repr__(self):
        fields = ", ".join(f"{k}={v!r}" for k, v in vars(self).items())
        return f"{cls.__name__}({fields})"
    cls.__repr__ = __repr__
    return cls

@add_repr
class Point:
    def __init__(self, x, y):
        self.x, self.y = x, y

print(Point(1, 2))  # Point(x=1, y=2)
```

`dataclasses.dataclass` itself is a class decorator — it inspects annotated class attributes and injects `__init__`, `__eq__`, `__repr__`, and friends onto the class, all without a metaclass. That's the template for the decision: reach for a class decorator when you need to *add or modify* behavior on already-defined classes; reach for a metaclass only when you need to intercept or validate the class-creation process itself before the class exists in its final form.

| Mechanism | Runs when | Typical use | Composability |
|---|---|---|---|
| `__init_subclass__` | On each subclass definition | Registries, enforcing rules on subclasses | Good — plain inheritance |
| Class decorator | After class body executes | Injecting methods, wrapping, registration | Good — stack freely |
| Metaclass | During class creation, before class exists | DSLs, deep validation of the class body itself | Poor — conflicts across metaclasses |

## Design Patterns, Pythonically

Classic Gang-of-Four patterns exist because Java and C++ lack first-class functions, closures, and duck typing. In Python, several patterns collapse into something much smaller — and code that ports the Java shape verbatim is a strong signal of either an inexperienced author or an LLM trained heavily on generic pattern examples.

**Singleton.** The textbook motivation — "ensure exactly one instance exists" — is usually solved better in Python by a module, since modules are already singletons (imported once, cached in `sys.modules`).

```python
# config.py — this IS the singleton pattern; no class needed
_settings = {}

def get_settings():
    if not _settings:
        _settings.update(load_from_disk())
    return _settings
```

When a class-based singleton is genuinely needed, overriding `__new__` is the idiomatic mechanism, but it's worth flagging in review as usually solving a problem that shouldn't exist: singletons make testing harder (global mutable state that persists across test cases unless explicitly reset) and hide a dependency that would be clearer as an explicit constructor argument.

```python
class Singleton:
    _instance = None
    def __new__(cls, *args, **kwargs):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance
```

**Factory.** In Java, factories exist partly to work around the lack of first-class classes/functions. In Python, classes and functions are just objects, so a "factory" is often literally a dict mapping names to callables:

```python
def create_json_parser(): return "json-parser"
def create_xml_parser(): return "xml-parser"

PARSERS = {"json": create_json_parser, "xml": create_xml_parser}

def get_parser(kind: str):
    return PARSERS[kind]()
```

**Strategy.** Since functions are first-class, "strategy objects" are frequently just functions passed as arguments — `sorted(data, key=strategy)` *is* the strategy pattern. A full class hierarchy of `Strategy` subclasses, each with a single `execute()` method, is a signal the author didn't realize a plain callable would do:

```python
def by_price(item): return item["price"]
def by_rating(item): return -item["rating"]

def sort_products(products, strategy):
    return sorted(products, key=strategy)

sort_products(products, by_price)
sort_products(products, by_rating)
```

**Observer.** Built from plain lists of callables rather than a formal `Subject`/`Observer` class pair:

```python
class EventEmitter:
    def __init__(self):
        self._listeners: list = []

    def subscribe(self, fn):
        self._listeners.append(fn)

    def emit(self, *args, **kwargs):
        for fn in self._listeners:
            fn(*args, **kwargs)

bus = EventEmitter()
bus.subscribe(lambda evt: print(f"got: {evt}"))
bus.emit("order_placed")
```

**Context manager as a pattern.** This is arguably Python's most distinctive pattern contribution — it doesn't map cleanly onto any GoF pattern, but it solves the same class of problem RAII solves in C++: guaranteed setup/teardown regardless of exceptions, expressed via `__enter__`/`__exit__` (covered in depth in Chapter 7). Recognizing it here matters for this chapter because it's *also* a protocol — any object with those two dunder methods works in a `with` statement, structural typing again, no base class required.

---
**🔍 AI Code Review Corner**

*Would you approve this in a PR?*

```python
class Logger:
    _instance = None

    def __init__(self):
        self.logs = []

    @staticmethod
    def get_instance():
        if Logger._instance is None:
            Logger._instance = Logger()
        return Logger._instance

def process_order(order):
    Logger.get_instance().logs.append(f"processing {order}")
    ...
```

<details>
<summary>What's wrong — click to reveal</summary>

Nothing stops a caller from doing `Logger()` directly, bypassing `get_instance()` entirely and creating a second, independent `Logger` with its own `logs` list — the "singleton" guarantee is only a convention, not enforced. More importantly, threading this global through every function that logs (`Logger.get_instance()` sprinkled everywhere) is a testing headache: tests can't easily substitute a fake logger without monkeypatching a class attribute. A plain module with module-level state, or an explicitly passed `logger` parameter, gives the same "one shared log" behavior without the false safety and without hiding the dependency.

```python
# logging_state.py
_logs = []

def log(message: str) -> None:
    _logs.append(message)

def get_logs() -> list:
    return _logs

# or, better for testability: pass a logger explicitly
def process_order(order, logger):
    logger.log(f"processing {order}")
```

</details>
---

## Chapter Review Checklist

- [ ] When a class uses multiple inheritance, does every mixin method call `super()` so cooperative dispatch through the MRO isn't silently cut off?
- [ ] Does the code rely on a specific MRO ordering that isn't obvious from reading the class statement — and would `Class.__mro__` confirm what the author assumed?
- [ ] Is `abc.ABC`/`@abstractmethod` used where a real "is-a" hierarchy with shared implementation is intended, rather than for a duck-typed structural contract that a `Protocol` would express more honestly?
- [ ] If `__slots__` is declared, do *all* base classes in the hierarchy also declare it — or does an undeclared mixin silently reintroduce a per-instance `__dict__`?
- [ ] Does a slotted class need `weakref` support or dynamic attributes, and if so, was `"__weakref__"`/`"__dict__"` deliberately added to `__slots__`?
- [ ] Is a hand-rolled descriptor solving a problem `@property` already solves, or is it genuinely reused across multiple attributes/classes?
- [ ] Does a descriptor accidentally store per-instance state on `self` instead of `instance.__dict__` (or an instance-keyed structure), causing all instances to share state?
- [ ] Is a metaclass used where `__init_subclass__` or a class decorator would achieve the same result with less risk of metaclass-conflict errors?
- [ ] Is a class-based "Singleton" enforced only by convention (a `get_instance()` method someone can bypass by calling the constructor directly)?
- [ ] Where the code implements Strategy or Factory, could the "strategy classes" or "factory classes" just be plain functions or a dict of callables?
- [ ] Does `__init__` accept unvalidated arguments that a class invariant (via `abc`, a descriptor, or `__post_init__`) is supposed to guard?

## Quick Recap

- Multiple inheritance is resolved via C3 linearization; `super()` means "next in the MRO," not "my parent," which is what makes cooperative multiple inheritance work — and what breaks silently when a mixin forgets to call it.
- `abc.ABC` enforces a nominal "is-a" contract at instantiation time with shared implementation; `Protocol` (full depth in Chapter 8) expresses a structural "has these methods" contract without inheritance.
- `__slots__` trades per-instance flexibility for lower memory and faster attribute access, but the savings vanish if any class in the hierarchy lacks its own `__slots__` declaration.
- Descriptors (`__get__`/`__set__`/`__delete__` on a class-level object) are the mechanism underneath `property`, `classmethod`, and `staticmethod`; data descriptors override instance `__dict__` entries, non-data descriptors don't.
- Metaclasses customize class *creation*; `__init_subclass__` and class decorators handle the vast majority of real-world use cases (subclass registries, injected methods) with far less risk of conflicts.
- `type(name, bases, namespace)` is literally what the `class` statement calls — every class is an instance of some metaclass, `type` by default.
- Python's first-class functions and closures collapse several GoF patterns (Strategy, Factory, Observer) into plain functions, callables, or dicts; a full class hierarchy reimplementing them is often an unnecessary Java-shaped port.
- Class-based Singletons are rarely justified in Python — a module (already a cached singleton) or explicit dependency passing is usually clearer and more testable.
