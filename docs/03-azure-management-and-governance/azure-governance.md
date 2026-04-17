# 🏛️ Azure Governance

> **AZ-900 Domain:** Describe Azure Management and Governance (30–35%)
> **Objective:** Describe Microsoft Purview, Azure Policy, resource locks, Azure portal, Cloud Shell, CLI, PowerShell, Azure Arc, IaC, ARM, and ARM templates

---

## Why Governance Matters

Without governance, cloud environments become chaotic — resources get created in the wrong regions, costs spiral, security policies are inconsistent, and nobody knows who owns what. Governance tools help you enforce rules, maintain compliance, and keep order.

---

## Microsoft Purview

**Microsoft Purview** is a unified data governance, risk, and compliance solution.

| Capability | What It Does |
|-----------|-------------|
| **Data Map** | Automatically scans and catalogs data across your organization (Azure, on-prem, multi-cloud) |
| **Data Catalog** | Searchable index of all your data assets |
| **Data Estate Insights** | Reports on data sensitivity, classification, and distribution |
| **Compliance solutions** | Manage regulatory compliance, audit logs, information protection |
| **Risk management** | Identify and manage risks related to data |

### Two Main Areas

| Area | Focus |
|------|-------|
| **Data governance** | Discover, classify, and manage data across your entire estate |
| **Risk and compliance** | Protect sensitive information, manage compliance with regulations |

> **Exam tip:** Purview is about *data* governance — knowing where your data lives, what it contains, and who has access.

---

## Azure Policy

**Azure Policy** enforces organizational standards and assesses compliance at scale. It creates rules ("policies") that your resources must follow.

### How It Works
1. Create a **policy definition** (the rule): e.g., "All resources must have a 'Department' tag"
2. Assign the policy to a **scope** (management group, subscription, or resource group)
3. Azure evaluates resources against the policy
4. Non-compliant resources are flagged; new non-compliant deployments can be **denied**

### Key Concepts

| Concept | What It Is |
|---------|-----------|
| **Policy definition** | A single rule (e.g., "only allow certain VM sizes") |
| **Initiative** | A collection of related policy definitions grouped together |
| **Assignment** | Applying a policy or initiative to a scope |
| **Compliance** | A dashboard showing which resources comply with policies |

### What Azure Policy Can Do

| Effect | What Happens |
|--------|-------------|
| **Deny** | Prevents non-compliant resources from being created |
| **Audit** | Flags non-compliant resources but allows them |
| **Append** | Adds settings to resources (e.g., force a tag) |
| **DeployIfNotExists** | Deploys a resource if a required companion resource doesn't exist |
| **Modify** | Changes properties of existing resources to bring them into compliance |

### Example Policies
- Allowed locations (restrict where resources can be created)
- Require tags on resource groups
- Allowed VM SKUs (restrict which VM sizes are available)
- Audit VMs that don't use managed disks

---

## Resource Locks

**Resource locks** prevent accidental deletion or modification of critical resources.

| Lock Type | What It Prevents |
|-----------|-----------------|
| **Delete** (CanNotDelete) | Resources can be read and modified, but NOT deleted |
| **ReadOnly** | Resources can be read only — no modifications or deletions |

### Key Rules
- Locks are **inherited** down the hierarchy (subscription → resource group → resource)
- Even **Owners** cannot bypass a lock without first removing it
- Locks apply to the management plane (Azure portal, CLI, etc.), not the data plane (data inside the resource)

> **Exam trap:** A ReadOnly lock on a storage account prevents configuration changes, but does NOT prevent data from being written to or read from the storage account.

---

## Azure Portal

The **Azure portal** is a web-based graphical interface for managing all Azure services.

| Feature | Detail |
|---------|--------|
| **Access** | Browser-based at portal.azure.com |
| **Customizable** | Create custom dashboards |
| **Always available** | No downtime, resilient across datacenters |
| **Search** | Search bar for quickly finding any service or resource |

---

## Azure Cloud Shell

**Azure Cloud Shell** is a browser-based command-line environment built into the Azure portal.

| Feature | Detail |
|---------|--------|
| **Access** | From the Azure portal (icon in the top bar) |
| **Shells** | Supports both Bash and PowerShell |
| **Pre-installed tools** | Azure CLI, Azure PowerShell, Terraform, kubectl, and more |
| **Storage** | Requires an Azure file share for persistent storage |
| **No local install** | Runs in the browser — nothing to install on your machine |

---

## Azure CLI vs. Azure PowerShell

Both are command-line tools for managing Azure resources. The main difference is syntax style.

| Feature | Azure CLI | Azure PowerShell |
|---------|----------|-----------------|
| **Syntax style** | Bash-like (`az vm create`) | PowerShell verb-noun (`New-AzVM`) |
| **Runs on** | Windows, macOS, Linux | Windows, macOS, Linux |
| **Best for** | Linux admins, Bash scripting | Windows admins, PowerShell scripting |
| **Available in** | Cloud Shell, local install | Cloud Shell, local install |

> **Exam tip:** Both CLI and PowerShell do the same things. The choice is personal preference based on your scripting background.

---

## Azure Arc

**Azure Arc** extends Azure management to resources **outside** of Azure — on-premises servers, other clouds (AWS, GCP), Kubernetes clusters, and SQL servers.

### What Azure Arc Manages

| Resource Type | What It Does |
|--------------|-------------|
| **Servers** | Manage on-prem and multi-cloud servers as if they were Azure resources |
| **Kubernetes** | Manage Kubernetes clusters anywhere from Azure |
| **SQL Server** | Extend Azure management to SQL Server instances anywhere |
| **Data services** | Run Azure data services on-prem or in other clouds |

### Why Azure Arc Matters
- Single pane of glass for managing hybrid and multi-cloud environments
- Apply Azure Policy to non-Azure resources
- Use Azure RBAC across clouds
- Enables a consistent management experience everywhere

> **Exam tip:** Azure Arc = managing non-Azure resources with Azure tools. Think "extending Azure governance beyond Azure."

---

## Infrastructure as Code (IaC)

**Infrastructure as Code** means managing and provisioning infrastructure through code/configuration files rather than manually clicking through a portal.

### Benefits of IaC

| Benefit | Explanation |
|---------|-------------|
| **Consistency** | Same template = same result every time |
| **Repeatability** | Deploy identical environments for dev, test, prod |
| **Version control** | Track changes to infrastructure in Git |
| **Automation** | Deploy infrastructure in CI/CD pipelines |
| **Documentation** | The code IS the documentation of your infrastructure |

---

## Azure Resource Manager (ARM)

**ARM** is the deployment and management service for Azure. ALL requests to Azure — from the portal, CLI, PowerShell, SDKs, or APIs — go through ARM.

```mermaid
graph LR
    A["Azure Portal"] --> ARM["Azure Resource Manager"]
    B["Azure CLI"] --> ARM
    C["PowerShell"] --> ARM
    D["REST API"] --> ARM
    ARM --> R["Azure Resources"]
```

### What ARM Provides
- Consistent management layer across all tools
- Template-based deployment (ARM templates)
- Access control (RBAC) and tagging
- Dependency management (deploy resources in the right order)
- Re-deploy entire solutions as a group

---

## ARM Templates

**ARM templates** are JSON files that define the infrastructure and configuration for your Azure deployment (IaC).

### Key Characteristics

| Feature | Detail |
|---------|--------|
| **Format** | JSON (declarative) |
| **Declarative** | You define WHAT you want, not HOW to create it |
| **Idempotent** | Running the same template again produces the same result |
| **Repeatable** | Deploy the same environment consistently |
| **Modular** | Templates can reference other templates (linked/nested) |
| **Validated before deployment** | ARM validates the template before executing it |

### What's in an ARM Template

```json
{
  "$schema": "...",
  "contentVersion": "1.0.0.0",
  "parameters": { },     // Values provided at deployment
  "variables": { },       // Reusable values within the template
  "resources": [ ],       // The Azure resources to deploy
  "outputs": { }          // Values returned after deployment
}
```

> **Exam tip:** ARM templates are JSON, declarative, and idempotent. Bicep is a newer, simpler language that compiles to ARM templates.

---

## The Governance Tool Confusion Matrix

This is one of the most tested areas. Know which tool answers which question:

| Question | Answer | Tool |
|----------|--------|------|
| "Who can access this resource?" | Assign permissions | **RBAC** |
| "What resources can be created?" | Enforce rules | **Azure Policy** |
| "Can this resource be deleted?" | Block actions | **Resource Locks** |
| "What tags must resources have?" | Enforce tagging | **Azure Policy** |
| "Where is our sensitive data?" | Discover and classify | **Microsoft Purview** |
| "Can anyone manage non-Azure servers?" | Extend Azure governance | **Azure Arc** |
| "How should we apply rules across subscriptions?" | Cascade governance | **Management Groups** |

### Analogies That Stick

| Tool | Analogy |
|------|---------|
| **Azure Policy** | Building codes — rules about what can be built and how (regardless of who the builder is) |
| **RBAC** | Keycards — determines which doors each person can open |
| **Resource Locks** | A padlock on the door — nobody gets in, not even the building owner (until the lock is removed) |
| **Management Groups** | School district — rules set at the district level apply to all schools underneath |
| **Tags** | Sticky notes — you label things for organization, but the label doesn't change what's inside |
| **Purview** | A librarian — catalogs every book, knows what's where, flags sensitive materials |

---

## 🎯 Exam-Focused Notes

> **High-yield fact:** Azure Policy = enforce rules. Resource locks = prevent accidental deletion/modification.

> **High-yield fact:** ARM is the management layer ALL tools use. ARM templates are declarative JSON.

> **High-yield fact:** Azure Arc = manage non-Azure resources (on-prem, other clouds) with Azure tools.

> **Common trap:** Resource locks are not the same as RBAC. Locks prevent actions on the management plane regardless of who you are. RBAC controls who can do what.

> **Don't confuse:** Azure Policy (enforce rules on resources) vs. RBAC (control who can access resources). Policy = "what is allowed." RBAC = "who is allowed."

---

## 🧠 Exam Essentials

> **Memorize:** Lock types: Delete vs. ReadOnly · ARM templates = JSON, declarative, idempotent · Azure Arc = extends Azure management beyond Azure · Purview = data governance and compliance

---

## Mini Recap

- **Microsoft Purview:** Data governance, cataloging, and compliance
- **Azure Policy:** Enforce rules on resources (deny, audit, modify)
- **Resource Locks:** Prevent accidental deletion (Delete lock) or changes (ReadOnly lock)
- **Azure Portal:** Web GUI. **Cloud Shell:** Browser CLI. **CLI / PowerShell:** Command-line tools.
- **Azure Arc:** Manage non-Azure resources with Azure tools
- **IaC:** Manage infrastructure through code, not clicks
- **ARM:** The management layer behind every Azure interaction
- **ARM Templates:** Declarative JSON files for repeatable deployments

---

## ✅ Practice Questions

1. **Which tool should you use to prevent users from accidentally deleting a production database?**
   - A) Azure Policy
   - B) RBAC
   - C) Resource lock (Delete)
   - D) Azure Advisor

   <details><summary>Answer</summary>C — A Delete (CanNotDelete) lock prevents deletion while still allowing reads and modifications.</details>

2. **An organization wants to ensure all new resources are created only in the West Europe region. What should they use?**
   - A) Resource locks
   - B) Azure Policy
   - C) Resource tags
   - D) Azure Monitor

   <details><summary>Answer</summary>B — Azure Policy can enforce allowed locations for resource creation.</details>

3. **What is the primary purpose of Azure Arc?**
   - A) Monitor Azure costs
   - B) Extend Azure management to non-Azure resources
   - C) Create ARM templates
   - D) Manage DNS records

   <details><summary>Answer</summary>B — Azure Arc lets you manage on-premises and multi-cloud resources using Azure tools.</details>

4. **ARM templates are written in which format?**
   - A) YAML
   - B) XML
   - C) JSON
   - D) Python

   <details><summary>Answer</summary>C — ARM templates use JSON format and are declarative.</details>

---

[← Previous: Azure Cost Management](azure-cost-management.md) | [Next: Azure Management Tools →](azure-management-tools.md)
