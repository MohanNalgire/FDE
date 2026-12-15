# Phase 6: Distributed Systems

> [← Phase 5](Phase5.md) | [↑ FDE Index](../../README.md) | [Phase 7 →](Phase7.md)

## 6.13 Stage 13 · Software Architecture (App HLD) (Week 13)

> **Prerequisite:** Stages 5, 9, 11
> **Core technologies:** Mermaid, Eraser.io, FastAPI
> **Hands-on deliverable:** Restructure your backend into Hexagonal Architecture so core domain logic has zero framework dependencies.

- **6.13.1** Hexagonal (Ports & Adapters)
- **6.13.2** Clean Architecture
- **6.13.3** Layered Architecture
- **6.13.4** Modular Monolith
- **6.13.5** trade-off analysis

## 6.14 Stage 14 · Distributed System Design (Week 14)

> **Prerequisite:** Stages 6, 11, 13
> **Core technologies:** Nginx, HAProxy, Postgres Read Replicas
> **Hands-on deliverable:** Write a capacity estimation & scaling blueprint handling 10k concurrent requests with read replicas.

- **6.14.1** Horizontal vs. vertical scaling
- **6.14.2** L4/L7 load balancing
- **6.14.3** DB replication
- **6.14.4** sharding
- **6.14.5** consistent hashing
- **6.14.6** backpressure
- **6.14.7** capacity math

## 6.15 Stage 15 · Microservices Architecture (Week 15)

> **Prerequisite:** Stages 13, 14
> **Core technologies:** FastAPI, OpenAPI, Consul / Envoy
> **Hands-on deliverable:** Split an ingestion service from your core query service with independent databases and a Saga workflow.

- **6.15.1** Bounded contexts
- **6.15.2** Database-per-Service
- **6.15.3** Service Discovery
- **6.15.4** Saga pattern (orchestration vs. choreography)
- **6.15.5** Strangler Fig

## 6.16 Stage 16 · Event-Driven Messaging (Week 16)

> **Prerequisite:** Stages 10, 15
> **Core technologies:** Apache Kafka or RabbitMQ
> **Hands-on deliverable:** Connect your Transactional Outbox to Kafka/RabbitMQ to trigger asynchronous document processing events.

- **6.16.1** Pub/Sub vs. queues
- **6.16.2** consumer groups
- **6.16.3** partitions
- **6.16.4** offsets
- **6.16.5** dead-letter queues (DLQ)
- **6.16.6** at-least-once delivery
- **6.16.7** backpressure
