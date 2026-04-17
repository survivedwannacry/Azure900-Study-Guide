# ✅ Exam Week: Last Review Checklist

Use this checklist during your final week of preparation. Go through each item — if you can't confidently explain it, revisit the material.

---

## How to Use This

- ✅ = I can explain this confidently
- ⚠️ = I mostly know this but need a quick review
- ❌ = I need to re-study this topic

---

## Domain 1: Cloud Concepts (25–30%)

### Cloud Fundamentals
- [ ] I can define cloud computing in one sentence
- [ ] I can explain CapEx vs. OpEx and give an example of each
- [ ] I can explain the consumption-based model
- [ ] I know the difference between pay-as-you-go, reserved instances, and spot pricing

### Shared Responsibility
- [ ] I know what the customer ALWAYS owns (data, accounts, devices)
- [ ] I know what the provider ALWAYS owns (physical infrastructure)
- [ ] I can describe how responsibility shifts across IaaS → PaaS → SaaS

### Cloud Models
- [ ] I can define public, private, and hybrid cloud
- [ ] I can give a scenario for when each model is appropriate
- [ ] I know that private cloud ≠ on-premises (it can be hosted by a third party)
- [ ] I know the difference between hybrid cloud and multi-cloud

### Cloud Benefits
- [ ] I can define all 8 benefits: HA, scalability, elasticity, reliability, predictability, security, governance, manageability
- [ ] I know the difference between scalability (ability) and elasticity (automatic)
- [ ] I know the difference between vertical scaling (up) and horizontal scaling (out)
- [ ] I can explain management "of" the cloud vs. management "in" the cloud
- [ ] I can read an SLA table and calculate composite SLAs

### Service Types
- [ ] I can define IaaS, PaaS, SaaS and give Azure examples of each
- [ ] I can explain who manages what in each model
- [ ] I know: VMs = IaaS, App Service = PaaS, Microsoft 365 = SaaS
- [ ] I know Azure SQL Database is PaaS (not IaaS)

---

## Domain 2: Azure Architecture and Services (35–40%)

### Infrastructure
- [ ] I can define region, availability zone, region pair, sovereign region
- [ ] I know availability zones = min 3 physically separate datacenters
- [ ] I know region pairs are 300+ miles apart and never updated simultaneously
- [ ] I can name the two sovereign regions (Azure Government, Azure China/21Vianet)

### Hierarchy
- [ ] I can draw the hierarchy: Management Group → Subscription → Resource Group → Resource
- [ ] I know policies and RBAC inherit downward but tags do NOT
- [ ] I know deleting a resource group deletes everything inside it
- [ ] I know a resource can only belong to one resource group
- [ ] I know management groups can nest up to 6 levels

### Compute
- [ ] I can compare VMs, containers, and serverless (Azure Functions)
- [ ] I know the difference between VM Scale Sets (auto-scale) and Availability Sets (fault/update domains)
- [ ] I can describe Azure Virtual Desktop (multi-session Windows 10/11)
- [ ] I can describe Azure App Service (PaaS for web apps)
- [ ] I know the difference between ACI (simple) and AKS (orchestration)

### Networking
- [ ] I can describe VNets, subnets, and VNet peering (NOT transitive)
- [ ] I know VPN Gateway = encrypted, over internet
- [ ] I know ExpressRoute = private, NOT encrypted by default
- [ ] I can distinguish public endpoints from private endpoints
- [ ] I know Azure DNS hosts records but does NOT sell domain names

### Storage
- [ ] I can name the Azure storage services: Blob, Files, Queue, Table, Disk
- [ ] I know the four access tiers: Hot, Cool (30d), Cold (90d), Archive (180d, offline)
- [ ] I can explain LRS, ZRS, GRS, GZRS and what each survives
- [ ] I know AzCopy = CLI, Storage Explorer = GUI, File Sync = on-prem sync
- [ ] I know Azure Migrate = online, Data Box = offline physical device

### Identity & Security
- [ ] I can describe Entra ID and how it differs from on-prem AD DS
- [ ] I can describe Entra Domain Services (managed Kerberos/LDAP)
- [ ] I know SSO, MFA (2+ factors), and passwordless methods
- [ ] I can describe Conditional Access (if-then policies)
- [ ] I know RBAC roles: Owner > Contributor > Reader
- [ ] I can state the three Zero Trust principles (verify explicitly, least privilege, assume breach)
- [ ] I can list the defense-in-depth layers
- [ ] I can describe Defender for Cloud and Secure Score

---

## Domain 3: Management and Governance (30–35%)

### Cost Management
- [ ] I can name factors that affect Azure costs (resource type, region, egress, etc.)
- [ ] I know: Pricing Calculator = estimate, TCO Calculator = compare on-prem vs. cloud, Cost Management = actual spending
- [ ] I know ingress is free, egress costs money
- [ ] I know tags do NOT inherit and max 50 per resource

### Governance
- [ ] I can describe Azure Policy (enforce rules) vs. RBAC (who has access) vs. resource locks (prevent actions)
- [ ] I know the two lock types: Delete (CanNotDelete) and ReadOnly
- [ ] I know ReadOnly locks affect management plane, not data plane
- [ ] I can describe Microsoft Purview (data governance, cataloging, compliance)

### Management Tools
- [ ] I know all requests go through ARM (Azure Resource Manager)
- [ ] I can describe: Portal (GUI), Cloud Shell (browser CLI), CLI (bash), PowerShell (verb-noun)
- [ ] I know ARM templates = JSON, declarative, idempotent
- [ ] I can describe Azure Arc (manage non-Azure resources)

### Monitoring
- [ ] I can describe Azure Monitor (metrics + logs), Log Analytics (KQL queries), alerts (action groups)
- [ ] I can describe Application Insights (APM for live apps)
- [ ] I know Azure Advisor's 5 categories: Reliability, Security, Performance, Cost, Operational Excellence
- [ ] I know Service Health has 3 levels: Azure Status → Service Health → Resource Health

---

## Final Checks

### Common Traps I've Reviewed
- [ ] Private cloud can be off-premises
- [ ] Tags don't inherit
- [ ] ExpressRoute is not encrypted by default
- [ ] VNet peering is not transitive
- [ ] Archive tier is offline (needs rehydration)
- [ ] Azure DNS is not a registrar
- [ ] ReadOnly lock doesn't prevent data writes
- [ ] Entra ID ≠ on-prem AD DS
- [ ] Composite SLA is always lower than individual SLAs
- [ ] RBAC ≠ Azure Policy ≠ Resource Locks

### Exam Logistics
- [ ] I know my exam time and location (or online proctoring setup)
- [ ] I have valid ID ready
- [ ] I've taken at least one full-length practice exam
- [ ] I've reviewed the [official skills measured page](https://learn.microsoft.com/en-us/credentials/certifications/azure-fundamentals/)
- [ ] I've reviewed my weak areas one final time

---

**Count your checkmarks:**
- 60+ ✅: You're ready. Go pass that exam.
- 45–59 ✅: Almost there. Focus on the unchecked items.
- Below 45: Give yourself a few more days of review.

---

[Back to Study Plan →](study-roadmap.md)
