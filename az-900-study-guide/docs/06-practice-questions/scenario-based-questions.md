# 📝 Scenario-Based Questions

These questions mirror the real AZ-900 exam format: "A company needs X, what should they use?"

---

### Scenario 1
**Contoso is a healthcare company that must keep patient records on-premises due to HIPAA regulations. However, they want to use Azure for their public-facing marketing website. Which cloud deployment model should Contoso use?**
- A) Public cloud only
- B) Private cloud only
- C) Hybrid cloud
- D) Multi-cloud

<details><summary>Answer</summary>C — Hybrid cloud: patient data stays in a private environment while the marketing website runs in the public cloud.</details>

---

### Scenario 2
**Fabrikam is a startup with no IT infrastructure. They want to build a web application as quickly as possible without managing servers or operating systems. They want to deploy code and have it run. Which service should they use?**
- A) Azure Virtual Machines
- B) Azure App Service
- C) Azure Virtual Desktop
- D) Azure Data Box

<details><summary>Answer</summary>B — Azure App Service is PaaS: deploy code without managing VMs or the OS.</details>

---

### Scenario 3
**A retail company experiences 10x traffic on Black Friday. They need their application to automatically add server capacity during the spike and remove it afterward. Which Azure feature should they use?**
- A) Availability Sets
- B) VM Scale Sets
- C) Resource locks
- D) Azure Advisor

<details><summary>Answer</summary>B — VM Scale Sets automatically add and remove VM instances based on demand (auto-scaling).</details>

---

### Scenario 4
**A financial services company needs to connect their on-premises datacenter to Azure. The connection must be private (not over the internet) and support high throughput for large data transfers. What should they use?**
- A) VPN Gateway (Site-to-Site)
- B) VNet Peering
- C) ExpressRoute
- D) Azure DNS

<details><summary>Answer</summary>C — ExpressRoute provides a private, dedicated connection with high bandwidth (up to 100 Gbps).</details>

---

### Scenario 5
**An organization has 500 TB of archival data on physical hard drives. Their internet connection is too slow to transfer this data to Azure in a reasonable time. What solution should they use?**
- A) AzCopy
- B) Azure File Sync
- C) Azure Data Box Heavy
- D) Azure Migrate

<details><summary>Answer</summary>C — Data Box Heavy supports up to 1 PB of offline transfer via a physical device shipped to Microsoft.</details>

---

### Scenario 6
**A company's security team wants to enforce a rule that all new virtual machines must be created in the West Europe region only. Non-compliant VMs should be automatically blocked. Which tool should they use?**
- A) Resource locks
- B) Azure Policy (with deny effect)
- C) Azure Advisor
- D) RBAC

<details><summary>Answer</summary>B — Azure Policy with a "deny" effect prevents creation of resources outside the allowed locations.</details>

---

### Scenario 7
**An admin needs to give a new team member the ability to view all Azure resources in a subscription but not make any changes. Which RBAC role should they assign?**
- A) Owner
- B) Contributor
- C) Reader
- D) User Access Administrator

<details><summary>Answer</summary>C — Reader role grants view-only access to all resources.</details>

---

### Scenario 8
**A company stores log files that are written to frequently but rarely read after 7 days. After 30 days, the logs are only needed for compliance and might be accessed once a year. Which storage strategy is most cost-effective?**
- A) Keep all logs in the Hot tier
- B) Use Hot tier for the first 30 days, then move to Archive
- C) Use Cool tier for everything
- D) Use the Archive tier from the start

<details><summary>Answer</summary>B — Hot for active access, then transition to Archive for long-term, rarely accessed compliance data. (Lifecycle management policies can automate this.)</details>

---

### Scenario 9
**A global company wants to apply the same Azure Policy across all departments, each of which has its own subscription. What should they use to apply the policy once and have it cover all subscriptions?**
- A) Apply the policy to each resource group individually
- B) Use a management group
- C) Use resource tags
- D) Use Azure Advisor

<details><summary>Answer</summary>B — Management groups sit above subscriptions and allow governance (policies, RBAC) to cascade to all subscriptions below.</details>

---

### Scenario 10
**A company's CTO wants to understand how much they would save by migrating their on-premises servers to Azure. Which tool should they use?**
- A) Azure Pricing Calculator
- B) Azure Cost Management
- C) TCO Calculator
- D) Azure Advisor

<details><summary>Answer</summary>C — The TCO Calculator compares on-premises costs with projected Azure costs over time.</details>

---

### Scenario 11
**A developer has deployed a web API on Azure App Service. Users report intermittent slow response times. The developer needs to investigate request durations, failure rates, and dependency calls. Which tool should they use?**
- A) Azure Service Health
- B) Azure Advisor
- C) Application Insights
- D) Azure Cost Management

<details><summary>Answer</summary>C — Application Insights monitors live application performance including request times, failures, and dependencies.</details>

---

### Scenario 12
**Employees at a company need to access corporate applications from personal laptops while traveling. The security team requires that MFA is enforced when employees sign in from locations outside the corporate network, but not when they're in the office. What should they configure?**
- A) Azure Policy
- B) Conditional Access
- C) Resource locks
- D) Azure Firewall

<details><summary>Answer</summary>B — Conditional Access creates if-then policies: if signing in from an unknown location, then require MFA.</details>

---

### Scenario 13
**A company manages servers in Azure, on-premises, and in AWS. They want a single management dashboard to apply policies and monitor compliance across all environments. Which Azure service enables this?**
- A) Azure Migrate
- B) Azure Arc
- C) Azure DevOps
- D) Azure ExpressRoute

<details><summary>Answer</summary>B — Azure Arc extends Azure management (policies, RBAC, monitoring) to non-Azure resources.</details>

---

### Scenario 14
**A company needs to ensure that a critical production SQL database can survive a complete Azure regional failure. Which approach should they use?**
- A) Deploy across availability zones in one region
- B) Deploy across a region pair with geo-replication
- C) Use a resource lock to prevent deletion
- D) Add the database to an availability set

<details><summary>Answer</summary>B — Region pairs provide disaster recovery across geographically separated regions. Availability zones only protect within a single region.</details>

---

### Scenario 15
**A small business owner with no IT background wants to manage Azure resources visually without learning command-line tools. What should they use?**
- A) Azure CLI
- B) Azure PowerShell
- C) Azure Portal
- D) ARM templates

<details><summary>Answer</summary>C — The Azure Portal is a web-based graphical interface — the most accessible option for non-technical users.</details>

---

[Back to Study Plan →](../00-study-plan/study-roadmap.md)
