# Documentation Style Guide
## MedConnect Platform — Technical Writing Standards

| Field | Value |
|---|---|
| **Version** | 2.0 |
| **Author** | Pavlo Soletskyi |
| **Last Updated** | 2026-03-01 |
| **Audience** | Technical writers, developers, QA engineers |

---

## 1. Purpose

This style guide establishes consistent standards for all MedConnect technical documentation. It covers language, formatting, structure, and terminology to ensure clarity, consistency, and accessibility across the entire documentation suite.

---

## 2. Voice and Tone

### General Principles

- **Clear over clever.** Prioritize understanding over elegance. Every sentence should have a single, unambiguous interpretation.
- **Active voice.** Use active voice whenever possible. Say "The system validates the input" instead of "The input is validated by the system."
- **Present tense.** Describe what the software does, not what it will do. "The API returns a JSON response" — not "The API will return a JSON response."
- **Second person for guides.** In how-to content, address the reader directly: "You can configure quiet hours in Settings."
- **Third person for specifications.** In SRS, SDD, and similar formal documents: "The system shall..."

### Audience Awareness

| Audience | Tone | Complexity |
|---|---|---|
| Developers (API docs, SDDs) | Direct, technical, precise | Use technical terms freely; assume familiarity with HTTP, REST, JSON |
| End users (help articles) | Friendly, supportive, task-oriented | Avoid jargon; explain acronyms on first use |
| Stakeholders (release notes) | Professional, concise, outcome-focused | Emphasize business impact; minimize implementation details |
| QA (test cases) | Neutral, step-by-step, unambiguous | Every step must be reproducible without interpretation |

---

## 3. Language Rules

### Word Choice

| Use | Avoid |
|---|---|
| "Select" (for UI elements) | "Click on" |
| "Enter" (for text input) | "Type in" |
| "Ensure" | "Make sure" |
| "For example" | "e.g." in body text (OK in tables/parenthetical) |
| "Allows you to" or "Enables" | "Lets you" |
| "Approximately" | "About" (in technical contexts) |

### Terminology Consistency

Maintain a shared terminology list. Always use the same term for the same concept:

| Correct Term | Do Not Use |
|---|---|
| Patient Portal | patient portal, portal, PP |
| Notification Service | notification service, notifier, NS |
| appointment slot | time slot, available slot, booking slot |
| provider | doctor, physician, clinician (unless context-specific) |
| authentication | auth, login (use "login" only as a noun/UI label) |

### Capitalization

- **Product names:** Always capitalize (Patient Portal, MedConnect Platform)
- **UI elements:** Match the exact label in the interface ("Click **Save Changes**")
- **Headings:** Use sentence case ("How to schedule an appointment") except for document titles
- **Acronyms:** Spell out on first use, then use the acronym ("Multi-Factor Authentication (MFA)")
- **Code elements:** Use backticks, not capitalization (`appointmentId`, not AppointmentId in prose)

---

## 4. Formatting Standards

### Markdown Conventions

- Use ATX-style headers (`#`, `##`, `###`). Do not skip heading levels.
- Use fenced code blocks with language identifiers:
  ````
  ```json
  { "key": "value" }
  ```
  ````
- Use tables for structured data. Align pipes for readability in source.
- Use bold (`**text**`) for UI labels and emphasis. Use backticks for code, file names, API endpoints, and commands.
- Use unordered lists (`-`) for non-sequential items; use ordered lists (`1.`) for sequential steps.

### Document Structure

Every document should include:

1. **Title and metadata table** — document ID, version, author, date, status
2. **Introduction / Purpose** — one paragraph explaining what the document covers
3. **Body sections** — organized logically (by feature, by component, chronologically)
4. **Revision history** — version, date, author, summary of changes

### File Naming

- Use lowercase with hyphens: `design-doc-notification-service.md`
- Include the document type prefix: `srs-`, `sdd-`, `adr-`, `tc-`, `runbook-`
- Use the service or feature name: `rest-api-reference-scheduling.md`

### Folder Structure

```
docs/
  api-documentation/     # API references, endpoint docs
  architecture/          # ADRs, architecture overviews
  release-notes/         # Per-version release notes
  runbooks/              # Operational runbooks
  software-design/       # SDDs, interface specs
  software-requirements/ # SRS documents
  style-guide/           # This guide and templates
  testing/               # Test cases, test plans
```

---

## 5. API Documentation Standards

### Endpoint Documentation

Every API endpoint must include:

- HTTP method and path (`GET /v2/appointments/{id}`)
- One-sentence description of what it does
- Authentication requirements and required scopes
- Request parameters (path, query, header, body) in a table with type, required/optional, description
- Request body example (JSON, with realistic sample data)
- Response examples for success and common error codes
- Business rules or constraints that affect the endpoint

### Code Examples

- Use realistic but fictional data (not "foo/bar" or "test123")
- Include both request and response in API docs
- Show error responses alongside success responses
- Use consistent formatting: 2-space indentation for JSON

---

## 6. Diagrams

- Use ASCII diagrams in Markdown for quick inline visuals (architecture overviews, sequence flows)
- Use Mermaid syntax where supported by the rendering platform
- Label all boxes, arrows, and connections
- Include a text description below every diagram for accessibility
- Keep diagrams focused: one diagram per concept

---

## 7. Review Checklist

Before submitting documentation for review, verify:

- [ ] Spelling and grammar checked
- [ ] All acronyms spelled out on first use
- [ ] Code examples tested and syntactically valid
- [ ] Links are valid and point to correct targets
- [ ] Metadata table is complete and current
- [ ] Revision history updated
- [ ] Consistent terminology (check against terminology list)
- [ ] Active voice used throughout
- [ ] Tables render correctly in Markdown preview
- [ ] No sensitive or real patient data in examples

---

## 8. Revision History

| Version | Date | Author | Changes |
|---|---|---|---|
| 1.0 | 2025-06-01 | Pavlo Soletskyi | Initial style guide |
| 1.5 | 2025-09-15 | Pavlo Soletskyi | Added API documentation standards, diagram guidelines |
| 2.0 | 2026-03-01 | Pavlo Soletskyi | Added review checklist, expanded terminology rules, folder structure |
