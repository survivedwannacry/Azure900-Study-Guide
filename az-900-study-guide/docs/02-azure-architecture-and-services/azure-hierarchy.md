# 🏛️ Azure Hierarchy: Resources, Resource Groups, Subscriptions, and Management Groups

> **AZ-900 Domain:** Describe Azure Architecture and Services (35–40%)
> **Objective:** Describe Azure resources, resource groups, subscriptions, and management groups

---

## The Azure Resource Hierarchy

Azure organizes everything in a four-level hierarchy. Policies, access controls, and billing flow downward through this structure.

```mermaid
graph TB
    MG["🏢 Management Groups"]
    MG --> Sub1["💳 Subscription A"]
    MG --> Sub2["💳 Subscription B"]
    Sub1 --> RG1["📁 Resource Group 1"]
    Sub1 --> RG2["📁 Resource Group 2"]
    Sub2 --> RG3["📁 Resource Group 3"]
    RG1 --> R1["⚙️ VM"]
    RG1 --> R2["⚙️ Database"]
    RG2 --> R3["⚙️ Storage Account"]
    RG3 --> R4["⚙️ Web App"]
```

**Top to bottom:** Management Group → Subscription → Resource Group → Resource

---

## 1. Resources

A **resource** is any single Azure service instance you create.

**Examples:** A virtual machine, a storage account, a database, a virtual network, a web app

- Every resource belongs to exactly **one resource group**
- Resources can interact with each other across resource groups

---

## 2. Resource Groups

A **resource group** is a logical container that holds related resources for an Azure solution.

### Key Rules
| Rule | Detail |
|------|--------|
| Every resource must be in a resource group | No orphan resources |
| A resource can only be in **one** resource group | No sharing across groups |
| Resource groups can contain resources from **different regions** | The group itself has a location (for metadata), but resources inside can be anywhere |
| Deleting a resource group **deletes all resources inside it** | Be careful! |
| You can apply access control (RBAC) and policies at the group level | Permissions inherit downward |

### Common Grouping Strategies
- By application (all resources for "App X" in one group)
- By environment (dev, test, prod)
- By department (marketing, engineering)
- By lifecycle (resources that should be created and deleted together)

---

## 3. Subscriptions

A **subscription** is a billing and access boundary. It's how Azure tracks costs and enforces limits.

### Key Facts
| Aspect | Detail |
|--------|--------|
| **Billing boundary** | Each subscription generates a separate bill |
| **Access boundary** | You can set different access policies per subscription |
| **One Azure AD / Entra ID tenant** | A subscription is linked to one identity directory |
| **Limits** | Subscriptions have resource limits (quotas) that can be increased |

### Common Subscription Strategies
- **By environment:** Separate subscriptions for dev, test, prod
- **By department:** Each department gets its own subscription (and bill)
- **By project:** Large projects get their own subscription
- **By compliance boundary:** Isolate sensitive workloads

> An organization can have **multiple subscriptions** under one Azure account.

---

## 4. Management Groups

**Management groups** are containers above subscriptions that let you apply governance **across multiple subscriptions**.

### Key Facts
| Aspect | Detail |
|--------|--------|
| **Purpose** | Apply policies, RBAC, and budgets across subscriptions |
| **Nesting** | Management groups can be nested up to **6 levels deep** (not counting the root) |
| **Root group** | Every Azure AD tenant has a single root management group |
| **Inheritance** | Conditions applied to a management group cascade to all child subscriptions and groups |

### Example Structure
```
Root Management Group
├── IT Department
│   ├── Dev Subscription
│   └── Prod Subscription
├── Marketing Department
│   └── Marketing Subscription
└── Finance Department
    └── Finance Subscription
```

If you apply a policy at "IT Department" management group, it applies to both Dev and Prod subscriptions automatically.

---

## How Policies and Access Inherit

> Anything applied at a higher level **inherits downward** and cannot be overridden at a lower level.

For example:
- A policy at the **management group** level applies to all subscriptions below it
- RBAC assigned at the **subscription** level applies to all resource groups and resources in that subscription
- Tags applied at a **resource group** are NOT inherited by resources (tags don't inherit)

> **Exam trap:** Tags do NOT inherit from resource groups to resources. Policies and RBAC do inherit downward.

---

## Common Confusions — Hierarchy Edition

| Confused Pair | Key Difference |
|--------------|---------------|
| **Management Group vs. Resource Group** | Management Group = above subscriptions (governance). Resource Group = below subscriptions (resource container). |
| **Subscription vs. Resource Group** | Subscription = billing boundary. Resource Group = logical grouping of related resources. |
| **Tag inheritance vs. Policy inheritance** | Tags do NOT inherit down. Policies and RBAC DO inherit down. This is one of the most tested facts. |
| **Subscription vs. Tenant** | Tenant = an Entra ID instance (your identity directory). Subscription = a billing account linked to a tenant. One tenant can have many subscriptions. |

> **Analogy:** Think of a corporation. The **management group** is the corporate headquarters (sets company-wide rules). **Subscriptions** are departments (each has its own budget). **Resource groups** are project teams within a department. **Resources** are the individual employees/tools on each team. A corporate policy from HQ applies to all departments — that's inheritance. But a name badge (tag) on a team folder doesn't automatically appear on each employee's badge — that's why tags don't inherit.

---

## 🎯 Exam-Focused Notes

> **High-yield fact:** The hierarchy is: Management Group → Subscription → Resource Group → Resource. Policies and RBAC inherit downward.

> **High-yield fact:** A resource can only belong to one resource group. Deleting the group deletes everything inside.

> **High-yield fact:** Subscriptions are billing boundaries. Management groups are governance boundaries.

> **Common trap:** Resource groups have a region (for metadata storage), but resources inside can be in any region.

> **Don't confuse:** Management groups (governance across subscriptions) vs. Resource groups (logical containers for resources).

---

## 🧠 Exam Essentials

> **Memorize:** The 4-level hierarchy · One resource = one resource group · Management groups nest up to 6 levels · Tags don't inherit; policies do

---

## Mini Recap

- **Resource:** A single Azure service instance (VM, database, etc.)
- **Resource Group:** A container for related resources. Deleting it deletes all contents.
- **Subscription:** A billing and access boundary. Generates a separate invoice.
- **Management Group:** Governance container above subscriptions. Policies cascade downward.
- Policies and RBAC inherit down the hierarchy. Tags do NOT.

---

## ✅ Practice Questions

1. **A resource group is deleted. What happens to the resources inside?**
   - A) They are moved to another resource group
   - B) They continue running without a group
   - C) They are all deleted
   - D) They are archived for 30 days

   <details><summary>Answer</summary>C — Deleting a resource group deletes all resources within it.</details>

2. **An organization wants to apply a single Azure Policy across three subscriptions. What should they use?**
   - A) A resource group
   - B) A management group
   - C) A resource tag
   - D) Azure Advisor

   <details><summary>Answer</summary>B — Management groups let you apply governance (like policies) across multiple subscriptions.</details>

3. **True or False: A resource group can contain resources from different Azure regions.**

   <details><summary>Answer</summary>True — The resource group has a metadata location, but resources inside can be in any region.</details>

---

[← Previous: Azure Regions and Zones](azure-regions-and-zones.md) | [Next: Azure Compute →](azure-compute.md)
