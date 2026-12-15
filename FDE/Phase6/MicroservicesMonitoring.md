# Microservices Monitoring

> [← Testing](MicroservicesTesting.md) | [↑ Microservices](Microservices.md) | [Security →](MicroservicesSecurity.md)

Based on *Building Microservices* by Sam Newman — chapter 8 (Monitoring).

## Monitoring Topologies
- Single service / single server, single service / multiple servers, multiple services / multiple servers.
- **Logs, logs, and yet more logs** — centralize and structure them.
- **Metric tracking across multiple services** and per-service metrics.

## Techniques
- **Synthetic monitoring** — probe critical journeys proactively.
- **Semantic monitoring** — monitor business outcomes, not only infrastructure.
- **Correlation IDs** to trace one request across many services.
- **The cascade** — understand how failures propagate.
- **Standardization** of logs/metrics; consider the **audience** (ops, developers, customer stakeholders).

## FDE Application
- Customer production support depends on correlation IDs to debug cross-service incidents quickly.
- Ship semantic monitoring with every deployment so the customer sees business-level health.
- Standardize dashboards across services so customer operations teams learn one pattern.

## Checklist
- [ ] Correlation IDs propagated across service calls.
- [ ] Logs centralized and searchable.
- [ ] Business-level metrics defined with the customer.
- [ ] Alerting reviewed with the customer's on-call team.

## Related
- [Microservices](Microservices.md)
- [Microservices Testing](MicroservicesTesting.md)
- [DevOps](../Phase14/DevOps.md)

---

> [← Testing](MicroservicesTesting.md) | [↑ Microservices](Microservices.md) | [Security →](MicroservicesSecurity.md)
