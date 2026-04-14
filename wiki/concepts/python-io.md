---
title: Python File I/O & Data Formats
type: concept
tags: [python, io, csv, json, xml, files]
sources: [python-io-notes]
created: 2026-04-13
updated: 2026-04-13
---

# Python File I/O & Data Formats

See [[topics/python]]. Related: [[entities/pandas]] (preferred for CSV/XML), [[concepts/python-builtins]] (open).

---

## open() — File Modes

| Mode | Description |
|------|-------------|
| `'r'` | Read (default). Error if file missing. |
| `'w'` | Write. Creates or truncates. |
| `'a'` | Append. Creates if missing. |
| `'x'` | Exclusive create. Error if exists. |
| `'b'` suffix | Binary mode (e.g. `'rb'`, `'wb'`) |
| `'+'` suffix | Read + write (e.g. `'r+'`, `'w+'`) |

Always use `with open(...) as f:` — guarantees close on exception.

---

## File Object Methods

```python
f.readline()       # one line as string, advances pointer
f.readline(n)      # first n chars of current line only
f.readlines()      # list of all lines
f.read(n)          # next n chars, advances pointer
f.seek(offset, from)  # from: 0=start, 1=current, 2=end
f.tell()           # current byte position
f.write(x)         # write string to file
f.truncate()       # truncate file at current position
```

> [!important] A file object is itself an iterator — `for line in f: ...` calls `readline()` on each iteration. More memory-efficient than `readlines()` for large files.

---

## JSON

```python
import json

# Read
with open('file.json', 'r') as f:
    data = json.load(f)          # file → Python dict

# Write
with open('file.json', 'w') as f:
    json.dump(data, f, indent=2) # Python dict → file

# String conversions
json.dumps(data, indent=2)       # dict → JSON string
json.loads('{"key": "val"}')     # JSON string → dict
```

---

## CSV

Prefer [[entities/pandas]] for any data analysis. For lightweight cases:

```python
import csv
with open('file.csv', 'r') as f:
    reader = csv.DictReader(f)
    for row in reader:
        print(row['column_name'])
```

---

## XML

```python
import xml.etree.ElementTree as etree

tree = etree.parse('file.xml')
root = tree.getroot()

for node in root:
    val = node.find('TagName').text
```

Alternatively: `pd.read_xml(filename, xpath="/root/element")` — see [[entities/pandas]].
