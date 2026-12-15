# Phase 5: Distributed Systems

> [← Phase 4](Phase4.md) | [↑ FDE Index](../../README.md) | [Phase 6 →](Phase6.md)

## 5.13 Stage 13 · Software Architecture (App HLD) (Week 13)

> **Prerequisite:** Stages 5, 9, 11
> **Core technologies:** Mermaid, Eraser.io, FastAPI
> **Hands-on deliverable:** Restructure your backend into Hexagonal Architecture so core domain logic has zero framework dependencies.

- **5.13.1** Hexagonal (Ports & Adapters)
- **5.13.2** Clean Architecture
- **5.13.3** Layered Architecture
- **5.13.4** Modular Monolith
- **5.13.5** trade-off analysis

## 5.14 Stage 14 · Distributed System Design (Week 14)

> **Prerequisite:** Stages 6, 11, 13
> **Core technologies:** Nginx, HAProxy, Postgres Read Replicas
> **Hands-on deliverable:** Write a capacity estimation & scaling blueprint handling 10k concurrent requests with read replicas.

- **5.14.1** Horizontal vs. vertical scaling
- **5.14.2** L4/L7 load balancing
- **5.14.3** DB replication
- **5.14.4** sharding
- **5.14.5** consistent hashing
- **5.14.6** backpressure
- **5.14.7** capacity math

## 5.15 Stage 15 · Microservices Architecture (Week 15)

> **Prerequisite:** Stages 13, 14
> **Core technologies:** FastAPI, OpenAPI, Consul / Envoy
> **Hands-on deliverable:** Split an ingestion service from your core query service with independent databases and a Saga workflow.

- **5.15.1** Bounded contexts
- **5.15.2** Database-per-Service
- **5.15.3** Service Discovery
- **5.15.4** Saga pattern (orchestration vs. choreography)
- **5.15.5** Strangler Fig

## 5.16 Stage 16 · Event-Driven Messaging (Week 16)

> **Prerequisite:** Stages 10, 15
> **Core technologies:** Apache Kafka or RabbitMQ
> **Hands-on deliverable:** Connect your Transactional Outbox to Kafka/RabbitMQ to trigger asynchronous document processing events.

- **5.16.1** Pub/Sub vs. queues
- **5.16.2** consumer groups
- **5.16.3** partitions
- **5.16.4** offsets
- **5.16.5** dead-letter queues (DLQ)
- **5.16.6** at-least-once delivery
- **5.16.7** backpressure
