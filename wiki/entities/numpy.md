---
title: NumPy
type: entity
tags: [python, numpy, data-science, arrays, linear-algebra]
sources: [numpy-notes]
created: 2026-04-13
updated: 2026-04-13
---

# NumPy

Numerical computing library for Python. Core type is `ndarray` — a typed, fixed-size, multi-dimensional array. Operations are vectorized (C under the hood) — significantly faster than equivalent Python loops.

See [[topics/data-python]], [[topics/python]].

---

## 1D Arrays

```python
import numpy as np

a = np.array([1, 2, 3, 4, 5])
a.dtype    # dtype('int64')
a.size     # 5
a.ndim     # 1
a.shape    # (5,)

a[0] = 10               # set element
a[3:5] = (300, 400)     # slice assignment
```

---

## Vectorized Operations

```python
u = np.array([1, 0])
v = np.array([0, 1])

u + v           # array addition        → [1, 1]
u * v           # element-wise product  → [0, 0]
np.dot(u, v)    # dot product           → 0
2 * u           # scalar multiply       → [2, 0]
u + 1           # broadcasting          → [2, 1]
```

> [!important] NumPy operations broadcast automatically — scalar ops apply to every element without a loop. This is the main reason to use NumPy over plain Python lists for numerical work.

---

## Universal Functions

```python
np.mean(a)
np.max(a), np.min(a)
np.std(a)
np.sin(a)                       # element-wise sin
np.pi                           # π constant
np.linspace(0, 2*np.pi, 100)   # 100 evenly spaced points from 0 to 2π
```

---

## 2D Arrays (Matrices)

```python
A = np.array([[11, 12, 13],
              [21, 22, 23],
              [31, 32, 33]])

A.shape         # (3, 3)
A[0:2, 2]       # first 2 rows, last col → [13, 23]
np.dot(A, B)    # matrix multiply (rows A must == cols B)
A.T             # transpose
```

---

## Synergy with Matplotlib

```python
import matplotlib.pyplot as plt
x = np.linspace(0, 2 * np.pi, 100)
y = np.sin(x)
plt.plot(x, y)
```

See [[entities/matplotlib]].

---

> [!gap] No notes on `np.zeros`, `np.ones`, `np.eye`, `np.random` — common array constructors worth adding.
