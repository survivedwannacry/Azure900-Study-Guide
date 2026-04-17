# 🗂️ AZ-900 Flashcards

Use these for quick self-testing. Cover the answer and try to recall before revealing.

---

## Cloud Concepts

**Q: What is the consumption-based model?**
<details><summary>A</summary>Pay only for the cloud resources you actually use (OpEx, not CapEx).</details>

**Q: What is CapEx?**
<details><summary>A</summary>Capital Expenditure — upfront spending on physical infrastructure (buying servers, building data centers).</details>

**Q: What is OpEx?**
<details><summary>A</summary>Operational Expenditure — ongoing spending on services as you use them (monthly Azure bills).</details>

**Q: Name the three cloud models.**
<details><summary>A</summary>Public, Private, Hybrid.</details>

**Q: What is hybrid cloud?**
<details><summary>A</summary>A combination of public and private cloud, allowing data and apps to move between them.</details>

**Q: Scalability vs. Elasticity?**
<details><summary>A</summary>Scalability = the ability to scale. Elasticity = automatic scaling in response to demand.</details>

**Q: Vertical scaling vs. Horizontal scaling?**
<details><summary>A</summary>Vertical = add more power to one resource (scale up). Horizontal = add more instances (scale out).</details>

**Q: What is always the customer's responsibility in the shared responsibility model?**
<details><summary>A</summary>Data, accounts/identities, and endpoint devices — regardless of service type.</details>

**Q: IaaS example in Azure?**
<details><summary>A</summary>Azure Virtual Machines.</details>

**Q: PaaS example in Azure?**
<details><summary>A</summary>Azure App Service, Azure SQL Database.</details>

**Q: SaaS example?**
<details><summary>A</summary>Microsoft 365 (Word, Excel, Teams, Outlook).</details>

**Q: What does serverless mean?**
<details><summary>A</summary>You write code that runs in response to events. No server management. Pay per execution. Zero idle cost. (Servers still exist — you just don't manage them.)</details>

---

## Azure Architecture & Services

**Q: What is an Azure region?**
<details><summary>A</summary>A geographic area containing one or more datacenters connected by a low-latency network.</details>

**Q: What is an availability zone?**
<details><summary>A</summary>A physically separate datacenter within an Azure region (minimum 3 per region when supported).</details>

**Q: What is a region pair?**
<details><summary>A</summary>Two Azure regions within the same geography, 300+ miles apart, paired for disaster recovery.</details>

**Q: Name the two sovereign regions.**
<details><summary>A</summary>Azure Government (US) and Azure China (operated by 21Vianet).</details>

**Q: What is the Azure hierarchy (top to bottom)?**
<details><summary>A</summary>Management Group → Subscription → Resource Group → Resource.</details>

**Q: What happens when you delete a resource group?**
<details><summary>A</summary>All resources inside it are also deleted.</details>

**Q: Do tags inherit from resource groups to resources?**
<details><summary>A</summary>No. Tags do NOT inherit.</details>

**Q: VM Scale Sets vs. Availability Sets?**
<details><summary>A</summary>Scale Sets = auto-scaling identical VMs. Availability Sets = protect VMs across fault/update domains (no auto-scale).</details>

**Q: What is Azure Virtual Desktop?**
<details><summary>A</summary>Cloud-based desktop with multi-session Windows 10/11 support.</details>

**Q: Is VNet peering transitive?**
<details><summary>A</summary>No. A↔B + B↔C does NOT mean A↔C.</details>

**Q: VPN Gateway vs. ExpressRoute?**
<details><summary>A</summary>VPN Gateway = encrypted, over the internet. ExpressRoute = private, dedicated, NOT encrypted by default.</details>

**Q: What are the four storage access tiers?**
<details><summary>A</summary>Hot, Cool (30 days min), Cold (90 days min), Archive (180 days min, offline).</details>

**Q: What does LRS stand for and what does it provide?**
<details><summary>A</summary>Locally Redundant Storage — 3 copies in one datacenter.</details>

**Q: What does GZRS provide?**
<details><summary>A</summary>6 copies: 3 across availability zones (ZRS) + 3 in a paired region (LRS).</details>

**Q: AzCopy vs. Storage Explorer vs. Azure File Sync?**
<details><summary>A</summary>AzCopy = CLI for bulk transfers. Storage Explorer = GUI for management. File Sync = continuous sync between on-prem and Azure.</details>

**Q: Azure Migrate vs. Azure Data Box?**
<details><summary>A</summary>Migrate = online migration of servers/apps. Data Box = offline physical device for bulk data.</details>

**Q: What is Entra ID?**
<details><summary>A</summary>Azure's cloud-based identity and access management service (authentication + authorization + SSO).</details>

**Q: Name the three Zero Trust principles.**
<details><summary>A</summary>Verify explicitly, use least privilege access, assume breach.</details>

**Q: RBAC roles — Owner vs. Contributor vs. Reader?**
<details><summary>A</summary>Owner = full access + can assign roles. Contributor = full access, can't assign roles. Reader = view only.</details>

**Q: What is Conditional Access?**
<details><summary>A</summary>Entra ID if-then policies that make access decisions based on signals (location, device, risk).</details>

**Q: What does Microsoft Defender for Cloud provide?**
<details><summary>A</summary>Security posture management (Secure Score), recommendations, and threat protection across Azure, on-prem, and multi-cloud.</details>

---

## Management & Governance

**Q: Pricing Calculator vs. TCO Calculator?**
<details><summary>A</summary>Pricing Calculator = estimate future Azure costs. TCO Calculator = compare on-prem vs. Azure costs.</details>

**Q: What is Azure Policy?**
<details><summary>A</summary>A service that enforces organizational rules on resources (deny, audit, modify non-compliant resources).</details>

**Q: What is a Policy Initiative?**
<details><summary>A</summary>A collection of related policy definitions grouped together for easier assignment.</details>

**Q: Resource lock types?**
<details><summary>A</summary>Delete (CanNotDelete) = can modify, can't delete. ReadOnly = can view only, no changes or deletion.</details>

**Q: What is Azure Arc?**
<details><summary>A</summary>Extends Azure management to non-Azure resources (on-prem, AWS, GCP).</details>

**Q: ARM templates — what format and key properties?**
<details><summary>A</summary>JSON format. Declarative (define what, not how). Idempotent (same result every time). Validated before deployment.</details>

**Q: What query language does Log Analytics use?**
<details><summary>A</summary>KQL (Kusto Query Language).</details>

**Q: Azure Advisor's five recommendation categories?**
<details><summary>A</summary>Reliability, Security, Performance, Cost, Operational Excellence.</details>

**Q: Azure Service Health — three levels?**
<details><summary>A</summary>Azure Status (global) → Service Health (your services) → Resource Health (your specific resources).</details>

**Q: What is Application Insights?**
<details><summary>A</summary>An APM feature of Azure Monitor that monitors live application performance, failures, and user behavior.</details>

**Q: Is inbound (ingress) data to Azure free?**
<details><summary>A</summary>Generally yes. Outbound (egress) data costs money.</details>

---

## Additional Cards — Subtle Distinctions

**Q: Can a private cloud be hosted off-premises?**
<details><summary>A</summary>Yes. A private cloud is defined by being dedicated to one organization — not by its physical location.</details>

**Q: What does "idempotent" mean for ARM templates?**
<details><summary>A</summary>Running the same template multiple times produces the same result without creating duplicate resources.</details>

**Q: What's the difference between a policy definition and a policy initiative?**
<details><summary>A</summary>A definition is a single rule. An initiative is a collection of related definitions grouped together.</details>

**Q: ReadOnly lock on a storage account — can you still upload blobs?**
<details><summary>A</summary>Yes. ReadOnly locks affect the management plane (configuration), not the data plane (reading/writing data).</details>

**Q: What protocol does Entra ID use? What about on-prem AD DS?**
<details><summary>A</summary>Entra ID: OAuth, OIDC, SAML. On-prem AD DS: Kerberos, NTLM, LDAP.</details>

**Q: What's the difference between Azure Status and Service Health?**
<details><summary>A</summary>Azure Status = global public dashboard (all services, all regions). Service Health = personalized to your subscriptions and regions.</details>

**Q: RA-GRS vs. GRS — what's the "RA" for?**
<details><summary>A</summary>Read Access. RA-GRS lets you read from the secondary region at all times, not just during failover.</details>

**Q: Composite SLA formula?**
<details><summary>A</summary>Multiply individual SLAs: 99.9% × 99.9% = 99.8%. Always lower than any single SLA.</details>

**Q: Do preview services have SLAs?**
<details><summary>A</summary>No. Preview services typically have no SLA guarantee.</details>

**Q: What is Azure Cloud Shell?**
<details><summary>A</summary>A browser-based CLI environment in the Azure portal supporting Bash and PowerShell. Needs an Azure Files share for storage.</details>

**Q: What happens if you delete a subscription?**
<details><summary>A</summary>All resource groups and resources within it are deleted.</details>

**Q: Name the three VPN Gateway connection types.**
<details><summary>A</summary>Site-to-Site (on-prem ↔ Azure), Point-to-Site (single device ↔ Azure), VNet-to-VNet (Azure ↔ Azure).</details>

**Q: B2B vs. B2C external identities?**
<details><summary>A</summary>B2B = invite partners/vendors into your Entra ID tenant. B2C = let customers sign in with their own identity (Google, Facebook).</details>

**Q: What does Azure Arc do?**
<details><summary>A</summary>Extends Azure management (Policy, RBAC, monitoring) to non-Azure resources: on-prem servers, other clouds, Kubernetes clusters.</details>

**Q: Default fault domains and update domains in an availability set?**
<details><summary>A</summary>Up to 3 fault domains and up to 20 update domains.</details>

**Q: What is Microsoft Purview?**
<details><summary>A</summary>A unified data governance solution for discovering, classifying, and managing data across your estate (Azure, on-prem, multi-cloud).</details>

**Q: What makes Azure Virtual Desktop unique compared to regular VMs?**
<details><summary>A</summary>AVD supports multi-session Windows 10/11 Enterprise — multiple users share one VM. Regular VMs are single-session.</details>

**Q: Azure Policy with "deny" effect — can an Owner override it?**
<details><summary>A</summary>No. Azure Policy deny blocks non-compliant resources regardless of RBAC role.</details>

**Q: Maximum tags per Azure resource?**
<details><summary>A</summary>50 tag name-value pairs.</details>

---

[Back to Study Plan →](docs/00-study-plan/study-roadmap.md)
