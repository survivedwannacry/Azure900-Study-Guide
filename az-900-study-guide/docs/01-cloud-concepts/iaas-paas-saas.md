# 🏗️ Cloud Service Types: IaaS, PaaS, SaaS

> **AZ-900 Domain:** Describe Cloud Concepts (25–30%)
> **Objective:** Describe cloud service types (IaaS, PaaS, SaaS) and use cases for each

---

## Overview

Cloud services are categorized by **how much the provider manages vs. how much you manage**. Think of it as a spectrum from "you build everything" to "you just use it."

```mermaid
graph LR
    A["IaaS<br/>You manage most"] --> B["PaaS<br/>Provider manages platform"] --> C["SaaS<br/>Provider manages almost all"]
    style A fill:#ffa94d,color:#fff
    style B fill:#69db7c,color:#fff
    style C fill:#4dabf7,color:#fff
```

---

## Infrastructure as a Service (IaaS)

**What it is:** The cloud provider gives you the basic building blocks — virtual machines, storage, networking. You manage everything from the OS up.

### Analogy
Renting an empty plot of land with utilities connected. You build whatever you want on it.

### What the provider manages
- Physical data center, network, hosts, storage hardware

### What you manage
- Operating system, middleware, runtime, applications, data

### Azure Examples
| Service | What It Does |
|---------|-------------|
| Azure Virtual Machines | Run Windows/Linux VMs |
| Azure Virtual Network | Create private networks |
| Azure Disk Storage | Attach storage disks to VMs |

### Use Cases
- **Lift and shift migration** — Move existing on-prem servers to the cloud as-is
- **Testing and development** — Quickly set up and tear down environments
- **Custom environments** — When you need full control over the OS and stack
- **Hosting websites** on VMs with custom configurations

---

## Platform as a Service (PaaS)

**What it is:** The provider manages the infrastructure AND the platform (OS, middleware, runtime). You focus only on your application and data.

### Analogy
Renting a fully furnished office. The building, electricity, furniture, and internet are handled. You bring your work.

### What the provider manages
- Everything in IaaS + operating system, middleware, runtime

### What you manage
- Applications and data

### Azure Examples
| Service | What It Does |
|---------|-------------|
| Azure App Service | Host web apps without managing VMs |
| Azure SQL Database | Managed database service |
| Azure Functions | Serverless code execution |
| Azure Cosmos DB | Globally distributed NoSQL database |

### Use Cases
- **Web app development** — Deploy apps without worrying about OS patching
- **Analytics and BI** — Use managed data platforms
- **Development frameworks** — Build on managed platforms with built-in features
- **API hosting** — Expose APIs without managing servers

---

## Software as a Service (SaaS)

**What it is:** The provider delivers a complete, ready-to-use application. You just sign in and use it.

### Analogy
Staying at a hotel. Everything is provided — bed, room service, cleaning. You just show up.

### What the provider manages
- Everything — infrastructure, platform, application

### What you manage
- Your data, user accounts, devices

### Examples
| Service | What It Does |
|---------|-------------|
| Microsoft 365 (Word, Excel, Teams) | Productivity suite |
| Outlook / Exchange Online | Email |
| Microsoft Dynamics 365 | CRM/ERP |
| OneDrive | Cloud storage |

### Use Cases
- **Email and collaboration** — Use ready-made productivity tools
- **CRM/ERP systems** — Manage customer relationships without building software
- **Any "just use it" scenario** — When you don't want to build or manage anything

---

## The Big Comparison Table

| Aspect | IaaS | PaaS | SaaS |
|--------|:----:|:----:|:----:|
| **You manage** | OS, apps, data | Apps, data | Data, accounts |
| **Provider manages** | Hardware | Hardware + platform | Everything |
| **Flexibility** | Highest | Medium | Lowest |
| **Management burden** | Highest | Medium | Lowest |
| **Cost control** | Most granular | Moderate | Subscription-based |
| **Use when** | Need full control | Want to focus on code | Want a ready product |
| **Azure example** | Azure VMs | Azure App Service | Microsoft 365 |

---

## Visual: The Pizza Analogy

A popular way to understand service models:

| | On-Premises | IaaS | PaaS | SaaS |
|---|---|---|---|---|
| 🍕 Pizza analogy | Make pizza at home | Buy dough, sauce, cheese — use someone's oven | Order a custom pizza | Eat at a restaurant |
| You handle | Everything | Toppings, cooking | Choosing toppings | Eating |
| Provider handles | Nothing | Oven, kitchen | Making + oven | Everything |

---

## 🎯 Exam-Focused Notes

> **High-yield fact:** IaaS = most flexible, most management. SaaS = least flexible, least management. PaaS = in between.

> **High-yield fact:** Azure VMs = IaaS. Azure App Service = PaaS. Microsoft 365 = SaaS.

> **Common trap:** Azure SQL Database is PaaS (managed), not IaaS. SQL Server on a VM would be IaaS.

> **Don't confuse:** PaaS and serverless. Serverless (like Azure Functions) is a *subset* of PaaS — both are managed platforms, but serverless adds event-driven, per-execution billing.

> **Common exam pattern:** "A company wants to deploy a web app without managing the operating system. Which service type?" → PaaS

> **Exam pattern:** "Which service model gives the customer the MOST flexibility?" → IaaS. "Which requires the LEAST management?" → SaaS.

> **Don't confuse these Azure services:**
>
> | Service | It's... | NOT... |
> |---------|---------|--------|
> | Azure SQL Database | PaaS | IaaS (that would be SQL Server on a VM) |
> | Azure Virtual Machines | IaaS | PaaS |
> | Azure App Service | PaaS | IaaS |
> | Microsoft 365 | SaaS | PaaS |
> | Azure Functions | Serverless (subset of PaaS) | IaaS |
> | Azure Cosmos DB | PaaS | SaaS |

---

## 🧠 Exam Essentials

> **Memorize:** IaaS = VMs, PaaS = App Service, SaaS = Microsoft 365 · What you manage in each model · The comparison table above

---

## Mini Recap

- **IaaS:** You get raw infrastructure. Maximum control, maximum responsibility.
- **PaaS:** You get a platform to build on. Focus on your code, not the OS.
- **SaaS:** You get a finished product. Just use it.
- As you go from IaaS → PaaS → SaaS, management decreases and convenience increases.
- Know the Azure service that maps to each model.

---

## ✅ Practice Questions

1. **A developer wants to deploy a web application without managing virtual machines or the operating system. Which cloud service type should they use?**
   - A) IaaS
   - B) PaaS
   - C) SaaS
   - D) On-premises

   <details><summary>Answer</summary>B — PaaS handles the infrastructure and platform. The developer only manages the application.</details>

2. **Which of the following is an example of SaaS?**
   - A) Azure Virtual Machines
   - B) Azure App Service
   - C) Microsoft 365
   - D) Azure Virtual Network

   <details><summary>Answer</summary>C — Microsoft 365 is a complete application delivered as a service.</details>

3. **In which service model does the customer have the MOST control over the environment?**
   - A) SaaS
   - B) PaaS
   - C) IaaS
   - D) All provide equal control

   <details><summary>Answer</summary>C — IaaS gives the most control — you manage the OS and everything above it.</details>

4. **Azure SQL Database is an example of which service model?**
   - A) IaaS
   - B) PaaS
   - C) SaaS
   - D) Hybrid

   <details><summary>Answer</summary>B — Azure SQL Database is a fully managed database platform (PaaS). You don't manage the OS or SQL Server installation.</details>

---

[← Previous: Benefits of Cloud](benefits-of-cloud.md) | [Next: Azure Regions and Zones →](../02-azure-architecture-and-services/azure-regions-and-zones.md)
