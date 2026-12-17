# Phase 3: Backend Engineering (Weeks 9–11)

> [← Phase 2](Phase2.md) | [↑ FDE Index](../../README.md) | [Phase 4 →](Phase4.md)

## 3.1 Stage 1 · Software Design (LLD) (Week 9)

> **Prerequisite:** Phase 1 · Stages 4, 5; Phase 2 · Stage 3
> **Core technologies:** Python, UML / Mermaid
> **Hands-on deliverable:** Write a Low-Level Design document and implement the Domain + Repository layer for your database.

- **3.1.1** Domain-Driven Design (DDD) entities/aggregates
- **3.1.2** DTO modeling
- **3.1.3** clean module boundaries
- **3.1.4** custom exception hierarchies

## 3.2 Stage 2 · Backend Enterprise Patterns (Week 10)

> **Prerequisite:** Phase 1 · Stage 5; Phase 2 · Stage 3; Phase 3 · Stage 1
> **Core technologies:** Python, SQLAlchemy, PostgreSQL
> **Hands-on deliverable:** Implement atomic transactions using Unit of Work and an Outbox table to prevent dual-write failures.

- **3.2.1** Unit of Work
- **3.2.2** Specification pattern
- **3.2.3** Transactional Outbox
- **3.2.4** Idempotency keys
- **3.2.5** CQRS
- **3.2.6** Pagination (cursor vs. offset)

## 3.3 Stage 3 · RESTful Backend APIs (Week 11)

> **Prerequisite:** Phase 1 · Stage 2; Phase 3 · Stages 1, 2
> **Core technologies:** FastAPI, Flask, Uvicorn, Postman
> **Hands-on deliverable:** Build a CRUD REST API wired cleanly to your Unit of Work layer with auto-generated Swagger docs, and expose one lightweight webhook/health endpoint in Flask to understand legacy client codebases.

- **3.3.1** HTTP methods
- **3.3.2** status codes
- **3.3.3** path/query params
- **3.3.4** dependency injection
- **3.3.5** middleware
- **3.3.6** rate-limit headers
- **3.3.7** OpenAPI docs
- **3.3.8** FastAPI vs. Flask vs. Django
	- FastAPI for typed, async, schema-first APIs (primary)
	- Flask for lightweight services and legacy enterprise codebases (blueprints, request context, WSGI)
	- Django for batteries-included enterprise apps (ORM, admin, auth, migrations) when a customer estate already standardises on it
	- when to pick each in customer deployments
- **3.3.9** Alternate enterprise stacks
	- Java / Spring Boot and Node / TypeScript are common in enterprise and banking client estates
	- the REST contract, DTOs, transactions, and patterns learned here transfer directly to those stacks
