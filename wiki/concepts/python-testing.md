---
title: Python Testing (unittest)
type: concept
tags: [python, testing, unittest]
sources: [unittest-notes]
created: 2026-04-13
updated: 2026-04-13
---

# Python Testing — unittest

See [[topics/python]].

---

## Basic Structure

```python
import unittest

class TestMyModule(unittest.TestCase):
    # test methods MUST be prefixed with test_ or they won't run

    def test_square(self):
        self.assertEqual(square(2), 4)

if __name__ == "__main__":
    unittest.main()
```

---

## Common Assertions

| Method | Checks |
|--------|--------|
| `assertEqual(a, b)` | `a == b` |
| `assertNotEqual(a, b)` | `a != b` |
| `assertTrue(x)` | `bool(x) is True` |
| `assertFalse(x)` | `bool(x) is False` |
| `assertIsNone(x)` | `x is None` |
| `assertRaises(exc, fn, *args)` | `fn(*args)` raises `exc` |
| `assertIn(a, b)` | `a in b` |

---

## setUp / tearDown

```python
class TestDB(unittest.TestCase):
    def setUp(self):       # runs before each test method
        self.conn = create_test_db()

    def tearDown(self):    # runs after each test method
        self.conn.close()
```

> [!gap] No notes on `pytest` yet — more commonly used in production Python projects. Has better fixtures, parametrize, and output. Worth ingesting when available.

> [!gap] No notes on mocking (`unittest.mock`) — critical for testing code with external dependencies (HTTP calls, DB, filesystem).
