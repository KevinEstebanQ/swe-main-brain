[[Django]]
# installing deps
```bash
cd project-folder
pip install virtualenv
virtualenv djangoenv
source djangoenv/bin/activate

pip install django==n.n.n(4.2.4) psycopg2-binary==n.n.n(2.9.7)
```
## Djando standalone project structure example
![[Pasted image 20260224163511.png]]
## start a django app
```bash
$django-admin startproject mysite <---creates project structure with related files


----manage.py <-cmd interface used to interact with the django project to start server, make migrations, etc...

-----settings.py <-- settings and configs for project
-----urls.py <---routings and urls definitions for your app
```
## Create a Django app
```bash
python manage.py startapp onlinecourse

# Creates important files for the app
admin.py <- admin site
models.py<- model classes
views.py <- view functions/classes
urls.py <- url declarations and routing
apps.py <- application ocnfigurations
migrations folder <-  scripts for model migrations 
```
## including Django App to project
```python
Open mysite/settings.py
find INSTALLED_APPS settings, add : 
add a line like onlinecourse.apps.OnlinecourseConfig
```
![[Pasted image 20260225152111.png]]
## run the Django server
```bash
python manage.py runserver
```
