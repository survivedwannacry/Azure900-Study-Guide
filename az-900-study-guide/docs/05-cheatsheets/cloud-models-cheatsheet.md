# ☁️ Cheatsheet: Cloud Models & Pricing

## Cloud Deployment Models

| Model | Ownership | CapEx | Scalability | Control | Best For |
|-------|-----------|:-----:|:-----------:|:-------:|---------|
| **Public** | Provider | None | Highest | Least | General workloads, startups, rapid scaling |
| **Private** | Organization | High | Limited | Most | Regulated industries, legacy apps, full control |
| **Hybrid** | Mixed | Some | Flexible | Moderate | Gradual migration, mixed compliance needs |

## Scenario Quick-Match

| If the question says... | The answer is... |
|------------------------|------------------|
| "No upfront cost, maximum scalability" | Public cloud |
| "Strict compliance, full control, dedicated resources" | Private cloud |
| "Keep sensitive data on-prem, use cloud for other workloads" | Hybrid cloud |
| "Using both Azure and AWS" | Multi-cloud (NOT hybrid) |
| "Gradually moving workloads to the cloud" | Hybrid cloud |
| "A startup with no existing infrastructure" | Public cloud |

## Common Traps

| Trap | Reality |
|------|---------|
| "Private cloud = on-premises" | Private cloud can be hosted off-prem by a third party. Dedicated ≠ on-premises. |
| "Hybrid = multi-cloud" | Hybrid = public + private. Multi-cloud = multiple public providers. |
| "Public cloud is less secure" | Public clouds invest billions in security. Properly configured public cloud can be more secure than on-prem. |

## CapEx vs. OpEx Quick Reference

| | CapEx | OpEx |
|---|---|---|
| **When** | Before use | During use |
| **What** | Buy hardware, build DC | Pay for cloud services |
| **Flexibility** | Low (hard to undo) | High (scale up/down) |
| **Cloud model** | On-prem, private | Public, hybrid |
| **Budget impact** | Large upfront | Predictable monthly |

## Pricing Models

| Model | How It Works | Best For |
|-------|-------------|----------|
| **Pay-as-you-go** | Pay per use (hour, GB, transaction) | Variable workloads, testing |
| **Reserved** | Commit 1–3 years for up to 72% off | Predictable, always-on workloads |
| **Spot** | Use spare capacity at deep discount (can be evicted) | Batch jobs, interruptible tasks |
| **Serverless** | Pay per execution + execution time | Event-driven, zero idle cost |
| **Free tier** | Limited free usage for 12 months + always-free services | Learning, development |
