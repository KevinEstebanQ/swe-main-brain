---
title: OpenShift
type: entity
tags: [openshift, kubernetes, devops, container, enterprise]
sources: [kubernetes-notes]
created: 2026-04-14
updated: 2026-04-14
---

# OpenShift

Enterprise-ready Kubernetes container platform by Red Hat. Built on top of Kubernetes for an open hybrid cloud strategy. `oc` CLI includes a copy of `kubectl` — all kubectl commands work with `oc`. See [[entities/kubernetes]].

---

## BuildConfig

Defines how to build a container image from source. Configures build inputs (source code location, Dockerfile, strategy) and outputs (image registry destination).

---

## Build Triggers

Automatically initiate builds in response to events.

| Trigger Type | When it fires |
|-------------|---------------|
| **Webhook** | HTTP POST from external system (e.g., GitHub push/PR merge) |
| **Image Change** | New version of a dependency/base image becomes available |
| **Configuration Change** | A BuildConfig resource is created or modified |

**Webhook:** Sets up an endpoint in OpenShift. GitHub sends a POST on push/merge → triggers build → latest code is built and deployed automatically.

**Image Change:** Monitors a specified container image (e.g., Node.js base). When updated, initiates a rebuild incorporating the new base image. Useful for security patches.

**Configuration Change:** Monitors BuildConfig resources. Any create/update triggers a new build immediately.

---

## OpenShift CLI (`oc`)

| Command | Description |
|---------|-------------|
| `oc get` | Display a resource |
| `oc project` | Switch to a different project (namespace) |
| `oc version` | Display version information |
| `oc apply -f file.yaml` | Apply config (same as kubectl) |
| `oc create` | Create resource |
| `oc delete` | Delete resource |

> [!note] All `kubectl` commands also work with `oc`. OpenShift adds project/namespace management, built-in CI/CD via BuildConfig, and integrated image registry.

---

> [!gap] Stub — only IBM coursework coverage. No notes on: Routes (OpenShift Ingress), ImageStreams, Source-to-Image (S2I) builds, DeploymentConfig vs Deployment, or RBAC in OpenShift.
