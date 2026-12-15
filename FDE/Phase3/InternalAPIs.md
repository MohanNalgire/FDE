# Internal APIs

> [← Partner APIs](PartnerAPIs.md) | [↑ API Architectures](API%20Architectures.md) | [Composite APIs →](CompositeAPIs.md)

Internal (private) APIs are restricted to service-to-service communication inside a private network or service mesh. They are commonly built with gRPC or REST.

## Characteristics
- Not exposed outside the platform boundary.
- Service discovery, mesh policies, and mTLS for trust.
- Fast evolution — consumers are controlled teams.
- Often binary protocols (gRPC) for latency and throughput.

## Trade-offs
- **Pros:** Low latency, rapid iteration, strong internal contracts.
- **Cons:** Can become an accidental public surface if boundary controls are weak; versioning still matters across teams.

## FDE Application
- Keep internal APIs behind the platform edge; expose a curated REST/GraphQL API to customers.
- When deploying into a customer environment, confirm network policies and mesh configuration.
- Use semantic versioning even internally so customer-facing deployments stay predictable.

## Related
- [API Architectures](API%20Architectures.md)
- [gRPC](../Phase5/gRPC.md)
- [Microservices Integration](../Phase6/MicroservicesIntegration.md)

---

> [← Partner APIs](PartnerAPIs.md) | [↑ API Architectures](API%20Architectures.md) | [Composite APIs →](CompositeAPIs.md)
