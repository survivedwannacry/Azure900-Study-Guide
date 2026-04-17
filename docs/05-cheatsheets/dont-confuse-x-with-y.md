# 🔀 Don't Confuse X with Y — Master Reference

A consolidated list of every commonly confused pair on the AZ-900 exam. If you can distinguish every pair below, you'll avoid the most common exam traps.

---

## Cloud Concepts

| X | Y | Key Difference |
|---|---|---------------|
| **CapEx** | **OpEx** | CapEx = upfront purchase (buying servers). OpEx = ongoing payment (renting cloud). |
| **Scalability** | **Elasticity** | Scalability = ability to scale. Elasticity = automatic scaling. |
| **Vertical scaling** | **Horizontal scaling** | Vertical = bigger machine (scale up). Horizontal = more machines (scale out). |
| **High availability** | **Reliability** | HA = stays running (SLA uptime). Reliability = recovers from failures. |
| **High availability** | **Disaster recovery** | HA = minimize downtime (zones). DR = survive catastrophic loss (region pairs). |
| **Hybrid cloud** | **Multi-cloud** | Hybrid = public + private. Multi-cloud = multiple public providers. |
| **Private cloud** | **On-premises** | Private cloud is dedicated to one org but CAN be hosted off-premises. |
| **Consumption-based** | **Subscription-based** | Consumption = pay per use. Subscription = fixed recurring fee regardless of use. |
| **Management OF the cloud** | **Management IN the cloud** | OF = auto-scaling, templates, monitoring. IN = portal, CLI, PowerShell, APIs. |

---

## Service Models

| X | Y | Key Difference |
|---|---|---------------|
| **IaaS** | **PaaS** | IaaS: you manage the OS. PaaS: provider manages the OS. |
| **PaaS** | **SaaS** | PaaS: you build apps on the platform. SaaS: you use a finished app. |
| **Serverless** | **PaaS** | Serverless is a subset of PaaS with per-execution billing and zero idle cost. |
| **Azure SQL Database** | **SQL Server on a VM** | Azure SQL DB = PaaS (managed). SQL on VM = IaaS (you patch the OS). |

---

## Azure Infrastructure

| X | Y | Key Difference |
|---|---|---------------|
| **Region** | **Availability Zone** | Region = geographic area. Zone = physically separate datacenter within that region. |
| **Availability Zone** | **Availability Set** | Zone = separate datacenters (DC-level protection). Set = fault/update domains within one DC (rack-level). |
| **Region pair** | **Availability Zone** | Region pair = DR across 2 regions. Zone = HA within 1 region. |
| **Management group** | **Resource group** | MG = above subscriptions (governance). RG = below subscriptions (resource container). |
| **Subscription** | **Tenant** | Subscription = billing boundary. Tenant = Entra ID directory. One tenant can have many subscriptions. |
| **Tag inheritance** | **Policy inheritance** | Tags do NOT inherit down. Policies and RBAC DO inherit down the hierarchy. |

---

## Compute

| X | Y | Key Difference |
|---|---|---------------|
| **VM Scale Sets** | **Availability Sets** | Scale Sets = auto-scale identical VMs. Avail Sets = distribute across fault/update domains (no auto-scale). |
| **Containers** | **VMs** | Containers = share host OS, MB-sized, seconds to start. VMs = full OS, GB-sized, minutes to start. |
| **ACI** | **AKS** | ACI = run one container quickly, no orchestration. AKS = manage many containers with Kubernetes. |
| **Azure Functions** | **Azure App Service** | Functions = event-driven, per-execution billing, short tasks. App Service = always-on web hosting. |
| **Azure Virtual Desktop** | **Azure VMs** | AVD = cloud desktops for end users (multi-session Windows). VMs = general-purpose servers. |

---

## Networking

| X | Y | Key Difference |
|---|---|---------------|
| **VPN Gateway** | **ExpressRoute** | VPN = encrypted, over internet. ExpressRoute = private, NOT encrypted by default. |
| **VNet peering** | **VPN Gateway** | Peering = VNet-to-VNet (Azure-to-Azure). VPN = on-prem to Azure. |
| **Public endpoint** | **Private endpoint** | Public = accessible from internet. Private = accessible only within VNet. |
| **NSG** | **Azure Firewall** | NSG = simple rules at subnet/NIC. Firewall = centralized, stateful, enterprise-grade. |
| **Azure DNS** | **Domain registrar** | Azure DNS hosts records. It does NOT sell domain names. |

---

## Storage

| X | Y | Key Difference |
|---|---|---------------|
| **Blob Storage** | **Azure Files** | Blob = unstructured objects via REST. Files = file shares via SMB/NFS. |
| **Cool tier** | **Archive tier** | Cool = online, 30-day min. Archive = OFFLINE, 180-day min, must rehydrate. |
| **LRS** | **ZRS** | LRS = 3 copies in 1 DC. ZRS = 3 copies across 3 availability zones. |
| **GRS** | **RA-GRS** | GRS = secondary region exists but read-only during failover. RA-GRS = read secondary anytime. |
| **AzCopy** | **Storage Explorer** | AzCopy = CLI, scriptable. Storage Explorer = GUI desktop app. |
| **Azure Migrate** | **Azure Data Box** | Migrate = online (servers/apps). Data Box = offline physical device (bulk data). |
| **Azure File Sync** | **AzCopy** | File Sync = continuous bidirectional sync. AzCopy = one-time or scripted transfer. |

---

## Identity & Security

| X | Y | Key Difference |
|---|---|---------------|
| **Entra ID** | **On-prem AD DS** | Entra = cloud, OAuth/OIDC/SAML. AD DS = on-prem, Kerberos/LDAP. Not the same. |
| **Entra ID** | **Entra Domain Services** | Entra ID = modern cloud identity. Domain Services = managed legacy AD (Kerberos/LDAP without DCs). |
| **MFA** | **Conditional Access** | MFA = a verification method. CA = the policy engine that decides when to require MFA. |
| **MFA** | **Passwordless** | MFA adds factors to a password. Passwordless removes the password entirely. |
| **B2B** | **B2C** | B2B = partners/vendors into your tenant. B2C = customers using their own identity. |
| **RBAC** | **Azure Policy** | RBAC = who can access. Policy = what is allowed. |
| **RBAC** | **Conditional Access** | RBAC = resource permissions. CA = sign-in conditions. |
| **Resource locks** | **RBAC** | Locks prevent actions regardless of role. RBAC controls who can attempt actions. |
| **Defender for Cloud** | **Azure Advisor (Security)** | Defender = Secure Score + threat detection. Advisor = just recommendations. |
| **Zero Trust** | **Defense in Depth** | Zero Trust = 3 principles (verify, least privilege, assume breach). DiD = 7 layers of security. |

---

## Governance & Management

| X | Y | Key Difference |
|---|---|---------------|
| **Azure Policy** | **RBAC** | Policy = what can be created/configured. RBAC = who can access. |
| **Azure Policy** | **Resource Locks** | Policy = enforce rules at creation. Locks = prevent deletion/modification after creation. |
| **Delete lock** | **ReadOnly lock** | Delete = can modify, can't delete. ReadOnly = can only view (management plane only). |
| **Azure Portal** | **Azure Cloud Shell** | Portal = full web GUI. Cloud Shell = CLI within the browser. |
| **Azure CLI** | **Azure PowerShell** | CLI = bash-style (`az vm create`). PowerShell = verb-noun (`New-AzVM`). Same capability, different syntax. |
| **ARM templates** | **Bicep** | ARM = JSON (verbose). Bicep = simpler syntax that compiles to ARM. |

---

## Monitoring & Cost

| X | Y | Key Difference |
|---|---|---------------|
| **Azure Monitor** | **Azure Advisor** | Monitor = collects data, triggers alerts. Advisor = gives optimization recommendations. |
| **Azure Monitor** | **Application Insights** | Monitor = infrastructure metrics/logs. App Insights = application performance (a feature within Monitor). |
| **Log Analytics** | **Azure Monitor Alerts** | Log Analytics = query logs (investigation). Alerts = notifications when conditions are met. |
| **Azure Status** | **Service Health** | Status = global public dashboard. Service Health = personalized to your resources. |
| **Pricing Calculator** | **TCO Calculator** | Pricing = estimate future Azure costs. TCO = compare on-prem vs. cloud total cost. |
| **Pricing Calculator** | **Cost Management** | Pricing = estimate before deploying. Cost Management = monitor after deploying. |

---

> **Self-test:** Cover the "Key Difference" column and quiz yourself. If you can explain all 50+ pairs, you're in excellent shape.

---

[Back to Study Plan →](../00-study-plan/study-roadmap.md)
