—·———————# Scheduling Service — REST API Reference
## MedConnect Platform · API Version 2.0

**Base URL:** `https://api.medconnect.io/v2`  
**Authentication:** OAuth 2.0 Bearer Token (`scheduling:read`, `scheduling:write`)  
**Content Type:** `application/json`

---

## Overview

The Scheduling Service API enables clients to manage provider availability, appointment slots, and patient bookings. Write operations require the `scheduling:write` scope; read-only operations require `scheduling:read`.

### Rate Limiting

| Scope | Limit |
|---|---|
| Per-user (patient) | 60 requests/minute |
| Per-service (internal) | 1,000 requests/minute |

### Error Response Format

```json
{
  "error": {
      "code": "SLOT_NOT_AVAILABLE",
          "message": "The requested appointment slot is no longer available.",
              "details": { "slot_id": "slot_abc123" },
                  "request_id": "req_7f8g9h0i",
                      "documentation_url": "https://docs.medconnect.io/errors/SLOT_NOT_AVAILABLE"
                        }
                        }
                        ```

                        ### HTTP Status Codes

                        | Code | Meaning |
                        |---|---|
                        | `200` | Request succeeded |
                        | `201` | Resource created |
                        | `204` | Success, no response body |
                        | `400` | Invalid request |
                        | `401` | Missing or invalid token |
                        | `403` | Insufficient permissions |
                        | `404` | Resource not found |
                        | `409` | Conflict (e.g., double-booking) |
                        | `429` | Rate limit exceeded |

                        ---

                        ## Endpoints

                        ### List Providers

                        ```
                        GET /providers
                        ```

                        | Parameter | Type | Required | Description |
                        |---|---|---|---|
                        | `specialty` | string | No | Filter by specialty |
                        | `location_id` | string | No | Filter by clinic |
                        | `page` | integer | No | Page number (default: 1) |
                        | `page_size` | integer | No | Results per page (default: 20, max: 100) |

                        **Response `200`:**

                        ```json
                        {
                          "data": [
                              {
                                    "id": "prov_dr_smith",
                                          "name": "Dr. Sarah Smith",
                                                "specialty": "Internal Medicine",
                                                      "location": {
                                                              "id": "loc_clinic_a",
                                                                      "name": "MedConnect Clinic A"
                                                                            },
                                                                                  "accepting_new_patients": true,
                                                                                        "next_available_slot": "2026-03-10T09:00:00Z"
                                                                                            }
                                                                                              ],
                                                                                                "pagination": { "page": 1, "page_size": 20, "total_items": 42 }
                                                                                                }
                                                                                                ```

                                                                                                ### Get Provider Availability

                                                                                                ```
                                                                                                GET /providers/{providerId}/availability?from=2026-03-10&to=2026-03-17
                                                                                                ```

                                                                                                **Response `200`:**

                                                                                                ```json
                                                                                                {
                                                                                                  "provider_id": "prov_dr_smith",
                                                                                                    "slots": [
                                                                                                        {
                                                                                                              "id": "slot_001",
                                                                                                                    "start": "2026-03-10T09:00:00Z",
                                                                                                                          "end": "2026-03-10T09:30:00Z",
                                                                                                                                "duration_minutes": 30,
                                                                                                                                      "appointment_type": "in_person",
                                                                                                                                            "status": "available"
                                                                                                                                                }
                                                                                                                                                  ]
                                                                                                                                                  }
                                                                                                                                                  ```
                                                                                                                                                  
                                                                                                                                                  ### Create Appointment
                                                                                                                                                  
                                                                                                                                                  ```
                                                                                                                                                  POST /appointments
                                                                                                                                                  ```
                                                                                                                                                  
                                                                                                                                                  **Request:**
                                                                                                                                                  
                                                                                                                                                  ```json
                                                                                                                                                  {
                                                                                                                                                    "slot_id": "slot_001",
                                                                                                                                                      "patient_id": "pat_jane_doe",
                                                                                                                                                        "reason": "Annual physical examination",
                                                                                                                                                          "appointment_type": "in_person"
                                                                                                                                                          }
                                                                                                                                                          ```
                                                                                                                                                          
                                                                                                                                                          **Response `201`:**
                                                                                                                                                          
                                                                                                                                                          ```json
                                                                                                                                                          {
                                                                                                                                                            "id": "appt_12345",
                                                                                                                                                              "provider": { "id": "prov_dr_smith", "name": "Dr. Sarah Smith" },
                                                                                                                                                                "start": "2026-03-10T09:00:00Z",
                                                                                                                                                                  "end": "2026-03-10T09:30:00Z",
                                                                                                                                                                    "status": "confirmed",
                                                                                                                                                                      "confirmation_number": "MC-2026-78432"
                                                                                                                                                                      }
                                                                                                                                                                      ```
                                                                                                                                                                      
                                                                                                                                                                      ### Reschedule Appointment
                                                                                                                                                                      
                                                                                                                                                                      ```
                                                                                                                                                                      PATCH /appointments/{appointmentId}/reschedule
                                                                                                                                                                      ```
                                                                                                                                                                      
                                                                                                                                                                      ```json
                                                                                                                                                                      { "new_slot_id": "slot_005", "reason": "Schedule conflict" }
                                                                                                                                                                      ```
                                                                                                                                                                      
                                                                                                                                                                      Business rules: at least 2 hours before original time, same provider, max 3 reschedules.
                                                                                                                                                                      
                                                                                                                                                                      ### Cancel Appointment
                                                                                                                                                                      
                                                                                                                                                                      ```
                                                                                                                                                                      DELETE /appointments/{appointmentId}?reason=Patient+request
                                                                                                                                                                      ```
                                                                                                                                                                      
                                                                                                                                                                      **Response:** `204 No Content`
                                                                                                                                                                      
                                                                                                                                                                      ---
                                                                                                                                                                      
                                                                                                                                                                      ## Webhooks
                                                                                                                                                                      
                                                                                                                                                                      | Event | Trigger |
                                                                                                                                                                      |---|---|
                                                                                                                                                                      | `appointment.created` | New booking |
                                                                                                                                                                      | `appointment.rescheduled` | Moved to new slot |
                                                                                                                                                                      | `appointment.cancelled` | Cancelled |
                                                                                                                                                                      | `appointment.reminder.48h` | 48h before appointment |
                                                                                                                                                                      | `appointment.completed` | Visit complete |
                                                                                                                                                                      
                                                                                                                                                                      ---
                                                                                                                                                                      
                                                                                                                                                                      ## Changelog
                                                                                                                                                                      
                                                                                                                                                                      | Version | Date | Changes |
                                                                                                                                                                      |---|---|---|
                                                                                                                                                                      | 2.0 | 2026-02-01 | Telehealth, reschedule limits, webhooks |
                                                                                                                                                                      | 1.0 | 2025-07-01 | Initial release |
