---
title: Agentic Engineering
type: topic
tags: [agentic-engineering, claude-code, workflow, subagents, skills, planning, multi-project]
sources: [claude-code-best-practice-notes]
created: 2026-04-14
updated: 2026-04-14
---

# Agentic Engineering

The discipline of directing AI agents to do engineering work — distinct from "vibe coding" (ad-hoc prompting) by its emphasis on repeatable workflows, structured context, and systematic quality control.

**Core mental model:** You are the architect and reviewer. Claude is the implementation engine. Your job is to write tight specs, manage context, and build a personal toolchain (skills + agents) that multiplies your throughput across every project.

---

## The Universal Workflow

All major agentic workflows converge on the same pattern:

```
Research → Plan → Execute → Review → Ship
```

1. **Research** — let Claude read the codebase, docs, and context before touching anything
2. **Plan** — always start in plan mode (`/plan`); review before executing
3. **Execute** — hand off to Claude with tight constraints; let it run without micromanaging
4. **Review** — use a second agent (or cross-model) for independent QA
5. **Ship** — small PRs, squash merge, commit often (at least once/hour)

> [!important]
> "Prototype > PRD" — building 20-30 quick versions is often cheaper than writing detailed specs first. The cost of building is low, so take many shots.

---

## Planning Discipline

- Always start with **plan mode** — never let Claude execute before you've reviewed a plan
- Make plans **phase-wise and gated**: each phase has multiple test types (unit, integration, automation)
- Use `AskUserQuestion` tool to have Claude interview you about requirements before writing specs — let the model surface ambiguity
- Spin up a **second Claude** to review your plan as a staff engineer before executing
- Write detailed specs and reduce ambiguity before handing off — specificity directly determines output quality
- Use `ultrathink` keyword in prompts for high-effort reasoning on hard problems

---

## Context Management

Context is the single most important resource in agentic work. Manage it deliberately.

| Situation | Action |
|---|---|
| Context at ~50% | `/compact` — manual compression |
| Switching to a new task | `/clear` — full reset |
| Claude going off-track | `Esc Esc` / `/rewind` — undo + rewind |
| Long task, fresh mind needed | Use a subagent — isolated context |
| "Agent dumb zone" (degraded output) | Don't push further, compact or clear |

**Key insight:** Subagents aren't just for delegation — they preserve main context quality. Saying "use subagents" throws more compute at a problem *and* keeps your working context clean.

---

## Building a Personal Skill Library

The goal: a set of skills in `~/.claude/skills/` that travel with you to every project, reducing repeated prompting to a single invocation.

### Skill Creation Process

1. Identify a repeated workflow (anything you do > once/day is a candidate)
2. Use `skill-creator` — it handles the full loop: interview → draft → test → eval → package
3. Write the `description` as a **model trigger**: "When should I fire?" not "What does this do?"
4. Add a `Gotchas` section immediately — failures teach more than successes
5. Validate in one project, then promote to `~/.claude/skills/` to make it global
6. File a summary to `wiki/analyses/skill-<name>.md` in swe-brain for future reference

### Skill Design Principles

- Skills are **folders**, not files — use subdirectories (`references/`, `scripts/`, `examples/`) for progressive disclosure
- Include scripts and libraries so Claude **composes** rather than reconstructs boilerplate
- Use `context: fork` to run the skill in isolated subagent — main context only sees the final output
- Use `` !`command` `` in SKILL.md to inject live shell output into the prompt at invocation time
- Don't give step-by-step instructions — give goals and constraints; let Claude adapt
- Don't state the obvious — every line should push Claude *outside* its default behavior

### Skill Categories to Build

| Category | Example Skills |
|---|---|
| Code quality | `/simplify`, `/security-review`, `/lint` |
| Workflow | `/commit`, `/review-pr`, `/plan` |
| Project setup | `/init`, `/docker-setup`, `/db-bootstrap` |
| Verification | `/run-tests`, `/smoke-test`, `/api-check` |
| Personal style | `/implement` (your coding conventions) |

> [!gap]
> Product verification skills (signup-flow-driver, checkout-verifier) are high-value but take ~1 week to perfect. Worth the investment for any production project.

---

## Building Subagents for Projects

Subagents are persistent specialist identities scoped to a project. Unlike skills (prompt templates), subagents maintain their own tooling, permissions, and model config.

### Subagent Design Rules

- **Feature-specific, not role-generic** — `auth-migration-agent` beats `backend-engineer`
- Give the subagent a clear, narrow scope — broad subagents degrade into general assistants
- Specify tools and permissions explicitly — don't inherit everything from the parent
- Use separate subagents to create **test-time compute**: one agent writes code, a different instance (same model) finds the bugs

### Project Subagent Pattern

```
.claude/
  agents/
    qa-agent.md          ← runs tests, finds regressions
    migration-agent.md   ← handles schema changes
    review-agent.md      ← code review with your style guide
  skills/
    implement.md         ← your coding conventions
    commit.md            ← commit message style
```

Global agents don't exist (unlike global skills) — each project gets its own set. But you can template them and stamp out copies when starting new projects.

---

## Multi-Project Strategy (swe-brain as Hub)

swe-brain is the **knowledge substrate** — it stores what you know, not what you do. The workflow:

```
swe-brain (knowledge) → skill-creator (execution engine) → ~/.claude/skills/ (deployed)
```

1. Ingest sources into swe-brain as they accumulate
2. When building a new skill, use "use wiki context" to pull relevant wiki pages into skill-creator
3. Skills get deployed globally to `~/.claude/skills/`
4. Subagents are project-specific — keep templates in swe-brain's `analyses/` for stamping out

> [!note]
> The `skill-creator` already checks swe-brain when you say "use wiki context" — this enriches skill design with your accumulated domain knowledge rather than relying purely on Claude's training.

---

## Git / PR Discipline

- **Keep PRs small** — p50 of 118 lines; one feature per PR; easier to review and revert
- **Squash merge** — clean linear history; one commit per feature; enables easy `git revert` and `git bisect`
- **Commit often** — at least once per hour, immediately after a task completes
- **Git worktrees** — isolated branches for parallel agent development; each agent gets its own working copy

---

## Debugging with Agents

- Share screenshots with Claude whenever stuck — visual context often resolves issues faster than text
- Run terminals as **background tasks** so Claude can see live logs
- Use `/doctor` to diagnose installation, auth, and config issues
- Use a cross-model for QA (e.g. Codex for plan and implementation review)
- `agentic search (glob + grep) beats RAG` — the Claude Code team tried and discarded vector DBs because code drifts out of sync and permissions get complex

---

## Daily Habits

- Update Claude Code daily
- Read the changelog each morning — the tooling evolves fast
- Use Opus for **planning**, Sonnet for **coding** — switch with `/model`
- Enable thinking mode (to see reasoning) and Explanatory output style (for `★ Insight` boxes) for better understanding of decisions

---

## Open Questions (Billion-Dollar Questions)

These are unresolved problems worth tracking:

1. What exactly belongs in CLAUDE.md vs `.claude/rules/` vs `settings.json`?
2. How do you keep specs from going stale when code evolves?
3. Should every feature have a spec as a markdown file?
4. Can you convert a codebase → specs → delete code → regenerate from specs alone?
5. How do you compose personal skills with community skills without conflicts?
6. When does Claude ignore CLAUDE.md even with `MUST` in all caps — and how do you prevent it?

> [!question]
> Question 6 is the most operationally painful. Mitigation: keep CLAUDE.md under 200 lines, use `<important if="...">` tags for critical rules, and use `settings.json` hooks for anything that must be deterministic.

---

## Related Pages

- [[entities/claude-code]] — feature reference, primitive definitions, decision matrix
- [[concepts/subagent-design]] — full configuration reference + design patterns (scopes, frontmatter, tool access, memory, hooks)
- [[concepts/twelve-factor-app]] — stateless, config-via-env principles apply to skill/agent design
- [[topics/sdlc]] — planning methodology, spec practices
- [[entities/docker]] — reproducible environments for agent workflows
- [[entities/git]] — branching, worktrees, PR discipline
- [[topics/monitoring-observability]] — observe agent behavior in production workflows
