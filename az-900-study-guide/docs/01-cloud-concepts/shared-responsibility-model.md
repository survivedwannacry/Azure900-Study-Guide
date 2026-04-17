# 🤝 Shared Responsibility Model

> **AZ-900 Domain:** Describe Cloud Concepts (25–30%)
> **Objective:** Describe the shared responsibility model

---

## What Is the Shared Responsibility Model?

The shared responsibility model defines **who is responsible for what** in a cloud environment. Security and management duties are split between the **cloud provider** (Microsoft) and the **cloud consumer** (you).

### Simple Analogy

Renting an apartment: the landlord maintains the building structure, plumbing, and roof. You're responsible for locking your door, keeping your belongings safe, and not leaving the stove on. In the cloud, Microsoft is the "landlord" for infrastructure, and you're the "tenant" responsible for your data and access.

---

## How Responsibility Shifts by Service Type

The more the provider manages, the less you manage — and vice versa.

| Responsibility | On-Premises | IaaS | PaaS | SaaS |
|----------------|:-----------:|:----:|:----:|:----:|
| Physical data center | You | Provider | Provider | Provider |
| Physical network | You | Provider | Provider | Provider |
| Physical hosts | You | Provider | Provider | Provider |
| Operating system | You | **You** | Provider | Provider |
| Network controls | You | **You** | **Shared** | Provider |
| Applications | You | **You** | **You** | Provider |
| Identity & directory | You | **You** | **You** | **Shared** |
| Accounts & identities | You | **You** | **You** | **You** |
| Data | You | **You** | **You** | **You** |
| Devices (mobile/PC) | You | **You** | **You** | **You** |

### Key Takeaway

> **You are ALWAYS responsible for:**
> - Your data
> - Your accounts and identities
> - Your devices (endpoints)
>
> **The provider is ALWAYS responsible for:**
> - Physical data center
> - Physical network
> - Physical hosts

> **Analogy for the shift:** Think of transportation. **On-premises** = owning a car (you maintain everything). **IaaS** = long-term car rental (they maintain the engine, you drive and refuel). **PaaS** = taxi (you just say where to go). **SaaS** = bus (you just get on the route that exists). At each stage, you give up control but also give up maintenance burden.

---

## Visualizing the Shift

```mermaid
graph LR
    A[On-Premises<br/>You manage everything] --> B[IaaS<br/>Provider manages hardware]
    B --> C[PaaS<br/>Provider manages OS + platform]
    C --> D[SaaS<br/>Provider manages almost everything]

    style A fill:#ff6b6b,color:#fff
    style B fill:#ffa94d,color:#fff
    style C fill:#69db7c,color:#fff
    style D fill:#4dabf7,color:#fff
```

As you move from left to right (IaaS → PaaS → SaaS), the provider takes on more responsibility and you take on less.

---

## Why Does This Matter?

Understanding the shared responsibility model is critical because:

1. **Security gaps** happen when both sides assume the other is handling something.
2. **Compliance requirements** depend on knowing who controls what.
3. **The exam tests this directly** — expect questions asking "who is responsible for X in a Y model?"

---

## 🎯 Exam-Focused Notes

> **High-yield fact:** Data, accounts/identities, and endpoint devices are ALWAYS the customer's responsibility, regardless of service type.

> **High-yield fact:** Physical security of the data center is ALWAYS the cloud provider's responsibility.

> **Common trap:** In SaaS, you might think the provider handles *everything* — but you're still responsible for your data, user accounts, and devices.

> **Don't confuse:** "Shared responsibility" ≠ "equal responsibility." The split depends on the service type.

---

## 🧠 Exam Essentials

> **Memorize:** Customer always owns data, accounts, devices · Provider always owns physical infrastructure · The responsibility table above

---

## Mini Recap

- Shared responsibility = cloud provider and customer each handle specific duties
- The provider manages more as you go from IaaS → PaaS → SaaS
- You ALWAYS own your data, accounts, and devices
- The provider ALWAYS owns the physical infrastructure
- This is one of the most tested concepts on AZ-900

---

## ✅ Practice Questions

1. **In a SaaS model, who is responsible for managing the operating system?**
   - A) The customer
   - B) The cloud provider
   - C) Both equally
   - D) Neither

   <details><summary>Answer</summary>B — In SaaS, the provider manages the OS, runtime, and application.</details>

2. **Which of the following is ALWAYS the customer's responsibility?**
   - A) Physical network security
   - B) Operating system patching
   - C) Data classification and protection
   - D) Host firmware updates

   <details><summary>Answer</summary>C — Data is always the customer's responsibility regardless of cloud service type.</details>

3. **In IaaS, who manages the physical hosts?**
   - A) The customer
   - B) The cloud provider

   <details><summary>Answer</summary>B — Physical hosts are always the cloud provider's responsibility.</details>

---

[← Previous: Cloud Computing Basics](cloud-computing-basics.md) | [Next: Cloud Models →](cloud-models.md)
