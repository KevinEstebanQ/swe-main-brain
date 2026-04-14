---
title: FastAPI
type: entity
tags: [python, fastapi, web-framework, async, backend]
sources: [fastapi-notes]
created: 2026-04-14
updated: 2026-04-14
---

# FastAPI

Modern async Python web framework. Built on Starlette + Pydantic. Auto-generates OpenAPI docs. Faster than Flask; competes with Django REST Framework for APIs. See [[topics/python]], [[entities/flask]], [[entities/django]].

---

## Basic Setup

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/health")
def health():
    return {"status": "ok"}

@app.get("/address")
def get_address(param: str):   # query param auto-parsed from function signature
    return {"address": param}
```

**Start server:**
```bash
uvicorn app.main:app --reload
# app.main = module (app/main.py), :app = FastAPI instance, --reload = hot reload
```

App runs at `http://127.0.0.1:8000`. Docs auto-generated at `/docs` (Swagger) and `/redoc`.

---

## Pydantic Models (Request/Response Schemas)

```python
from pydantic import BaseModel

class Item(BaseModel):
    name: str
    price: float
    in_stock: bool = True

@app.post("/items")
def create_item(item: Item):   # body parsed + validated automatically
    return item
```

> [!important] Pydantic validation happens at the framework level — invalid input returns a structured 422 response automatically, no manual validation code needed.

---

## Path & Query Parameters

```python
@app.get("/items/{item_id}")
def get_item(item_id: int, q: str | None = None):
    return {"id": item_id, "q": q}
```

---

## Async

```python
@app.get("/slow")
async def slow_endpoint():
    await some_async_operation()
    return {"done": True}
```

> [!note] Use `async def` for I/O-bound operations (DB calls, HTTP requests). Use regular `def` for CPU-bound work — FastAPI runs sync functions in a thread pool automatically.

---

> [!gap] Stub page — only basic notes from IBM coursework. No coverage of: dependency injection (`Depends`), OAuth2/JWT auth, background tasks, middleware, SQLAlchemy integration, or testing with `TestClient`. Expand with dedicated FastAPI project notes.
