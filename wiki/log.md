# Wiki Log

## [2026-05-15] lint | health-check
Issues found and fixed:
1. **BROKEN LINKS (5)** — `[[JVM]]` in entities/java.md (removed — no standalone JVM page; mention is enough); `[[microservices]]` ×2 in concepts/twelve-factor-app.md (corrected to `[[entities/microservices]]`); `[[wiki/index]]` + `[[wiki/overview]]` ×2 in log.md old entries (corrected to `[[index]]` + `[[overview]]`); `[[OOP]]` in topics/python.md gap callout (updated to `[[concepts/java-oop]]` + noted Python OOP still missing).
2. **Stale overview.md** — Knowledge Gaps removed "Spring Boot / Java web frameworks" (now covered); added Java/Spring row to Current Shape table; added Spring to Active Threads; gap updated to JPA/Security/Testing.
3. **Missing cross-references in new spring sections** — entities/spring.md: Application Configuration now links to `[[concepts/twelve-factor-app]]` (Factor III); Exception Handling now links to `[[concepts/rest-api]]` (status codes); Embedded Servers now links to `[[entities/docker]]` + `[[entities/microservices]]`.
4. **Stale gap in topics/python.md** — Django/Flask/FastAPI gap callout corrected (all three are now ingested).
Low-inbound pages checked: analyses/skill-teach (1 — acceptable for a skill record), index/log/overview (meta pages — intentionally low).
Suggested future sources: Spring Data JPA tutorial, Spring Security quickstart, Python OOP advanced patterns, GitHub Actions CI/CD guide, dynamic programming problem set.

---

## [2026-05-15] ingest | spring-boot-advanced-notes
Sources: Spring Boot Structure.md, Spring Example on CLI.md, Spring REST API example.md, Managing springboot app.md, Skills Network Editor 1 1.md
Pages created: [[concepts/spring-rest-api]] (ResponseEntity<T> pattern, Optional<T> for 404, full CRUD controller, service layer with @Service, model POJO structure, key annotation quick-reference table, Maven run commands)
Pages updated: [[entities/spring]] (added: Project Structure section with package layout; Application Configuration section — properties vs YAML, profiles; Logging section — logback/slf4j, Logger declaration, per-package log levels; Exception Handling section — @ExceptionHandler + @ControllerAdvice with examples; Embedded Servers section — Tomcat/Jetty/Undertow comparison, WAR vs JAR rationale, config properties; Maven Run Commands section — clean install/exec:java/spring-boot:run/java -jar; updated gap callout); [[concepts/spring-annotations]] (updated gap callout — noted @Service/@Repository/@RequestBody now covered in spring-rest-api; added back-link); [[concepts/rest-api]] (added back-link to spring-rest-api for Spring/Java implementation)
Files skipped: Skills Network Editor 9.md (exact duplicate of Skills Network Editor 1 1.md)
Key additions: ResponseEntity<T> wrapping status + body; Optional<T>.map().orElseGet() for clean 404 handling; controller/service/model separation with code examples; @ControllerAdvice for global exception handling; embedded server comparison table (Tomcat/Jetty/Undertow); application.yml nested config pattern; LoggerFactory.getLogger() declaration pattern; mvn exec:java vs mvn spring-boot:run distinction.

---

## [2026-05-13] ingest | spring-framework-coursework-notes
Sources: Defining Spring boot Java.md, Maving with Sprint -Java-.md, Skills Network Editor 5.md, Skills Network Editor 6.md, Skills Network Editor 7.md, Skills Network Editor 8.md, Spring Boot.md, Spring Initializr.md, Spring annotations.md, Spring highlights.md, essential spring concepts.md
Pages created: [[concepts/spring-annotations]] (full annotation reference — @Component/@Controller/@RestController/@Autowired/@Bean/@Configuration/HTTP mapping annotations; classified by placement level; @Controller vs @RestController decision table), [[concepts/maven]] (pom.xml structure: coordinates/deps/build/repos/properties/profiles; CLI command reference; build lifecycle phases; IntelliJ integration; minimal Spring Boot pom.xml)
Pages updated: [[entities/spring]] (added: Beans/Application Context/IoC/Autowiring concepts deep dive; Spring Boot feature table — auto-config/embedded server/Actuator/externalized config; Spring Framework vs Spring Boot comparison table; Spring Initializr step-by-step workflow; Maven project setup with XML-based and annotation-based DI Hello World examples; links to new concept pages; updated gap callout)
Files skipped: none — all 11 files had substantive content
Key additions: IoC/DI/Autowiring conceptual model clarified; ClassPathXmlApplicationContext vs AnnotationConfigApplicationContext patterns; @RestController = @Controller + @ResponseBody explained; pom.xml section-by-section breakdown with profiles; Maven lifecycle phase ordering; Spring Initializr 7-step workflow.

---

## [2026-05-13] ingest | html-css-notes + java-collections-notes + java-spring-notes
Sources: css.md, html skills network.md, skills network html.md, Skills Network Editor 4.md, Java Collections.md, Java Spring.md
Pages created: [[entities/html]] (HTML5 structure, common elements, semantic tags, embedding), [[concepts/css-flexbox]] (Flexbox container/item properties + patterns), [[entities/spring]] (Spring ecosystem overview — Core/MVC/Boot/Security/Data/Cloud)
Pages updated: [[entities/java]] (added Collections Framework section: List/Set/Map with ArrayList/LinkedList/HashSet/TreeSet/HashMap/TreeMap; updated gap callout to point to spring entity), [[entities/bootstrap]] (added back-links to html and css-flexbox)
Key additions: Flexbox property reference with all 8 container/item props; HTML5 semantic tag decision table (section vs article); Spring Boot @RestController pattern; JCF ArrayList vs LinkedList/HashSet vs TreeSet/HashMap vs TreeMap comparison tables; Collections.sort with Comparator + lambda patterns.
Files skipped: CLAUDE 1.md (project CLAUDE.md file — not knowledge content), Claude.md (Claude Code settings notes — already covered in entities/claude-code)

---

## [2026-04-26] ingest | java-coursework-notes
Sources: Java-Course.md, java Escosystem.md, JRE.md, Java Comments.md, Java development.md, Java SQL.md, exceptions.md, package.md, Skills Network Editor.md (inheritance), Skills Network Editor 1.md (polymorphism), Skills Network Editor 2.md (interfaces/abstract classes), Skills Network Editor 3.md (inner classes)
Pages created: [[concepts/java-oop]]
Pages updated: [[entities/java]] (added ecosystem JDK/JRE/JVM, dev workflow, packages, exception handling, JDBC; updated gap callout), [[concepts/sql]] (added JDBC back-link)
Key additions: Full JDK/JRE/JVM breakdown; javac/classpath dev commands; Java standard library packages; checked/unchecked/error exception taxonomy; JDBC boilerplate with try/finally close pattern; OOP concept page covering single/multilevel/hierarchical inheritance, method overriding, dynamic dispatch, compile-time vs runtime polymorphism, interface vs abstract class decision table, all four inner class types.
Files skipped: JAVA SPRINGBOOT.md (empty), Java.md (still TOC — links to ingested files)

---

Append-only chronological record of all wiki operations.  
Parse with: `grep "^## \[" wiki/log.md | tail -10`

---

## [2026-04-15] skill-create | teach
Skill: teach — global skill for generating tutorial-style codebase teaching documents, calibrated against the user's wiki knowledge index
Wiki pages used: [[topics/agentic-engineering]], [[entities/claude-code]]
Skill filed to: ~/.claude/skills/teach/SKILL.md
Analysis page: [[analyses/skill-teach]]

---

## [2026-04-14] skill-create | commit
Skill: commit — global skill for clean, safe git commits with conventional commits format, security scan, dry-run mode, and correct attribution
Wiki pages used: [[entities/git]], [[entities/claude-code]], [[topics/agentic-engineering]]
Skill filed to: ~/.claude/skills/commit/SKILL.md
Analysis page: [[analyses/skill-commit]]

---

## [2026-04-14] ingest | create-custom-subagents-docs + designing-effective-subagents-skilljar
Source: Create custom subagents.md (official Claude Code docs), Designing effective subagents.md (Anthropic Skilljar course)
Pages created: [[concepts/subagent-design]]
Pages updated: [[entities/claude-code]] (added subagent-design link), [[topics/agentic-engineering]] (added subagent-design link)
Key additions: Full subagent config reference (all frontmatter fields, scope/priority table, tool allowlist/denylist, permission modes, MCP scoping, hooks in frontmatter vs settings.json, persistent memory scopes); design patterns (description shapes input prompts, structured output format prevents runaway turns, obstacles section, tool limiting); invocation patterns (@-mention, --agent flag, background vs foreground); chaining/parallelism/resuming.

---

## [2026-04-14] query | agentic-project-blueprint
Question: When to use skills vs subagents, global vs project scope, and how to apply this to a full-stack to-do app and a self-testing learning app
Pages read: [[entities/claude-code]], [[topics/agentic-engineering]]
Answer filed: [[analyses/agentic-project-blueprint]]

---

## [2026-04-14] ingest | claude-code-best-practice-notes
Source: shanraisshan_claude-code-best-practice_...md (GitHub repo clipping — agentic engineering guide)
Pages created: [[entities/claude-code]], [[topics/agentic-engineering]]
Pages updated (meta): index.md, log.md
Key additions: Full Claude Code primitive reference (Subagents vs Commands vs Skills vs Hooks decision matrix); multi-project skill library strategy; agentic workflow patterns (Research→Plan→Execute→Review→Ship); 69 tips distilled to highest-signal practices; swe-brain role as knowledge substrate for skill creation

---

## [2026-04-14] ingest | batch-remaining-raw-files
Sources: ~30 remaining raw files (Django Admin/Auth/Static/Settings, algorithms supplements, DevOps, monitoring tools, security tools, SDLC docs, misc)
Strategy: Supplements added to existing pages where possible; new pages created for distinct concepts (deployment strategies, OSI, NoSQL, serverless, UML, OpenShift, Bootstrap, Java stub). Image-heavy files and stub-only files skipped.
Pages updated (9): django.md (admin/auth/static/settings), graph-algorithms.md (topo sort/Floyd-Warshall/Kruskal's), sorting-algorithms.md (radix/shell), kubernetes.md (kubectl ref/rollout), monitoring-observability.md (Prometheus/Grafana/OTel setup), security.md (SSRF/Nmap/Snyk/OpenSSL/pass), linux-bash.md (system/file/text/network cmds), sdlc.md (docs/SRS/UML/arch patterns)
Pages created (9): [[concepts/deployment-strategies]], [[entities/openshift]], [[concepts/serverless]], [[concepts/osi-model]], [[concepts/nosql]], [[concepts/uml]], [[entities/java]], [[entities/bootstrap]], [[analyses/ibm-backend-capstone]]
Pages updated (meta): index.md, log.md, overview.md
Files skipped: capstone.md (mostly screenshots), git.md (empty), Java.md (TOC), WEBDEV.md (TOC), bootstrap.md (folded into java.md), c++.md (empty), cursos.md (TOC), Programming Languages.md (TOC), Finance Tracker Backend.md (project log/outputs only), Instana.md (config snippets only)
Continuation doc: INGEST_CONTINUATION.md deleted — all raw files processed

---

## [2026-04-14] ingest | batch-ibm-backend-and-algorithms
Sources: ~60 new raw files (Django x9, Docker, K8s, Flask, FastAPI, SQL, MongoDB, Git, Linux, Microservices, API, DevSecOps, Monitoring, SDLC, sorting algorithms, graph algorithms, security attacks)
Strategy: Consolidated Django 9 files → 2 pages; algorithm files → 2 concept pages + 1 topic hub; security glossary → 2 wiki pages; TOC-only files skipped
Pages created (18): [[entities/django]], [[entities/django-orm]], [[entities/docker]], [[entities/kubernetes]], [[entities/flask]], [[entities/fastapi]], [[entities/mongodb]], [[entities/git]], [[entities/linux-bash]], [[concepts/sql]], [[concepts/sorting-algorithms]], [[concepts/graph-algorithms]], [[concepts/rest-api]], [[concepts/web-security-attacks]], [[topics/algorithms]], [[topics/security]], [[topics/sdlc]], [[topics/monitoring-observability]]
Pages updated (1): [[entities/microservices]] (was stub, now full)
Pages updated (meta): index.md
Pending at end of session: ~30 files — see INGEST_CONTINUATION.md

---

## [2026-04-13] ingest | batch-python-coursework
Sources: 33 raw files (Python study notes, IBM coursework, built-in function docs)
Strategy: 6 pure-TOC/empty files skipped; 12 built-in function files consolidated into one page; Open.md+different files.md consolidated; engine.md folded into sqlalchemy.md
Pages created (16): [[topics/python]], [[topics/data-python]], [[concepts/python-builtins]], [[concepts/python-generators-iterators]], [[concepts/python-io]], [[concepts/regex]], [[concepts/python-testing]], [[entities/numpy]], [[entities/pandas]], [[entities/matplotlib]], [[entities/sqlalchemy]], [[entities/requests-lib]], [[entities/beautifulsoup]], [[entities/pyodide]], [[entities/microservices]] (existed, kept), [[concepts/twelve-factor-app]] (existed, kept)
Pages updated: [[index]], [[overview]]
Key additions: Python ecosystem well-seeded. Major gaps flagged: Django/FastAPI/Flask not ingested, DS&A entirely absent, Docker/K8s not ingested.

---

## [2026-04-13] schema-update | opt-in-wiki-enrichment
Operation: Reverted skill-creator auto-enrichment to opt-in only
Reason: Token cost fires on every invocation; ROI is near-zero until wiki contains personal/specific knowledge not in Claude training
Also: Created global ~/.claude/CLAUDE.md with cross-project instructions, token-efficiency mandate, and profile section
CLAUDE.md swe-brain updated to v1.2 — clarified enrichment is opt-in

---

## [2026-04-13] schema-update | skill-creation-operation
Operation: CLAUDE.md updated to v1.1 — added Operation 0: Skill Creation
Also updated: global skill-creator (~/.claude/skills/skill-creator/SKILL.md) to add swe-brain knowledge enrichment step in Interview and Research phase
Effect: Skill creation from any project will now automatically check for and read relevant wiki pages before drafting

---

## [2026-04-13] ingest | twelve-factor-app-notes
Source: raw/12 factor app methodology.md (personal notes)
Pages created: [[concepts/twelve-factor-app]], [[entities/microservices]]
Pages updated: [[index]], [[overview]]
Key additions: Full breakdown of all 12 factors with callouts for warnings, contradictions, and gaps. Microservices stub created from source reference. Identified 5 gap pages to create on future ingests (stateless-architecture, immutable-infrastructure, environment-variables, cloud-native, secrets-management).

---

## [2026-04-13] init | swe-main-brain
Operation: initialization
Files created: CLAUDE.md, wiki/index.md, wiki/log.md, wiki/overview.md
Structure: raw/, wiki/concepts/, wiki/entities/, wiki/topics/, wiki/analyses/, raw/assets/
Notes: Wiki bootstrapped from the LLM Wiki pattern. Ready for first ingest.
