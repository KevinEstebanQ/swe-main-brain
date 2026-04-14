---
title: Deployment Strategies
type: concept
tags: [devops, kubernetes, deployment, cicd]
sources: [kubernetes-notes]
created: 2026-04-14
updated: 2026-04-14
---

# Deployment Strategies

How to update running applications. Each strategy trades off between downtime, risk, and resource cost. See [[entities/kubernetes]], [[topics/sdlc]].

---

## Comparison

| Strategy | Downtime | Risk | Resources | Rollback |
|----------|----------|------|-----------|---------|
| Recreate | Short | High | Normal | Redeploy v1 |
| Rolling | None | Medium | Normal | Swap pods back |
| Blue/Green | None | Low | 2x | Switch traffic |
| Canary | None | Low | Slightly extra | Redirect traffic |
| A/B Testing | None | Low | Extra | Redirect traffic |
| Shadow | None | None | 2x | No users impacted |

---

## Recreate

Shut down all v1 pods simultaneously, then create v2 pods. Simplest strategy. **Short downtime** between v1 shutdown and v2 startup.

Steps: shut down all v1 → create all v2. Rollback: shut down v2, redeploy v1.

> [!note] Only use Recreate when downtime is acceptable (dev/staging) or when v1 and v2 cannot coexist.

---

## Rolling (Ramped)

Replace pods one at a time. A single v1 pod is removed and replaced with v2, repeated until all pods are v2. **No downtime** — users are served by either version during the transition.

Steps: remove one v1 pod → create one v2 pod → repeat. Rollback: reverse the process (v2 pods replaced by v1).

K8s rolling update configuration:
```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxUnavailable: 1
    maxSurge: 1
```

---

## Blue/Green

Two identical environments: **Blue** (live v1) and **Green** (new v2). Green is deployed and tested. Once verified, all traffic is switched from Blue to Green instantaneously.

Steps: clone production env → deploy v2 to Green → test Green → switch traffic. Rollback: switch traffic back to Blue.

> [!important] Requires double the infrastructure resources during the transition. Best for high-stakes deployments.

---

## Canary

New version is served to a small subset of users alongside v1. Test with real traffic. Once stable, gradually route all traffic to v2.

Steps: route small % of traffic to v2 → monitor metrics → expand to 100% if healthy. Rollback: redirect all traffic back to v1 — minimal user impact.

> [!note] Requires traffic splitting infrastructure (e.g., K8s Ingress weights, Istio, or service mesh).

---

## A/B Testing (Split Testing)

Two versions served to different user segments based on criteria (cookie, location, browser, query params). Evaluate which version performs better for business metrics.

Steps: design v2 with UI/feature variations → route target user segment to v2 → analyze engagement → promote winner. Rollback possible but may impact user experience.

> [!note] A/B testing is primarily a product/UX technique. Canary is for reliability validation; A/B is for feature comparison.

---

## Shadow

Both v1 and v2 receive all real requests, but v2 responses are **discarded** — users only see v1 responses. Lets developers test v2 with production load without any user impact.

Steps: mirror traffic to shadow deployment → monitor v2 behavior/performance → promote if stable. No rollback needed — v2 is never live.

> [!note] Highest resource cost (2x). Best for validating performance characteristics under real production load before switching.
