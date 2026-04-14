---
title: Web Security Attacks
type: concept
tags: [security, xss, sql-injection, ssrf, owasp]
sources: [devsecops-notes]
created: 2026-04-14
updated: 2026-04-14
---

# Web Security Attacks

Detailed reference for the main attack types. See [[topics/security]] for the broader DevSecOps context.

---

## XSS — Cross-Site Scripting

Takes untrusted data and sends it to a browser without validation/escaping, causing arbitrary scripts to execute.

**Types:**
- **Stored** — script permanently saved in DB/server; executes for every user who views the content
- **Reflected** — script injected from server to other users via a reflected request
- **Blind** — script executes on the backend (admin panel, logging system) without the attacker seeing the output

**Defense:** Escape all user-supplied output (HTML entity encoding). Use CSP headers (`Content-Security-Policy`). See Flask's `flask-talisman` in [[entities/flask]].

---

## SQL Injection

User input is concatenated into SQL queries without sanitization.

**Types:**
- **SQL Manipulation** — modify a WHERE clause: `' OR 'a'='a` makes the condition always true
- **Code Injection** — inject an entire statement: `'; DROP TABLE Users; --` (semicolon starts new statement, `--` comments out the rest)
- **Function Call Injection** — inject calls to DB functions
- **Buffer Overflow** — overflow internal DB buffers via functions like `tz_offset`, `bfilename`

**Defense:** Always use parameterized queries / prepared statements. Never concatenate user input into SQL strings. ORMs (SQLAlchemy, Django ORM) protect you if you use them correctly — raw SQL via `.execute()` with string concatenation is still vulnerable.

```python
# VULNERABLE
query = f"SELECT * FROM users WHERE name = '{user_input}'"

# SAFE (SQLAlchemy parameterized)
db.execute(text("SELECT * FROM users WHERE name = :name"), {"name": user_input})
```

---

## SSRF — Server-Side Request Forgery

Attacker causes the server to make HTTP requests to unintended targets — often internal services that are not publicly accessible.

**Example:** An image upload feature that fetches a URL — attacker supplies `http://169.254.169.254/latest/meta-data/` (AWS metadata endpoint) to steal cloud credentials.

**Defense:** Validate and allowlist URLs before making server-side requests. Block private IP ranges in outgoing requests.

---

## CORS — Cross-Origin Resource Sharing

Not an attack itself, but misconfiguration enables attacks. Browsers block cross-origin requests by default; `Access-Control-Allow-Origin` headers control exceptions.

**Misconfiguration:** `Access-Control-Allow-Origin: *` with credentials allows any site to make authenticated requests to your API.

```python
# Flask — restrict to specific origin
CORS(app, resources={"/*": {"origins": "https://trusted-site.com"}})
```

---

> [!note] All four of these are in the OWASP Top 10. Knowing how each attack works is the prerequisite for writing defensive code — not just patching after a scan.
