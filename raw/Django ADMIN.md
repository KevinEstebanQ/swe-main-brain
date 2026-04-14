[[Django]]
## Django admin
```bash
python manage.py createsuperuser
```
# Register models to admin site
```python
in onlinecourse/admin.py
from django.contrib import admin
from .models impor Course, Instructor

admin.site.register(Course)
admin.site.register(Instructor)
```
# manage admin form
```python
class CourseAdmin(admin.ModelAdmin):
	fields = ['pub_date', 'name', 'description']
admin.site.register(Course, CourseAdmin)
```
## create a stack of related objects
1. for updating objects multiple at a time
```python
class LessonInline(admin.StackedInline):
	model = Lesson
	extra = 5
	
class CourseAdmin(admin.ModelAdmin):
	inlines = [LessonInline]
```
## Customize the change list
```python
class CourseAdmin(admin.ModelAdmin):
	list_display = ['name', 'pub_date'] ##what to show
	
	search_fields = ['name'] #search by
	list_filter = ['pub_date']  # enable filter by 
	
	
#afterwards we add to the register side
admin.site.register(Course, CourseAdmin)
admin.site.register(Instructor)
```

2. then we configure view url
```python
inside onlinecourse/urls.py
from django.urls import path
from . import views

urlpatters = [
		path(route='', view=views.course_list, name='course_list')
]
```
next point the root URLconf file of onlinecourse app to the projects root URLconf file So, when Django receives any URLs with the suffix onlinecourse/, it will try to match any URLs in the onlinecourse.urls.py file.
```python
inside mysite/urls.py
from django.contrib import admin
from django.urls import include, path

urlpatterns = [
		path('admin/', admin.site.urls),
		path('onlinecourse/', inlcude('onlinecourse.urls'))
]

once django receives a call with suffix onlinecourse/ it will try to match any url in onlinecourse.urls.py file 
```
