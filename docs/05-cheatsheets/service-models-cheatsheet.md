# 🏗️ Cheatsheet: Service Models (IaaS / PaaS / SaaS)

## At a Glance

| | IaaS | PaaS | SaaS |
|---|---|---|---|
| **You manage** | OS, runtime, apps, data | Apps, data | Data, accounts |
| **Provider manages** | Hardware, virtualization | Hardware + OS + runtime | Everything |
| **Azure example** | VMs, VNets, Disk Storage | App Service, Azure SQL DB, Functions | Microsoft 365, Dynamics 365 |
| **Flexibility** | Highest | Medium | Lowest |
| **Management burden** | Highest | Medium | Lowest |
| **Cost control** | Most granular | Moderate | Subscription-based |

## Responsibility Stack

| Layer | On-Prem | IaaS | PaaS | SaaS |
|-------|:-------:|:----:|:----:|:----:|
| **Data** | 👤 | 👤 | 👤 | 👤 |
| **Applications** | 👤 | 👤 | 👤 | ☁️ |
| **Runtime** | 👤 | 👤 | ☁️ | ☁️ |
| **Operating System** | 👤 | 👤 | ☁️ | ☁️ |
| **Virtualization** | 👤 | ☁️ | ☁️ | ☁️ |
| **Servers** | 👤 | ☁️ | ☁️ | ☁️ |
| **Networking** | 👤 | ☁️ | ☁️ | ☁️ |
| **Physical DC** | 👤 | ☁️ | ☁️ | ☁️ |

> 👤 = Customer manages · ☁️ = Provider manages

## Azure Service Classification

Know which model each service belongs to — the exam tests this directly:

| Service | Model | Why |
|---------|:-----:|-----|
| Azure Virtual Machines | IaaS | You manage the OS and everything above it |
| Azure Virtual Network | IaaS | You configure the network yourself |
| Azure Disk Storage | IaaS | Raw storage attached to VMs you manage |
| Azure App Service | PaaS | Deploy code, Microsoft manages the OS/runtime |
| Azure SQL Database | PaaS | Managed database, no OS to patch |
| Azure Functions | Serverless/PaaS | Event-driven, fully managed execution |
| Azure Cosmos DB | PaaS | Managed NoSQL database |
| Azure Kubernetes Service | PaaS | Managed container orchestration |
| Microsoft 365 | SaaS | Complete application you subscribe to |
| Microsoft Dynamics 365 | SaaS | CRM/ERP application |

## Scenario Quick-Match

| If the question says... | The answer is... |
|------------------------|------------------|
| "Full OS control" or "lift-and-shift" | IaaS |
| "Deploy code without managing servers" | PaaS |
| "Ready-to-use application" or "subscribe to software" | SaaS |
| "Customer manages the operating system" | IaaS |
| "Provider manages the application" | SaaS |
| "No server management, event-driven" | Serverless (subset of PaaS) |
| "Managed database with no OS patching" | PaaS |

## Common Traps

| Trap | Reality |
|------|---------|
| "Azure SQL Database is IaaS" | It's PaaS. SQL Server installed on a VM would be IaaS. |
| "Serverless means PaaS" | Serverless is a subset of PaaS with per-execution billing. They're related but not identical. |
| "SaaS = provider handles everything" | You still own data, accounts, and devices even in SaaS. |
| "PaaS means less secure" | PaaS can be more secure — Microsoft patches the OS for you, reducing your attack surface. |
