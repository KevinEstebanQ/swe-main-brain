---
title: NoSQL Databases
type: concept
tags: [databases, nosql, mongodb, redis, cassandra]
sources: [mongodb-notes]
created: 2026-04-14
updated: 2026-04-14
---

# NoSQL Databases

Non-relational databases. Trade SQL's rigid schema and ACID guarantees for flexibility, horizontal scalability, and performance at scale. See [[entities/mongodb]], [[concepts/sql]].

---

## Types

### Key-Value Stores

Data stored as key → value pairs. Values can be simple (int, string) or complex (JSON, binary).

**Strengths:** Extremely fast reads/writes; simple operations.  
**Weaknesses:** No complex queries; no relationships.  
**Examples:** Redis, Memcached, DynamoDB.

---

### Document-Based

Each record is a self-contained document (JSON, BSON, XML). Flexible schema — documents in the same collection can have different fields. Good for analytics over collections.

**Strengths:** Flexible schema; hierarchical data; good fit for eCommerce, medical records, CRM.  
**Weaknesses:** Not suited for complex multi-operation transactions or complex search queries.  
**Examples:** MongoDB, DocumentDB, CouchDB, Cloudant.

---

### Column-Based (Wide Column)

Data stored in cells grouped by columns rather than rows. Logical groupings are called **column families**. All cells for a column are stored as a continuous disk entry.

**Strengths:** Optimized for heavy write workloads; time-series data; IoT; weather data.  
**Weaknesses:** Not good for complex queries.  
**Examples:** Cassandra, HBase.

---

### Graph-Based

Stores data as nodes and edges — models relationships directly. Optimized for traversing connections between entities.

**Strengths:** Social networks, product recommendations, network diagrams, fraud detection.  
**Weaknesses:** Not suited for high-volume transactional workloads.  
**Examples:** Neo4j, CosmosDB (Graph API).

---

## SQL vs NoSQL

| | SQL (Relational) | NoSQL |
|-|-----------------|-------|
| Schema | Fixed | Flexible |
| Scaling | Vertical | Horizontal |
| Transactions | ACID | Eventual consistency (usually) |
| Query language | SQL | Varies (MQL, CQL, Gremlin...) |
| Best for | Structured relational data | Variable schemas, scale, speed |

> [!gap] No coverage of: CAP theorem, eventual consistency models, specific query languages (PromQL, CQL, Gremlin), or when to choose SQL vs NoSQL for specific workloads.
