# Cloud Providers

> [← Multi-Cloud](Multi-Cloud.md) | [↑ FDE Index](../README.md) | [AWS →](AWS.md)

Cloud providers are companies that deliver cloud computing services such as compute, storage, networking, databases, security, and AI over the internet.

They own and operate data centers and cloud platforms, while customers consume resources on-demand using pricing models like pay-as-you-go, reserved capacity, or committed-use contracts.

## 1) What Does a Cloud Provider Do?

A cloud provider typically provides:
- **Infrastructure:** Data centers, servers, networking, storage
- **Platforms:** Managed runtimes, databases, Kubernetes, developer tools
- **Software:** SaaS applications and business tools
- **Security & identity:** IAM, encryption, monitoring, compliance controls
- **Global delivery:** Regions and availability zones for performance and resilience
- **Billing & management:** Usage tracking, cost tools, APIs, dashboards

Related: [Cloud](Cloud.md), [Multi-Cloud](Multi-Cloud.md), [FinOps](../Phase15/FinOps.md)

---

## 2) Major Cloud Providers (Big Three)

The three dominant hyperscalers are [AWS](AWS.md), [Azure](Azure.md), and [GCP](GCP.md).

### 2.1 [Amazon Web Services (AWS)](AWS.md)
- **Provider:** Amazon
- **Launched:** 2006
- **Market position:** Largest cloud provider by market share (roughly ~30-33% in recent 2025-2026 estimates, varies by source)
- **Strengths:**
  - Broadest and most mature service catalog
  - Large global infrastructure footprint
  - Strong ecosystem, community, and enterprise adoption
  - Wide range of compute, storage, database, and serverless services
- **Common use cases:**
  - Startups to large enterprises
  - Scalable web apps
  - Broad cloud-native workloads
  - General-purpose cloud infrastructure
- **Examples of services:** EC2, S3, RDS, Lambda, EKS

### 2.2 [Microsoft Azure (Azure)](Azure.md)
- **Provider:** Microsoft
- **Launched:** 2010
- **Market position:** Second largest (roughly ~21-25% in recent estimates)
- **Strengths:**
  - Strong integration with Microsoft ecosystem (Windows Server, Active Directory/Entra ID, Microsoft 365, GitHub)
  - Enterprise and hybrid cloud capabilities
  - Governance and identity integration for large organizations
- **Common use cases:**
  - Enterprises using Microsoft stack
  - Hybrid cloud deployments
  - Corporate IT modernization
- **Examples of services:** Azure Virtual Machines, Azure App Service, Azure SQL, AKS, Azure Functions

### 2.3 [Google Cloud Platform (GCP)](GCP.md)
- **Provider:** Google
- **Launched:** 2008
- **Market position:** Third largest (roughly ~11-14% in recent estimates)
- **Strengths:**
  - Strong data analytics, AI/ML, and Kubernetes ecosystem
  - High-performance networking
  - Developer-friendly services for modern apps
- **Common use cases:**
  - Data analytics and AI/ML workloads
  - Kubernetes-first platforms
  - Cloud-native application development
- **Examples of services:** Compute Engine, BigQuery, GKE, Cloud Run, Vertex AI

### Big Three Comparison (Approximate)

| Feature | [AWS](AWS.md) | [Azure](Azure.md) | [GCP](GCP.md) |
|---|---|---|---|
| Full Name | Amazon Web Services | Microsoft Azure | Google Cloud Platform |
| Parent Company | Amazon | Microsoft | Google |
| Launch Year | 2006 | 2010 | 2008 |
| Market Share (approx., 2025-2026) | ~30-33% | ~21-25% | ~11-14% |
| Best Known For | Breadth of services, maturity | Enterprise + hybrid + Microsoft integration | Data, AI/ML, Kubernetes |
| Typical Fit | Broad/general workloads | Microsoft-heavy enterprises | Data/AI and cloud-native teams |

> Note: Market share numbers vary by source and quarter (Synergy Research, Canalys, etc.).

---

## 3) Other Important Cloud Providers

Beyond the Big Three, other providers serve specific regions, workloads, or business needs.

### 3.1 Oracle Cloud Infrastructure (OCI)
- **Strengths:** Oracle database workloads, enterprise apps, price-performance for some workloads, bare metal/GPU options
- **Best for:** Oracle-centric organizations, high-performance enterprise workloads

### 3.2 IBM Cloud
- **Strengths:** Hybrid cloud, regulated industries, Red Hat OpenShift integration, enterprise/mainframe-related modernization
- **Best for:** Regulated industries, hybrid enterprise environments

### 3.3 Alibaba Cloud
- **Strengths:** Strong presence in China and Asia-Pacific, e-commerce and regional infrastructure
- **Best for:** Businesses operating in China/APAC or targeting that region

### 3.4 DigitalOcean
- **Strengths:** Simple developer experience, predictable pricing, fast setup
- **Best for:** Startups, small teams, developers, simple apps and VPS workloads

### 3.5 Other Notable Providers
- **Cloudflare:** Edge, CDN, security, serverless/edge platform capabilities
- **Hetzner:** Cost-effective infrastructure (popular in Europe)
- **OVHcloud:** European cloud provider, sovereignty/residency focus
- **Linode (Akamai):** Developer-friendly VPS/cloud hosting
- **Vultr:** Simple cloud compute for developers

---

## 4) Cloud Provider Service Categories

Most cloud providers offer services across these categories:

- **Compute:** VMs, containers, serverless
- **Storage:** Object, block, file storage
- **Networking:** VPC/VNet, load balancers, CDN, DNS
- **Databases:** SQL, NoSQL, warehouses, caches
- **Security & Identity:** IAM, key management, firewalls, compliance
- **DevOps & Management:** Monitoring, IaC, CI/CD, logging
- **Data & AI:** Analytics, ML platforms, generative AI services

See: [Cloud](Cloud.md)

---

## 5) How to Choose a Cloud Provider

| Criteria | What to Check |
|---|---|
| Workload fit | Does it support your apps, data, AI, and performance needs? |
| Cost model | Pay-as-you-go, reserved instances, committed use, egress costs |
| Region availability | Data residency, latency, local compliance |
| Security/compliance | Certifications, IAM, encryption, audit tools |
| Ecosystem & skills | Team expertise, tooling, partner support |
| Hybrid/multi-cloud support | Integration with on-prem and other providers |
| Vendor lock-in risk | Portability, open standards, exit strategy |

---

## 6) Multi-Cloud and Provider Strategy

Many organizations use more than one provider.

- **Single cloud:** Simpler operations
- **Hybrid cloud:** Mix private/on-prem with public cloud
- **[Multi-Cloud](Multi-Cloud.md):** Use multiple providers for resilience, best-of-breed services, or lock-in reduction

Related: [CloudOps](../Phase13/CloudOps.md), [FinOps](../Phase15/FinOps.md), [DevOps](../Phase13/DevOps.md)

## Related Notes
- [Cloud](Cloud.md)
- [Multi-Cloud](Multi-Cloud.md)
- [AWS](AWS.md)
- [Azure](Azure.md)
- [GCP](GCP.md)
- [DevOps](../Phase13/DevOps.md)
- [FinOps](../Phase15/FinOps.md)

## Sources
- [Synergy Research Group (via CRN): Cloud Market Share Q4 2025](https://www.crn.com/news/cloud/2026/cloud-market-share-q4-2025-aws-dips-microsoft-and-google-show-growth)
- [CommandLinux: AWS vs Azure vs GCP Market Share Statistics 2026](https://commandlinux.com/statistics/aws-vs-azure-vs-gcp-market-share)
- [Cloudwards: AWS vs Azure vs Google Cloud](https://www.cloudwards.net/aws-vs-azure-vs-google)
- [CloudZero: Cloud Service Providers in 2026](https://www.cloudzero.com/blog/cloud-service-providers)
- [ProsperOps: Top Cloud Providers](https://www.prosperops.com/blog/top-cloud-providers)
- [SyncBricks: Top 10 Cloud Service Providers 2026](https://syncbricks.com/top-10-cloud-service-providers-navigating-the-digital-sky)

---

> [← Multi-Cloud](Multi-Cloud.md) | [↑ FDE Index](../README.md) | [AWS →](AWS.md)
