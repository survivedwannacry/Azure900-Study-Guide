# 💾 Cheatsheet: Azure Storage Services

## Storage Services

| Service | Stores | Protocol | Use Case |
|---------|--------|----------|----------|
| **Blob Storage** | Unstructured data (files, images, backups) | REST API | Media, backups, big data |
| **Azure Files** | Managed file shares | SMB / NFS | Replace on-prem file servers |
| **Queue Storage** | Messages | REST API | Async processing, decoupling |
| **Table Storage** | Structured NoSQL (key-value) | REST API | Simple structured data |
| **Disk Storage** | Managed disks for VMs | Attached to VMs | OS and data disks |

## Access Tiers

| Tier | Frequency | Storage Cost | Access Cost | Min Retention | Offline? |
|------|:---------:|:----------:|:---------:|:----------:|:--------:|
| **Hot** | Frequent | 💰💰💰 | 💰 | None | No |
| **Cool** | Infrequent | 💰💰 | 💰💰 | 30 days | No |
| **Cold** | Rare | 💰 | 💰💰💰 | 90 days | No |
| **Archive** | Almost never | 💰 (lowest) | 💰💰💰💰 | 180 days | **Yes** |

> Archive = offline, requires rehydration (hours to access)

## Redundancy Options

| Option | Copies | Scope | Survives |
|--------|:------:|-------|----------|
| **LRS** | 3 | 1 datacenter | Hardware failure |
| **ZRS** | 3 | 3 zones in 1 region | Datacenter failure |
| **GRS** | 6 | 2 regions (LRS + LRS) | Regional disaster |
| **GZRS** | 6 | 2 regions (ZRS + LRS) | Zone + regional disaster |

> Add **RA-** prefix for read access to secondary: RA-GRS, RA-GZRS

## File Movement Tools

| Tool | Interface | Direction | Best For |
|------|:---------:|-----------|----------|
| **AzCopy** | CLI | To/from Azure | Bulk transfers, scripting |
| **Storage Explorer** | GUI | To/from Azure | Visual management |
| **Azure File Sync** | Agent | Azure ↔ on-prem | Hybrid file shares |

## Migration

| Tool | Method | Best For |
|------|--------|----------|
| **Azure Migrate** | Online (network) | Servers, databases, apps |
| **Azure Data Box** | Offline (physical device) | Bulk data (TBs to PBs) |
