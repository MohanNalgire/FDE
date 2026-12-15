# Microservices

> [← Design Patterns](../Phase1/Design%20Patterns.md) | [↑ FDE Index](../README.md) | [Microservices Patterns →](Microservices%20Patterns.md)

Microservices are an architectural style where an application is built as a collection of small, independent services that communicate over APIs.

## Building Microservices — FDE Study Index

Source: *Building Microservices* by Sam Newman (O'Reilly, 2015, **1st edition** — the PDF provided). The 2nd edition is recommended under [Recommended Books](#recommended-books). Priority reflects what an FDE needs most in customer deployments.

| Book ch. | Topic | Note | FDE priority |
|---|---|---|---|
| 1 | Definition, benefits, trade-offs | [Microservices](Microservices.md) | Must |
| 2 | Evolutionary architect, guardrails, governance | [Principles](MicroservicesPrinciples.md) | Useful |
| 3 | Modeling services, bounded contexts | [Service Modeling](MicroservicesServiceModeling.md) | Must |
| 4 | Integration, APIs, versioning, BFF, Strangler | [Integration](MicroservicesIntegration.md) | Must |
| 5 | Splitting the monolith, data boundaries | [Decomposition](MicroservicesDecomposition.md) | High |
| 6 | CI/CD, containers, immutable servers | [Deployment](MicroservicesDeployment.md) | High |
| 7 | Unit/service/E2E and consumer-driven tests | [Testing](MicroservicesTesting.md) | High |
| 8 | Logs, metrics, correlation IDs, semantic monitoring | [Monitoring](MicroservicesMonitoring.md) | Must |
| 9 | Authentication, service-to-service security | [Security](MicroservicesSecurity.md) | High |
| 10 | Conway's law and organization alignment | [Principles](MicroservicesPrinciples.md) | Useful |
| 11 | Timeouts, circuit breakers, idempotency, CQRS, caching | [Resilience & Scaling](MicroservicesResilience.md) | Must |
| 12 | When (not) to use microservices | [Principles](MicroservicesPrinciples.md) | Must |

## Characteristics
- Independently deployable services
- Owned by small teams
- Loosely coupled, highly cohesive
- Decentralized data management

## Trade-offs
- **Pros:** Scalability, flexibility, independent deployment
- **Cons:** Operational complexity, distributed-system challenges

## Recommended Books
Start with **Building Microservices** for the big-picture architecture, then use **Microservices Patterns** for hands-on design patterns.

- **Building Microservices, 2nd Edition — Sam Newman:** Covers the big-picture architecture of microservices. Multiple users on Reddit's r/microservices recommend it as a strong starting point for learning microservices.
- **Microservices Patterns — Chris Richardson:** Focuses on hands-on design patterns for building microservices.

## Related
- [Microservice Architectures](Microservice%20Architectures.md)
- [Microservices Patterns](Microservices%20Patterns.md)
- [API](../Phase3/API.md)

---

> [← Design Patterns](../Phase1/Design%20Patterns.md) | [↑ FDE Index](../README.md) | [Microservices Patterns →](Microservices%20Patterns.md)
