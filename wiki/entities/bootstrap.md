---
title: Bootstrap
type: entity
tags: [bootstrap, css, frontend, django, responsive]
sources: [sdlc-notes]
created: 2026-04-14
updated: 2026-04-14
---

# Bootstrap

CSS framework for responsive, mobile-first web UI. Provides pre-built components and a grid system. Built on top of [[concepts/css-flexbox]] for layout. Commonly used with [[entities/html]] and [[entities/django]] templates.

---

## CDN Integration

```html
<!-- In <head> — CSS -->
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">

<!-- Before </body> — JS (for modals, dropdowns) -->
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.min.js"></script>
```

---

## Key Components

**Buttons:**
```html
<a href="#" class="btn btn-primary">Click Me</a>
<button class="btn btn-danger">Delete</button>
```

**Grid System (12-column):**
```html
<div class="container">
  <div class="row">
    <div class="col-md-6">Left half</div>
    <div class="col-md-6">Right half</div>
  </div>
</div>
```

**Navbar:** `navbar navbar-expand-lg navbar-dark bg-dark`  
**Cards:** `card`, `card-body`, `card-title`, `card-deck`  
**Tables:** `table table-striped table-bordered`

---

## Django Template Integration

```html
{% load static %}
<!DOCTYPE html>
<html>
<head>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body>
  {% block content %}{% endblock %}
  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.min.js"></script>
</body>
</html>
```

> [!gap] Stub — only basic integration from coursework. No notes on: Bootstrap 5 utility classes, Sass customization, or accessibility best practices.
