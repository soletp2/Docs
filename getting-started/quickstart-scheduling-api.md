# Getting Started: Scheduling Service API

## Example Platform — Developer Quickstart

| Field | Value |
|---|---|
| **Document ID** | QS-SCHED-2026-001 |
| **API Version** | 2.0 |
| **Author** | Pavlo Soletskyi |
| **Last Updated** | 2026-04-10 |
| **Audience** | Backend developers integrating with the Scheduling Service |
| **Time to complete** | ~15 minutes |
| **Prerequisites** | API credentials, `curl` or Postman |
| **Classification** | Portfolio Sample / Sanitized |

---

## Overview

The Scheduling Service API lets you manage provider availability, appointment slots, and patient bookings on the Example Platform. By the end of this guide you will be able to:

1. Authenticate and obtain an access token
2. Search for available providers
3. Retrieve appointment slots
4. Book an appointment
5. Receive a webhook notification when the booking is confirmed

---

## Before You Begin

You need the following to complete this quickstart:

| Item | Where to get it |
|---|---|
| **Client ID** and **Client Secret** | Developer Portal → Settings → API Credentials |
| **API Base URL** | `https://api.example-platform.test/v2` |
| **Webhook endpoint** (optional) | Any publicly reachable HTTPS URL to receive booking events |

> **Sandbox vs. Production:** All examples in this guide use the sandbox environment. Sandbox data resets nightly. When you are ready to go live, replace `sandbox.example-platform.test` with `api.example-platform.test` and use your production credentials.

---

## Step 1: Authenticate

The Scheduling Service uses OAuth 2.0 Client Credentials for service-to-service authentication and OAuth 2.0 + PKCE for user-facing applications.

**Request an access token:**

```bash
curl -X POST https://auth.example-platform.test/oauth/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=client_credentials" \
  -d "client_id=YOUR_CLIENT_ID" \
  -d "client_secret=YOUR_CLIENT_SECRET" \
  -d "scope=scheduling:read scheduling:write"
```

**Response:**

```json
{
  "access_token": "eyJhbGciOiJSUzI1NiIs...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "scope": "scheduling:read scheduling:write"
}
```

Use this token in the `Authorization` header for all subsequent requests:

```
Authorization: Bearer eyJhbGciOiJSUzI1NiIs...
```

> **Token lifetime:** Access tokens expire after 1 hour. Your application should request a new token before the current one expires. Do not hardcode tokens.

---

## Step 2: Find a Provider

Search for providers by specialty and location:

```bash
curl -X GET "https://api.example-platform.test/v2/providers?specialty=Internal+Medicine&location_id=loc_example_a" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

**Response:**

```json
{
  "data": [
    {
      "id": "prov_sample_001",
      "name": "Dr. A. Sample",
      "specialty": "Internal Medicine",
      "location": {
        "id": "loc_example_a",
        "name": "Example Clinic A"
      },
      "accepting_new_patients": true,
      "next_available_slot": "2026-03-10T09:00:00Z"
    },
    {
      "id": "prov_sample_002",
      "name": "Dr. B. Example",
      "specialty": "Internal Medicine",
      "location": {
        "id": "loc_example_a",
        "name": "Example Clinic A"
      },
      "accepting_new_patients": true,
      "next_available_slot": "2026-03-11T14:00:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "page_size": 20,
    "total_items": 2
  }
}
```

Note the `id` of the provider you want to book with — you will need it in the next step.

---

## Step 3: Check Available Slots

Retrieve the provider's open appointment slots for a given date range:

```bash
curl -X GET "https://api.example-platform.test/v2/providers/prov_sample_001/availability?from=2026-03-10&to=2026-03-14" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

**Response:**

```json
{
  "provider_id": "prov_sample_001",
  "slots": [
    {
      "id": "slot_101",
      "start": "2026-03-10T09:00:00Z",
      "end": "2026-03-10T09:30:00Z",
      "duration_minutes": 30,
      "appointment_type": "in_person",
      "status": "available"
    },
    {
      "id": "slot_102",
      "start": "2026-03-10T10:00:00Z",
      "end": "2026-03-10T10:30:00Z",
      "duration_minutes": 30,
      "appointment_type": "in_person",
      "status": "available"
    },
    {
      "id": "slot_201",
      "start": "2026-03-11T14:00:00Z",
      "end": "2026-03-11T14:30:00Z",
      "duration_minutes": 30,
      "appointment_type": "telehealth",
      "status": "available"
    }
  ]
}
```

> **Slot freshness:** Slots reflect real-time provider availability. A slot can be booked by another patient between the time you retrieve it and the time you attempt to book. If this happens, the API returns `409 Conflict` — retry with a different slot.

---

## Step 4: Book an Appointment

Create an appointment by submitting the selected slot ID and patient ID:

```bash
curl -X POST "https://api.example-platform.test/v2/appointments" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "slot_id": "slot_101",
    "patient_id": "pat_sample_001",
    "reason": "Annual physical examination",
    "appointment_type": "in_person"
  }'
```

**Response — `201 Created`:**

```json
{
  "id": "appt_78432",
  "provider": {
    "id": "prov_sample_001",
    "name": "Dr. A. Sample"
  },
  "patient_id": "pat_sample_001",
  "start": "2026-03-10T09:00:00Z",
  "end": "2026-03-10T09:30:00Z",
  "status": "confirmed",
  "confirmation_number": "EP-2026-78432",
  "location": {
    "id": "loc_example_a",
    "name": "Example Clinic A",
    "address": "Building A, Room 204"
  }
}
```

The appointment is confirmed immediately. The patient receives a confirmation notification via their preferred channel (email, SMS, or push), and reminder notifications are sent at 48 hours and 2 hours before the appointment.

---

## Step 5: Receive Webhook Events (Optional)

To receive real-time booking events, register a webhook endpoint in the Developer Portal or via the API:

```bash
curl -X POST "https://api.example-platform.test/v2/webhooks" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://your-service.example.test/webhooks/scheduling",
    "events": ["appointment.created", "appointment.rescheduled", "appointment.cancelled"],
    "secret": "your_webhook_signing_secret"
  }'
```

When an appointment is created, your endpoint receives a `POST` request:

```json
{
  "event": "appointment.created",
  "timestamp": "2026-03-10T08:45:12Z",
  "data": {
    "appointment_id": "appt_78432",
    "provider_id": "prov_sample_001",
    "patient_id": "pat_sample_001",
    "start": "2026-03-10T09:00:00Z",
    "status": "confirmed"
  }
}
```

**Verifying webhook signatures:** Each webhook request includes an `X-Signature-256` header containing an HMAC-SHA256 signature of the request body, signed with your webhook secret. Always verify this signature before processing the event.

```python
import hmac
import hashlib

def verify_signature(payload_body, signature_header, secret):
    expected = hmac.new(
        secret.encode('utf-8'),
        payload_body,
        hashlib.sha256
    ).hexdigest()
    return hmac.compare_digest(f"sha256={expected}", signature_header)
```

---

## Error Handling

The API uses standard HTTP status codes. All error responses follow a consistent format:

```json
{
  "error": {
    "code": "SLOT_NOT_AVAILABLE",
    "message": "The requested appointment slot is no longer available.",
    "details": { "slot_id": "slot_101" },
    "request_id": "req_7f8g9h0i",
    "documentation_url": "https://docs.example-platform.test/errors/SLOT_NOT_AVAILABLE"
  }
}
```

**Common errors during booking:**

| Status | Code | Cause | Resolution |
|---|---|---|---|
| `400` | `INVALID_REQUEST` | Missing required field or invalid format | Check the request body against the API reference |
| `401` | `UNAUTHORIZED` | Token expired or missing | Request a new access token (Step 1) |
| `404` | `PATIENT_NOT_FOUND` | Patient ID does not exist | Verify the patient ID in your system |
| `409` | `SLOT_NOT_AVAILABLE` | Slot was booked by another patient | Fetch updated availability (Step 3) and select a different slot |
| `429` | `RATE_LIMITED` | Too many requests (> 60/min for patient scope) | Wait and retry with exponential backoff |

---

## Rate Limits

| Scope | Limit | Header |
|---|---|---|
| Per-user (patient-facing) | 60 requests/minute | `X-RateLimit-Limit: 60` |
| Per-service (internal) | 1,000 requests/minute | `X-RateLimit-Limit: 1000` |

Rate limit status is included in every response:

```
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 57
X-RateLimit-Reset: 1741612800
```

---

## Next Steps

| Topic | Link |
|---|---|
| Full API Reference | [REST API — Scheduling Service](../api-documentation/rest-api-reference-scheduling.md) |
| Appointment lifecycle and webhooks | [SDD — Notification Service](../software-design/design-doc-notification-service.md) |
| Authentication deep dive | [Test Cases — Portal Authentication](../testing/test-cases-patient-portal-auth.md) |
| Platform architecture | [ADR-001 — Event-Driven Messaging](../architecture/adr-001-event-driven-messaging.md) |

---

## Revision History

| Version | Date | Author | Changes |
|---|---|---|---|
| 1.0 | 2026-04-10 | Portfolio Sample | Initial quickstart guide |
