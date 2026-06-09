---
title: Python
type: topic
tags: [python, programming-language]
sources: [python-notes, builtins-notes, unittest-notes, regex-notes, python-io-notes]
created: 2026-04-13
updated: 2026-04-13
---

# Python

Hub page for all Python knowledge in this wiki. Comfortable language — notes focus on non-obvious behavior, stdlib depth, and patterns worth remembering.

---

## Subtopics

### Language & Runtime
- [[concepts/python-generators-iterators]] — iteration protocol, generator functions, magic methods, LRU cache pattern
- [[concepts/python-builtins]] — stdlib built-ins worth knowing deeply (iter, map, filter, sorted, max, enumerate, getattr, etc.)
- [[concepts/python-io]] — file I/O modes, CSV/JSON/XML parsing patterns
- [[concepts/regex]] — `re` module, special sequences, common patterns
- [[concepts/python-testing]] — `unittest` basics

### Libraries
- [[entities/requests-lib]] — HTTP client
- [[entities/beautifulsoup]] — HTML parsing / web scraping
- [[entities/pyodide]] — Python in the browser (pyfetch)

### Data Stack
- [[topics/data-python]] — NumPy + Pandas + Matplotlib together
- [[entities/numpy]]
- [[entities/pandas]]
- [[entities/matplotlib]]

### Database
- [[entities/sqlalchemy]] — ORM, declarative base, session, engine

---

## Key Gaps

> [!gap] Python OOP notes not yet ingested (referenced in raw/Python.md). Java OOP is covered at [[concepts/java-oop]] but Python-specific OOP (dunder methods, dataclasses, ABCs) has no page yet. Django, Flask, FastAPI are now ingested — see [[entities/django]], [[entities/flask]], [[entities/fastapi]].

> [!gap] `[[IBM backend]]` is a linked topic with no wiki page — covers SDLC, Git, Linux, Docker, K8s, Microservices, DevSecOps. High-value future ingest area.
