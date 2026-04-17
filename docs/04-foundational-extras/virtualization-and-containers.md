# 📦 Virtualization and Containers

> **⚠️ FOUNDATIONAL EXTRA** — Supporting background material, not a core AZ-900 exam objective.

---

## Virtualization

**Virtualization** is the technology that lets one physical machine run multiple virtual machines (VMs), each with its own operating system.

### How It Works
A **hypervisor** sits on top of the physical hardware and allocates CPU, memory, storage, and networking to each VM.

| Type | Name | Where It Runs | Examples |
|------|------|--------------|---------|
| **Type 1** | Bare-metal | Directly on hardware | Hyper-V, VMware ESXi |
| **Type 2** | Hosted | On top of an existing OS | VirtualBox, VMware Workstation |

Cloud providers use **Type 1 hypervisors** for maximum performance.

### Benefits
- Run multiple workloads on one physical server
- Isolate workloads from each other
- Quickly provision and decommission environments
- Snapshot and restore VMs

---

## Containers

**Containers** package an application and its dependencies into a lightweight, portable unit that runs consistently anywhere.

### VMs vs. Containers

| Feature | Virtual Machine | Container |
|---------|:--------------:|:---------:|
| **Includes** | Full OS + app | App + dependencies only |
| **Size** | Gigabytes | Megabytes |
| **Startup** | Minutes | Seconds |
| **Isolation** | Full (hardware-level via hypervisor) | Process-level (shares host OS kernel) |
| **Resource usage** | Heavy | Light |
| **Portability** | Less (tied to hypervisor) | High (runs anywhere with a container runtime) |

### Container Concepts

| Term | What It Is |
|------|-----------|
| **Container image** | A read-only template with the app and dependencies |
| **Container** | A running instance of an image |
| **Container registry** | A storage repository for images (e.g., Azure Container Registry, Docker Hub) |
| **Docker** | The most popular container platform |
| **Kubernetes** | An orchestration platform for managing many containers |

### In Azure

| Service | Use Case |
|---------|----------|
| **Azure Container Instances** | Run a container quickly without orchestration |
| **Azure Kubernetes Service** | Manage complex containerized applications |
| **Azure Container Apps** | Serverless container hosting |
| **Azure Container Registry** | Store and manage container images |

---

## Why This Matters for AZ-900

The exam tests your understanding of VMs vs. containers vs. serverless — knowing the underlying technology helps you answer "which compute option should this company use?" scenarios correctly.

---

[← Previous: Networking Basics](networking-basics.md) | [Next: APIs Explained →](apis-explained.md)
