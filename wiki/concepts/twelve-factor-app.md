---
title: Twelve-Factor App
type: concept
tags: [architecture, cloud-native, devops, deployment, scalability]
sources: [twelve-factor-app-notes]
created: 2026-04-13
updated: 2026-04-13
---

# Twelve-Factor App

A methodology for building scalable, maintainable, portable software-as-a-service applications. Originally formulated by Adam Wiggins at Heroku. Closely aligned with [[microservices]] and [[topics/cloud-native|cloud-native]] architecture.

The core goal: apps that can be deployed anywhere, scaled horizontally, and maintained without environment-specific tribal knowledge.

---

## The Twelve Factors

### I. Codebase
One codebase per app, tracked in version control. One-to-one relationship: one repo → one app, many deploys (staging, prod, etc.).

> [!warning] Multiple apps sharing a codebase is a violation. Extract shared code into libraries declared as dependencies (Factor II).

### II. Dependencies
Explicitly declare all dependencies via a manifest (e.g. `package.json`, `Cargo.toml`, `requirements.txt`). Never rely on system-level packages. Use dependency isolation (virtualenv, bundler, Docker image layers) so no implicit dependencies bleed in from the host.

> [!important] "An app is only as reliable as its least reliable dependency." — dependency drift is a silent failure mode.

### III. Config
Everything that varies between deploys — credentials, service URLs, feature flags — goes in **environment variables**, not in code or config files committed to version control.

> [!warning] The test: can you open-source the codebase right now without exposing credentials? If no, config is leaking into code.

Related: [[concepts/environment-variables|environment variables]], [[concepts/secrets-management|secrets management]].

### IV. Backing Services
Treat all backing services (databases, queues, caches, email, S3) as attached resources accessed via URL + credentials. No distinction between local and third-party. A local Postgres and an RDS instance are interchangeable — swapping one for the other requires only a config change, no code change.

### V. Build, Release, Run
Strictly separate three stages:
- **Build** — compile/package source + dependencies into an executable artifact
- **Release** — combine build artifact with deploy config → immutable release
- **Run** — execute the release in the target environment

> [!important] Releases are immutable. You cannot change code at runtime — roll forward with a new release. This enables reliable rollbacks.

### VI. Processes
Execute the app as **stateless, share-nothing processes**. No in-memory sessions, no local filesystem state that needs to survive a restart. All persistent data lives in a backing service (Factor IV).

> [!important] This is the prerequisite for horizontal scaling (Factor VIII). Stateful processes cannot be freely duplicated.

### VII. Port Binding
The app is self-contained and exports its service by binding to a port. No dependency on a pre-existing web server in the runtime environment. The app itself includes the HTTP server (e.g. Puma, Uvicorn, `net/http`).

### VIII. Concurrency
Scale out via the **process model**: run multiple stateless processes (Factor VI) to handle load. Different process types handle different workloads (web workers, background workers, clock processes). Horizontal scale over vertical scale.

### IX. Disposability
Processes should start fast (seconds) and shut down gracefully on SIGTERM. This enables:
- Rapid scaling up/down
- Fast deploys and config changes
- Resilience to hardware failures

> [!warning] Long startup times or non-graceful shutdown (dropping in-flight requests) violates this and makes rolling deploys unsafe.

### X. Dev/Prod Parity
Minimize the gap between development and production across three dimensions:
- **Time** — deploy frequently (hours, not weeks)
- **Personnel** — developers are involved in deployment
- **Tools** — same backing services in dev and prod (don't use SQLite locally and Postgres in prod)

> [!contradiction] Contradicts the common practice of using lightweight local substitutes. The cost of parity tooling (Docker Compose, etc.) is lower than the cost of environment-specific bugs.

### XI. Logs
Treat logs as **event streams**. The app writes to stdout/stderr unbuffered; it has no knowledge of where logs are routed. The execution environment captures, aggregates, and routes them (to files, Splunk, Datadog, etc.).

> [!important] This decouples the app from log infrastructure. The same binary works whether logs go to a terminal or a distributed log aggregator.

### XII. Admin Processes
One-off administrative tasks (DB migrations, console sessions, data cleanup scripts) run as one-off processes in the same environment and against the same release as the long-running app processes. Not ad-hoc SSH sessions against prod.

---

## Why It Matters

The 12 factors together enforce a clean separation between:
- **What the app does** (code)
- **Where it runs** (config + environment)
- **How it stores state** (backing services)

This separation is what makes apps portable (run anywhere), scalable (add processes), and operable (no snowflake environments).

---

## Related Concepts

- [[microservices]] — 12-factor is a natural fit for microservices; each service is an independent 12-factor app
- [[concepts/stateless-architecture|stateless architecture]] — Factors VI and VIII depend on this
- [[concepts/immutable-infrastructure|immutable infrastructure]] — Factor V (immutable releases) aligns with this
- [[concepts/environment-variables|environment variables]] — Factor III

> [!gap] No wiki pages yet for: stateless-architecture, immutable-infrastructure, environment-variables, cloud-native, secrets-management. Create on next relevant ingest.
