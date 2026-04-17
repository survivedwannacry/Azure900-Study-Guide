# 📝 Practice Questions: Management and Governance (Domain 3)

> 30–35% of the exam

---

### Question 1
**Which tool should you use to estimate the cost of Azure services BEFORE deploying them?**
- A) Azure Cost Management
- B) Azure Pricing Calculator
- C) Azure Advisor
- D) Azure Monitor

<details><summary>Answer</summary>B — The Pricing Calculator estimates costs before deployment.</details>

---

### Question 2
**Tags applied to a resource group automatically apply to all resources inside that group. True or false?**

<details><summary>Answer</summary>False — Tags do NOT inherit from resource groups to resources. They must be applied explicitly or enforced via Azure Policy.</details>

---

### Question 3
**Which tool compares the cost of running workloads on-premises vs. in Azure?**
- A) Azure Pricing Calculator
- B) TCO (Total Cost of Ownership) Calculator
- C) Azure Cost Management
- D) Azure Advisor

<details><summary>Answer</summary>B — The TCO Calculator compares on-prem infrastructure costs with Azure costs over time.</details>

---

### Question 4
**A company wants to prevent anyone from deleting a production database, even if they have Owner permissions. What should they use?**
- A) Azure Policy
- B) RBAC
- C) Resource lock (Delete)
- D) Conditional Access

<details><summary>Answer</summary>C — A Delete (CanNotDelete) lock prevents deletion regardless of RBAC role. The lock must be removed first.</details>

---

### Question 5
**Which Azure tool enforces organizational standards by creating rules that resources must follow?**
- A) Resource locks
- B) Azure Policy
- C) Azure Advisor
- D) Azure Monitor

<details><summary>Answer</summary>B — Azure Policy creates and enforces rules (e.g., allowed regions, required tags, allowed VM sizes).</details>

---

### Question 6
**What is the difference between Azure CLI and Azure PowerShell?**
- A) CLI is for Linux only; PowerShell is for Windows only
- B) CLI uses Bash-style syntax; PowerShell uses Verb-Noun syntax
- C) CLI cannot manage VMs; PowerShell can
- D) They use different APIs

<details><summary>Answer</summary>B — Both run on all platforms and do the same things. The difference is syntax style: CLI uses bash-like commands (az vm create), PowerShell uses Verb-Noun (New-AzVM).</details>

---

### Question 7
**Which service extends Azure management capabilities to on-premises and multi-cloud resources?**
- A) Azure Migrate
- B) Azure Arc
- C) Azure ExpressRoute
- D) Azure Policy

<details><summary>Answer</summary>B — Azure Arc lets you manage non-Azure resources (on-prem, AWS, GCP) with Azure tools.</details>

---

### Question 8
**ARM templates are written in which format?**
- A) YAML
- B) XML
- C) JSON
- D) HCL

<details><summary>Answer</summary>C — ARM templates use JSON and are declarative and idempotent.</details>

---

### Question 9
**Which Azure Monitor feature uses Kusto Query Language (KQL) to analyze log data?**
- A) Azure Advisor
- B) Application Insights
- C) Log Analytics
- D) Azure Service Health

<details><summary>Answer</summary>C — Log Analytics uses KQL to query log data stored in a Log Analytics workspace.</details>

---

### Question 10
**A development team wants to monitor their web application for performance anomalies and track user behavior. Which tool should they use?**
- A) Azure Monitor metrics
- B) Application Insights
- C) Azure Advisor
- D) Azure Service Health

<details><summary>Answer</summary>B — Application Insights is an APM tool for monitoring live application performance and usage.</details>

---

### Question 11
**Which Azure Advisor category provides recommendations for reducing Azure spending?**
- A) Reliability
- B) Security
- C) Performance
- D) Cost

<details><summary>Answer</summary>D — Azure Advisor's Cost category provides recommendations for reducing spending.</details>

---

### Question 12
**What is the difference between Azure Status and Azure Service Health?**
- A) They are the same
- B) Azure Status is global; Service Health is personalized to your subscriptions
- C) Service Health is global; Azure Status is personalized
- D) Azure Status monitors costs; Service Health monitors security

<details><summary>Answer</summary>B — Azure Status shows global Azure health. Service Health is personalized to the services and regions you use.</details>

---

### Question 13
**Which resource lock type allows modifications but prevents deletion?**
- A) ReadOnly
- B) Delete (CanNotDelete)
- C) NoAccess
- D) Contributor lock

<details><summary>Answer</summary>B — The Delete lock (CanNotDelete) allows reads and modifications but blocks deletion.</details>

---

### Question 14
**What is the primary purpose of Microsoft Purview?**
- A) Monitor application performance
- B) Data governance, discovery, and compliance
- C) Enforce resource creation policies
- D) Manage Azure costs

<details><summary>Answer</summary>B — Microsoft Purview provides unified data governance, cataloging, and compliance across your data estate.</details>

---

### Question 15
**All requests to create, update, or delete Azure resources — whether from the portal, CLI, or PowerShell — go through which service?**
- A) Azure Advisor
- B) Azure Monitor
- C) Azure Resource Manager (ARM)
- D) Microsoft Entra ID

<details><summary>Answer</summary>C — ARM is the management layer that handles all Azure resource requests regardless of the tool used.</details>

---

[Back to Study Plan →](../00-study-plan/study-roadmap.md)
