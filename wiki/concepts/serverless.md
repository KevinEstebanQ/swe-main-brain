---
title: Serverless
type: concept
tags: [serverless, cloud, devops, faas]
sources: [kubernetes-notes]
created: 2026-04-14
updated: 2026-04-14
---

# Serverless

Architecture model where applications run without managing servers. Cloud providers handle infrastructure, scaling, and availability — developers focus on business logic. See [[topics/sdlc]], [[entities/kubernetes]].

---

## Core Idea

- No server management — provisioning, patching, scaling handled by cloud provider
- Code runs in stateless, event-triggered functions (FaaS — Function as a Service)
- Pay per execution, not per idle server
- Auto-scales to zero when no traffic; scales up on demand

---

## Use Cases

- Event-driven workloads (webhook handlers, file processing)
- Scheduled jobs (cron-like tasks)
- API backends with variable traffic
- Data pipeline triggers

---

## Common Platforms

| Provider | Service |
|---------|---------|
| AWS | Lambda |
| Google Cloud | Cloud Functions |
| Azure | Azure Functions |
| IBM Cloud | IBM Cloud Functions (OpenWhisk) |

---

## Trade-offs

| Pro | Con |
|-----|-----|
| No infrastructure management | Cold start latency |
| Auto-scaling | Limited execution duration |
| Pay-per-use | Vendor lock-in |
| Fast deployment | Difficult to debug/test locally |

> [!gap] Stub — only a brief conceptual note from IBM coursework. No coverage of: Lambda function code, API Gateway integration, serverless frameworks (Serverless Framework, SAM, Chalice), or cold start mitigation strategies.
