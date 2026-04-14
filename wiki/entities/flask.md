---
title: Flask
type: entity
tags: [python, flask, web-framework, backend]
sources: [flask-notes]
created: 2026-04-14
updated: 2026-04-14
---

# Flask

Lightweight Python web framework. No ORM, no admin, no auth out of the box — bring your own. Faster to prototype than Django, more manual for production. See [[topics/python]], [[entities/django]] (comparison).

---

## Basic App

```python
from flask import Flask
app = Flask(__name__)

@app.route("/")
def hello():
    return "<b>Hello User</b>"

# Auto-run
app.run(debug=True)
```

**Start via CLI:**
```bash
export FLASK_APP=main.py
flask run
```

---

## Returning JSON

```python
from flask import Flask, jsonify
@app.route("/")
def index():
    return jsonify(message="Hello World")
```

---

## Reading Request Data

```python
from flask import request

# Query params: GET /endpoint?course=django&rating=5
course = request.args["course"]
rating = request.args.get('rating')   # .get() returns None if missing

# JSON body (POST)
person = request.json

# Form data
username = request.form['username']
```

---

## Dynamic Routes

```python
@app.delete('/data/person/<uuid:id>')
def delete_person(id):
    # id is a UUID type
    for person in data:
        if person['id'] == str(id):
            data.remove(person)
            return {"message": f"Person {id} deleted"}, 200
    return {"message": "not found"}, 404
```

Route converters: `<int:id>`, `<float:x>`, `<uuid:id>`, `<string:name>`, `<path:subpath>`

---

## Error Handling

```python
@app.errorhandler(404)
def not_found(error):
    return {"message": "API not found"}, 404

@app.errorhandler(Exception)
def handle_exception(e):
    return {"message": f"Exception: {e}"}, 500
```

---

## Templates

```python
from flask import render_template
@app.route("/")
def index():
    return render_template('index.html')
```

---

## Redirect

```python
from flask import redirect, url_for
@app.route('/admin')
def admin():
    return redirect(url_for('login'))   # by view function name
    # or: return redirect('/login')     # by path
```

---

## Configuration

```python
app.config['SECRET_KEY'] = "secret"
app.config.from_prefixed_env()            # reads FLASK_* env vars
app.config.from_file("config.json")
```

---

## Security — flask-talisman (CSP)

```python
from flask_talisman import Talisman
csp = {'default-src': "'self'"}
Talisman(app, content_security_policy=csp)
```

Adds security headers to every response. Blocks cross-origin script injection automatically.

---

## CORS

```python
from flask_cors import CORS
CORS(app, resources={"/*": {"origins": "https://your-allowed-origin.com"}})
```

> [!warning] Never use `CORS(app)` with `origins="*"` in production — it allows any origin to make credentialed requests to your API.

---

## File Structure (recommended)

```
app/
├── __init__.py      # app factory
├── routes.py
├── models.py
├── templates/
└── static/
```

> [!gap] No notes on Flask Blueprints, SQLAlchemy integration (Flask-SQLAlchemy), Flask-JWT, testing with Flask test client, or application factories. All needed for production apps.
