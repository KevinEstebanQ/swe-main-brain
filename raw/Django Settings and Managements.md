[[Django]]
## manage.py
1. The code snippet be added to the manage.py file as the setting module of our ormtemplate project and be able to execute Django built-in commands such as migrations. Next, let's add a simple database settings to settings.py
```python
import os
import sys

if __name__ == "__main__":
    os.environ.setdefault("DJANGO_SETTINGS_MODULE", "settings")
    try:
        from django.core.management import execute_from_command_line
    except ImportError:
        try:
            import django
        except ImportError:
            raise ImportError(
                "Couldn't import Django. Are you sure it's installed and "
                "available on your PYTHONPATH environment variable? Did you "
                "forget to activate a virtual environment?"
            )
        raise
    execute_from_command_line(sys.argv)

```

## settings.py
1. The above code snippet adds `standalone` app as an installed app and adds the default database to be the pre-installed PostgreSQL we created in Step 1. You just need to update the `PASSWORD` field to be the password generated in Step 1. So far we have created a very simple Django project. Next let's add content to our `standalone` app.
```python
# PostgreSQL
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': 'postgres',
        'USER': 'postgres',
        'PASSWORD': 'Place with your password generated in Step 1',
        'HOST': 'postgres',
        'PORT': '5432',
    }
}

INSTALLED_APPS = (
    'standalone',
)

SECRET_KEY = 'SECRET KEY for this Django Project'
```


