# 🏛️ Cheatsheet: Governance & Management Tools

## Governance Tools

| Tool | Purpose | Key Fact |
|------|---------|----------|
| **Azure Policy** | Enforce rules on resources | Deny, audit, or modify non-compliant resources |
| **Resource Locks** | Prevent accidental changes | Delete lock or ReadOnly lock |
| **Microsoft Purview** | Data governance & compliance | Discover, classify, and manage data |
| **RBAC** | Control who can do what | Applied at scope, inherits downward |
| **Management Groups** | Govern across subscriptions | Nest up to 6 levels deep |
| **Tags** | Organize and categorize resources | Do NOT inherit |

## Resource Locks

| Lock Type | Can Read | Can Modify | Can Delete |
|-----------|:--------:|:----------:|:----------:|
| **Delete (CanNotDelete)** | ✅ | ✅ | ❌ |
| **ReadOnly** | ✅ | ❌ | ❌ |

> Locks override RBAC — even Owners can't bypass without removing the lock first.

## Azure Policy vs. RBAC vs. Locks

| | Azure Policy | RBAC | Resource Locks |
|---|---|---|---|
| **Controls** | What is allowed | Who is allowed | Prevents actions |
| **Scope** | Subscription, RG, MG | Same | Same |
| **Example** | "Only allow VMs in East US" | "Jane can read resources" | "Nobody can delete this DB" |

## Management Tools

| Tool | Interface | Best For |
|------|-----------|---------|
| **Azure Portal** | Web GUI | Visual management |
| **Azure Cloud Shell** | Browser CLI | Quick commands without local install |
| **Azure CLI** | Bash-style commands | Linux admins, scripting |
| **Azure PowerShell** | Verb-Noun commands | Windows admins, scripting |
| **ARM Templates** | JSON files | Repeatable IaC deployments |
| **Azure Arc** | Extends Azure management | Non-Azure resources (on-prem, other clouds) |

## Azure Hierarchy

```
Management Groups (governance across subscriptions)
  └── Subscriptions (billing + access boundary)
      └── Resource Groups (logical container for resources)
          └── Resources (VMs, databases, storage, etc.)
```

> Policies and RBAC **inherit downward**. Tags do **NOT** inherit.

## ARM (Azure Resource Manager)

- ALL requests go through ARM (portal, CLI, PowerShell, APIs)
- ARM templates: JSON, declarative, idempotent, validated before deployment
- Bicep: simpler syntax that compiles to ARM templates
