# CI/CD Documentation Pipeline

## Automated Docs-as-Code for Microservices — Example Platform

| Field | Value |
|---|---|
| **Document ID** | CICD-DP-2026-001 |
| **Version** | 1.0 |
| **Status** | Active |
| **Author** | Pavlo Soletskyi |
| **Last Updated** | 2026-05-15 |
| **Classification** | Portfolio Sample / Sanitized |

---

## 1. Overview

This document describes the design, architecture, and operation of the automated documentation pipeline integrated into the Example Platform CI/CD workflow. The pipeline regenerates developer documentation on every build across 120 microservices, keeping references continuously in sync with the codebase and eliminating manual documentation drift.

### 1.1 Problem Statement

Before the pipeline was introduced, the Example Platform faced the following documentation challenges:

- **Documentation drift:** API references and service docs went stale within days of code changes, with no automated mechanism to detect or correct divergence
- **Manual authoring overhead:** Technical writers manually authored and updated OpenAPI contracts for 85 REST services, creating a bottleneck that scaled linearly with service count
- **Inconsistent coverage:** Some services had thorough documentation while others had outdated or missing docs, with no visibility into coverage gaps
- **No single source of truth:** Documentation lived in wikis, Confluence pages, and scattered Markdown files with no central publishing or versioning strategy

### 1.2 Solution

An AI-driven docs-as-code pipeline embedded into the existing CI/CD workflow that:

1. **Auto-generates OpenAPI contracts** from annotated Java source code via a custom Gradle plugin
2. **Produces service-level documentation** (READMEs, architecture diagrams, business requirements) using autonomous AI agents
3. **Publishes generated artifacts** to the internal developer portal on every successful build
4. **Enforces quality guardrails** that prevent documentation regressions from reaching production

---

## 2. Pipeline Architecture

### 2.1 High-Level Flow

```text
┌─────────────┐     ┌─────────────────────┐     ┌──────────────────┐
│  Developer   │     │     CI/CD Server     │     │  Developer Portal│
│  pushes code │────>│                     │────>│                  │
└─────────────┘     │  ┌───────────────┐  │     │  Published docs  │
                    │  │ Build & Test  │  │     │  OpenAPI specs   │
                    │  └───────┬───────┘  │     │  Architecture    │
                    │          │          │     │  diagrams        │
                    │  ┌───────▼───────┐  │     └──────────────────┘
                    │  │ OpenAPI       │  │
                    │  │ Generation    │  │
                    │  │ (Gradle       │  │
                    │  │  Plugin)      │  │
                    │  └───────┬───────┘  │
                    │          │          │
                    │  ┌───────▼───────┐  │
                    │  │ AI Agent      │  │
                    │  │ Documentation │  │
                    │  │ Tasks         │  │
                    │  └───────┬───────┘  │
                    │          │          │
                    │  ┌───────▼───────┐  │
                    │  │ Quality       │  │
                    │  │ Guardrails    │  │
                    │  └───────┬───────┘  │
                    │          │          │
                    │  ┌───────▼───────┐  │
                    │  │ Publish to    │  │
                    │  │ Portal        │  │
                    │  └───────────────┘  │
                    └─────────────────────┘
```

### 2.2 Pipeline Stages

| Stage | Trigger | Input | Output | Failure Behavior |
|---|---|---|---|---|
| **Build & Test** | Code push to any branch | Source code | Compiled artifacts, test results | Pipeline stops; no docs generated |
| **OpenAPI Generation** | Successful build | Annotated Java source | OpenAPI 3.0 YAML/JSON specs | Pipeline stops; generates diff report |
| **AI Agent Tasks** | OpenAPI generation complete | Source code, OpenAPI specs | READMEs, diagrams, business reqs | Logs warning; publishes partial results |
| **Quality Guardrails** | Agent tasks complete | Generated documentation | Validation report | Pipeline stops if critical checks fail |
| **Portal Publish** | All guardrails pass | Validated documentation | Published developer portal pages | Retries 3x; alerts on-call on failure |

---

## 3. OpenAPI Generation — Custom Gradle Plugin

### 3.1 Plugin Architecture

The `docs-openapi-generator` Gradle plugin extracts OpenAPI 3.0 specifications directly from annotated Java source code. The plugin layer is written in Groovy; core tasks and generation logic are implemented in Java.

```text
docs-openapi-generator/
├── plugin/                          # Groovy plugin layer
│   └── DocsOpenApiPlugin.groovy     # Plugin entry point, task registration
├── core/                            # Java core logic
│   ├── AnnotationScanner.java       # Scans @RestController, @OpenAPI annotations
│   ├── SchemaResolver.java          # Resolves request/response schemas from DTOs
│   ├── SpecBuilder.java             # Assembles OpenAPI 3.0 spec from scanned data
│   └── DiffEngine.java              # Compares generated spec against previous version
└── templates/                       # Mustache templates for spec formatting
    ├── openapi-base.mustache
    └── component-schema.mustache
```

### 3.2 Supported Annotations

The plugin scans and processes the following annotation patterns:

| Annotation | Source | Extracted Data |
|---|---|---|
| `@RestController` | Spring Framework | Controller path prefix |
| `@GetMapping`, `@PostMapping`, etc. | Spring Framework | HTTP method, path, parameters |
| `@Operation` | Springdoc OpenAPI | Summary, description, tags |
| `@ApiResponse` | Springdoc OpenAPI | Response codes, schemas, descriptions |
| `@Schema` | Springdoc OpenAPI | DTO field names, types, constraints, examples |
| `@Parameter` | Springdoc OpenAPI | Query/path parameter metadata |
| `@SecurityRequirement` | Springdoc OpenAPI | Authentication requirements |

### 3.3 Gradle Task Configuration

```groovy
// build.gradle — per-service configuration
plugins {
    id 'com.example-platform.docs-openapi-generator' version '2.1.0'
}

docsOpenApi {
    scanPackages = ['com.example.scheduling.controller']
    outputDir = file("${buildDir}/generated-docs/openapi")
    outputFormat = 'YAML'              // YAML or JSON
    specVersion = '3.0.3'
    includeDeprecated = true
    diffBaseline = file("docs/openapi/scheduling-api.yaml")
    failOnBreakingChange = true        // Blocks PR if breaking change detected
}
```

### 3.4 Breaking Change Detection

The plugin compares each generated spec against the previous version and classifies changes:

| Change Type | Classification | Pipeline Behavior |
|---|---|---|
| New endpoint added | Non-breaking | Log and proceed |
| New optional parameter added | Non-breaking | Log and proceed |
| Required parameter added to existing endpoint | **Breaking** | Fail pipeline if `failOnBreakingChange = true` |
| Endpoint removed | **Breaking** | Fail pipeline |
| Response schema field removed | **Breaking** | Fail pipeline |
| Response schema field type changed | **Breaking** | Fail pipeline |
| Description or example updated | Cosmetic | Log and proceed |

---

## 4. AI Agent Documentation Tasks

### 4.1 Agent Capabilities

Five autonomous AI-agent capabilities power the documentation pipeline. Each agent operates on a single microservice at a time, takes source code and generated OpenAPI specs as input, and produces Markdown artifacts.

| Agent | Input | Output | Purpose |
|---|---|---|---|
| **README Agent** | Source code, OpenAPI spec, `build.gradle` | `README.md` | Per-service README with setup instructions, API summary, dependencies, and configuration reference |
| **Architecture Agent** | Source code, service dependencies, message broker bindings | Mermaid diagram files | Service-level and system-level architecture diagrams showing component relationships, data flows, and integration points |
| **Portal Publisher** | Generated Markdown, diagrams, OpenAPI specs | Portal API calls | Publishes all generated documentation to the internal developer portal with correct versioning and navigation structure |
| **Business Requirements Agent** | REST controller logic, DTOs, validation rules | `BUSINESS_REQUIREMENTS.md` | Extracts implicit business rules from controller logic, validation annotations, and conditional flows |
| **AGENT.md Author** | Full service source tree | `AGENT.md` | Generates a structured context file that standardizes how AI coding agents interpret the codebase: project structure, key patterns, testing conventions, and domain context |

### 4.2 Agent Execution Model

```text
┌──────────────────────────────────────────────────────────┐
│                  Agent Orchestrator                       │
│                                                          │
│   ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐  │
│   │ README  │  │  Arch   │  │ BizReqs │  │ AGENT.md│  │
│   │ Agent   │  │  Agent  │  │ Agent   │  │ Author  │  │
│   └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘  │
│        │            │            │             │        │
│        └────────────┼────────────┼─────────────┘        │
│                     │            │                       │
│              ┌──────▼────────────▼──────┐               │
│              │    Output Aggregator     │               │
│              └────────────┬────────────┘               │
│                           │                             │
│              ┌────────────▼────────────┐               │
│              │    Portal Publisher     │               │
│              └─────────────────────────┘               │
└──────────────────────────────────────────────────────────┘
```

Agents run in parallel where possible. The orchestrator manages concurrency limits, token quotas, and output aggregation before handing off to the Portal Publisher.

### 4.3 Token Quota Controls

To prevent runaway costs and ensure predictable pipeline execution times, the orchestrator enforces per-agent and per-pipeline token budgets:

| Scope | Budget | Enforcement |
|---|---|---|
| Per-agent, per-service | 8,000 tokens output | Agent truncates gracefully and logs a warning |
| Per-pipeline execution | 200,000 tokens total | Remaining services are queued for the next pipeline run |
| Per-day, per-repository | 1,000,000 tokens | Pipeline skips agent tasks and logs a budget-exhausted alert |

---

## 5. Reliability Guardrails

### 5.1 Concurrency and Race-Condition Handling

When multiple developers push to different services simultaneously, the pipeline handles parallel writes safely:

- **File-level locking:** The Portal Publisher acquires an advisory lock per documentation page before writing. If a lock is held, the publisher retries with exponential backoff (max 3 attempts, 5 s / 15 s / 45 s)
- **Atomic updates:** Portal pages are updated via an atomic swap — new content is written to a staging path, validated, then swapped into the live path in a single operation
- **Merge conflict resolution:** If two pipeline runs generate conflicting updates to the same page within the same minute, the later run detects the conflict and defers to a reconciliation queue processed by the orchestrator

### 5.2 Three-Layer Loop Prevention

AI agents that generate documentation from source code can theoretically trigger further CI runs if the generated docs are committed back. The pipeline uses three layers to prevent this:

| Layer | Mechanism | Scope |
|---|---|---|
| **Commit marker** | Generated commits include a `[docs-pipeline]` trailer in the commit message; the CI job skips pipeline stages when this trailer is detected | Per-commit |
| **Branch filter** | Agent-generated documentation is committed to a dedicated `docs/generated` branch path that is excluded from pipeline triggers | Per-branch |
| **Cooldown window** | After a pipeline completes agent tasks for a given service, that service is exempt from agent re-execution for 10 minutes regardless of other triggers | Per-service |

### 5.3 Quality Checks

| Check | Type | Failure Behavior |
|---|---|---|
| OpenAPI spec validates against OAS 3.0 schema | Structural | Pipeline fails |
| No orphaned `$ref` pointers in generated spec | Structural | Pipeline fails |
| Generated README contains all required sections | Completeness | Warning logged; partial publish allowed |
| Architecture diagrams render without errors | Rendering | Warning logged; previous diagram version retained |
| Business requirements reference valid controller methods | Traceability | Warning logged |
| No secrets or internal hostnames in generated output | Security | Pipeline fails; alert sent to security channel |

---

## 6. Developer Portal Publishing

### 6.1 Portal Structure

Generated documentation is published to the internal developer portal with the following navigation hierarchy:

```text
Developer Portal
├── Services/
│   ├── scheduling-service/
│   │   ├── Overview (README)
│   │   ├── API Reference (OpenAPI)
│   │   ├── Architecture (Diagrams)
│   │   └── Business Requirements
│   ├── notification-service/
│   │   ├── Overview (README)
│   │   ├── API Reference (OpenAPI)
│   │   ├── Architecture (Diagrams)
│   │   └── Business Requirements
│   └── ... (120 services)
├── System Architecture/
│   ├── Service Map
│   ├── Data Flow Diagrams
│   └── Integration Points
└── Pipeline/
    ├── Coverage Dashboard
    ├── Generation History
    └── Quality Reports
```

### 6.2 Coverage Dashboard

The pipeline tracks documentation coverage per service and surfaces it on the portal:

| Metric | Measurement | Target |
|---|---|---|
| OpenAPI spec present | Spec file exists and validates | 100% of REST services |
| README completeness | Required sections present and non-empty | > 90% of services |
| Architecture diagram | Diagram file exists and renders | > 80% of services |
| Business requirements | Requirements file exists | > 70% of services |
| Last generation age | Time since last successful pipeline run | < 7 days |

---

## 7. Pipeline Configuration Reference

### 7.1 Environment Variables

| Variable | Description | Default |
|---|---|---|
| `DOCS_PIPELINE_ENABLED` | Master toggle for the documentation pipeline | `true` |
| `DOCS_AGENT_ENABLED` | Toggle for AI agent tasks (OpenAPI generation runs regardless) | `true` |
| `DOCS_TOKEN_BUDGET_DAILY` | Daily token budget across all repositories | `1000000` |
| `DOCS_PORTAL_URL` | Base URL of the internal developer portal | Required |
| `DOCS_PORTAL_API_KEY` | API key for portal publishing | Required |
| `DOCS_FAIL_ON_BREAKING` | Whether breaking API changes fail the pipeline | `true` |
| `DOCS_AGENT_CONCURRENCY` | Maximum agents running in parallel per pipeline | `4` |
| `DOCS_COOLDOWN_MINUTES` | Per-service cooldown after agent execution | `10` |

### 7.2 Pipeline YAML Example

```yaml
# .ci/docs-pipeline.yaml
docs-pipeline:
  stage: documentation
  when: on_success
  needs: [build, test]
  rules:
    - if: '$CI_COMMIT_MESSAGE =~ /\[docs-pipeline\]/'
      when: never
    - if: '$CI_PIPELINE_SOURCE == "push"'
      when: on_success
  script:
    - ./gradlew generateOpenApiDocs
    - ./scripts/run-doc-agents.sh
    - ./scripts/validate-docs.sh
    - ./scripts/publish-to-portal.sh
  artifacts:
    paths:
      - build/generated-docs/
    expire_in: 30 days
```

---

## 8. Revision History

| Version | Date | Author | Changes |
|---|---|---|---|
| 1.0 | 2026-05-15 | Portfolio Sample | Initial pipeline documentation |
