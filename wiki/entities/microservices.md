---
title: Microservices
type: entity
tags: [architecture, distributed-systems, deployment, backend]
sources: [twelve-factor-app-notes, microservices-notes]
created: 2026-04-13
updated: 2026-04-14
---

# Microservices

An approach to development that creates a single application composed of loosely coupled, independently deployable smaller services — each with its own tech stack and data store.

See [[concepts/twelve-factor-app]] (each microservice should be a 12-factor app), [[entities/kubernetes]] (orchestration), [[topics/sdlc]].

---

## Key Properties

- Each service owns its own data store (bounded context)
- Services communicate via APIs (HTTP/REST or message queues), not shared memory
- Independent deployment per service
- Each service typically follows the [[concepts/twelve-factor-app]] methodology

---

## Patterns

| Pattern | Description |
|---------|-------------|
| **SPA (Single Page Application)** | Loads once; updates dynamically via REST calls. Simplifies frontend; increases backend responsibility |
| **BFF (Backend for Frontend)** | Separate backend per UI type (mobile, web). Avoids one-size-fits-all API |
| **Strangler** | Gradually replace a monolith: split by functional domain, replace one domain at a time with a microservice |

---

## Anti-Patterns (What NOT to Do)

**Don't start with microservices.**
> The first rule of microservices is don't start with microservices. When the monolith's complexity negatively affects development and maintenance, then consider refactoring.

**Don't skip automation.**
Microservices without proper deployment and monitoring automation (DevOps/cloud services) creates unnecessary operational burden.

**Don't build nanoservices.**
Too fine-grained services create more complexity than benefit. Favor larger services; split only when:
- Deploying changes becomes difficult
- The shared data model becomes too complex
- Scaling requirements diverge

**Don't turn into SOA.**
SOA (Service-Oriented Architecture) has shared infrastructure and an enterprise service bus. Microservices are fine-grained with independent data storage per service. Letting a microservices project drift into SOA collapses under its own weight.

**Don't build a gateway per service.**
Use a single **API Gateway** for cross-cutting concerns: auth, throttling, routing, orchestration, analytics. One gateway, not one per service.

---

## Microservices vs SOA

| | Microservices | SOA |
|--|--------------|-----|
| Granularity | Fine-grained | Coarser |
| Data storage | Independent per service | Often shared |
| Communication | Lightweight (HTTP, queues) | Enterprise service bus |
| Scope | Single application | Enterprise-wide |

---

## Related

- [[concepts/twelve-factor-app]] — the 12 factors are a natural fit for each microservice
- [[entities/kubernetes]] — standard orchestration platform for microservices
- [[entities/docker]] — standard containerization for microservices
- [[topics/monitoring-observability]] — essential with distributed services
