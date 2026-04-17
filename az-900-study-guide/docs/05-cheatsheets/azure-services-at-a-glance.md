# ⚡ Azure Services At-a-Glance

A single-page reference mapping every AZ-900 service to its category, service model, and purpose.

---

## Compute Services

| Service | Type | Purpose | Key Fact |
|---------|:----:|---------|----------|
| Azure Virtual Machines | IaaS | Full servers in the cloud | You manage the OS |
| VM Scale Sets | IaaS | Auto-scaling identical VMs | Horizontal scaling |
| Availability Sets | IaaS | HA within a datacenter | Fault + update domains |
| Azure Virtual Desktop | DaaS | Cloud-based desktops | Multi-session Windows 10/11 |
| Azure App Service | PaaS | Web apps, APIs, mobile backends | No VM management |
| Azure Container Instances | PaaS | Run single containers quickly | Simplest container option |
| Azure Kubernetes Service | PaaS | Container orchestration at scale | For complex microservices |
| Azure Container Apps | PaaS | Serverless containers | Auto-scaling containers |
| Azure Functions | Serverless | Event-driven code execution | Pay per execution |

---

## Networking Services

| Service | Purpose | Key Fact |
|---------|---------|----------|
| Virtual Network (VNet) | Private network in Azure | Regional, isolated by default |
| Subnet | Segment within a VNet | Apply NSGs for security |
| VNet Peering | Connect two VNets | NOT transitive |
| Azure DNS | Host DNS records | Not a domain registrar |
| VPN Gateway | Encrypted tunnel over internet | IPsec, S2S/P2S/VNet-to-VNet |
| ExpressRoute | Private dedicated connection | NOT over internet, NOT encrypted by default |
| NSG | Traffic filtering rules | Lower number = higher priority |
| Azure Load Balancer | Distribute traffic | Layer 4 (TCP/UDP) |
| Azure Application Gateway | Web traffic load balancer | Layer 7 (HTTP/HTTPS), includes WAF |
| Azure Firewall | Managed cloud firewall | Stateful, centralized network security |
| Azure DDoS Protection | Protect against DDoS attacks | Basic (free) or Standard (paid) |

---

## Storage Services

| Service | Stores | Key Fact |
|---------|--------|----------|
| Blob Storage | Unstructured data | Hot/Cool/Cold/Archive tiers |
| Azure Files | Managed file shares | SMB/NFS protocol |
| Queue Storage | Messages | Async processing |
| Table Storage | NoSQL key-value data | Simple structured data |
| Disk Storage | VM disks | Managed OS and data disks |

---

## Database Services

| Service | Type | Key Fact |
|---------|:----:|----------|
| Azure SQL Database | PaaS | Managed SQL Server |
| Azure Cosmos DB | PaaS | Globally distributed NoSQL |
| Azure Database for MySQL | PaaS | Managed MySQL |
| Azure Database for PostgreSQL | PaaS | Managed PostgreSQL |

---

## Identity & Security Services

| Service | Purpose | Key Fact |
|---------|---------|----------|
| Microsoft Entra ID | Cloud identity & access | Authentication + authorization + SSO |
| Entra Domain Services | Managed legacy AD | Kerberos/LDAP without DCs |
| Conditional Access | If-then access policies | Requires Premium license |
| Microsoft Defender for Cloud | Security posture + threats | Secure Score, multi-cloud |
| Azure Key Vault | Secrets management | Store keys, certificates, secrets |

---

## Governance & Management Services

| Service | Purpose | Key Fact |
|---------|---------|----------|
| Azure Policy | Enforce resource rules | Deny, audit, modify |
| Resource Locks | Prevent accidental changes | Delete or ReadOnly |
| Microsoft Purview | Data governance | Catalog, classify, comply |
| Azure RBAC | Who can access what | Owner > Contributor > Reader |
| Management Groups | Govern across subscriptions | Nest up to 6 levels |
| Tags | Organize resources | Do NOT inherit |

---

## Management Tools

| Service | Interface | Key Fact |
|---------|:---------:|----------|
| Azure Portal | Web GUI | portal.azure.com |
| Azure Cloud Shell | Browser CLI | Bash + PowerShell, needs file share |
| Azure CLI | Command line | `az` commands, bash-style |
| Azure PowerShell | Command line | Verb-Noun commands |
| ARM Templates | JSON files | Declarative, idempotent IaC |
| Azure Arc | Multi-cloud management | Extends Azure to non-Azure resources |

---

## Monitoring Services

| Service | Purpose | Key Fact |
|---------|---------|----------|
| Azure Monitor | Central monitoring platform | Metrics + logs + alerts |
| Log Analytics | Query log data | Uses KQL |
| Azure Monitor Alerts | Proactive notifications | Metric, log, and activity log alerts |
| Application Insights | App performance monitoring | APM for live applications |
| Azure Advisor | Optimization recommendations | 5 categories, free |
| Azure Service Health | Platform status | 3 levels: Status → Service → Resource |

---

## Cost Management Services

| Service | Purpose | Key Fact |
|---------|---------|----------|
| Azure Pricing Calculator | Estimate future costs | Before deployment |
| TCO Calculator | Compare on-prem vs. Azure | For migration business case |
| Azure Cost Management | Monitor actual spending | Budgets, alerts, analysis |

---

## Migration Services

| Service | Purpose | Key Fact |
|---------|---------|----------|
| Azure Migrate | Discover, assess, migrate | Online, servers/apps/databases |
| Azure Data Box | Offline bulk data transfer | Physical device, up to 1 PB |
| AzCopy | CLI data transfer | Scriptable, bulk transfers |
| Azure Storage Explorer | GUI storage management | Visual tool |
| Azure File Sync | Sync on-prem ↔ Azure | Continuous sync |

---

> **Tip:** Bookmark this page. When a practice question asks "which service does X?", scan this reference to find the match.

[Back to Study Plan →](../00-study-plan/study-roadmap.md)
