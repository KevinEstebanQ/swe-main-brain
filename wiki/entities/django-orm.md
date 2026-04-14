---
title: Django ORM
type: entity
tags: [python, django, orm, database]
sources: [django-notes]
created: 2026-04-14
updated: 2026-04-14
---

# Django ORM

Django's built-in ORM. Models map to DB tables; relationships are declared as field types. See [[entities/django]], [[entities/sqlalchemy]] (comparison), [[topics/python]].

---

## Defining Models

```python
from django.db import models

class Course(models.Model):
    name        = models.CharField(max_length=100)
    description = models.TextField()
    created_at  = models.DateField()
    total_enrollment = models.IntegerField(default=0)
```

Django auto-generates an `id` primary key unless you declare one.

**Common field types:** `CharField`, `TextField`, `IntegerField`, `BooleanField`, `DateField`, `URLField`, `FloatField`, `ForeignKey`, `OneToOneField`, `ManyToManyField`

---

## Relationships

### One-to-One
```python
class Instructor(models.Model):
    user = models.OneToOneField(User, on_delete=models.CASCADE)
    is_full_time = models.BooleanField()
```

### Many-to-One (ForeignKey)
```python
class Project(models.Model):
    course = models.ForeignKey(Course, on_delete=models.CASCADE)
    name   = models.CharField(max_length=30)
```

### Many-to-Many
```python
class Course(models.Model):
    learners = models.ManyToManyField(Learner)
```

### Many-to-Many with Intermediate Table
```python
class Course(models.Model):
    learners = models.ManyToManyField(Learner, through='Enrollment')

class Enrollment(models.Model):
    course  = models.ForeignKey(Course, on_delete=models.CASCADE)
    learner = models.ForeignKey(Learner, on_delete=models.CASCADE)
    date_enrolled = models.DateField()
```

### Multi-table Inheritance
```python
class User(models.Model):
    first_name = models.CharField(max_length=30)

class Instructor(User):   # implicit OneToOne to User
    is_full_time = models.BooleanField()
```

---

## Migrations

```bash
python manage.py makemigrations appname   # generate migration scripts
python manage.py migrate                  # apply to DB
```

---

## QuerySet API

```python
# All
Course.objects.all()

# Filter / Exclude
Course.objects.filter(name="Python")
Course.objects.filter(total_enrollment__gt=100)
Course.objects.exclude(is_full_time=False).filter(total_enrollment__gt=30000)

# Get single (raises exception if 0 or >1 results)
Course.objects.get(pk=1)

# Order / Limit
Course.objects.order_by('-total_enrollment')[:10]
Course.objects.order_by('field')     # ASC
Course.objects.order_by('-field')    # DESC
```

**Lookup suffixes:** `__gt`, `__lt`, `__gte`, `__lte`, `__exact`, `__iexact`, `__contains`, `__startswith`, `__endswith`, `__in`, `__isnull`

---

## Aggregation

```python
from django.db.models import Sum, Avg, Max, Min, Count

MyModel.objects.aggregate(Sum('field'))
MyModel.objects.count()
```

---

## CRUD

```python
# Create
obj = Course(name='Django 101', description='...')
obj.save()
# Or:
Enrollment.objects.create(learner=learner_john, course=course)

# Update
obj.name = "New Name"
obj.save()

# Delete
obj.delete()
```

---

## Related Objects

```python
# Forward (ForeignKey field)
project.course

# Reverse (from the "one" side)
course.project_set.all()

# ManyToMany
course.learners.all()
course.learners.add(learner)
course.learners.remove(learner1, learner2)
course.learners.clear()
course.learners.set(new_learners_queryset)

# Cross-model filter via relationship
Course.objects.filter(instructors__first_name='John')
```

---

## Join Strategies

```python
MyModel.objects.select_related('related_model')    # INNER JOIN (FK/OneToOne)
MyModel.objects.prefetch_related('related_model')  # separate query (M2M/reverse FK)
```

> [!important] `select_related` hits the DB once with a JOIN — good for FK/OneToOne. `prefetch_related` does a second query then joins in Python — good for M2M or reverse FK where the JOIN would produce too many rows.
