# Software Design Document (SDD)
## Notification Service — MedConnect Platform

| Field | Value |
|---|---|
| **Document ID** | SDD-NS-2026-003 |
| **Version** | 1.2 |
| **Status** | Approved |
| **Author** | Pavlo Soletskyi |
| **Last Updated** | 2026-03-01 |
| **Reviewers** | Andrii Koval (Lead Backend Engineer), Maria Santos (Architect) |

---

## 1. Introduction

### 1.1 Purpose

This document describes the software design for the **Notification Service**, a platform-level microservice responsible for delivering transactional and informational notifications to MedConnect users across multiple channels (email, SMS, push). It details the architectural decisions, component structure, data models, API contracts, and integration patterns that guide the implementation.

### 1.2 Scope

The Notification Service handles:

- Receiving notification requests from internal services via an asynchronous message broker
- - Rendering notification content from templates with dynamic data binding
  - - Routing notifications to the appropriate delivery channel(s) based on user preferences
    - - Tracking delivery status and supporting retry logic for transient failures
      - - Providing an API for querying notification history and managing preferences
       
        - ### 1.3 Design Goals
       
        - - **Reliability:** guarantee at-least-once delivery for all critical notifications
          - - **Scalability:** support 500,000+ notifications per hour during peak load
            - - **Extensibility:** adding a new channel (e.g., in-app, Slack) requires only a new channel adapter — no changes to the core pipeline
              - - **Observability:** every notification is traceable from request to delivery with structured logging and metrics
               
                - ---

                ## 2. Architecture Overview

                ### 2.1 Context Diagram

                ```
                ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
                │   Patient    │     │  Scheduling  │     │  Messaging   │
                │   Portal     │     │   Service    │     │   Service    │
                └──────┬───────┘     └──────┬───────┘     └──────┬───────┘
                       │                    │                    │
                       └────────────┬───────┘────────────────────┘
                                    │
                              ┌─────▼─────┐
                              │  Message   │
                              │  Broker    │
                              │ (RabbitMQ) │
                              └─────┬──────┘
                                    │
                         ┌──────────▼──────────┐
                         │  Notification       │
                         │  Service            │
                         │                     │
                         │  ┌───────────────┐  │
                         │  │ Event Consumer│  │
                         │  └───────┬───────┘  │
                         │          │          │
                         │  ┌───────▼───────┐  │
                         │  │Template Engine│  │
                         │  └───────┬───────┘  │
                         │          │          │
                         │  ┌───────▼───────┐  │
                         │  │ Channel Router│  │
                         │  └───┬───┬───┬───┘  │
                         │      │   │   │      │
                         └──────┼───┼───┼──────┘
                                │   │   │
                         ┌──────┘   │   └──────┐
                         │          │          │
                    ┌────▼───┐ ┌────▼───┐ ┌───▼────┐
                    │ Email  │ │  SMS   │ │  Push  │
                    │(SES)   │ │(Twilio)│ │ (FCM)  │
                    └────────┘ └────────┘ └────────┘
                ```

                ### 2.2 Component Descriptions

                **Event Consumer** — Listens to the `notifications.request` queue on RabbitMQ. Deserializes incoming `NotificationRequest` messages, validates the payload schema, and passes valid requests to the Template Engine. Invalid messages are routed to a dead-letter queue for investigation.

                **Template Engine** — Resolves the notification template by `templateId` and locale, then renders the final content by interpolating dynamic variables (e.g., patient name, appointment date). Templates are stored in a versioned template registry backed by PostgreSQL.

                **Channel Router** — Determines the target delivery channel(s) by querying the user's notification preferences from the Preferences API. Dispatches rendered content to one or more Channel Adapters. Supports priority-based fallback (e.g., if push delivery fails, retry via SMS).

                **Channel Adapters** — Isolated modules that implement the `ChannelAdapter` interface. Each adapter encapsulates the vendor-specific integration logic:

                - `EmailAdapter` — Amazon SES (SMTP/API)
                - - `SmsAdapter` — Twilio Programmable SMS
                  - - `PushAdapter` — Firebase Cloud Messaging (FCM)
                   
                    - **Delivery Tracker** — Persists delivery attempts and outcomes to the `notification_log` table. Exposes a read API for notification history. Publishes delivery status events (`delivered`, `failed`, `bounced`) back to the broker for downstream consumers.
                   
                    - ---

                    ## 3. Data Model

                    ### 3.1 Core Entities

                    #### `notification_request`

                    | Column | Type | Description |
                    |---|---|---|
                    | `id` | UUID | Primary key |
                    | `source_service` | VARCHAR(64) | Originating service name |
                    | `recipient_id` | UUID | Target user ID |
                    | `template_id` | VARCHAR(128) | Template identifier |
                    | `template_data` | JSONB | Key-value pairs for template rendering |
                    | `priority` | ENUM | `critical`, `high`, `normal`, `low` |
                    | `channels` | VARCHAR[] | Requested channels (overrides user prefs if set) |
                    | `created_at` | TIMESTAMPTZ | Request creation timestamp |
                    | `idempotency_key` | VARCHAR(128) | Prevents duplicate processing |

                    #### `notification_log`

                    | Column | Type | Description |
                    |---|---|---|
                    | `id` | UUID | Primary key |
                    | `request_id` | UUID | FK → `notification_request.id` |
                    | `channel` | VARCHAR(16) | `email`, `sms`, `push` |
                    | `status` | ENUM | `pending`, `sent`, `delivered`, `failed`, `bounced` |
                    | `vendor_message_id` | VARCHAR(256) | External ID from the delivery provider |
                    | `attempt_count` | INT | Number of delivery attempts |
                    | `last_attempt_at` | TIMESTAMPTZ | Timestamp of the most recent attempt |
                    | `error_detail` | TEXT | Error message on failure (nullable) |

                    #### `notification_template`

                    | Column | Type | Description |
                    |---|---|---|
                    | `id` | VARCHAR(128) | Template identifier (e.g., `appointment.reminder`) |
                    | `version` | INT | Template version |
                    | `locale` | VARCHAR(10) | Language/locale code (e.g., `en-US`, `uk-UA`) |
                    | `channel` | VARCHAR(16) | Target channel |
                    | `subject` | TEXT | Subject line (email) or title (push) |
                    | `body` | TEXT | Template body with Mustache-style placeholders |
                    | `is_active` | BOOLEAN | Whether this version is currently in use |

                    ### 3.2 Entity Relationship Diagram

                    ```
                    notification_request 1──────* notification_log
                            │
                            │ template_id
                            │
                    notification_template (id, version, locale, channel)
                    ```

                    ---

                    ## 4. API Design

                    ### 4.1 Internal Event Schema (RabbitMQ)

                    **Queue:** `notifications.request`
                    **Exchange:** `notifications.exchange` (topic)
                    **Routing key pattern:** `notifications.{priority}.{source}`

                    ```json
                    {
                      "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
                      "source_service": "scheduling-service",
                      "recipient_id": "usr_98765",
                      "template_id": "appointment.reminder.48h",
                      "template_data": {
                        "patient_name": "Jane Doe",
                        "appointment_date": "2026-03-15",
                        "appointment_time": "10:30 AM",
                        "provider_name": "Dr. Smith",
                        "location": "MedConnect Clinic — Building A, Room 204"
                      },
                      "priority": "high",
                      "channels": null,
                      "idempotency_key": "sched-appt-12345-48h-20260313"
                    }
                    ```

                    ### 4.2 REST API — Notification History

                    **`GET /v1/notifications`**

                    Returns a paginated list of notifications for the authenticated user.

                    | Parameter | Type | Required | Description |
                    |---|---|---|---|
                    | `channel` | string | No | Filter by channel (`email`, `sms`, `push`) |
                    | `status` | string | No | Filter by delivery status |
                    | `from` | ISO 8601 | No | Start date for date range filter |
                    | `to` | ISO 8601 | No | End date for date range filter |
                    | `page` | int | No | Page number (default: 1) |
                    | `page_size` | int | No | Results per page (default: 20, max: 100) |

                    **Response — 200 OK**

                    ```json
                    {
                      "data": [
                        {
                          "id": "notif_001",
                          "template_id": "appointment.reminder.48h",
                          "channel": "email",
                          "status": "delivered",
                          "subject": "Appointment Reminder — March 15",
                          "sent_at": "2026-03-13T10:30:00Z",
                          "delivered_at": "2026-03-13T10:30:03Z"
                        }
                      ],
                      "pagination": {
                        "page": 1,
                        "page_size": 20,
                        "total_items": 47,
                        "total_pages": 3
                      }
                    }
                    ```

                    ### 4.3 REST API — Notification Preferences

                    **`GET /v1/notifications/preferences`**

                    Returns the authenticated user's notification channel preferences.

                    **`PUT /v1/notifications/preferences`**

                    Updates the user's notification preferences.

                    ```json
                    {
                      "channels": {
                        "email": true,
                        "sms": true,
                        "push": false
                      },
                      "quiet_hours": {
                        "enabled": true,
                        "start": "22:00",
                        "end": "07:00",
                        "timezone": "Europe/Kyiv"
                      },
                      "category_overrides": {
                        "appointment.reminder": { "sms": true, "email": true, "push": true },
                        "marketing": { "sms": false, "email": true, "push": false }
                      }
                    }
                    ```

                    ---

                    ## 5. Processing Flow

                    ### 5.1 Notification Delivery — Sequence

                    ```
                    Producer          Broker         Consumer      Template      Router       Adapter       Tracker
                       │                │               │            │            │            │             │
                       │─ publish ─────►│               │            │            │            │             │
                       │                │── deliver ───►│            │            │            │             │
                       │                │               │─ resolve ─►│            │            │             │
                       │                │               │            │─ render ──►│            │             │
                       │                │               │            │            │─ lookup    │             │
                       │                │               │            │            │  prefs     │             │
                       │                │               │            │            │─ dispatch─►│             │
                       │                │               │            │            │            │─ send ──►   │
                       │                │               │            │            │            │◄─ ack ──    │
                       │                │               │            │            │            │─ log ──────►│
                       │                │               │            │            │            │             │
                    ```

                    ### 5.2 Retry Strategy

                    The service uses an exponential backoff retry policy for transient delivery failures:

                    | Attempt | Delay | Max Elapsed |
                    |---|---|---|
                    | 1 | Immediate | 0 s |
                    | 2 | 30 seconds | 30 s |
                    | 3 | 2 minutes | 2 min 30 s |
                    | 4 | 10 minutes | 12 min 30 s |
                    | 5 (final) | 30 minutes | 42 min 30 s |

                    After all retry attempts are exhausted, the notification is marked as `failed` and a `notification.delivery.failed` event is published for alerting.

                    Critical-priority notifications (e.g., security alerts) bypass quiet hours and trigger simultaneous delivery across all enabled channels.

                    ---

                    ## 6. Non-Functional Considerations

                    ### 6.1 Performance

                    - **Throughput target:** 500,000 notifications/hour sustained, 1M/hour burst
                    - - **End-to-end latency:** ≤ 5 seconds for normal priority; ≤ 2 seconds for critical priority
                      - - **Consumer concurrency:** 16 concurrent workers per pod, 4 pods minimum
                       
                        - ### 6.2 Reliability
                       
                        - - Idempotent processing guaranteed via `idempotency_key` deduplication with a 24-hour TTL in Redis
                          - - RabbitMQ configured with durable queues, publisher confirms, and manual consumer acknowledgments
                            - - Dead-letter queue captures unprocessable messages for investigation
                             
                              - ### 6.3 Monitoring and Alerting
                             
                              - | Metric | Alert Threshold |
                              - |---|---|
                              - | `notification.delivery.failure_rate` | > 5% over 5-minute window |
                              - | `notification.processing.latency_p99` | > 10 seconds |
                              - | `notification.queue.depth` | > 10,000 messages for > 2 minutes |
                              - | `notification.dlq.count` | > 0 (immediate alert) |
                             
                              - ### 6.4 Security
                             
                              - - Notification content containing PHI is encrypted at rest in the `notification_log` table
                                - - Template rendering is sandboxed to prevent injection attacks
                                  - - All inter-service communication uses mTLS
                                    - - API access requires a valid OAuth 2.0 Bearer token with the `notifications:read` or `notifications:write` scope
                                     
                                      - ---

                                      ## 7. Revision History

                                      | Version | Date | Author | Changes |
                                      |---|---|---|---|
                                      | 1.0 | 2025-11-20 | Pavlo Soletskyi | Initial design |
                                      | 1.1 | 2026-01-15 | Pavlo Soletskyi | Added quiet hours, category overrides, retry strategy |
                                      | 1.2 | 2026-03-01 | Pavlo Soletskyi | Updated throughput targets; added monitoring thresholds |
