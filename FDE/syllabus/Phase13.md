# Phase 13: Cloud-Native Deployment

> [← Phase 12](Phase12.md) | [↑ FDE Index](../../README.md) | [Phase 14 →](Phase14.md)

## 13.37 Stage 37 · Docker Containerization (Week 38)

> **Prerequisite:** Stages 1, 15, 33
> **Core technologies:** Docker, Docker Compose
> **Hands-on deliverable:** Package microservices, Postgres (pgvector), Redis, Kafka, and UI into one docker-compose up stack.

- **13.37.1** Multi-stage Dockerfiles
- **13.37.2** container networking
- **13.37.3** volumes
- **13.37.4** healthchecks
- **13.37.5** multi-service orchestration

## 13.38 Stage 38 · Multi-Cloud Kubernetes (Week 39)

> **Prerequisite:** Stages 20, 37
> **Core technologies:** Kubernetes, Helm
> **Hands-on deliverable:** Write portable Helm charts and deploy your multi-service stack onto Kubernetes with HPA autoscaling.

- **13.38.1** Pods
- **13.38.2** Deployments
- **13.38.3** Services
- **13.38.4** Ingress
- **13.38.5** ConfigMaps/Secrets
- **13.38.6** HPA autoscaling
- **13.38.7** Helm charts across EKS
- **13.38.8** AKS
- **13.38.9** GKE
- **13.38.10** OpenShift

## 13.39 Stage 39 · Multi-Cloud IaC and CI/CD (Week 40)

> **Prerequisite:** Stages 20, 32, 38
> **Core technologies:** Terraform / OpenTofu, GitHub Actions
> **Hands-on deliverable:** Write modular Terraform scripts (for AWS/Azure/GCP) and a GitHub Actions workflow running Pytest/RAGAS.

- **13.39.1** Multi-provider Infrastructure-as-Code modules
- **13.39.2** workload identity federation (OIDC)
- **13.39.3** automated test/deploy pipelines
