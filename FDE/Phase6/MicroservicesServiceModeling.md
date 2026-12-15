# Microservices Service Modeling

> [← Microservices Principles](MicroservicesPrinciples.md) | [↑ Microservices](Microservices.md) | [Integration →](MicroservicesIntegration.md)

Based on *Building Microservices* by Sam Newman — chapter 3 (How to Model Services).

## What Makes a Good Service
- **Loose coupling:** changes to one service should not force changes in others.
- **High cohesion:** related behavior lives together; unrelated behavior lives elsewhere.
- **Bounded context** (from Domain-Driven Design): an explicit boundary within which a domain model applies.
- **Shared and hidden models:** expose only what consumers need; keep internal models private.
- **Business capabilities:** services map to what the business does, not to technical layers (UI / service / data).
- **Turtles all the way down:** apply the same decomposition thinking inside services.

## Boundaries
- **Premature decomposition** is costly — prefer modules first, extract when there is evidence.
- **Modules vs services:** modules give many of the same benefits without network complexity.
- Communicate in terms of **business concepts**, not implementation nouns.
- Watch the **technical boundary**: a clean technical boundary is not automatically a good domain boundary.

## FDE Application
- During customer discovery, identify **bounded contexts** from real workflows and language.
- Start with modules inside the monolith; extract services only where teams need independent change.
- Name services after business capabilities so customer stakeholders can validate the model.

## Checklist
- [ ] Service owns a single business capability.
- [ ] Internal model is hidden behind a stable interface.
- [ ] Consumers do not need to change when internals change.
- [ ] Boundary validated with customer domain experts.

## Related
- [Microservices](Microservices.md)
- [Microservices Decomposition](MicroservicesDecomposition.md)
- [Design Architecture](Design%20Architecture.md)

---

> [← Microservices Principles](MicroservicesPrinciples.md) | [↑ Microservices](Microservices.md) | [Integration →](MicroservicesIntegration.md)
