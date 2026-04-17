# 🌍 Azure Regions, Availability Zones, and Datacenters

> **AZ-900 Domain:** Describe Azure Architecture and Services (35–40%)
> **Objective:** Describe Azure regions, region pairs, sovereign regions, availability zones, and datacenters

---

## Azure Datacenters

A **datacenter** is a physical building filled with servers, networking equipment, storage, and cooling systems. Azure has hundreds of datacenters worldwide.

- You typically don't interact with individual datacenters directly
- Datacenters are grouped into **regions**

---

## Azure Regions

A **region** is a geographical area containing **one or more datacenters** that are nearby and connected with a low-latency network.

**Examples:** East US, West Europe, Southeast Asia, Brazil South

### Why Regions Matter
- **Performance:** Deploy closer to your users for lower latency
- **Compliance:** Some regulations require data to stay in a specific country/region
- **Pricing:** Costs can vary between regions
- **Service availability:** Not all services are available in every region

> There are 60+ Azure regions across 140+ countries.

---

## Availability Zones

An **availability zone** is a **physically separate datacenter within a region**. Each zone has its own power, cooling, and networking.

**Purpose:** Protect against datacenter-level failures. If one zone goes down, others continue running.

| Feature | Detail |
|---------|--------|
| **Minimum zones per region** | 3 (when available) |
| **Connected by** | High-speed, private fiber |
| **Use case** | Run critical workloads across multiple zones for high availability |
| **Not every region has them** | Some regions don't support availability zones |

### How to Use Availability Zones

| Category | How It Works | Example |
|----------|-------------|---------|
| **Zonal services** | You pin a resource to a specific zone | A VM in Zone 1 |
| **Zone-redundant services** | The platform automatically replicates across zones | Zone-redundant SQL Database |

```mermaid
graph TB
    Region["Azure Region (e.g., East US)"]
    Region --> AZ1["Availability Zone 1<br/>🏢 Datacenter A"]
    Region --> AZ2["Availability Zone 2<br/>🏢 Datacenter B"]
    Region --> AZ3["Availability Zone 3<br/>🏢 Datacenter C"]
```

---

## Region Pairs

A **region pair** is two Azure regions within the same geography that are **paired together for disaster recovery**.

**Examples:**
| Region 1 | Region 2 |
|----------|----------|
| East US | West US |
| North Europe (Ireland) | West Europe (Netherlands) |
| Southeast Asia | East Asia |

### Why Region Pairs Matter
- **Disaster recovery:** If one region goes down, the paired region is prioritized for recovery
- **Planned maintenance:** Azure updates one region in a pair at a time (never both simultaneously)
- **Data residency:** Both regions are in the same geography for compliance
- **Replication:** Some services (like geo-redundant storage) automatically replicate to the paired region

> **Exam tip:** Region pairs are assigned by Azure — you don't choose your pair. They're always 300+ miles apart.

---

## Sovereign Regions

**Sovereign regions** are physically and logically isolated instances of Azure that meet specific compliance and legal requirements. They are **separate from the main Azure public cloud**.

| Sovereign Cloud | Who It's For | Example Regions |
|-----------------|-------------|-----------------|
| **Azure Government** | US government agencies and partners | US Gov Virginia, US Gov Arizona |
| **Azure China** | Operated by 21Vianet (not directly by Microsoft) | China East, China North |

### Key Facts
- Sovereign regions have their own portals and endpoints
- Data never leaves the sovereign boundary
- Available only to screened/qualified organizations
- Meet specific government compliance requirements (FedRAMP, etc.)

---

## How It All Fits Together

```mermaid
graph TB
    Globe["🌐 Azure Global Infrastructure"]
    Globe --> Geo1["Geography: Americas"]
    Globe --> Geo2["Geography: Europe"]
    Geo1 --> R1["Region: East US"]
    Geo1 --> R2["Region: West US"]
    Geo2 --> R3["Region: North Europe"]
    Geo2 --> R4["Region: West Europe"]
    R1 --> AZ1["Zone 1"]
    R1 --> AZ2["Zone 2"]
    R1 --> AZ3["Zone 3"]
    AZ1 --> DC1["Datacenter(s)"]
```

**Hierarchy:** Geography → Region Pair → Region → Availability Zone → Datacenter

---

## Common Confusions — Infrastructure Edition

| Confused Pair | Key Difference |
|--------------|---------------|
| **Availability Zone vs. Availability Set** | Zone = physically separate datacenter (survives DC failure). Set = logical grouping of VMs across racks within one DC (survives rack failure). |
| **Region vs. Availability Zone** | Region = geographic area (East US). Zone = a datacenter within that region (Zone 1, 2, 3). |
| **Region Pair vs. Availability Zone** | Zones protect within a region. Region pairs protect across regions (DR for entire region failure). |
| **Region vs. Geography** | Region = one location (West Europe). Geography = a broader area containing region pairs (Europe). |
| **Azure Government vs. standard Azure in US regions** | Government = physically and logically isolated sovereign cloud for US gov. Standard US regions are public cloud available to anyone. |

> **Analogy:** Think of a city. A **datacenter** is one office building. An **availability zone** is a different building across town (same city, separate power grid). A **region** is the entire city. A **region pair** is a sister city 300 miles away that takes over if your city has a natural disaster. A **sovereign region** is a military base — completely separate, restricted access, different rules.

---

## 🎯 Exam-Focused Notes

> **High-yield fact:** A region is a geographic area with one or more datacenters. An availability zone is a physically separate datacenter within a region.

> **High-yield fact:** Region pairs are used for disaster recovery. Azure never updates both regions in a pair at the same time.

> **Common trap:** Availability zones protect against datacenter failure *within* a region. Region pairs protect against an *entire region* going down.

> **Don't confuse:** Availability zones (physical isolation within a region) vs. availability sets (logical grouping of VMs within a datacenter — covered in compute).

---

## 🧠 Exam Essentials

> **Memorize:** Minimum 3 availability zones per region (when supported) · Region pairs are 300+ miles apart · Sovereign regions: Azure Government, Azure China

---

## Mini Recap

- **Datacenter:** Physical facility with servers
- **Region:** Geographic area with 1+ datacenters
- **Availability Zone:** Physically separate datacenter within a region (min 3)
- **Region Pair:** Two paired regions for disaster recovery
- **Sovereign Region:** Isolated cloud for government/compliance needs
- Deploy across zones for high availability, across region pairs for disaster recovery

---

## ✅ Practice Questions

1. **What is the minimum number of availability zones in an Azure region that supports them?**
   - A) 1
   - B) 2
   - C) 3
   - D) 5

   <details><summary>Answer</summary>C — Regions that support availability zones have a minimum of 3.</details>

2. **A company needs to ensure their application survives a complete regional failure. What should they use?**
   - A) Availability zones
   - B) A region pair
   - C) A single datacenter
   - D) A resource group

   <details><summary>Answer</summary>B — Region pairs provide disaster recovery across geographically separated regions.</details>

3. **Which sovereign region is operated by 21Vianet rather than Microsoft?**
   - A) Azure Government
   - B) Azure China
   - C) Azure Germany
   - D) Azure EU

   <details><summary>Answer</summary>B — Azure China is operated by 21Vianet to comply with Chinese regulations.</details>

---

[← Previous: IaaS, PaaS, SaaS](../01-cloud-concepts/iaas-paas-saas.md) | [Next: Azure Hierarchy →](azure-hierarchy.md)
