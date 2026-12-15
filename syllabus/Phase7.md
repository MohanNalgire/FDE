# Phase 7: Cloud-Native Deployment, Rollouts & FinOps (Weeks 37–43)

## 7.37 Stage 37 · Docker Containerization (Week 38)

> **Prerequisite:** Stages 1, 15, 33
> **Core technologies:** Docker, Docker Compose
> **Hands-on deliverable:** Package microservices, Postgres (pgvector), Redis, Kafka, and UI into one docker-compose up stack.

- **7.37.1** Multi-stage Dockerfiles
- **7.37.2** container networking
- **7.37.3** volumes
- **7.37.4** healthchecks
- **7.37.5** multi-service orchestration

## 7.38 Stage 38 · Multi-Cloud Kubernetes (Week 39)

> **Prerequisite:** Stages 20, 37
> **Core technologies:** Kubernetes, Helm
> **Hands-on deliverable:** Write portable Helm charts and deploy your multi-service stack onto Kubernetes with HPA autoscaling.

- **7.38.1** Pods
- **7.38.2** Deployments
- **7.38.3** Services
- **7.38.4** Ingress
- **7.38.5** ConfigMaps/Secrets
- **7.38.6** HPA autoscaling
- **7.38.7** Helm charts across EKS
- **7.38.8** AKS
- **7.38.9** GKE
- **7.38.10** OpenShift

## 7.39 Stage 39 · Multi-Cloud IaC and CI/CD (Week 40)

> **Prerequisite:** Stages 20, 32, 38
> **Core technologies:** Terraform / OpenTofu, GitHub Actions
> **Hands-on deliverable:** Write modular Terraform scripts (for AWS/Azure/GCP) and a GitHub Actions workflow running Pytest/RAGAS.

- **7.39.1** Multi-provider Infrastructure-as-Code modules
- **7.39.2** workload identity federation (OIDC)
- **7.39.3** automated test/deploy pipelines

## 7.40 Stage 40 · Shadow Mode & Progressive Rollouts (Week 41)

> **Prerequisite:** Stages 32, 39
> **Core technologies:** LaunchDarkly / Unleash, Argo Rollouts
> **Hands-on deliverable:** Configure a shadow-mode traffic splitter that logs AI vs. human responses silently before enabling user rollout.

- **7.40.1** Shadow deployments (running AI silently beside human operators)
- **7.40.2** feature flags
- **7.40.3** canary traffic splitting
- **7.40.4** UAT playbooks

## 7.41 Stage 41 · Multi-Cloud AI Deployment Structures (Week 42)

> **Prerequisite:** Stages 20, 27, 39
> **Core technologies:** Bedrock, Azure OpenAI, Vertex AI, vLLM, LiteLLM
> **Hands-on deliverable:** Deploy an AI Gateway (LiteLLM) routing seamlessly across Bedrock, Azure OpenAI, and Vertex AI with failover.

- **7.41.1** Private VPC Endpoints (Bedrock vs. Azure AI Foundry vs. Vertex AI)
- **7.41.2** Self-Hosted GPU Inference (vLLM)
- **7.41.3** AI Gateways
- **7.41.4** Hybrid/Air-Gapped

## 7.42 Stage 42 · AI FinOps & Unit Economics (Week 43)

> **Prerequisite:** Stages 33, 41
> **Core technologies:** LiteLLM, Redis, SQL
> **Hands-on deliverable:** Configure model cascading so simple queries route to a lightweight model, cutting simulated token spend by 60%.

- **7.42.1** Model Cascading (small-to-frontier routing)
- **7.42.2** prompt prefix caching
- **7.42.3** Batch APIs
- **7.42.4** cross-cloud cost-per-resolution tracking

## 7.43 Stage 43 · Production Observability (Week 44)

> **Prerequisite:** Stages 15, 26, 41
> **Core technologies:** OpenTelemetry, Grafana, Prometheus
> **Hands-on deliverable:** Instrument end-to-end OTel traces across API Gateway, Kafka, vector DB, and multi-cloud LLMs.

- **7.43.1** Vendor-neutral distributed tracing across clouds and microservices
- **7.43.2** latency bottlenecks
- **7.43.3** token cost dashboards
- **7.43.4** alerts
