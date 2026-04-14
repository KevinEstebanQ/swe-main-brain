[[Django]]
## static file structure
```python
onlinecourse/
	static/
		onlinecourse/
			images/
```

# external static files
```python
STATIC_FILES = [
	your_dir1,
	your_dir2,
	....
]
```

```python
Configuration – Static files 

Django settings for static files configuration. 

In your Django settings (settings.py), define the following settings: 

 

STATIC_URL = '/static/studio/edx.org-next/'  # URL to access static files 

STATICFILES_DIRS = [os.path.join(BASE_DIR, 'static')]  # Directory to look for static files 

 

Configuration – Installed apps 

Defines a list of all the applications installed in the project. 

Add 'django.contrib.staticfiles' to your INSTALLED_APPS in settings.py: 

 

INSTALLED_APPS = [ 

    # ... 

    'django.contrib.staticfiles', 

    # ... 

] 

Configuration – App Dirs 

A configuration option used within the TEMPLATES setting. When set to TRUE, Django will look for template files within the app directories. 

Make sure the APP_DIRS setting is set to True in the TEMPLATES list. This allows Django to look for static files within the apps' directories. 

 

TEMPLATES = [ 

    { 

        # ... 

        'APP_DIRS': True, 

        # ... 

    }, 

] 

Usage – Static content 

Code to style the HTML templates and provide interactivity to web pages. 

<link href="{% static 'your_app/css/style.css' %}" rel="stylesheet"> 

<script src="{% static 'your_app/js/script.js' %}"></script> 

<img src="{% static 'your_app/img/logo.png' %}" alt="Logo"> 

Collecting static files 

When deploying your project, you need to collect all static files into a single location. 

python manage.py collectstatic 

STATIC_ROOT = os.path.join(BASE_DIR, 'staticfiles')
```
