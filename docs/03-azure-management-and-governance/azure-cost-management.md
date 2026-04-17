# 💵 Azure Cost Management and Pricing

> **AZ-900 Domain:** Describe Azure Management and Governance (30–35%)
> **Objective:** Describe factors affecting costs, pricing calculator, cost management capabilities, and tags

---

## Factors That Affect Azure Costs

Azure pricing is not one-size-fits-all. Several factors influence what you pay:

| Factor | How It Affects Cost |
|--------|-------------------|
| **Resource type** | Each service has its own pricing model (per hour, per GB, per transaction, etc.) |
| **Usage (consumption)** | More usage = higher cost (pay-as-you-go) |
| **Region** | Prices vary between regions (e.g., East US vs. Brazil South) |
| **Subscription type** | Enterprise agreements, pay-as-you-go, free tier — each has different rates |
| **Azure Marketplace** | Third-party services may have separate costs |
| **Network traffic** | Inbound data is usually free; outbound data (egress) costs money |
| **Reserved instances** | Pre-committing for 1–3 years gives up to 72% savings |

### Key Cost Principle

> **Inbound traffic (ingress) is generally free. Outbound traffic (egress) costs money.** Data transfer between Azure services in the same region is often free or low-cost.

---

## Azure Pricing Calculator

The **Pricing Calculator** lets you estimate the cost of Azure services *before* you deploy them.

| Feature | Detail |
|---------|--------|
| **URL** | [azure.microsoft.com/pricing/calculator](https://azure.microsoft.com/pricing/calculator) |
| **Purpose** | Estimate costs for new deployments |
| **How to use** | Select services, configure options, see estimated monthly cost |
| **Not real costs** | It's an estimate, not an actual bill |

> **Exam tip:** Pricing Calculator = estimate future costs. TCO Calculator = compare on-prem vs. Azure costs.

### Total Cost of Ownership (TCO) Calculator

| Feature | Detail |
|---------|--------|
| **Purpose** | Compare cost of on-premises infrastructure vs. Azure over time |
| **Inputs** | Define your current on-prem workloads, servers, storage |
| **Output** | Shows potential savings of moving to Azure |
| **Use case** | Building a business case for cloud migration |

---

## Azure Cost Management + Billing

**Azure Cost Management** is a built-in tool for monitoring, allocating, and optimizing your Azure spending.

### Key Features

| Feature | What It Does |
|---------|-------------|
| **Cost analysis** | Visualize where money is being spent, broken down by service, region, resource group |
| **Budgets** | Set spending thresholds with alerts when approaching or exceeding limits |
| **Alerts** | Notifications when costs hit predefined thresholds |
| **Recommendations** | Suggests ways to reduce cost (e.g., resize underused VMs) |
| **Invoices** | View and download billing statements |
| **Export** | Schedule cost data exports to storage accounts for analysis |

> **Exam tip:** Cost Management helps you monitor and control *existing* costs. Pricing Calculator helps you *estimate* future costs.

---

## Tags

**Tags** are name-value pairs you attach to Azure resources, resource groups, and subscriptions to organize and categorize them.

### Common Tag Strategies

| Tag Name | Example Value | Purpose |
|----------|--------------|---------|
| `Environment` | `Production`, `Dev`, `Test` | Identify environment |
| `Department` | `Finance`, `Engineering` | Track department spending |
| `CostCenter` | `CC-1234` | Allocate costs to business units |
| `Owner` | `jane@company.com` | Identify who is responsible |
| `Project` | `ProjectX` | Group resources by project |

### Key Rules About Tags

| Rule | Detail |
|------|--------|
| Tags are **not inherited** | A tag on a resource group does NOT automatically apply to resources inside it |
| Tags are optional | Not required, but strongly recommended for cost management |
| Maximum per resource | 50 tag name-value pairs |
| Can be enforced | Use Azure Policy to require specific tags on new resources |

> **Exam trap:** Tags do NOT inherit from resource groups to resources. You must apply them explicitly or enforce them with Azure Policy.

---

## Cost Optimization Tips

| Strategy | How It Saves Money |
|----------|-------------------|
| **Right-size resources** | Don't over-provision — match VM size to actual workload |
| **Use reserved instances** | Commit to 1 or 3 years for predictable workloads |
| **Shut down unused resources** | Dev/test VMs running 24/7 when only needed during work hours |
| **Use Azure Hybrid Benefit** | Bring existing Windows Server or SQL Server licenses to Azure |
| **Choose the right tier** | Use Cool or Archive storage for infrequently accessed data |
| **Monitor with Cost Management** | Set budgets and alerts to catch cost overruns early |
| **Use Spot VMs** | Up to 90% discount for interruptible workloads |

---

## The Cost Tool Confusion Matrix

This is heavily tested — know exactly which tool to use:

| Scenario | Tool | Analogy |
|----------|------|---------|
| "How much will this cost before I deploy?" | **Pricing Calculator** | Getting a quote from a contractor before hiring them |
| "How much would we save moving to the cloud?" | **TCO Calculator** | Comparing the cost of renting vs. buying a house |
| "How much are we spending right now?" | **Cost Management** | Checking your bank statement |
| "How can we spend less?" | **Azure Advisor (Cost)** | A financial advisor reviewing your budget |

> **Exam trap:** The question will describe a scenario without naming the tool. "A company wants to know how much a new deployment will cost" → Pricing Calculator. "A CTO wants to justify cloud migration to the board" → TCO Calculator. "An admin notices unexpected charges" → Cost Management.

---

## 🎯 Exam-Focused Notes

> **High-yield fact:** Pricing Calculator = estimate future costs. TCO Calculator = compare on-prem vs. cloud. Cost Management = monitor and control actual costs.

> **High-yield fact:** Tags do NOT inherit. Inbound data is usually free; outbound data costs money.

> **High-yield fact:** Reserved instances save up to 72% for 1–3 year commitments.

> **Common trap:** The Pricing Calculator gives estimates, not guarantees. Actual costs may differ.

> **Don't confuse:** Pricing Calculator (for individual service estimates) vs. TCO Calculator (for comparing on-prem vs. cloud total cost).

---

## Mini Recap

- Cost depends on resource type, usage, region, subscription, and network traffic
- Pricing Calculator = estimate new deployment costs
- TCO Calculator = compare on-prem vs. cloud costs
- Cost Management = monitor, budget, and optimize existing costs
- Tags organize resources for cost tracking but do NOT inherit
- Key savings: reserved instances, right-sizing, Hybrid Benefit, shutting down idle resources

---

## ✅ Practice Questions

1. **Which tool should you use to estimate costs before deploying Azure resources?**
   - A) Azure Cost Management
   - B) Azure Pricing Calculator
   - C) Azure Advisor
   - D) Azure Monitor

   <details><summary>Answer</summary>B — The Pricing Calculator estimates costs for services you plan to deploy.</details>

2. **A tag applied to a resource group is automatically applied to all resources within that group. True or false?**

   <details><summary>Answer</summary>False — Tags do not inherit from resource groups to resources.</details>

3. **A company wants to compare the cost of running their current on-premises servers vs. moving to Azure. Which tool should they use?**
   - A) Azure Pricing Calculator
   - B) Azure Cost Management
   - C) TCO Calculator
   - D) Azure Advisor

   <details><summary>Answer</summary>C — The Total Cost of Ownership (TCO) Calculator compares on-prem and Azure costs.</details>

---

[← Previous: Azure Migration Tools](../02-azure-architecture-and-services/azure-migration-tools.md) | [Next: Azure Governance →](azure-governance.md)
