---
title: Overview
type: overview
tags: [meta]
sources: []
created: 2026-04-13
updated: 2026-04-14
---

# swe-main-brain — Overview

A personal second brain for software engineering knowledge. This wiki accumulates and synthesizes sources on SWE topics — systems, languages, architecture, tools, and practice.

> [!note] This page is updated on every ingest that meaningfully shifts the overall picture.

---

## Current Shape

**~28 source groups ingested across 53 wiki pages.** All IBM Backend Development Professional Certificate material now integrated.

| Area | Pages | Maturity |
|------|-------|---------|
| Python language & stdlib | [[topics/python]], [[concepts/python-builtins]], [[concepts/python-generators-iterators]], [[concepts/python-io]], [[concepts/regex]], [[concepts/python-testing]] | Solid — IBM coursework + self-study |
| Python data stack | [[topics/data-python]], [[entities/numpy]], [[entities/pandas]], [[entities/matplotlib]] | Solid foundations |
| Python web frameworks | [[entities/django]], [[entities/django-orm]], [[entities/flask]], [[entities/fastapi]] | Good coverage; DRF/Celery gaps |
| Python HTTP/scraping | [[entities/requests-lib]], [[entities/beautifulsoup]], [[entities/pyodide]] | Basic to stub |
| Python database | [[entities/sqlalchemy]], [[entities/mongodb]], [[concepts/sql]], [[concepts/nosql]] | Core patterns solid |
| DS&A | [[topics/algorithms]], [[concepts/sorting-algorithms]], [[concepts/graph-algorithms]] | Full IBM coursework (Java); DP/recursion missing |
| Infrastructure | [[entities/docker]], [[entities/kubernetes]], [[entities/openshift]], [[concepts/deployment-strategies]], [[concepts/serverless]] | Good operational coverage |
| Observability | [[topics/monitoring-observability]] | Prometheus/Grafana/OTel setup covered |
| Security | [[topics/security]], [[concepts/web-security-attacks]], [[concepts/osi-model]] | DevSecOps + attack types + tools |
| SDLC & Architecture | [[topics/sdlc]], [[concepts/twelve-factor-app]], [[entities/microservices]], [[concepts/uml]] | Solid architectural foundation |
| Java & Spring | [[entities/java]], [[concepts/java-oop]], [[entities/spring]], [[concepts/spring-annotations]], [[concepts/maven]], [[concepts/spring-rest-api]] | Ecosystem, OOP, Spring Boot, REST API, exception handling, embedded servers |
| Dev tools | [[entities/git]], [[entities/linux-bash]], [[concepts/rest-api]], [[entities/bootstrap]] | Practical coverage |
| Projects | [[analyses/ibm-backend-capstone]] | IBM capstone architecture documented |

---

## Active Threads

- **Spring / Java** — ecosystem + IoC/DI + Spring Boot REST patterns now covered. Gap: Spring Data JPA, Spring Security, `@SpringBootTest`.
- **Django** — admin, auth, static files added. Gap: Django REST Framework, Celery.
- **Algorithms** — all IBM coursework integrated (sort + graph). Gap: dynamic programming, recursion, Python implementations.
- **DevOps** — K8s deployment strategies, rolling updates, OpenShift, serverless covered. Gap: CI/CD pipelines, Helm, IaC.
- **Security** — SSRF, Nmap, OpenSSL, pass, SNYK added. Gap: JWT implementation, OAuth2, penetration testing methodology.

---

## Open Questions

> [!question] How does 12-factor apply to the Django/FastAPI patterns actually used in IBM coursework? Analysis page opportunity.
> [!question] SQLAlchemy vs Django ORM vs raw SQL — when to use each? No comparison page yet.
> [!question] What's the right observability stack for a small Python backend project? Prometheus + Grafana vs OTel vs managed solution?

---

## Knowledge Gaps

> [!gap] Dynamic programming and recursion — weak area per profile. No coverage yet.
> [!gap] CI/CD pipelines (GitHub Actions, Jenkins) — referenced in SDLC and DevSecOps but no hands-on notes.
> [!gap] Spring Data JPA — entity mapping, `JpaRepository`, `@Transactional`. Spring Security — filter chain, OAuth2, JWT. Spring Boot testing — `@SpringBootTest`, `@MockBean`.
> [!gap] Kafka / message queues — referenced in event-driven architecture but not ingested.

---

## How to Use This Wiki

- Browse by topic: [[index]] → Topics section
- Look up a tool/language: [[index]] → Entities section
- Find a comparison or analysis: [[index]] → Analyses section
- See what's been done: [[log]]
