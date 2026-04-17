# 💾 Azure Storage Services

> **AZ-900 Domain:** Describe Azure Architecture and Services (35–40%)
> **Objective:** Describe Azure storage services, tiers, redundancy, account options, file movement tools, and migration options

---

## Azure Storage Account

A **storage account** provides a unique namespace for your Azure Storage data, accessible from anywhere via HTTP/HTTPS. All data is encrypted at rest.

### Storage Account Types

| Type | Supports | Use Case |
|------|---------|----------|
| **Standard general-purpose v2** | Blob, File, Queue, Table, Data Lake | Default recommendation for most scenarios |
| **Premium block blobs** | Block blobs only | Low-latency, high-transaction workloads |
| **Premium file shares** | Azure Files only | Enterprise file share applications |
| **Premium page blobs** | Page blobs only | VM disks requiring premium performance |

> **Exam tip:** Standard general-purpose v2 is the recommended default for most use cases.

---

## Azure Storage Services

| Service | What It Stores | Use Case |
|---------|---------------|----------|
| **Azure Blob Storage** | Unstructured data (files, images, videos, backups) | Media storage, backups, big data analytics |
| **Azure Files** | Managed file shares (SMB/NFS protocol) | Replace on-premises file servers, shared config files |
| **Azure Queue Storage** | Messages for asynchronous processing | Decoupling application components |
| **Azure Table Storage** | Structured NoSQL data (key-value pairs) | Simple data storage, configuration data |
| **Azure Disk Storage** | Managed disks for VMs | OS disks, data disks for virtual machines |

### Azure Blob Storage — Blob Types

| Blob Type | Use Case |
|-----------|----------|
| **Block blobs** | Files, documents, media (most common) |
| **Append blobs** | Log files (optimized for append operations) |
| **Page blobs** | VM disks (random read/write access) |

---

## Storage Tiers (Access Tiers)

Azure Blob Storage offers different **access tiers** based on how frequently you access data. Less frequent access = lower storage cost but higher access cost.

| Tier | Access Frequency | Storage Cost | Access Cost | Min Retention |
|------|:----------------:|:------------:|:-----------:|:-------------:|
| **Hot** | Frequent | Highest | Lowest | None |
| **Cool** | Infrequent (stored ≥30 days) | Lower | Higher | 30 days |
| **Cold** | Rarely accessed (stored ≥90 days) | Even lower | Even higher | 90 days |
| **Archive** | Almost never accessed (stored ≥180 days) | Lowest | Highest | 180 days |

### Key Facts About Archive Tier
- Data is stored **offline** — it's not immediately accessible
- To read archive data, you must **rehydrate** it first (move to hot or cool tier)
- Rehydration can take **hours** (up to 15 hours for standard priority)
- Best for compliance data, long-term backups, raw data you rarely need

> **Exam trap:** Archive tier has the lowest storage cost but the highest access cost. Data is offline and must be rehydrated.

---

## Storage Redundancy

Azure automatically replicates your data for protection. You choose the redundancy level.

### Within a Single Region

| Option | Copies | Where | Protects Against |
|--------|:------:|-------|-----------------|
| **LRS (Locally Redundant Storage)** | 3 | Same datacenter | Hardware failure |
| **ZRS (Zone-Redundant Storage)** | 3 | Across 3 availability zones | Datacenter failure |

### Across Regions

| Option | Copies | Where | Protects Against |
|--------|:------:|-------|-----------------|
| **GRS (Geo-Redundant Storage)** | 6 | 3 local (LRS) + 3 in paired region (LRS) | Regional disaster |
| **GZRS (Geo-Zone-Redundant Storage)** | 6 | 3 across zones (ZRS) + 3 in paired region (LRS) | Zone + regional disaster |

> Add **RA-** prefix (RA-GRS, RA-GZRS) for **read access** to the secondary region at all times (not just during failover).

### Redundancy Comparison

| Feature | LRS | ZRS | GRS | GZRS |
|---------|:---:|:---:|:---:|:----:|
| **Durability** | 11 nines | 12 nines | 16 nines | 16 nines |
| **Survives datacenter failure** | No | Yes | Yes | Yes |
| **Survives regional failure** | No | No | Yes | Yes |
| **Cost** | Lowest | Medium | Higher | Highest |

---

## File Movement Tools

| Tool | What It Does | Use Case |
|------|-------------|----------|
| **AzCopy** | Command-line tool for copying data to/from Azure Storage | Bulk data transfers, scripting |
| **Azure Storage Explorer** | GUI application for managing Azure Storage | Browse, upload, download, manage storage visually |
| **Azure File Sync** | Syncs Azure Files with on-premises Windows servers | Centralize file shares while keeping local cache |

### AzCopy vs. Storage Explorer vs. File Sync

| Feature | AzCopy | Storage Explorer | Azure File Sync |
|---------|:------:|:----------------:|:--------------:|
| **Interface** | CLI | GUI (desktop app) | Agent-based sync |
| **Direction** | To/from Azure, between accounts | To/from Azure | Azure ↔ on-prem |
| **Automation** | Yes (scriptable) | No | Continuous sync |
| **Best for** | Automation, bulk transfers | Visual management | Hybrid file shares |

---

## Migration Options

| Tool | What It Does | Use Case |
|------|-------------|----------|
| **Azure Migrate** | Discover, assess, and migrate on-prem servers, databases, web apps, and virtual desktops to Azure | Planned cloud migration |
| **Azure Data Box** | Physical device shipped to your datacenter for offline bulk data transfer | Large data sets (TBs), limited bandwidth |

### Azure Migrate Features
- **Discovery and assessment:** Find on-prem servers and assess readiness
- **Server migration:** Move VMs to Azure
- **Database migration:** Migrate databases to Azure SQL
- **Web app migration:** Move web apps to Azure App Service
- **Integrated tools hub:** Central dashboard for migration tracking

### Azure Data Box Family
| Product | Capacity | Use Case |
|---------|----------|----------|
| **Data Box Disk** | Up to 35 TB | Smaller transfers |
| **Data Box** | Up to 80 TB | Medium transfers |
| **Data Box Heavy** | Up to 1 PB | Massive transfers |

> **Exam tip:** Data Box is for when you have too much data to transfer over the network (slow bandwidth or time constraints). Microsoft ships you a physical device.

---

## Common Confusions — Storage Edition

| Confused Pair | How to Tell Them Apart |
|--------------|----------------------|
| **Blob Storage vs. Azure Files** | Blob = unstructured objects (images, backups, videos) via REST API. Files = file shares accessed via SMB/NFS (like a network drive). |
| **Cool vs. Cold vs. Archive** | Cool = 30-day min, online. Cold = 90-day min, online. Archive = 180-day min, **offline** (must rehydrate). |
| **LRS vs. ZRS** | LRS = 3 copies in 1 datacenter (cheapest, least durable). ZRS = 3 copies across 3 availability zones (survives DC failure). |
| **GRS vs. RA-GRS** | GRS = secondary region copy exists but you can't read it until failover. RA-GRS = you CAN read from secondary anytime. |
| **AzCopy vs. Storage Explorer** | AzCopy = CLI, scriptable, for automation. Storage Explorer = GUI desktop app, for visual management. |
| **Azure Migrate vs. Data Box** | Migrate = online migration of servers/apps/databases. Data Box = offline physical device for bulk data (TBs–PBs). |
| **Azure File Sync vs. AzCopy** | File Sync = continuous background sync between on-prem and Azure. AzCopy = one-time or scripted transfer. |

> **Analogy for tiers:** Think of a library. Hot tier = books on your desk (instant access, expensive desk space). Cool tier = books on the shelf nearby. Cold tier = books in storage room down the hall. Archive tier = books in an offsite warehouse — you have to request them and wait hours for delivery.

---

## 🎯 Exam-Focused Notes

> **High-yield fact:** Know the four access tiers: Hot, Cool, Cold, Archive. Archive is offline and requires rehydration.

> **High-yield fact:** LRS = 3 copies in one datacenter. ZRS = 3 copies across zones. GRS = 6 copies across regions.

> **High-yield fact:** AzCopy = CLI. Storage Explorer = GUI. Azure File Sync = on-prem ↔ Azure sync.

> **Common trap:** GRS replicates to the paired region, but you can't read from the secondary unless you use RA-GRS.

> **Don't confuse:** Azure Migrate (online assessment + migration) vs. Azure Data Box (physical device for bulk offline transfer).

---

## Mini Recap

- Azure storage account = unique namespace for Blob, File, Queue, Table, Disk storage
- Access tiers: Hot (frequent) → Cool (30 days) → Cold (90 days) → Archive (180 days, offline)
- Redundancy: LRS < ZRS < GRS < GZRS (more copies = more protection = more cost)
- File tools: AzCopy (CLI), Storage Explorer (GUI), File Sync (on-prem sync)
- Migration: Azure Migrate (online), Data Box (offline/physical)

---

## ✅ Practice Questions

1. **Which storage tier has the lowest storage cost but requires rehydration to access data?**
   - A) Hot
   - B) Cool
   - C) Cold
   - D) Archive

   <details><summary>Answer</summary>D — Archive tier stores data offline at the lowest cost, but requires rehydration to read.</details>

2. **A company needs to transfer 50 TB of data to Azure but has limited internet bandwidth. What should they use?**
   - A) AzCopy
   - B) Azure File Sync
   - C) Azure Data Box
   - D) Azure Storage Explorer

   <details><summary>Answer</summary>C — Azure Data Box is a physical device for large offline data transfers.</details>

3. **Which redundancy option stores copies across availability zones AND a secondary region?**
   - A) LRS
   - B) ZRS
   - C) GRS
   - D) GZRS

   <details><summary>Answer</summary>D — GZRS combines zone-redundancy (ZRS) locally with geo-redundancy to a paired region.</details>

---

[← Previous: Azure Networking](azure-networking.md) | [Next: Azure Identity and Security →](azure-identity-and-security.md)
