# Microservices Decomposition

> [← Integration](MicroservicesIntegration.md) | [↑ Microservices](Microservices.md) | [Deployment →](MicroservicesDeployment.md)

Based on *Building Microservices* by Sam Newman — chapter 5 (Splitting the Monolith).

## Finding Seams
- "It's all about **seams**" — split along existing boundaries of change.
- Reasons to split: **pace of change**, team structure, security, technology, tangled dependencies, the database.

## Data Boundaries
- Breaking foreign key relationships, shared static data, shared data, shared tables.
- **Refactor databases** before splitting code.
- **Transactional boundaries:** try again later, abort the operation, or accept distributed transactions.
- **Reporting:** reporting database, data retrieval via service calls, data pumps, event data pump, backup data pump, toward real time.

## Migration
- **Stage the break** — incremental extraction beats a big-bang rewrite.
- Understand the **cost of change** and root causes before splitting.
- Combine with the **Strangler pattern** from the integration chapter.

## FDE Application
- Customer monoliths usually fail at the **database** first — map shared tables before extracting services.
- Pick seams where the customer needs independent deployment or faster change.
- Keep reporting reads out of the transactional path with a reporting database or data pump.

## Checklist
- [ ] Data ownership assigned per service.
- [ ] Foreign keys across future service boundaries removed.
- [ ] Transaction boundary chosen explicitly.
- [ ] Reporting path separated from writes.

## Related
- [Microservices](Microservices.md)
- [Microservices Service Modeling](MicroservicesServiceModeling.md)
- [System Design](System%20Design.md)

---

> [← Integration](MicroservicesIntegration.md) | [↑ Microservices](Microservices.md) | [Deployment →](MicroservicesDeployment.md)
