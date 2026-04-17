# 📝 Mixed Review Questions (All Domains)

These questions span all three exam domains in random order — simulating the real exam experience.

---

### Question 1
**Which cloud benefit means a system can recover from failures and continue operating?**
- A) Scalability
- B) High availability
- C) Reliability
- D) Elasticity

<details><summary>Answer</summary>C — Reliability is the ability to recover from failures and continue functioning, often through multi-region deployment.</details>

---

### Question 2
**Which Azure service hosts DNS records but does NOT allow you to purchase domain names?**
- A) Azure Traffic Manager
- B) Azure DNS
- C) Azure Front Door
- D) Azure CDN

<details><summary>Answer</summary>B — Azure DNS hosts DNS records but is not a domain registrar.</details>

---

### Question 3
**A ReadOnly resource lock on a storage account prevents which of the following?**
- A) Reading data from the storage account
- B) Uploading data to the storage account
- C) Modifying the storage account configuration
- D) Viewing the storage account in the portal

<details><summary>Answer</summary>C — ReadOnly locks prevent management plane changes (configuration). Data plane operations (reading/writing data) are not affected by locks.</details>

---

### Question 4
**Which Azure feature lets you run Bash or PowerShell commands from the browser without any local installation?**
- A) Azure Portal
- B) Azure Cloud Shell
- C) Azure Advisor
- D) Azure DevOps

<details><summary>Answer</summary>B — Azure Cloud Shell is a browser-based CLI environment supporting both Bash and PowerShell.</details>

---

### Question 5
**In the shared responsibility model, which layer is ALWAYS the cloud provider's responsibility?**
- A) Application security
- B) Data encryption
- C) Physical data center security
- D) Identity management

<details><summary>Answer</summary>C — Physical data center security is always the provider's responsibility.</details>

---

### Question 6
**An initiative in Azure Policy is best described as:**
- A) A single policy rule
- B) A collection of related policy definitions
- C) A resource lock
- D) An RBAC role assignment

<details><summary>Answer</summary>B — An initiative groups multiple related policy definitions together for easier management.</details>

---

### Question 7
**Which storage redundancy option provides the highest durability by replicating across zones locally AND to a secondary region?**
- A) LRS
- B) ZRS
- C) GRS
- D) GZRS

<details><summary>Answer</summary>D — GZRS stores 3 copies across availability zones (ZRS) plus 3 copies in a paired region (LRS).</details>

---

### Question 8
**Azure Functions is an example of which compute model?**
- A) IaaS
- B) PaaS
- C) SaaS
- D) Serverless

<details><summary>Answer</summary>D — Azure Functions is serverless: event-driven, pay-per-execution, no server management.</details>

---

### Question 9
**Which tool gives you a "Secure Score" percentage for your Azure environment?**
- A) Azure Advisor
- B) Azure Monitor
- C) Microsoft Defender for Cloud
- D) Azure Policy

<details><summary>Answer</summary>C — Defender for Cloud provides the Secure Score.</details>

---

### Question 10
**Network traffic flowing INTO Azure from the internet is called ______ and is generally ______.**
- A) Egress; free
- B) Ingress; free
- C) Ingress; charged
- D) Egress; charged

<details><summary>Answer</summary>B — Inbound (ingress) traffic is generally free. Outbound (egress) traffic is charged.</details>

---

### Question 11
**Management groups can be nested up to how many levels deep (excluding the root)?**
- A) 3
- B) 4
- C) 6
- D) 10

<details><summary>Answer</summary>C — Management groups support up to 6 levels of nesting below the root group.</details>

---

### Question 12
**Which authentication method completely removes the need for a password?**
- A) Multi-factor authentication
- B) Single sign-on
- C) Passwordless authentication
- D) Conditional Access

<details><summary>Answer</summary>C — Passwordless authentication (Windows Hello, FIDO2 keys, Authenticator app) eliminates passwords entirely.</details>

---

### Question 13
**You deploy resources using an ARM template and run the same template again without changes. What happens?**
- A) Duplicate resources are created
- B) An error occurs
- C) Nothing changes — the deployment is idempotent
- D) All resources are deleted and recreated

<details><summary>Answer</summary>C — ARM templates are idempotent: running the same template produces the same result without creating duplicates.</details>

---

### Question 14
**Azure Advisor provides personalized recommendations in which five categories?**
- A) Cost, Security, Networking, Storage, Compute
- B) Reliability, Security, Performance, Cost, Operational Excellence
- C) Identity, Governance, Compliance, Monitoring, Billing
- D) Availability, Scalability, Elasticity, Resilience, Efficiency

<details><summary>Answer</summary>B — Advisor's 5 categories: Reliability, Security, Performance, Cost, Operational Excellence.</details>

---

### Question 15
**Which of these is NOT a characteristic of public cloud?**
- A) Multi-tenant
- B) No capital expenditure
- C) Highest level of control over hardware
- D) Pay-as-you-go pricing

<details><summary>Answer</summary>C — Private cloud provides the highest control. Public cloud trades control for convenience and scalability.</details>

---

[Back to Study Plan →](../00-study-plan/study-roadmap.md)
