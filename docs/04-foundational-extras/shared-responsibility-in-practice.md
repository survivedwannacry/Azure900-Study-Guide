# 🤝 Shared Responsibility in Real Projects

> **⚠️ FOUNDATIONAL EXTRA** — Supporting background material. The shared responsibility model itself IS a core AZ-900 topic, but this page explores how it plays out in real-world projects beyond what the exam directly tests.

---

## Why This Matters Beyond the Exam

The shared responsibility model isn't just a concept for certification exams — it's the source of real security incidents when teams misunderstand who owns what. Understanding it practically helps you avoid gaps.

---

## Real-World Scenario: The "It's Not My Job" Gap

**Scenario:** A company migrates their database to Azure SQL Database (PaaS). They assume Microsoft handles all security because it's a managed service.

**What actually happened:**
- Microsoft secures the infrastructure, OS, and database engine (their responsibility)
- But the company never configured firewall rules, left default admin credentials, and didn't enable encryption for data at rest
- A breach occurs through weak access controls

**The lesson:** PaaS reduces your burden, but you still own data, access, and configuration. The shared responsibility model isn't academic — it's operational.

---

## How Responsibility Plays Out by Role

| Role | What They Typically Own | Common Mistakes |
|------|------------------------|----------------|
| **Cloud architect** | Network design, resource layout, choosing service tiers | Assuming PaaS services are secure out of the box |
| **Developer** | Application security, secrets management, input validation | Hardcoding credentials, not using managed identities |
| **IT admin** | Identity management, RBAC, patching (for IaaS) | Over-provisioning permissions, not enabling MFA |
| **Security engineer** | Policies, monitoring, incident response | Not enabling Defender for Cloud, ignoring Secure Score recommendations |
| **Data owner** | Data classification, access controls, encryption decisions | Not encrypting sensitive data, poor backup strategies |

---

## Practical Checklist by Service Model

### IaaS (e.g., Azure VMs)
- [ ] Patch the operating system regularly
- [ ] Configure NSGs and firewall rules
- [ ] Enable disk encryption
- [ ] Set up antimalware protection
- [ ] Manage user accounts on the VM
- [ ] Configure backups
- [ ] Monitor with Azure Monitor agent

### PaaS (e.g., Azure App Service, Azure SQL)
- [ ] Secure application code
- [ ] Manage connection strings and secrets (use Key Vault)
- [ ] Configure authentication (Entra ID, SSO)
- [ ] Set up network access rules (private endpoints, IP restrictions)
- [ ] Enable logging and monitoring
- [ ] Classify and encrypt sensitive data

### SaaS (e.g., Microsoft 365)
- [ ] Manage user accounts and licenses
- [ ] Enable MFA and Conditional Access
- [ ] Configure data loss prevention (DLP) policies
- [ ] Train users on phishing and social engineering
- [ ] Manage device compliance policies
- [ ] Monitor sign-in logs for suspicious activity

---

## Common Misunderstandings

| Misunderstanding | Reality |
|-----------------|---------|
| "Microsoft secures everything in Azure" | Microsoft secures the infrastructure. You secure your data, identity, and configuration. |
| "PaaS means zero security work" | PaaS reduces infrastructure work, but you still own app security and access controls. |
| "If it's encrypted by default, we're fine" | Encryption protects data at rest, but you still need access controls, network security, and monitoring. |
| "Our cloud provider will handle compliance" | The provider offers compliance-certified infrastructure, but you must configure and use it correctly for your specific compliance needs. |
| "We migrated to the cloud, so we're more secure" | Cloud CAN be more secure, but only if you configure it properly. Misconfigured cloud is worse than well-configured on-prem. |

---

## The Key Takeaway

> The shared responsibility model is a **contract**, not a guarantee. Microsoft fulfills their side. If you don't fulfill yours, you have a security gap — and the exam (and real life) will test whether you know the difference.

---

[← Previous: IaC Tools Compared](iac-tools-compared.md) | [Back to Study Plan →](../00-study-plan/study-roadmap.md)
