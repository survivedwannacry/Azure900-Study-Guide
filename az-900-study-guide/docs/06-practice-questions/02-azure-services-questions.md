# 📝 Practice Questions: Azure Architecture and Services (Domain 2)

> 35–40% of the exam

---

### Question 1
**What is the minimum number of availability zones in a region that supports them?**
- A) 1
- B) 2
- C) 3
- D) 5

<details><summary>Answer</summary>C — Regions with availability zones have a minimum of 3.</details>

---

### Question 2
**What happens when you delete a resource group?**
- A) Only the group is deleted; resources remain
- B) All resources in the group are deleted
- C) Resources are moved to a default group
- D) Resources are archived for 30 days

<details><summary>Answer</summary>B — Deleting a resource group deletes everything inside it.</details>

---

### Question 3
**Which Azure service provides auto-scaling of identical VMs?**
- A) Availability Sets
- B) VM Scale Sets
- C) Azure Virtual Desktop
- D) Azure App Service

<details><summary>Answer</summary>B — VM Scale Sets create and manage groups of identical, auto-scaling VMs.</details>

---

### Question 4
**Which connectivity option provides a private, dedicated connection to Azure that does NOT travel over the public internet?**
- A) VPN Gateway (Site-to-Site)
- B) VPN Gateway (Point-to-Site)
- C) ExpressRoute
- D) VNet Peering

<details><summary>Answer</summary>C — ExpressRoute provides a private, dedicated connection through a connectivity provider.</details>

---

### Question 5
**True or False: ExpressRoute connections are encrypted by default.**

<details><summary>Answer</summary>False — ExpressRoute is private but not encrypted by default. You must configure encryption separately if needed.</details>

---

### Question 6
**Which storage redundancy option replicates data across three availability zones within a single region?**
- A) LRS
- B) ZRS
- C) GRS
- D) RA-GRS

<details><summary>Answer</summary>B — Zone-Redundant Storage (ZRS) maintains three copies across availability zones in one region.</details>

---

### Question 7
**A company stores compliance documents that are accessed once a year. Which storage tier is most cost-effective?**
- A) Hot
- B) Cool
- C) Cold
- D) Archive

<details><summary>Answer</summary>D — Archive tier has the lowest storage cost and is ideal for rarely accessed data (minimum 180-day retention).</details>

---

### Question 8
**Which tool is used for graphically managing Azure Storage?**
- A) AzCopy
- B) Azure Storage Explorer
- C) Azure File Sync
- D) Azure Data Box

<details><summary>Answer</summary>B — Azure Storage Explorer is a GUI application for managing storage.</details>

---

### Question 9
**What are the three principles of the Zero Trust model?**
- A) Encrypt, backup, recover
- B) Verify explicitly, least privilege, assume breach
- C) Detect, prevent, respond
- D) Authenticate, authorize, audit

<details><summary>Answer</summary>B — Zero Trust: verify explicitly, use least privilege access, assume breach.</details>

---

### Question 10
**Which RBAC role allows a user to manage Azure resources but NOT assign roles to others?**
- A) Owner
- B) Contributor
- C) Reader
- D) User Access Administrator

<details><summary>Answer</summary>B — Contributor can manage all resources but cannot assign RBAC roles.</details>

---

### Question 11
**VNet A is peered with VNet B. VNet B is peered with VNet C. Can VNet A communicate with VNet C?**
- A) Yes — peering is transitive
- B) No — peering is not transitive
- C) Only with ExpressRoute
- D) Only if they are in the same region

<details><summary>Answer</summary>B — VNet peering is not transitive. A direct peering between A and C is required.</details>

---

### Question 12
**Microsoft Entra ID is the same as on-premises Active Directory Domain Services. True or false?**

<details><summary>Answer</summary>False — Entra ID is a cloud-based identity service using HTTP/HTTPS protocols. On-prem AD DS uses Kerberos and LDAP. They serve different purposes.</details>

---

### Question 13
**Which Azure service provides a Secure Score to measure your security posture?**
- A) Azure Advisor
- B) Azure Monitor
- C) Microsoft Defender for Cloud
- D) Azure Policy

<details><summary>Answer</summary>C — Microsoft Defender for Cloud provides the Secure Score.</details>

---

### Question 14
**An organization needs to migrate 100 TB of data to Azure but has limited internet bandwidth. What should they use?**
- A) Azure Migrate
- B) AzCopy
- C) Azure Data Box
- D) Azure File Sync

<details><summary>Answer</summary>C — Azure Data Box is a physical device for large offline data transfers.</details>

---

### Question 15
**Which service should you use if you need legacy applications to use Kerberos authentication without managing domain controllers?**
- A) Microsoft Entra ID
- B) Microsoft Entra Domain Services
- C) Conditional Access
- D) Azure RBAC

<details><summary>Answer</summary>B — Entra Domain Services provides managed Kerberos, NTLM, and LDAP without managing DCs.</details>

---

[Back to Study Plan →](../00-study-plan/study-roadmap.md)
