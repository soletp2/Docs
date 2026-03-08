# Runbook: Notification Service
## MedConnect Platform — Operations Guide

| Field | Value |
|---|---|
| **Service** | notification-service |
| **Owner** | Platform Engineering Team |
| **On-Call Rotation** | #oncall-platform (PagerDuty) |
| **Escalation** | Andrii Koval (Lead), Maria Santos (Architect) |
| **Last Updated** | 2026-03-01 |
| **Author** | Pavlo Soletskyi |

---

## 1. Service Overview

The Notification Service delivers transactional notifications (email, SMS, push) to MedConnect users. It consumes events from RabbitMQ and routes rendered messages through channel-specific adapters (Amazon SES, Twilio, Firebase Cloud Messaging).

**Critical Dependencies:**

| Dependency | Type | Impact if Unavailable |
|---|---|---|
| RabbitMQ (Amazon MQ) | Message broker | No new notifications processed; messages queue in broker |
| PostgreSQL | Template store + delivery log | Cannot render templates or log delivery status |
| Redis | Idempotency cache | Risk of duplicate notifications |
| Amazon SES | Email delivery | Email channel unavailable; fallback to SMS if configured |
| Twilio | SMS delivery | SMS channel unavailable |
| Firebase Cloud Messaging | Push delivery | Push channel unavailable |

**Health Check Endpoint:** `GET /health` → returns `200 OK` with component status

```json
{
  "status": "healthy",
  "components": {
    "rabbitmq": "connected",
    "postgresql": "connected",
    "redis": "connected"
  },
  "version": "2.4.1",
  "uptime_seconds": 432000
}
```

---

## 2. Alert Response Procedures

### 2.1 HIGH FAILURE RATE — `notification.delivery.failure_rate > 5%`

**Severity:** P2 (High)
**SLA:** Acknowledge within 15 minutes, resolve within 2 hours

**Symptoms:**
- Grafana dashboard shows delivery failure rate above 5%
- - PagerDuty alert: `NotificationDeliveryFailureRate`
  - - Users may report not receiving notifications
   
    - **Diagnosis Steps:**
   
    - 1. Check which channel is failing:
      2.    ```bash
               # Query recent failures by channel
               kubectl exec -it notification-service-0 -- \
                 curl -s localhost:8080/metrics | grep notification_delivery_failures_total
               ```

            2. Check the channel adapter logs:
            3.    ```bash
                     kubectl logs -l app=notification-service --since=15m | grep "ERROR" | head -50
                     ```

                  3. Verify external provider status:
                  4.    - Amazon SES: https://health.aws.amazon.com/ (check us-east-1 SES)
                        -    - Twilio: https://status.twilio.com/
                             -    - Firebase: https://status.firebase.google.com/
                              
                                  - **Resolution:**
                              
                                  - | Root Cause | Action |
                                  - |---|---|
                                  - | SES sending limit reached | Request limit increase via AWS Support; temporarily route critical emails via backup SMTP |
                                  - | Twilio API errors (5xx) | Wait for Twilio recovery; enable email fallback for SMS-only users |
                                  - | FCM token expired | Trigger token refresh via `POST /internal/push-tokens/refresh` |
                                  - | Invalid template data | Check dead-letter queue; fix template and reprocess |
                                  - | Network timeout to provider | Check VPC/NAT Gateway; restart affected pods |
                              
                                  - **Rollback:** Not applicable (stateless delivery). If a code deployment caused the issue, roll back via:
                                  - ```bash
                                    kubectl rollout undo deployment/notification-service
                                    ```

                                    ---

                                    ### 2.2 QUEUE DEPTH SPIKE — `notification.queue.depth > 10,000`

                                    **Severity:** P2 (High)
                                    **SLA:** Acknowledge within 15 minutes

                                    **Symptoms:**
                                    - RabbitMQ management UI shows growing queue depth
                                    - - Notifications are delayed
                                      - - Grafana: `notification_queue_depth` metric rising
                                       
                                        - **Diagnosis Steps:**
                                       
                                        - 1. Check consumer health:
                                          2.    ```bash
                                                   kubectl get pods -l app=notification-service
                                                   # Look for CrashLoopBackOff or OOMKilled
                                                   ```

                                                2. Check consumer processing rate:
                                                3.    ```bash
                                                         kubectl exec -it notification-service-0 -- \
                                                           curl -s localhost:8080/metrics | grep notification_processing_rate
                                                         ```

                                                      3. Check RabbitMQ connections:
                                                      4.    ```bash
                                                               # Via RabbitMQ management API
                                                               curl -u admin:$RABBITMQ_PASS https://rabbitmq.internal:15672/api/queues/%2F/notifications.request
                                                               ```

                                                            **Resolution:**

                                                        | Root Cause | Action |
                                                  |---|---|
                                                  | Consumer pods crashed | Restart: `kubectl rollout restart deployment/notification-service` |
                                                  | Processing bottleneck | Scale up: `kubectl scale deployment/notification-service --replicas=8` |
                                                  | Database connection pool exhausted | Check PostgreSQL connections; increase pool size in config |
                                                  | Memory pressure (OOMKilled) | Increase memory limits in deployment spec |

                                                  ---

                                            ### 2.3 DEAD-LETTER QUEUE NON-EMPTY — `notification.dlq.count > 0`

                                          **Severity:** P3 (Medium)
                                          **SLA:** Investigate within 1 business day

                                          **Symptoms:**
                                          - Messages in `notifications.request.dlq` queue
                                          - - Grafana alert: `NotificationDLQNonEmpty`
                                           
                                            - **Diagnosis Steps:**
                                           
                                            - 1. Inspect messages in the DLQ:
                                              2.    ```bash
                                                       # Peek at DLQ messages without consuming
                                                       kubectl exec -it rabbitmq-0 -- \
                                                         rabbitmqadmin get queue=notifications.request.dlq count=5
                                                       ```

                                                    2. Check the `x-death` headers for rejection reason
                                                
                                                    3. 3. Common causes: malformed payload, missing template, invalid recipient ID
                                                      
                                                       4. **Resolution:**
                                                      
                                                       5. 1. Fix the root cause (bad payload, missing template, etc.)
                                                          2. 2. Reprocess valid messages:
                                                             3.    ```bash
                                                                      # Move messages back to main queue
                                                                      kubectl exec -it notification-service-0 -- \
                                                                        curl -X POST localhost:8080/internal/dlq/reprocess
                                                                      ```
                                                                   3. Discard permanently invalid messages after documenting
                                                               
                                                                   4. ---
                                                               
                                                                   5. ## 3. Common Operations
                                                               
                                                                   6. ### 3.1 Deploying a New Version
                                                               
                                                                   7. ```bash
                                                                      # 1. Verify the image is available
                                                                      docker pull ghcr.io/medconnect/notification-service:$NEW_VERSION

                                                                      # 2. Update the deployment
                                                                      kubectl set image deployment/notification-service \
                                                                        notification-service=ghcr.io/medconnect/notification-service:$NEW_VERSION

                                                                      # 3. Monitor the rollout
                                                                      kubectl rollout status deployment/notification-service

                                                                      # 4. Verify health
                                                                      curl -s https://notification-service.internal/health | jq .
                                                                      ```

                                                                      ### 3.2 Adding a New Notification Template

                                                                      1. Insert the template into PostgreSQL:
                                                                      2.    ```sql
                                                                               INSERT INTO notification_template (id, version, locale, channel, subject, body, is_active)
                                                                               VALUES (
                                                                                 'prescription.refill.approved',
                                                                                 1,
                                                                                 'en-US',
                                                                                 'email',
                                                                                 'Your Prescription Refill Has Been Approved',
                                                                                 'Hello {{patient_name}}, your refill for {{medication_name}} has been approved.',
                                                                                 true
                                                                               );
                                                                               ```

                                                                            2. Test with a dry-run request:
                                                                            3.    ```bash
                                                                                     curl -X POST https://notification-service.internal/internal/test-render \
                                                                                       -H "Content-Type: application/json" \
                                                                                       -d '{
                                                                                         "template_id": "prescription.refill.approved",
                                                                                         "locale": "en-US",
                                                                                         "channel": "email",
                                                                                         "data": { "patient_name": "Test User", "medication_name": "Lisinopril 10mg" }
                                                                                       }'
                                                                                     ```

                                                                                  ### 3.3 Scaling for Expected Load

                                                                              For anticipated high-traffic events (e.g., mass appointment reminders):

                                                                        ```bash
                                                                        # Pre-scale consumers
                                                                        kubectl scale deployment/notification-service --replicas=12

                                                                        # Monitor throughput
                                                                        watch -n 5 'kubectl exec notification-service-0 -- curl -s localhost:8080/metrics | grep processing_rate'

                                                                        # Scale back after peak
                                                                        kubectl scale deployment/notification-service --replicas=4
                                                                        ```

                                                                        ---

                                                                      ## 4. Monitoring Dashboard

                                                                      **Grafana Dashboard:** `MedConnect / Notification Service`

                                                                      Key panels:

                                                                      | Panel | Description |
                                                                      |---|---|
                                                                      | Delivery Success Rate | Percentage of successfully delivered notifications (target: > 99%) |
                                                                      | Processing Latency (p50/p95/p99) | Time from event consumption to delivery attempt |
                                                                      | Queue Depth | Current messages waiting in `notifications.request` |
                                                                      | Channel Breakdown | Delivery volume by channel (email/SMS/push) |
                                                                      | Error Rate by Channel | Failure percentage per channel adapter |
                                                                      | DLQ Size | Dead-letter queue message count |

                                                                      ---

                                                                      ## 5. Contacts

                                                                      | Role | Name | Contact |
                                                                      |---|---|---|
                                                                      | Service Owner | Andrii Koval | @andrii.koval (Slack) |
                                                                      | Platform On-Call | Rotation | #oncall-platform (Slack), PagerDuty |
                                                                      | AWS Support | — | AWS Support Console (Business tier) |
                                                                      | Twilio Support | — | support@twilio.com |
