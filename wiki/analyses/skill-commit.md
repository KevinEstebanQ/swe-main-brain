---
title: Skill — commit
type: analysis
tags: [skill, git, conventional-commits, agentic-engineering]
sources: [git-notes, claude-code-best-practice-notes]
created: 2026-04-14
updated: 2026-04-14
---

# Skill: commit

A global Claude Code skill for producing clean, safe, well-described git commits. Lives at `~/.claude/skills/commit/SKILL.md` and is available across all projects.

---

## What It Does

- **Selective staging** — stages files by explicit name after reviewing `git status` and `git diff`. Never uses `git add -A` without inspection.
- **Security pass** — scans staged diff for `.env`, `*.pem`, `credentials.json`, hardcoded tokens before committing.
- **Conventional commits** — enforces `type(scope): summary` format with correct type matching the actual change.
- **Diff preview** — shows `--staged --stat` (and full diff if small) before committing so the user sees what's going in.
- **Dry-run mode** — triggered by "dry run", "preview", "what would the message be" — proposes message + files without committing, then asks for confirmation.
- **Correct attribution** — Co-Authored-By always resolves to `KevinEstebanQ <kevinestebanquicenocardenas@gmail.com>`.
- **Never `--amend`** unless the user explicitly says so.

---

## Eval Results (Iteration 1)

3 test cases, each run with and without the skill.

| Configuration | Pass rate | Passed / Total |
|---|---|---|
| with_skill | 100% | 15 / 15 |
| without_skill | 60% | 9 / 15 |

**Key differentiators:**
- Co-Authored-By attribution: baseline always defaulted to Claude's identity
- Security scan: baseline relied on visual review only; skill runs explicit grep
- Dry-run confirmation: skill asks before proceeding; baseline skipped it
- Conventional commits format: baseline produced non-conventional message in dry-run eval

---

## Wiki Concepts Used

- [[entities/git]] — commit, staging, diff commands
- [[entities/claude-code]] — skill design rules, description as trigger, Gotchas section pattern
- [[topics/agentic-engineering]] — global vs project skill scope, skill creation loop

---

## Gotchas Captured in Skill

- Never `--no-verify` (bypasses hooks)
- Never `--amend` unless explicitly asked (risk of destroying previous work)
- Empty commits are a bug
- `git add -A` without inspection is a secrets risk
- Commit type must match actual change (don't use `feat` for bug fixes)
- Conventional commits use imperative tense ("add X", not "added X")
