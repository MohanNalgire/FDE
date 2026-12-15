# Microservices Resilience and Scaling

> [← Security](MicroservicesSecurity.md) | [↑ Microservices](Microservices.md) | [Microservices →](Microservices.md)

Based on *Building Microservices* by Sam Newman — chapter 11 (Scaling Microservices).

## Resilience Patterns
- **Antifragile organization** — systems that improve with stress.
- **Timeouts** to bound waiting.
- **Circuit breakers** to stop cascading failures.
- **Bulkheads** and **isolation** to contain damage.
- **Idempotency** so retries are safe.

## Scaling
- Go bigger (vertical) vs **split workloads** vs **spread risk**.
- **Load balancing** and worker-based systems.
- **Scaling databases:** availability of service vs durability of data; scaling for reads and writes; shared database infrastructure.
- **CQRS** to separate read and write models.
- **Caching** and its trade-offs.
- Starting again when the current design cannot scale.

## FDE Application
- Production incidents in customer systems are usually timeouts, retries, and cascades — design for them upfront.
- Make every customer-facing write endpoint idempotent.
- Use CQRS and caching only when read/write pressure justifies the complexity.

## Checklist
- [ ] Timeouts set on every inter-service call.
- [ ] Circuit breakers in place for fragile dependencies.
- [ ] Retry logic requires idempotent operations.
- [ ] Read scaling plan defined (replicas, CQRS, or cache).

## Related
- [Microservices](Microservices.md)
- [System Design](System%20Design.md)
- [System architecture](System%20architecture.md)

---

> [← Security](MicroservicesSecurity.md) | [↑ Microservices](Microservices.md) | [Microservices →](Microservices.md)
