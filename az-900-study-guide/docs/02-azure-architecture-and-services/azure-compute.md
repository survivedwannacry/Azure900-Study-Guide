# 🖥️ Azure Compute Services

> **AZ-900 Domain:** Describe Azure Architecture and Services (35–40%)
> **Objective:** Describe compute types (VMs, containers, functions), VM options, hosting options, resource requirements

---

## What Is Azure Compute?

Azure Compute is an on-demand computing service that provides processing power for running applications. Azure offers multiple compute types depending on your needs.

---

## Compute Types Overview

| Compute Type | What It Is | Best For | Azure Service |
|-------------|-----------|----------|---------------|
| **Virtual Machines** | Full server in the cloud | Lift-and-shift, full OS control | Azure VMs |
| **Containers** | Lightweight, isolated app environments | Microservices, portable apps | Azure Container Instances, AKS |
| **Serverless / Functions** | Event-driven code, no server management | APIs, event processing, automation | Azure Functions |

---

## Virtual Machines (VMs)

A **virtual machine** is a software emulation of a physical computer. You choose the OS, install software, and control everything — just like a physical server, but running in Azure's datacenter.

### VM Options

| Option | What It Is | Use Case |
|--------|-----------|----------|
| **Azure Virtual Machines** | Standard cloud VMs (Windows or Linux) | General-purpose workloads |
| **VM Scale Sets** | Group of identical VMs that auto-scale | High-traffic web apps, batch processing |
| **Availability Sets** | Logical grouping to protect against hardware failures | Ensuring VMs aren't all on the same rack |
| **Azure Virtual Desktop** | Cloud-based desktop (Windows 10/11 multi-session) | Remote workers, BYOD scenarios |

### VM Scale Sets vs. Availability Sets

| Feature | VM Scale Sets | Availability Sets |
|---------|:------------:|:-----------------:|
| **Auto-scaling** | Yes | No |
| **Identical VMs** | Yes (from same image) | Not required |
| **Purpose** | Scale out to handle demand | Protect against hardware failures |
| **Managed** | Automatically distributes across fault/update domains | You place VMs into the set |

### Availability Sets: Key Concepts

| Concept | What It Is |
|---------|-----------|
| **Fault Domain** | A group of VMs that share the same physical rack (power + network). Spreading across FDs protects against rack failure. |
| **Update Domain** | A group of VMs that can be rebooted at the same time during maintenance. Spreading across UDs avoids all-at-once reboots. |

> Default: Up to 3 fault domains and up to 20 update domains.

### VM Resource Requirements

When you create a VM, you must specify:
- **Size** (CPU cores, RAM, storage performance)
- **Region** (where it runs)
- **OS image** (Windows, Ubuntu, Red Hat, etc.)
- **Storage** (OS disk, data disks)
- **Networking** (virtual network, subnet, IP address, NSG)

---

## Containers

**Containers** package an application and its dependencies into a lightweight, portable unit. Unlike VMs, containers share the host OS and start in seconds.

| | VMs | Containers |
|---|---|---|
| **Includes** | Full OS + app | App + dependencies only |
| **Startup time** | Minutes | Seconds |
| **Size** | Gigabytes | Megabytes |
| **Isolation** | Full (hypervisor) | Process-level |
| **Best for** | Legacy apps, full OS control | Microservices, modern apps |

### Azure Container Services

| Service | What It Does |
|---------|-------------|
| **Azure Container Instances (ACI)** | Run containers without managing servers (simplest option) |
| **Azure Kubernetes Service (AKS)** | Orchestrate and manage large-scale container deployments |
| **Azure Container Apps** | Serverless container hosting with auto-scaling |

---

## Azure Functions (Serverless)

**Azure Functions** is a serverless compute service that runs small pieces of code ("functions") in response to events.

| Feature | Detail |
|---------|--------|
| **Trigger** | HTTP request, timer, message queue, database change, etc. |
| **Billing** | Pay per execution + execution time |
| **Idle cost** | Zero (if no executions) |
| **Management** | No server or OS management needed |
| **Languages** | C#, JavaScript, Python, Java, PowerShell, and more |

> **Serverless ≠ no servers.** Servers exist — you just don't see or manage them.

---

## Hosting Options for Applications

| Hosting Option | Service Type | Best For |
|---------------|:----------:|---------|
| **Virtual Machines** | IaaS | Full control, custom environments |
| **Azure App Service** | PaaS | Web apps, APIs, mobile backends |
| **Azure Container Instances** | PaaS | Quick container deployments |
| **Azure Kubernetes Service** | PaaS | Complex container orchestration |
| **Azure Functions** | Serverless | Event-driven, short-lived tasks |

### Azure App Service

A PaaS offering for hosting web apps, REST APIs, and mobile backends.

| Feature | Detail |
|---------|--------|
| **Supports** | .NET, Node.js, Java, Python, PHP, Ruby |
| **Built-in** | Auto-scaling, CI/CD integration, custom domains, SSL |
| **No VM management** | Microsoft handles OS patching and infrastructure |
| **Deployment slots** | Test in staging before swapping to production |

---

## Azure Virtual Desktop (AVD)

A cloud-hosted desktop and app virtualization service.

| Feature | Detail |
|---------|--------|
| **Multi-session Windows** | Multiple users share one VM (Windows 10/11 Enterprise multi-session) |
| **Works anywhere** | Access from any device with an internet connection |
| **Security** | Data stays in the cloud, not on user devices |
| **Use case** | Remote work, BYOD, contractor access |
| **Cost savings** | Multi-session reduces VM count needed |

---

## Common Confusions — Compute Edition

| Confused Pair | Key Difference |
|--------------|---------------|
| **VM Scale Sets vs. Availability Sets** | Scale Sets = auto-scale (add/remove VMs). Availability Sets = distribute across fault/update domains (no auto-scale). |
| **ACI vs. AKS** | ACI = run one container quickly, no orchestration. AKS = manage many containers with Kubernetes orchestration. |
| **Azure Functions vs. App Service** | Functions = event-driven, pay-per-execution, short tasks. App Service = always-on web hosting, PaaS. |
| **Containers vs. VMs** | Containers = share host OS, MB-sized, start in seconds. VMs = full OS, GB-sized, start in minutes. |
| **Azure Virtual Desktop vs. Azure VMs** | AVD = cloud desktops for end users (multi-session Windows). VMs = general-purpose servers for workloads. |

> **Analogy for compute options:** Think of cooking. Azure VMs = building your own kitchen from scratch (full control). App Service = cooking in a fully equipped rental kitchen (you bring the recipe). Azure Functions = ordering room service (you just say what you want and pay per dish). Containers = bringing your own portable kitchen kit that works anywhere.

---

## 🎯 Exam-Focused Notes

> **High-yield fact:** VMs = IaaS, App Service = PaaS, Azure Functions = Serverless. Know which is which.

> **High-yield fact:** VM Scale Sets auto-scale. Availability Sets protect against hardware failures. They are different things.

> **High-yield fact:** Azure Virtual Desktop supports multi-session Windows 10/11 — this is unique to Azure.

> **Common trap:** Containers are NOT VMs. They share the host OS and are much lighter.

> **Don't confuse:** Azure Container Instances (simple, single-container runs) vs. Azure Kubernetes Service (complex orchestration for many containers).

---

## 🧠 Exam Essentials

> **Memorize:** VM Scale Sets = auto-scale · Availability Sets = fault/update domains · Azure Functions = pay per execution · AVD = multi-session Windows 10/11

---

## Mini Recap

- **VMs:** Full servers in the cloud (IaaS). You manage the OS.
- **VM Scale Sets:** Auto-scaling groups of identical VMs.
- **Availability Sets:** Protect VMs across fault and update domains.
- **Containers:** Lightweight, fast, portable app packaging. Use ACI or AKS.
- **Azure Functions:** Serverless, event-driven, pay-per-execution.
- **App Service:** PaaS for web apps — no VM management.
- **Azure Virtual Desktop:** Cloud desktops with multi-session Windows.

---

## ✅ Practice Questions

1. **Which Azure service automatically scales identical VMs based on demand?**
   - A) Availability Sets
   - B) VM Scale Sets
   - C) Azure Virtual Desktop
   - D) Azure Functions

   <details><summary>Answer</summary>B — VM Scale Sets provide auto-scaling of identical VM instances.</details>

2. **A company wants to run a small, event-triggered piece of code without managing any servers. What should they use?**
   - A) Azure Virtual Machines
   - B) Azure App Service
   - C) Azure Functions
   - D) Azure Kubernetes Service

   <details><summary>Answer</summary>C — Azure Functions is serverless, event-driven, and requires no server management.</details>

3. **What is the primary difference between containers and virtual machines?**
   - A) Containers include a full operating system
   - B) Containers share the host OS and are more lightweight
   - C) VMs start faster than containers
   - D) Containers require more storage than VMs

   <details><summary>Answer</summary>B — Containers share the host OS kernel, making them lighter and faster to start than VMs.</details>

---

[← Previous: Azure Hierarchy](azure-hierarchy.md) | [Next: Azure Networking →](azure-networking.md)
