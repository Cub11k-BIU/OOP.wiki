# Assignment 7: LRU Cache in Python

**Due Date: End of the Semester**

Welcome to Python! For our final assignment, you will step out of the strongly-typed Java ecosystem and build a highly optimized data structure using Python. 

Your task is to design and implement a **Least Recently Used (LRU) Cache**. 

An LRU Cache is a fixed-size storage mechanism that removes the least recently accessed items first when it reaches capacity. This is a very common interview question and a critical concept in operating systems and database design.

## Part 1: Algorithmic Constraints

To receive full credit, your implementation must strictly adhere to the following performance constraints:
* Both the `get` and `put` operations must run in **O(1) average time complexity**.
* The overall space complexity of your cache must be **O(n)**, where `n` is the maximum capacity.

*Hint: Achieving O(1) time complexity for both operations is impossible with just a standard array or a standard dictionary. You will need to combine a Hash Map (Python's built-in `dict`) with a custom-built Doubly Linked List. The dictionary provides O(1) lookups, while the doubly linked list provides O(1) insertions and deletions.*

## Part 2: Implementation Requirements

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

## Part 3: Python Encapsulation

In Java, we used the `private` keyword to hide internal state and prevent external interference. Python does not have strict access modifiers like Java.

Instead, as discussed in practice, Python relies on naming conventions. To ensure your internal data structures (like your dictionary and your linked list head/tail pointers) are protected from inheritance collisions and external modification, you must use **Name Mangling**.
* Prefix your internal, private attributes with a double underscore `__` (e.g., `self.__capacity`, `self.__cache_dict`).
* Do not expose your internal `Node` objects or linked list manipulation logic to the outside world. The user of your class should only ever see `put` and `get`.

## What to Submit

You must submit **two Python files at the root of your project** with the following exact names:

* `lru_cache.py` — contains the `Node` and `LRUCache` classes. The filename and both class names are part of the spec; the grading system imports `LRUCache` from `lru_cache` by name.
* `main.py` — a demonstration / test script that exercises your implementation. Your script should clearly demonstrate that:
  1. The cache respects its capacity limit.
  2. The least recently used item is correctly evicted.
  3. Calling `get` updates an item's status to most recently used.
  4. Calling `put` on an existing key updates its value and status.

### Locked API surface

The public surface of an `LRUCache` instance must be **exactly** `get` and `put`. Any additional non-underscore attribute or method on `LRUCache` instances (helpers, size accessors, debug hooks, exposed dictionaries, etc.) violates the encapsulation requirement and will be flagged by automated grading. Any internal state — `Node` references, the dict, head/tail pointers, capacity — must use `__name` (double-underscore) so Python name-mangles it.

### Standard library only

Your implementation must use only the Python **standard library**. The grading environment is a clean CPython 3 interpreter with no third-party packages installed. Do not `import` anything outside the stdlib, and do not assume `pip install` is available.

### Grading entry point

The grading system runs your code through the provided Ant build (the same workflow as the Java assignments). You do not need to create or modify any build files; submit `lru_cache.py` and `main.py` and the rest is handled by the test harness.