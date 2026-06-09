---
title: REST API & HTTP
type: concept
tags: [api, rest, http, web, backend]
sources: [api-notes]
created: 2026-04-14
updated: 2026-04-14
---

# REST API & HTTP

Representational State Transfer. Architectural style for building web services over HTTP. See [[entities/flask]], [[entities/fastapi]], [[entities/requests-lib]] for Python implementations; [[concepts/spring-rest-api]] for the Spring Boot / Java implementation with ResponseEntity and CRUD patterns.

---

## URL Structure

```
https://www.ibm.com/images/logo.png
  │        │              │
scheme   internet addr   route/path
```

---

## HTTP Methods

| Method | Purpose |
|--------|---------|
| GET | Retrieve data |
| POST | Send/create data |
| PUT | Update (full replace) |
| PATCH | Partial update |
| DELETE | Delete resource |

---

## HTTP Status Codes

| Range | Category | Key Codes |
|-------|----------|-----------|
| 1xx | Informational | 100 Continue |
| 2xx | Success | 200 OK, 201 Created, 202 Accepted, 204 No Content |
| 3xx | Redirection | 301 Moved Permanently, 304 Not Modified |
| 4xx | Client Error | 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 405 Method Not Allowed, 422 Unprocessable Entity |
| 5xx | Server Error | 500 Internal Server Error |

> [!note] 401 = missing/invalid credentials (who are you?). 403 = valid credentials but insufficient permissions (you can't do that).

---

## Request/Response Structure

```
Request:
  GET /index.html HTTP/1.0
  User-Agent: python-requests/2.21.0
  Accept-Encoding: gzip, deflate
  [body for POST/PUT]

Response:
  HTTP/1.0 200 OK
  Content-Type: application/json
  [body]
```

---

## Query String

Parameters appended to URL after `?`, separated by `&`:
```
GET /search?name=Joseph&ID=123
```

POST requests put parameters in the body, not the URL.

---

## REST Principles (from HTTP perspective)

1. **Stateless** — each request contains all information needed; server holds no session state
2. **Uniform interface** — standard HTTP methods, resource-based URLs
3. **Resource identification** — URLs identify resources (`/users/123`, not `/getUser?id=123`)
4. **Representations** — server returns JSON/XML/HTML representations of resources

> [!gap] No notes on: OpenAPI/Swagger spec, authentication schemes (JWT, OAuth2, API keys), rate limiting, versioning (`/v1/`, headers), or pagination patterns.
