---
title: Subagent Design
type: concept
tags: [subagents, agentic-engineering, claude-code, context-management, tool-access, hooks, memory]
sources: [create-custom-subagents-docs, designing-effective-subagents-skilljar]
created: 2026-04-14
updated: 2026-04-14
---

# Subagent Design

A subagent is a specialized Claude instance with its own context window, system prompt, tool restrictions, permission mode, and optionally its own model. Use one when a side task would flood the main conversation with output you don't need — the subagent does the work in isolation and returns only a summary.

> [!important]
> Subagents **cannot spawn other subagents**. Nested delegation requires [[entities/claude-code#skills]] with `context: fork` or chaining from the main conversation.

---

## When to Use a Subagent

| Use a subagent | Use the main conversation |
|---|---|
| Task produces verbose output (test runs, logs, web search) | Task needs frequent back-and-forth |
| You want to enforce specific tool restrictions | Multiple phases share significant context |
| Work is self-contained and can return a summary | Quick, targeted change |
| You want parallel independent research | Latency is a concern (subagents start fresh) |

Consider [[entities/claude-code#skills]] instead when you want reusable prompts that run in the main context rather than isolated.

---

## Subagent Scopes and Priority

Subagents are Markdown files with YAML frontmatter stored at different levels. Higher priority wins when names collide.

| Location | Scope | Priority |
|---|---|---|
| Managed settings | Organization-wide | 1 (highest) |
| `--agents` CLI flag | Current session only | 2 |
| `.claude/agents/` | Current project | 3 |
| `~/.claude/agents/` | All your projects | 4 |
| Plugin `agents/` directory | Where plugin is enabled | 5 (lowest) |

**Project subagents** (`.claude/agents/`) should be checked into version control for team sharing.
**User subagents** (`~/.claude/agents/`) travel across all projects — ideal for reusable specialists.

---

## File Format

```markdown
---
name: code-reviewer
description: Expert code review specialist. Use proactively after code changes.
tools: Read, Grep, Glob, Bash
model: sonnet
---

You are a senior code reviewer. When invoked:
1. Run git diff to see recent changes
2. Focus on modified files
3. Provide structured feedback

[Structured output format here]
```

Only `name` and `description` are required. The body is the system prompt.

> [!warning]
> Subagents receive **only** this system prompt (plus basic env details like working directory) — not the full Claude Code system prompt. `CLAUDE.md` files still load through normal message flow when running `claude --agent <name>`.

---

## All Frontmatter Fields

| Field | Required | Notes |
|---|---|---|
| `name` | Yes | Lowercase + hyphens |
| `description` | Yes | Controls when Claude delegates AND what input prompt it generates |
| `tools` | No | Allowlist — inherits all tools if omitted |
| `disallowedTools` | No | Denylist — removed from inherited or specified list |
| `model` | No | `sonnet`, `opus`, `haiku`, full model ID, or `inherit` (default) |
| `permissionMode` | No | `default`, `acceptEdits`, `auto`, `dontAsk`, `bypassPermissions`, `plan` |
| `maxTurns` | No | Hard cap on agentic turns before stopping |
| `skills` | No | Skills to inject at startup — full content, not just availability |
| `mcpServers` | No | MCP servers scoped to this subagent only |
| `hooks` | No | Lifecycle hooks (PreToolUse, PostToolUse, Stop) |
| `memory` | No | `user`, `project`, or `local` — enables persistent cross-session memory |
| `background` | No | `true` to always run as a background task |
| `effort` | No | `low`, `medium`, `high`, `max` (Opus 4.6 only) |
| `isolation` | No | `worktree` — gives subagent an isolated git worktree, auto-cleaned if no changes |
| `color` | No | `red`, `blue`, `green`, `yellow`, `purple`, `orange`, `pink`, `cyan` |
| `initialPrompt` | No | Auto-submitted as first turn when running as main session via `--agent` |

**Model resolution order** (first wins):
1. `CLAUDE_CODE_SUBAGENT_MODEL` env var
2. Per-invocation `model` parameter
3. Subagent definition's `model` frontmatter
4. Main conversation's model

---

## Tool Access Patterns

If both `tools` and `disallowedTools` are set: `disallowedTools` is applied first, then `tools` is resolved against the remaining pool.

| Subagent Role | Tools to Give |
|---|---|
| Read-only researcher | `Glob`, `Grep`, `Read` |
| Code reviewer | `Glob`, `Grep`, `Read`, `Bash` (for `git diff`) |
| Code modifier | `Glob`, `Grep`, `Read`, `Bash`, `Edit`, `Write` |
| DB read-only | `Bash` + PreToolUse hook to block write SQL |

### Restricting Spawnable Subagents

When an agent runs as the main thread via `--agent`, use `Agent(worker, researcher)` syntax to whitelist which subagents it can spawn:

```yaml
tools: Agent(worker, researcher), Read, Bash
```

Omit the parentheses (`Agent`) to allow spawning any subagent. Omit `Agent` entirely to block all spawning.

### Scoping MCP Servers

```yaml
mcpServers:
  - playwright:
      type: stdio
      command: npx
      args: ["-y", "@playwright/mcp@latest"]
  - github  # references a server already in the parent session
```

Inline servers are connected when the subagent starts and disconnected when it finishes. This keeps MCP tool descriptions out of the main conversation's context entirely.

---

## Design Patterns for Effective Subagents

### 1. Write Descriptions That Shape Input Prompts

The `description` field does two things:
- Tells Claude **when** to delegate to this subagent
- Guides **what input prompt** Claude writes when delegating

A vague description → vague delegation. A description that says "You must tell the agent precisely which files to review" → Claude writes a specific file list in the input prompt.

> [!important]
> Treat `description` as a trigger condition + delegation brief, not a label.

### 2. Define a Structured Output Format

The single most impactful improvement to any subagent. A structured format:
- Creates natural stopping points (done when all sections are filled)
- Prevents runaway turns from lack of completion signal

Example for a code reviewer:

```
Provide your review in this format:

1. Summary: What you reviewed and overall assessment
2. Critical Issues: Security vulnerabilities, data integrity risks, logic errors
3. Major Issues: Architecture misalignment, significant performance concerns
4. Minor Issues: Style, docs, minor optimizations
5. Recommendations: Refactoring opportunities, best practices
6. Approval Status: Ready to merge or requires changes
7. Obstacles Encountered: Setup issues, workarounds, commands needing special flags
```

### 3. Include an Obstacles Section

When a subagent discovers a workaround (a dependency issue, a flag that's required, an env quirk), that discovery disappears unless explicitly surfaced. The main thread will rediscover it from scratch — wasting turns and tokens.

Add to the output format:

```
Obstacles Encountered: Setup issues, workarounds discovered, commands needing
special flags, dependencies that caused problems.
```

### 4. Limit Tool Access

Only give a subagent the tools it needs. Two reasons: prevents unintended side effects, and makes each subagent's role clearer when you have several running.

---

## Permission Modes

| Mode | Behavior |
|---|---|
| `default` | Standard permission checking with prompts |
| `acceptEdits` | Auto-accept file edits and filesystem commands in working dir |
| `auto` | Background classifier reviews commands and protected-dir writes |
| `dontAsk` | Auto-deny permission prompts (explicitly allowed tools still work) |
| `bypassPermissions` | Skip all permission prompts |
| `plan` | Read-only exploration mode |

> [!warning]
> If the parent uses `bypassPermissions`, it takes precedence — subagent cannot override it. If the parent uses `auto` mode, the subagent inherits it and any `permissionMode` in frontmatter is ignored.

---

## Hooks in Subagents

Two ways to configure hooks:

**1. In frontmatter** — scoped to this subagent only, cleaned up when it finishes:

```yaml
hooks:
  PreToolUse:
    - matcher: "Bash"
      hooks:
        - type: command
          command: "./scripts/validate-command.sh"
  PostToolUse:
    - matcher: "Edit|Write"
      hooks:
        - type: command
          command: "./scripts/run-linter.sh"
```

`Stop` hooks in frontmatter are converted to `SubagentStop` events automatically.

**2. In `settings.json`** — project-level hooks that respond to subagent lifecycle:

```json
{
  "hooks": {
    "SubagentStart": [{ "matcher": "db-agent", "hooks": [{ "type": "command", "command": "./scripts/setup-db.sh" }] }],
    "SubagentStop": [{ "hooks": [{ "type": "command", "command": "./scripts/cleanup.sh" }] }]
  }
}
```

---

## Persistent Memory

The `memory` field gives a subagent a directory that persists across conversations.

| Scope | Location | Use when |
|---|---|---|
| `user` | `~/.claude/agent-memory/<name>/` | Knowledge applies across all projects |
| `project` | `.claude/agent-memory/<name>/` | Knowledge is project-specific, shareable via version control |
| `local` | `.claude/agent-memory-local/<name>/` | Project-specific, not committed |

When enabled:
- The subagent's prompt includes memory directory instructions
- First 200 lines / 25KB of `MEMORY.md` is auto-injected into context
- `Read`, `Write`, `Edit` are auto-enabled for memory management

**Tip:** Include explicit instructions in the subagent's markdown to proactively write to memory:
```
Update your agent memory as you discover codepaths, patterns, and key
architectural decisions. Write concise notes about what you found and where.
```

---

## Invocation Patterns

**Natural language** — Claude decides whether to delegate:
```
Use the test-runner subagent to fix failing tests
```

**@-mention** — guarantees this subagent runs for one task:
```
@"code-reviewer (agent)" look at the auth changes
```

**Session-wide** — whole session uses the subagent's system prompt and restrictions:
```bash
claude --agent code-reviewer
```

Or set in `.claude/settings.json`:
```json
{ "agent": "code-reviewer" }
```

**Background** — concurrent with main conversation. Claude pre-approves permissions upfront. Press `Ctrl+B` to background a running task.

**Foreground** — blocks main conversation. Permission prompts and `AskUserQuestion` pass through to you.

---

## Chaining and Parallelism

**Parallel research:**
```
Research the authentication, database, and API modules in parallel using separate subagents
```

Each subagent explores independently; Claude synthesizes results. Use only when research paths don't depend on each other.

**Sequential chaining:**
```
Use the code-reviewer subagent to find performance issues, then use the optimizer subagent to fix them
```

**Resuming a subagent:**
```
Continue that code review and now analyze the authorization logic
```
Resumed subagents retain their full conversation history. Transcripts live at `~/.claude/projects/{project}/{sessionId}/subagents/agent-{agentId}.jsonl`.

> [!note]
> Resume via `SendMessage` requires agent teams mode (`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`).

---

## Disabling Subagents

Add to `permissions.deny` in settings to block Claude from using specific subagents:

```json
{ "permissions": { "deny": ["Agent(Explore)", "Agent(my-custom-agent)"] } }
```

Or via CLI: `claude --disallowedTools "Agent(Explore)"`

---

## Related Pages

- [[entities/claude-code]] — the four primitives: subagents, skills, commands, hooks
- [[topics/agentic-engineering]] — workflow patterns and multi-project strategy
- [[analyses/agentic-project-blueprint]] — when to use subagents vs skills across project types
