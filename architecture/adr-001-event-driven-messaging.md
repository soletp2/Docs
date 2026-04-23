# ADR-001: Event-Driven Messaging for Inter-Service Communication

| Field             | Value                                                                                        |
| ----------------- | -------------------------------------------------------------------------------------------- |
| **Status**        | Accepted                                                                                     |
| **Decision Date** | 2025-09-12                                                                                   |
| **Last Reviewed** | 2026-04-23                                                                                   |
| **Deciders**      | Architecture Review Board, Platform Engineering Representative, Documentation Representative |
| **Category**      | Architecture                                                                                 |

---

## Context

The Example Platform consists of 12 microservices that need to communicate reliably. The current architecture relies on synchronous REST calls between services. This creates several problems:

- **Tight coupling:** services must know each other's addresses and API contracts at call time
- **Cascade failures:** if the Notification Service is down, the Scheduling Service's appointment booking call fails even though the booking itself succeeded
- **Scalability bottlenecks:** synchronous calls create back-pressure when downstream services cannot keep up during peak load
- **Inconsistent data:** partial failures in multi-service workflows (e.g., create appointment → reserve inventory → send notification) leave the system in inconsistent states without manual intervention

The platform is projected to grow from 5,000 to 50,000 daily active users within 12 months, and the current synchronous approach will not scale to meet the projected throughput.

## Decision

We will adopt an **event-driven architecture** using **RabbitMQ** as the central message broker for all asynchronous inter-service communication.

Each service will:

1. **Publish domain events** to topic exchanges when meaningful state changes occur (e.g., `appointment.created`, `prescription.refill.requested`)
2. **Subscribe to relevant events** through dedicated queues with routing key bindings
3. **Retain synchronous REST/gRPC** only for queries that require immediate responses (e.g., "get available appointment slots")

### Decision drivers

- Minimize service coupling across transactional workflows
- Isolate downstream failures from core business transactions
- Improve scalability during peak appointment and notification traffic
- Reduce the amount of custom retry and dead-letter handling code

RabbitMQ was selected over Apache Kafka for the following reasons:

| Criterion                   | RabbitMQ                                | Apache Kafka                          |
| --------------------------- | --------------------------------------- | ------------------------------------- |
| Message routing flexibility | Advanced exchanges and routing patterns | Primarily topic and partition based   |
| Delivery guarantees         | Per-message acknowledgment              | Offset tracking at consumer level     |
| Operational complexity      | Moderate and familiar to the team       | Higher due to platform administration |
| Message ordering            | Per-queue FIFO                          | Per-partition ordering                |
| Team expertise              | Existing production experience          | No current production experience      |
| Latency                     | Low latency for transactional messages  | Optimized for streaming throughput    |
| Use case fit                | Transactional messaging and task queues | Event streaming and log aggregation   |

## Consequences

**Positive:**

- Services are decoupled: publishers and consumers evolve independently
- Failures are isolated: the Scheduling Service can book an appointment and publish an event even if the Notification Service is temporarily unavailable
- Horizontal scalability: add more consumer instances to handle increased load without modifying publishers
- Retry and dead-letter support are built into RabbitMQ, reducing custom error-handling code
- Event sourcing potential: domain events can be replayed for debugging, auditing, or rebuilding state

**Negative:**

- Increased infrastructure complexity: RabbitMQ cluster must be provisioned, monitored, and maintained (mitigated by using a managed broker service)
- Eventual consistency: consumers process events asynchronously, so there is a brief window where data may be out of sync across services
- Debugging is harder: tracing a request across multiple services and queues requires distributed tracing (we will adopt OpenTelemetry)
- Schema evolution: event payloads must be versioned carefully to avoid breaking consumers (we will adopt a schema registry with JSON Schema validation)

**Neutral:**

- Synchronous APIs remain for read-heavy, latency-sensitive operations
- Existing REST endpoints are preserved for backward compatibility during migration; the transition will be phased over 3 sprints

## Compliance

This decision has been reviewed for HIPAA compliance. All events containing PHI will be encrypted using AES-256 before being published to the broker. RabbitMQ will be configured with TLS for all connections, and access will be restricted to service accounts with per-queue permissions.

---

## Related Documents

- [SDD-NS-2026-003 — Notification Service Design](../software-design/design-doc-notification-service.md)
- [SRS-PP-2026-001 — Patient Portal Requirements](../software-requirements/srs-patient-portal.md)

---

## Revision History

| Version | Date       | Author           | Changes                                                       |
| ------- | ---------- | ---------------- | ------------------------------------------------------------- |
| 1.0     | 2025-09-12 | Portfolio Sample | Initial ADR decision record                                   |
| 1.1     | 2026-04-23 | Portfolio Sample | Standardized metadata, decision drivers, and table formatting |
