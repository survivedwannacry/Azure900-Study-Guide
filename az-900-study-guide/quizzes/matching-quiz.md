# 🔀 Matching Quiz (Drag-and-Drop Style)

The real AZ-900 exam includes drag-and-drop and matching questions. Practice that format here.

---

## Match 1: Service to Service Model

**Match each Azure service to its service type (IaaS, PaaS, or SaaS):**

| Service | Your Answer |
|---------|------------|
| Azure Virtual Machines | ___ |
| Microsoft 365 | ___ |
| Azure App Service | ___ |
| Azure SQL Database | ___ |
| Azure Virtual Network | ___ |
| Azure Functions | ___ |
| Microsoft Dynamics 365 | ___ |
| Azure Cosmos DB | ___ |

<details><summary>Answers</summary>

| Service | Service Type |
|---------|:-----------:|
| Azure Virtual Machines | **IaaS** |
| Microsoft 365 | **SaaS** |
| Azure App Service | **PaaS** |
| Azure SQL Database | **PaaS** |
| Azure Virtual Network | **IaaS** |
| Azure Functions | **Serverless (PaaS)** |
| Microsoft Dynamics 365 | **SaaS** |
| Azure Cosmos DB | **PaaS** |
</details>

---

## Match 2: Tool to Purpose

**Match each tool to its primary purpose:**

| Tool | Purpose Options |
|------|----------------|
| Azure Pricing Calculator | ___ |
| Azure Cost Management | ___ |
| TCO Calculator | ___ |
| Azure Advisor | ___ |
| Azure Monitor | ___ |
| Microsoft Defender for Cloud | ___ |
| Azure Service Health | ___ |
| Application Insights | ___ |

**Purpose options:** (A) Compare on-prem vs. Azure costs, (B) Estimate future Azure costs, (C) Monitor and control actual spending, (D) Personalized optimization recommendations, (E) Collect metrics, logs, and set alerts, (F) Security posture and threat protection, (G) Azure platform status affecting your resources, (H) Monitor live application performance

<details><summary>Answers</summary>

| Tool | Purpose |
|------|---------|
| Azure Pricing Calculator | **(B)** Estimate future Azure costs |
| Azure Cost Management | **(C)** Monitor and control actual spending |
| TCO Calculator | **(A)** Compare on-prem vs. Azure costs |
| Azure Advisor | **(D)** Personalized optimization recommendations |
| Azure Monitor | **(E)** Collect metrics, logs, and set alerts |
| Microsoft Defender for Cloud | **(F)** Security posture and threat protection |
| Azure Service Health | **(G)** Azure platform status affecting your resources |
| Application Insights | **(H)** Monitor live application performance |
</details>

---

## Match 3: Storage Redundancy to Description

**Match each redundancy option to its description:**

| Option | Description |
|--------|------------|
| LRS | ___ |
| ZRS | ___ |
| GRS | ___ |
| GZRS | ___ |

**Descriptions:** (A) 3 copies across availability zones in one region, (B) 3 copies in one datacenter, (C) 6 copies: 3 zones locally + 3 in paired region, (D) 6 copies: 3 in one datacenter + 3 in paired region

<details><summary>Answers</summary>

| Option | Description |
|--------|:-----------:|
| LRS | **(B)** 3 copies in one datacenter |
| ZRS | **(A)** 3 copies across availability zones in one region |
| GRS | **(D)** 6 copies: 3 in one datacenter + 3 in paired region |
| GZRS | **(C)** 6 copies: 3 zones locally + 3 in paired region |
</details>

---

## Match 4: Governance Tool to Scenario

**Match each tool to the scenario where you'd use it:**

| Scenario | Tool |
|----------|------|
| "Prevent anyone from accidentally deleting a production database" | ___ |
| "Ensure all new VMs are created only in the West Europe region" | ___ |
| "Give a user read-only access to a resource group" | ___ |
| "Apply a governance rule across 5 subscriptions at once" | ___ |
| "Track which department owns each resource for billing" | ___ |

**Tool options:** (A) Resource Lock, (B) Azure Policy, (C) RBAC (Reader role), (D) Management Group, (E) Tags

<details><summary>Answers</summary>

| Scenario | Tool |
|----------|:----:|
| Prevent accidental deletion | **(A)** Resource Lock (Delete / CanNotDelete) |
| Restrict VM creation to West Europe | **(B)** Azure Policy (allowed locations) |
| Read-only access to a resource group | **(C)** RBAC (Reader role) |
| Governance across 5 subscriptions | **(D)** Management Group |
| Track department ownership for billing | **(E)** Tags |
</details>

---

## Match 5: Network Service to Description

**Match each network service to its description:**

| Service | Description |
|---------|------------|
| VNet | ___ |
| VNet Peering | ___ |
| VPN Gateway | ___ |
| ExpressRoute | ___ |
| Azure DNS | ___ |
| NSG | ___ |
| Private Endpoint | ___ |

**Descriptions:** (A) Private dedicated connection not over the internet, (B) Encrypted tunnel over the public internet, (C) Connects two VNets privately (not transitive), (D) Private network in Azure, (E) Hosts DNS records (not a registrar), (F) Network-level traffic filtering rules, (G) Brings a PaaS service into your VNet via private IP

<details><summary>Answers</summary>

| Service | Description |
|---------|:-----------:|
| VNet | **(D)** Private network in Azure |
| VNet Peering | **(C)** Connects two VNets privately (not transitive) |
| VPN Gateway | **(B)** Encrypted tunnel over the public internet |
| ExpressRoute | **(A)** Private dedicated connection not over the internet |
| Azure DNS | **(E)** Hosts DNS records (not a registrar) |
| NSG | **(F)** Network-level traffic filtering rules |
| Private Endpoint | **(G)** Brings a PaaS service into your VNet via private IP |
</details>

---

## Match 6: Identity Concept to Description

**Match each concept:**

| Concept | Description |
|---------|------------|
| SSO | ___ |
| MFA | ___ |
| Conditional Access | ___ |
| RBAC | ___ |
| Zero Trust | ___ |
| Passwordless | ___ |

**Descriptions:** (A) Verify explicitly, least privilege, assume breach, (B) One login for multiple applications, (C) If-then access policies based on signals, (D) Controls who can do what with Azure resources, (E) 2+ verification factors required, (F) Authentication without passwords (biometrics, FIDO2, Authenticator)

<details><summary>Answers</summary>

| Concept | Description |
|---------|:-----------:|
| SSO | **(B)** One login for multiple applications |
| MFA | **(E)** 2+ verification factors required |
| Conditional Access | **(C)** If-then access policies based on signals |
| RBAC | **(D)** Controls who can do what with Azure resources |
| Zero Trust | **(A)** Verify explicitly, least privilege, assume breach |
| Passwordless | **(F)** Authentication without passwords |
</details>

---

## Match 7: Cloud Benefit to Definition

**Match each benefit:**

| Benefit | Definition |
|---------|-----------|
| High Availability | ___ |
| Scalability | ___ |
| Elasticity | ___ |
| Reliability | ___ |
| Predictability | ___ |

**Definitions:** (A) Automatically scales resources based on demand, (B) Confidence in consistent performance and cost outcomes, (C) Recovers from failures and continues functioning, (D) Adjust resources up or down to match demand, (E) System stays running with minimal downtime (measured by SLA)

<details><summary>Answers</summary>

| Benefit | Definition |
|---------|:-----------:|
| High Availability | **(E)** System stays running with minimal downtime |
| Scalability | **(D)** Adjust resources up or down to match demand |
| Elasticity | **(A)** Automatically scales resources based on demand |
| Reliability | **(C)** Recovers from failures and continues functioning |
| Predictability | **(B)** Confidence in consistent performance and cost outcomes |
</details>

---

**How'd you do?** Each match section tests a different exam domain. If you got any wrong, revisit the corresponding study material.

[Back to Study Plan →](../docs/00-study-plan/study-roadmap.md)
