---
title: SDLC & Software Engineering
type: topic
tags: [sdlc, software-engineering, architecture, agile, documentation, uml]
sources: [sdlc-notes]
created: 2026-04-14
updated: 2026-04-14
---

# SDLC & Software Engineering

See [[entities/git]], [[topics/security]] (DevSecOps), [[entities/microservices]], [[concepts/twelve-factor-app]].

---

## SDLC Phases

1. **Planning** — gather, analyze, document, and prioritize requirements. Produce an SRS (Software Requirements Specification). Involves prototyping, risk identification, QA planning.
2. **Design** — transform SRS into architecture. Produce SDD (Software Design Document) and architectural diagrams. Structural (modules, cohesion, coupling) + behavioral (UML) models.
3. **Development** — implement architecture. Assign coding tasks per design doc.
4. **Testing** — verify against SRS requirements. Report, track, and fix bugs.
5. **Deployment** — release to UAT (User Acceptance Testing) env. After customer sign-off → production.
6. **Maintenance** — bug fixes, requirement changes, code enhancements, UI issues.

---

## Development Methodologies

| Method | Key Trait |
|--------|-----------|
| **Waterfall** | Sequential — each phase's output is next phase's input |
| **V-Shape** | Sequential; each dev phase has a parallel testing phase |
| **Agile** | Iterative sprints (4-5 weeks); unit testing each sprint; stakeholder demo → feedback loop |

---

## Software Versioning

`MAJOR.MINOR.PATCH.BUILD`
- Major — significant breaking change
- Minor — backward-compatible new features
- Patch — bug fixes
- Build — internal build number

---

## Release Types

- **Alpha** — early release shown to stakeholders, not feature-complete
- **Beta** — limited external release for testing; should meet all requirements
- **GA (General Availability)** — production release

---

## Software Architecture

**Cohesion** — same-purpose components grouped together  
**Loose coupling** — changes in one component group don't affect others

**Architectural patterns:** monolith, microservices, SOA, event-driven, client-server, three-tier, peer-to-peer. See [[entities/microservices]].

**Software stacks:**
| Stack | Components |
|-------|-----------|
| LAMP | Linux, Apache, MySQL, PHP |
| MEAN | MongoDB, Express.js, Angular.js, Node.js |
| MERN | MongoDB, Express.js, React.js, Node.js |
| Django | Python + Django + Postgres |

---

## Deployment Environments

1. **Dev** — local development
2. **QA** — testing and QA
3. **Staging** — mirrors production; final validation
4. **Production** — live; must handle load, security, scalability

**Deployment components:** Firewall, Load Balancer, Web/App Server, Proxy Server (caching, load balancing, encryption), Database.

---

## Roles

| Role | Responsibility |
|------|---------------|
| Scrum Master | Team communication, remove blockers |
| Stakeholder | Define requirements |
| Systems Architect | Design and communicate architecture |
| UX | User experience and interface design |
| Developer | Implement architecture |
| QA Engineer | Write and execute test cases |
| SRE/Ops | Incident tracking, automation |
| Product Manager | Product vision, customer value |
| Tech Writer | End-user documentation |

---

---

## Documentation Types

| Type | Purpose | Written by |
|------|---------|-----------|
| **Requirements** | Expected features, system reqs, user acceptance | Stakeholders + PM, during Planning |
| **Design** | How software will be built to meet requirements | Architects + dev team |
| **Technical** | Comments in code, working papers explaining implementation | Developers |
| **QA** | Test plans, test data, metrics | QA engineers |
| **User** | FAQs, installation guides, tutorials, user manuals | Tech writers |
| **Standard Operating Procedures** | Step-by-step for common complex tasks (e.g., code check-in, deployment) | DevOps/Ops |

---

## SRS — Software Requirements Specification

Created during Planning. Steps: identify stakeholders → establish goals/objectives → elicit requirements → document → analyze and confirm → prioritize.

Captures: software functionalities, purpose and scope, constraints, assumptions, and dependencies.

---

## UML Diagrams

**Structural elements:** modules and sub-modules. Should be **cohesive** (same-purpose components grouped) and **loosely coupled** (changes don't ripple to other groups).

**Behavioral models** — describe what a system does (not how). Used to plan features in advance and communicate between technical and non-technical audiences.

| Diagram Type | Description |
|-------------|-------------|
| **State Transition** | Collection of states and events; shows what events cause state changes |
| **Interaction / Sequence** | Visualizes objects and their relationships over time; displays message flow |
| **Class Diagram** | Shows classes, attributes, methods, and relationships |

See [[concepts/uml]] for class diagram details.

---

## Architectural Patterns

| Pattern | Description | Example |
|---------|-------------|---------|
| **Peer-to-peer** | Decentralized nodes acting as both client and server | Cryptocurrency |
| **Microservices** | Loosely coupled services communicating via API | Social media |
| **Event-driven** | Producers emit events; router dispatches to consumers | Ride sharing |
| **Two-tier** | Client requests to server; UI on client, resources on server | Text messaging |
| **Three-tier** | Presentation + Application + Data layers | Most web apps |

See [[entities/microservices]] for microservices patterns in detail.

---

> [!gap] No notes on: CI/CD pipelines (GitHub Actions, Jenkins, GitLab CI), Infrastructure as Code (Terraform, Ansible), SLA/SLO/SLI, or on-call/incident management processes.
