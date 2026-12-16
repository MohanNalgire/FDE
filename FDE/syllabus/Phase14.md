# Phase 14: Cloud-Native Deployment

> [← Phase 13](Phase13.md) | [↑ FDE Index](../../README.md) | [Phase 15 →](Phase15.md)

## 14.1 Stage 1 · Docker Containerization (Week 42)

> **Prerequisite:** Phase 1 · Stage 1; Phase 6 · Stage 3; Phase 12 · Stage 1
> **Core technologies:** Docker, Docker Compose
> **Hands-on deliverable:** Package microservices, Postgres (pgvector), Redis, Kafka, and UI into one docker-compose up stack.

- **14.1.1** Multi-stage Dockerfiles
- **14.1.2** container networking
- **14.1.3** volumes
- **14.1.4** healthchecks
- **14.1.5** multi-service orchestration

## 14.2 Stage 2 · Multi-Cloud Kubernetes (Week 43)

> **Prerequisite:** Phase 7 · Stage 4; Phase 14 · Stage 1
> **Core technologies:** Kubernetes, Helm
> **Hands-on deliverable:** Write portable Helm charts and deploy your multi-service stack onto Kubernetes with HPA autoscaling.

- **14.2.1** Pods
- **14.2.2** Deployments
- **14.2.3** Services
- **14.2.4** Ingress
- **14.2.5** ConfigMaps/Secrets
- **14.2.6** HPA autoscaling
- **14.2.7** Helm charts across EKS
- **14.2.8** AKS
- **14.2.9** GKE
- **14.2.10** OpenShift

## 14.3 Stage 3 · Multi-Cloud IaC and CI/CD (Week 44)

> **Prerequisite:** Phase 7 · Stage 4; Phase 11 · Stage 1; Phase 14 · Stage 2
> **Core technologies:** Terraform / OpenTofu, GitHub Actions
> **Hands-on deliverable:** Write modular Terraform scripts (for AWS/Azure/GCP) and a GitHub Actions workflow running Pytest/RAGAS.

- **14.3.1** Multi-provider Infrastructure-as-Code modules
- **14.3.2** workload identity federation (OIDC)
- **14.3.3** automated test/deploy pipelines
