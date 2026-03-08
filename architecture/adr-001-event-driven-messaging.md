# ADR-001: Adopt Event-Driven Architecture for Inter-Service Communication

| Field | Value |
|---|---|
| **Status** | Accepted |
| **Date** | 2025-09-12 |
| **Deciders** | Pavlo Soletskyi (Tech Writer / Documentation Lead), Andrii Koval (Lead Architect), Olena Marchuk (Principal Engineer) |
| **Category** | Architecture |

---

## Context

The MedConnect platform consists of 12 microservices that need to communicate reliably. The current architecture relies on synchronous REST calls between services. This creates several problems:

- **Tight coupling:** services must know each other's addresses and API contracts at call time
- - **Cascade failures:** if the Notification Service is down, the Scheduling Service's appointment booking call fails even though the booking itself succeeded
  - - **Scalability bottlenecks:** synchronous calls create back-pressure when downstream services cannot keep up during peak load
    - - **Inconsistent data:** partial failures in multi-service workflows (e.g., create appointment → reserve inventory → send notification) leave the system in inconsistent states without manual intervention
     
      - The platform is projected to grow from 5,000 to 50,000 daily active users within 12 months, and the current synchronous approach will not scale to meet the projected throughput.
     
      - ## Decision
     
      - We will adopt an **event-driven architecture** using **RabbitMQ** as the central message broker for all asynchronous inter-service communication.
     
      - Each service will:
     
      - 1. **Publish domain events** to topic exchanges when meaningful state changes occur (e.g., `appointment.created`, `prescription.refill.requested`)
        2. 2. **Subscribe to relevant events** through dedicated queues with routing key bindings
           3. 3. **Retain synchronous REST/gRPC** only for queries that require immediate responses (e.g., "get available appointment slots")
             
              4. RabbitMQ was selected over Apache Kafka for the following reasons:
             
              5. | Criterion | RabbitMQ | Apache Kafka |
              6. |---|---|---|
              7. | Message routing flexibility | Advanced (topic, headers, fanout exchanges) | Limited (topic-based partitions) |
              8. | Delivery guarantees | Per-message acknowledgment | Offset-based (consumer responsibility) |
              9. | Operational complexity | Moderate (familiar to the team) | High (ZooKeeper/KRaft, partition management) |
              10. | Message ordering | Per-queue FIFO | Per-partition ordering |
              11. | Team expertise | 3 engineers with production experience | No team experience |
              12. | Latency | Sub-millisecond for small messages | Higher due to batching |
              13. | Use case fit | Transactional messaging, task queues | Event streaming, log aggregation |
             
              14. ## Consequences
             
              15. **Positive:**
             
              16. - Services are decoupled: publishers and consumers evolve independently
                  - - Failures are isolated: the Scheduling Service can book an appointment and publish an event even if the Notification Service is temporarily unavailable
                    - - Horizontal scalability: add more consumer instances to handle increased load without modifying publishers
                      - - Retry and dead-letter support are built into RabbitMQ, reducing custom error-handling code
                        - - Event sourcing potential: domain events can be replayed for debugging, auditing, or rebuilding state
                         
                          - **Negative:**
                         
                          - - Increased infrastructure complexity: RabbitMQ cluster must be provisioned, monitored, and maintained (mitigated by using Amazon MQ managed service)
                            - - Eventual consistency: consumers process events asynchronously, so there is a brief window where data may be out of sync across services
                              - - Debugging is harder: tracing a request across multiple services and queues requires distributed tracing (we will adopt OpenTelemetry)
                                - - Schema evolution: event payloads must be versioned carefully to avoid breaking consumers (we will adopt a schema registry with JSON Schema validation)
                                 
                                  - **Neutral:**
                                 
                                  - - Synchronous APIs remain for read-heavy, latency-sensitive operations
                                    - - Existing REST endpoints are preserved for backward compatibility during migration; the transition will be phased over 3 sprints
                                     
                                      - ## Compliance
                                     
                                      - This decision has been reviewed for HIPAA compliance. All events containing PHI will be encrypted using AES-256 before being published to the broker. RabbitMQ will be configured with TLS for all connections, and access will be restricted to service accounts with per-queue permissions.
                                     
                                      - ---

                                      ## Related Documents

                                      - [SDD-NS-2026-003 — Notification Service Design](../software-design/design-doc-notification-service.md)
                                      - - [SRS-PP-2026-001 — Patient Portal Requirements](../software-requirements/srs-patient-portal.md)
