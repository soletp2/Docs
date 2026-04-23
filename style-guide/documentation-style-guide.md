# Documentation Style Guide: Example Platform

| Field            | Value                                       |
| ---------------- | ------------------------------------------- |
| **Version**      | 2.1                                         |
| **Author**       | Portfolio Sample                            |
| **Last Updated** | 2026-04-23                                  |
| **Audience**     | Technical writers, developers, QA engineers |
| **Status**       | Active                                      |

---

## 1. Purpose

This style guide defines the editorial, structural, and formatting rules used
across the Example Platform documentation set. It is intended to keep the
portfolio consistent, accessible, and publication-ready.

---

## 2. Voice and tone

### General principles

- **Clear over clever.** Prefer plain language over stylistic flourish.
- **Active voice by default.** Use direct constructions wherever possible.
- **Present tense for behavior.** Describe what the system does, not what it
  will do.
- **Audience-aware wording.** Match the language to developers, QA,
  stakeholders, or end users.
- **Consistency over variation.** Reuse the same terms for the same concepts.

### Audience guidance

| Audience                    | Tone                                   | Guidance                                                   |
| --------------------------- | -------------------------------------- | ---------------------------------------------------------- |
| Developers                  | Direct, technical, precise             | Assume familiarity with APIs, protocols, and architecture  |
| QA engineers                | Neutral, procedural, unambiguous       | Write steps so they can be executed without interpretation |
| Stakeholders                | Concise, outcome-focused, professional | Emphasize impact, risk, and release significance           |
| End users or administrators | Supportive, task-oriented              | Minimize jargon and explain acronyms on first use          |

---

## 3. Language rules

### Preferred wording

| Use                   | Avoid                         |
| --------------------- | ----------------------------- |
| "Select"              | "Click on"                    |
| "Enter"               | "Type in"                     |
| "Ensure"              | "Make sure"                   |
| "For example"         | "e.g." in body text           |
| "Enables" or "allows" | "Lets"                        |
| "Approximately"       | "About" in technical contexts |

### Terminology

| Preferred term       | Avoid                                                   |
| -------------------- | ------------------------------------------------------- |
| Patient Portal       | patient portal, portal, PP                              |
| Notification Service | notification service, notifier, NS                      |
| appointment slot     | time slot, available slot, booking slot                 |
| provider             | doctor, physician, clinician unless clinically required |
| authentication       | auth, login as a verb                                   |

### Capitalization

- Capitalize product and service names consistently.
- Match UI labels exactly when quoting interface text.
- Use sentence case for headings unless a document standard requires otherwise.
- Spell out acronyms on first use, then use the acronym consistently.
- Use backticks for code identifiers, commands, endpoints, and filenames.

---

## 4. Document structure

Each formal document should include:

1. A clear title and metadata table
2. A purpose or overview section
3. Structured body sections with stable headings
4. References, traceability, or related documents where appropriate
5. Revision history

For portfolio-facing material, include a sanitization note when the document
contains generalized examples.

---

## 5. Markdown standards

- Use ATX headings (`#`, `##`, `###`) and preserve a consistent heading
  hierarchy.
- Use fenced code blocks with a language identifier whenever possible.
- Surround tables and code blocks with blank lines.
- Use ordered lists for sequences and unordered lists for collections.
- Keep tables readable in source and predictable in rendered Markdown.

Example fenced code block:

````text
```json
{
  "key": "value"
}
```
````

Example folder structure:

```text
docs/
  api-documentation/
  architecture/
  release-notes/
  runbooks/
  software-design/
  software-requirements/
  style-guide/
  testing/
```

---

## 6. Accessibility and inclusivity

- Add a short text description below every diagram.
- Write link text so it makes sense out of context.
- Avoid color-only meaning in prose or captions.
- Use inclusive, role-based language where possible.
- Prefer realistic fictional names over joke or placeholder data.

---

## 7. API documentation standards

Each API endpoint should include:

- Method and path
- One-sentence purpose statement
- Authentication and authorization requirements
- Request parameters and payload details
- Success and error examples
- Business rules, constraints, and side effects
- Versioning or deprecation notes when relevant

---

## 8. Portfolio sanitization rules

- Replace real company, client, reviewer, and stakeholder names with neutral
  placeholders.
- Replace internal hostnames, repository links, and contact channels unless
  they are explicitly portfolio-safe examples.
- Use fictional sample identities for users, providers, and locations.
- Preserve technical credibility while removing identifying associations.

---

## 9. Review checklist

Before publishing or sharing documentation, verify the following:

- [ ] Metadata is complete and current
- [ ] Heading hierarchy is consistent
- [ ] Terminology matches the style guide
- [ ] Examples are realistic and fictional
- [ ] Diagrams include text descriptions
- [ ] Links and references point to valid targets
- [ ] Revision history reflects the latest changes
- [ ] Sensitive or identifying details are removed

---

## 10. Revision history

| Version | Date       | Author           | Changes                                                           |
| ------- | ---------- | ---------------- | ----------------------------------------------------------------- |
| 1.0     | 2025-06-01 | Portfolio Sample | Initial style guide                                               |
| 1.5     | 2025-09-15 | Portfolio Sample | Added API documentation standards and diagram guidance            |
| 2.0     | 2026-03-01 | Portfolio Sample | Added review checklist, expanded terminology rules, and structure |
| 2.1     | 2026-04-23 | Portfolio Sample | Added portfolio sanitization and accessibility requirements       |
