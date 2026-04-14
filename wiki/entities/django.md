---
title: Django
type: entity
tags: [python, django, web-framework, backend, mvc]
sources: [django-notes]
created: 2026-04-14
updated: 2026-04-14
---


# Django

Full-stack Python web framework. Follows MTV (Model-Template-View) — equivalent to MVC. Heavy on conventions, includes ORM, admin site, auth, migrations out of the box. See [[topics/python]], [[entities/django-orm]].

---

## Setup

```bash
pip install virtualenv
virtualenv djangoenv
source djangoenv/bin/activate
pip install django==4.2.4 psycopg2-binary==2.9.7

django-admin startproject mysite       # creates project skeleton
python manage.py startapp onlinecourse # creates app inside project
python manage.py runserver             # dev server at 127.0.0.1:8000
```

**Register app in `mysite/settings.py`:**
```python
INSTALLED_APPS = [
    ...
    'onlinecourse.apps.OnlinecourseConfig',
]
```

**Key project files:**
- `manage.py` — CLI for migrations, server, shell, tests
- `settings.py` — all config (DB, installed apps, static files, auth)
- `urls.py` (project-level) — root URL routing
- Per-app: `models.py`, `views.py`, `urls.py`, `admin.py`, `migrations/`

---

## Views

### Function-based
```python
from django.http import HttpResponse
from .models import Course

def course_view(request):
    if request.method == 'GET':
        course = Course.objects.get(pk=1)
        return HttpResponse(f"<html><body>{course.name}</body></html>")
```

### Class-based
```python
from django.views import View

class CourseView(View):
    def get(self, request):
        course = Course.objects.get(pk=1)
        return HttpResponse(course.name)

# urls.py
path('course/', views.CourseView.as_view(), name='course')
```

### Generic Views (preferred for CRUD)
```python
from django.views import generic

class CourseListView(generic.ListView):
    template_name = 'onlinecourse/course_list.html'
    context_object_name = 'course_list'
    def get_queryset(self):
        return Course.objects.order_by('-total_enrollment')[:10]

class CourseDetailsView(generic.DetailView):
    model = Course
    template_name = 'onlinecourse/course_detail.html'
```

Generic view types: `ListView`, `DetailView`, `CreateView`, `UpdateView`, `DeleteView`.

---

## URL Routing

```python
# app urls.py
from django.urls import path
from . import views

app_name = 'onlinecourse'
urlpatterns = [
    path('', views.CourseListView.as_view(), name='popular_course_list'),
    path('course/<int:pk>/', views.CourseDetailsView.as_view(), name='course_details'),
    path('course/<int:pk>/enroll/', views.EnrollView.as_view(), name='enroll'),
]
```

URL kwargs arrive in the view as `kwargs.get('pk')`.

---

## Templates (Jinja-like syntax)

```html
{% load static %}
<link rel="stylesheet" href="{% static 'onlinecourse_list.css' %}">

{% if course_list %}
  {% for course in course_list %}
    <h1>{{ course.name }}</h1>
  {% endfor %}
{% else %}
  <p>No courses available.</p>
{% endif %}

{# Form with CSRF token #}
<form action="{% url 'onlinecourse:enroll' course.id %}" method="post">
    {% csrf_token %}
    <input type="submit" value="Enroll">
</form>
```

---

## Django Test Setup (standalone)

```python
import os
os.environ.setdefault("DJANGO_SETTINGS_MODULE", "settings")
from django.core.wsgi import get_wsgi_application
application = get_wsgi_application()
# Now import models and test
from standalone.models import Test
```

---

## Security: @login_required

```python
from django.contrib.auth.decorators import login_required

@login_required
def protected_view(request):
    ...
```

---

---

## Django Admin

```bash
python manage.py createsuperuser   # create admin user
```

Register models in `app/admin.py`:
```python
from django.contrib import admin
from .models import Course, Instructor

# Simple registration
admin.site.register(Course)
admin.site.register(Instructor)

# Custom admin with field control
class CourseAdmin(admin.ModelAdmin):
    fields = ['pub_date', 'name', 'description']   # edit form field order
    list_display = ['name', 'pub_date']             # list view columns
    search_fields = ['name']                        # search box
    list_filter = ['pub_date']                      # sidebar filter

admin.site.register(Course, CourseAdmin)
```

**Inline related objects** (edit multiple at once):
```python
class LessonInline(admin.StackedInline):
    model = Lesson
    extra = 5   # number of blank forms shown

class CourseAdmin(admin.ModelAdmin):
    inlines = [LessonInline]
```

---

## Authentication & Authorization

Django provides built-in user auth — no library needed.

**Login view:**
```python
from django.contrib.auth import authenticate, login, logout
from django.shortcuts import redirect, render

def login_request(request):
    context = {}
    if request.method == "POST":
        user = authenticate(username=request.POST['username'],
                            password=request.POST['psw'])
        if user is not None:
            login(request, user)
            return redirect('onlinecourse:popular_course_list')
    return render(request, 'onlinecourse/user_login.html', context)
```

**Logout view:**
```python
def logout_request(request):
    logout(request)
    return redirect('onlinecourse:popular_course_list')
```

**Registration view:**
```python
def registration_request(request):
    if request.method == 'POST':
        username = request.POST['username']
        try:
            User.objects.get(username=username)
            # user exists — re-render form
        except:
            user = User.objects.create_user(
                username=username,
                password=request.POST['psw'],
                first_name=request.POST['firstname'],
                last_name=request.POST['lastname']
            )
            login(request, user)
            return redirect("onlinecourse:popular_course_list")
```

**Check auth in templates:**
```html
{% if user.is_authenticated %}
  <p>{{ user.first_name }}</p>
  <a href="{% url 'onlinecourse:logout' %}">Logout</a>
{% endif %}
```

**Login form must include CSRF token:**
```html
<form action="{% url 'onlinecourse:login' %}" method="post">
  {% csrf_token %}
  <input type="text" name="username" required>
  <input type="password" name="psw" required>
  <button type="submit">Login</button>
</form>
```

Session ID is stored in browser cookie. Access in view:
```python
sessionid = request.COOKIES.get('sessionid')
if request.user.is_authenticated:
    ...
```

---

## Static Files

**Directory structure:**
```
app/static/app/images/
app/static/app/css/
app/static/app/js/
```

**`settings.py` config:**
```python
STATIC_URL = '/static/'
STATICFILES_DIRS = [os.path.join(BASE_DIR, 'static')]
STATIC_ROOT = os.path.join(BASE_DIR, 'staticfiles')   # collectstatic destination

INSTALLED_APPS = [
    ...
    'django.contrib.staticfiles',
]

TEMPLATES = [{'APP_DIRS': True, ...}]   # lets Django find per-app static files
```

**Reference in templates:**
```html
{% load static %}
<link href="{% static 'app/css/style.css' %}" rel="stylesheet">
<script src="{% static 'app/js/script.js' %}"></script>
<img src="{% static 'app/img/logo.png' %}">
```

**Collect for deployment:**
```bash
python manage.py collectstatic   # copies all static files into STATIC_ROOT
```

---

## Settings — PostgreSQL

```python
# settings.py
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': 'postgres',
        'USER': 'postgres',
        'PASSWORD': 'your_password',
        'HOST': 'postgres',
        'PORT': '5432',
    }
}

SECRET_KEY = 'your-secret-key'
```

> [!important] Never commit `SECRET_KEY` or DB passwords to source control. Use environment variables or `.env` files (Factor III of [[concepts/twelve-factor-app]]).

---

> [!gap] No notes on: Django REST Framework (DRF) for API development, Celery for async tasks, django-allauth for social auth, or production deployment with Gunicorn/nginx.
