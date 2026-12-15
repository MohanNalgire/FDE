# REST

> [← API Types](API%20Types.md) | [↑ FDE Index](../README.md) | [GraphQL →](../Phase5/GraphQL.md)

REST (Representational State Transfer) is an API architectural style that uses standard HTTP methods and resource-based URLs. It is a synchronous request-response style using JSON or XML over HTTP/1.1 or HTTP/2, and is the default choice for public web APIs and standard CRUD services.

## Mechanics
- Exposes data as **stateless resources** identified by URIs.
- Manipulates resources with standard HTTP verbs: **GET, POST, PUT, PATCH, DELETE**.
- Responses are cacheable using native HTTP caching semantics.

## Trade-offs
- **Pros:** Native HTTP caching, broad ecosystem compatibility, simple tooling and discoverability.
- **Cons:** Over-fetching or under-fetching across deeply relational data; multiple round trips for complex UIs.

## When to Use
- Public CRUD web APIs where broad client compatibility matters.
- Resources map naturally to nouns and standard verbs.
- HTTP caching and CDN support are valuable.

## FDE Application
- Default choice for customer-facing platform APIs: predictable URLs and verbs are easy to document and integrate.
- Use consistent resource naming and status codes so customer teams can onboard without bespoke explanations.
- Watch for chatty clients — consider a BFF when a customer UI makes too many REST calls.

## Related
- [API](API.md)
- [API Architectures](API%20Architectures.md)
- [API Types](API%20Types.md)
- [GraphQL](../Phase5/GraphQL.md)

---

> [← API Types](API%20Types.md) | [↑ FDE Index](../README.md) | [GraphQL →](../Phase5/GraphQL.md)
