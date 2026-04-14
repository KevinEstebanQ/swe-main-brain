requirements ->
templates: course_detail.html, course_list.html
[[Django]]
## views, class based and their URLS
1. gets a get request, loads 10 courses based on enrollments, renders html with context
```python
class CourseListView(View):

    def get(self, request):

        context = {}

        course_list = Course.objects.order_by("-total_enrollment")[:10]

        context['course_list'] = course_list

        return render(request, 'onlinecourse/course_list.html', context)
```
#url 
```python
path(route='', view=views.CourseListView.as_view(), name='popular_course_list'),
```

#view
when enroll is clicked we send a form to onlinecourse:enroll with course.id
1. here the enroll is asking for kwargs, from the url handling this request we see we are expecting <int:pk>,
2. ```python
   path(route='course/<int:pk>/enroll/', view=views.EnrollView.as_view(), name='enroll')
   ```
3. so when the enroll is called via the form
```
<form action="{% url 'onlinecourse:enroll' course.id %}" method="post">
```
we save course.id = 1, as kwargs = {pk: 1} and send the post request to EnrollView
```python
class EnrollView(View):
    def post(self, request, *args, **kwargs):
        course_id = kwargs.get('pk')
        course = get_object_or_404(Course, pk=course_id)
        # Increase total enrollment by 1
        course.total_enrollment += 1
        course.save()
        return HttpResponseRedirect(reverse(viewname='onlinecourse:course_details', args=(course.id,)))
```
here we can see the response loads onlinecourse:course_details, so we need to handle said redirect.
we add a new class and path to handle
1. here we handle the get from EnrollView, the path in URL has the expects an int kwarg and names it pk.
#url 
```python
 path(route='course/<int:pk>/', view=views.CourseDetailsView.as_view(), name='course_details')
```
this class view then handles the redirect and pk kwarg and renders with context[p[]]
```python
class CourseDetailsView(View):

    # Handles get request
    def get(self, request, *args, **kwargs):
        context = {}
        # We get URL parameter pk from keyword argument list as course_id
        course_id = kwargs.get('pk')
        try:
            course = Course.objects.get(pk=course_id)
            context['course'] = course
            return render(request, 'onlinecourse/course_detail.html', context)
        except Course.DoesNotExist:
            raise Http404("No course matches the given id.")
```

# Django view
1. Web request is captured but our django python view and sends a string, JOSN, XML, HTML, Error 
2. Onlinecourse/views.py
```python
from django.http import HttpResponse
from .models import Course
	
def course_function_view(request):
	if request.method == 'GET':
		course = Course.object.get(pk=1)
			template = "<html>" \ 
				"<body>the Frist course we created is  `%s. `" \
				"</body>" \ 
				"</html>" % course.name
		return HttpResponse(content=template)
	else: 
		return HttpResponse(content="Request Processed")
		
```

## Django class based view
```python
from django.views import View

class CourseView(View):
	def get(self, request):
		course = Course.objects.get(pk=1)
		template = ......
		return HttpResponse(content=template)
		
		
on URL.py
urlpatterns = [path(route='course', view=views.CourseView.as_view(), name='course')]
```

## Rendering HTMl template with context from view
in a folder named onlinecourse/templates/onlinecourse we may have a course_list.html file 
```html
<head>
	{% load static %} // dynamically builds the path for the sheet
	<link rel="stylesheet"
		 type"text/css" href="{% static 'onlinecourse_list.css'%}">
</head>

<body class="course-body">
	{% if course_list %} <!---course_list is a var from the context dict-->
		<ul>
			{% for course in course_list %}
				<h1>{{ course.name }}</h1>
				......
			{% endfor %}
		</ul>	
	{% else %}
		<p>No course are available.</p>
	{% endif %}
<body/>
```

```python
def index(request):
	courses = Course.objects.all()
	context = {
	##CONTEXT FOR TEMPLATE!!!
		'course_list': courses
	}
	return render(request, 'onlinecourse/course_list.html', context)
```
#### inside the html we can also add a form to ask for post information
```html
<form action="{% url 'onlinecourse:enroll' course.id %}" method="post">
	{% csrf_token %} <!-- Cross site request forgery token -->
	<input type="submit" value="Enroll">
</form>
```
1. creates a form that sends course.id to enroll view in onlinecourse views as a post
to handle we write a view in views.py inside of our onlinecourse NOT PROJECT
```python
def enroll(request, course_id):
    # If request method is POST
    if request.method == 'POST':
        # First try to read the course object
        # If could be found, raise a 404 exception
        course = get_object_or_404(Course, pk=course_id)
        # Increase the enrollment by 1
        course.total_enrollment += 1
        course.save()
        # Return a HTTP response redirecting user to course list view
        return HttpResponseRedirect
			        (reverse(viewname='onlinecourse:popular_course_list'))
			        
#can also have arguments
return HttpResponseRedirect
			        (reverse(viewname='onlinecourse:popular_course_list'), args=(course_id))

```


## Generic View
```python
from django.views import generic, View
# Note that CourseListView is subclassing from generic.ListView instead of View
# so that it can use attributes and override methods from ListView such as get_queryset()
class CourseListView(generic.ListView):
    template_name = 'onlinecourse/course_list.html'
    context_object_name = 'course_list'

    # Override get_queryset() to provide list of objects
    def get_queryset(self):
       courses = Course.objects.order_by('-total_enrollment')[:10]
       return courses
```
1. Here, we just need to specify the `template` and `context_object_name` and override the `def get_queryset(self)` method to query a course list. The method's return, i.e., the obtained course list will be append into the context called `course_list` automatically.
```python
# Note that CourseDetailsView is now subclassing DetailView 
class CourseDetailsView(generic.DetailView):
    model = Course
    template_name = 'onlinecourse/course_detail.html'
```
The `CourseDetailsView` is even simpler to use as we just need to specify the `model` to be `Course` and `template_name` to be `onlinecourse/course_detail.html`.

## Views snippets
```python

---------------------------------------------------------------------
ListView: 

Displays a list of objects. 

class MyListView(ListView): 

    model = MyModel 

    template_name = 'my_template.html' 

    context_object_name = 'object_list'  # default: object_list 
    
---------------------------------------------------------------------
DetailView 

Displays details of a single object. 

class MyDetailView(DetailView): 

    model = MyModel 

    template_name = 'my_template.html' 

    context_object_name = 'object'  # default: object 

    pk_url_kwarg = 'my_model_id'  # default: pk 
---------------------------------------------------------------------
CreateView 

Displays a form to create a new object. 

class MyCreateView(CreateView): 

    model = MyModel 

    template_name = 'my_template.html' 

    fields = '__all__'  # or specify a list of fields 
---------------------------------------------------------------------
UpdateView 

Displays a form to update an existing object. 

class MyUpdateView(UpdateView): 

    model = MyModel 

    template_name = 'my_template.html' 

    fields = '__all__'  # or specify a list of fields 

    pk_url_kwarg = 'my_model_id'  # default: pk 
---------------------------------------------------------------------
DeleteView 

Displays a confirmation page to delete an object. 

class MyDeleteView(DeleteView): 

    model = MyModel 

    template_name = 'my_template.html' 

    success_url = '/success-url/' 

    pk_url_kwarg = 'my_model_id'  # default: pk 
---------------------------------------------------------------------
Basic View Function 

Function-based view that returns “Hello, World!” 

 

From Django.http import HttpResponse 

def my_view(request): 

    # Your view logic here 

    return HttpResponse("Hello, World!") 
---------------------------------------------------------------------
Render a Template 

Function-based view to render a template with context. 

 

From django.shortcuts import render 

def my_template_view(request): 

    context = {'variable': value} 

    return render(request, 'my_template.html', context) 
---------------------------------------------------------------------
Redirect to a URL 

Function-based view to redirect to a specific URL. 

 

From django.shortcuts import redirect 

def my_redirect_view(request): 

    return redirect('url_name_or_path') 
---------------------------------------------------------------------
Handle a Form Submission 

Function-based view to handle form submission. 

 

From django.shortcuts import render 

def my_form_view(request): 

    if request.method == 'POST': 

        # Process the form data here 

    else: 

        # Display the form 

    return render(request, 'my_form_template.html', context) 
---------------------------------------------------------------------
Handle URL Parameters 

Function-based view that accesses URL parameters. 

def my_param_view(request, param): 

    # Access the 'param' value from the URL 
---------------------------------------------------------------------
Protecting Views (Restrict Access) using @login_required Decorator 

Function-based view protected with login_required decorator. 

 

From django.contrib.auth.decorators import login_required 

@login_required 

def my_protected_view(request): 

    # Your view logic here 

 
```