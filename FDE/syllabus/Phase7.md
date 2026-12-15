# Phase 7: Multi-Cloud Architecture

> [← Phase 6](Phase6.md) | [↑ FDE Index](../../README.md) | [Phase 8 →](Phase8.md)

## 7.17 Stage 17 · Enterprise System Architecture (Week 17)

> **Prerequisite:** Stages 14, 15, 16
> **Core technologies:** Kong / API Gateway, VPC, Cloudflare
> **Hands-on deliverable:** Design an enterprise network topology connecting a cloud backend to a client's private on-prem network.

- **7.17.1** API Gateways
- **7.17.2** reverse proxies
- **7.17.3** VPC isolation
- **7.17.4** private subnets
- **7.17.5** VPN/PrivateLink to client on-prem ERPs
- **7.17.6** multi-region failover

## 7.18 Stage 18 · Multi-Tenancy Design Structures (Week 18)

> **Prerequisite:** Stages 8, 17
> **Core technologies:** PostgreSQL RLS, Redis
> **Hands-on deliverable:** Implement PostgreSQL Row-Level Security (Pool model) with per-tenant rate quotas in your API.

- **7.18.1** Silo (DB-per-tenant)
- **7.18.2** Bridge (schema-per-tenant)
- **7.18.3** and Pool (shared tables + Row-Level Security) models; noisy-neighbor throttling

## 7.19 Stage 19 · Primary Cloud Architecture (Week 19)

> **Prerequisite:** Stages 14, 17, 18
> **Core technologies:** AWS (Well-Architected) or Azure
> **Hands-on deliverable:** Design a primary cloud reference architecture contrasting serverless workers vs. containers for cost/scale.

- **7.19.1** Multi-account landing zones
- **7.19.2** IAM trust boundaries
- **7.19.3** compute trade-offs (Serverless vs. Containers vs. VMs)
- **7.19.4** cloud storage tiers

## 7.20 Stage 20 · Multi-Cloud & Portability Architecture (Week 20)

> **Prerequisite:** Stages 5, 13, 19
> **Core technologies:** AWS, Azure, GCP, MinIO
> **Hands-on deliverable:** Build a cloud-agnostic Object Storage & Secrets Adapter that switches between AWS S3, Azure Blob, and GCS.

- **7.20.1** Cross-cloud service mapping (AWS vs. Azure vs. GCP vs. OpenShift)
- **7.20.2** PrivateLink parity
- **7.20.3** isolating cloud SDKs behind Adapters
- **7.20.4** MinIO
