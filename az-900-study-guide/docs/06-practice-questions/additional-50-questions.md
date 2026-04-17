# 📝 Additional Practice Questions (50 Questions)

These questions target common weak spots, subtle distinctions, and scenario-based reasoning.

---

### Questions 1–10: Cloud Concepts Deep Cuts

**1. A company pays a fixed monthly fee for a SaaS application regardless of how many employees use it. Is this consumption-based pricing?**
- A) Yes — all cloud pricing is consumption-based
- B) No — this is subscription-based, not consumption-based
- C) Yes — monthly payments are always OpEx
- D) No — this is CapEx

<details><summary>Answer</summary>B — Consumption-based means paying per use. A fixed monthly fee regardless of usage is subscription-based. Both are OpEx, but only per-use pricing is "consumption-based."</details>

---

**2. An organization runs a private cloud hosted by a third-party provider. This is NOT considered a private cloud because it's off-premises. True or false?**

<details><summary>Answer</summary>False — A private cloud is defined by being dedicated to a single organization, not by its physical location. It can be hosted on-premises or by a third party.</details>

---

**3. Which TWO responsibilities are ALWAYS the cloud provider's, regardless of service model? (Select two)**
- A) Data encryption
- B) Physical network
- C) Account management
- D) Physical datacenter
- E) Application patching

<details><summary>Answer</summary>B and D — Physical network and physical datacenter are always the provider's responsibility.</details>

---

**4. A company uses Azure VMs (IaaS). Who is responsible for patching the operating system?**
- A) Microsoft
- B) The customer
- C) Shared equally
- D) It depends on the VM size

<details><summary>Answer</summary>B — In IaaS, the customer manages the OS, including patches and updates.</details>

---

**5. Which cloud benefit is BEST described as "the system automatically adds VMs when traffic increases and removes them when traffic decreases"?**
- A) High availability
- B) Scalability
- C) Elasticity
- D) Reliability

<details><summary>Answer</summary>C — Elasticity is specifically the automatic scaling of resources in response to demand. Scalability is the capability; elasticity is the automation.</details>

---

**6. An application requires 99.95% uptime. How much downtime per year does this allow?**
- A) About 52 minutes
- B) About 4.4 hours
- C) About 8.7 hours
- D) About 3.65 days

<details><summary>Answer</summary>B — 99.95% uptime allows approximately 4.38 hours of downtime per year.</details>

---

**7. An application uses three services: Service A (99.9%), Service B (99.99%), and Service C (99.9%). All three must be running. What is the composite SLA?**
- A) 99.99%
- B) 99.9%
- C) 99.79%
- D) 99.89%

<details><summary>Answer</summary>C — Composite SLA = 0.999 × 0.9999 × 0.999 = 0.99790 ≈ 99.79%</details>

---

**8. Which statement about serverless computing is TRUE?**
- A) There are no servers involved at all
- B) The customer selects and manages the server size
- C) The customer pays even when no code is executing
- D) The customer pays per execution and execution time

<details><summary>Answer</summary>D — Serverless = pay per execution. Servers exist but are invisible to the customer. Zero cost when idle.</details>

---

**9. "Management OF the cloud" refers to:**
- A) Using the Azure portal and CLI
- B) Auto-scaling, monitoring, and template-based deployment
- C) Physical datacenter management
- D) Choosing between IaaS and PaaS

<details><summary>Answer</summary>B — Management "of" the cloud = how you manage your resources (auto-scaling, alerts, templates). Management "in" the cloud = the tools you use to interact (portal, CLI, APIs).</details>

---

**10. A company wants to move a legacy application to Azure with minimal code changes. The app requires full OS access. Which service model?**
- A) SaaS
- B) PaaS
- C) IaaS
- D) Serverless

<details><summary>Answer</summary>C — IaaS provides full OS control, ideal for lift-and-shift migration of legacy applications.</details>

---

### Questions 11–25: Azure Services — Tricky Distinctions

**11. A resource group is located in the West US region. Can it contain a VM located in East US?**
- A) No — all resources must be in the same region as the group
- B) Yes — the group's region is for metadata only; resources can be anywhere
- C) Only if VNet peering is configured
- D) Only with a management group

<details><summary>Answer</summary>B — The resource group's region stores metadata. Resources inside can be in any region.</details>

---

**12. You delete a subscription. What happens to all the resource groups and resources within it?**
- A) They are moved to the default subscription
- B) They are archived for 90 days
- C) They are all deleted
- D) They remain as orphan resources

<details><summary>Answer</summary>C — Deleting a subscription deletes all contained resource groups and resources.</details>

---

**13. What is the primary purpose of availability sets in Azure?**
- A) Auto-scaling VMs based on demand
- B) Protecting VMs from datacenter-level failure
- C) Distributing VMs across fault domains and update domains within a datacenter
- D) Connecting VMs across regions

<details><summary>Answer</summary>C — Availability sets spread VMs across fault domains (rack-level) and update domains (maintenance-level) within a datacenter. For datacenter-level protection, use availability zones.</details>

---

**14. Which statement about ExpressRoute is INCORRECT?**
- A) It uses a private dedicated connection
- B) It provides higher bandwidth than VPN Gateway
- C) Traffic is encrypted by default
- D) It does not travel over the public internet

<details><summary>Answer</summary>C — ExpressRoute is NOT encrypted by default. The other statements are correct.</details>

---

**15. A company needs to access Azure Blob Storage from within their VNet without exposing it to the internet. What should they use?**
- A) VPN Gateway
- B) Public endpoint
- C) Private endpoint
- D) VNet peering

<details><summary>Answer</summary>C — A private endpoint brings the storage service into the VNet via a private IP address.</details>

---

**16. Which storage redundancy option provides read access to data in the secondary region at all times (not just during failover)?**
- A) GRS
- B) RA-GRS
- C) ZRS
- D) LRS

<details><summary>Answer</summary>B — RA-GRS (Read-Access Geo-Redundant Storage) allows read access to the secondary region at all times. Standard GRS only allows access during failover.</details>

---

**17. You need to copy 5 TB of data from an on-premises file server to Azure Blob Storage using a script. Which tool is most appropriate?**
- A) Azure Storage Explorer
- B) Azure File Sync
- C) AzCopy
- D) Azure Data Box

<details><summary>Answer</summary>C — AzCopy is a command-line tool ideal for scripted bulk data transfers over the network. Data Box would be for much larger transfers with limited bandwidth.</details>

---

**18. Which of the following is NOT a feature of Microsoft Entra ID?**
- A) Single sign-on (SSO)
- B) Multi-factor authentication
- C) Group Policy Objects (GPOs)
- D) Conditional Access

<details><summary>Answer</summary>C — GPOs are a feature of on-premises Active Directory Domain Services, not Entra ID. Entra ID uses Conditional Access and Azure Policy instead.</details>

---

**19. A Contributor RBAC role is assigned at the subscription level. Which resources can the user manage?**
- A) Only resources in the default resource group
- B) All resources in all resource groups within that subscription
- C) Only resources explicitly listed in the role assignment
- D) Resources across all subscriptions

<details><summary>Answer</summary>B — RBAC assignments inherit downward. A Contributor role at the subscription level applies to all resource groups and resources within it.</details>

---

**20. Which defense-in-depth layer does Network Security Groups (NSGs) belong to?**
- A) Perimeter
- B) Network
- C) Compute
- D) Identity & Access

<details><summary>Answer</summary>B — NSGs filter traffic at the network layer. The perimeter layer includes Azure Firewall and DDoS Protection.</details>

---

**21. A company uses Azure VMs (IaaS) and Azure App Service (PaaS). For which service is the company responsible for OS patching?**
- A) Both
- B) Azure VMs only
- C) Azure App Service only
- D) Neither

<details><summary>Answer</summary>B — In IaaS (VMs), the customer patches the OS. In PaaS (App Service), Microsoft handles OS patching.</details>

---

**22. What is the maximum number of tags you can apply to a single Azure resource?**
- A) 10
- B) 25
- C) 50
- D) Unlimited

<details><summary>Answer</summary>C — Each Azure resource can have a maximum of 50 tag name-value pairs.</details>

---

**23. Microsoft Defender for Cloud can monitor security across Azure, on-premises, AND other clouds (AWS, GCP). True or false?**

<details><summary>Answer</summary>True — Defender for Cloud supports multi-cloud security posture management.</details>

---

**24. Which authentication method uses a physical USB or NFC device?**
- A) MFA via SMS
- B) Windows Hello
- C) FIDO2 security keys
- D) Microsoft Authenticator app

<details><summary>Answer</summary>C — FIDO2 security keys are physical hardware devices (USB or NFC) for passwordless authentication.</details>

---

**25. Azure Container Instances (ACI) is best for which scenario?**
- A) Running a complex microservices architecture with 50 containers
- B) Running a quick, single-container task without orchestration
- C) Managing persistent VM workloads
- D) Hosting a traditional web application with a database

<details><summary>Answer</summary>B — ACI is the simplest way to run a container in Azure — no orchestration overhead. For complex multi-container workloads, use AKS.</details>

---

### Questions 26–40: Governance & Management — Precision Questions

**26. An Azure Policy with a "deny" effect is applied to a subscription. A user with Owner permissions tries to create a resource that violates the policy. What happens?**
- A) The resource is created because Owner overrides Policy
- B) The resource creation is denied
- C) The resource is created but flagged as non-compliant
- D) The policy is automatically removed

<details><summary>Answer</summary>B — Azure Policy with deny effect blocks non-compliant resource creation regardless of RBAC role.</details>

---

**27. What is the difference between a policy definition and a policy initiative?**
- A) They are the same thing
- B) A definition is a single rule; an initiative is a collection of related definitions
- C) An initiative is a single rule; a definition is a collection
- D) Definitions are for compliance; initiatives are for cost

<details><summary>Answer</summary>B — A policy definition is one rule. An initiative groups multiple related policy definitions together.</details>

---

**28. A Delete lock is applied to a resource group. Can you add new resources to the group?**
- A) Yes — Delete locks only prevent deletion
- B) No — all modifications are blocked
- C) Only if you have Owner permissions
- D) Only through ARM templates

<details><summary>Answer</summary>A — Delete (CanNotDelete) locks prevent deletion but allow reading and modification, including adding new resources.</details>

---

**29. A ReadOnly lock is placed on a storage account. Which action is still possible?**
- A) Changing the storage account's replication settings
- B) Deleting the storage account
- C) Reading data (blobs) from the storage account
- D) Renaming the storage account

<details><summary>Answer</summary>C — ReadOnly locks apply to the management plane (configuration). Data plane operations (reading/writing blobs) are not affected.</details>

---

**30. Which tool should you use if you manage servers in Azure, AWS, and on-premises and want a single control plane?**
- A) Azure Migrate
- B) Azure Arc
- C) Azure DevOps
- D) Azure Advisor

<details><summary>Answer</summary>B — Azure Arc extends Azure management and governance to non-Azure resources across clouds and on-prem.</details>

---

**31. ARM templates are idempotent. What does this mean?**
- A) They can only be run once
- B) Running the same template multiple times produces the same result without creating duplicates
- C) They delete existing resources before recreating them
- D) They require manual approval before each deployment

<details><summary>Answer</summary>B — Idempotent means the same input always produces the same output. Redeploying an ARM template won't create duplicate resources.</details>

---

**32. Which Azure management tool uses Verb-Noun syntax like `New-AzVM`?**
- A) Azure CLI
- B) Azure PowerShell
- C) Azure Cloud Shell
- D) ARM templates

<details><summary>Answer</summary>B — Azure PowerShell uses Verb-Noun syntax. Azure CLI uses `az` commands with bash-style syntax.</details>

---

**33. Azure Cloud Shell requires which Azure service for persistent file storage?**
- A) Azure Blob Storage
- B) Azure Files (file share)
- C) Azure Disk Storage
- D) Azure Queue Storage

<details><summary>Answer</summary>B — Cloud Shell persists files in an Azure Files share.</details>

---

**34. Microsoft Purview is primarily used for:**
- A) Monitoring VM performance
- B) Data governance, classification, and compliance
- C) Managing Azure costs
- D) Deploying ARM templates

<details><summary>Answer</summary>B — Purview is a unified data governance solution for discovering, classifying, and managing data across your estate.</details>

---

**35. Which of the following is NOT one of Azure Advisor's recommendation categories?**
- A) Reliability
- B) Networking
- C) Cost
- D) Operational Excellence

<details><summary>Answer</summary>B — Advisor's five categories are Reliability, Security, Performance, Cost, and Operational Excellence. "Networking" is not a category.</details>

---

**36. Azure Service Health shows that Azure SQL is experiencing an outage in East US. Your SQL database is in West Europe. Are you affected?**
- A) Yes — all Azure SQL customers are affected
- B) No — Service Health is personalized to your regions
- C) Yes — outages always affect all regions
- D) It depends on VNet peering

<details><summary>Answer</summary>B — Service Health shows issues for the services and regions YOU are using. An outage in East US doesn't affect West Europe.</details>

---

**37. An alert rule fires when CPU exceeds 90% for 5 minutes. The alert sends an email and triggers a Logic App. What defines the email + Logic App action?**
- A) Alert rule
- B) Action group
- C) Log Analytics query
- D) Azure Policy

<details><summary>Answer</summary>B — An action group defines what happens when an alert fires (email, SMS, webhook, Logic App, etc.).</details>

---

**38. Application Insights is BEST described as:**
- A) A tool for monitoring Azure infrastructure metrics
- B) An APM tool for monitoring live application performance and user behavior
- C) A cost optimization tool
- D) A security posture management tool

<details><summary>Answer</summary>B — Application Insights is Application Performance Management (APM) — it monitors request rates, failures, dependencies, and user sessions in live applications.</details>

---

**39. Log Analytics queries are written in which language?**
- A) SQL
- B) Python
- C) KQL (Kusto Query Language)
- D) PowerShell

<details><summary>Answer</summary>C — Log Analytics uses KQL.</details>

---

**40. What is the key difference between Azure Monitor and Azure Advisor?**
- A) Monitor gives recommendations; Advisor collects data
- B) Monitor collects data and triggers alerts; Advisor provides optimization recommendations
- C) They are the same service
- D) Monitor is free; Advisor is paid

<details><summary>Answer</summary>B — Monitor = data collection, metrics, logs, alerts. Advisor = personalized recommendations across 5 categories. Both are free at the basic level.</details>

---

### Questions 41–50: Scenario Curveballs

**41. A startup with zero infrastructure wants to build a mobile app backend with a database. They have no IT staff and need to launch in 2 weeks. What compute model should they use?**
- A) IaaS — deploy VMs and install everything
- B) PaaS — use Azure App Service and Azure SQL Database
- C) Buy physical servers and co-locate them
- D) SaaS — subscribe to a pre-built app

<details><summary>Answer</summary>B — PaaS lets them focus on code, not infrastructure. App Service + Azure SQL DB = no servers to manage, fastest path to launch.</details>

---

**42. A government agency must keep all data within the US and requires special compliance certifications. Which Azure offering should they use?**
- A) Standard Azure (East US region)
- B) Azure Government
- C) Azure China
- D) A private cloud only

<details><summary>Answer</summary>B — Azure Government is a sovereign cloud for US government agencies with special compliance certifications (FedRAMP, DoD, etc.).</details>

---

**43. A company has both a Dev subscription and a Prod subscription. They want to apply the same set of five Azure policies to both. What is the most efficient approach?**
- A) Apply each policy to each subscription individually (10 assignments)
- B) Create a policy initiative and assign it to a management group containing both subscriptions
- C) Use tags to group the subscriptions
- D) Use Azure Advisor

<details><summary>Answer</summary>B — Group the 5 policies into an initiative, then assign the initiative to a management group above both subscriptions. Policies inherit downward.</details>

---

**44. An e-commerce company stores product images in Blob Storage. Images from the last 30 days are accessed frequently. Older images are accessed about once a month. Images older than 1 year are needed only for legal compliance and accessed maybe once a year. What tier strategy minimizes cost?**
- A) Keep everything in Hot tier
- B) Hot for <30 days, Cool for 30 days–1 year, Archive for >1 year
- C) Archive everything from day one
- D) Cool for all images

<details><summary>Answer</summary>B — Lifecycle management: Hot for frequently accessed recent images, Cool for infrequent monthly access, Archive for long-term compliance data.</details>

---

**45. Two developers need different levels of access to the same resource group. Developer A needs full management. Developer B needs view-only access. How should this be configured?**
- A) Assign Owner to both and restrict Developer B verbally
- B) Assign Contributor to Developer A and Reader to Developer B
- C) Create two resource groups
- D) Use Azure Policy to restrict Developer B

<details><summary>Answer</summary>B — RBAC allows different roles at the same scope. Contributor gives full management (no role assignment), Reader gives view-only.</details>

---

**46. A company's web app crashes. The developer checks Application Insights and sees that a dependent API has a 5-second response time (normally 200ms). What Application Insights feature revealed this?**
- A) Availability tests
- B) User session tracking
- C) Dependency tracking
- D) Smart detection

<details><summary>Answer</summary>C — Dependency tracking monitors the performance of external calls (APIs, databases) your application makes.</details>

---

**47. An organization wants to see a percentage score representing how secure their Azure environment is, with actionable steps to improve it. Which tool provides this?**
- A) Azure Advisor (Security category)
- B) Microsoft Defender for Cloud (Secure Score)
- C) Azure Monitor
- D) Azure Policy compliance dashboard

<details><summary>Answer</summary>B — Defender for Cloud provides the Secure Score — a percentage with specific recommendations to improve. While Advisor also has security recommendations, the "Secure Score" concept is specific to Defender.</details>

---

**48. A company deploys a VM in East US with LRS storage. A fire destroys the datacenter. Is their data safe?**
- A) Yes — LRS always survives datacenter loss
- B) No — LRS stores all 3 copies in the same datacenter
- C) Yes — Azure automatically replicates to a paired region
- D) It depends on the VM size

<details><summary>Answer</summary>B — LRS stores 3 copies in a single datacenter. If the datacenter is destroyed, all copies are lost. ZRS, GRS, or GZRS would protect against this.</details>

---

**49. Which of the following can Azure Arc NOT do?**
- A) Manage on-premises servers with Azure tools
- B) Apply Azure Policy to AWS resources
- C) Purchase domain names for on-premises servers
- D) Manage Kubernetes clusters running outside Azure

<details><summary>Answer</summary>C — Azure Arc extends Azure management (Policy, RBAC, monitoring) to non-Azure resources, but it has nothing to do with purchasing domain names.</details>

---

**50. A company uses VPN Gateway for Site-to-Site connectivity. Their security team is concerned about data in transit. Should they be?**
- A) Yes — VPN Gateway does not encrypt traffic
- B) No — VPN Gateway encrypts traffic using IPsec by default
- C) Only if they chose the Basic SKU
- D) Only for Point-to-Site connections

<details><summary>Answer</summary>B — VPN Gateway encrypts all traffic using IPsec/IKE by default. This is one of its key features (unlike ExpressRoute, which does not encrypt by default).</details>

---

## Score Yourself

| Score | Assessment |
|:-----:|-----------|
| 45–50 | Exam ready — go schedule it |
| 38–44 | Strong — review the ones you missed |
| 30–37 | Getting there — focus on weak domains |
| Below 30 | More study needed — revisit the core materials |

---

[Back to Study Plan →](../00-study-plan/study-roadmap.md)
