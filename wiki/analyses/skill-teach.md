---
title: Skill — teach
type: analysis
tags: [skill, codebase-learning, architecture, wiki-calibration, agentic-engineering]
sources: []
created: 2026-04-15
updated: 2026-04-15
---

# Skill: teach

A global Claude Code skill for generating tutorial-style documents from a project codebase, calibrated against the user's personal wiki. Lives at `~/.claude/skills/teach/SKILL.md` and is available across all projects.

---

## What It Does

- **Focus modes** — invoked as `/teach backend`, `/teach frontend`, or `/teach` (full stack). Backend mode targets data models, request lifecycle, auth, and services. Frontend targets component wiring, state, and routing.
- **Wiki calibration** — reads `wiki/index.md` at invocation time. Tags and page titles identify known vs. unknown concepts. Known basics get one sentence; gaps get full depth and a `[!gap]` callout.
- **Surgical file reading** — builds a project map from config/entry files first (package.json, requirements.txt, Dockerfile, etc.), then reads only the 10–15 most architecturally significant files. Never reads the full tree.
- **Architecture-first output** — the "Architecture Decisions" section is the core of the document. It explains *why* each decision was made, not just what exists. File references use `file:line` throughout.
- **Persistent output** — writes to `wiki/analyses/teach-<project-slug>-<focus>.md` and appends a log entry to `wiki/log.md`. The result is a reusable reference page, not just a chat response.
- **Rebuild mental model** — includes a "How You'd Rebuild This From Scratch" section: a 6–10 step cognitive map of what to decide first, second, and why order matters.

---

## Document Structure

Each output file contains five sections:

1. **Project Overview** — stack, purpose, one paragraph
2. **Architecture Decisions** — the why behind framework choice, DB choice, auth pattern, folder structure, concurrency model, etc.
3. **Component Walkthrough** — key files explained in logical (not file) order, with `file:line` references
4. **How You'd Rebuild This From Scratch** — step-by-step cognitive map
5. **Your Knowledge Gaps** — `[!gap]` callouts for each unfamiliar concept, with study path suggestions

---

## Calibration Design

The skill reads only `wiki/index.md` (not individual pages) to keep token cost low. Page titles and tags are sufficient to bucket concepts into "known" vs "unknown". Deep page reads only happen if a specific gap page would directly improve the written explanation.

Kevin's known baseline (from wiki and profile): Python, Django, Node, Docker, REST APIs, SQL, basic auth patterns.
Likely gaps surfaced: frontend frameworks, advanced state management, enterprise orchestration, dynamic programming patterns.

---

## Wiki Concepts Behind This Skill

- [[topics/agentic-engineering]] — global skill scope, token-surgical codebase reading
- [[entities/claude-code]] — skill design, description-as-trigger, SKILL.md structure

---

## Gotchas Captured in Skill

- Never reads test files, lock files, or generated assets unless architecturally revealing
- Architecture Decisions section must lead with the *constraint* that drove each choice, not the choice itself
- Known concepts (from wiki) get one sentence max — over-explaining is noise
- Output is a file, not a chat response — must write to wiki/analyses/
- Log entry must be appended after all file writes complete
