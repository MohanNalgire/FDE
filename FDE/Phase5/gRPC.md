# gRPC

> [← GraphQL](GraphQL.md) | [↑ FDE Index](../README.md) | [WebSocket →](../Phase4/WebSocket.md)

gRPC is a high-performance RPC (Remote Procedure Call) framework that uses Protocol Buffers and HTTP/2. It provides synchronous RPC and streaming with binary payloads over HTTP/2, and is designed for low-latency internal microservices.

## Mechanics
- Contract-first: service definitions live in `.proto` files.
- Compact binary serialization with **Protocol Buffers**.
- Multiplexed HTTP/2 streams with native bidirectional streaming.
- Strongly typed service definitions across languages.

## Trade-offs
- **Pros:** High throughput, low latency, polyglot support, native streaming.
- **Cons:** Binary payloads are not human-readable; browsers require a proxy such as **gRPC-Web**; less natural for public APIs.

## When to Use
- Internal service-to-service communication where both ends are controlled.
- Low-latency, high-throughput, or streaming workloads.

## FDE Application
- Prefer gRPC inside the platform; expose REST or GraphQL at the customer boundary.
- Treat `.proto` files as versioned contracts — breaking changes affect every internal consumer.
- Confirm the customer's stack supports gRPC before proposing it for integration.

## Related
- [API](../Phase3/API.md)
- [API Architectures](../Phase3/API%20Architectures.md)
- [Microservices](../Phase6/Microservices.md)
- [WebSocket](../Phase4/WebSocket.md)

---

> [← GraphQL](GraphQL.md) | [↑ FDE Index](../README.md) | [WebSocket →](../Phase4/WebSocket.md)
