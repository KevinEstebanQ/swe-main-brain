---
title: Pyodide
type: entity
tags: [python, webassembly, browser, async]
sources: [pyodide-notes]
created: 2026-04-13
updated: 2026-04-13
---

# Pyodide

CPython compiled to WebAssembly — runs Python in the browser. Provides `pyfetch` for async HTTP requests in browser context. See [[topics/python]].

---

## pyfetch — Async HTTP in Browser

```python
from pyodide.http import pyfetch

async def download(url, filename):
    response = await pyfetch(url)
    if response.status == 200:
        with open(filename, "wb") as f:
            f.write(await response.bytes())
```

Uses Python `async/await` syntax. `response.bytes()` is also awaitable.

> [!note] `pyfetch` mirrors the browser Fetch API — not the same as [[entities/requests-lib]], which only works in a standard Python runtime. Use `pyfetch` in Pyodide/browser contexts, `requests` everywhere else.

> [!gap] Stub page — only one source note. No coverage of Pyodide package installation (`micropip`), JS↔Python interop, or deployment patterns.
