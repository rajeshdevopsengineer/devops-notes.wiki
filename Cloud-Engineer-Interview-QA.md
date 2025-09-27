

## 1. ## **_Core Concepts & Basics_**

---

1. **Explain the difference between Azure Regions, Availability Zones, and Availability Sets.**

* **Azure Region** — a geographic area (for example, `East US`, `West Europe`) that contains one or more datacenters. Regions let you place resources close to users for latency and data-residency requirements.
* **Availability Zone (AZ)** — one or more physically separate datacenters within a single Azure region. Each zone has independent power, cooling, and networking; services deployed across zones are protected against datacenter-level failures inside the same region. Use AZs when you need higher isolation (zonal redundancy). ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/virtual-machines/availability?utm_source=chatgpt.com)][1])
* **Availability Set** — a logical grouping of VMs placed into different *fault domains* and *update domains* within the same datacenter or datacenter cluster. Availability Sets protect against hardware or planned update issues inside a single datacenter (not against a whole datacenter outage). They are a lower level of isolation than AZs but still improve VM uptime within the same region/center.

**When to use which**

* Region: choose by data residency, latency, regulatory rules.
* AZ: when you need cross-datacenter resilience inside a region (e.g., replicate VMs/databases across AZs).
* Availability Set: when AZs are not available (older regions/services) and you want protection against host or rack failures and platform updates.

**Quick examples / commands**

* Create an availability set:

```bash
az group create -n RG-demo -l eastus
az vm availability-set create \
  --resource-group RG-demo \
  --name avset-demo \
  --platform-fault-domain-count 2 \
  --platform-update-domain-count 5
```

* Create VMs into an availability set:

```bash
az vm create -g RG-demo -n vm1 --image UbuntuLTS --availability-set avset-demo --admin-username azureuser --generate-ssh-keys
az vm create -g RG-demo -n vm2 --image UbuntuLTS --availability-set avset-demo --admin-username azureuser --generate-ssh-keys
```

* Create VMs in availability zones:

```bash
az vm create -g RG-demo -n vm-zone1 --image UbuntuLTS --zone 1 --admin-username azureuser --generate-ssh-keys
az vm create -g RG-demo -n vm-zone2 --image UbuntuLTS --zone 2 --admin-username azureuser --generate-ssh-keys
```

---

2. **How do you choose the right Azure Region for a global workload?**

Decision factors and a step-by-step checklist:

1. **Compliance & Data Residency**: confirm regulatory constraints (e.g., GDPR, financial/healthcare data laws). If data must stay within a country, pick a region inside that country or geography.
2. **Latency & proximity to users**: pick regions closest to user populations or deploy multi-region frontends. Measure network performance (e.g., `az network watcher` tests or simple pings).
3. **Service availability**: not all Azure services/features (or specific instance SKUs) are in every region — verify required services (AKS features, managed identities, availability zones).
4. **Capacity / Quotas / Cost**: some regions have quota/capacity constraints and pricing differences — check quotas and costs.
5. **Disaster recovery pairings**: pick paired regions recommended for DR (Azure publishes region pair guidance) and ensure cross-region replication is allowed by compliance.
6. **Network topology / interconnectivity**: consider ExpressRoute/peering topology and on-premises network routes.
7. **Operational considerations**: staffing, timezone for ops shifts, patching windows, support.

**Example approach**:

* Create a matrix with required capabilities (e.g., AKS, Availability Zones, Confidential Compute) and only consider regions that satisfy all must-have items.
* Use `az account list-locations` to enumerate region names; then validate service availability in each region with Microsoft documentation (or the Azure Portal).

---

3. **What is the difference between IaaS, PaaS, and SaaS in Azure?**

* **IaaS (Infrastructure as a Service)** — the cloud provider supplies raw compute, storage, networking; you manage OS, middleware, and apps. Example: Azure Virtual Machines, Azure Virtual Network. Use when you need full OS control, custom images, lift-and-shift.
  *Example:* `az vm create` to spin up a VM and manage updates yourself.

* **PaaS (Platform as a Service)** — Azure manages the platform (OS, runtime, scaling) and you deploy code or containers. Example: Azure App Service, Azure SQL Database, Azure Functions. Use when you want faster time to market and less infrastructure management.
  *Example:* `az webapp up` to deploy code to App Service; `az sql db create` for a managed database.

* **SaaS (Software as a Service)** — fully managed application delivered over the web (Microsoft 365, Dynamics 365). Use when you want end-user productivity services with no platform management.

**Tradeoffs**: control vs. operational overhead vs. speed of delivery. PaaS/SaaS reduce ops burden but can limit low-level customizations.

---

4. **Explain Azure Resource Manager (ARM) vs Classic deployment.**

* **Classic (Azure Service Management / ASM)**: older deployment model where resources were managed individually; limited resource grouping, no role-based access at resource scope, and fewer governance primitives. Classic is *deprecated* for most services.
* **Azure Resource Manager (ARM)**: current model — declarative resource model, resource groups, RBAC at scope levels (subscription, resource group, resource), tags, locks, templates (ARM templates, Bicep), and integration with policies and blueprints. ARM is the recommended and supported model for all modern deployments. ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/deployment-models?utm_source=chatgpt.com)][2])

**Why ARM matters**

* Deploy resources atomically by a template (idempotent).
* Group & manage resources as a unit (resource group).
* Use RBAC/policies/locks to enforce governance.
* Templates and IaC (ARM JSON / Bicep / Terraform) integrate with CI/CD.

**Example: minimal ARM (Bicep) storage account snippet**

```bicep
resource st 'Microsoft.Storage/storageAccounts@2021-09-01' = {
  name: 'mystorageacct${uniqueString(resourceGroup().id)}'
  location: resourceGroup().location
  sku: { name: 'Standard_LRS' }
  kind: 'StorageV2'
  properties: {
    allowBlobPublicAccess: false
  }
}
```

Deploy with:

```bash
az group create -n RG-demo -l eastus
az deployment group create -g RG-demo --template-file storage.bicep
```

---

5. **How do you design a highly available architecture in Azure?**

Start from objectives (RTO/RPO) and follow these steps:

1. **Define SLA/requirements** — acceptable downtime (RTO) and data loss (RPO).
2. **Design at each layer**:

   * *Edge/global traffic*: Azure Front Door or Traffic Manager for global failover/load balancing.
   * *Ingress/WAF*: Application Gateway with WAF (regional) in front of app cluster.
   * *Compute*: place VMs/VMSS across availability zones (or use zone-redundant services). Use multiple instances behind an Azure Load Balancer or App Gateway. For containers, use AKS with node pools across zones.
   * *State/data*: use managed databases with built-in HA and geo-replication (Azure SQL Managed Instance/SQL Database Failover Groups, Cosmos DB multi-region writes, storage replication options).
   * *Storage replication*: choose LRS/ZRS/GZRS/RA-GRS depending on durability and cross-region replication requirements.
   * *Networking*: hub-and-spoke for centralized connectivity, redundant VPN/ExpressRoute, and health probes for failover.
3. **Automation & infra as code** — deploy with ARM/Bicep/Terraform to ensure repeatability.
4. **Monitoring & alerting** — Azure Monitor, Application Insights, Log Analytics, autoscale rules.
5. **Backup & DR** — Azure Backup and Azure Site Recovery (for VMs) or database native backups + geo-replication.
6. **Test DR** — run failover drills and automated runbooks.

**Mini reference architecture** (multi-region):

* Global Front Door → load balancing to regional App Gateways → regional AKS / App Service clusters (zonal) → regional managed SQL with read replicas and cross-region failover.
* Monitor with Azure Monitor + runbooks to failover DNS/Front Door routing.

**Implementation bits (examples)**:

* Create zonal AKS:

```bash
az aks create -g RG-demo -n myAKS --node-count 3 --kubernetes-version 1.26.3 --zones 1 2 3 --enable-managed-identity --generate-ssh-keys
```

* Configure Azure SQL Failover Group (conceptual CLI):

```bash
# create primary db (on server1) and add secondary on server2 as failover group
az sql failover-group create --name fg1 --resource-group RG-demo --server server1 --partner-server server2 --failover-policy Automatic
```

(Use the appropriate `az sql` subcommands and versions for your target SQL SKU.)

---

6. **What is Azure Landing Zone?**

An **Azure Landing Zone** is a well-architected, enterprise-scale foundation for your cloud environment that applies cloud adoption patterns and governance across identity, management, networking, identity, security, and subscriptions. It’s the starting point for migrating and modernizing workloads at scale — providing a repeatable blueprint of policies, management groups, subscription structure, networking (hub-and-spoke), and identity integration. Implementation options include enterprise-scale landing zones (Microsoft Cloud Adoption Framework) implemented via IaC (Bicep / Terraform) or the portal. ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/?utm_source=chatgpt.com)][3])

**High-level steps to implement a landing zone**

1. Define organizational model (management groups, subscription strategy).
2. Establish identity (Entra ID design, PIM, conditional access).
3. Implement networking (hub-and-spoke, connectivity, DNS).
4. Baseline security (policies, Azure Defender, Key Vault).
5. Deploy monitoring/ops (Log Analytics, monitoring workspaces).
6. Automate with IaC (enterprise-scale landing zone repository / Bicep modules).

**Example CLI starters**

```bash
# create management groups (see Q8)
az account management-group create --name ContosoRoot
az account management-group create --name Platform --parent ContosoRoot
# assign a policy definition at a management-group scope (see Q9 for policy)
```

---

7. **Explain Azure Well-Architected Framework pillars.**

Azure’s Well-Architected Framework organizes guidance into five pillars to drive architecture quality: **Reliability**, **Security**, **Cost Optimization**, **Operational Excellence**, and **Performance Efficiency**. These pillars provide guidance, checks, and remediation actions to improve workloads. Use the framework to evaluate workloads, prioritize improvements, and adopt best practices. ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/well-architected/pillars?utm_source=chatgpt.com)][4])

**Short description of each**:

* **Reliability** — resilience to failures, recovery planning, redundancy patterns.
* **Security** — identity management, least privilege, encryption, threat protection.
* **Cost Optimization** — rightsizing, reserved instances, spending governance.
* **Operational Excellence** — monitoring, runbooks, change control, incident response.
* **Performance Efficiency** — scaling, appropriate service choices, caching, partitioning.

**Practical use**: run the Azure Well-Architected review, map recommendations to backlog items, and track improvements via Azure Advisor.

---

8. **What are Azure Management Groups and why are they important in large organizations?**

* **What**: Management Groups are a scope above subscriptions. They let you organize subscriptions into a hierarchy (trees) so you can apply governance uniformly via Azure Policy, role assignment, and Blueprints across many subscriptions.
* **Why important**:

  * Centralized governance: apply policies to a company division (management group) and have them inherit to all subscriptions beneath it.
  * Access scoping: RBAC role assignments at management group level scale access control.
  * Consistent baseline: enable consistent security, compliance, and cost controls across many teams/projects. ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/governance/management-groups/overview?utm_source=chatgpt.com)][5])

**Example CLI**

```bash
# create management group and add subscription
az account management-group create --name ContosoRoot --display-name "Contoso Root"
az account management-group create --name Platform --parent ContosoRoot
az account management-group subscription add --name Platform --subscription {SUBSCRIPTION_ID}
```

---

9. **Difference between Azure Policy and Azure RBAC?**

* **Azure RBAC (Role-Based Access Control)** controls *who* can perform *which actions* on *which resources*. Example: assign the `Contributor` role to a user on a resource group to allow create/update/delete operations. It is about authorization (permission to act). ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview?utm_source=chatgpt.com)][6])
* **Azure Policy** evaluates resource *properties* and enforces rules about *what* resources/configurations are allowed (regardless of who performed the action). Example: enforce allowed locations, deny creation of public IPs, require specific tags or disallow public blob access. Policy can audit, deny, or append properties. ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/governance/policy/overview?utm_source=chatgpt.com)][7])

**Concise difference**:

* RBAC = *who* can do *what* (authorization).
* Policy = *what* configuration is allowed (compliance/config enforcement).

**Examples**

* RBAC: `az role assignment create --assignee user@contoso.com --role "Reader" --scope /subscriptions/<id>/resourceGroups/RG-demo`
* Policy: assign built-in policy "Allowed locations" to restrict where resources can be created:

```bash
az policy assignment create --name "allowed-locations" --policy "/providers/Microsoft.Authorization/policyDefinitions/<id-of-allowed-locations>" --params '{"listOfAllowedLocations": {"value": ["eastus", "centralus"]}}' --scope /subscriptions/{subId}
```

---

10. **How do you secure Azure Storage Account against public access?**

Key controls and step-by-step:

1. **Disable public blob access**

   * CLI:

   ```bash
   az storage account update \
     --name mystorageacct \
     --resource-group RG-demo \
     --allow-blob-public-access false
   ```

   * Or in portal: Storage account → Security + networking → Data access → Disable “Allow public blob access”.
2. **Use Network rules / Firewall** — restrict the storage public endpoint to specific virtual networks and IP ranges:

```bash
az storage account network-rule add --resource-group RG-demo --account-name mystorageacct --subnet /subscriptions/{sub}/resourceGroups/RG-demo/providers/Microsoft.Network/virtualNetworks/myVnet/subnets/mySubnet
```

3. **Use Private Endpoint (Private Link)** — create a private endpoint so the PaaS service has a private IP in your VNet (no public access needed). Example in Q14 below.
4. **Enforce via Policy** — assign built-in policy definitions (e.g., Deny public blob access) at management group/subscription to prevent drift: `az policy assignment create ...` (see Q9).
5. **Use SAS & RBAC** — prefer Azure AD authentication for storage blobs/queues over shared keys; use short-lived SAS tokens when needed.
6. **Encryption & customer-managed keys** — use Microsoft-managed keys by default or store customer-managed keys in Key Vault (CMKs) for additional control.
7. **Monitoring & alerts** — enable Storage Analytics logging, Azure Monitor diagnostic settings and alerts for anomalous access.

**Microsoft guidance**: Azure Storage firewall and private endpoint features provide the recommended approach for restricting public access and reducing exposure. ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/storage/common/storage-network-security?utm_source=chatgpt.com)][8])

---

11. **When would you use Azure App Service vs Azure Kubernetes Service (AKS)?**

**Azure App Service (PaaS)** — use when:

* You need to host web apps, REST APIs, or mobile app back ends quickly with minimum infra management.
* You want built-in features: deployment slots, managed certificates, autoscale, authentication integration (Entra), and language runtimes supported out of the box.
* You have monolithic web apps or microservices where platform features are sufficient and you prefer lower ops overhead.

**AKS (Kubernetes)** — use when:

* You need orchestration for many services/microservices, custom networking, custom scheduling, complex CI/CD, or porting to Kubernetes for portability.
* You require fine-grained control over container runtime, custom admission controllers, multi-container pods, or advanced pod networking.
* You have many microservices, need multi-tenant isolation patterns, or want to use Kubernetes ecosystem tools (Istio, Prometheus, Helm).

**Decision checklist**

* Simplicity & faster time-to-market → App Service.
* Complex containerized workloads, multi-service orchestration or portability → AKS. ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/architecture/guide/technology-choices/compute-decision-tree?utm_source=chatgpt.com)][9])

**Sample quick deploys**

* App Service:

```bash
az appservice plan create -g RG-demo -n myPlan --sku S1
az webapp create -g RG-demo -p myPlan -n myWebApp --runtime "DOTNET:6.0"
```

* AKS:

```bash
az aks create -g RG-demo -n myAKS --node-count 3 --enable-managed-identity --generate-ssh-keys
```

---

12. **What is the role of Azure Blueprints in governance?**

Azure Blueprints package a set of governance artifacts (ARM templates, policy assignments, role assignments, resource groups) into a reusable package that you can assign to subscriptions. Blueprints make it easier to create governed environments consistently (e.g., dev, test, prod), track versions, and apply updates to the blueprint across subscriptions. They accelerate and standardize onboarding of new subscriptions to organizational baselines. ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/governance/blueprints/?utm_source=chatgpt.com)][10])

**Typical usage**

* Create a blueprint that includes: network baseline (hub), policies (allowed locations, storage public access denied), RBAC roles for platform team, and ARM templates to provision required resource groups. Assign the blueprint to new subscriptions.

---

13. **Explain hub-and-spoke vs mesh topology in Azure networking.**

* **Hub-and-Spoke**

  * Centralized hub (virtual network) contains shared services: network virtual appliances, VPN/ExpressRoute gateway, firewalls, DNS, etc. Spoke VNets peer with the hub — isolation for workloads, simplified routing, centralized security. Widely used and aligns with landing zone patterns. Good for teams that want separation between workload networks and centrally managed connectivity. ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/architecture/networking/architecture/hub-spoke?utm_source=chatgpt.com)][11])

* **Mesh (full or partial mesh)**

  * Every VNet connects to many others (peerings) — simpler pathing for service-to-service traffic without traversing a central hub. Mesh can be complex to manage at scale (N² peering relationships) and harder to centralize security. Use mesh when you need direct VNet-to-VNet connectivity and the scale is small, or for tightly coupled microservices.

**When to use**

* Enterprise / scale / centralized control → **Hub-and-Spoke** (recommended).
* Small deployments, low number of VNets, or when you need direct inter-VNet latency → **Mesh**.

**Implementation note**: Azure Virtual WAN can be a managed hub implementation for global connectivity.

---

14. **What are Private Endpoints, and how are they different from Service Endpoints?**

* **Service Endpoints** enable secure access to Azure services (for example, Storage, SQL) by extending your virtual network identity to the service endpoint — traffic to the service uses Azure’s backbone network, but the service still has a public endpoint and public IP; firewall rules on the service can permit traffic from your virtual network. Service endpoints do *not* assign a private IP to the service.
* **Private Endpoints (Private Link)** create a network interface in your VNet with a private IP that maps to a specific resource instance (for example, a specific Storage account or SQL server). Traffic does not traverse the public internet or use the public endpoint; it uses a private IP and the resource can be configured to disable public access entirely. Private Endpoints provide stronger isolation and are preferred for reducing public exposure. ([[Microsoft Learn](https://learn.microsoft.com/en-us/answers/questions/1638218/confusion-on-service-endpoint-and-private-endpoint?utm_source=chatgpt.com)][12])

**When to choose**

* Need stronger isolation and disallow public endpoint entirely → **Private Endpoint**.
* Need to route traffic across backbone but still rely on public endpoint with simpler setup → **Service Endpoint**.

**Example: create a private endpoint for a storage account**

```bash
# create private endpoint
az network private-endpoint create \
  --name pe-storage \
  --resource-group RG-demo \
  --vnet-name vnet1 \
  --subnet subnet1 \
  --private-connection-resource-id /subscriptions/{sub}/resourceGroups/RG-demo/providers/Microsoft.Storage/storageAccounts/mystorageacct \
  --group-ids blob \
  --connection-name mystorage-pe
# create private DNS zone and link to VNet (so hostname resolves to private IP)
az network private-dns zone create -g RG-demo -n "privatelink.blob.core.windows.net"
az network private-dns link vnet create -g RG-demo -n link-vnet1 -z "privatelink.blob.core.windows.net" -v vnet1 --registration-enabled false
```

---

15. **How do you handle multi-region deployment for a financial application with strict compliance?**

Designing for finance requires explicit attention to **data residency, auditability, encryption & key control, isolation, and proven DR**. Step-by-step approach:

1. **Understand legal/regulatory requirements**

   * Document where data must reside and whether cross-border replication is allowed. Use Azure Compliance and Data Residency docs to find regions/geographies that meet requirements. ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/compliance/?utm_source=chatgpt.com)][13])

2. **Select allowed regions / geographies**

   * Use an “allowed locations” Azure Policy at management-group scope to enforce which regions are allowed for resource creation. Example:

```bash
az policy assignment create --name "allowed-regions" --scope /providers/Microsoft.Management/managementGroups/ContosoRoot --policy "/providers/Microsoft.Authorization/policyDefinitions/<allowed-locations-id>" --params '{"listOfAllowedLocations":{"value":["northcentralus","eastus2eu"]}}'
```

(Adjust location list to the permitted geographies for compliance.)

3. **Data placement & replication strategy**

   * Prefer region-local redundancy (ZRS) and avoid cross-border replication unless authorized. For critical databases use Azure SQL Managed Instance with **Failover Groups** configured to a compliant partner region (if allowed). If regulations forbid cross-region copies, keep data region-bound and implement cross-region DR plans that align with legal constraints.
   * For blobs: choose `ZRS` for zone redundancy or `LRS` if replication outside region is not allowed; avoid `RA-GRS` if it replicates data outside allowed geography.

4. **Network isolation & Private Link**

   * Use Private Endpoints (Private Link) for all PaaS resources so traffic does not traverse public internet. Ensure ExpressRoute or secure VPN for on-prem connections.

5. **Key management & encryption**

   * Use **customer-managed keys (CMK)** in Azure Key Vault (or Managed HSM) located in allowed region(s). Control key access via RBAC and Key Vault policies; retain logs and enable purge protection / soft delete. Consider HSM-backed keys for extra assurance.

6. **Identity & least privilege**

   * Use Microsoft Entra ID and PIM for privileged accounts; conditional access policies and MFA for access. Keep identity data in compliant regions if required by law (check Entra data residency docs).

7. **Backups, DR & failover**

   * Implement tested DR:

     * For VMs: Azure Site Recovery with target region(s) that are compliant.
     * For DB: use geo-replication or transactional replication aligned to compliance policies.
     * Document and test RTO/RPO through runbooks and failover drills.
   * If regulatory rules restrict automatic replication, design manual failover procedures and ensure backups are stored in allowed geographies.

8. **Governance & automation**

   * Use Landing Zones, Blueprints, and Policy to enforce baseline configuration, audit logging, and versioned deployment. Automate environment creation so all deployments are compliant out of the box.

9. **Monitoring, auditing & evidence**

   * Enable diagnostic logs, activity logs, Azure Monitor, and send to a secure, immutable log store in an allowed geography. Maintain retention that meets regulatory requirements and automate evidence collection for audits.

10. **Operational procedures & third-party reviews**

    * Maintain runbooks, playbooks, and an incident response plan. Validate architecture with security and legal teams and consider third-party audits if required.

**Practical example decisions**

* Storage: `allowBlobPublicAccess=false`, Private Endpoint, prefer `ZRS` (within region) for durability.
* SQL: a primary in Region A with a failover group to Region B *only if* business/regulatory allows cross-region replication. Otherwise, implement asynchronous backup copy under manual control.
* Keys: Managed HSM in same region as data; rotate keys periodically and document retention.

---

## Final tips for interviews / design discussions

* Always start designs by clarifying *requirements* (RTO, RPO, SLA, data residency, throughput).
* Use diagrams (region/zonal placement, hub-and-spoke) and layer the design by *Ingress → Compute → Data → Networking → Security → Operations*.
* Mention concrete Azure services and why you picked them (Front Door vs Traffic Manager, AKS vs App Service, Private Link vs Service Endpoints).
* Show IaC artifacts (Bicep/Terraform/ARM) and a sample policy/blueprint when asked for implementation detail — it demonstrates you can turn design into repeatable code.

---

If you’d like, I can:

* produce a compact architecture diagram for a HA, compliant financial app (text diagram or Terraform/Bicep starter).
* provide full ARM/Bicep examples for: (a) storage account locked down with private endpoint + private DNS, (b) policy definition to deny public blob access, or (c) an enterprise-scale landing zone skeleton (management groups, policies, hub VNet).

Tell me which of those three you want first and I’ll produce the complete IaC + CLI steps.

[1]: https://learn.microsoft.com/en-us/azure/virtual-machines/availability?utm_source=chatgpt.com "Availability options for Azure Virtual Machines"
[2]: https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/deployment-models?utm_source=chatgpt.com "Resource Manager and classic deployment - Azure"
[3]: https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/?utm_source=chatgpt.com "What is an Azure landing zone? - Cloud Adoption Framework"
[4]: https://learn.microsoft.com/en-us/azure/well-architected/pillars?utm_source=chatgpt.com "Microsoft Azure Well-Architected Framework pillars"
[5]: https://learn.microsoft.com/en-us/azure/governance/management-groups/overview?utm_source=chatgpt.com "Azure management groups - Governance"
[6]: https://learn.microsoft.com/en-us/azure/role-based-access-control/overview?utm_source=chatgpt.com "What is Azure role-based access control (Azure RBAC)?"
[7]: https://learn.microsoft.com/en-us/azure/governance/policy/overview?utm_source=chatgpt.com "Overview of Azure Policy"
[8]: https://learn.microsoft.com/en-us/azure/storage/common/storage-network-security?utm_source=chatgpt.com "Azure Storage firewall rules | Microsoft Learn"
[9]: https://learn.microsoft.com/en-us/azure/architecture/guide/technology-choices/compute-decision-tree?utm_source=chatgpt.com "Choose an Azure Compute Service - Microsoft Learn"
[10]: https://learn.microsoft.com/en-us/azure/governance/blueprints/?utm_source=chatgpt.com "Azure Blueprints documentation"
[11]: https://learn.microsoft.com/en-us/azure/architecture/networking/architecture/hub-spoke?utm_source=chatgpt.com "Hub-spoke network topology in Azure"
[12]: https://learn.microsoft.com/en-us/answers/questions/1638218/confusion-on-service-endpoint-and-private-endpoint?utm_source=chatgpt.com "Confusion on service endpoint and private endpoint."
[13]: https://learn.microsoft.com/en-us/azure/compliance/?utm_source=chatgpt.com "Azure compliance documentation"