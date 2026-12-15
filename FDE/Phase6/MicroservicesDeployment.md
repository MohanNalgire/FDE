# Microservices Deployment

> [← Decomposition](MicroservicesDecomposition.md) | [↑ Microservices](Microservices.md) | [Testing →](MicroservicesTesting.md)

Based on *Building Microservices* by Sam Newman — chapter 6 (Deployment).

## Continuous Integration and Delivery
- **CI:** everyone integrates frequently; detect breakage early.
- Map CI to microservices: one pipeline per service, independent builds.
- **Build pipelines and continuous delivery**; handle inevitable exceptions.
- Artifacts: platform-specific, OS artifacts, custom images, **images as artifacts**, **immutable servers**.

## Environments and Configuration
- Environments, service configuration, service-to-host mapping.
- **Multiple services per host** vs **single service per host**.
- **Application containers**, **Docker**, and **Platform as a Service**.
- **Automation** and a clear deployment interface; environment definition as code.

## FDE Application
- Customer deployments must be repeatable: one artifact promoted across environments.
- Prefer immutable servers/containers so a deployed service is never modified in place.
- Give customer teams a single deployment interface and versioned environment definitions.

## Checklist
- [ ] Each service builds and deploys independently.
- [ ] Artifact is immutable and promoted unchanged.
- [ ] Configuration is external to the artifact.
- [ ] Rollback path is documented and tested.

## Related
- [Microservices](Microservices.md)
- [DevOps](../Phase14/DevOps.md)
- [Pipeline](../Phase14/Pipeline.md)

---

> [← Decomposition](MicroservicesDecomposition.md) | [↑ Microservices](Microservices.md) | [Testing →](MicroservicesTesting.md)
