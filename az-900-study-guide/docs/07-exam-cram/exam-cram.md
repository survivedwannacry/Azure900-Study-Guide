# 🚀 AZ-900 Exam Cram — Last-Minute Review

Read this the night before or morning of your exam. It covers every high-yield fact you need.

---

## Domain 1: Cloud Concepts (25–30%)

### Cloud Computing
- Delivery of computing services over the internet, pay-as-you-go
- Shifts spending from **CapEx** (buying hardware) to **OpEx** (renting services)

### Shared Responsibility
- **Customer ALWAYS owns:** Data, accounts/identities, devices
- **Provider ALWAYS owns:** Physical datacenter, network, hosts
- Responsibility shifts: IaaS (you manage most) → PaaS → SaaS (provider manages most)

### Cloud Models
- **Public:** Provider-owned, shared, no CapEx, most scalable
- **Private:** Dedicated to one org, most control, can be off-premises
- **Hybrid:** Public + private combined, most common real-world model
- **Multi-cloud:** Multiple public providers (≠ hybrid)

### Cloud Benefits
- **High Availability:** Stays running (measured by SLA — more 9s = less downtime)
- **Scalability:** Adjust resources (vertical = bigger, horizontal = more instances)
- **Elasticity:** AUTOMATICALLY scales with demand
- **Reliability:** Recovers from failures, multi-region design
- **Predictability:** Consistent performance and cost forecasting
- **Security:** Provider tools + your configuration
- **Governance:** Policies, standards, compliance enforcement
- **Manageability:** "Of" the cloud (auto-scale, templates) vs. "in" the cloud (portal, CLI, APIs)

### Service Types
- **IaaS:** VMs, VNets — you manage OS. Most flexible, most work.
- **PaaS:** App Service, Azure SQL DB — you manage apps/data. Focus on code.
- **SaaS:** Microsoft 365 — you just use it. Least management.

### Pricing
- **Pay-as-you-go:** Most flexible
- **Reserved instances:** Up to 72% savings, 1–3 year commitment
- **Spot VMs:** Cheapest, can be evicted
- **Serverless:** Pay per execution, zero idle cost

### SLAs
- More 9s = less downtime (99.9% = ~8.76 hrs/year, 99.99% = ~52 min/year)
- **Composite SLA** = multiply individual SLAs (always LOWER than any single SLA)
- More dependencies = lower composite SLA. Add redundancy to improve it.
- Preview services and free tiers may have **no SLA**

---

## Domain 2: Azure Architecture and Services (35–40%)

### Infrastructure
- **Region:** Geographic area with 1+ datacenters
- **Availability Zone:** Physically separate datacenter within a region (minimum 3)
- **Region Pair:** Two regions 300+ miles apart for disaster recovery. Never both updated at the same time.
- **Sovereign regions:** Azure Government, Azure China (21Vianet) — isolated clouds

### Hierarchy (top to bottom)
**Management Group → Subscription → Resource Group → Resource**
- Policies and RBAC **inherit downward**
- Tags do **NOT** inherit
- A resource can only belong to **one** resource group
- Deleting a resource group **deletes everything inside**
- Subscriptions are **billing boundaries**
- Management groups nest up to **6 levels**

### Compute
- **Azure VMs:** IaaS, full OS control
- **VM Scale Sets:** Auto-scaling identical VMs
- **Availability Sets:** Fault domains + update domains (HA within datacenter)
- **Azure Virtual Desktop:** Multi-session Windows 10/11
- **Azure App Service:** PaaS for web apps, APIs
- **Azure Container Instances:** Quick container runs
- **Azure Kubernetes Service (AKS):** Container orchestration at scale
- **Azure Functions:** Serverless, pay-per-execution

### Networking
- **VNet:** Private network, regional, isolated by default
- **Subnet:** Segment within a VNet
- **Peering:** Connects VNets. **NOT transitive.**
- **Azure DNS:** Hosts records but is NOT a domain registrar
- **VPN Gateway:** Encrypted tunnel OVER the internet (IPsec)
- **ExpressRoute:** Private dedicated connection, NOT over internet, NOT encrypted by default
- **NSG:** Network-level firewall rules (lower number = higher priority)
- **Public endpoint:** Accessible from internet
- **Private endpoint:** Accessible only within VNet

### Storage
- **Blob:** Unstructured data (files, images, backups)
- **Files:** Managed SMB/NFS file shares
- **Queue:** Async messages
- **Table:** NoSQL key-value
- **Disk:** Managed disks for VMs

**Access Tiers:** Hot → Cool (30 days) → Cold (90 days) → Archive (180 days, OFFLINE, needs rehydration)

**Redundancy:** LRS (3 copies, 1 DC) < ZRS (3 copies, 3 zones) < GRS (6 copies, 2 regions) < GZRS (6 copies, zones + region). Add RA- for read access to secondary.

**Tools:** AzCopy (CLI) | Storage Explorer (GUI) | File Sync (on-prem ↔ Azure)

**Migration:** Azure Migrate (online, servers/apps) | Azure Data Box (offline, physical device)

### Identity & Security
- **Entra ID:** Cloud identity service (≠ on-prem AD DS)
- **Entra Domain Services:** Managed Kerberos/LDAP (no DCs to manage)
- **SSO:** One login for multiple apps
- **MFA:** 2+ factors (know + have + are)
- **Passwordless:** Windows Hello, Authenticator app, FIDO2
- **Conditional Access:** If-then access policies (requires Premium license)
- **External identities:** B2B (partners), B2C (customers)
- **RBAC:** Owner > Contributor > Reader. Applied at scope, inherits down. Additive.
- **Zero Trust:** Verify explicitly, least privilege, assume breach
- **Defense in depth:** 7 layers: Physical → Identity → Perimeter → Network → Compute → Application → Data
- **Defender for Cloud:** Secure Score, security recommendations, threat protection, multi-cloud

---

## Domain 3: Management and Governance (30–35%)

### Cost
- **Factors:** Resource type, usage, region, egress traffic, subscription type
- **Ingress = free. Egress = costs money.**
- **Pricing Calculator:** Estimate future costs
- **TCO Calculator:** Compare on-prem vs. Azure
- **Cost Management:** Monitor and control actual spending (budgets, alerts)
- **Tags:** Name-value pairs, do NOT inherit, max 50 per resource

### Governance
- **Azure Policy:** Enforce rules (deny, audit, modify). Initiatives = grouped policies.
- **Resource Locks:** Delete (CanNotDelete) or ReadOnly. Even Owners can't bypass without removing.
- **Microsoft Purview:** Data governance, cataloging, compliance
- **Azure Policy ≠ RBAC:** Policy = what's allowed. RBAC = who's allowed.

### Management Tools
- **Azure Portal:** Web GUI
- **Cloud Shell:** Browser-based CLI (Bash or PowerShell)
- **Azure CLI:** Bash-style (`az vm create`)
- **Azure PowerShell:** Verb-Noun (`New-AzVM`)
- **All tools go through ARM** (Azure Resource Manager)
- **ARM Templates:** JSON, declarative, idempotent
- **Azure Arc:** Manage non-Azure resources with Azure tools

### Monitoring
- **Azure Monitor:** Central platform — metrics + logs
- **Log Analytics:** Query logs with KQL
- **Monitor Alerts:** Notify when conditions met (metric, log, activity log alerts + action groups)
- **Application Insights:** APM for live applications
- **Azure Advisor:** Recommendations across 5 categories (Reliability, Security, Performance, Cost, Operational Excellence)
- **Azure Service Health:** 3 levels — Azure Status (global) → Service Health (your services) → Resource Health (your resources)

---

## Final Memory Aids

| Mnemonic | What It Covers |
|----------|---------------|
| **RSPCO** | Advisor categories: Reliability, Security, Performance, Cost, Operational Excellence |
| **VEL-AB** | Zero Trust: Verify Explicitly, Least privilege, Assume Breach |
| **PINCuD** | Defense layers: Physical, Identity, Network, Compute, uApplication, Data (plus Perimeter) |

---

## Common Exam Traps

1. Private cloud ≠ on-premises only (can be hosted by a third party)
2. Tags do NOT inherit
3. ExpressRoute is NOT encrypted by default
4. VNet peering is NOT transitive
5. Archive tier is OFFLINE — requires rehydration
6. Azure DNS cannot buy domain names
7. ReadOnly lock does not prevent data operations, only management operations
8. Entra ID ≠ on-prem Active Directory
9. Pricing Calculator ≠ Cost Management (estimate vs. actual)
10. RBAC ≠ Azure Policy (who vs. what)

---

**You've got this. Trust your preparation. 💪**

[Back to Study Plan →](../00-study-plan/study-roadmap.md)
