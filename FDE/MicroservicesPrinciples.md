# Microservices Principles

> [← Microservices](Microservices.md) | [↑ Microservices](Microservices.md) | [Service Modeling →](MicroservicesServiceModeling.md)

Based on *Building Microservices* by Sam Newman — chapters 2 (The Evolutionary Architect), 10 (Conway's Law and System Design), and 12 (Bringing It All Together).

## Evolutionary Architecture
- Architects define **guardrails and principles**, not every implementation detail.
- **Zoning:** decide which parts of the system need stricter governance.
- **Principles vs practices:** principles are goals (e.g. "services are independently deployable"); practices are the concrete ways to achieve them.
- **Governance through code:** exemplars, tailored service templates, automated checks instead of documents nobody reads.
- Accept **technical debt** explicitly; track exception handling and replacement cost.

## Conway's Law
- Systems tend to mirror the **communication structure** of the organization that builds them.
- Loose or tightly coupled organizations produce correspondingly coupled systems.
- Align **service ownership** with stable teams; avoid services owned by multiple teams.

## Core Principles of Microservices
- Model around **business concepts** (bounded contexts), not technical layers.
- Adopt a **culture of automation** (CI/CD, infrastructure as code).
- **Hide internal implementation details** behind stable interfaces.
- **Decentralize** data, governance, and decision-making.
- Keep services **independently deployable**.
- **Isolate failure** so one service cannot cascade.
- Make services **highly observable** (logs, metrics, tracing).

## When Not to Use Microservices
- Small team / simple domain — a modular monolith is cheaper.
- No operational maturity for deployment, monitoring, and on-call.
- Domain boundaries are still unclear.
- Strong cross-service transactional consistency is required.
- The cost of distributed-system complexity exceeds the need for independent deployment.

## FDE Application
- Assess customer **team topology and maturity** before recommending a split.
- Use principles as guardrails for customer platform teams rather than prescribing tools.
- Advise "keep the monolith" when the domain or ops maturity is not ready.

## Related
- [Microservices](Microservices.md)
- [Microservice Architectures](Microservice%20Architectures.md)
- [System architecture](System%20architecture.md)

---

> [← Microservices](Microservices.md) | [↑ Microservices](Microservices.md) | [Service Modeling →](MicroservicesServiceModeling.md)
