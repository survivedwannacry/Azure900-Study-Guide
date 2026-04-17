# ☁️ Cloud Models: Public, Private, and Hybrid

> **AZ-900 Domain:** Describe Cloud Concepts (25–30%)
> **Objective:** Describe cloud models including public, private, and hybrid; identify use cases for each

---

## Overview

A **cloud model** describes how cloud infrastructure is deployed and who has access to it. There are three main models:

1. **Public Cloud** — Owned by a third-party provider, shared among many customers
2. **Private Cloud** — Dedicated to a single organization
3. **Hybrid Cloud** — Combines public and private clouds

---

## Public Cloud

**What it is:** Cloud resources (servers, storage, etc.) owned and operated by a third-party provider and delivered over the public internet. Multiple organizations (tenants) share the same physical infrastructure.

**Examples:** Microsoft Azure, AWS, Google Cloud

| Aspect | Detail |
|--------|--------|
| **Ownership** | Cloud provider owns everything |
| **Access** | Available to anyone over the internet |
| **Cost model** | Pay-as-you-go (OpEx) |
| **Maintenance** | Provider handles all hardware |
| **Scalability** | Virtually unlimited |
| **Multi-tenant** | Yes — resources shared across customers |

### When to use Public Cloud
- You want **no upfront costs** and minimal management
- You need to **scale quickly** (e.g., startup, seasonal demand)
- You don't have strict regulatory requirements for data location
- You want **global reach** without building data centers

---

## Private Cloud

**What it is:** Cloud infrastructure used exclusively by a single organization. Can be hosted on-premises or by a third-party provider, but the resources are not shared with other organizations.

| Aspect | Detail |
|--------|--------|
| **Ownership** | Organization or dedicated hosting provider |
| **Access** | Restricted to the organization |
| **Cost model** | Higher upfront cost (CapEx), but can be OpEx if hosted |
| **Maintenance** | Organization is responsible (or a dedicated provider) |
| **Scalability** | Limited by owned hardware |
| **Multi-tenant** | No — single organization |

### When to use Private Cloud
- **Strict compliance** or regulatory requirements (e.g., government, healthcare)
- You need **full control** over security and infrastructure
- Legacy applications that can't run in a public cloud
- Highly sensitive data that must stay in a specific location

---

## Hybrid Cloud

**What it is:** Combines public and private clouds, allowing data and applications to move between them. You get the flexibility of the public cloud with the control of the private cloud.

| Aspect | Detail |
|--------|--------|
| **Ownership** | Mix of provider and organization |
| **Access** | Controlled — some public, some private |
| **Cost model** | Mix of CapEx and OpEx |
| **Maintenance** | Shared responsibility |
| **Scalability** | Flexible — burst to public cloud when needed |
| **Multi-tenant** | Varies by component |

### When to use Hybrid Cloud
- You want to **keep sensitive data on-premises** but use public cloud for less sensitive workloads
- You need **cloud bursting** — handle normal traffic privately, overflow to public cloud during spikes
- **Gradual migration** — move to the cloud incrementally rather than all at once
- Regulatory requirements for *some* data but not all

---

## Comparison Table

| Feature | Public Cloud | Private Cloud | Hybrid Cloud |
|---------|:-----------:|:------------:|:------------:|
| CapEx required | No | Yes (often) | Some |
| Scalability | Highest | Lowest | Flexible |
| Control | Least | Most | Moderate |
| Security customization | Limited | Full | Mixed |
| Compliance ease | Varies | Highest | Flexible |
| Maintenance burden | Lowest | Highest | Medium |
| Best for | General workloads | Regulated industries | Gradual migration |

---

## Multi-Cloud (Bonus Concept)

**Multi-cloud** means using services from **multiple public cloud providers** simultaneously (e.g., Azure + AWS). This is different from hybrid cloud.

- **Hybrid** = public + private
- **Multi-cloud** = multiple public providers

> The AZ-900 exam may mention multi-cloud in the context of Azure Arc (a tool for managing resources across clouds).

---

## Visualizing the Models

```mermaid
graph TB
    subgraph Public Cloud
        A[Shared Infrastructure<br/>Managed by Provider<br/>Pay-as-you-go]
    end
    subgraph Private Cloud
        B[Dedicated Infrastructure<br/>Managed by Organization<br/>Full Control]
    end
    subgraph Hybrid Cloud
        C[Public] <--> D[Private]
    end
```

---

## 🎯 Exam-Focused Notes

> **High-yield fact:** Public cloud = no CapEx, highest scalability, least control. Private cloud = most control, highest CapEx, limited scalability.

> **High-yield fact:** Hybrid cloud is the most common real-world model because organizations rarely go 100% public or 100% private.

> **Common trap:** "Private cloud" does NOT mean "on-premises only." A private cloud can be hosted by a third party — the key is that it's **dedicated to one organization**.

> **Don't confuse:** Hybrid cloud (public + private) vs. multi-cloud (multiple public providers).

> **Don't confuse:** "Community cloud" may appear as a distractor. It's a cloud shared by organizations with common concerns (e.g., government agencies). It's not a primary AZ-900 concept — if you see it, it's probably a wrong answer.

> **Exam pattern:** "A company must keep certain data on-premises but wants cloud benefits for other workloads" → Hybrid cloud. This is one of the most common AZ-900 question patterns.

---

## 🧠 Exam Essentials

> **Memorize:** Definitions of all three models · Public = no CapEx, Private = most control · Hybrid = combination of public + private

---

## Mini Recap

- **Public cloud:** Provider-owned, shared, pay-as-you-go, most scalable
- **Private cloud:** Organization-dedicated, full control, higher cost
- **Hybrid cloud:** Best of both — combine public flexibility with private control
- **Multi-cloud:** Using multiple public providers (not the same as hybrid)
- The exam loves "which cloud model should a company use if…" questions

---

## ✅ Practice Questions

1. **A company must keep patient records on-premises due to regulations but wants to use the public cloud for its marketing website. Which cloud model fits?**
   - A) Public cloud
   - B) Private cloud
   - C) Hybrid cloud
   - D) Multi-cloud

   <details><summary>Answer</summary>C — Hybrid cloud allows sensitive data to stay private while leveraging the public cloud for other workloads.</details>

2. **Which cloud model eliminates capital expenditure for IT infrastructure?**
   - A) Private cloud
   - B) Public cloud
   - C) Hybrid cloud
   - D) On-premises

   <details><summary>Answer</summary>B — Public cloud is entirely pay-as-you-go with no upfront hardware purchase.</details>

3. **True or False: A private cloud must be located on the organization's physical premises.**

   <details><summary>Answer</summary>False — A private cloud can be hosted by a third-party provider. The defining feature is that it's dedicated to one organization, not its physical location.</details>

---

[← Previous: Shared Responsibility Model](shared-responsibility-model.md) | [Next: Consumption-Based Model →](consumption-based-model.md)
