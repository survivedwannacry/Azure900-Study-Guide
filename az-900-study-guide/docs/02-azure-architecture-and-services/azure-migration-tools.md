# 🚚 Azure Migration Tools

> **AZ-900 Domain:** Describe Azure Architecture and Services (35–40%)
> **Objective:** Describe migration options including Azure Migrate and Azure Data Box

---

## Why Migration Matters

Most organizations don't start in the cloud — they migrate from on-premises. Azure provides tools to make this transition smooth, whether you're moving servers, databases, web apps, or massive amounts of data.

---

## Azure Migrate

**Azure Migrate** is a centralized hub for discovering, assessing, and migrating on-premises resources to Azure.

### Key Capabilities

| Capability | What It Does |
|-----------|-------------|
| **Discovery and assessment** | Finds on-prem servers and evaluates Azure readiness |
| **Server migration** | Moves VMs (VMware, Hyper-V, physical) to Azure |
| **Database migration** | Migrates databases to Azure SQL or Cosmos DB |
| **Web app migration** | Moves web apps to Azure App Service |
| **Virtual desktop migration** | Migrates VDI to Azure Virtual Desktop |

### How It Works
1. **Discover** — Install an appliance on-prem that scans your environment
2. **Assess** — Review readiness reports, cost estimates, and dependency maps
3. **Migrate** — Execute the migration using integrated tools
4. **Optimize** — Right-size and optimize resources post-migration

### Integrated Tools
Azure Migrate integrates with both Microsoft tools and third-party tools (like Carbonite, Cloudamize, etc.) in a single dashboard.

---

## Azure Data Box

**Azure Data Box** is a physical data transfer service. Microsoft ships you a rugged storage device, you fill it with data, and ship it back. Microsoft uploads it to Azure.

### When to Use Data Box
- You have **terabytes to petabytes** of data to transfer
- Your internet bandwidth is too slow for network-based transfer
- You have **time constraints** or compliance requirements for data transfer
- You want to do an **initial bulk transfer** before ongoing sync

### Data Box Family

| Product | Storage Capacity | Form Factor |
|---------|:---------------:|-------------|
| **Data Box Disk** | Up to 35 TB | SSD disks shipped to you |
| **Data Box** | Up to 80 TB | Rugged appliance (ruggedized case) |
| **Data Box Heavy** | Up to 1 PB | Large wheeled device |

### Data Flow
1. Order a Data Box through the Azure portal
2. Microsoft ships the device to you
3. Copy your data to the device
4. Ship it back to Microsoft
5. Data is uploaded to your Azure Storage account
6. Device is securely wiped (NIST 800-88 standards)

### Import vs. Export
- **Import:** Move data from on-prem to Azure (most common)
- **Export:** Move data from Azure to on-prem (also supported)

---

## Azure Migrate vs. Azure Data Box

| Feature | Azure Migrate | Azure Data Box |
|---------|:------------:|:--------------:|
| **What it moves** | Servers, databases, apps | Raw data (files, blobs, disks) |
| **Transfer method** | Network (online) | Physical device (offline) |
| **Includes assessment** | Yes | No |
| **Best for** | Server/app migration | Bulk data transfer |
| **Data volume** | Any | Terabytes to petabytes |

---

## 🎯 Exam-Focused Notes

> **High-yield fact:** Azure Migrate = discover + assess + migrate (online, server/app focused). Azure Data Box = physical device for bulk data transfer (offline).

> **Common trap:** Data Box is for *data*, not for migrating running servers or applications. Use Azure Migrate for that.

> **Don't confuse:** Azure Data Box (physical device) vs. AzCopy (command-line network transfer). Data Box is offline; AzCopy is online.

---

## Mini Recap

- **Azure Migrate:** Central hub for discovering, assessing, and migrating servers, databases, and apps to Azure
- **Azure Data Box:** Physical device for offline bulk data transfer (up to 1 PB)
- Use Azure Migrate when migrating workloads (VMs, apps, databases)
- Use Azure Data Box when transferring massive data sets with limited bandwidth

---

## ✅ Practice Questions

1. **A company wants to assess which on-premises servers are ready for Azure migration. Which tool should they use?**
   - A) Azure Data Box
   - B) Azure Migrate
   - C) AzCopy
   - D) Azure Storage Explorer

   <details><summary>Answer</summary>B — Azure Migrate provides discovery and readiness assessment for on-prem servers.</details>

2. **An organization needs to transfer 200 TB of archival data to Azure, but their internet connection is too slow. What should they use?**
   - A) Azure Migrate
   - B) Azure File Sync
   - C) Azure Data Box Heavy
   - D) ExpressRoute

   <details><summary>Answer</summary>C — Data Box Heavy supports up to 1 PB of offline data transfer via a physical device.</details>

---

[← Previous: Azure Identity and Security](azure-identity-and-security.md) | [Next: Azure Cost Management →](../03-azure-management-and-governance/azure-cost-management.md)
