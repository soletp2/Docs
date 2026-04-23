# Release Notes — Example Platform v2.4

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

Patients can now schedule telehealth video appointments through the Patient Portal. A new `appointment_type` parameter is available on `POST /appointments`. Video session links are generated automatically, and a **Join Session** button appears 10 minutes before the scheduled time.

### Notification Quiet Hours

Users can configure quiet hours to suppress non-critical notifications. Critical notifications, such as security alerts and imminent appointment changes, bypass quiet hours. A new `PUT /v1/notifications/preferences` endpoint supports `quiet_hours` and per-category overrides.

### Lab Results Trend Charts

Interactive SVG-based trend charts are now available for lab tests with three or more data points. Abnormal values are highlighted, reference range bands are displayed, and the charts are mobile-friendly with pinch-to-zoom support.

---

## Improvements

- **Dashboard load time reduced by 40%** from 1.8 s to 1.1 s (p95) through GraphQL batching and Redis cache warming
- **Appointment slot search** response time reduced from 1.2 s to 0.6 s through a composite index
- **Notification throughput** increased from 350,000 to 520,000 notifications per hour
- **Accessibility** improved with stronger keyboard navigation, ARIA labels on charts, and 5:1 contrast ratio support
- **Developer experience** improved with `documentation_url` in error responses and refreshed OpenAPI and Postman assets

---

## Bug Fixes

| ID | Description | Severity |
|---|---|---|
| BUG-1247 | Reminders sent in UTC instead of the user's local timezone | High |
| BUG-1253 | Refill button active for expired medications | Medium |
| BUG-1261 | Stale dashboard data after token refresh | Medium |
| BUG-1269 | Attachment upload failed silently for 20–25 MB files | Low |
| BUG-1274 | Provider search did not reset when clearing the specialty filter | Low |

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
| KNOWN-089 | **Join Session** button may not appear if third-party cookies are blocked | Enable cookies for `*.example-platform.test` |
| KNOWN-091 | Quiet hours do not apply to pre-queued notifications | Delivery proceeds as queued; fix planned for v2.5.0 |

---

## Deployment Notes

**Prerequisites:** Apply migration `V2.4.0__telehealth_support.sql` before the Scheduling Service deploy. Flush Redis after the Patient Portal deploy. Enable the video-session provider API.

**Rollback:** Run `kubectl rollout undo` for each service, revert the DB migration with `flyway undo -target=V2.3.2`, and flush Redis.

**Post-Deploy Monitoring:** Watch Patient Portal load times, telehealth booking rates, and notification delivery for 2 hours after release.
