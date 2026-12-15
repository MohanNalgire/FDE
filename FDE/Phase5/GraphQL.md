# GraphQL

> [← REST](../Phase3/REST.md) | [↑ FDE Index](../README.md) | [gRPC →](gRPC.md)

GraphQL is a query language and API runtime that lets clients request exactly the data they need. It uses a client-driven query and subscription model with JSON over HTTP or WebSocket, and is suited to mobile apps and complex, nested UI data.

## Mechanics
- Single endpoint with a **strongly typed schema**.
- Clients specify exact fields using **query**, **mutation**, and **subscription** operations.
- Resolvers fetch data per field from underlying services or databases.

## Trade-offs
- **Pros:** Eliminates multiple round trips for complex UIs; avoids over-fetching and under-fetching.
- **Cons:** Complicates server-side rate limiting, query depth protection, and standard HTTP caching; N+1 resolver problems need care.

## When to Use
- Mobile apps and UIs with deeply nested or rapidly changing data needs.
- Many different client types consuming the same domain model.

## FDE Application
- Useful when a customer UI needs data from several services but should make one request.
- Add query depth limits and complexity budgets before exposing a public GraphQL endpoint.
- Do not assume standard HTTP caching will work — plan caching at the field or resolver level.

## Related
- [API](../Phase3/API.md)
- [API Architectures](../Phase3/API%20Architectures.md)
- [REST](../Phase3/REST.md)
- [Composite APIs](../Phase3/CompositeAPIs.md)

---

> [← REST](../Phase3/REST.md) | [↑ FDE Index](../README.md) | [gRPC →](gRPC.md)
