---
title: Python Built-in Functions
type: concept
tags: [python, stdlib, builtins]
sources: [builtins-notes]
created: 2026-04-13
updated: 2026-04-13
---

# Python Built-in Functions

Reference for stdlib built-ins with non-obvious behavior. Sourced from personal study notes against [Python docs](https://docs.python.org/3/library/functions.html). See [[topics/python]] for broader context.

---

## iter(callable, sentinel)

Two-argument form is the interesting one: calls `callable` with no args on each `__next__()`, stops when the return value equals `sentinel`.

```python
# Roll a die until 5 comes up
die_rolls = iter(lambda: random.randint(1, 10), 5)
for roll in die_rolls:
    print(roll)

# Read file in 32-byte blocks until EOF
from functools import partial
with open('data.txt', 'rb') as f:
    for block in iter(partial(f.read, 32), b''):
        process(block)
```

> [!important] The sentinel pattern lets you convert any stateful callable into a clean iterator without writing a class. Underused.

---

## enumerate(iterable, start=0)

Returns `(index, value)` tuples. Equivalent generator:

```python
def enumerate(iterable, start=0):
    n = start
    for elem in iterable:
        yield n, elem
        n += 1
```

---

## filter(function, iterable)

Returns an iterator of elements where `function(element)` is truthy. If `function` is `None`, removes all falsy values.

```python
for num in filter(lambda n: n % 2 == 0, range(1, 100)):
    print(num)
```

---

## map(function, *iterables)

Applies `function` to every item of `iterable(s)` in parallel. Stops at the shortest iterable. With multiple iterables, function receives one argument per iterable:

```python
# Squaring each element pairwise — returns [[1,1], [4,4], [9,9]]
nums = list(map(lambda *ns: [x**2 for x in ns], [1,2,3], [1,2,3]))
```

---

## sorted(iterable, *, key=None, reverse=False)

Always returns a **new list**. Stable sort (preserves relative order of equal elements). Uses only `<` comparisons — implement `__lt__` on custom objects.

```python
# Sort strings by length
sorted(["cat", "elephant", "dog"], key=len)  # ['cat', 'dog', 'elephant']
```

> [!note] `list.sort()` sorts in-place and returns `None`. `sorted()` returns a new list. Don't mix them up.

---

## max(iterable, *, key=None, default=None) / min

`key` is a callable applied to each element; comparison is on the return value, not the element itself.

```python
max(["cat", "dog", "elephant"], key=len)           # 'elephant'
max([1, -4, 5, -7], key=abs)                       # -7
max({'Audi': 100, 'BMW': 1292}, key=d.get)         # 'BMW'
max(students, key=lambda s: s['score'])
```

---

## getattr(object, name, default) / hasattr

```python
getattr(obj, 'method_name')        # equivalent to obj.method_name
getattr(obj, 'attr', fallback)     # returns fallback if attr doesn't exist
hasattr(obj, 'name')               # True/False — implemented via getattr + AttributeError catch
```

> [!important] `getattr` with a dynamic string enables plugin/dispatch patterns — look up a method by name computed at runtime.

---

## isinstance(object, classinfo)

`classinfo` can be a tuple of types — returns `True` if object matches any:

```python
isinstance(x, (int, float))   # True for either type
```

Prefer over `type(x) ==` because it respects inheritance.

---

## int(string, base)

```python
int('FACE', 16)       # 64206  — hex
int('01110011', 2)    # 115    — binary
int('   -12_345\n')   # -12345 — handles whitespace and underscores
```

---

## divmod(a, b)

Returns `(quotient, remainder)` as a tuple. Same as `(a // b, a % b)` for integers.

```python
divmod(10, 3)   # (3, 1)
divmod(10.5, 3) # (3.0, 1.5)
```

---

## reversed(object)

Returns a reverse iterator. Object must implement `__reversed__()` or both `__len__()` and `__getitem__()`. Does **not** make a copy.

---

## print(*objects, sep=' ', end='\n', file=None, flush=False)

Less obvious parameters:
- `sep` — separator between objects (default space)
- `end` — appended after last object (default newline)
- `file` — any object with `.write(string)` — useful for writing to `sys.stderr` or a file handle
- `flush` — force-flush the buffer immediately
