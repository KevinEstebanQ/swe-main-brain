[[noSql]]
[[MongoDB ORM]]

## example connection to MongoDB
(automatic using MongoDB connection MongoDB cli in vs code)
```
mongosh mongodb://root:6B26vqZCcYAUGrPxulp9SDZg@172.21.221.179:27017
```

## CLI commnands

#### Server Version
```
db.version()
```
#### show databases
```
show dbs
```
#### Create Database
```
use Training
```

#### Create new collection inside DB
```
db.createCollection("myCollection")
```

#### Show all collections
```
show collections
```

#### insert data into the Collections
```
db.mycollections.insert({"color":"white","example":"milk"})
```

#### get document count
```
db.mycollection.countDocuments()
```

### list all documents
```
db.mycollection.find()

```
### query by key, value match READ
```python
Training> db.mycollection.find({"example":"banana"})
response->
[
  {
    _id: ObjectId('69d53a919cbd0e21809dc29f'),
    color: 'yellow',
    example: 'banana'
  }
]

## limit amount shown
db.mycollection.find({}).limit(3) # would return all but is limited to first 3


```

## READ, list only specific fields
```python
db.languages.find({},{"name":1}) # only show the name fields

db.languages.find({},{"name":0})

```

### Replacing
```python 
student = db.students.findOne({"lastName": "Doe"}) #find the student document
db.student["onlineOnly"] = true #change attributes in document
db.student["email"] = "john@campus.edu" # changing more attributes

>db.students.replaceOne({"lastName" : "Doe"}, student) # replace original document
>{"acknowledged":true, "matchedCount": 1, "modifiedCount": 1} # replacement confirmation
```

### Updating
```python
#create changes document
changes = {$set : {"onlineOnly": true, "email": "johnd@campus.edu"}}

# use changes document to update 1 entry
db.students.updateOne({"lastName": "Doe", changes})

# update many without a filter using updateMany
db.students.updateMany({}, {"$set": {"onlineOnly": true}})
```

### Delete
```python
#only one
db.students.deleteOne({"studentId": 20218873})

#many
db.students.deleteMany({"graduatedYear": 2019})
```
