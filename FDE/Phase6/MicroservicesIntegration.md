# Microservices Integration

> [← Service Modeling](MicroservicesServiceModeling.md) | [↑ Microservices](Microservices.md) | [Decomposition →](MicroservicesDecomposition.md)

Based on *Building Microservices* by Sam Newman — chapter 4 (Integration).

## Goals of Good Integration
- **Avoid breaking changes** for consumers.
- Keep APIs **technology-agnostic**.
- Make services **simple for consumers** to use correctly.
- **Hide internal implementation detail**.
- The **shared database** is an anti-pattern — it couples services tightly.

## Communication Styles
- **Synchronous vs asynchronous:** synchronous is simple but couples availability; asynchronous improves resilience but adds complexity.
- **Orchestration vs choreography:** central coordinator vs event-driven collaboration.
- **RPC:** beware technology coupling, brittleness, and treating remote calls like local calls.
- **REST over HTTP:** HATEOAS, JSON vs XML, downsides and over-convenience.
- **Event-based collaboration:** technology choices, state machines, reactive extensions, complexity of async architectures.
- **DRY and code reuse:** client libraries can create coupling; prefer access by reference.

## Versioning
- Defer versioning as long as possible.
- Catch breaking changes early.
- Use **semantic versioning**.
- Coexist different endpoints; run multiple concurrent service versions when needed.

## UI and Third-Party Integration
- **API composition**, UI fragment composition, **Backends for Frontends (BFF)**.
- Integrating with third-party software: lack of control, customization, integration spaghetti.
- **Strangler pattern** to migrate incrementally.

## FDE Application
- Most customer work is integration: define the API contract first, then choose sync/async.
- Prefer versioned, technology-agnostic APIs over database sharing.
- Use BFF to adapt a common platform to customer-specific UIs.

## Related
- [Microservices](Microservices.md)
- [API](../Phase3/API.md)
- [API Types](../Phase3/API%20Types.md)
- [REST](../Phase3/REST.md)

---

> [← Service Modeling](MicroservicesServiceModeling.md) | [↑ Microservices](Microservices.md) | [Decomposition →](MicroservicesDecomposition.md)
