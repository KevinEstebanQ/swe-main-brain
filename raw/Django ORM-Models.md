[[Django]]
## models.py
```python
from django.db import models

# Test model
class Test(models.Model):
    name = models.CharField(max_length=30)
```

```python
#example of user model in django ORM

class User(models.Model):
	first_Name = models.CharField(max_length=30)
	dob = modles.DateField()
	text = models.TextField() ## store large amounts of text


this would create something like ---> CREATE TABLE data_user (
										"id" sesrial NOT NULL PRIMARY KEY,
										"first_name" varchar(30) NOT NULL,
										"dob" date NOT null); 
```

# One-to-One relationships in Django
```python
class Instructor(models.Model):
	is_full_time = models.BooleanField()
	total_learners = moodels.IntegerField()
	user = models.OneToOneField(User) ## important FK to user table
	
class User(models.Model):
	first_name = models.Charfield(max_length=30)
	last_name = models.Charfield(max_length=30)
	dob = models.CharField(max_length=30)
	
	
```
### Many to One relationship
```python
# the main idea here is that one course can have many course project, but one project belongs to a single course, many to one

class Project(models.Model):
	name = models.Charfield(max_length=30)
	grade = models.Charfield(max_length=30)
	course = models.ForeigKey(Course) ## important FK to user table
	
class Course(models.Model):
	name = models.Charfield(max_length=30)
	description = models.CharField(max_length=30)
```
# Many to Many Relationships
```python
"""
one course may have many learners enrolled and one student may enroll in many courses
"""

class Course(models.Model):
	name = models.Charfield(max_length=30)
	description = models.CharField(max_length=30)
	learners = models.ManyToManyField(Learner)
	
class Learner(models.Model):
	ocupation = models.Charfield(max_length=30)
	social_link = models.URLField()
```
## Intermediate table
```python

class Course(models.Model):
	name = models.Charfield(max_length=30)
	description = models.CharField(max_length=30)
	learners = models.ManyToManyField(Learner)
	through='Enrollment'
	
class Enrollment(models.Model):
	course = models.ForeignKey(...)
	learner = models.ForeignKey(...)
	date_enrolled = models.DateField()


class Learner(models.Model):
	ocupation = models.Charfield(max_length=30)
	social_link = models.URLField()
```
# multi-table inheritance
```python
#creates an implicit 1 to 1 relationship 
class User(models.Model):
	first_name = models.Charfield(max_length=30)
	last_name = models.Charfield(max_length=30)
	dob = models.CharField(max_length=30)
	
class Instructor(User):
	is_full_time = models.BooleanField()
	total_learners = moodels.IntegerField()
```
#### after having some models we can test by using the migrations script thanks to manage.py
see : [[Django Settings and Managements]]
```bash
python3 manage.py makemigrations standalone<-(appname)
```
## apply migrations to db
```bash
python manage.py migrate
```