# Composite and BFF APIs

> [← Internal APIs](InternalAPIs.md) | [↑ API Architectures](API%20Architectures.md) | [Cloud →](../Phase7/Cloud.md)

Composite and BFF (Backend-for-Frontend) APIs aggregate multiple downstream microservice calls into a single tailored payload, reducing client chattiness.

## Mechanics
- One facade call fans out to several internal services.
- Aggregation, filtering, and shaping happen server-side.
- A BFF is tailored to a specific client type (mobile, web, partner portal).

## Trade-offs
- **Pros:** Fewer round trips, simpler clients, client-specific payloads without duplicating backend logic.
- **Cons:** Extra layer to operate; can become a monolith if too much business logic accumulates; failure handling across downstream calls is complex.

## When to Use
- Client UIs need data from many services.
- Different clients need different views of the same domain.

## FDE Application
- Use a BFF to adapt one platform API to several customer-specific frontends without forking the core.
- Keep the BFF thin: aggregation and shaping, not business rules.
- Define timeouts and partial-failure behavior for each downstream call.

## Related
- [API Architectures](API%20Architectures.md)
- [GraphQL](../Phase5/GraphQL.md)
- [REST](REST.md)
- [Microservices Integration](../Phase6/MicroservicesIntegration.md)

---

> [← Internal APIs](InternalAPIs.md) | [↑ API Architectures](API%20Architectures.md) | [Cloud →](../Phase7/Cloud.md)
