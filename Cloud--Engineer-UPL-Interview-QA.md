# Cloud Architecture & Design — Core Concepts & Basics (Q1–Q20)

Below are clear, interview-ready answers with practical notes and tradeoffs for each question. I’ll keep each answer focused but sufficiently detailed so you can speak confidently in an interview.

---

### 1. What are the key differences between IaaS, PaaS, and SaaS in Azure and AWS?

**IaaS (Infrastructure as a Service)**

* What: Virtualized compute, storage, and networking (VMs, disks, VPC/VNet, load balancers).
* Responsibility: Provider manages hardware, hypervisor, network; customer manages OS, runtime, middleware, apps, data, security config.
* Use cases: Lift-and-shift, custom OS/config, legacy apps.
* Examples: Azure VMs, AWS EC2.

**PaaS (Platform as a Service)**

* What: Managed runtime and platform—app hosting, managed databases, middleware.
* Responsibility: Provider manages OS and platform patching; customer manages app code and data.
* Use cases: Web apps, microservices, when you want to focus on code not infra.
* Examples: Azure App Service, Azure SQL (PaaS), AWS Elastic Beanstalk, RDS.

**SaaS (Software as a Service)**

* What: Fully managed applications delivered over internet.
* Responsibility: Provider manages everything; customer uses/configures the app and manages data.
* Use cases: Email, collaboration, CRM.
* Examples: Microsoft 365 (Azure ecosystem), Salesforce (runs on various clouds).

**Key differences summary:** level of control vs operational burden. IaaS = most control, most customer responsibility; PaaS = less ops, faster dev; SaaS = minimal ops, least control, fastest to adopt.

---

### 2. Explain the shared responsibility model in Azure and AWS.

**Core idea:** Cloud provider and customer split responsibilities for security and compliance. The boundary shifts depending on the service model (IaaS/PaaS/SaaS).

**Typical split:**

* **Provider (Azure/AWS):** Physical security of datacenters, physical servers, hypervisor, foundational network, some managed services patching and infrastructure controls.
* **Customer:** Data, identity & access management, application-level security, OS/middleware patching (for IaaS), secure configuration (IAM, security groups), encryption keys (unless managed), network ACLs.

**Service-specific nuance:**

* **IaaS:** Customer responsible for OS, apps, patching, and many security controls.
* **PaaS:** Provider handles runtime; customer handles app code, data, authentication, configuration.
* **SaaS:** Provider handles almost everything; customer manages user access, data classification, and client-side protection.

**Practical guidance:** Map responsibilities on a diagram for each workload, use provider tools (Azure Security Center / Defender for Cloud; AWS Security Hub, GuardDuty) to gain visibility.

---

### 3. What factors influence the choice between single-region vs multi-region deployments?

**Factors to consider:**

* **RTO/RPO requirements:** Strict recovery/time-to-recovery needs push to multi-region.
* **Availability & SLA requirements:** High-availability across region failures → multi-region.
* **Latency & user experience:** Global user base benefits from geo-distributed deployments closer to users.
* **Cost:** Multi-region increases compute, data replication, networking, and operational costs.
* **Data residency/compliance:** Regulatory requirements may force data to remain in a region or require secondary copies in region(s).
* **Complexity & operational overhead:** Multi-region increases deployment complexity, testing, failover automation, and data consistency handling.
* **Data consistency model:** If strong consistency across regions needed, design becomes harder (or costlier).
* **Traffic patterns & peak loads:** Seasonal or regional peaks may be better handled with multi-region scaling.
* **Dependencies on other services:** Third-party services may not be available in multiple regions.

**Tradeoff approach:** Start with single region + AZs for most apps (lower cost, simpler). Move to active-passive or active-active multi-region for critical, low-RTO workloads.

---

### 4. Define RTO and RPO and how they impact DR design.

* **RTO (Recovery Time Objective):** Maximum acceptable time to restore a service after an outage.
* **RPO (Recovery Point Objective):** Maximum acceptable data loss measured in time (how far back data can be lost).

**Impact on DR design:**

* **Low RTO (fast recovery):** Requires automation, warm or hot standby architectures, active-active or hot standby multi-region deployments, runbooks and automated failover.
* **Low RPO (minimal data loss):** Requires synchronous or near-synchronous data replication, transaction logging, cross-region block-level replication or distributed databases with multi-master setups.
* **High RTO/RPO tolerance:** Can use cheaper options like backups to cold storage with manual restore (cold standby).

**Example mapping:** RTO = 5 minutes & RPO = 0 seconds → active-active multi-region with synchronous replication or distributed consistent database. RTO = 24 hours & RPO = 24 hours → nightly backups and cold standby.

---

### 5. Compare Azure Availability Zones and AWS Availability Zones.

**Similarity:** Both provide physically separate datacenter locations within a region to improve fault isolation and availability.

**Azure Availability Zones (AZs):**

* Multiple zones (usually 3+) inside a region; each zone is an isolated datacenter with independent power/network/cooling.
* Services: VMs, managed disks, zonal/zone-redundant services, Zone-redundant storage (ZRS).
* You architect for zone redundancy (distribute VMs, use zone-redundant services).

**AWS Availability Zones:**

* Also multiple AZs per region; each AZ contains one or more datacenters.
* Offers regional and zonal services, with explicit AZ awareness in many services (EC2, EBS, RDS Multi-AZ, S3 is regional by default).
* AWS often exposes AZ names (us-east-1a, etc.) to place resources.

**Differences (practical):**

* Nomenclature/placement: Both similar conceptually—differences mostly in service-specific implementations and naming.
* Service behavior and features differ per cloud (e.g., exact replication semantics, specific zone-redundant service options).
* Design implications are similar: distribute across AZs to tolerate datacenter failure; use region-level services for higher durability.

---

### 6. What is the purpose of Azure Resource Manager (ARM) and AWS CloudFormation?

**Purpose:** Infrastructure as Code (IaC) orchestration for declarative provisioning and management of cloud resources.

**Azure Resource Manager (ARM):**

* Declarative JSON/Bicep templates to deploy resources as a group (resource group scope).
* Manages dependencies, idempotent deployments, tagging, role-based access control (RBAC) scopes.
* Bicep is the higher-level, Azure-native DSL that compiles to ARM JSON.

**AWS CloudFormation:**

* Declarative templates (YAML/JSON) describing stacks of AWS resources.
* Handles dependencies, stack updates, drift detection, nested stacks, and change sets.
* Many AWS services also support CDK (Cloud Development Kit) for imperative IaC.

**Benefits of both:** Repeatable, auditable deployments, versioning, automated provisioning, environment parity.

---

### 7. Describe the Azure Well-Architected Framework pillars.

Azure’s Well-Architected Framework is organized into pillars (similar ideas to other cloud providers). Primary pillars include:

1. **Cost Optimization** — right-sizing, reserved instances, autoscaling, budgeting and monitoring.
2. **Operational Excellence** — deployment automation, monitoring, runbooks, incident response.
3. **Performance Efficiency** — selecting appropriate services, scaling, caching, telemetry.
4. **Reliability** — fault tolerance, resiliency, DR, backups, health probes.
5. **Security** — identity, network security, data protection, threat detection, least privilege.

**Practical:** Use these pillars to evaluate tradeoffs and guide architecture reviews and risk mitigation.

---

### 8. What is a Landing Zone in Azure?

**Definition:** A Landing Zone is a pre-configured, secure, scalable cloud environment that sets up core infrastructure (identity, networking, governance, tooling) to onboard workloads at scale.

**Components typically included:**

* Core subscriptions, management groups, RBAC, policies (Azure Policy), Azure AD setup, networking baseline (hub VNet, peering, firewalls), logging and monitoring (Azure Monitor, Log Analytics), security baseline (Defender for Cloud), and IaC templates.

**Purpose:** Accelerate and standardize secure cloud adoption across an organization—ensures governance, compliance, scalability from day one.

---

### 9. How does Azure Private Link differ from Service Endpoints?

**Azure Private Link:**

* Provides private connectivity to Azure PaaS services or customer-owned services via **private endpoints** — you get an IP in your VNet that represents the service; traffic stays on Microsoft’s backbone.
* Supports cross-tenant and cross-VNet access with private IP. Good for secure, private access and for mapping specific service endpoints.

**Service Endpoints:**

* Extends your VNet identity to the service by allowing service access from the VNet public endpoint — traffic still goes to the public service endpoint but with optimized routing and source IP filtering by VNet/subnet.
* Simpler but does **not** allocate a private IP in your VNet and does not provide full private connectivity.

**When to use:** Use **Private Link** when you need private IP, stronger isolation, or access across tenants. Use **Service Endpoints** for simpler scenarios where private IP isn’t required but you want network-level access restrictions.

---

### 10. Explain AWS VPC components: subnets, route tables, NAT, and Internet Gateway.

* **VPC (Virtual Private Cloud):** Logical isolated network in AWS.
* **Subnets:** Segments of VPC CIDR—either public (route to IGW) or private (no direct IGW route). AZ-scoped.
* **Route Tables:** Define routing rules for subnets—which next hop (IGW, NAT Gateway, peering, VPN, Transit Gateway). Each subnet associates with one route table.
* **Internet Gateway (IGW):** Horizontally scaled, redundant gateway that allows communication between instances in VPC and the Internet (requires subnet route to IGW and public IP on instance).
* **NAT (Network Address Translation):** NAT Gateway or NAT Instance provides outbound Internet access for resources in private subnets without exposing them to inbound Internet traffic. NAT Gateway is managed service (recommended).

**Design pattern:** Put public-facing load balancers/ bastion hosts in public subnets, application and DB servers in private subnets with NAT for outbound updates.

---

### 11. What is the difference between Azure VNets and AWS VPCs?

**Conceptually they are equivalent**—both are isolated virtual networks with subnets, route tables, gateways, security boundaries.

**Practical differences & nuances:**

* **Terminology & minor features:** Azure has VNets and subnets, NSGs, UDRs; AWS has VPCs, subnets, Security Groups, NACLs. NSGs ~ AWS Security Groups (but NSGs are subnet/NSG object; SGs are instance-level). NACLs are stateless; NSGs/SGs are stateful.
* **IP addressing & scaling:** Both use CIDR addressing; Azure historically had some restrictions around peering and gateway limits that have been relaxed over time—always check current quotas.
* **Service integration differences:** Each cloud integrates networking differently with their managed services and offering semantics (e.g., Private Link vs PrivateLink vs endpoints).
* **Hybrid connectivity tools:** Azure ExpressRoute vs AWS Direct Connect with differing partner ecosystems and features.

**Bottom line:** Use the same networking design principles, but watch provider-specific features, ACL behaviors, and service integrations.

---

### 12. How do you choose between Azure Functions and AWS Lambda for serverless workloads?

**Decision factors:**

* **Ecosystem & existing investments:** If your organization is Azure-heavy (Azure AD, Event Grid), Azure Functions may integrate more naturally; same for Lambda if infra is AWS-centric.
* **Language runtime support & cold-start behavior:** Evaluate supported runtimes, container-image support, and cold-start characteristics. Both support many languages and container deployment (Lambda supports container images as well).
* **Trigger types & integrations:** Choose based on native event sources you need (Event Grid, Service Bus, SQS, SNS, API Gateway, etc.).
* **Scaling constraints:** Both autoscale; consider concurrency limits (Lambda concurrency quotas vs Functions consumption plan limits) and cold start mitigations like provisioned concurrency or Premium plans.
* **Cost model & billing granularity:** Both charge per execution time and memory; differences exist in free tiers and additional features (e.g., Functions Premium).
* **Observability & tooling:** Consider tooling, tracing, and local development ergonomics (Azure Functions Core Tools vs AWS SAM / Serverless Framework / CDK).
* **Stateful/long-running needs:** If you need durable workflows, both clouds provide Step Functions (AWS) or Durable Functions (Azure) for orchestrations.

**Recommendation:** Pick the provider aligned with your cloud footprint and required integrations; test performance, cold starts, and costs for your specific workload.

---

### 13. Explain concepts of vertical vs horizontal scaling in cloud.

* **Vertical scaling (scale up/down):** Increase resources of a single instance (CPU, memory, disk). Simple (resize VM), but limited by instance type and may require downtime. Good for monolithic apps with state that cannot be partitioned easily.
* **Horizontal scaling (scale out/in):** Add or remove instances behind a load balancer. Provides higher fault tolerance, better elasticity, and often preferred for cloud-native apps. Requires statelessness (or externalized state) or session stickiness strategies.

**Tradeoffs:** horizontal scaling offers better fault tolerance and capacity unlimitedness, but adds complexity (distributed state, load balancing). Vertical scaling can be easier but hits limits and single point of failure.

---

### 14. What is a hub-and-spoke network topology?

**Definition:** Network architecture where a central “hub” VNet/VPC provides shared services (firewall, VPN/Direct Connect/ExpressRoute, DNS, monitoring) and multiple “spoke” VNets/VPCs connect to the hub to access shared services or each other via the hub.

**Benefits:** centralizes cross-cutting services, simplifies policy enforcement, reduces peering count (spoke-to-spoke via hub).
**Considerations:** hub can become a bottleneck; ensure high availability, proper routing (Transit Gateway / Azure Virtual WAN / Firewall), and security controls. Useful for multi-subscription and multi-team environments.

---

### 15. Describe Azure ExpressRoute and AWS Direct Connect.

**Purpose:** Private, dedicated network connections between on-premises and cloud provider for higher bandwidth, lower latency, and more consistent network performance than Internet VPN.

**Azure ExpressRoute:**

* Provides private connectivity to Azure datacenters through a connectivity provider or Exchange provider.
* Supports private peering (to VNets), Microsoft peering (for public services like Azure SQL), and CDN/Office 365 via Microsoft peering.
* Can provide SLA-backed throughput and predictable latency.

**AWS Direct Connect:**

* Dedicated network connection to AWS.
* Virtual interfaces (public/private) to access AWS public services or VPCs. Can combine with VPN for redundancy.
* Integrates with Direct Connect Gateway for connecting multiple VPCs/regions.

**Design notes:** Use for high-throughput enterprise workloads, secure data transfer, or predictable latency. Design for redundancy (multiple locations/providers) and consider egress pricing.

---

### 16. What is blue/green deployment from an architecture perspective?

**Concept:** Blue/green is a deployment strategy that reduces downtime and risk by running two production environments: *Blue* (current live) and *Green* (new version). Traffic is switched to green after validation; rollback is trivial by switching back to blue.

**Architectural implications:**

* Maintain duplicate environments (infrastructure as code helps).
* Needs deployment automation and traffic switching (load balancer, DNS, feature flags).
* Data migrations can be tricky—must be backward/forward compatible or use dual-write strategies.
* Useful for critical apps where rollbacks must be fast.

**Alternatives:** Canary deployments, rolling updates, feature toggles—each with different risk/complexity tradeoffs.

---

### 17. Explain how DNS works in multi-cloud architectures.

**Key points:**

* **Authoritative DNS:** Decide where your authoritative zone lives (cloud provider DNS, external DNS service, or multi-provider DNS). Multi-cloud often uses independent authoritative DNS or third-party DNS for resilience.
* **Routing & latency:** Use geoDNS or traffic management (Azure Traffic Manager, AWS Route 53 routing policies, or third-party global DNS) to direct users to nearest/healthy endpoint.
* **Failover:** Health checks + DNS failover to redirect to standby region/provider. Consider TTL — low TTL for quicker failover but higher query load.
* **Private DNS:** Each cloud has private DNS (Azure Private DNS, AWS Route 53 private hosted zones) for internal resolution—requires cross-cloud connectivity (VPN/ExpressRoute/Direct Connect) or private DNS forwarding solutions.
* **Name consistency:** Use a global naming strategy and consistent records for services. Consider using CNAMEs for service endpoints and alias records for load balancers.

**Challenges:** DNS propagation delays, TTL tradeoffs, split-horizon DNS, and ensuring secure DNS (DNSSEC) if needed.

---

### 18. What is the difference between a public and private DNS zone in Azure and AWS?

**Public DNS Zone:**

* Visible on the public Internet; used for public-facing domains. Azure → Azure DNS public zone; AWS → Route 53 public hosted zone. Records resolve globally.

**Private DNS Zone:**

* Scoped to a virtual network (Azure Private DNS) or VPC (Route 53 private hosted zone). Records are only resolvable from within the associated networks (and peered networks if configured). Used for internal service discovery and private name resolution.

**Use cases:** public zone for application endpoints, static websites; private zone for microservice discovery, internal endpoints, private endpoints. In hybrid networks, you can use conditional forwarding to resolve private zones from on-prem.

---

### 19. When would you recommend a content delivery network (CDN) and why?

**When to use CDN:**

* Static assets delivery (images, CSS, JS), large media files, downloads, API responses that are cacheable, or sites with global audience to reduce latency.
* When you need to offload traffic from origin servers, improve response time, reduce bandwidth costs, and protect against certain DDoS vectors.

**Benefits:** lower latency by caching at edge points of presence (PoPs), reduced origin load, optionally TLS termination, compression, edge rules for performance/security. Both Azure CDN and AWS CloudFront integrate well with storage/backends.

**Considerations:** dynamic content that must be fresh may need cache control headers or dynamic-origin strategies; invalidation costs may apply.

---

### 20. Describe basic tagging strategies and their benefits.

**Tagging strategies:**

* **Common tag keys:** `Environment` (prod/stage/dev), `Owner` or `Team`, `CostCenter` or `ChargeCode`, `Project`, `Application`, `Compliance`, `Lifecycle` (temp/permanent), `BusinessUnit`, `CreatedBy`, `ExpirationDate`.
* **Naming conventions:** Standardize values (e.g., `env=prod` not `production`/`prd` mixed). Enforce via policies/IaC templates.
* **Tag scope:** Apply to resource groups/subscriptions + individual resources; some tags inherited or applied via automation.

**Benefits:**

* **Cost allocation & chargebacks:** Map spend to teams/projects.
* **Governance & compliance:** Find resources needing patching/retention policies.
* **Operational efficiency:** Identify ownership for incident response.
* **Automation:** Use tags to drive automated policies, backup schedules, or lifecycle actions (auto-delete dev resources).
* **Discovery:** Search and inventory resources quickly.

**Best practices:** enforce tagging at provisioning time with policies (Azure Policy / AWS Config Rules), restrict tag editing to authorized roles, and use a consistent taxonomy documented in a cloud governance playbook.

---

