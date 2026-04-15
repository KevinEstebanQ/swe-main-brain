---
title: Claude Code
type: entity
tags: [claude-code, agentic-engineering, subagents, skills, commands, hooks, cli]
sources: [claude-code-best-practice-notes]
created: 2026-04-14
updated: 2026-04-14
---

# Claude Code

Claude Code is Anthropic's agentic coding CLI. Beyond the base chat loop it exposes a layered extension system: **Subagents → Skills → Commands → Hooks**. Understanding which primitive does what is the prerequisite to building multi-project tooling.

---

## The Four Primitives

### Subagents
- **Location:** `.claude/agents/<name>.md`
- **Context:** Fresh, isolated — completely separate from the calling session
- **Use when:** You want a dedicated specialist that keeps main context clean. Each invocation starts fresh with its own tools, permissions, model, and memory.
- **Key property:** Offloads compute; results returned as a summary to parent context. Use `"say 'use subagents'"` to throw more compute at a problem.
- **Best practice:** Make subagents feature-specific (e.g. `qa-agent`, `migration-agent`), not generic (e.g. `backend-engineer`). Pair with skills for progressive disclosure.

### Skills
- **Location:** `.claude/skills/<name>/SKILL.md` (global: `~/.claude/skills/`)
- **Context:** Injected into the existing context — no isolation
- **Use when:** You have a repeatable workflow you do multiple times a day. Skills are auto-discoverable, configurable, and support context forking.
- **Key property:** `context: fork` runs the skill in an isolated subagent — main context only sees the final result. The `description` field is a **trigger**, not a summary — write it for the model ("when should I fire?").
- **Folder structure:** Skills are *folders*, not files. Use `references/`, `scripts/`, `examples/` subdirectories for progressive disclosure.
- **Gotchas section:** Build one in every skill — highest-signal content. Add Claude's failure points over time.
- **Anti-patterns:**
  - Don't state the obvious — focus on what pushes Claude *out of* default behavior
  - Don't give prescriptive step-by-step instructions — give goals and constraints

### Commands (Slash Commands)
- **Location:** `.claude/commands/<name>.md` (committed to git → shared with team)
- **Context:** Injected into existing context — knowledge templates, not isolated actors
- **Use when:** Orchestrating a workflow that runs in the current session. Use commands for inner-loop workflows; use subagents when you need isolation.
- **Key property:** Simple prompt templates that can reference other commands, agents, and skills.
- **Rule of thumb:** If you do something more than once a day, turn it into a skill or command.

### Hooks
- **Location:** `.claude/hooks/` or configured in `settings.json`
- **Context:** Run *outside* the agentic loop on specific events (PreToolUse, PostToolUse, Stop, etc.)
- **Use cases:**
  - Auto-format code after file edits (PostToolUse)
  - Block destructive commands (PreToolUse)
  - Measure skill usage / trigger analytics (PreToolUse)
  - Route permission requests to Opus for auto-approval (PreToolUse)
  - Nudge Claude to verify its work at end of turn (Stop hook)
- **Note:** Hooks are enforced by the harness — use `settings.json` for deterministic behavior, not CLAUDE.md instructions (e.g. `attribution.commit: ""` beats "NEVER add Co-Authored-By").

---

## Decision Matrix

| I want to... | Use |
|---|---|
| Run a repeatable workflow in the current session | **Command** |
| Run a repeatable workflow that I want isolated from main context | **Skill** with `context: fork` |
| Delegate a task to a specialist with its own tooling + permissions | **Subagent** |
| Enforce behavior before/after every tool call | **Hook** |
| Share workflows with teammates via git | **Command** (committed) or **Skill** (global) |
| Parallel development on the same codebase | **Agent Teams** + git worktrees |

---

## CLAUDE.md Best Practices

- Keep under **200 lines** per file. Use `.claude/rules/` to split large instruction sets.
- Wrap domain-specific rules in `<important if="...">` tags to prevent Claude from ignoring them as context grows.
- Use multiple CLAUDE.md files for monorepos (ancestor + descendant loading).
- Any developer should be able to say "run the tests" and it works on first try — if not, CLAUDE.md is missing essential setup commands.
- Keep codebases clean, finish migrations — partial migrations confuse model pattern selection.
- Use `settings.json` for harness-enforced behavior (permissions, model, attribution) — not CLAUDE.md.

---

## Key Workflow Commands

| Command | Purpose |
|---|---|
| `/compact` | Manual context compression — run at max 50% context, not later |
| `/clear` | Full context reset — use when switching tasks mid-session |
| `Esc Esc` or `/rewind` | Undo last edits and rewind context — use when Claude goes off-track |
| `/model` | Switch model/reasoning — Opus for planning, Sonnet for coding |
| `/loop` | Local recurring tasks (up to 3 days) |
| `/schedule` | Cloud recurring tasks (runs even when machine is off) |
| `/sandbox` | File + network isolation — reduces permission prompts ~84% |
| `/voice` | Push-to-talk input (20 languages) |
| `/doctor` | Diagnose installation, auth, config issues |

---

## Settings Scopes

| Scope | Location | Who |
|---|---|---|
| Managed | System-level | All users on machine (IT deployed) |
| User | `~/.claude/` | You, all projects |
| Project | `.claude/settings.json` | All repo collaborators |
| Local | `.claude/settings.local.json` | You, this repo only (gitignored) |

**Rule:** Automate with `settings.json` hooks, not CLAUDE.md rules. Hooks fire deterministically; instructions get ignored under context pressure.

---

## Multi-Project Skill Architecture

Global skills live at `~/.claude/skills/` and are available in every project. This is the right layer for cross-project utilities (e.g. `/commit`, `/review`, `/security-review`). Project-level skills live in `.claude/skills/` and override globals of the same name.

Pattern for building a personal skill library from swe-brain:
1. Identify a repeated workflow (something you do > once/day)
2. Draft the skill in `.claude/skills/<name>/SKILL.md`
3. Write the `description` field as a model trigger, not a label
4. Add a `Gotchas` section immediately — even if it has one item
5. Promote to `~/.claude/skills/` once validated so it travels across projects

> [!important]
> The `skill-creator` skill handles the full creation loop. Invoke it with "create a skill for X" — it interviews, drafts, tests, and packages. See [[topics/agentic-engineering]] for the full workflow.

---

## Related Pages

- [[topics/agentic-engineering]] — workflow patterns, tips, and multi-project strategy
- [[concepts/subagent-design]] — full configuration reference + design patterns for effective subagents
- [[concepts/twelve-factor-app]] — applies to skill/agent design (config via env, stateless execution)
- [[topics/sdlc]] — planning and spec practices that feed into agentic workflows
- [[entities/docker]] — containerization for reproducible agent environments
- [[entities/git]] — git worktrees for parallel agent development
