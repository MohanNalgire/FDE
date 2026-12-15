# API Architectures

> [← API](API.md) | [↑ FDE Index](../README.md) | [API Types →](API%20Types.md)

API architectures define the style and structure used to design and expose APIs. The six primary styles are **REST, GraphQL, gRPC, WebSocket, Webhook, and SOAP**, each optimized for different communication patterns, payload constraints, and latency requirements.

## Core API Architectural Styles

| Architecture | Communication Model | Data Format | Transport | Primary Use Case |
|---|---|---|---|---|
| [REST](REST.md) | Synchronous request-response | JSON, XML | HTTP/1.1, HTTP/2 | Public web APIs and standard CRUD services |
| [GraphQL](../Phase5/GraphQL.md) | Client-driven query & subscription | JSON | HTTP, WebSocket | Mobile apps and complex, nested UI data |
| [gRPC](../Phase5/gRPC.md) | Synchronous RPC & streaming | Protocol Buffers (binary) | HTTP/2 | Low-latency internal microservices |
| [WebSocket](../Phase4/WebSocket.md) | Persistent bidirectional full-duplex | JSON, binary | TCP (ws/wss) | Live chat, gaming, collaborative apps |
| [Webhook](../Phase5/Webhook.md) | Asynchronous event-driven callback | JSON, XML | HTTP POST | Third-party event notifications and CI/CD triggers |
| [SOAP](../Phase5/SOAP.md) | Synchronous or asynchronous messaging | XML (strict WSDL) | HTTP, SMTP, TCP | Legacy enterprise, banking, and regulated systems |

**Server-Sent Events (SSE)** is a related style: continuous, unidirectional text events streamed from server to client over a long-lived HTTP connection. See [Server-Sent Events](../Phase4/SSE.md).

## Architectural Mechanics and Trade-offs

### REST (Representational State Transfer)
- **Mechanics:** Exposes data as stateless resources identified by URIs, manipulated via standard HTTP verbs (GET, POST, PUT, PATCH, DELETE).
- **Trade-offs:** Native HTTP caching and broad ecosystem compatibility, but can over-fetch or under-fetch deeply relational data.

### GraphQL
- **Mechanics:** A strongly typed schema over a single endpoint; clients specify exact fields via query, mutation, and subscription operations.
- **Trade-offs:** Eliminates multiple round trips for complex UIs, but complicates server-side rate limiting, query depth protection, and standard HTTP caching.

### gRPC (Google Remote Procedure Call)
- **Mechanics:** Service contracts defined in `.proto` files; compact binary Protocol Buffers over multiplexed HTTP/2 streams.
- **Trade-offs:** High throughput and native bidirectional streaming for polyglot microservices, though browsers require a proxy such as gRPC-Web.

### WebSocket
- **Mechanics:** Upgrades an initial HTTP handshake into a long-lived, stateful TCP connection; client and server can push frames independently.
- **Trade-offs:** Sub-millisecond bidirectional messaging, but requires stateful connection routing and sticky sessions when scaling horizontally.

### Webhook
- **Mechanics:** A reverse API — the provider sends an asynchronous HTTP POST payload to a consumer-registered callback URL when an event occurs.
- **Trade-offs:** Removes wasteful client polling, but consumers must implement signature verification, idempotency keys, and retry queues.

### SOAP (Simple Object Access Protocol)
- **Mechanics:** Enforces rigid XML envelopes, WSDL contracts, and built-in WS-Security and ACID transaction standards.
- **Trade-offs:** Strict compliance and enterprise-grade reliability at the cost of heavy XML parsing overhead and high verbosity.

### Server-Sent Events (SSE)
- **Mechanics:** Streams continuous, unidirectional text events from server to client over a standard long-lived HTTP connection.
- **Trade-offs:** Simplifies live feeds and LLM token streaming with automatic browser reconnection, but supports server-to-client traffic only.

## Scope and Composition Patterns
- **[Public (Open) APIs](PublicAPIs.md):** Exposed to external developers with strict versioning, rate limiting, and OAuth/API key governance.
- **[Partner APIs](PartnerAPIs.md):** Shared selectively with authorized B2B integrators under tighter SLA and security boundaries.
- **[Internal (Private) APIs](InternalAPIs.md):** Restricted to internal service-to-service communication within a private network or service mesh.
- **[Composite and BFF APIs](CompositeAPIs.md):** Aggregate multiple downstream microservice calls into a single tailored payload (Backend-for-Frontend) to reduce client chattiness.

## Design Considerations
- Consistency and versioning
- Security and authentication
- Performance and caching
- Documentation and developer experience

## Choosing a Style — FDE Decision Guide

| Situation | Preferred style |
|---|---|
| Public CRUD web API | REST |
| Mobile app or complex, nested UI data | GraphQL |
| Low-latency internal service-to-service calls | gRPC |
| Live chat, gaming, collaborative apps | WebSocket |
| Third-party event notifications, CI/CD triggers | Webhook |
| Legacy enterprise, banking, regulated systems | SOAP |
| Live feeds and LLM token streaming | SSE |

## FDE Application
- FDEs integrate customer systems that mix all of these styles: a modern REST/GraphQL frontend, gRPC internally, and SOAP at the legacy core.
- Prefer REST for public contracts; use gRPC only inside the platform where both ends are controlled.
- For webhooks, always implement **signature verification, idempotency keys, and retry queues** on the consumer side.
- Use a **BFF** to tailor one platform API to several customer-specific frontends without duplicating backend logic.
- Confirm versioning, rate limits, and auth governance with the customer before exposing a public or partner API.

## Sources
1. [Postman — Different Types of APIs](https://blog.postman.com/different-types-of-apis/)
2. [Top 6 API Architecture Styles — DEV Community](https://dev.to/kanani_nirav/top-6-most-popular-api-architecture-styles-you-need-to-know-with-pros-cons-and-use-cases-564j)
3. [API Architectures — YouTube](https://www.youtube.com/watch?v=4vLxWqE94l4)
4. [API Styles explained — YouTube](https://www.youtube.com/watch?v=5Gaz2Q-CKqE&t=102)
5. [Boomi — Types of APIs](https://boomi.com/blog/types-of-apis/)
6. [Axway — Different Types of APIs](https://blog.axway.com/learning-center/apis/basics/different-types-apis)
7. [API Styles — YouTube](https://www.youtube.com/watch?v=7iHl71nt49o)
8. [LogicMonitor — API Architecture](https://www.logicmonitor.com/deep-dive/api-monitoring-tools/api-architecture)
9. [GeeksforGeeks — What is an API?](https://www.geeksforgeeks.org/software-testing/what-is-an-api/)
10. [AlgoMaster — Top 6 API Architecture Styles](https://blog.algomaster.io/p/top-6-api-architecture-styles)
11. [Lobster Software — API Architecture Explained](https://www.lobstersoftware.com/en/blog/api-architecture-explained-for-non-developers/)

## Related
- [API](API.md) · [API Types](API%20Types.md)
- Styles: [REST](REST.md) · [GraphQL](../Phase5/GraphQL.md) · [gRPC](../Phase5/gRPC.md) · [WebSocket](../Phase4/WebSocket.md) · [Webhook](../Phase5/Webhook.md) · [SOAP](../Phase5/SOAP.md) · [SSE](../Phase4/SSE.md)
- Scope: [Public APIs](PublicAPIs.md) · [Partner APIs](PartnerAPIs.md) · [Internal APIs](InternalAPIs.md) · [Composite APIs](CompositeAPIs.md)
- [Microservices Integration](../Phase6/MicroservicesIntegration.md)

---

> [← API](API.md) | [↑ FDE Index](../README.md) | [API Types →](API%20Types.md)
