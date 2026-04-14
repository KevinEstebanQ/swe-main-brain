[[Python]]
## Set Up
[[Django Setup]]
## models
[[Django ORM-Models]]

## Settings and Manage.py
[[Django Settings and Managements]]
## Test.py
```python
# Django specific settings
import inspect
import os
os.environ.setdefault("DJANGO_SETTINGS_MODULE", "settings")
from django.db import connection
# Ensure settings are read
from django.core.wsgi import get_wsgi_application
application = get_wsgi_application()
# Your application specific imports
from standalone.models import Test

# Delete all data
def clean_data():
    Test.objects.all().delete()

# Test Django Model Setup
def test_setup():
    try:
        clean_data()
        test = Test(name="name")
        test.save()
        # Check test table is not empty
        assert Test.objects.count() > 0
        print("Django Model setup completed.")
    except AssertionError as exception:
        print("Django Model setup failed with error: ")
        raise(exception)
    except:
        print("Unexpected error")

test_setup()

```
## CRUD model in Django
[[Django CRUD]]

## Django ORM
[[Django ORM]]

## Django Admin
[[Django ADMIN]]
## VIEWS EXAMPLE AND EXPLANATION
[[Django views example]]
## advanced Django features
```html
CONDITIONAL STATEMENTS
{% if var1 == 1 %}
  <h1>Good Morning!</h1>
{% else %}
  <h1>Good Evening!</h1>
{% endif %}

LOOPS
{% for var1 in employee %}
  <h1>{{ var1 }}</h1>
  <p>{{ var1.dept }}</p>
{% endfor %}


LISTS AND TUPPLES
{% for num in range(1, 10) %}
   {% if num % 2 == 0 %}
   Even numbers {{ num }} ,
   {% endif %}
{% endfor %}

DICT NAVIGATION AND MANIPULATION

<ul>
{% for key, value in choices.items %}
<li> Key: {{ key }} Value: {{ value }}</li>
{% endfor %}
</ul>
```

# Django Authentication
[[Django Authentications and Authorization]]

## Django Static Files
[[Django static files]]

## Django app Deployment
[[Django deployment]]