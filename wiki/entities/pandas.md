---
title: Pandas
type: entity
tags: [python, pandas, data-science, dataframe]
sources: [pandas-notes]
created: 2026-04-13
updated: 2026-04-13
---

# Pandas

Python data manipulation library. Core types: `DataFrame` (2D labeled table) and `Series` (1D labeled array). Default choice for structured data over raw Python or NumPy.

See [[topics/data-python]], [[topics/python]].

---

## Reading Data

```python
import pandas as pd

pd.read_csv('file.csv')
pd.read_excel('file.xlsx')
pd.read_xml('file.xml', xpath="/employees/details")
```

---

## DataFrame Basics

```python
df = pd.DataFrame({'songs': ['s1', 's2'], 'year': [2020, 2021]})

df.shape        # (rows, cols)
df.info()       # dtypes, null counts
df.describe()   # stats for numeric cols
df.head(n)      # first n rows
df.tail(n)      # last n rows
```

---

## Selecting Data

```python
df[['col']]             # DataFrame (double brackets) — always returns DF
df['col']               # Series (single bracket)
df[['col1', 'col2']]    # multiple columns

# By position
df.iloc[0, 0]           # row 0, col 0
df.iloc[0:2, 0:3]       # slicing

# By label
df.loc[0:2, 'artist':'released']
df = df.set_index('Artist')   # use column as index for loc
```

> [!warning] `df[['col']]` vs `df['col']` is a common source of bugs. Double brackets return a DataFrame; single bracket returns a Series. Some operations only work on one or the other.

---

## Filtering

```python
df['released'] > 1979                    # boolean Series
df[df['released'] > 1979]               # filter rows
df[(df['age'] > 30) & (df['salary'] < 50000)]  # compound filter (use & | not and or)
df['released'].unique()                  # unique values in column
```

---

## Mutation

```python
df.sort_values('col', ascending=False)
df.rename(columns={'old': 'new'})
df.fillna(0)
df.drop(['col1', 'col2'], axis=1, inplace=True)    # drop columns
df.drop(index=[5, 10], inplace=True)               # drop rows
df.dropna(axis=0, inplace=True)                    # drop rows with NaN
df['status'].replace('In Progress', 'Active', inplace=True)
```

---

## Aggregation

```python
df.mean(), df.sum(), df.min(), df.max()
df.groupby(['category', 'region']).agg({'sales': 'sum'})
df.apply(fn)        # apply fn to each element/row/col
df.transform(fn)    # same, but preserves shape
```

---

## Merging

```python
pd.merge(df1, df2, on=['col1', 'col2'])   # inner join on common columns
```

---

## Deduplication

```python
df[df.duplicated()]           # rows that are duplicates
df.drop_duplicates()
```

---

## Saving

```python
df.to_csv('output.csv', index=False)
```

---

## Series

```python
s = pd.Series([1, 2, 3])
s[2]            # by label
s.iloc[2]       # by position

s.values        # underlying NumPy array
s.index
s.unique()
s.nunique()
s.sort_values()
s.isnull()
s.apply(fn)
```

> [!note] `AXIS=0` refers to rows, `AXIS=1` refers to columns. Applies to `drop`, `apply`, `dropna`.
