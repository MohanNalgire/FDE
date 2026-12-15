# Microservices Testing

> [← Deployment](MicroservicesDeployment.md) | [↑ Microservices](Microservices.md) | [Monitoring →](MicroservicesMonitoring.md)

Based on *Building Microservices* by Sam Newman — chapter 7 (Testing).

## Test Types and Scope
- **Unit tests**, **service tests**, **end-to-end tests** — each with different scope and cost.
- Trade-offs: confidence vs speed vs flakiness.
- **How many?** Prefer many fast service tests and fewer end-to-end tests.
- Implementing service tests: **mocking or stubbing**, smarter stub services.
- End-to-end tests: downsides, flaky and brittle tests, who writes them, how long, the great pile-up, the metaversion.
- **Test journeys, not stories.**

## Consumer-Driven Contracts
- **Consumer-driven tests to the rescue** — providers verify the expectations of their consumers.
- **Pact** as an implementation.
- Testing is about **conversations** between teams, not just tooling.

## Testing After Production
- Separate **deployment from release**.
- **Canary releasing**.
- **Mean time to repair** over mean time between failures.
- Cross-functional and performance tests.

## FDE Application
- Use consumer-driven contracts when several customer teams consume the same platform API.
- Canary releases in customer environments to reduce blast radius.
- Track MTTR as the key production-readiness metric.

## Related
- [Microservices](Microservices.md)
- [Microservices Monitoring](MicroservicesMonitoring.md)
- [SDLC](../Phase1/SDLC.md)

---

> [← Deployment](MicroservicesDeployment.md) | [↑ Microservices](Microservices.md) | [Monitoring →](MicroservicesMonitoring.md)
