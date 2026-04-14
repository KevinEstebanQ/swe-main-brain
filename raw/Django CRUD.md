[[Django]]
```python
#Create and save a model instance to the db
course_cloud_app = Course(name='.....', desc='.....')

course_cloud_app.save()

project_orm = Project(name='.....', grade=0.2,course=course_cloud_app)

project_orm.save()

----SQL----                            --------Django----------
SELECT * FROM Course                    courses = Course.objects.all()

FILTER
Part_time = Instructors.objects.filter(is_full_time=False)

EXCLUDE

filtered_instructorts = Instructors.objects.exclude(full_time=False).filter(total_learners__gt=30000).filter(first_name__startswith='J')


-----RETRIEVE RELATED FIELDS----------------------------------------
courses = Course.objects.filter(instructors__first_name='John')
as course has a FK to instructors
	class Course(models.Model):
		instructors = models.ManyToManyField(Instructor)
		
		
-----UPDATE-------------------------------------------------------
Learner_jonh.dob = date(1985,3,17)
Learner_john.save()

#update ForeignKey
project_orm.couse = course_python
project_orm.save()

add() for manytomany fields
course_python.learners.add(learner_joe)
course_python.save()
```

## additional methods
```python
add
course.instructors.add(new_instructor)

create(**kwargs)
Enrollment.objects.create(learner=learner_john, course=cloud_cloud)

remove
course.instructors.remove(instructor1, instructor2)

clear()
course.instructors.clear()

set(objs)

course.instructors.set(new_instructors)

```