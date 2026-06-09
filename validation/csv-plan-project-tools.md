# Computerized System Validation Plan

## Project Toolset — Example Medical Robotics Platform

| Field | Value |
|---|---|
| **Document ID** | CSV-TP-2025-001 |
| **Version** | 2.0 |
| **Status** | Approved |
| **Author** | Pavlo Soletskyi |
| **Last Updated** | 2025-06-10 |
| **Approver** | Quality Assurance Manager |
| **Regulatory Standard** | ISO 13485:2016, 21 CFR Part 11, GAMP 5 |
| **Classification** | Portfolio Sample / Sanitized |

---

## 1. Purpose

This Computerized System Validation (CSV) Plan defines the approach, scope, responsibilities, and acceptance criteria for validating the computerized systems and software tools used in the design, development, testing, and release of the Example Medical Robotics Platform. Validation activities documented in this plan ensure that all tools impacting product quality produce reliable, reproducible results in compliance with ISO 13485:2016 and applicable regulatory requirements.

---

## 2. Scope

### 2.1 Systems In Scope

This plan covers the following computerized systems used by the project team:

| System | Category (GAMP 5) | Purpose | Quality Impact |
|---|---|---|---|
| JIRA | Category 3 (COTS) | Defect tracking, requirements management, sprint planning | Traceability of requirements to implementation and verification |
| Confluence | Category 3 (COTS) | Documentation management, review workflows | Controlled storage of design and validation records |
| Git (self-hosted) | Category 3 (COTS) | Source code version control | Configuration management, code traceability, audit trail |
| CI/CD Server | Category 4 (Configured) | Automated build, test execution, deployment | Ensures only verified builds are released; test result integrity |
| Static Analysis Tool | Category 4 (Configured) | Code quality and security scanning | Detects code defects before verification testing |
| Test Management Tool | Category 4 (Configured) | Test case management, execution tracking, reporting | Test traceability and result integrity |
| Simulation Environment | Category 5 (Custom) | Hardware-in-the-loop simulation for robotic control | Verification of control algorithms before physical testing |

### 2.2 Systems Out of Scope

- Standard office productivity tools (word processing, spreadsheets) used for draft documents only
- Developer workstation operating systems and IDEs
- Communication tools (email, instant messaging) not used for formal quality records

---

## 3. Regulatory Framework

### 3.1 Applicable Standards and Guidance

| Standard / Guidance | Applicability |
|---|---|
| **ISO 13485:2016** § 4.1.6 | Validation of software used in the QMS |
| **ISO 13485:2016** § 7.5.2.1 | Validation of processes for production and service provision |
| **ISO 13485:2016** § 7.6 | Control of monitoring and measuring equipment |
| **21 CFR Part 11** | Electronic records and electronic signatures (where applicable) |
| **GAMP 5** (ISPE) | Risk-based approach to computerized system validation |
| **ISO 14971:2019** | Risk management principles applied to tool validation decisions |

### 3.2 Risk-Based Validation Approach

Validation rigor is scaled based on the tool's GAMP 5 category and its impact on product quality, following a risk-based approach:

| Risk Level | Criteria | Validation Approach |
|---|---|---|
| **High** | Tool directly impacts product safety or regulatory compliance (e.g., test execution, simulation) | Full IQ/OQ/PQ with formal test protocols, documented evidence, and approval signatures |
| **Medium** | Tool impacts traceability or configuration management (e.g., JIRA, Git, CI/CD) | OQ/PQ with documented verification of configured features and workflows |
| **Low** | Tool supports quality processes but does not directly impact product output (e.g., Confluence for drafts) | Vendor qualification + documented intended-use verification |

---

## 4. Validation Activities

### 4.1 Validation Lifecycle

```text
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│   Planning   │───>│   Vendor     │───>│ Installation │
│              │    │ Qualification│    │ Qualification│
│ Risk assess. │    │              │    │   (IQ)       │
│ Scope define │    │ Audit / docs │    │              │
└──────────────┘    └──────────────┘    └──────┬───────┘
                                               │
┌──────────────┐    ┌──────────────┐    ┌──────▼───────┐
│  Ongoing     │<───│ Performance  │<───│ Operational  │
│  Maintenance │    │ Qualification│    │ Qualification│
│              │    │   (PQ)       │    │   (OQ)       │
│ Periodic     │    │              │    │              │
│ review,      │    │ Business     │    │ Feature /    │
│ revalidation │    │ process test │    │ config test  │
└──────────────┘    └──────────────┘    └──────────────┘
```

### 4.2 Installation Qualification (IQ)

IQ verifies that each system is installed correctly and matches the approved configuration.

| Check | Evidence Required |
|---|---|
| Software version matches approved version | Screenshot or CLI output showing installed version |
| System is installed on approved infrastructure | Infrastructure configuration record |
| Required integrations are connected | Connection test results (e.g., JIRA ↔ Git, CI/CD ↔ Test Management Tool) |
| Access controls are configured per role definitions | User role matrix with assigned permissions |
| Backup and recovery mechanisms are operational | Backup execution log + test restore record |

### 4.3 Operational Qualification (OQ)

OQ verifies that each system operates according to its intended use within configured parameters.

#### JIRA — OQ Test Cases

| OQ ID | Test | Expected Result | Pass / Fail |
|---|---|---|---|
| OQ-JIRA-001 | Create a requirement item with all mandatory fields | Item created; all fields populated; item ID generated | |
| OQ-JIRA-002 | Link requirement item to a design item via "implements" link | Bidirectional traceability link visible on both items | |
| OQ-JIRA-003 | Transition a defect through the full workflow: Open → In Progress → Resolved → Verified → Closed | Each transition enforces required fields and permissions per workflow rules | |
| OQ-JIRA-004 | Export a traceability matrix (requirements → design → test) | Matrix includes all linked items; no orphaned requirements | |
| OQ-JIRA-005 | Attempt to delete a requirement item as a non-admin user | Deletion blocked; audit log records the denied action | |

#### Git — OQ Test Cases

| OQ ID | Test | Expected Result | Pass / Fail |
|---|---|---|---|
| OQ-GIT-001 | Commit a source file change with a commit message referencing a JIRA item | Commit recorded with author, timestamp, and message; JIRA link resolves | |
| OQ-GIT-002 | Create a branch, make changes, open a merge request requiring 2 approvals | Merge blocked until 2 approved reviews are recorded | |
| OQ-GIT-003 | Attempt to force-push to a protected branch | Push rejected; audit log records the denied action | |
| OQ-GIT-004 | Tag a release and verify the tag is immutable | Tag created; subsequent attempts to move or delete the tag are blocked | |
| OQ-GIT-005 | View full commit history and diff for any file | Complete audit trail available with author, date, and change details | |

#### CI/CD Server — OQ Test Cases

| OQ ID | Test | Expected Result | Pass / Fail |
|---|---|---|---|
| OQ-CI-001 | Trigger an automated build from a merge to the main branch | Build executes all configured stages; artifacts are produced | |
| OQ-CI-002 | Trigger the automated test suite as part of the pipeline | All test cases execute; results are logged with pass/fail counts | |
| OQ-CI-003 | Fail a build by introducing a compilation error | Pipeline stops at the build stage; no artifacts are published | |
| OQ-CI-004 | Verify that build artifacts include a traceable version identifier | Artifact version matches the Git tag or commit hash | |
| OQ-CI-005 | Verify that only authorized users can trigger a production deployment | Unauthorized trigger is blocked; audit log records the attempt | |

### 4.4 Performance Qualification (PQ)

PQ verifies that the validated systems perform reliably under actual business process conditions over a defined observation period.

| PQ ID | Business Process | Observation Period | Acceptance Criteria |
|---|---|---|---|
| PQ-001 | End-to-end requirement → design → test traceability across JIRA, Git, and Test Management Tool | 2 sprint cycles (4 weeks) | 100% of requirements traceable to at least one test case; no broken links |
| PQ-002 | Automated build and test pipeline from commit to artifact | 2 sprint cycles (4 weeks) | All pipeline executions complete without infrastructure-related failures; test results match manual spot-check |
| PQ-003 | Code review and merge workflow (Git) | 2 sprint cycles (4 weeks) | All merges require approved reviews; no unapproved merges detected in audit log |
| PQ-004 | Simulation environment produces consistent results for a reference test scenario | 10 consecutive runs | Results within ±0.1% tolerance across all runs |

---

## 5. Roles and Responsibilities

| Role | Responsibility |
|---|---|
| **Quality Assurance Manager** | Approves the CSV Plan and final validation summary; ensures regulatory compliance |
| **Validation Lead** (Technical Writer) | Authors the CSV Plan, coordinates validation activities, documents results, and maintains validation records |
| **System Administrator** | Executes IQ checks, configures systems per approved specifications, and provides infrastructure evidence |
| **Project Manager** | Ensures team availability for OQ/PQ activities; resolves resource conflicts |
| **Development Team Leads** | Participate in OQ/PQ execution for development tools (Git, CI/CD, static analysis) |
| **QA Engineers** | Execute OQ/PQ test cases for testing tools; verify traceability workflows |

---

## 6. Acceptance Criteria

The validation is considered complete and the tools approved for use when **all** of the following conditions are met:

1. All IQ checks pass for every in-scope system
2. All OQ test cases pass or deviations are documented with risk assessments and approved by the Quality Assurance Manager
3. PQ observation period completes with no critical findings
4. All validation records are reviewed, signed, and archived in the controlled document repository
5. A Validation Summary Report is issued and approved

---

## 7. Deviation and Change Control

### 7.1 Deviations During Validation

If an OQ or PQ test case fails:

1. Document the deviation in a Deviation Report (DR) with root cause analysis
2. Assess the impact on product quality and patient safety
3. Implement corrective action and retest
4. If the deviation cannot be resolved, obtain Quality Assurance Manager approval to proceed with documented risk acceptance

### 7.2 Post-Validation Changes

Any change to a validated system triggers a change impact analysis:

| Change Type | Revalidation Scope |
|---|---|
| Major version upgrade | Full IQ/OQ; PQ if workflows changed |
| Minor version upgrade (patch/security) | IQ + targeted OQ for affected features |
| Configuration change (workflow, permissions) | Targeted OQ for modified workflows |
| Infrastructure migration (new server, cloud move) | Full IQ; targeted OQ |
| New integration added | IQ for the integration; OQ for affected workflows |

---

## 8. Validation Schedule

| Phase | Target Date | Duration | Responsible |
|---|---|---|---|
| CSV Plan approval | Week 1 | 3 days | Validation Lead, QA Manager |
| Vendor qualification | Week 2 | 5 days | Validation Lead |
| IQ execution | Weeks 3–4 | 10 days | System Administrator, Validation Lead |
| OQ execution | Weeks 5–7 | 15 days | Validation Lead, Dev Leads, QA Engineers |
| PQ observation period | Weeks 8–11 | 20 days (4 weeks) | All team members |
| Validation Summary Report | Week 12 | 5 days | Validation Lead, QA Manager |

---

## 9. References

| ID | Document |
|---|---|
| REF-001 | Example Medical Robotics Platform — Quality Management System Manual |
| REF-002 | ISO 13485:2016 — Medical devices — Quality management systems |
| REF-003 | ISPE GAMP 5 — A Risk-Based Approach to Compliant GxP Computerized Systems |
| REF-004 | 21 CFR Part 11 — Electronic Records; Electronic Signatures |
| REF-005 | ISO 14971:2019 — Application of risk management to medical devices |
| REF-006 | Example Platform — Change Control Procedure (SOP-CC-003) |

---

## 10. Revision History

| Version | Date | Author | Changes |
|---|---|---|---|
| 1.0 | 2024-11-15 | Portfolio Sample | Initial CSV Plan |
| 1.5 | 2025-02-20 | Portfolio Sample | Added CI/CD and simulation environment; expanded OQ test cases |
| 2.0 | 2025-06-10 | Portfolio Sample | Updated to include risk-based validation tiers and PQ observation criteria |
