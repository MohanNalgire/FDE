# Phase 6: Multi-Cloud Architecture

> [← Phase 5](Phase5.md) | [↑ FDE Index](../../README.md) | [Phase 7 →](Phase7.md)

## 6.17 Stage 17 · Enterprise System Architecture (Week 17)

> **Prerequisite:** Stages 14, 15, 16
> **Core technologies:** Kong / API Gateway, VPC, Cloudflare
> **Hands-on deliverable:** Design an enterprise network topology connecting a cloud backend to a client's private on-prem network.

- **6.17.1** API Gateways
- **6.17.2** reverse proxies
- **6.17.3** VPC isolation
- **6.17.4** private subnets
- **6.17.5** VPN/PrivateLink to client on-prem ERPs
- **6.17.6** multi-region failover

## 6.18 Stage 18 · Multi-Tenancy Design Structures (Week 18)

> **Prerequisite:** Stages 8, 17
> **Core technologies:** PostgreSQL RLS, Redis
> **Hands-on deliverable:** Implement PostgreSQL Row-Level Security (Pool model) with per-tenant rate quotas in your API.

- **6.18.1** Silo (DB-per-tenant)
- **6.18.2** Bridge (schema-per-tenant)
- **6.18.3** and Pool (shared tables + Row-Level Security) models; noisy-neighbor throttling

## 6.19 Stage 19 · Primary Cloud Architecture (Week 19)

> **Prerequisite:** Stages 14, 17, 18
> **Core technologies:** AWS (Well-Architected) or Azure
> **Hands-on deliverable:** Design a primary cloud reference architecture contrasting serverless workers vs. containers for cost/scale.

- **6.19.1** Multi-account landing zones
- **6.19.2** IAM trust boundaries
- **6.19.3** compute trade-offs (Serverless vs. Containers vs. VMs)
- **6.19.4** cloud storage tiers

## 6.20 Stage 20 · Multi-Cloud & Portability Architecture (Week 20)

> **Prerequisite:** Stages 5, 13, 19
> **Core technologies:** AWS, Azure, GCP, MinIO
> **Hands-on deliverable:** Build a cloud-agnostic Object Storage & Secrets Adapter that switches between AWS S3, Azure Blob, and GCS.

- **6.20.1** Cross-cloud service mapping (AWS vs. Azure vs. GCP vs. OpenShift)
- **6.20.2** PrivateLink parity
- **6.20.3** isolating cloud SDKs behind Adapters
- **6.20.4** MinIO
