---
title: SQL
type: concept
tags: [sql, database, rdbms, queries]
sources: [sql-notes]
created: 2026-04-14
updated: 2026-04-14
---

# SQL

Structured Query Language. Standard language for relational databases. See [[entities/sqlalchemy]] (Python ORM), [[entities/django-orm]] (Django ORM), [[entities/mongodb]] (NoSQL alternative), [[entities/java]] (JDBC — Java database connectivity).

---

## Core Statements

```sql
-- Read
SELECT * FROM users;
SELECT col1, col2 FROM table WHERE condition ORDER BY col1 ASC;

-- Insert
INSERT INTO author (col1, col2, col3) VALUES (val1, val2, val3);

-- Update
UPDATE author SET lastName = 'Quiceno', firstName = 'Kevin' WHERE author_id = 'A2';

-- Delete
DELETE FROM author WHERE name = 'Kevin';
```

---

## Filtering & Sorting

```sql
WHERE col = value
WHERE col > 5 AND col2 < 10
ORDER BY col1 ASC, col2 DESC
LIMIT 10
```

**Relational operators:** `=`, `>`, `<`, `>=`, `<=`, `<>` (not equal)

---

## Expressions / Aggregates

```sql
COUNT(*) -- number of rows
COUNT(country) -- non-null values
DISTINCT country -- unique values
SUM(col)
AVG(col)
MAX(col)
MIN(col)

SELECT country, COUNT(country) FROM Olympics WHERE country = 'Canada';
SELECT DISTINCT country FROM medals WHERE medalType = 'GOLD';
SELECT * FROM table1 LIMIT 10;
```

---

## GROUP BY / HAVING

```sql
SELECT col1, COUNT(*) FROM table GROUP BY col1;
SELECT col1, COUNT(*) FROM table GROUP BY col1 HAVING COUNT(*) > 1;
```

`HAVING` is `WHERE` for grouped results — applies after aggregation.

---

## JOINs

```sql
-- INNER JOIN: only matching rows in both
SELECT a.col, b.col FROM table1 a INNER JOIN table2 b ON a.id = b.id;

-- LEFT JOIN: all from left + matching from right (NULLs for non-matches)
SELECT * FROM table1 LEFT JOIN table2 ON table1.col = table2.col;

-- RIGHT JOIN: all from right + matching from left
-- FULL JOIN: all rows from both tables
```

> [!important] Most queries use INNER JOIN (exact matches) or LEFT JOIN (keep all left-side rows). RIGHT JOIN is rarely used — rewrite as LEFT JOIN with tables swapped. FULL JOIN is rare outside analytics.

---

## Schema DDL

```sql
CREATE TABLE author (
    id       INT PRIMARY KEY NOT NULL,
    name     VARCHAR(100),
    country  CHAR(2)
);

ALTER TABLE author
    ADD COLUMN bio VARCHAR(500);
    ALTER COLUMN name SET DATA TYPE TEXT;
    DROP COLUMN bio;

DROP TABLE author;
TRUNCATE TABLE author IMMEDIATE;  -- fast delete all rows, no log
```

---

## Entity Relationship Model

- **Entity** — person, place, thing (becomes a table)
- **Attribute** — characterizes an entity (becomes a column)
- ER diagrams visualize relationships before schema creation

> [!gap] No notes on: transactions (BEGIN/COMMIT/ROLLBACK), indexes (`CREATE INDEX`), views, stored procedures, window functions (`ROW_NUMBER()`, `LAG()`, `LEAD()`), or CTEs (`WITH`). All advanced SQL worth learning.
