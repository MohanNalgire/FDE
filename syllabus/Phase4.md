# Phase 4: Distributed Systems & Multi-Cloud Architecture (Weeks 13–20)

## 4.13 Stage 13 · Software Architecture (App HLD) (Week 13)

> **Prerequisite:** Stages 5, 9, 11
> **Core technologies:** Mermaid, Eraser.io, FastAPI
> **Hands-on deliverable:** Restructure your backend into Hexagonal Architecture so core domain logic has zero framework dependencies.

- **4.13.1** Hexagonal (Ports & Adapters)
- **4.13.2** Clean Architecture
- **4.13.3** Layered Architecture
- **4.13.4** Modular Monolith
- **4.13.5** trade-off analysis

## 4.14 Stage 14 · Distributed System Design (Week 14)

> **Prerequisite:** Stages 6, 11, 13
> **Core technologies:** Nginx, HAProxy, Postgres Read Replicas
> **Hands-on deliverable:** Write a capacity estimation & scaling blueprint handling 10k concurrent requests with read replicas.

- **4.14.1** Horizontal vs. vertical scaling
- **4.14.2** L4/L7 load balancing
- **4.14.3** DB replication
- **4.14.4** sharding
- **4.14.5** consistent hashing
- **4.14.6** backpressure
- **4.14.7** capacity math

## 4.15 Stage 15 · Microservices Architecture (Week 15)

> **Prerequisite:** Stages 13, 14
> **Core technologies:** FastAPI, OpenAPI, Consul / Envoy
> **Hands-on deliverable:** Split an ingestion service from your core query service with independent databases and a Saga workflow.

- **4.15.1** Bounded contexts
- **4.15.2** Database-per-Service
- **4.15.3** Service Discovery
- **4.15.4** Saga pattern (orchestration vs. choreography)
- **4.15.5** Strangler Fig

## 4.16 Stage 16 · Event-Driven Messaging (Week 16)

> **Prerequisite:** Stages 10, 15
> **Core technologies:** Apache Kafka or RabbitMQ
> **Hands-on deliverable:** Connect your Transactional Outbox to Kafka/RabbitMQ to trigger asynchronous document processing events.

- **4.16.1** Pub/Sub vs. queues
- **4.16.2** consumer groups
- **4.16.3** partitions
- **4.16.4** offsets
- **4.16.5** dead-letter queues (DLQ)
- **4.16.6** at-least-once delivery
- **4.16.7** backpressure

## 4.17 Stage 17 · Enterprise System Architecture (Week 17)

> **Prerequisite:** Stages 14, 15, 16
> **Core technologies:** Kong / API Gateway, VPC, Cloudflare
> **Hands-on deliverable:** Design an enterprise network topology connecting a cloud backend to a client's private on-prem network.

- **4.17.1** API Gateways
- **4.17.2** reverse proxies
- **4.17.3** VPC isolation
- **4.17.4** private subnets
- **4.17.5** VPN/PrivateLink to client on-prem ERPs
- **4.17.6** multi-region failover

## 4.18 Stage 18 · Multi-Tenancy Design Structures (Week 18)

> **Prerequisite:** Stages 8, 17
> **Core technologies:** PostgreSQL RLS, Redis
> **Hands-on deliverable:** Implement PostgreSQL Row-Level Security (Pool model) with per-tenant rate quotas in your API.

- **4.18.1** Silo (DB-per-tenant)
- **4.18.2** Bridge (schema-per-tenant)
- **4.18.3** and Pool (shared tables + Row-Level Security) models; noisy-neighbor throttling

## 4.19 Stage 19 · Primary Cloud Architecture (Week 19)

> **Prerequisite:** Stages 14, 17, 18
> **Core technologies:** AWS (Well-Architected) or Azure
> **Hands-on deliverable:** Design a primary cloud reference architecture contrasting serverless workers vs. containers for cost/scale.

- **4.19.1** Multi-account landing zones
- **4.19.2** IAM trust boundaries
- **4.19.3** compute trade-offs (Serverless vs. Containers vs. VMs)
- **4.19.4** cloud storage tiers

## 4.20 Stage 20 · Multi-Cloud & Portability Architecture (Week 20)

> **Prerequisite:** Stages 5, 13, 19
> **Core technologies:** AWS, Azure, GCP, MinIO
> **Hands-on deliverable:** Build a cloud-agnostic Object Storage & Secrets Adapter that switches between AWS S3, Azure Blob, and GCS.

- **4.20.1** Cross-cloud service mapping (AWS vs. Azure vs. GCP vs. OpenShift)
- **4.20.2** PrivateLink parity
- **4.20.3** isolating cloud SDKs behind Adapters
- **4.20.4** MinIO
