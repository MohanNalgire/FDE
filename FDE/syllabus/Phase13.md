# Phase 13: Cloud-Native Deployment

> [← Phase 12](Phase12.md) | [↑ FDE Index](../../README.md) | [Phase 14 →](Phase14.md)

## 13.1 Stage 1 · Docker Containerization (Week 43)

> **Prerequisite:** Phase 1 · Stage 1; Phase 6 · Stage 3; Phase 11 · Stage 1
> **Core technologies:** Docker, Docker Compose
> **Hands-on deliverable:** Package microservices, Postgres (pgvector), Redis, Kafka, and UI into one docker-compose up stack.

- **13.1.1** Multi-stage Dockerfiles
- **13.1.2** container networking
- **13.1.3** volumes
- **13.1.4** healthchecks
- **13.1.5** multi-service orchestration

## 13.2 Stage 2 · Multi-Cloud Kubernetes (Week 44)

> **Prerequisite:** Phase 7 · Stage 4; Phase 13 · Stage 1
> **Core technologies:** Kubernetes, Helm
> **Hands-on deliverable:** Write portable Helm charts and deploy your multi-service stack onto Kubernetes with HPA autoscaling.

- **13.2.1** Pods
- **13.2.2** Deployments
- **13.2.3** Services
- **13.2.4** Ingress
- **13.2.5** ConfigMaps/Secrets
- **13.2.6** HPA autoscaling
- **13.2.7** Helm charts across EKS
- **13.2.8** AKS
- **13.2.9** GKE
- **13.2.10** OpenShift

## 13.3 Stage 3 · Multi-Cloud IaC and CI/CD (Week 45)

> **Prerequisite:** Phase 7 · Stage 4; Phase 10 · Stage 1; Phase 13 · Stage 2
> **Core technologies:** Terraform / OpenTofu, GitHub Actions (also Jenkins, Azure DevOps Pipelines), Bash/Python scripting
> **Hands-on deliverable:** Write modular Terraform scripts (for AWS/Azure/GCP), a GitHub Actions workflow running Pytest/RAGAS, and a release-gated deployment with manual approval and rollback.

- **13.3.1** Multi-provider Infrastructure-as-Code modules (Terraform/OpenTofu primary; AWS CloudFormation when the client estate already uses it)
- **13.3.2** workload identity federation (OIDC)
- **13.3.3** automated test/deploy pipelines
- **13.3.4** CI/CD tool choices per client estate: GitHub Actions, Jenkins, Azure DevOps Pipelines
- **13.3.5** release management: environments, approval gates, versioning, rollback and deployment windows
- **13.3.6** operational scripting (Bash/Python) for provisioning, cleanup and routine automation alongside IaC
- **13.3.7** DevSecOps in the pipeline: SAST/DAST, dependency/SBOM and secret scanning, policy-as-code and compliance checks as CI gates; security/compliance/governance as release approval criteria
