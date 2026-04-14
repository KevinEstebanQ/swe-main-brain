[[MongoDB]]

```python
from pymongo import MongoClient

uri = "mongodb://USER:PASSWORD@uri/test"
client = MongoClient(uri) # do only once
campusDB = client.campusManagementDB # get the DB from client
students = campusDB.students # get the collection from that DB
```

## pymongo ORM CRUD
```python
students.insert_one({"firstName":"John", "lastName": "Doe", "email"....})
```
#### bulk insert
```python
students_list = [
{"firstName":"John", "lastName": "Doe", "email"....},
{"firstName":"John", "lastName": "Doe", "email"....},
{"firstName":"John", "lastName": "Doe", "email"....}
]
students.insert_many(students_list)
```

## usual CRUD
```python
find_one()
find()
count_documents()
```

## print documents
1. retrieving gives a cursor back, we dump it to get all documents from cursor
```python
from bson.json_util import dumps

cursor = students.find({"lastName": "Doe"})
print(dumps(cursor, indent=4))
```

## Example init_db() with mongo client
```python
------db.py----
from pymongo import MongoClient

def init_db():
	client = MongoClient('mongodb://%s:%s@127.0.0.1' % ('mongouser', 'password'))
	client.tododb.todo.drop()
	client.tododb.todo.insert_many([
			{"priority": "high",
            "title": "Get milk"},
            {"priority": "medium",
            "title": "Get gasoline"},
            {"priority": "low",
            "title": "Water plants"}]
            )
	return client
	
	
------ main.py -----
from . import db

client = db.init_db()

```

##  using JSON utils to handle BSON return
```python
@app.route("/todos")
def index():
	result = client.tododb.todo.find({})
	
	#first make a list out of the BSON object
	return json_util.dumps(list(client), indent=4), 200
	
@app.route("todos/<priority>")
def get_by_prioeirty():
	# query list of priorities from mongodb
	result = client.tododb.todo.find({"priority": priority})
	# make the results a python list
	result_list = list(result)
	if not result or len(result_list) < 1:
		#return a formated json string
		return json_utils.dumps(result_list), 404
		
	#return a formated json string
	return json_utils.dumps(result_list), 200
```

