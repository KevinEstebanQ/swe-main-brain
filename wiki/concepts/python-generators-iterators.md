---
title: Python Generators & Iterators
type: concept
tags: [python, generators, iterators, patterns]
sources: [python-notes]
created: 2026-04-13
updated: 2026-04-13
---

# Python Generators & Iterators

See [[topics/python]] for broader context. Related: [[concepts/python-builtins]] (iter, map, filter, enumerate).

---

## Iterable Types

`list, tuple, str, set, dict, range, bytes, bytearray, memoryview, generators, file objects`

Anything with `__iter__()` (or `__getitem__()` starting at 0).

---

## Generator Functions vs Expressions

Same output, different patterns:

```python
# Generator function
def gen():
    for i in range(5):
        yield i

# Generator expression
g = (i for i in range(5))
```

Both return a generator object — lazy, single-pass, no in-memory list.

---

## Infinite Generator Pattern

```python
def counter(start=0):
    n = start
    while True:
        yield n
        n += 1
```

Combine with `itertools.islice` or a sentinel-based `iter()` call to bound consumption.

---

## Magic Methods (Dunder Methods)

Python hooks for operator overloading and protocol conformance. Key ones:

```python
class Book:
    def __init__(self, title, author, pages): ...
    def __str__(self):   return f"{self.title} by {self.author}"      # str()
    def __repr__(self):  return f"Book('{self.title}', ...)"           # repr(), REPL
    def __eq__(self, other): return self.title == other.title          # ==
    def __lt__(self, other): return self.pages < other.pages           # <, enables sorted()
    def __add__(self, other): ...                                       # +
    def __len__(self): return self.pages                                # len()
    def __contains__(self, kw): return kw in self.title.lower()        # in operator
```

> [!important] Implementing `__lt__` is sufficient for `sorted()` and `min()`/`max()`. PEP 8 recommends implementing all 6 rich comparisons (`__lt__`, `__le__`, `__gt__`, `__ge__`, `__eq__`, `__ne__`) to avoid edge cases with mixed types.

---

## LRU Cache (manual implementation)

```python
from collections import OrderedDict

class LRUCache:
    def __init__(self, capacity):
        self.cache = OrderedDict()
        self.capacity = capacity

    def get(self, key):
        if key not in self.cache:
            return -1
        self.cache.move_to_end(key)   # mark as most-recently-used
        return self.cache[key]

    def put(self, key, value):
        if key in self.cache:
            self.cache.move_to_end(key)
        self.cache[key] = value
        if len(self.cache) > self.capacity:
            self.cache.popitem(last=False)  # evict LRU (first item)
```

> [!note] In production use `@functools.lru_cache` or `@functools.cache`. This manual version is useful for understanding the pattern and for interview problems.

---

## List Slicing Quirks

Slices return **shallow copies** — modifying the copy doesn't affect the original for scalar values, but mutating a nested object will affect both.

```python
letters = ['a', 'b', 'c', 'd', 'e']
letters[2:4] = ['C', 'D']    # in-place replacement
letters[2:4] = []            # in-place deletion
letters[:] = []              # clear in-place (vs letters = [] which rebinds)
```

> [!warning] `letters[:] = []` clears the list in-place — any other reference to the same list object sees the change. `letters = []` just rebinds the variable; other references are unaffected. This distinction matters when passing lists to functions.

Use `copy.deepcopy()` when nested objects need independent copies.
