---
name: ingest
description: Use when the user says "ingest", "process this file", "add to the wiki", or drops a source into raw/. Runs the full ingest pipeline for one source or a batch of raw files.
---
# Wiki Ingest Skill

## Goal

Transform raw source files into structured wiki pages following the swe-brain schema. Leave the wiki in a consistent state: new pages created, existing pages updated, index and log synced.

## Constraints

- Raw sources are immutable — read them, never edit them.
- Check `wiki/log.md` source slugs before starting. Skip any file already ingested.
- Never create a wiki page from a file you haven't fully read.
- Append to existing pages; do not overwrite content unless it directly contradicts the source.
- Update `wiki/index.md` and `wiki/log.md` only after all page writes are complete.

## Process

1. **Inventory** — List all files in `raw/` that lack a log entry. Present the list to the user if the batch is large (>5 files) and ask if there are any to skip.
2. **Read** — Read each source file fully before writing anything.
3. **Classify** — For each source, decide: entity / concept / topic / analysis. Use the Wiki Structure table in CLAUDE.md. When a source spans multiple types, create multiple pages and link them.
4. **Write pages** — Create or update wiki pages with correct frontmatter (title, type, tags, sources, created/updated dates). Every page links to ≥2 existing pages.
5. **Back-link** — Update existing pages that are meaningfully related to the new content. Add `[[new-page]]` references where relevant.
6. **Sync meta** — Update `wiki/index.md` (add row to correct table) and append entry to `wiki/log.md` using the ingest log format.
7. **Report** — List pages created, pages updated, and any files skipped with the reason.

## Gotchas

- **TOC-only files produce no pages.** If a raw file is just a table of contents with no actual content, log it as skipped. Don't create a stub page.
- **Empty or image-heavy files get skipped.** If the file is mostly screenshots or empty sections, log as skipped.
- **One slug per logical batch.** If ingesting multiple related files together, assign one slug and list all files in the log entry — don't create separate slugs for each file.
- **Contradictions need callouts on both pages.** When new content conflicts with an existing page, add `> [!contradiction]` on the existing page too, not just the new one.
- **Index table placement matters.** New entities go in the Entities table, concepts in Concepts, etc. Don't dump everything into one table.
- **Don't ask 2-3 clarifying questions for simple files.** Save that for dense or ambiguous sources where the categorization genuinely isn't clear.
