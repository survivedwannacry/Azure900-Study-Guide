# 💵 Cheatsheet: Pricing, Cost, & Monitoring

## Cost Factors

| Factor | How It Affects Cost |
|--------|-------------------|
| Resource type | Each service has its own pricing |
| Usage / consumption | More use = more cost |
| Region | Prices vary by region |
| Network traffic | Inbound = free, outbound = costs money |
| Reserved instances | 1–3 year commitment = up to 72% savings |
| Subscription type | Enterprise, pay-as-you-go, free tier |

## Cost Tools — Know the Difference

| Tool | When to Use | What It Does |
|------|-------------|-------------|
| **Pricing Calculator** | BEFORE deploying | Estimate cost of new resources |
| **TCO Calculator** | BEFORE migrating | Compare on-prem vs. Azure cost |
| **Cost Management** | AFTER deploying | Monitor, budget, and optimize actual costs |
| **Azure Advisor (Cost)** | Ongoing | Personalized cost reduction recommendations |

## Cost Optimization Quick Tips

- ✅ Right-size VMs (don't over-provision)
- ✅ Reserved instances for predictable workloads
- ✅ Shut down dev/test VMs after hours
- ✅ Use Azure Hybrid Benefit (bring your own licenses)
- ✅ Use Cool/Archive storage tiers for infrequent data
- ✅ Set budgets and alerts in Cost Management
- ✅ Use Spot VMs for interruptible workloads

## Tags

- Name-value pairs for organizing resources
- Max 50 tags per resource
- **Do NOT inherit** from resource group to resources
- Can be enforced with Azure Policy
- Common tags: Environment, Department, CostCenter, Owner

## Monitoring Tools

| Tool | Purpose |
|------|---------|
| **Azure Monitor** | Central platform — metrics, logs, alerts |
| **Log Analytics** | Query logs with KQL |
| **Monitor Alerts** | Notify when conditions are met |
| **Application Insights** | Monitor live app performance |
| **Azure Advisor** | Optimization recommendations (5 categories) |
| **Azure Service Health** | Azure platform status affecting you |

## Azure Advisor — 5 Categories

**R**eliability · **S**ecurity · **P**erformance · **C**ost · **O**perational Excellence

## Service Health — 3 Levels

| Level | Scope |
|-------|-------|
| **Azure Status** | Global (all services, all regions) |
| **Service Health** | Your services, your regions |
| **Resource Health** | Your specific resources |

## CapEx vs. OpEx

| | CapEx | OpEx |
|---|---|---|
| **When** | Upfront | Ongoing |
| **What** | Buy hardware | Pay for usage |
| **Cloud** | On-prem / private | Public / hybrid cloud |
