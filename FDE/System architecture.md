# System architecture

> Parent: [Foundation & learn languages](Foundation%20%26%20learn%20languages.md) | Index: [FDE Index](README%201.md) | Related: [System Design](System%20Design.md), [Software Architecture](Software%20Architecture.md), [Design Architecture](Design%20Architecture.md), [Enterprise Software Architecture](Enterprise%20Software%20Architecture.md), [Microservices](Microservices.md)

System architecture defines the high-level structure of a software system: its components, their responsibilities, interactions, data flow, and the principles that guide decisions. It answers how a system is organized to meet functional and non-functional requirements.

## Learning outcomes

- Understand common architectural styles and when to use them.
- Decompose systems into components with clear boundaries.
- Design for scalability, reliability, security, and maintainability.
- Evaluate architectural trade-offs.
- Communicate architecture with diagrams and clear contracts.

## Syllabus

### 1. Architecture fundamentals

#### 1.1 What is system architecture?
- Structure of components and relationships.
- Principles and constraints guiding design.
- Runtime behavior (communication, data flow).
- Deployment view (where components run).

#### 1.2 Architecture vs related concepts
- **System architecture**: overall system structure and infrastructure.
- **Software architecture**: software structure and code-level organization (see [Software Architecture](Software%20Architecture.md)).
- **System design**: solving a specific product/problem with concrete components (see [System Design](System%20Design.md)).
- **Design patterns**: reusable solutions to local design problems (see [Design Patterns](Design%20Patterns.md)).

#### 1.3 Architectural drivers
- Functional requirements.
- Quality attributes (NFRs): performance, scalability, availability, security, maintainability.
- Constraints: cost, team, timeline, tech stack, compliance.
- Assumptions and risks.

### 2. Architectural principles

- **Separation of concerns**: each component has a clear responsibility.
- **Single responsibility**: one reason to change.
- **Loose coupling**: minimize dependencies between components.
- **High cohesion**: related behavior belongs together.
- **Encapsulation**: hide internal details behind interfaces.
- **Modularity**: independently developable/deployable units.
- **Simplicity (KISS)**: prefer the simplest design that works.
- **YAGNI**: avoid building for hypothetical needs.
- **DRY**: avoid duplicated knowledge (with judgment).
- **Design for failure**: assume components will fail.
- **Observability by design**: logs, metrics, traces.

### 3. Architecture views (4+1 perspective)

- **Logical view**: components, classes, responsibilities.
- **Process view**: runtime processes, concurrency, communication.
- **Development view**: modules, packages, team ownership.
- **Physical/deployment view**: servers, containers, networks.
- **Scenarios/use cases**: validate the architecture.

### 4. Architectural styles and patterns

#### 4.1 Monolithic architecture
- Single deployable application.
- **Pros**: simple development, deployment, testing, debugging.
- **Cons**: scaling limits, tight coupling over time, large blast radius.
- **Use when**: small team, early product, unclear domain boundaries.

#### 4.2 Layered (N-tier) architecture
- Layers: presentation, application/service, domain/business, data.
- Dependencies flow downward.
- **Pros**: clear separation, familiar.
- **Cons**: can become rigid; "pass-through" layers.

#### 4.3 Client-server
- Client requests, server responds.
- Basis for web/mobile systems.
- Stateless server preferred for scaling.

#### 4.4 Service-oriented / Microservices
- System split into independent services.
- See [Microservices](Microservices.md), [Microservice Architectures](Microservice%20Architectures.md), [Microservices Patterns](Microservices%20Patterns.md).
- **Pros**: independent deployment/scaling, team autonomy.
- **Cons**: distributed complexity, network failures, data consistency.

#### 4.5 Event-driven architecture (EDA)
- Components communicate via events.
- Producers emit events; consumers react.
- Patterns: pub/sub, event streaming, event sourcing (awareness).
- **Pros**: loose coupling, scalability, async workflows.
- **Cons**: debugging complexity, eventual consistency, ordering.

#### 4.6 Hexagonal / Ports and Adapters
- Domain core isolated from external systems.
- Ports define interfaces; adapters implement them (DB, API, UI).
- **Pros**: testability, replaceable infrastructure.

#### 4.7 Clean architecture / Onion (awareness)
- Dependency rule: outer layers depend on inner layers.
- Domain/business rules at center.

#### 4.8 Serverless architecture
- Functions managed by cloud provider.
- Event-triggered execution.
- **Pros**: low ops, auto-scaling, pay-per-use.
- **Cons**: cold starts, vendor lock-in, limits, observability challenges.

#### 4.9 Modular monolith
- Monolith with strong internal module boundaries.
- Good stepping stone before microservices.

### 5. Component design

#### 5.1 Defining components
- Responsibility and boundary.
- Inputs/outputs and interfaces.
- Data owned by component.
- Dependencies.

#### 5.2 API and contract design
- Clear contracts between components.
- Versioning and backward compatibility.
- Idempotency.
- Error contracts.

#### 5.3 Domain boundaries
- Bounded contexts (DDD awareness).
- Ownership of data.
- Avoid shared mutable databases across services.

### 6. Data architecture

- Source of truth.
- Database per service (microservices) vs shared DB.
- Data consistency strategies.
- CQRS (Command Query Responsibility Segregation) awareness.
- Event sourcing awareness.
- Data replication and caching.
- Schema evolution and migrations.

### 7. Integration architecture

#### 7.1 Integration styles
- Synchronous API calls.
- Asynchronous messaging.
- File transfer/batch.
- Webhooks.
- Streaming.

#### 7.2 Integration concerns
- Contract compatibility.
- Retry/idempotency.
- Schema validation.
- Rate limits.
- Authentication.
- Observability across boundaries.

### 8. Deployment and infrastructure architecture

- On-prem, cloud, hybrid, multi-cloud (see [Cloud](Cloud.md), [Multi-Cloud](Multi-Cloud.md)).
- VMs, containers, orchestration (Kubernetes awareness).
- CI/CD pipelines (see [Pipeline](Pipeline.md), [DevOps](DevOps.md)).
- Environments: dev, staging, prod.
- Infrastructure as Code (IaC) awareness.
- Blue/green, canary, rolling deployments.

### 9. Scalability architecture

- Stateless services.
- Horizontal scaling.
- Load balancing.
- Caching layers.
- Database replication/sharding.
- Async processing.
- CDN for static content.
- Partitioning by tenant/customer/region.

### 10. Reliability and resilience architecture

- Redundancy (N+1, active-passive, active-active).
- Health checks and self-healing.
- Circuit breakers, retries, timeouts.
- Bulkheads and isolation.
- Graceful degradation.
- Disaster recovery: backup, restore, failover.
- RPO/RTO.

### 11. Security architecture

- Defense in depth.
- Least privilege.
- Identity and access management.
- Network segmentation.
- Secrets management.
- Encryption in transit and at rest.
- Secure SDLC awareness.
- Threat modeling (STRIDE awareness).

### 12. Observability architecture

- Structured logging.
- Metrics and dashboards.
- Distributed tracing.
- Correlation IDs.
- Alerting on SLOs/SLIs.
- Audit trails.

### 13. Architecture documentation

#### 13.1 What to document
- Context and goals.
- Constraints and assumptions.
- High-level diagram.
- Component responsibilities.
- Key flows (sequence diagrams).
- Data model.
- Trade-offs and decisions.

#### 13.2 Decision records
- ADR (Architecture Decision Record).
- Capture context, decision, alternatives, consequences.

#### 13.3 Diagrams
- C4 model awareness: Context, Container, Component, Code.
- Sequence diagrams for flows.
- Deployment diagrams.

### 14. Evaluating an architecture

- Does it meet functional requirements?
- Does it meet NFRs?
- What are the failure modes?
- Where are the bottlenecks?
- What is the operational cost?
- How hard is it to change?
- What are the security risks?
- Is it simple enough?

## Common anti-patterns

- Big ball of mud.
- Distributed monolith.
- Premature microservices.
- Shared database coupling.
- No observability.
- Tight coupling to vendor/framework.
- Over-engineering.

## Practice exercises

- Design architecture for a multi-tenant SaaS API.
- Design an event-driven order processing system.
- Break a monolith into modules/services (conceptually).
- Write an ADR for choosing SQL vs NoSQL.
- Draw a C4 container diagram for a web app.

## Checklist

- [ ] Can explain monolith, layered, microservices, and event-driven styles.
- [ ] Can identify components and boundaries.
- [ ] Can describe data ownership and integration patterns.
- [ ] Can design for failure and observability.
- [ ] Can explain trade-offs between architectural styles.
- [ ] Can document architecture with diagrams and ADRs.
