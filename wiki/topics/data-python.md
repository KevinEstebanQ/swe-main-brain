---
title: Python Data Science Stack
type: topic
tags: [python, data-science, numpy, pandas, matplotlib]
sources: [numpy-notes, pandas-notes, matplotlib-notes]
created: 2026-04-13
updated: 2026-04-13
---

# Python Data Science Stack

The three core libraries used together for data work. See [[topics/python]].

| Library | Role |
|---------|------|
| [[entities/numpy]] | Typed arrays, vectorized math, linear algebra |
| [[entities/pandas]] | Labeled tables (DataFrame/Series), data manipulation |
| [[entities/matplotlib]] | Plotting and visualization |

---

## Typical Flow

```
raw data (CSV, JSON, XML)
    → pd.read_csv() / pd.read_json()   [pandas]
    → DataFrame cleaning & filtering   [pandas]
    → np.array() for numerical ops     [numpy]
    → plt.plot() for visualization     [matplotlib]
    → df.to_csv() to save results      [pandas]
```

---

## When to Use Each

- **NumPy** — when you need raw numerical performance: matrix math, signal processing, anything where you're operating on arrays of numbers with no row/column labels needed.
- **Pandas** — when data has structure: column names, mixed types, needs filtering/grouping/merging. Also the right tool for reading/writing files.
- **Matplotlib** — visualization. Usually combined with NumPy for data generation (`np.linspace`) and Pandas for plotting DataFrames directly.

> [!note] Pandas DataFrames are backed by NumPy arrays — `.values` on a DataFrame or Series returns the underlying `ndarray`. The two libraries are designed to work together.
