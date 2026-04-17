# 📋 Azure SLA Reference

> **AZ-900 Domain:** Describe Cloud Concepts + Azure Architecture
> **Why this page exists:** SLA questions appear frequently on the exam. Understanding composite SLAs is especially important.

---

## What Is an SLA?

A **Service Level Agreement (SLA)** is Microsoft's formal commitment to uptime and performance for a given Azure service. If Microsoft fails to meet the SLA, you may be eligible for service credits.

---

## Common SLA Percentages

| SLA | Downtime per Year | Downtime per Month | Downtime per Week |
|:---:|:-----------------:|:------------------:|:-----------------:|
| 99% | 3.65 days | 7.31 hours | 1.68 hours |
| 99.9% | 8.76 hours | 43.8 minutes | 10.1 minutes |
| 99.95% | 4.38 hours | 21.9 minutes | 5.04 minutes |
| 99.99% | 52.6 minutes | 4.38 minutes | 1.01 minutes |
| 99.999% | 5.26 minutes | 26.3 seconds | 6.05 seconds |

> **Memory tip:** Each additional "9" reduces downtime by roughly 10x.

---

## How to Increase Availability

| Strategy | How It Helps |
|----------|-------------|
| **Availability Zones** | Spread across physically separate datacenters in one region |
| **Region pairs** | Replicate across geographically separated regions |
| **Redundant components** | Multiple instances behind load balancers |
| **Managed services** | PaaS/SaaS typically have higher built-in SLAs than IaaS |

**Example:** A single VM has a lower SLA than two VMs in an Availability Set, which has a lower SLA than two VMs across Availability Zones.

---

## Composite SLAs

When your application depends on **multiple Azure services**, the overall SLA is the **product** of the individual SLAs. This is called a **composite SLA**.

### Formula

```
Composite SLA = SLA₁ × SLA₂ × SLA₃ × ...
```

### Example

An application uses:
- **Azure App Service** (99.95% SLA)
- **Azure SQL Database** (99.99% SLA)

```
Composite SLA = 0.9995 × 0.9999 = 0.9994 = 99.94%
```

> The composite SLA is **always lower** than the individual SLAs. More dependencies = lower overall availability.

### Another Example

An application uses three services:
- Service A: 99.9%
- Service B: 99.9%
- Service C: 99.9%

```
Composite SLA = 0.999 × 0.999 × 0.999 = 0.997 = 99.7%
```

That's about **26 hours of downtime per year** — much more than the 8.76 hours each individual service promises.

---

## How to Improve Composite SLAs

| Technique | How It Works |
|-----------|-------------|
| **Reduce dependencies** | Fewer services in the chain = higher composite SLA |
| **Add redundancy** | Add a fallback path (e.g., if Service A fails, use Service B) |
| **Use queues** | Decouple components so one failure doesn't cascade |
| **Choose higher-SLA tiers** | Premium tiers often have better SLAs |

### Redundancy Calculation

If you add a fallback for a critical component:

```
Effective SLA = 1 - (1 - SLA_primary) × (1 - SLA_backup)
```

Example: Two instances of a 99.9% service:
```
Effective SLA = 1 - (1 - 0.999) × (1 - 0.999) = 1 - 0.000001 = 99.9999%
```

---

## SLAs and Free Services

> **Important:** Not all Azure services have SLAs. Free-tier services and preview services may have **no SLA** (0% guaranteed uptime).

| Service Type | SLA |
|-------------|:---:|
| Generally Available (GA) services | Yes (varies by service) |
| Preview services | No SLA |
| Free tier | May have limited or no SLA |

---

## 🎯 Exam-Focused Notes

> **High-yield fact:** Composite SLA = multiply individual SLAs together. The result is always lower than any single SLA.

> **High-yield fact:** More dependencies = lower composite SLA. Redundancy improves it.

> **Common trap:** "99.9% uptime" sounds high, but it's still ~8.76 hours of downtime per year. The exam may ask you to evaluate whether an SLA meets business requirements.

> **Don't confuse:** SLA (Microsoft's uptime guarantee) vs. high availability (your architecture design). SLAs are per-service; your architecture determines the overall availability.

---

## ✅ Practice Questions

1. **An application uses two Azure services, each with a 99.95% SLA. What is the composite SLA?**
   - A) 99.95%
   - B) 99.90%
   - C) 99.9%
   - D) 199.9%

   <details><summary>Answer</summary>B — Composite SLA = 0.9995 × 0.9995 = 0.999 = 99.90%</details>

2. **How can you improve a composite SLA?**
   - A) Add more services to the architecture
   - B) Add redundancy for critical components
   - C) Use preview services
   - D) Reduce the number of availability zones

   <details><summary>Answer</summary>B — Adding redundancy (fallback paths) improves the effective SLA of critical components.</details>

3. **True or False: Preview services in Azure come with an SLA.**

   <details><summary>Answer</summary>False — Preview services typically have no SLA guarantee.</details>

---

[Back to Study Plan →](../00-study-plan/study-roadmap.md)
