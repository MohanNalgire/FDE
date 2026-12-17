# Phase 7: Multi-Cloud Architecture

> [← Phase 6](Phase6.md) | [↑ FDE Index](../../README.md) | [Phase 8 →](Phase8.md)

## 7.1 Stage 1 · Enterprise System Architecture (Week 17)

> **Prerequisite:** Phase 6 · Stages 2, 3, 4
> **Core technologies:** Kong / API Gateway, VPC, Cloudflare
> **Hands-on deliverable:** Design an enterprise network topology connecting a cloud backend to a client's private on-prem network.

- **7.1.1** API Gateways (Kong, AWS API Gateway, Apigee) — routing, rate limiting, auth offload and developer portal; choose per client estate
- **7.1.2** reverse proxies
- **7.1.3** VPC isolation
- **7.1.4** private subnets
- **7.1.5** VPN/PrivateLink to client on-prem ERPs
- **7.1.6** multi-region failover

## 7.2 Stage 2 · Multi-Tenancy Design Structures (Week 18)

> **Prerequisite:** Phase 2 · Stage 3; Phase 7 · Stage 1
> **Core technologies:** PostgreSQL RLS, Redis
> **Hands-on deliverable:** Implement PostgreSQL Row-Level Security (Pool model) with per-tenant rate quotas in your API.

- **7.2.1** Silo (DB-per-tenant)
- **7.2.2** Bridge (schema-per-tenant)
- **7.2.3** and Pool (shared tables + Row-Level Security) models; noisy-neighbor throttling

## 7.3 Stage 3 · Primary Cloud Architecture (Week 19)

> **Prerequisite:** Phase 6 · Stage 2; Phase 7 · Stages 1, 2
> **Core technologies:** AWS (Well-Architected) or Azure
> **Hands-on deliverable:** Design a primary cloud reference architecture contrasting serverless workers vs. containers for cost/scale.

- **7.3.1** Multi-account landing zones
- **7.3.2** IAM trust boundaries
- **7.3.3** compute trade-offs (Serverless vs. Containers vs. VMs)
- **7.3.4** cloud storage tiers

## 7.4 Stage 4 · Multi-Cloud & Portability Architecture (Week 20)

> **Prerequisite:** Phase 1 · Stage 5; Phase 6 · Stage 1; Phase 7 · Stage 3
> **Core technologies:** AWS, Azure, GCP, MinIO
> **Hands-on deliverable:** Build a cloud-agnostic Object Storage & Secrets Adapter that switches between AWS S3, Azure Blob, and GCS.

- **7.4.1** Cross-cloud service mapping (AWS vs. Azure vs. GCP vs. OpenShift)
- **7.4.2** PrivateLink parity
- **7.4.3** isolating cloud SDKs behind Adapters
- **7.4.4** MinIO
