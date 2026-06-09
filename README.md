# Pavlo Soletskyi — Documentation Engineer · Senior Technical Writer

Documentation engineer and senior technical writer who owns developer documentation end-to-end as a product — from getting-started guides, conceptual docs, and OpenAPI / API references through long-term maintenance — and builds the docs-as-code toolchain that keeps it accurate as product velocity scales. Built CI/CD-integrated documentation pipelines, a custom build-tool plugin that auto-generates API contracts from source, and autonomous AI agents that produce references, architecture diagrams, READMEs, and business requirements directly from microservice codebases, with CI guardrails that prevent documentation drift and regressions. 5+ years of overall experience, including ~4 in technical and ISO 13485-regulated documentation, plus cross-functional team leadership.

---

## Portfolio Samples

This repository contains documentation samples organized by category. Each sample demonstrates a different documentation type used in modern software development.

| Category | Sample | Description |
|---|---|---|
| **Software Requirements** | [SRS — Patient Portal](software-requirements/srs-patient-portal.md) | Full SRS with functional/non-functional requirements, traceability matrix, and acceptance criteria for a healthcare patient portal |
| **Software Design** | [SDD — Notification Service](software-design/design-doc-notification-service.md) | Microservice design document with architecture diagrams, data models, API contracts, sequence flows, and retry strategies |
| **Architecture** | [ADR-001 — Event-Driven Messaging](architecture/adr-001-event-driven-messaging.md) | Architecture Decision Record evaluating RabbitMQ vs. Kafka for inter-service communication |
| **API Documentation** | [REST API — Scheduling Service](api-documentation/rest-api-reference-scheduling.md) | REST API reference with endpoint specs, request/response examples, error handling, rate limiting, and webhooks |
| **Getting Started** | [Quickstart — Scheduling API](getting-started/quickstart-scheduling-api.md) | Developer quickstart guide: authentication, provider search, slot retrieval, booking, and webhook integration in ~15 minutes |
| **CI/CD Pipeline** | [CI/CD Documentation Pipeline](ci-cd-pipeline/ci-cd-docs-pipeline.md) | Docs-as-code pipeline design: custom Gradle plugin for OpenAPI generation, 5 autonomous AI agents, reliability guardrails, and portal publishing across 120 microservices |
| **Validation** | [CSV Plan — Project Toolset](validation/csv-plan-project-tools.md) | Computerized System Validation Plan for regulated medical device tooling (ISO 13485, GAMP 5) with IQ/OQ/PQ protocols, risk-based validation tiers, and change control |
| **Runbooks** | [Runbook — Notification Service](runbooks/runbook-notification-service.md) | Operations runbook with alert response procedures, diagnosis steps, common operations, and monitoring dashboards |
| **Release Notes** | [Release Notes — v2.4](release-notes/release-notes-v2.4.md) | Release notes covering new features, improvements, bug fixes, deprecations, known issues, and deployment instructions |
| **Testing** | [Test Cases — Portal Authentication](testing/test-cases-patient-portal-auth.md) | Structured test cases for authentication flows with preconditions, steps, expected results, and requirement traceability |
| **Style Guide** | [Documentation Style Guide](style-guide/documentation-style-guide.md) | Writing standards covering voice/tone, terminology, formatting, Markdown conventions, and review checklists |
| **OpenAPI** | [OpenAPI-First REST Docs](https://github.com/soletp2/openapi-example) | OpenAPI 3.0 spec with Java annotations, Swagger UI, and live demo *(separate repo)* |
| **Microservices** | [Microservice Domain Docs](https://github.com/soletp2/microservice-documentation-examples) | Checkout & Orders Service design document with endpoints, data flow, and architecture *(separate repo)* |

---

## What I Document

### Product & Engineering Documentation (end-to-end)

- **Software requirements:** SRS, functional & non-functional requirements, requirement traceability
- **Software design:** system/module design docs, interface specs, architecture narratives
- **Testing & verification:** test design documentation, test cases, review reports
- **Diagrams** (UML + system views): sequence diagrams, flow diagrams, use case diagrams, architecture diagrams

### Regulated Documentation for Medical Device Software

- SOP-aligned documentation (QMS-driven workflows)
- Validation deliverables: Software Validation Plans, Tool Validation Plans, Computerized System Validation (CSV) Plans
- Risk & change documentation: risk management reports, change impact analysis

### API & Microservices Documentation

- **OpenAPI documentation** from source: writing OpenAPI annotations directly in Java, producing OpenAPI definitions and documenting REST controllers
- **Microservices documentation:** domain documentation, service responsibilities and boundaries, interaction contracts, flows, and architecture views

### Educational Technical Content (docs-as-code)

- Authoring and maintaining Markdown-based learning content for Python, Java, JavaScript, QA, DevOps
- Developing style guidance: unified style guide, tone-of-voice updates, documentation guidelines and streamlined review process

---

## Experience Snapshot

### Senior Technical Writer — GridDynamics
*July 2025 – Present*

- Designed and integrated an AI-driven docs-as-code pipeline into the CI/CD workflow that regenerates developer documentation on every build across 120 microservices, keeping references continuously in sync with the codebase and eliminating manual documentation drift
- Built a custom Gradle plugin (Groovy plugin layer, core tasks and logic in Java) that auto-generates OpenAPI contracts directly from annotated Java code, removing manual API-contract authoring across 85 REST services
- Developed five autonomous AI-agent capabilities powering the pipeline: per-service README generation; service- and system-level architecture diagramming; automated publishing of generated docs to the internal developer portal; business-requirements extraction from REST controller logic; and AGENT.md authoring to standardize how AI coding agents interpret the codebase
- Engineered reliability guardrails for the pipeline — concurrency / race-condition handling on parallel writes, a three-layer loop-prevention strategy, and token-quota controls — so automated documentation is safe to run on every CI execution
- Authored OpenAPI reference documentation and software design docs (system- to service-level), validated through structured SME interviews, paired with hand-built flow, sequence, and architecture diagrams

### Project Manager & Technical Writer — GlobalLogic
*November 2021 – July 2025 · Regulated Medical Robotics*

**Technical Writing:**
- Authored Design Specification Documents (DSDs), System Requirement Specifications (SRS), Computerized System Validation Plans, Software Development Plans, and Code Review Reports to ISO 13485 standards; owned software and interface design documentation for the team's modules
- Created detailed test cases, risk-management reports, and change-impact analyses; led validation processes for project tools, apps, and demos
- Defined documentation strategy, built rules and templates for new-project documentation, and trained software teams on technical-documentation best practices

**Project Management:**
- Led a cross-functional team of **14 software developers** — sprint planning, risk assessment, resource allocation; translated client needs into structured tasks and presented and defended team proposals to the client
- Verified team-wide compliance with ISO 13485, QMS, and SOPs; managed Gantt charts, RACI matrices, and risk matrices

### Technical Writer (Part-time) — Mate Academy
*March 2024 – April 2025*

- Created, edited, and proofread technical educational content for Python, Java, JS, DevOps, and QA courses (Ukrainian and English audiences) using Markdown and Git (docs-as-code)
- Built a unified style guide and documentation guidelines for IT courses, implemented an updated tone of voice, and streamlined the review process

### Marketing Manager & Copywriter — EngSchool
*September 2020 – August 2021*

- Produced monthly content plans, commercial scripts, blog posts, and competitor analysis; established influencer partnerships

---

## Docs Tooling & Automation

I build the tooling that keeps documentation accurate at scale:

- **CI/CD documentation pipelines** — designed an AI-driven docs-as-code pipeline integrated into CI/CD that regenerates developer documentation on every build across 120 microservices
- **Build-tool plugin development** — built a custom Gradle plugin (Groovy + Java) that auto-generates OpenAPI contracts from annotated source code across 85 REST services
- **Autonomous AI agents** — developed five AI-agent capabilities: README generation, architecture diagramming, portal publishing, business-requirements extraction, and AGENT.md authoring
- **Reliability guardrails** — concurrency / race-condition handling, three-layer loop prevention, and token-quota controls to make automated documentation safe for every CI execution

---

## Skills

- **Developer Documentation:** Developer docs as a product, API & SDK reference, OpenAPI / Swagger, Postman, getting-started & conceptual guides, troubleshooting docs, information architecture, content design, technical writing, docs-as-code, Markdown, Confluence, developer portals, technical translation
- **Docs Tooling & Automation:** CI/CD documentation pipelines, CI checks & guardrails, build-tool plugin development (Gradle, Maven), reference-documentation automation, AI / LLM pipeline integration, AI-agent development (AGENT.md), Git
- **Engineering:** Java, Groovy, Python, HTML
- **Diagrams & Modeling:** UML, flow / sequence / architecture diagrams, Figma
- **Process & Leadership:** Agile & Waterfall, SDLC, JIRA, ISO 13485 / QMS / SOP, risk management, change control, RACI & Gantt, stakeholder management, team leadership (14 FTE)

---

## Education

- **Lviv Polytechnic University** — Applied Linguistics (Bachelors), graduated June 2024
- **Diablo Valley College** — Summer Educational Online Program (July 2021)

---

## Leadership & Languages

- **Pobachymos Foundation** — Project Manager, charity auctions across Ukraine (May 2023 – March 2024)
- **Languages:** English (full professional) · German (limited working) · Ukrainian (native)

---

## Contact

- **Email:** pavlosoletskyy@gmail.com
- **Phone:** +380 73 507 2387
- **Location:** Ukraine / Italy (EU) · open to relocation
