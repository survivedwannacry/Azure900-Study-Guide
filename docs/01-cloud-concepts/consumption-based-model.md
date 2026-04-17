# 💰 Consumption-Based Model & Cloud Pricing

> **AZ-900 Domain:** Describe Cloud Concepts (25–30%)
> **Objective:** Describe the consumption-based model; compare cloud pricing models

---

## What Is the Consumption-Based Model?

The consumption-based model means you **pay only for the cloud resources you actually use**. No usage = no charge. It's like paying for electricity — your bill reflects what you consumed, not what was available to you.

This is the fundamental financial model of cloud computing.

---

## CapEx vs. OpEx

Understanding these two spending models is essential for the exam.

| | Capital Expenditure (CapEx) | Operational Expenditure (OpEx) |
|---|---|---|
| **What** | Upfront spending on physical infrastructure | Ongoing spending on services as you use them |
| **Examples** | Buying servers, building a data center | Monthly Azure bill, subscriptions |
| **When paid** | Before use (large one-time cost) | During use (pay-as-you-go) |
| **Depreciation** | Assets lose value over time | No assets to depreciate |
| **Flexibility** | Low — hard to scale down once purchased | High — scale up or down instantly |
| **Cloud model** | Traditional on-premises, private cloud | Public cloud, hybrid cloud |

### Key Insight

> Cloud computing shifts IT spending from **CapEx to OpEx**. This is one of the most important financial benefits of the cloud.

---

## Cloud Pricing Models

Azure uses several pricing approaches:

| Pricing Model | How It Works | Example |
|---------------|-------------|---------|
| **Pay-as-you-go** | Pay per second/minute/hour of use | A VM running for 3 hours |
| **Reserved instances** | Commit to 1 or 3 years for a discount (up to 72%) | A database server you'll always need |
| **Spot pricing** | Use spare capacity at deep discount; can be evicted | Batch processing, testing |
| **Free tier** | Limited free usage for certain services | 750 hours/month of B1s VM for 12 months |

---

## Serverless Pricing

Serverless computing (e.g., Azure Functions) takes consumption-based pricing to the extreme:

- You pay **per execution** (per function call)
- You pay for **execution time** (measured in milliseconds)
- If nobody calls your function, you pay **nothing**
- No need to provision or manage servers

> **Serverless = the purest form of consumption-based pricing.**

---

## Why Consumption-Based Matters

| Benefit | Explanation |
|---------|-------------|
| **No wasted money** | Don't pay for idle resources |
| **No upfront investment** | No need to buy hardware before you start |
| **Predictable budgeting** | Know your cost model in advance |
| **Rapid experimentation** | Spin up resources, test, tear down — pay only for what you used |
| **Better forecasting** | Costs track directly with usage, making financial planning easier |

---

## 🎯 Exam-Focused Notes

> **High-yield fact:** Cloud computing uses a consumption-based model = OpEx, not CapEx.

> **High-yield fact:** Serverless is the most consumption-aligned model — you pay per execution with zero idle cost.

> **Common trap:** "Pay-as-you-go" doesn't mean "cheapest." Reserved instances can be much cheaper for predictable workloads. Pay-as-you-go is the most *flexible* model.

> **Don't confuse:** CapEx = buying a server. OpEx = renting cloud resources. The exam may describe scenarios and ask which is CapEx vs. OpEx.

---

## 🧠 Exam Essentials

> **Memorize:** CapEx = upfront, OpEx = ongoing · Cloud = consumption-based = OpEx · Serverless = pay per execution

---

## Mini Recap

- Cloud computing = consumption-based pricing (pay for what you use)
- This shifts spending from CapEx (buying) to OpEx (renting)
- Pricing models include pay-as-you-go, reserved, spot, and free tier
- Serverless is the purest consumption model
- Understanding CapEx vs. OpEx is heavily tested on the exam

---

## ✅ Practice Questions

1. **Which pricing model offers the highest discount for long-term, predictable workloads?**
   - A) Pay-as-you-go
   - B) Spot pricing
   - C) Reserved instances
   - D) Free tier

   <details><summary>Answer</summary>C — Reserved instances give up to 72% discount for 1- or 3-year commitments.</details>

2. **A company deploys a serverless function that handles 1,000 requests per day. How are they billed?**
   - A) A flat monthly fee for the server
   - B) Per execution and execution duration
   - C) Per CPU core provisioned
   - D) Based on reserved capacity

   <details><summary>Answer</summary>B — Serverless pricing is based on number of executions and compute time consumed.</details>

3. **Which expenditure type describes buying physical servers for a data center?**
   - A) Operational expenditure (OpEx)
   - B) Capital expenditure (CapEx)
   - C) Consumption-based expenditure
   - D) Variable expenditure

   <details><summary>Answer</summary>B — Purchasing physical hardware is a capital expenditure.</details>

---

[← Previous: Cloud Models](cloud-models.md) | [Next: Benefits of Cloud →](benefits-of-cloud.md)
