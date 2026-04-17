# 🚧 What Beginners Usually Get Wrong

A curated list of the most common mistakes, misunderstandings, and exam traps — organized by how frequently they trip people up.

---

## Tier 1: Almost Everyone Gets These Wrong at First

### 1. "Private cloud means on-premises"
**Wrong.** A private cloud can be hosted by a third-party provider in *their* data center. The defining feature is that it's **dedicated to one organization** — not where it physically sits.

> **Analogy:** A private gym isn't just a gym in your house. It's any gym only you can use — even if it's across town.

### 2. "SaaS means the provider handles everything"
**Partially wrong.** The provider manages the application, platform, and infrastructure — but **you still own your data, accounts, and devices**. If you don't set up MFA on your Microsoft 365 accounts, that's your problem.

### 3. "Scalability and elasticity are the same thing"
**They're not.** Scalability is the *ability* to scale (can you add resources?). Elasticity is *automatic* scaling (does the system adjust on its own?). A car that can go 200 km/h has the capability (scalability). Cruise control that adjusts speed automatically is elasticity.

### 4. "Tags inherit from resource groups to resources"
**They don't.** This is one of the most tested facts on AZ-900. RBAC and Azure Policy inherit down the hierarchy. Tags do NOT. You must apply them explicitly or enforce them with Azure Policy.

### 5. "ExpressRoute is encrypted"
**It's not — by default.** ExpressRoute is a *private* connection (it doesn't go over the internet), but the traffic is NOT encrypted unless you specifically configure encryption over it. VPN Gateway IS encrypted by default (IPsec).

> **Memory trick:** VPN = **V**ery **P**rotected **N**etwork (encrypted, but over internet). ExpressRoute = **Express** lane (private, but not encrypted).

---

## Tier 2: Common on Practice Tests

### 6. "Azure DNS lets you buy domain names"
**No.** Azure DNS *hosts* DNS records. You buy domain names from a registrar (like GoDaddy, Namecheap). Then you point your domain to Azure DNS to manage the records.

> **Analogy:** Azure DNS is a phone directory that stores numbers. It doesn't give you a phone number — you get that somewhere else.

### 7. "VNet peering is transitive"
**It's not.** If VNet A peers with VNet B, and VNet B peers with VNet C — VNet A cannot automatically talk to VNet C. You need a direct peering between A and C.

> **Analogy:** Just because you're friends with Alice and Alice is friends with Bob doesn't mean you and Bob are friends. You'd need your own introduction.

### 8. "Archive storage is just cheaper storage"
**It's not just cheaper — it's offline.** You can't read Archive-tier data immediately. You must *rehydrate* it to Hot or Cool first, which can take up to 15 hours. This isn't a minor detail — the exam tests it directly.

### 9. "RBAC and Azure Policy do the same thing"
**They don't.**
- **RBAC** = WHO can do something (which user/group has permission)
- **Azure Policy** = WHAT is allowed (which configurations are permitted)
- **Resource Locks** = prevent specific ACTIONS regardless of who you are

| Tool | Question It Answers |
|------|-------------------|
| RBAC | "Can Jane create VMs?" |
| Azure Policy | "Can VMs be created in this region?" |
| Resource Lock | "Can this VM be deleted by anyone?" |

### 10. "Conditional Access is the same as MFA"
**It's not.** MFA is one *type* of enforcement. Conditional Access is the *policy engine* that decides when to require MFA (or block access, or require a compliant device). Conditional Access can require MFA, but it can also do much more.

> **Analogy:** MFA is a deadbolt lock. Conditional Access is the security guard who decides whether you need to use the deadbolt, show ID, or get turned away entirely — based on who you are and how you showed up.

---

## Tier 3: Subtle but Tested

### 11. "Azure Advisor and Azure Monitor are the same"
**Different tools.**
- **Azure Monitor** = collects data (metrics, logs) and triggers alerts
- **Azure Advisor** = analyzes your environment and gives *recommendations*
- Monitor tells you "CPU is at 95%." Advisor tells you "You should resize this VM."

### 12. "Availability zones and availability sets are the same"
**They protect against different things.**

| | Availability Zones | Availability Sets |
|---|---|---|
| **Protects against** | Datacenter failure | Hardware rack failure |
| **Scope** | Across datacenters in a region | Within a single datacenter |
| **Auto-scaling** | Used with Scale Sets | No auto-scaling |

### 13. "Management groups and resource groups are the same level"
**They're at completely different levels.**

```
Management Groups  ← governance across subscriptions
  └── Subscriptions  ← billing boundary
      └── Resource Groups  ← container for resources
          └── Resources  ← actual Azure services
```

Management groups sit *above* subscriptions. Resource groups sit *below* subscriptions.

### 14. "ReadOnly lock prevents writing data to a storage account"
**Wrong.** ReadOnly locks apply to the **management plane** (changing configuration), not the **data plane** (reading/writing actual data). You can still upload blobs to a storage account with a ReadOnly lock — you just can't change the account's settings.

### 15. "Entra ID is cloud Active Directory"
**Misleading.** Entra ID and on-premises AD DS serve different purposes and use different protocols:

| | Entra ID | AD DS (on-prem) |
|---|---|---|
| **Protocols** | OAuth, OIDC, SAML | Kerberos, NTLM, LDAP |
| **Structure** | Flat (no OUs, no GPOs) | Hierarchical (OUs, forests, domains) |
| **Primary use** | Cloud apps, SSO, MFA | Domain join, Group Policy |

If you need Kerberos/LDAP in the cloud without managing domain controllers → **Entra Domain Services**.

---

## Tier 4: Conceptual Traps

### 16. Mixing up cost tools

| If the question says... | The answer is... |
|------------------------|------------------|
| "Estimate the cost of a new deployment" | **Pricing Calculator** |
| "Compare on-prem costs to Azure" | **TCO Calculator** |
| "Monitor actual Azure spending" | **Cost Management** |
| "Get cost reduction recommendations" | **Azure Advisor (Cost category)** |

### 17. "Hybrid cloud = multi-cloud"
**No.**
- **Hybrid** = public cloud + private cloud (or on-premises)
- **Multi-cloud** = multiple public cloud providers (e.g., Azure + AWS)

### 18. Confusing Service Health levels

| Level | What It Shows |
|-------|-------------|
| **Azure Status** | Everything, everywhere (global public dashboard) |
| **Service Health** | Issues affecting **your** services in **your** regions |
| **Resource Health** | Status of **your specific** resources |

> **Analogy:** Azure Status is the evening news. Service Health is a notification that the road *you* drive on is closed. Resource Health is your car's check engine light.

### 19. "Ingress costs money"
**Usually not.** Inbound data (ingress) to Azure is generally **free**. Outbound data (egress) leaving Azure costs money. The exam tests this.

### 20. "Composite SLA is the highest individual SLA"
**It's the opposite.** Composite SLA = multiply individual SLAs together. The result is always **lower** than any single component.

```
99.9% × 99.9% = 99.8% (not 99.9%)
```

More dependencies → lower composite SLA. Add redundancy to improve it.

---

## Quick Self-Test

If you can explain all 20 of these correctly without looking, you're in strong shape for the exam. If any still confuse you, revisit the linked study material.

---

[Back to Study Plan →](../00-study-plan/study-roadmap.md)
