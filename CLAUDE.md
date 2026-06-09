# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

## What This Repo Is

**swe-main-brain** is a personal software-engineering knowledge wiki built on the pattern described in `andrej_karpathy_wiki_llm.md`. You never write wiki pages directly — you ingest sources and maintain the wiki. The repo has three layers:

- `raw/` — immutable source documents (notes, clippings, course files). Never edit these.
- `Clippings/` — Obsidian web-clipper output. Treat identically to `raw/` (immutable sources).
- `wiki/` — LLM-generated and LLM-maintained markdown pages. You own this layer.
- `CLAUDE.md` (this file) — the schema that tells you how the wiki works.

The wiki is browsed in **Obsidian** (graph view, backlinks). Write every page assuming Obsidian will render it.

To find unprocessed raw files: `grep -h "^Sources:" wiki/log.md | tr ',' '\n' | sed 's/^ *//' | sort > /tmp/ingested.txt && ls raw/*.md | xargs -I{} basename {} | sort > /tmp/all.txt && comm -23 /tmp/all.txt /tmp/ingested.txt`

---

## Wiki Structure

| Directory | Type | What goes here |
|-----------|------|---------------|
| `wiki/entities/` | Entity | A specific tool, library, language, or framework (e.g. `django.md`, `spring.md`) |
| `wiki/concepts/` | Concept | An idea or pattern that spans tools (e.g. `rest-api.md`, `twelve-factor-app.md`) |
| `wiki/topics/` | Topic | Broad hub pages that link to many entities/concepts (e.g. `python.md`, `security.md`) |
| `wiki/analyses/` | Analysis | Synthesis pages: comparisons, project blueprints, skill write-ups |
| `wiki/overview.md` | Meta | High-level shape of the wiki — update when the overall picture shifts |
| `wiki/index.md` | Meta | Catalog of every page with one-line summaries — update on every ingest |
| `wiki/log.md` | Meta | Append-only ingest/lint/event log — parse with `grep "^## \[" wiki/log.md` |

---

## Page Frontmatter

Every wiki page starts with:

```markdown
---
title: <Human-readable name>
type: entity | concept | topic | analysis | overview
tags: [tag1, tag2, ...]
sources: [slug1, slug2, ...]       # source slugs from wiki/index.md Source Slugs table
created: YYYY-MM-DD
updated: YYYY-MM-DD
---
```

---

## Core Workflows

### Ingest (`/ingest`)

Use the `/ingest` skill. It handles the full pipeline:
1. Read source files in `raw/` (and `Clippings/`)
2. Check `wiki/log.md` to skip already-ingested files
3. Classify each source (entity / concept / topic / analysis)
4. Write or update wiki pages with correct frontmatter
5. Back-link: update existing pages that relate to the new content
6. Sync `wiki/index.md` and append to `wiki/log.md`

**Key rules:**
- Every page must link to ≥ 2 existing pages
- One source batch → one slug in the log; slug format is `<topic>-notes` or `<descriptor>-notes` in kebab-case (e.g., `spring-framework-coursework-notes`, `api-notes`)
- TOC-only or empty files → log as skipped, no stub page
- Contradictions between pages → add `> [!contradiction]` callout on **both** pages
- Back-link priority: topic hub pages first, then related entities/concepts, then analyses

### Query

Read `wiki/index.md` first to find relevant pages. Drill in. Synthesize answers with `[[page]]` citations. File useful answers back as new pages in `wiki/analyses/` — explorations should compound, not disappear into chat history.

### Lint

Periodically health-check the wiki:
- Orphan pages (no inbound `[[links]]`)
- Stale claims superseded by newer sources
- Important concepts mentioned but lacking their own page
- Missing cross-references between related pages
- `> [!gap]` callouts that could now be filled
- Suggest new sources or web searches to close gaps

Log lint passes in `wiki/log.md` with `## [DATE] lint | <summary>`.

---

## Callout Conventions (Obsidian)

| Callout | Meaning |
|---------|---------|
| `> [!note]` | General annotation |
| `> [!important]` | High-priority — don't skip |
| `> [!gap]` | Known knowledge gap — file a TODO |
| `> [!contradiction]` | Conflicts with another page — link both |
| `> [!question]` | Open question worth investigating |
| `> [!warning]` | Watch out — common mistake or gotcha |

---

## Subagents Available for This Project

The following subagents from the global catalog are relevant to wiki maintenance. Create them in `.claude/agents/` as needed:

| Subagent | When to use |
|----------|------------|
| `qa-agent` | Verify wiki consistency — check all `[[links]]` resolve, index is in sync, log entries are well-formed |
| `research-agent` | Web-search and synthesize new sources for a gap identified during lint |
| `review-agent` | Cross-check a newly written wiki page against existing pages for contradictions and missing back-links |

---

## Index and Log Formats

**Index entry** (append to correct table in `wiki/index.md`):
```
| [[path/page]] | One-line summary | source-slug |
```

**Log entry** (prepend in `wiki/log.md`):
```
## [YYYY-MM-DD] ingest | <slug>
Sources: <filenames>
Pages created: [[...]]
Pages updated: [[...]] (what was added)
Files skipped: <filename> (<reason>)
Key additions: <3-5 bullet points of the most important new content>
```

---

## What Not to Do

- Do not edit files in `raw/` — they are immutable source of truth
- Do not create pages from files you haven't fully read
- Do not overwrite existing page content unless it directly contradicts the new source — append and note contradictions instead
- Do not let `wiki/index.md` or `wiki/log.md` go out of sync after an ingest
- Do not let CLAUDE.md grow past ~200 lines — split domain-specific rules into `.claude/rules/` if needed
