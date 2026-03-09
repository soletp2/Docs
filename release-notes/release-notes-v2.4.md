# Release Notes — MedConnect Platform v2.4

## Release Date: March 3, 2026

| Field | Value |
|---|---|
| **Version** | 2.4.0 |
| **Release Type** | Minor (backward-compatible) |
| **Deployment Window** | March 3, 2026 02:00–04:00 UTC |
| **Author** | Pavlo Soletskyi |

---

## Highlights

Telehealth appointment support, notification quiet hours, lab result trend charts, and a 40% dashboard performance improvement.

---

## New Features

### Telehealth Appointment Booking

Patients can now schedule telehealth video appointments through the Patient Portal. New `appointment_type` parameter on `POST /appointments`. Video session links generated automatically; "Join Session" button appears 10 minutes before the scheduled time.

### Notification Quiet Hours

Users can configure quiet hours to suppress non-critical notifications. Critical notifications (security alerts, imminent appointment changes) bypass quiet hours. New `PUT /v1/notifications/preferences` endpoint with `quiet_hours` and per-category overrides.

### Lab Results Trend Charts

Interactive SVG-based trend charts for lab tests with 3+ data points. Abnormal values highlighted; reference range bands displayed. Mobile-friendly with pinch-to-zoom.

---

## Improvements

- **Dashboard load time reduced 40%** — from 1.8s to 1.1s (p95) via GraphQL batching and Redis cache warming
- - **Appointment slot search** — response time down from 1.2s to 0.6s with composite index
  - - **Notification throughput** — increased from 350K to 520K notifications/hour
    - - **Accessibility** — improved keyboard navigation, ARIA labels on charts, 5:1 contrast ratio
      - - **Developer Experience** — `documentation_url` in error responses, updated OpenAPI spec and Postman collection
       
        - ---

        ## Bug Fixes

        | ID | Description | Severity |
        |---|---|---|
        | BUG-1247 | Reminders sent in UTC instead of patient's local timezone | High |
        | BUG-1253 | Refill button active for expired medications | Medium |
        | BUG-1261 | Stale dashboard data after token refresh | Medium |
        | BUG-1269 | Attachment upload failed silently for 20–25 MB files | Low |
        | BUG-1274 | Provider search didn't reset when clearing specialty filter | Low |

        ---

        ## Deprecations

        | Item | Removal Target |
        |---|---|
        | `GET /v1/schedule` (legacy) | v3.0 (September 2026) |
        | Legacy SMS gateway | April 15, 2026 |

        ---

        ## Known Issues

        | ID | Description | Workaround |
        |---|---|---|
        | KNOWN-089 | "Join Session" button may not appear if third-party cookies blocked | Enable cookies for `*.medconnect.io` |
        | KNOWN-091 | Quiet hours don't apply to pre-queued notifications | Will deliver; fix in v2.5.0 |

        ---

        ## Deployment Notes

        **Prerequisites:** Apply migration `V2.4.0__telehealth_support.sql` before Scheduling Service deploy. Flush Redis after Patient Portal deploy. Enable Twilio video API.

        **Rollback:** `kubectl rollout undo` for each service; revert DB migration with `flyway undo -target=V2.3.2`; flush Redis.

        **Post-Deploy Monitoring:** Watch Patient Portal load times, telehealth booking rates, and notification delivery for 2 hours.
