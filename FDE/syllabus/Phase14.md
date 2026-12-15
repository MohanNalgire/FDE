# Phase 14: Cloud-Native Deployment

> [← Phase 13](Phase13.md) | [↑ FDE Index](../../README.md) | [Phase 15 →](Phase15.md)

## 14.37 Stage 37 · Docker Containerization (Week 38)

> **Prerequisite:** Stages 1, 15, 33
> **Core technologies:** Docker, Docker Compose
> **Hands-on deliverable:** Package microservices, Postgres (pgvector), Redis, Kafka, and UI into one docker-compose up stack.

- **14.37.1** Multi-stage Dockerfiles
- **14.37.2** container networking
- **14.37.3** volumes
- **14.37.4** healthchecks
- **14.37.5** multi-service orchestration

## 14.38 Stage 38 · Multi-Cloud Kubernetes (Week 39)

> **Prerequisite:** Stages 20, 37
> **Core technologies:** Kubernetes, Helm
> **Hands-on deliverable:** Write portable Helm charts and deploy your multi-service stack onto Kubernetes with HPA autoscaling.

- **14.38.1** Pods
- **14.38.2** Deployments
- **14.38.3** Services
- **14.38.4** Ingress
- **14.38.5** ConfigMaps/Secrets
- **14.38.6** HPA autoscaling
- **14.38.7** Helm charts across EKS
- **14.38.8** AKS
- **14.38.9** GKE
- **14.38.10** OpenShift

## 14.39 Stage 39 · Multi-Cloud IaC and CI/CD (Week 40)

> **Prerequisite:** Stages 20, 32, 38
> **Core technologies:** Terraform / OpenTofu, GitHub Actions
> **Hands-on deliverable:** Write modular Terraform scripts (for AWS/Azure/GCP) and a GitHub Actions workflow running Pytest/RAGAS.

- **14.39.1** Multi-provider Infrastructure-as-Code modules
- **14.39.2** workload identity federation (OIDC)
- **14.39.3** automated test/deploy pipelines
