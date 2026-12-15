# Phase 3: Backend Engineering & Legacy Integration (Weeks 9–12)

## 3.9 Stage 9 · Software Design (LLD) (Week 9)

> **Prerequisite:** Stages 4, 5, 8
> **Core technologies:** Python, UML / Mermaid
> **Hands-on deliverable:** Write a Low-Level Design document and implement the Domain + Repository layer for your database.

- **3.9.1** Domain-Driven Design (DDD) entities/aggregates
- **3.9.2** DTO modeling
- **3.9.3** clean module boundaries
- **3.9.4** custom exception hierarchies

## 3.10 Stage 10 · Backend Enterprise Patterns (Week 10)

> **Prerequisite:** Stages 5, 8, 9
> **Core technologies:** Python, SQLAlchemy, PostgreSQL
> **Hands-on deliverable:** Implement atomic transactions using Unit of Work and an Outbox table to prevent dual-write failures.

- **3.10.1** Unit of Work
- **3.10.2** Specification pattern
- **3.10.3** Transactional Outbox
- **3.10.4** Idempotency keys
- **3.10.5** CQRS
- **3.10.6** Pagination (cursor vs. offset)

## 3.11 Stage 11 · RESTful Backend APIs (Week 11)

> **Prerequisite:** Stages 2, 9, 10
> **Core technologies:** FastAPI, Uvicorn, Postman
> **Hands-on deliverable:** Build a CRUD REST API wired cleanly to your Unit of Work layer with auto-generated Swagger docs.

- **3.11.1** HTTP methods
- **3.11.2** status codes
- **3.11.3** path/query params
- **3.11.4** dependency injection
- **3.11.5** middleware
- **3.11.6** rate-limit headers
- **3.11.7** OpenAPI docs

## 3.12 Stage 12 · Legacy & Enterprise Integration (Week 12)

> **Prerequisite:** Stages 5, 11
> **Core technologies:** Strawberry (GraphQL), gRPC, Paramiko, XML
> **Hands-on deliverable:** Build an Anti-Corruption Layer adapter that ingests legacy XML/SFTP data into clean internal domain models.

- **3.12.1** GraphQL
- **3.12.2** gRPC
- **3.12.3** Webhooks
- **3.12.4** SOAP/XML
- **3.12.5** SFTP drops
- **3.12.6** ODBC/JDBC
- **3.12.7** Anti-Corruption Layer (ACL) design pattern
