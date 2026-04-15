---
title: Agentic Project Blueprint — Skills, Subagents, and When to Use Each
type: analysis
tags: [agentic-engineering, subagents, skills, claude-code, project-planning, blueprint]
sources: [claude-code-best-practice-notes]
created: 2026-04-14
updated: 2026-04-14
---

# Agentic Project Blueprint

**Purpose of this page:** A decision reference for starting any new project with Claude Code. Read this before creating any skill or subagent. It answers the questions: what do I build, when, at what scope, and in what order.

This is a living document — update it as patterns prove out or fail across real projects.

---

## The Decision Framework

Before creating anything, answer two questions:

**1. Is this a workflow I trigger, or a specialist I delegate to?**
- Triggered by you, repeatable prompt → **Skill**
- Delegated task needing isolation or its own tooling → **Subagent**

**2. Does it need project-specific knowledge to work correctly?**
- No → **Global** (`~/.claude/skills/`)
- Yes → **Project** (`.claude/skills/` or `.claude/agents/`)

If you can't answer both questions cleanly, the thing you're trying to build is probably too broad. Narrow it first.

---

## Skills — Decision Rules

### When to create a skill
- You type the same prompt more than once a day
- The workflow has a consistent structure that doesn't change between uses
- You want it available via a single invocation across projects

### Global vs project scope
| Make it global | Make it project-scoped |
|---|---|
| No project-specific knowledge needed | Needs to know this codebase's structure |
| You want it in every project | It would break or be wrong in another project |
| Examples: `/commit`, `/review-pr`, `/security-review`, `/simplify` | Examples: seed-db, run-migration, api-smoke-test |

### How to write a good skill
1. `description` field = a **model trigger**, not a label. Write: "when should I fire?" not "what do I do?"
2. Add a `Gotchas` section immediately — one entry minimum. The failure modes teach more than the happy path.
3. Don't give step-by-step instructions. Give goals and constraints. Let Claude adapt.
4. Don't state the obvious — every line should push Claude *outside* its default behavior.
5. If the skill needs isolation, use `context: fork` — main session only sees the final result.
6. Include scripts/boilerplate in subdirectories so Claude composes, not reconstructs.

### Common mistakes to avoid
- `description: "Simplifies code"` — this is a label, not a trigger. Write: `"Use when the user asks to simplify, refactor for clarity, or reduce complexity"`
- Putting project-specific paths or commands in a global skill — it will silently fail in other projects
- Writing a skill that does 3 different things — split it into 3 skills

---

## Subagents — Decision Rules

### When to create a subagent
- The task should not pollute your working context (review ≠ implementation)
- You need test-time compute (writer agent + reviewer agent = better output than one agent doing both)
- You need parallelism — multiple agents on different parts simultaneously
- The task needs different permissions or a different model than your main session

### Subagents are always project-scoped
There are no global subagents. `.claude/agents/` is always project-local.
Keep **templates** in `swe-brain/wiki/analyses/` for stamping out into new projects — that's the pattern.

### How to write a good subagent
1. **Narrow scope** — `auth-migration-agent` beats `backend-engineer`. Broad agents degrade into general assistants.
2. Specify tools and permissions explicitly — don't inherit everything from parent
3. Give it a clear success condition — what does "done" look like for this agent?
4. No step-by-step instructions — same rule as skills. Goals and constraints only.

### Common mistakes to avoid
- Creating a subagent for something a skill with `context: fork` would handle fine — subagents have more overhead
- Generic role names: `backend-agent`, `frontend-agent` — these are too broad to be useful
- Not specifying permissions — the agent inherits everything and becomes a security risk in prod workflows

---

## Project 1: Full-Stack To-Do App (MongoDB + Frontend)

### Stack assumptions
- Backend: Python (Django or FastAPI) or Node
- Database: MongoDB
- Frontend: needs to be "pretty" — implies a component library (Bootstrap, Tailwind, or similar)
- Deployment target: Docker + likely K8s or a cloud provider

### Global skills to use (build once, use here and everywhere)
These should already exist by the time you start this project:

| Skill | Trigger | What it does |
|---|---|---|
| `/commit` | "commit", "create a commit" | Writes commit messages in your style, stages correctly |
| `/review-pr` | "review this PR", "review my changes" | Code review with your quality bar |
| `/security-review` | "security check", "check for vulnerabilities" | OWASP top-10 scan before merge |
| `/simplify` | "simplify this", "refactor for clarity" | Reduces complexity without changing behavior |

> [!warning]
> Do not start this project without `/commit` and `/security-review` already working globally. MongoDB + web app = injection attack surface. Security review is not optional.

### Project subagents — create these on day 1

```
.claude/agents/
  qa-agent.md
  migration-agent.md
  frontend-agent.md
```

**qa-agent.md**
- Scope: runs tests, checks for regressions before every PR merge
- Tools: read files, run tests, read git diff
- Success condition: all tests pass, no new failures introduced, coverage not decreased
- Gotcha: must be told which test runner to use (pytest, jest, etc.) — don't assume

**migration-agent.md**
- Scope: MongoDB schema changes only — adding fields, indexes, restructuring documents
- Tools: read schema files, read existing models, propose migration script
- Constraint: never drops fields without explicit confirmation. Never touches data in place without a backup check.
- Gotcha: MongoDB is schemaless but your ODM (Mongoose/PyMongo/Motor) is not — the agent must be aware of your model definitions

**frontend-agent.md**
- Scope: reviews UI consistency, component usage, accessibility basics
- Tools: read component files, read CSS/style files
- Success condition: components use the design system correctly, no inline styles that override the system, alt text on images
- Gotcha: this agent has no browser — it reviews code, it does not see the rendered result. Don't ask it to verify visual appearance.

### Project skills (if needed, create as you go)
- `seed-db` — loads test fixtures into MongoDB (project-specific, not global)
- `api-smoke-test` — hits key endpoints and checks responses

### What NOT to build yet
- An agent generator skill — you need more experience first (see below)
- A deployment agent — get the app working locally first, then add deployment tooling

---

## Project 2: Self-Testing / Learning App

### What this app actually is
A system that: generates learning content on a topic → quizzes the user → evaluates answers → suggests next topics. The app *itself* uses agents internally. Your Claude Code tooling is a second layer of agents on top of that.

This is the more architecturally complex project. Do project 1 first.

### Stack assumptions
- Backend: Python (FastAPI or Django)
- Content source: swe-brain wiki pages feed the content-agent
- Quiz format: TBD (CLI, web, or both)
- Topics: Docker, K8s, algorithms, databases, backend fundamentals, deployment

### Global skills (same as project 1, already exist)

### App-internal agents (these are part of the product, not your tooling)

```
.claude/agents/
  content-agent.md     ← generates learning material on a topic
  quiz-agent.md        ← generates questions from content at varying difficulty
  evaluator-agent.md   ← grades answers, explains gaps, recommends next topic
  qa-agent.md          ← tests the app itself (separate from the app's internal agents)
```

**content-agent.md**
- Scope: given a topic name, produces structured learning material (concept + example + common mistake)
- Input: topic string + difficulty level (beginner / intermediate / advanced)
- Output: structured markdown that quiz-agent can consume
- Source: draws from swe-brain wiki pages when available — [[topics/algorithms]], [[entities/docker]], [[entities/kubernetes]], etc.
- Gotcha: content must be grounded in your wiki, not hallucinated. Add a source-citation requirement.

**quiz-agent.md**
- Scope: given content-agent output, generates N questions at the requested difficulty
- Question types: multiple choice, fill-in-the-blank, "what's wrong with this code"
- Constraint: questions must be answerable from the content provided — no out-of-scope questions
- Gotcha: difficulty calibration is hard. Start with MCQ only, add code questions later.

**evaluator-agent.md**
- Scope: given a question + user answer, produces: correct/incorrect, explanation, what to study next
- Constraint: never just say "wrong" — always explain why and cite the concept
- Gotcha: for code questions, evaluator needs to actually run the code or reason carefully about it — specify which

**qa-agent.md**
- Scope: tests the *app itself* — API endpoints, agent orchestration, data flow
- This is different from the app's internal agents — this agent tests that the system works
- Same pattern as project 1's qa-agent

### What swe-brain enables here
The content-agent can be bootstrapped directly from the wiki. When you start a quiz session on "Docker deployment", the content-agent reads `wiki/entities/docker.md` and `wiki/concepts/deployment-strategies.md` and generates material from your own notes. This means the quiz quality improves as your wiki improves — strong incentive to keep ingesting.

### What NOT to build yet
- Don't build the evaluator-agent until content-agent and quiz-agent are working — you need real output to evaluate
- Don't add voice/UI until the core loop (content → quiz → evaluate) works in CLI

---

## The Agent Generator Skill — When to Build It

> [!important]
> Do not build this until you've manually written agents for both projects above.

**What it would do:** Read your project structure and swe-brain wiki, generate `.claude/agents/*.md` files tailored to the project type.

**Why wait:** If you build the generator before you've written 3-4 agents manually, the templates will encode patterns you haven't validated. You won't know what a good `qa-agent` looks like in your style until you've written one and seen it fail.

**When you're ready (after both projects):**
1. Notice what's boilerplate across your agents
2. Notice what's genuinely project-specific
3. Build the generator skill that stamps out the boilerplate and asks questions to fill the project-specific parts
4. File the generator as a global skill — it has no project-specific knowledge

---

## The Build Order

```
Step 1: Build global skills first
  → /commit, /review-pr, /security-review, /simplify
  → These travel to every project. Build them once.

Step 2: Start Project 1 (to-do app)
  → Create qa-agent, migration-agent, frontend-agent manually
  → Use project skills only where the global ones don't fit
  → Take notes on what the agents do well and where they fail

Step 3: Start Project 2 (self-testing app)
  → Create content-agent, quiz-agent, evaluator-agent, qa-agent
  → Wire content-agent to swe-brain wiki pages
  → Note: more complex — do not start until Project 1 is functional

Step 4: Build the agent generator skill
  → Extract boilerplate from the agents you wrote in Steps 2-3
  → Build a skill that asks the right questions and stamps out the templates
  → Promote to ~/.claude/skills/ (global)

Step 5: Keep updating this analysis page
  → What worked, what failed, what the real Gotchas were
  → This becomes your playbook for every project after
```

---

## Red Flags — Signs You're Doing It Wrong

- **Agent does too much** — if you can't name what it does in 5 words, split it
- **Skill has step-by-step instructions** — rewrite as goals + constraints
- **Global skill with hardcoded paths** — it will silently fail in other projects
- **Building an agent for something a skill handles** — extra overhead for no gain
- **Building the generator before writing agents manually** — you'll template the wrong thing
- **Subagent named `backend-agent` or `frontend-agent`** — too broad, will degrade to general assistant
- **CLAUDE.md growing past 200 lines** — split into `.claude/rules/` before it gets ignored

---

## Related Pages

- [[entities/claude-code]] — primitives reference, decision matrix, settings scopes
- [[topics/agentic-engineering]] — workflow patterns, context management, multi-project strategy
- [[concepts/twelve-factor-app]] — stateless principles apply to agent design
- [[entities/docker]] — containerization for reproducible agent environments
- [[entities/mongodb]] — schema patterns for the to-do app
- [[topics/monitoring-observability]] — observe agent behavior in production
