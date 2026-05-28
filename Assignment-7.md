# LRU Cache in Python

Welcome to Python! For our final assignment, you will step out of the strongly-typed Java ecosystem and build a highly optimized data structure using Python.

Your task is to design and implement a **Least Recently Used (LRU) Cache**, and then extend it with an **eviction observer**.

An LRU Cache is a fixed-size storage mechanism that removes the least recently accessed items first when it reaches capacity. This is a very common interview question and a critical concept in operating systems and database design.

## Part 1: Algorithmic Constraints

To receive full credit, your implementation must strictly adhere to the following performance constraints:
* Both the `get` and `put` operations must run in **O(1) average time complexity**.
* The overall space complexity of your cache must be **O(n)**, where `n` is the maximum capacity.

*Hint: Achieving O(1) time complexity for both operations is impossible with just a standard array or a standard dictionary. You will need to combine a Hash Map (Python's built-in `dict`) with a custom-built Doubly Linked List. The dictionary provides O(1) lookups, while the doubly linked list provides O(1) insertions and deletions.*

## Part 2: Core Implementation

You must implement your solution using Object-Oriented Programming in Python.

### 1. The Node Class
You will need a class to represent the items stored in your cache.
* Create a `Node` class.
* It should store the `key`, the `value`, and pointers to the `prev` (previous) and `next` nodes.

### 2. The LRUCache Class
Create the main `LRUCache` class with the following methods:

* `__init__(self, capacity)`
  * Initializes the cache with a fixed integer capacity.
  * If `capacity` is 0 or negative, raise a `ValueError`.
  * Setup your underlying data structures here.

* `put(self, key, value)`
  * Adds the key-value pair to the cache.
  * If the key already exists, update its value AND mark it as the most recently used.
  * If the cache is at its maximum capacity, you must completely delete the Least Recently Used element before inserting the new one.

* `get(self, key)`
  * Returns the value associated with the key.
  * Marks the accessed key as the most recently used.
  * If the key does not exist in the cache, return `None`.

## Part 3: The Eviction Observer

Real caches rarely evict silently — something usually needs to know when data is dropped (to flush it to disk, update a metric, write a log line, …). Rather than baking any of that into the cache, you will expose an **observer hook** so external code can subscribe to eviction events. This is the same Observer idea you used in Java (Assignment 5), expressed the Pythonic way: with plain callables.

Add the following **public** method to `LRUCache`:

```python
def add_eviction_listener(self, listener):
    ...
```

* `listener` is any callable accepting two arguments: `listener(key, value)`.
* Whenever `put` evicts the Least Recently Used entry to make room for a new key, every registered listener must be invoked with the **evicted** key and value, in registration order.
* Multiple listeners may be registered; all of them are notified.
* Eviction notifications fire **only** for capacity-driven evictions. Updating the value of an existing key is *not* an eviction and must not notify.

Example:

```python
evicted = []
cache = LRUCache(2)
cache.add_eviction_listener(lambda k, v: evicted.append((k, v)))
cache.put("a", 1)
cache.put("b", 2)
cache.put("c", 3)    # full -> evicts "a"
print(evicted)        # [("a", 1)]
```

## Part 4: Python Encapsulation (Single Underscore)

In Java, we used the `private` keyword to hide internal state. Python has no such enforcement — instead it relies on **naming conventions**.

A single leading underscore (`_name`) is Python's conventional marker for "this is internal; not part of the public API — touch it at your own risk." It is a convention, not enforced by the interpreter, and it is the idiomatic choice for ordinary internal state. (A *double* leading underscore triggers **name mangling**, a heavier mechanism aimed specifically at avoiding attribute-name clashes between a class and its subclasses — which is not what we need here.)

For this assignment:

* Prefix every internal attribute of your classes with a **single underscore** (e.g. `self._capacity`, `self._cache`, `self._head`, `self._tail`, `self._listeners`).
* Do not expose your `Node` objects or any linked-list manipulation to the outside world.

## What to Submit

You must submit **two Python files at the root of your project** with the following exact names:

* `lru_cache.py` — contains the `Node` and `LRUCache` classes. The filename and both class names are part of the spec; the grading system imports `LRUCache` from `lru_cache` by name.
* `main.py` — a demonstration / test script that exercises your implementation. Your script should clearly demonstrate that:
  1. The cache respects its capacity limit.
  2. The least recently used item is correctly evicted.
  3. Calling `get` updates an item's status to most recently used.
  4. Calling `put` on an existing key updates its value and status.
  5. A registered eviction listener is notified with the evicted key/value.

### Locked API surface

The public surface of an `LRUCache` instance must be **exactly** `get`, `put`, and `add_eviction_listener`. Any *other* non-underscore attribute or method on `LRUCache` instances (helpers, size accessors, debug hooks, exposed dictionaries, etc.) violates the encapsulation requirement and will be flagged by automated grading. All internal state — `Node` references, the dict, head/tail pointers, capacity, the listener list — must use a single-underscore `_name`.

### Standard library only

Your implementation must use only the Python **standard library**. The grading environment is a clean CPython 3 interpreter with no third-party packages installed. Do not `import` anything outside the stdlib, and do not assume `pip install` is available. In particular, build your own LRU logic — do not delegate to `functools.lru_cache`.

### Grading entry point

The grading system runs your code through the provided Ant build (the same workflow as the Java assignments). You do not need to create or modify any build files; submit `lru_cache.py` and `main.py` and the rest is handled by the test harness.
