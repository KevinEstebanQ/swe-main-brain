---
title: SQLAlchemy
type: entity
tags: [python, sqlalchemy, orm, database, sql]
sources: [sqlalchemy-notes]
created: 2026-04-13
updated: 2026-04-13
---

# SQLAlchemy

Python database toolkit and ORM. Two layers: Core (SQL expression language) and ORM (class-to-table mapping). Notes here focus on the ORM layer (declarative style).

See [[topics/python]], [[entities/microservices]] (backing services pattern — Factor IV of [[concepts/twelve-factor-app]]).

---

## Architecture

```
Your Model Classes
      ↓
DeclarativeBase  ← tracks all models, generates Table metadata
      ↓
Engine           ← knows: what DB, how to connect, connection pooling
      ↓
SessionLocal     ← factory for Session objects
      ↓
Session (db)     ← unit of work; talks to DB; you control flush/commit
```

---

## Engine

The engine is the connection configuration object:

```python
from sqlalchemy import create_engine

engine = create_engine(
    "sqlite:///./app.db",
    echo=True,           # print all SQL to console — dev only
    future=True,         # use 2.0-style engine behavior
    connect_args={"check_same_thread": False}  # SQLite only; allows multi-thread access
)
```

> [!note] Non-SQLite databases (Postgres, MySQL) don't need `connect_args`. The URL format is `dialect+driver://user:pass@host:port/dbname`.

`Base.metadata.create_all(bind=engine)` — reads all registered models and creates any missing tables.

---

## Session Factory

```python
from sqlalchemy.orm import sessionmaker

SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)

# Usage
db = SessionLocal()
try:
    # ... queries ...
    db.commit()
finally:
    db.close()
```

> [!important] `autocommit=False` and `autoflush=False` give you explicit control — you decide when to flush (send SQL to DB without committing) and when to commit (make it permanent). Default SQLAlchemy 2.0 style.

---

## Declarative Models

```python
from sqlalchemy.orm import DeclarativeBase
from sqlalchemy import Column, Integer, String, Boolean

class Base(DeclarativeBase):
    pass

class User(Base):
    __tablename__ = "users"

    id       = Column(Integer, primary_key=True, index=True)
    email    = Column(String, unique=True, nullable=False)
    name     = Column(String)
    is_active = Column(Boolean, default=True)
```

Column options:
- `primary_key=True` — marks as PK
- `index=True` — creates a DB index (faster lookups)
- `nullable=False` — NOT NULL constraint
- `unique=True` — UNIQUE constraint
- `default=value` — Python-side default

---

## Common Queries (2.0 Style)

```python
from sqlalchemy import select

# All
users = db.execute(select(User)).scalars().all()

# Filter
user = db.execute(select(User).where(User.id == user_id)).scalar_one_or_none()

# Add
db.add(User(email="a@b.com", name="Kevin"))
db.commit()

# Delete
db.delete(user_obj)
db.commit()
```

> [!gap] No notes on relationships (`relationship()`, `ForeignKey`), eager/lazy loading, or migrations (Alembic). High priority for production use.
