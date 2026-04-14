---
title: MongoDB
type: entity
tags: [mongodb, nosql, database, document-store]
sources: [mongodb-notes]
created: 2026-04-14
updated: 2026-04-14
---

# MongoDB

Document-oriented NoSQL database. Stores data as BSON (Binary JSON) documents in collections (analogous to tables). No fixed schema. See [[concepts/sql]] (relational comparison), [[topics/python]].

---

## mongosh CLI

```bash
db.version()
show dbs
use Training                              # create/switch to DB
db.createCollection("myCollection")
show collections
db.mycollection.countDocuments()
db.mycollection.find()
db.mycollection.find({"example": "banana"})
db.mycollection.find({}).limit(3)
db.languages.find({}, {"name": 1})        # projection: include name only
db.languages.find({}, {"name": 0})        # projection: exclude name
db.mycollection.insert({"color": "white", "example": "milk"})
```

---

## pymongo (Python ORM)

```python
from pymongo import MongoClient

client = MongoClient("mongodb://USER:PASSWORD@host:27017")
db = client.campusManagementDB
students = db.students
```

### CRUD

```python
# Create
students.insert_one({"firstName": "John", "lastName": "Doe"})
students.insert_many([{...}, {...}])

# Read
students.find_one({"lastName": "Doe"})
students.find({"graduatedYear": 2023})
students.count_documents({})

# Update
changes = {"$set": {"onlineOnly": True, "email": "john@campus.edu"}}
students.update_one({"lastName": "Doe"}, changes)
students.update_many({}, {"$set": {"active": True}})

# Replace
student = students.find_one({"lastName": "Doe"})
student["email"] = "new@campus.edu"
students.replace_one({"lastName": "Doe"}, student)

# Delete
students.delete_one({"studentId": 20218873})
students.delete_many({"graduatedYear": 2019})
```

---

## Handling BSON Output

MongoDB returns BSON cursors. Use `bson.json_util.dumps` to serialize:

```python
from bson.json_util import dumps
cursor = students.find({"lastName": "Doe"})
print(dumps(cursor, indent=4))
```

---

## Flask + MongoDB Pattern

```python
# db.py
from pymongo import MongoClient

def init_db():
    client = MongoClient('mongodb://mongouser:password@127.0.0.1')
    client.tododb.todo.drop()
    client.tododb.todo.insert_many([
        {"priority": "high", "title": "Get milk"},
        {"priority": "medium", "title": "Get gasoline"},
    ])
    return client

# Flask route
@app.route("/todos")
def index():
    result = client.tododb.todo.find({})
    return json_util.dumps(list(result), indent=4), 200
```

---

> [!gap] No notes on: indexes, aggregation pipeline (`$match`, `$group`, `$lookup`), schema validation, Atlas (managed MongoDB), Mongoose (Node.js ORM), or sharding. All important for production use.

> [!note] MongoDB's flexibility (no schema) is its main advantage for rapidly changing data shapes. The tradeoff is no enforced referential integrity — joins are expensive (use `$lookup` aggregation) and data duplication is common and intentional.
