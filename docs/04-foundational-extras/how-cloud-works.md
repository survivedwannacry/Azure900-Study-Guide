# 🔧 How Cloud Computing Works Under the Hood

> **⚠️ FOUNDATIONAL EXTRA** — This is supporting background material, not a core AZ-900 exam objective. It helps you understand *why* cloud services work the way they do.

---

## The Physical Reality

Cloud computing runs on physical hardware in data centers around the world. There's nothing magical about it — "the cloud" is just someone else's computers, managed at massive scale.

### What's Inside a Data Center
- **Thousands of servers** in racks (standard 19-inch racks)
- **Storage arrays** (hard drives and SSDs in large clusters)
- **Networking equipment** (routers, switches, load balancers)
- **Cooling systems** (data centers generate enormous heat)
- **Redundant power** (generators, UPS systems, multiple power feeds)
- **Physical security** (biometrics, cameras, mantrap entries)

---

## How You Get "Your Own Server" (Virtualization)

The key technology that makes cloud computing possible is **virtualization**.

A **hypervisor** is software that creates and runs virtual machines. It sits between the physical hardware and the VMs, dividing one physical server into multiple virtual ones.

```
Physical Server Hardware
    └── Hypervisor
        ├── VM 1 (Customer A - Windows Server)
        ├── VM 2 (Customer B - Ubuntu Linux)
        └── VM 3 (Customer C - Red Hat Linux)
```

Each VM thinks it has its own CPU, memory, storage, and network — but they're sharing the same physical machine. This is called **multi-tenancy**.

---

## How Your Request Reaches Azure

1. You type `portal.azure.com` in your browser
2. **DNS** translates that domain name to an IP address
3. Your request travels through your ISP → the internet → Microsoft's network
4. **Load balancers** route your request to a healthy server
5. **Azure Resource Manager** processes your request (create VM, check status, etc.)
6. The response travels back to your browser

---

## How Cloud Providers Achieve Scale

| Technique | What It Does |
|-----------|-------------|
| **Virtualization** | Run multiple VMs on one physical server |
| **Containerization** | Run multiple apps sharing one OS |
| **Software-defined networking** | Program network behavior in software, not hardware |
| **Automation** | Provision thousands of resources without human intervention |
| **Global distribution** | Data centers on every continent for low latency |
| **Economies of scale** | Buying millions of servers reduces per-unit cost |

---

## Why This Matters for AZ-900

Understanding the physical layer helps you grasp:
- Why **regions** and **availability zones** exist (they're actual geographic locations)
- Why **redundancy** has different levels (LRS = one datacenter, ZRS = multiple buildings)
- Why **latency** depends on how close you are to the datacenter
- Why the **shared responsibility model** makes sense (Microsoft controls the building, you control your data)

---

[Next: Networking Basics →](networking-basics.md)
