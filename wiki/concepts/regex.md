---
title: Regular Expressions (Python re)
type: concept
tags: [python, regex, strings, parsing]
sources: [regex-notes]
created: 2026-04-13
updated: 2026-04-13
---

# Regular Expressions — Python `re`

See [[topics/python]].

---

## Core Functions

```python
import re

re.search(pattern, string)          # first match anywhere in string → Match object or None
re.findall(pattern, string)         # list of all matches
re.split(pattern, string)           # split string by pattern
re.sub(pattern, repl, string,
       flags=re.IGNORECASE)         # replace matches with repl
```

```python
match = re.search(r"\d{5}", "zip: 90210")
match.group()    # '90210'
```

---

## Special Sequences

| Sequence | Matches |
|----------|---------|
| `\d` | Any digit `[0-9]` |
| `\D` | Any non-digit |
| `\w` | Word character `[a-zA-Z0-9_]` |
| `\W` | Non-word character |
| `\s` | Whitespace (space, tab, newline) |
| `\S` | Non-whitespace |
| `\b` | Word boundary |
| `\B` | Non-word boundary |

---

## Quantifiers

| Pattern | Meaning |
|---------|---------|
| `\d{5}` | Exactly 5 digits |
| `\d+` | One or more digits |
| `\d*` | Zero or more digits |
| `\d?` | Zero or one digit |
| `\d{2,4}` | 2 to 4 digits |

---

## Flags

```python
re.IGNORECASE   # case-insensitive
re.MULTILINE    # ^ and $ match start/end of each line
re.DOTALL       # . matches newlines too
```

> [!gap] No notes on lookahead/lookbehind (`(?=...)`, `(?!...)`) or named groups (`(?P<name>...)`). Worth adding when encountered.
