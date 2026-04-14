---
title: Matplotlib
type: entity
tags: [python, matplotlib, data-visualization, plotting]
sources: [matplotlib-notes]
created: 2026-04-13
updated: 2026-04-13
---

# Matplotlib

Python plotting library. Typically used with [[entities/numpy]] for data generation and [[entities/pandas]] for structured data. See [[topics/data-python]].

---

## Basic Plot

```python
import matplotlib.pyplot as plt
import numpy as np

x = np.linspace(0, 2 * np.pi, 100)
y = np.sin(x)
plt.plot(x, y)
plt.show()
```

In Jupyter: `%matplotlib inline` renders plots inline.

---

## Axes & Arrows

```python
ax = plt.axes()

ax.arrow(0, 0, dx, dy,
         head_width=0.05,
         head_length=0.1,
         color='r')

plt.text(x, y, 'label')   # add text at (x, y)
plt.ylim(-2, 2)
plt.xlim(-2, 2)
```

`*u` unpacks a NumPy array as positional args — `ax.arrow(0, 0, *u, ...)` passes the two components of vector `u` as `dx, dy`.

---

> [!gap] Notes only cover vector/arrow plots from NumPy coursework. No coverage of bar charts, scatter plots, subplots, figure sizing, or saving to file — all common. Expand with next data project.
