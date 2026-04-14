[[Django]]
# html login form Template
```html
<form action="{% url 'onlinecourse:login' %}" method="post">
	<div class="...">
	{% csrf_token %}
	<h1> Sign Up </h1>
	<hr>
	<label for="username"><b>User Name</b></label>
	<input type="text" placeholder="Enter User Name:" name="username" required>
	<label for="psw"><b>Password</b></label>
	<input type="password" placeholder="Enter Password:" name="psw" required>
	<button class"..." type="submit">login</button>
	</div>
</form>
```
## Login View
```python
def login_request(request):
    context = {}
    # Handles POST request
    if request.method == "POST":
        # Get username and password from request.POST dictionary
        username = request.POST['username']
        password = request.POST['psw']
        # Try to check if provide credential can be authenticated
        user = authenticate(username=username, password=password)
        if user is not None:
            # If user is valid, call login method to login current user
            login(request, user)
            return redirect('onlinecourse:popular_course_list')
        else:
            # If not, return to login page again
            return render(request, 'onlinecourse/user_login.html', context)
    else:
        return render(request, 'onlinecourse/user_login.html', context)
```

get sesion id stored in browser cookie
```python
sessionid = request.COOKIES.get('sessionid')
session = request.session.items()
```
#### logout view
```python
def logout_request(request):
    # Get the user object based on session id in request
    print("Log out the user `{}`".format(request.user.username))
    # Logout user in the request
    logout(request)
    # Redirect user back to course list view
    return redirect('onlinecourse:popular_course_list')
```
## user Registration Form
```python
<form action="{% url 'onlinecourse:login' %}"  method="post">
  {% csrf_token %}
  <div class="container">
    <h1>Login</h1>
    <label for="username"><b>User Name</b></label>
    <input type="text" placeholder="Enter User Name: " name="username" required>
    <label for="psw"><b>Password</b></label>
    <input type="password" placeholder="Enter Password: " name="psw" required>
    <div>
      <button class="button" type="submit">Login</button>
    </div>
  </div>
</form>
```

## Registration view
```python
def registration_request(request):
    context = {}
    # If it is a GET request, just render the registration page
    if request.method == 'GET':
        return render(request, 'onlinecourse/user_registration.html', context)
    # If it is a POST request
    elif request.method == 'POST':
        username = request.POST['username']
        password = request.POST['psw']
        first_name = request.POST['firstname']
        last_name = request.POST['lastname']
        user_exist = False
       
        user_exist = False
        try:
            # Check if user already exists
            User.objects.get(username=username)
            user_exist = True
        except:
            # If not, simply log this is a new user
            logger.debug("{} is new user".format(username))
        # If it is a new user
        if not user_exist:
            # Create user in auth_user table
            user = User.objects.create_user(username=username, first_name=first_name, last_name=last_name,
                                            password=password)
            login(user)
            
            return redirect("onlinecourse:popular_course_list")
        else:
            return render(request, 'onlinecourse/user_registration.html', context)
```

## check for authentication
1. In the template, the `user` object will be queried by Django automatically for you based on the `session_id` created after login, and it will be available to both templates and views.
```html
{% if user.is_authenticated %} <p>Username: {{user.username}}, First name: {{user.first_name}}, Last name: {{user.last_name}} </p> {% endif %}
```
## check auth in view
```python
if request.user.is_authenticated:
```
## example template logout
```html
{% if user.is_authenticated %}
<div class="rightalign">
       <div class="dropdown">
           <button class="dropbtn">{{user.first_name}}</button>
           <div class="dropdown-content">
                <a href="{% url 'onlinecourse:logout' %}">Logout</a>
           </div>
       </div>
</div>
{% endif %}
```