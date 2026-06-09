# Wiki Index

Content catalog for swe-main-brain. Updated on every ingest.

---

## Overview

| Page | Summary |
|------|---------|
| [[overview]] | High-level synthesis of everything in the wiki |

---

## Topics

| Page | Summary | Sources |
|------|---------|---------|
| [[topics/python]] | Hub — all Python subtopics | python-notes + many |
| [[topics/data-python]] | NumPy + Pandas + Matplotlib stack | numpy/pandas/matplotlib-notes |
| [[topics/algorithms]] | DS&A hub — sorting, graphs, gaps for interview prep | algorithms-notes |
| [[topics/sdlc]] | SDLC phases, methodologies, roles, architecture, deployment, docs, UML, arch patterns | sdlc-notes |
| [[topics/security]] | DevSecOps, OWASP, crypto, Nmap, OpenSSL, pass, SNYK, SSRF | devsecops-notes |
| [[topics/monitoring-observability]] | Golden signals, pillars, RUM/Synthetic, Prometheus/Grafana/OTel setup | monitoring-notes |
| [[topics/agentic-engineering]] | Agentic workflow patterns, multi-project skill/subagent strategy, context management | claude-code-best-practice-notes |

---

## Concepts

| Page | Summary | Sources |
|------|---------|---------|
| [[concepts/twelve-factor-app]] | 12 rules for portable, scalable SaaS apps | twelve-factor-app-notes |
| [[concepts/python-builtins]] | iter, map, filter, sorted, max, enumerate, getattr, isinstance, divmod, print, reversed | builtins-notes |
| [[concepts/python-generators-iterators]] | Generators, magic methods, LRU cache, list slicing quirks | python-notes |
| [[concepts/python-io]] | File I/O modes, open() methods, JSON/CSV/XML | python-io-notes |
| [[concepts/regex]] | Python `re` — search, findall, split, sub; sequences, quantifiers | regex-notes |
| [[concepts/python-testing]] | unittest — structure, assertions, setUp/tearDown | unittest-notes |
| [[concepts/sql]] | SELECT/INSERT/UPDATE/DELETE, JOINs, GROUP BY, DDL | sql-notes |
| [[concepts/nosql]] | Key-value, document, column, graph NoSQL types — strengths/weaknesses | mongodb-notes |
| [[concepts/sorting-algorithms]] | Selection, Insertion, Merge, Quick Sort, Shell Sort, Radix Sort — complexity + Java code | algorithms-notes |
| [[concepts/graph-algorithms]] | BFS, DFS, Dijkstra, Bellman-Ford, Topo Sort, Floyd-Warshall, Kruskal's MST | algorithms-notes |
| [[concepts/rest-api]] | HTTP methods, status codes, URL structure, REST principles | api-notes |
| [[concepts/web-security-attacks]] | XSS, SQL injection, SSRF, CORS — types, examples, defenses | devsecops-notes |
| [[concepts/deployment-strategies]] | Recreate, Rolling, Blue/Green, Canary, A/B, Shadow — trade-offs | kubernetes-notes |
| [[concepts/osi-model]] | 7 OSI layers — responsibilities and practical relevance | devsecops-notes |
| [[concepts/serverless]] | FaaS concept — no server management, auto-scale, pay-per-use | kubernetes-notes |
| [[concepts/uml]] | UML diagram types — structural vs behavioral, class diagram elements | sdlc-notes |
| [[concepts/subagent-design]] | Full config reference (frontmatter, scopes, tool access, hooks, memory, permission modes) + design patterns for effective subagents | create-custom-subagents-docs, designing-effective-subagents-skilljar |
| [[concepts/java-oop]] | Inheritance (single/multilevel/hierarchical), method overriding, compile-time vs runtime polymorphism, interfaces vs abstract classes, inner classes | java-coursework-notes |
| [[concepts/css-flexbox]] | Flexbox layout model — container/item properties, justify-content, align-items, flex-direction, flex-wrap, common patterns | html-css-notes |
| [[concepts/spring-annotations]] | Full Spring annotation reference — @Component/@Controller/@RestController/@Autowired/@Bean/@Configuration + HTTP mapping + injection annotations; classified by placement level | spring-framework-coursework-notes |
| [[concepts/maven]] | Maven build tool — pom.xml structure (coords/deps/build/repos/props/profiles), CLI commands, lifecycle phases, IntelliJ integration | spring-framework-coursework-notes |
| [[concepts/spring-rest-api]] | Spring Boot REST patterns — ResponseEntity, Optional\<T\> for 404s, full CRUD endpoints, service layer, model POJOs, Maven run commands | spring-boot-advanced-notes |

---

## Entities

| Page                       | Summary                                                                                                  | Sources                                      |
| -------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------- |
| [[entities/microservices]] | Patterns (SPA/BFF/Strangler), anti-patterns, vs SOA                                                      | twelve-factor-app-notes, microservices-notes |
| [[entities/numpy]]         | Typed arrays, vectorized math, broadcasting, 2D ops                                                      | numpy-notes                                  |
| [[entities/pandas]]        | DataFrame/Series — read, select, filter, group, merge, save                                              | pandas-notes                                 |
| [[entities/matplotlib]]    | Python plotting — basic plots, axes, arrows                                                              | matplotlib-notes                             |
| [[entities/sqlalchemy]]    | Python ORM — engine, session, declarative models, queries                                                | sqlalchemy-notes                             |
| [[entities/django]]        | Django setup, MTV, views, routing, admin, auth, static files, settings                                   | django-notes                                 |
| [[entities/django-orm]]    | Django models, relationships (1:1, M:1, M:M), QuerySet API, aggregation                                  | django-notes                                 |
| [[entities/flask]]         | Lightweight Python web framework — routes, request/response, CORS, security                              | flask-notes                                  |
| [[entities/fastapi]]       | Async Python API framework — Pydantic models, path/query params                                          | fastapi-notes                                |
| [[entities/docker]]        | Containerization — Dockerfile, image build, CLI commands                                                 | docker-notes                                 |
| [[entities/kubernetes]]    | Container orchestration — Deployment/StatefulSet/DaemonSet, kubectl ref, rollouts                        | kubernetes-notes                             |
| [[entities/openshift]]     | Enterprise Kubernetes — BuildConfig, build triggers, oc CLI                                              | kubernetes-notes                             |
| [[entities/mongodb]]       | Document NoSQL DB — mongosh CLI, pymongo CRUD, Flask integration                                         | mongodb-notes                                |
| [[entities/git]]           | DVCS — key commands, branching, remote, undo, patches                                                    | git-notes                                    |
| [[entities/linux-bash]]    | Linux FS, shell variables, I/O redirection, scripting, cron, system/network cmds                         | linux-notes                                  |
| [[entities/java]]          | Java ecosystem (JDK/JRE/JVM), dev workflow, packages, exception handling, JDBC, DS&A patterns            | algorithms-notes, java-coursework-notes      |
| [[entities/bootstrap]]     | Bootstrap 5 CSS framework — grid, components, Django template integration                                | sdlc-notes                                   |
| [[entities/requests-lib]]  | Python HTTP client — GET, POST, params, headers                                                          | requests-notes                               |
| [[entities/beautifulsoup]] | HTML parser for web scraping                                                                             | webscraping-notes                            |
| [[entities/pyodide]]       | Python in the browser (WASM), pyfetch                                                                    | pyodide-notes                                |
| [[entities/claude-code]]   | Claude Code primitives — Subagents, Skills, Commands, Hooks; decision matrix; multi-project architecture | claude-code-best-practice-notes              |
| [[entities/html]]          | HTML5 document structure, common elements (headings/links/lists/tables/img), semantic tags (section/article/nav), embedding (audio/canvas) | html-css-notes |
| [[entities/spring]]        | Spring Framework ecosystem — Core/MVC/Boot/Security/Data/Cloud; IoC/DI/Beans/AOP deep dive; Spring Boot (auto-config, Actuator, embedded server); Spring Initializr; Maven project setup; XML vs annotation DI patterns | java-spring-notes, spring-framework-coursework-notes |

---

## Analyses

| Page | Summary | Date |
|------|---------|------|
| [[analyses/ibm-backend-capstone]] | IBM capstone — Flask/Django/MongoDB multi-service backend + K8s deploy | 2026-04-14 |
| [[analyses/agentic-project-blueprint]] | Decision reference for skills vs subagents, global vs project scope, build order for to-do app + self-testing app | 2026-04-14 |
| [[analyses/skill-commit]] | Global commit skill — conventional commits, selective staging, security scan, dry-run; 100% vs 60% baseline eval | 2026-04-14 |

---

## Source Slugs

| Slug | Raw File(s) | Date | Pages |
|------|------------|------|-------|
| twelve-factor-app-notes | 12 factor app methodology.md | 2026-04-13 | [[concepts/twelve-factor-app]], [[entities/microservices]] |
| python-notes | Python.md, generators.md, quirks.md, good to knows.md | 2026-04-13 | [[topics/python]], [[concepts/python-generators-iterators]] |
| builtins-notes | divmod/enumerate/filter/getattr/int/isInstance/iter/map/max/print/reversed/sorted/useful Functions.md | 2026-04-13 | [[concepts/python-builtins]] |
| numpy-notes | Numpy.md | 2026-04-13 | [[entities/numpy]], [[topics/data-python]] |
| pandas-notes | pandas.md | 2026-04-13 | [[entities/pandas]], [[topics/data-python]] |
| matplotlib-notes | matplotLib.md | 2026-04-13 | [[entities/matplotlib]], [[topics/data-python]] |
| sqlalchemy-notes | SQLAlchemy.md, engine.md | 2026-04-13 | [[entities/sqlalchemy]] |
| requests-notes | Requests.md | 2026-04-13 | [[entities/requests-lib]] |
| regex-notes | Regex.md | 2026-04-13 | [[concepts/regex]] |
| webscraping-notes | Web Scrapping.md | 2026-04-13 | [[entities/beautifulsoup]] |
| python-io-notes | Open.md, different files.md | 2026-04-13 | [[concepts/python-io]] |
| unittest-notes | unit-Test.md | 2026-04-13 | [[concepts/python-testing]] |
| pyodide-notes | pyodide.md | 2026-04-13 | [[entities/pyodide]] |
| django-notes | Django.md + Django Setup/ORM/ORM-Models/CRUD/views example.md | 2026-04-14 | [[entities/django]], [[entities/django-orm]] |
| docker-notes | Docker.md | 2026-04-14 | [[entities/docker]] |
| kubernetes-notes | Kubernetes.md | 2026-04-14 | [[entities/kubernetes]] |
| flask-notes | Flask.md, CORS.md | 2026-04-14 | [[entities/flask]] |
| fastapi-notes | FASTAPI.md | 2026-04-14 | [[entities/fastapi]] |
| mongodb-notes | MongoDB.md, MongoDB ORM.md | 2026-04-14 | [[entities/mongodb]] |
| sql-notes | SQL.md | 2026-04-14 | [[concepts/sql]] |
| algorithms-notes | Graphs.md, weighted graphs.md, BFS/DFS/Dijkstra/Bellman-Ford/SelectionSort/Insertion Sort/Merge Sort/Quick Sort.md | 2026-04-14 | [[topics/algorithms]], [[concepts/sorting-algorithms]], [[concepts/graph-algorithms]] |
| git-notes | Git and Github.md, git commands.md | 2026-04-14 | [[entities/git]] |
| linux-notes | Linux and Bash.md | 2026-04-14 | [[entities/linux-bash]] |
| api-notes | API.md | 2026-04-14 | [[concepts/rest-api]] |
| devsecops-notes | DevSecOps.md, XSS.md, SQLInjection.md, CORS.md | 2026-04-14 | [[topics/security]], [[concepts/web-security-attacks]] |
| monitoring-notes | Monitoring and Observability.md | 2026-04-14 | [[topics/monitoring-observability]] |
| sdlc-notes | The Software Development LifeCylcle.md, Microservices.md | 2026-04-14 | [[topics/sdlc]], [[entities/microservices]] (updated) |
| algorithms-notes (v2) | Topological sort.md, All pairs shortest path.md, minimum spanning tree.md, Radix Sort.md, Shell sort.md, Directed Graph.md, Graph-Code.md | 2026-04-14 | [[concepts/graph-algorithms]] (updated), [[concepts/sorting-algorithms]] (updated) |
| deployment-notes | deployment strategies.md, rolling updates.md, OpenShift.md, serverless.md, kubectl commands.md, K8 Gloassary.md | 2026-04-14 | [[concepts/deployment-strategies]], [[entities/openshift]], [[concepts/serverless]], [[entities/kubernetes]] (updated) |
| monitoring-notes (v2) | Grafana.md, prometheus.md, OpentTelemetry.md, SM Tools.md, Instana.md | 2026-04-14 | [[topics/monitoring-observability]] (updated) |
| security-notes (v2) | SSRF.md, Nmap.md, SNYK.md, openSSL.md, Securing Secrets with pass.md, OSI model.md | 2026-04-14 | [[topics/security]] (updated), [[concepts/osi-model]] |
| django-notes (v2) | Django ADMIN.md, Django Authentications and Authorization.md, Django Settings and Managements.md, Django static files.md | 2026-04-14 | [[entities/django]] (updated) |
| sdlc-notes (v2) | Documenting.md, SRS.md, UML diagrams.md, architectural patterns.md, class Diagrams.md | 2026-04-14 | [[topics/sdlc]] (updated), [[concepts/uml]] |
| nosql-notes | noSql.md | 2026-04-14 | [[concepts/nosql]] |
| linux-notes (v2) | comands.md | 2026-04-14 | [[entities/linux-bash]] (updated) |
| java-notes | Java.md, Helper Functions.md, Sorting Algorithms/Graphs (Java code) | 2026-04-14 | [[entities/java]] |
| java-coursework-notes | Java-Course.md, java Escosystem.md, JRE.md, Java Comments.md, Java development.md, Java SQL.md, exceptions.md, package.md, Skills Network Editor.md, Skills Network Editor 1.md, Skills Network Editor 2.md, Skills Network Editor 3.md | 2026-04-26 | [[entities/java]] (updated), [[concepts/java-oop]] |
| java-collections-notes | Java Collections.md | 2026-05-13 | [[entities/java]] (updated — Collections section) |
| java-spring-notes | Java Spring.md | 2026-05-13 | [[entities/spring]] |
| html-css-notes | css.md, html skills network.md, skills network html.md, Skills Network Editor 4.md | 2026-05-13 | [[entities/html]], [[concepts/css-flexbox]] |
| spring-framework-coursework-notes | Defining Spring boot Java.md, Maving with Sprint -Java-.md, Skills Network Editor 5.md, Skills Network Editor 6.md, Skills Network Editor 7.md, Skills Network Editor 8.md, Spring Boot.md, Spring Initializr.md, Spring annotations.md, Spring highlights.md, essential spring concepts.md | 2026-05-13 | [[concepts/spring-annotations]], [[concepts/maven]], [[entities/spring]] (updated) |
| spring-boot-advanced-notes | Spring Boot Structure.md, Spring Example on CLI.md, Spring REST API example.md, Managing springboot app.md, Skills Network Editor 1 1.md | 2026-05-15 | [[concepts/spring-rest-api]] (new), [[entities/spring]] (updated — project structure, logging, exception handling, embedded servers, Maven run commands, app config) |
| bootstrap-notes | bootstrap.md | 2026-04-14 | [[entities/bootstrap]] |
| capstone-notes | capstone project.md, Finance Tracker Backend.md | 2026-04-14 | [[analyses/ibm-backend-capstone]] |
| claude-code-best-practice-notes | shanraisshan_claude-code-best-practice_...md | 2026-04-14 | [[entities/claude-code]], [[topics/agentic-engineering]] |
| create-custom-subagents-docs | Create custom subagents.md | 2026-04-14 | [[concepts/subagent-design]] |
| designing-effective-subagents-skilljar | Designing effective subagents.md | 2026-04-14 | [[concepts/subagent-design]] |
| *(skipped)* | MySQL.md (empty), qualifications.md (empty), Projects.md (stub), Python.md (TOC), Aprendizaje/useful Functions/Sorting Algorithms/Searching Algorithms.md (TOC), IBM backend.md (TOC), DataBases.md (TOC), git.md (empty), Searching.md (empty), WEBDEV.md (TOC), c++.md (empty), cursos.md (TOC), Programming Languages.md (TOC), Django deployment.md (empty), Skills Network Editor 9.md (duplicate of Skills Network Editor 1 1.md) | — | no pages |

---

*Last updated: 2026-05-15 — concepts/spring-rest-api added; entities/spring expanded with project structure, logging, exception handling (@ExceptionHandler/@ControllerAdvice), embedded servers (Tomcat/Jetty/Undertow), Maven run commands, and application.properties/yml config*
