---
title: UML Diagrams
type: concept
tags: [uml, design, architecture, sdlc, diagrams]
sources: [sdlc-notes]
created: 2026-04-14
updated: 2026-04-14
---

# UML Diagrams

Unified Modeling Language. Standardized visual language for software design and architecture. See [[topics/sdlc]].

---

## Purpose

**Behavioral models** — describe what a system does without explaining how. Used to:
- Plan features in advance
- Communicate between technical and non-technical stakeholders
- Document system design

**Structural elements** should be:
- **Cohesive** — components with the same purpose are grouped together
- **Loosely coupled** — changes in one component group don't affect other groups

---

## Diagram Types

### Structural Diagrams

| Diagram | Shows |
|---------|-------|
| **Class** | Classes, attributes, methods, and relationships between classes |
| **Component** | Physical components and their interfaces |
| **Package** | Grouping of model elements |
| **Object** | Specific instances of classes at a point in time |

### Behavioral Diagrams

| Diagram | Shows |
|---------|-------|
| **State Transition** | States an object can be in and the events that trigger transitions |
| **Sequence (Interaction)** | Objects and message exchanges over time; shows call order |
| **Use Case** | System functionality from the user's perspective |
| **Activity** | Workflow / flowchart of a process |

---

## Class Diagram Elements

```
ClassName
─────────────
- privateAttr: Type
+ publicAttr: Type
─────────────
+ method(): ReturnType
- privateMethod(): void
```

**Relationships:**
| Symbol | Meaning |
|--------|---------|
| `——>` | Association (uses) |
| `──◁` | Inheritance (is-a) |
| `──◇` | Aggregation (has-a, weak) |
| `──◆` | Composition (has-a, strong; owns lifecycle) |
| `- ->` | Dependency (uses temporarily) |

**Multiplicity:** `1`, `0..1`, `1..*`, `*` (many)

---

## State Transition Diagram Elements

- **States** — circles representing system conditions
- **Transitions** — arrows between states
- **Events** — triggers on transitions (what causes the change)
- **Initial state** — filled circle
- **Final state** — filled circle with outer ring

---

> [!gap] No worked examples of class diagrams for the projects in this wiki (e.g., Django ORM model diagram). Worth creating when designing new systems.
