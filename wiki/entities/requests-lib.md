---
title: Python Requests Library
type: entity
tags: [python, http, requests, api]
sources: [requests-notes]
created: 2026-04-13
updated: 2026-04-13
---

# Python Requests Library

De facto HTTP client for Python. Wraps `urllib3`. See [[topics/python]], [[entities/beautifulsoup]] (often used together for scraping).

---

## GET

```python
import requests

r = requests.get(url)

r.status_code           # 200, 404, etc.
r.headers               # response headers dict
r.headers['date']
r.request.headers       # request headers sent
r.request.body          # request body
r.text                  # response body as string
r.encoding              # 'UTF-8'
r.content               # response body as bytes
r.json()                # parse response body as JSON → dict
```

### With Query Params

```python
payload = {"name": "Joseph", "ID": "123"}
r = requests.get(url, params=payload)
# URL becomes: url?name=Joseph&ID=123
```

---

## POST

```python
payload = {"name": "kevin", "ID": 1}
r = requests.post(url, data=payload)    # form-encoded
r = requests.post(url, json=payload)    # JSON body (sets Content-Type automatically)
```

> [!important] `data=` sends form-encoded body. `json=` serializes to JSON and sets `Content-Type: application/json`. Use `json=` for REST APIs.

---

## Other Methods

```python
requests.put(url, json=payload)
requests.patch(url, json=payload)
requests.delete(url)
```

---

## Headers & Auth

```python
headers = {"Authorization": "Bearer <token>"}
r = requests.get(url, headers=headers)
```

> [!gap] No notes on sessions (`requests.Session`), retry logic, timeouts, or certificate verification. All important for production HTTP clients.
