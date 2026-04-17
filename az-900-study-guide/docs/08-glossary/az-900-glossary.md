# 📖 AZ-900 Glossary

An alphabetical reference of key terms for the AZ-900 exam. Each entry includes a simple definition, why it matters, and terms commonly confused with it.

---

| Term | Definition | Why It Matters for the Exam | Commonly Confused With |
|------|-----------|---------------------------|----------------------|
| **Application Insights** | APM feature of Azure Monitor that tracks live application performance | Know it monitors apps (request times, failures, dependencies) | Azure Monitor (the parent platform) |
| **ARM (Azure Resource Manager)** | The management layer that handles all Azure requests regardless of tool | All tools (portal, CLI, PowerShell) go through ARM | ARM templates (which are JSON files deployed via ARM) |
| **ARM Template** | A JSON file that declaratively defines Azure infrastructure (IaC) | JSON, declarative, idempotent, validated before deployment | Bicep (simpler syntax that compiles to ARM templates) |
| **Availability Set** | Logical grouping of VMs across fault and update domains within a datacenter | Protects against hardware failures within a datacenter | Availability Zones (physically separate datacenters) |
| **Availability Zone** | A physically separate datacenter within a region (min. 3 per region) | Protects against datacenter-level failure | Availability Set (logical grouping within one datacenter) |
| **Azure Advisor** | Personalized recommendation engine for cost, security, performance, reliability, and operational excellence | Know the 5 categories; it's free | Azure Monitor (collects data), Defender (security posture) |
| **Azure Arc** | Service that extends Azure management to non-Azure resources | Manage on-prem and multi-cloud with Azure tools | Azure Migrate (moves workloads to Azure) |
| **Azure CLI** | Bash-style command-line tool for managing Azure | Uses `az` commands; runs on all platforms | Azure PowerShell (uses Verb-Noun syntax) |
| **Azure Cloud Shell** | Browser-based CLI in the Azure portal | Supports Bash and PowerShell; needs Azure Files storage | Local CLI/PowerShell installs |
| **Azure Container Instances (ACI)** | Simplest way to run a container in Azure | Quick single-container runs, no orchestration | AKS (for complex multi-container orchestration) |
| **Azure Cost Management** | Tool for monitoring and controlling Azure spending | Budgets, alerts, cost analysis of actual spending | Pricing Calculator (estimates future costs) |
| **Azure Data Box** | Physical device for offline bulk data transfer (up to 1 PB) | For large data when bandwidth is limited | Azure Migrate (online migration of servers/apps) |
| **Azure DNS** | Hosting service for DNS records | Hosts records but does NOT sell domain names | DNS registrar (where you buy domain names) |
| **Azure ExpressRoute** | Private, dedicated connection to Azure (not over the internet) | Private, high bandwidth, NOT encrypted by default | VPN Gateway (encrypted, over the internet) |
| **Azure Functions** | Serverless compute — event-driven code execution | Pay per execution, zero idle cost | Azure App Service (always-on PaaS for web apps) |
| **Azure Kubernetes Service (AKS)** | Managed container orchestration platform | For complex, multi-container workloads | ACI (simple, single-container runs) |
| **Azure Migrate** | Central hub for discovering, assessing, and migrating workloads to Azure | Online migration of servers, databases, apps | Azure Data Box (offline data transfer) |
| **Azure Monitor** | Central monitoring platform for metrics, logs, and alerts | Umbrella for Log Analytics, Application Insights, alerts | Azure Advisor (recommendations, not monitoring data) |
| **Azure Policy** | Service that enforces organizational rules on resources | Can deny, audit, or modify non-compliant resources | RBAC (controls who; Policy controls what) |
| **Azure Portal** | Web-based graphical interface for managing Azure | Browser-based at portal.azure.com | Azure Cloud Shell (CLI within the portal) |
| **Azure PowerShell** | Verb-Noun command-line tool for managing Azure | Uses `New-AzVM`, `Get-AzResource` style commands | Azure CLI (Bash-style `az vm create` commands) |
| **Azure Service Health** | Personalized status of Azure services affecting your resources | 3 levels: Azure Status → Service Health → Resource Health | Azure Monitor (your resources' metrics/logs) |
| **Azure Virtual Desktop (AVD)** | Cloud-based desktop virtualization (multi-session Windows 10/11) | Unique multi-session capability, great for remote work | Azure VMs (general-purpose servers, not desktops) |
| **Blob Storage** | Storage for unstructured data (files, images, backups) | Most common Azure storage type; has Hot/Cool/Cold/Archive tiers | Azure Files (managed file shares with SMB protocol) |
| **CapEx (Capital Expenditure)** | Upfront spending on physical infrastructure | On-premises = CapEx | OpEx (ongoing pay-as-you-go spending) |
| **Conditional Access** | Entra ID if-then policies for access decisions | Can require MFA, block access, or require compliant devices | MFA (one factor of authentication; CA is the policy engine) |
| **Consumption-Based Model** | Pay only for what you use | Fundamental cloud pricing principle (OpEx) | Reserved instances (pre-committed discount) |
| **Defense in Depth** | Layered security approach (7 layers from physical to data) | Know the layers; data is always your responsibility | Zero Trust (principles, not layers) |
| **Elasticity** | Automatic scaling of resources based on demand | Automatic scaling — different from scalability (capability) | Scalability (the ability to scale, not automatic) |
| **Entra Domain Services** | Managed legacy AD services (Kerberos, LDAP) without domain controllers | For legacy apps needing domain join | Entra ID (modern cloud identity, not legacy protocols) |
| **GRS (Geo-Redundant Storage)** | 6 copies: 3 local (LRS) + 3 in paired region | Survives regional disasters | ZRS (3 copies across zones, single region only) |
| **High Availability** | System stays running with minimal downtime | Measured by SLAs (99.9%, 99.99%, etc.) | Reliability (ability to recover from failures) |
| **Hybrid Cloud** | Combination of public and private cloud | Most common real-world model | Multi-cloud (multiple public providers) |
| **IaaS** | Infrastructure as a Service — raw compute, storage, networking | You manage OS and above. Most flexible, most responsibility. | PaaS (provider manages OS and platform) |
| **Log Analytics** | Tool for querying log data using KQL | Part of Azure Monitor; data stored in workspaces | Application Insights (specifically for app performance) |
| **LRS (Locally Redundant Storage)** | 3 copies within one datacenter | Cheapest redundancy; survives hardware failure only | ZRS (3 copies across zones — survives datacenter failure) |
| **Management Group** | Container above subscriptions for governance | Apply policies across multiple subscriptions; nest up to 6 levels | Resource Group (container for resources within a subscription) |
| **MFA (Multi-Factor Authentication)** | Requires 2+ verification methods | Something you know + have + are | Passwordless (eliminates passwords entirely) |
| **Microsoft Defender for Cloud** | Security posture management and threat protection | Provides Secure Score; works across Azure, on-prem, multi-cloud | Azure Advisor Security category (recommendations only) |
| **Microsoft Entra ID** | Cloud-based identity and access management | Authentication + authorization + SSO. NOT on-prem AD. | Active Directory Domain Services (on-prem, Kerberos/LDAP) |
| **Microsoft Purview** | Unified data governance, cataloging, and compliance | Discover where your data lives and manage compliance | Azure Policy (resource governance, not data governance) |
| **NSG (Network Security Group)** | Network-level traffic filtering rules | Allow/deny by source, destination, port, protocol | Azure Firewall (managed, more advanced firewall) |
| **OpEx (Operational Expenditure)** | Ongoing spending on services as you use them | Cloud = OpEx (pay-as-you-go) | CapEx (upfront hardware purchases) |
| **PaaS** | Platform as a Service — managed platform for building apps | You manage apps and data. Provider manages OS and below. | IaaS (you manage the OS) |
| **Pricing Calculator** | Estimates cost of Azure services before deployment | Estimate only, not actual bills | TCO Calculator (compares on-prem vs. Azure) |
| **Private Endpoint** | Brings an Azure PaaS service into your VNet via a private IP | No public internet exposure | Public Endpoint (accessible from the internet) |
| **RBAC (Role-Based Access Control)** | Controls who can do what with Azure resources | Owner > Contributor > Reader. Applied at scope, inherits down. | Azure Policy (controls what's allowed, not who) |
| **Region** | A geographic area with one or more datacenters | Affects latency, compliance, cost, service availability | Availability Zone (physically separate DC within a region) |
| **Region Pair** | Two regions paired for disaster recovery (300+ miles apart) | Never both updated at the same time | Availability Zones (within one region) |
| **Reliability** | System recovers from failures and keeps functioning | Multi-region, decentralized design | High Availability (minimizes downtime, may be single-region) |
| **Reserved Instances** | Pre-commit for 1–3 years for up to 72% discount | Best for predictable, long-running workloads | Pay-as-you-go (most flexible, no commitment) |
| **Resource Group** | Logical container for related Azure resources | One resource = one group. Deleting group deletes all contents. | Management Group (container above subscriptions) |
| **Resource Lock** | Prevents accidental deletion (Delete) or changes (ReadOnly) | Even Owners can't bypass without removing the lock | Azure Policy (enforces rules; locks prevent specific actions) |
| **SaaS** | Software as a Service — ready-to-use application | Provider manages everything. You manage data + accounts. | PaaS (you still build and manage your app) |
| **Scalability** | Ability to increase or decrease resources | Vertical (bigger) vs. Horizontal (more instances) | Elasticity (automatic scaling) |
| **Secure Score** | Percentage rating of your security posture in Defender for Cloud | Higher = better security posture | Azure Advisor score (broader, not security-specific) |
| **Shared Responsibility Model** | Defines who manages what in the cloud | Customer always owns data, identities, devices | Zero Trust (security principles, not responsibility division) |
| **SLA (Service Level Agreement)** | Microsoft's uptime guarantee for a service | 99.9% = ~8.7 hrs downtime/year; 99.99% = ~52 min/year | — |
| **Sovereign Region** | Isolated Azure instance for compliance (Gov, China) | Azure Government, Azure China (21Vianet) | Standard Azure regions |
| **SSO (Single Sign-On)** | One login for multiple applications | Reduces password fatigue and security risk | MFA (adds verification steps to one login) |
| **Subscription** | Billing and access boundary in Azure | Generates a separate bill; linked to one Entra ID tenant | Management Group (governance above subscriptions) |
| **Tags** | Name-value pairs for organizing resources | Do NOT inherit. Max 50 per resource. Can be enforced by policy. | Resource Groups (logical containers, not labels) |
| **TCO Calculator** | Compares on-premises cost vs. Azure over time | For building a business case for migration | Pricing Calculator (estimates individual service costs) |
| **VM Scale Sets** | Auto-scaling groups of identical VMs | Automatically adds/removes VMs based on demand | Availability Sets (HA via fault/update domains, no auto-scale) |
| **VNet (Virtual Network)** | Private network in Azure | Regional, isolated by default | Subnet (a segment within a VNet) |
| **VNet Peering** | Connects two VNets privately over Microsoft backbone | NOT transitive (A↔B + B↔C ≠ A↔C) | VPN Gateway (connects on-prem to Azure) |
| **VPN Gateway** | Encrypted tunnel to Azure over the public internet | IPsec/IKE. S2S, P2S, VNet-to-VNet. | ExpressRoute (private, not over internet) |
| **Zero Trust** | Security model: trust nobody, verify everything | Three principles: verify explicitly, least privilege, assume breach | Defense in Depth (layered approach, not principles) |
| **ZRS (Zone-Redundant Storage)** | 3 copies across availability zones in one region | Survives datacenter failure within a region | GRS (also replicates to a secondary region) |

---

[Back to Study Plan →](../00-study-plan/study-roadmap.md)
