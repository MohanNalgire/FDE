# Cloud Computing

> [← Composite APIs](../Phase3/CompositeAPIs.md) | [↑ FDE Index](../README.md) | [Multi-Cloud →](Multi-Cloud.md)

Cloud computing is the on-demand delivery of computing resources over the internet ("the cloud") so users can access servers, storage, databases, networking, software, analytics, and AI without owning and managing all physical infrastructure themselves.

Instead of buying and maintaining hardware in a local data center, organizations rent resources from a cloud provider and pay based on usage (or subscription/reserved pricing).

---

## 1) What Is Cloud?

**Cloud** is a model for delivering IT resources over the internet on demand.

### Core Idea
- Access computing resources remotely.
- Scale resources up/down as needed.
- Pay for what you use (pay-as-you-go) or via reserved plans.
- Let the provider manage parts of the underlying infrastructure.

### Key Characteristics (NIST-style)
- **On-demand self-service:** Provision resources without manual provider intervention.
- **Broad network access:** Access services over the network from different devices.
- **Resource pooling:** Provider pools resources to serve multiple customers (multi-tenancy).
- **Rapid elasticity/scalability:** Scale quickly based on demand.
- **Measured service:** Usage is monitored, measured, and billed.

### Why Cloud Is Used
- Faster time to market
- Lower upfront capital expense
- Global reach
- High availability and resilience options
- Access to managed services (databases, AI, analytics, security)

### Related
- [DevOps](../Phase14/DevOps.md)
- [CloudOps](../Phase14/CloudOps.md)
- [FinOps](../Phase16/FinOps.md)
- [Multi-Cloud](Multi-Cloud.md)

---

## 2) Types of Cloud (Deployment Models)

Deployment models define **where cloud infrastructure runs** and **who can access/control it**.

### 2.1 Public Cloud
- **Definition:** Infrastructure owned and operated by a third-party cloud provider and delivered over the internet.
- **Access:** Shared by multiple customers (multi-tenant), with logical isolation.
- **Examples:** [AWS](AWS.md), [Azure](Azure.md), [GCP](GCP.md).
- **Pros:**
  - Low upfront cost
  - High scalability
  - Fast provisioning
  - Global infrastructure
- **Cons:**
  - Less direct control over infrastructure
  - Shared-responsibility security model must be understood
  - Compliance/data residency planning may be needed
- **Best for:** Startups, web apps, variable workloads, dev/test, SaaS hosting.

### 2.2 Private Cloud
- **Definition:** Cloud infrastructure dedicated to a single organization.
- **Access:** Only that organization (or authorized units).
- **Hosting:** Can be on-premises or hosted by a third party.
- **Examples/technologies:** VMware-based private cloud, OpenStack, dedicated hosted private cloud.
- **Pros:**
  - Greater control and customization
  - Stronger isolation
  - Easier for strict compliance in some cases
- **Cons:**
  - Higher cost and operational overhead
  - Scaling may be slower than public cloud
- **Best for:** Regulated industries, sensitive workloads, legacy systems with strict control needs.

### 2.3 Hybrid Cloud
- **Definition:** A combination of private cloud/on-premises and public cloud, connected so data and workloads can move between them.
- **Example:** Keep sensitive customer data in private environment, run web app in public cloud; burst to public cloud during peak traffic.
- **Pros:**
  - Flexibility
  - Balance of control and scalability
  - Supports gradual migration
- **Cons:**
  - More complex architecture and operations
  - Requires strong networking, identity, and monitoring
- **Best for:** Enterprises with legacy systems + cloud modernization needs.

### 2.4 Multi-Cloud
- **Definition:** Using services from **multiple cloud providers** (e.g., AWS + Azure + GCP).
- **Difference from hybrid:** Hybrid mixes private/public environments; multi-cloud mixes multiple providers (can also be hybrid).
- **Pros:**
  - Avoid vendor lock-in
  - Best-of-breed services
  - Resilience/redundancy
  - Data residency/regional flexibility
- **Cons:**
  - Operational complexity
  - Different APIs, billing, security models
  - Requires strong governance and [FinOps](../Phase16/FinOps.md)
- **Best for:** Organizations needing redundancy, specialized services, or vendor diversification.
- **Related:** [Multi-Cloud](Multi-Cloud.md)

### 2.5 Community Cloud
- **Definition:** Cloud infrastructure shared by several organizations with common goals, security, or compliance requirements.
- **Examples:** Government agencies, healthcare groups, research institutions.
- **Pros:**
  - Shared cost
  - Domain-specific compliance/governance
- **Cons:**
  - Limited adoption/use cases
  - Shared governance complexity

### Deployment Model Comparison

| Model | Who Uses/Owns It | Control | Cost | Typical Use Case |
|---|---|---|---|---|
| Public Cloud | Provider-owned, many customers | Lower | Lower upfront | Scalable apps, SaaS, dev/test |
| Private Cloud | One organization | Highest | Higher | Regulated/sensitive workloads |
| Hybrid Cloud | Private + public mix | High (mixed) | Medium to high | Migration, data sovereignty, burst capacity |
| Multi-Cloud | Multiple providers | Varies | Varies | Avoid lock-in, resilience, best-of-breed |
| Community Cloud | Shared by similar organizations | Shared/high | Shared | Sector-specific compliance needs |

---

## 3) Cloud Service Models (What You Consume)

Service models define **how much of the technology stack you manage vs. the provider manages**.

### 3.1 IaaS (Infrastructure as a Service)
- **Definition:** Provides basic cloud infrastructure: virtual machines, storage, networking.
- **You manage:** OS, runtime, middleware, apps, data, configurations.
- **Provider manages:** Physical data center, hardware, virtualization/host infrastructure.
- **Examples:** Virtual machines, block/object storage, virtual networks, load balancers.
- **Use cases:** Lift-and-shift migration, custom environments, hosting apps with full OS control.
- **Example services:** AWS EC2, Azure Virtual Machines, Google Compute Engine.

### 3.2 PaaS (Platform as a Service)
- **Definition:** Provides a platform for building, deploying, and running applications without managing underlying servers/OS.
- **You manage:** Application code and data (mostly).
- **Provider manages:** Infrastructure, OS, runtime, patching, scaling platform components.
- **Examples:** App hosting platforms, managed runtimes, developer platforms.
- **Use cases:** Web app development, APIs, faster developer productivity.
- **Example services:** Azure App Service, Google App Engine, AWS Elastic Beanstalk.

### 3.3 SaaS (Software as a Service)
- **Definition:** Fully managed software applications delivered over the internet.
- **You manage:** Your data and user/configuration settings.
- **Provider manages:** App, runtime, OS, infrastructure, updates, availability.
- **Examples:** Email, CRM, collaboration tools, file sharing.
- **Use cases:** Business productivity, CRM, collaboration, ready-to-use software.
- **Example services:** Gmail, Microsoft 365, Salesforce, Zoom, Dropbox.

### 3.4 FaaS / Serverless (Function as a Service)
- **Definition:** Run code as functions triggered by events; provider manages servers and scaling automatically.
- **You manage:** Function code and configuration.
- **Provider manages:** Servers, scaling, runtime infrastructure.
- **Examples:** Event-driven APIs, file processing, scheduled jobs.
- **Use cases:** Lightweight microservices, automation, event processing.
- **Example services:** AWS Lambda, Azure Functions, Google Cloud Functions.

### 3.5 Other "XaaS" Models (Common Extensions)
- **DBaaS:** Database as a Service (managed databases)
- **CaaS:** Containers as a Service
- **DaaS:** Desktop as a Service
- **BaaS:** Backup as a Service
- **DRaaS:** Disaster Recovery as a Service
- **AIaaS:** AI as a Service

### Service Model Responsibility Comparison

| Layer / Responsibility | On-Premises | IaaS | PaaS | SaaS |
|---|---|---|---|---|
| Physical facilities / hardware | You | Provider | Provider | Provider |
| Networking / virtualization | You | Provider | Provider | Provider |
| Operating system | You | You | Provider | Provider |
| Runtime / middleware | You | You | Provider | Provider |
| Application | You | You | You | Provider |
| Data & access control | You | You | You | You (shared) |

> Note: Exact responsibility varies by provider/service (shared responsibility model).

---

## 4) Cloud Providers

Cloud providers offer cloud infrastructure and services globally.

### Major Global Providers
- **[AWS](AWS.md) (Amazon Web Services):** Broadest service portfolio, strong global adoption.
- **[Azure](Azure.md) (Microsoft Azure):** Strong enterprise integration, Microsoft ecosystem, hybrid tools.
- **[GCP](GCP.md) (Google Cloud Platform):** Strong data, analytics, Kubernetes, and AI/ML offerings.

### Other Providers (Examples)
- IBM Cloud
- Oracle Cloud Infrastructure (OCI)
- Alibaba Cloud
- DigitalOcean
- Cloudflare (platform/services in specific domains)

### How to Choose a Provider
- Service fit (compute, data, AI, DevOps)
- Pricing model and discounts
- Region availability and data residency
- Compliance certifications
- Ecosystem and team skills
- Hybrid/multi-cloud support

---

## 5) Cloud Services (Common Categories)

Cloud services are the actual capabilities offered by providers.

### 5.1 Compute Services
- Virtual machines (VMs)
- Containers and Kubernetes
- Serverless functions
- Auto-scaling and load balancing

### 5.2 Storage Services
- **Object storage:** Files/blobs (images, backups, logs)
- **Block storage:** Disks for VMs/databases
- **File storage:** Shared file systems

### 5.3 Networking Services
- Virtual Private Cloud (VPC/VNet)
- Subnets, routing, DNS
- Load balancers
- CDN (Content Delivery Network)
- VPN / dedicated connectivity

### 5.4 Database Services
- Relational (SQL) databases
- NoSQL databases
- In-memory caches
- Data warehouses

### 5.5 Identity, Security, and Governance
- IAM (Identity and Access Management)
- Key management and secrets
- Firewalls, WAF, DDoS protection
- Security monitoring and compliance tools

### 5.6 DevOps and Management Services
- CI/CD pipelines
- Monitoring, logging, observability
- Infrastructure as Code (IaC)
- Configuration and patch management
- Related: [DevOps](../Phase14/DevOps.md), [Pipeline](../Phase14/Pipeline.md)

### 5.7 Data, Analytics, and AI Services
- Data lakes and warehouses
- ETL/ELT pipelines
- Streaming data platforms
- Machine learning platforms
- Generative AI services
- Related: [DataOps](../Phase8/DataOps.md), [MLOps](../Phase8/MLOps.md), [AIOps](../Phase17/AIOps.md), [LLMOps](../Phase8/LLMOps.md)

### 5.8 Application and Integration Services
- API gateways
- Messaging queues and event buses
- Workflow/orchestration services
- Notifications and email services

---

## 6) Cloud Architecture & Key Concepts

### Shared Responsibility Model
- The provider secures the cloud infrastructure.
- The customer secures what they put/configure in the cloud (data, access, settings, workloads depending on model).

### Regions and Availability Zones
- **Region:** Geographic area (e.g., India, US, Europe).
- **Availability Zone (AZ):** Isolated data center(s) within a region for resilience.

### Scalability vs Elasticity
- **Scalability:** Ability to handle growth (scale up/out).
- **Elasticity:** Automatic scaling up/down based on demand.

### High Availability and Disaster Recovery
- Multi-AZ deployments
- Backups and replication
- Failover strategies
- RTO/RPO planning

### Cloud-Native Concepts
- Microservices ([Microservices](../Phase6/Microservices.md))
- Containers and Kubernetes
- Serverless
- API-first design ([API](../Phase3/API.md))
- Observability and automation

---

## 7) Benefits of Cloud Computing

- **Cost efficiency:** Reduced upfront hardware investment.
- **Speed and agility:** Provision resources in minutes.
- **Scalability:** Handle growth and spikes.
- **Global availability:** Deploy closer to users.
- **Reliability:** Built-in redundancy options.
- **Security capabilities:** Advanced tools (when configured properly).
- **Innovation:** Easy access to AI, analytics, and managed services.

---

## 8) Challenges and Risks

- **Cost overruns:** Poor monitoring can increase bills (use [FinOps](../Phase16/FinOps.md)).
- **Vendor lock-in:** Hard to migrate if tightly coupled to provider services.
- **Security misconfiguration:** Common cause of cloud incidents.
- **Compliance complexity:** Data residency/regulatory requirements.
- **Operational complexity:** Especially in hybrid/multi-cloud setups.
- **Performance/latency:** Depends on architecture and region choices.

---

## 9) Common Cloud Use Cases

- Website and app hosting
- Backup and disaster recovery
- Dev/test environments
- Big data analytics
- AI/ML training and inference
- Enterprise systems (ERP/CRM)
- IoT platforms
- Remote work and collaboration tools

---

## 10) Cloud Migration (Brief)

### Common Migration Strategies (6 Rs)
- **Rehost:** Lift and shift
- **Replatform:** Lift, tinker, and optimize
- **Refactor/Re-architect:** Redesign for cloud-native
- **Repurchase:** Move to SaaS
- **Retire:** Decommission unnecessary systems
- **Retain:** Keep some workloads on-prem for now

---

## 11) Summary

- **Cloud** = on-demand IT resources over the internet.
- **Deployment models** = where/how cloud is deployed (Public, Private, Hybrid, [Multi-Cloud](Multi-Cloud.md), Community).
- **Service models** = what you consume (IaaS, PaaS, SaaS, FaaS).
- **Providers** = AWS, Azure, GCP, etc.
- **Services** = compute, storage, networking, databases, security, DevOps, AI/data, and more.

## Related Notes
- [Multi-Cloud](Multi-Cloud.md)
- [AWS](AWS.md)
- [Azure](Azure.md)
- [GCP](GCP.md)
- [DevOps](../Phase14/DevOps.md)
- [CloudOps](../Phase14/CloudOps.md)
- [FinOps](../Phase16/FinOps.md)
- [API](../Phase3/API.md)
- [Microservices](../Phase6/Microservices.md)

## Sources
- [Gcore: Cloud computing types, deployment models, and benefits](https://gcore.com/learning/cloud-computing)
- [Aezion: Types of Cloud Computing Service and Deployment Models](https://www.aezion.com/blogs/types-of-cloud-computing)
- [Futurense: Cloud Computing Models (IaaS, PaaS, SaaS & Deployment Types)](https://futurense.com/blog/cloud-computing-models)
- [AWS Builder Center: Types of Cloud Computing](https://builder.aws.com/content/3Ju16qGmebV4sdYDN6hElaSY4qy/types-of-cloud-computing-service-and-deployment-models)
- [Spyrosoft: Cloud computing guide](https://spyro-soft.com/blog/cloud/cloud-computing-guide)
- [ESDS: Cloud Computing Services](https://www.esds.co.in/blog/cloud-computing-types-cloud)
- [Tutorsbot: Cloud Computing in 2026](https://tutorsbot.com/blog/what-is-cloud-computing)

---

> [← Composite APIs](../Phase3/CompositeAPIs.md) | [↑ FDE Index](../README.md) | [Multi-Cloud →](Multi-Cloud.md)
