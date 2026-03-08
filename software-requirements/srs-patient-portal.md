# Software Requirements Specification (SRS)
## Patient Portal — MedConnect Platform

| Field | Value |
|---|---|
| **Document ID** | SRS-PP-2026-001 |
| **Version** | 2.1 |
| **Status** | Approved |
| **Author** | Pavlo Soletskyi |
| **Last Updated** | 2026-02-28 |
| **Approver** | Dr. Elena Torres, Chief Medical Officer |
| **Classification** | Internal / Controlled |

---

## 1. Introduction

### 1.1 Purpose

This Software Requirements Specification defines the functional and non-functional requirements for the **Patient Portal** module of the MedConnect healthcare platform. The Patient Portal enables patients to securely access their health records, schedule appointments, communicate with care providers, and manage prescriptions through a responsive web application.

This document serves as the authoritative source for development, testing, and validation activities and supports traceability from stakeholder needs through implementation and verification.

### 1.2 Scope

The Patient Portal covers the following capabilities:

- Patient registration and identity verification
- - Electronic health record (EHR) viewing
  - - Appointment scheduling and management
    - - Secure provider messaging
      - - Prescription refill requests
        - - Lab results viewing with historical trends
          - - Insurance and billing summary access
            - - Notification preferences and delivery
             
              - Out of scope for this release: telemedicine video visits, wearable device integration, and third-party health app data import.
             
              - ### 1.3 Definitions, Acronyms, and Abbreviations
             
              - | Term | Definition |
              - |---|---|
              - | EHR | Electronic Health Record |
              - | PHI | Protected Health Information |
              - | HIPAA | Health Insurance Portability and Accountability Act |
              - | MFA | Multi-Factor Authentication |
              - | FHIR | Fast Healthcare Interoperability Resources |
              - | HL7 | Health Level Seven International messaging standard |
              - | SLA | Service Level Agreement |
              - | RBAC | Role-Based Access Control |
              - | PII | Personally Identifiable Information |
             
              - ### 1.4 References
             
              - | ID | Document | Version |
              - |---|---|---|
              - | REF-001 | MedConnect System Architecture Document | 3.0 |
              - | REF-002 | HIPAA Security Rule (45 CFR Part 164) | Current |
              - | REF-003 | HL7 FHIR R4 Specification | 4.0.1 |
              - | REF-004 | MedConnect UI/UX Design System | 1.4 |
              - | REF-005 | WCAG 2.1 Accessibility Guidelines | AA Conformance |
             
              - ---

              ## 2. Overall Description

              ### 2.1 Product Perspective

              The Patient Portal is one of five core modules in the MedConnect platform. It interfaces with:

              - **EHR Engine** — retrieves clinical data (diagnoses, medications, allergies, lab results)
              - - **Scheduling Service** — manages provider availability and appointment booking
                - - **Messaging Service** — handles encrypted patient-provider communication
                  - - **Identity & Access Management (IAM)** — manages authentication, authorization, and session control
                    - - **Notification Service** — delivers email, SMS, and push notifications
                      - - **Billing Gateway** — provides insurance summaries and payment history
                       
                        - ```
                          ┌─────────────────────────────────────────────────┐
                          │                  Patient Portal                  │
                          │           (Web / Responsive PWA)                 │
                          ├─────────┬──────────┬──────────┬─────────────────┤
                          │   EHR   │Scheduling│Messaging │  Notification   │
                          │  Engine │ Service  │ Service  │    Service      │
                          ├─────────┴──────────┴──────────┴─────────────────┤
                          │          Identity & Access Management            │
                          ├─────────────────────────────────────────────────┤
                          │               Billing Gateway                    │
                          └─────────────────────────────────────────────────┘
                          ```

                          ### 2.2 User Classes and Characteristics

                          | User Class | Description | Access Level |
                          |---|---|---|
                          | Patient | Primary end user accessing personal health data | Read own records, write messages/appointments |
                          | Caregiver (Delegated) | Authorized family member or guardian | Read-only or full access per patient consent |
                          | Practice Administrator | Manages portal settings for a clinic | Configuration, user provisioning |
                          | System Administrator | Platform-level technical operations | Full system access |

                          ### 2.3 Operating Environment

                          - **Client:** Modern web browsers (Chrome 120+, Firefox 115+, Safari 17+, Edge 120+); responsive design for mobile and tablet
                          - - **Server:** Kubernetes-orchestrated microservices deployed on AWS (us-east-1 primary, eu-west-1 secondary)
                            - - **Database:** PostgreSQL 16 (transactional), Redis 7 (session/cache), Amazon S3 (document storage)
                              - - **Integration:** HL7 FHIR R4 over HTTPS; SMART on FHIR for authorization
                               
                                - ### 2.4 Constraints
                               
                                - - All PHI handling must comply with HIPAA Security Rule and Privacy Rule
                                  - - Data residency: patient data must not leave the deployment region
                                    - - The portal must meet WCAG 2.1 Level AA accessibility standards
                                      - - Maximum page load time must not exceed 2 seconds on a standard broadband connection
                                        - - The system must support 50,000 concurrent authenticated sessions
                                         
                                          - ### 2.5 Assumptions and Dependencies
                                         
                                          - - The EHR Engine API (v3.x) will be available and stable before portal integration testing
                                            - - Patient identity verification is performed during initial registration via a third-party identity-proofing service
                                              - - The Notification Service supports email, SMS (via Twilio), and push (via Firebase Cloud Messaging)
                                               
                                                - ---

                                                ## 3. Functional Requirements

                                                ### 3.1 Patient Registration and Authentication

                                                | Req ID | Requirement | Priority | Acceptance Criteria |
                                                |---|---|---|---|
                                                | FR-101 | The system shall allow new patients to register using their name, date of birth, email, and insurance ID. | Must | Registration form validates all fields; confirmation email sent within 30 seconds. |
                                                | FR-102 | The system shall verify patient identity by cross-referencing submitted data against the clinic's EHR records via the Identity Proofing Service. | Must | Successful match links portal account to EHR record; mismatch triggers manual review workflow. |
                                                | FR-103 | The system shall enforce MFA for all logins using TOTP or SMS-based one-time codes. | Must | Login fails if MFA step is not completed; user can configure preferred MFA method in settings. |
                                                | FR-104 | The system shall lock the account after 5 consecutive failed authentication attempts for 15 minutes. | Must | Account lockout enforced; user receives email notification of lockout event. |
                                                | FR-105 | The system shall support SSO via SMART on FHIR for users accessing the portal from within the clinic's EMR interface. | Should | SMART launch context correctly identifies patient and pre-authenticates session. |

                                                ### 3.2 Health Record Viewing

                                                | Req ID | Requirement | Priority | Acceptance Criteria |
                                                |---|---|---|---|
                                                | FR-201 | The system shall display a summary dashboard showing active medications, upcoming appointments, recent lab results, and unread messages upon login. | Must | Dashboard loads within 2 seconds; data reflects real-time EHR state (max 5-minute cache). |
                                                | FR-202 | The system shall allow patients to view their full medical history including diagnoses, procedures, immunizations, and allergies. | Must | Records are organized by category and sortable by date; pagination for records exceeding 50 items. |
                                                | FR-203 | The system shall display lab results with reference ranges and visual trend charts for repeated tests. | Must | Trend chart renders for any test with ≥3 data points; abnormal values are highlighted in red. |
                                                | FR-204 | The system shall allow patients to download their health records as a C-CDA document or FHIR Bundle (JSON). | Should | Download completes within 10 seconds for records up to 500 entries. |
                                                | FR-205 | The system shall display a timeline view of all clinical encounters in chronological order. | Should | Timeline supports filtering by encounter type, date range, and provider. |

                                                ### 3.3 Appointment Management

                                                | Req ID | Requirement | Priority | Acceptance Criteria |
                                                |---|---|---|---|
                                                | FR-301 | The system shall display available appointment slots based on the selected provider, specialty, and location. | Must | Available slots reflect real-time provider calendar; slots update within 30 seconds of a change. |
                                                | FR-302 | The system shall allow patients to book, reschedule, or cancel appointments up to 2 hours before the scheduled time. | Must | Booking confirmation delivered via email and in-app notification; cancellation releases the slot immediately. |
                                                | FR-303 | The system shall send appointment reminders at 48 hours and 2 hours before the scheduled time via the patient's preferred notification channel. | Must | Reminders are sent on time (±5 minutes); reminder includes date, time, provider name, and location. |
                                                | FR-304 | The system shall support recurring appointment series for chronic care management. | Should | Recurrence pattern (weekly, biweekly, monthly) creates individual bookable slots; each can be independently rescheduled. |

                                                ### 3.4 Secure Messaging

                                                | Req ID | Requirement | Priority | Acceptance Criteria |
                                                |---|---|---|---|
                                                | FR-401 | The system shall allow patients to send secure messages to their assigned care team. | Must | Messages are encrypted in transit (TLS 1.3) and at rest (AES-256); recipients receive notification within 60 seconds. |
                                                | FR-402 | The system shall support file attachments (images, PDFs) up to 25 MB per message. | Should | Attachments are virus-scanned before delivery; unsupported file types are rejected with a clear error message. |
                                                | FR-403 | The system shall provide read receipts indicating when a provider has viewed the message. | Could | Read receipt timestamp displayed to patient; receipt updates in real time via WebSocket. |
                                                | FR-404 | The system shall allow patients to categorize messages by topic: medical question, prescription request, appointment inquiry, billing question. | Should | Category tags are filterable in the message inbox; providers see the category label on received messages. |

                                                ### 3.5 Prescription Management

                                                | Req ID | Requirement | Priority | Acceptance Criteria |
                                                |---|---|---|---|
                                                | FR-501 | The system shall display all active and past prescriptions with medication name, dosage, prescribing provider, and refill status. | Must | Prescription list loads within 2 seconds; active prescriptions are visually distinguished from expired. |
                                                | FR-502 | The system shall allow patients to request a prescription refill for eligible medications. | Must | Refill request is routed to the prescribing provider; patient receives status update within 24 hours. |
                                                | FR-503 | The system shall display medication interaction warnings when a patient views their active medication list. | Should | Interactions sourced from the FDA drug interaction database; warnings include severity level (major, moderate, minor). |

                                                ---

                                                ## 4. Non-Functional Requirements

                                                ### 4.1 Performance

                                                | Req ID | Requirement | Target |
                                                |---|---|---|
                                                | NFR-101 | Page load time for the dashboard | ≤ 2 seconds (95th percentile) |
                                                | NFR-102 | API response time for record retrieval | ≤ 500 ms (99th percentile) |
                                                | NFR-103 | Concurrent authenticated sessions | 50,000 minimum |
                                                | NFR-104 | Appointment slot search response time | ≤ 1 second for 30-day window |
                                                | NFR-105 | Message delivery latency | ≤ 60 seconds end-to-end |

                                                ### 4.2 Security

                                                | Req ID | Requirement |
                                                |---|---|
                                                | NFR-201 | All data in transit shall be encrypted using TLS 1.3. |
                                                | NFR-202 | All PHI at rest shall be encrypted using AES-256. |
                                                | NFR-203 | Session tokens shall expire after 15 minutes of inactivity. |
                                                | NFR-204 | All access to PHI shall be logged in an immutable audit trail with user ID, timestamp, resource accessed, and action performed. |
                                                | NFR-205 | The system shall undergo annual penetration testing by a qualified third party. |
                                                | NFR-206 | API endpoints shall enforce OAuth 2.0 with PKCE for public clients. |

                                                ### 4.3 Availability and Reliability

                                                | Req ID | Requirement | Target |
                                                |---|---|---|
                                                | NFR-301 | System uptime | 99.95% (measured monthly, excluding planned maintenance) |
                                                | NFR-302 | Recovery Time Objective (RTO) | ≤ 15 minutes |
                                                | NFR-303 | Recovery Point Objective (RPO) | ≤ 5 minutes |
                                                | NFR-304 | Automated failover to secondary region | Triggered within 60 seconds of primary region failure |

                                                ### 4.4 Accessibility

                                                | Req ID | Requirement |
                                                |---|---|
                                                | NFR-401 | The portal shall conform to WCAG 2.1 Level AA. |
                                                | NFR-402 | All interactive elements shall be operable via keyboard navigation. |
                                                | NFR-403 | Screen reader compatibility shall be validated with NVDA, JAWS, and VoiceOver. |
                                                | NFR-404 | Color contrast ratios shall meet 4.5:1 for normal text and 3:1 for large text. |

                                                ### 4.5 Scalability

                                                | Req ID | Requirement |
                                                |---|---|
                                                | NFR-501 | The system shall scale horizontally to handle a 3x increase in concurrent users within 5 minutes via auto-scaling policies. |
                                                | NFR-502 | Database read replicas shall be deployable without downtime. |

                                                ---

                                                ## 5. Requirement Traceability Matrix

                                                | Req ID | Stakeholder Need | Design Component | Test Case ID |
                                                |---|---|---|---|
                                                | FR-101 | SN-01: Patient self-service registration | Registration Module | TC-101, TC-102 |
                                                | FR-103 | SN-03: Secure access to health data | IAM / MFA Module | TC-105, TC-106 |
                                                | FR-201 | SN-05: At-a-glance health summary | Dashboard Component | TC-201, TC-202 |
                                                | FR-301 | SN-08: Easy appointment booking | Scheduling Integration | TC-301, TC-302 |
                                                | FR-401 | SN-10: Private communication with providers | Messaging Service | TC-401, TC-402 |
                                                | FR-501 | SN-12: Medication visibility and refills | Prescription Module | TC-501, TC-502 |
                                                | NFR-201 | SN-03: Secure access to health data | TLS Configuration | TC-SEC-01 |
                                                | NFR-301 | SN-15: Reliable access 24/7 | Infrastructure / HA | TC-HA-01, TC-HA-02 |
                                                | NFR-401 | SN-16: Accessible to all patients | UI / Frontend | TC-A11Y-01 through TC-A11Y-10 |

                                                ---

                                                ## 6. Appendix

                                                ### 6.1 Revision History

                                                | Version | Date | Author | Changes |
                                                |---|---|---|---|
                                                | 1.0 | 2025-08-15 | Pavlo Soletskyi | Initial draft |
                                                | 1.5 | 2025-10-01 | Pavlo Soletskyi | Added NFRs, traceability matrix, accessibility requirements |
                                                | 2.0 | 2025-12-10 | Pavlo Soletskyi | Incorporated stakeholder review feedback; added prescription management |
                                                | 2.1 | 2026-02-28 | Pavlo Soletskyi | Updated performance targets; added FHIR export requirement |
