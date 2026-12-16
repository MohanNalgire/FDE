# Phase 6: Distributed Systems

> [← Phase 5](Phase5.md) | [↑ FDE Index](../../README.md) | [Phase 7 →](Phase7.md)

## 6.1 Stage 1 · Software Architecture (App HLD) (Week 13)

> **Prerequisite:** Phase 1 · Stage 5; Phase 3 · Stages 1, 3
> **Core technologies:** Mermaid, Eraser.io, FastAPI
> **Hands-on deliverable:** Restructure your backend into Hexagonal Architecture so core domain logic has zero framework dependencies.

- **6.1.1** Hexagonal (Ports & Adapters)
- **6.1.2** Clean Architecture
- **6.1.3** Layered Architecture
- **6.1.4** Modular Monolith
- **6.1.5** trade-off analysis

## 6.2 Stage 2 · Distributed System Design (Week 14)

> **Prerequisite:** Phase 2 · Stage 1; Phase 3 · Stage 3; Phase 6 · Stage 1
> **Core technologies:** Nginx, HAProxy, Postgres Read Replicas
> **Hands-on deliverable:** Write a capacity estimation & scaling blueprint handling 10k concurrent requests with read replicas.

- **6.2.1** Horizontal vs. vertical scaling
- **6.2.2** L4/L7 load balancing
- **6.2.3** DB replication
- **6.2.4** sharding
- **6.2.5** consistent hashing
- **6.2.6** backpressure
- **6.2.7** capacity math

## 6.3 Stage 3 · Microservices Architecture (Week 15)

> **Prerequisite:** Phase 6 · Stages 1, 2
> **Core technologies:** FastAPI, OpenAPI, Consul / Envoy
> **Hands-on deliverable:** Split an ingestion service from your core query service with independent databases and a Saga workflow.

- **6.3.1** Bounded contexts
- **6.3.2** Database-per-Service
- **6.3.3** Service Discovery
- **6.3.4** Saga pattern (orchestration vs. choreography)
- **6.3.5** Strangler Fig

## 6.4 Stage 4 · Event-Driven Messaging (Week 16)

> **Prerequisite:** Phase 3 · Stage 2; Phase 6 · Stage 3
> **Core technologies:** Apache Kafka or RabbitMQ
> **Hands-on deliverable:** Connect your Transactional Outbox to Kafka/RabbitMQ to trigger asynchronous document processing events.

- **6.4.1** Pub/Sub vs. queues
- **6.4.2** consumer groups
- **6.4.3** partitions
- **6.4.4** offsets
- **6.4.5** dead-letter queues (DLQ)
- **6.4.6** at-least-once delivery
- **6.4.7** backpressure
