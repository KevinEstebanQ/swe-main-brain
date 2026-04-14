[[Python]]
## Default Route
 ```python
 from flask import Flask
 
 app = Flask(__name__)
 
 @app.route("/")
 def hello_user():
	 return <b>Hello User</b>
 ```
 

## run the App
in CLI
```bash
$: export FLASK_APP=main.py <---or app name of flask api
$: flask run
```

## JSONIFY
```python
 
 from flask import Flask, jsonify
 
 app = Flask(__name__)
 
 @app.route("/")
 def index():
	 return jsonify(message="Hello World")
```

## Requests
```python
from flask import Flask, requests
 
 app = Flask(__name__)
 
 ------ url = http://localhost:5000?course=capstone&rating=10------
 @app.route("/")
 def index():
	 course = request.args["course"] <
	 rating = requests.args.get('rating')
	 return jsonify(message="Hello World")
```

## Dynamic routes
```python 3

@app.delete('/data/person/<uuid:id>')
def delete_person_by_uuid(id):
    for person in data:
        if person['id'] == str(id):
            data.remove(person)
            return ({"message":f"Person wit ID {id} Deleted"}, 200)

    return ({"message": "person not found"},404)
```

![[Pasted image 20260406142620.png]]

## error handling
```python
@app.errorhandler(404)

def api_not_found(error):

    return {"message": "API not found"}, 404

  

@app.errorhandler(Exception)

def handle_exception(e):

    return ({"message":f"an exception has occurred: {e}"})

  

@app.route('/test500')

def test500():

    raise Exception("Forced exception thrown for testing")
```

## parsing json from request
```python
@app.post('/data/person')
def post_new_person():
    person = request.json
    if not person:
        return ({"message": "Invalid Input Parameter"}, 422)
    try:
        data.append(person)
    except NameError:
        return ({"message": "Data Not found"}, 500)
    return ({"message": f"added new person, id{person['id']} to data"}, 201)
```

# Rendering pages
```python
@app.route("/")
def render_index_page():
    return render_template('index.html')
```
# Form Data access
```python
# form example
<form method="POST" action="/login">
    <input type="text" name="username">
    <input type="password" name="password">
    <input type="submit" value="Submit">
</form>

# Access form data
@app.route('/login', methods=['POST'])
def login():
    username = request.form['username']
    password = request.form['password']
    # process login here
```

# Redirection
```python
from flask import redirect
@app.route('/admin')
def admin():
    return redirect('/login')
 OR
 
 from flask import url_for
@app.route('/admin')
def admin():
    return redirect(url_for('login'))
@app.route('/login')
def login():
    return "<Login Page>"
```


# Auto Run
```python
# app < -instance of flask class
app.run(debug=True)
```


# Security improvement to flask app
```python
from flask import Flask
from flask_talisman import Talisman

app = Flask(__name__)

#content security policy
csp = {
	'default-src': '\'self\''
	}
	
talisman(app, content_security_policy=csp)

@app.route('/', methods=['GET'])
def index():
	"""Base URL for our service"""
	return app.send_static_file("index.html")
```
* These two simple lines have made this application more secure by adding security headers to every response. If someone attempts a script injection attack that tries to load content from outside of the original Web site, it will be blocked by the security policy without you having to do anything more.
## loading app configurations
1. Flask provides a config obj that acts like a dictionary
```python
app.conig['SECRET_KEY'] = "random-secret-key"

# From Enviroment variable
app.comfig["VARIABLE_NAME"]
app.config.from_prefixed_env()

#Configure from python file
app.config.from_file("pathtoconfigfile")
```

## Possible and clean file structure
![[Pasted image 20260406134317.png]]


## Request OBJ
### Common request Attributes
1. server, headers, URL, acces_route, full_path, is-Secure, is_Json, cookies
2. Header Data: Cache-Control, Accept, Accept-Encoding, User-Agent, Acept-Language, Host

## Response OBJ Attributes
1. status_code, headers, content_type,content_length, content_encoding, mimetype, expires
2.  common methdos: set_cookien, delete_cookie


## CORS
[[CORS]]



