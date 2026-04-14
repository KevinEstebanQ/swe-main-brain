---
title: IBM Backend Development Capstone
type: analysis
tags: [project, ibm, flask, django, mongodb, kubernetes, fastapi]
sources: [capstone project.md]
created: 2026-04-14
updated: 2026-04-14
---

# IBM Backend Development Capstone

Multi-service backend project built as the IBM Backend Development Professional Certificate capstone. Three microservices, each a separate GitHub repo, ultimately deployed to Kubernetes.

---

## Architecture

Three services communicating via REST:
1. **Pictures service** — Flask + Python, image data CRUD (GitHub: `Back-End-Development-Pictures`)
2. **Songs service** — Flask + Python, song library CRUD with MongoDB (GitHub: `Back-End-Development-Songs`)
3. **Django Capstone** — Django app integrating the above services via HTTP calls

Final deployment: all three containerized and deployed to Kubernetes via `kubectl apply -f deployment.yml`.

---

## API Endpoints Implemented (per service)

**Pictures:**
- `GET /health` — health check
- `GET /count` — item count
- `GET /pictures` — list all
- `GET /pictures/<id>` — get by ID
- `POST /pictures` — create (reject duplicates)
- `PUT /pictures/<id>` — update
- `DELETE /pictures/<id>` — delete

**Songs (MongoDB-backed):**
- `GET /health`, `GET /count`, `GET /song`, `GET /song/<id>`
- `POST /song`, `PUT /song/<id>`, `DELETE /song/<id>`

---

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Web framework | Flask (services), Django (capstone) |
| Database | MongoDB Atlas (songs), in-memory (pictures) |
| Testing | pytest |
| Containerization | Docker |
| Orchestration | Kubernetes (kubectl) |
| CI workflow | Manual via IBM Cloud IDE (Theia) |

---

## Key Patterns Used

- `json_util.dumps()` for MongoDB BSON → JSON serialization
- `@login_required` in Django views
- `python manage.py migrate` for Django ORM setup
- `kubectl apply -f deployment.yml` for K8s deployment
- Pytest test-driven development — each exercise adds a passing test

---

> [!note] This was an IBM Cloud lab environment project. Credentials (MongoDB connection string, GitHub token) in raw notes are expired/environment-specific.
