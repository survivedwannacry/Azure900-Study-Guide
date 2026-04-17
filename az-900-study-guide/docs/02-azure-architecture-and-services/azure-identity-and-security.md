# 🔐 Azure Identity, Authentication, and Security

> **AZ-900 Domain:** Describe Azure Architecture and Services (35–40%)
> **Objective:** Describe Microsoft Entra ID, authentication methods, external identities, Conditional Access, RBAC, Zero Trust, defense-in-depth, Microsoft Defender for Cloud

---

## Microsoft Entra ID (formerly Azure Active Directory)

**Microsoft Entra ID** is Azure's cloud-based identity and access management service. It's how Azure knows *who you are* and *what you're allowed to do*.

### What It Does
- **Authentication:** Verifies identity (who are you?)
- **Authorization:** Determines permissions (what can you do?)
- **Single sign-on (SSO):** One login for multiple applications
- **Application management:** Register and manage apps
- **Device management:** Manage devices accessing your resources

### Key Concepts

| Concept | What It Is |
|---------|-----------|
| **Tenant** | A dedicated instance of Entra ID representing your organization |
| **User** | An identity with a username and password |
| **Group** | A collection of users to manage access collectively |
| **Service principal** | An identity for applications or services |
| **Managed identity** | Automatically managed identity for Azure resources |

> **Don't confuse:** Entra ID ≠ on-premises Active Directory (AD DS). Entra ID is cloud-native and uses HTTP/HTTPS protocols. On-prem AD DS uses Kerberos and LDAP.

---

## Microsoft Entra Domain Services

**Entra Domain Services** provides managed domain services (like domain join, group policy, LDAP, Kerberos) *without* deploying domain controllers.

| Feature | Entra ID | Entra Domain Services |
|---------|----------|----------------------|
| **Type** | Cloud identity platform | Managed traditional AD services |
| **Protocols** | OAuth, OIDC, SAML | Kerberos, NTLM, LDAP |
| **Use case** | Modern apps, SSO | Legacy apps that need domain join |
| **Domain controllers** | No | Yes (managed by Azure) |

> **Use Entra Domain Services** when you have legacy applications that need Kerberos/LDAP but you don't want to manage domain controllers yourself.

---

## Authentication Methods

### Single Sign-On (SSO)
One set of credentials to access multiple applications. Users sign in once and gain access to everything.

### Multi-Factor Authentication (MFA)
Requires two or more verification factors:

| Factor | Category | Example |
|--------|----------|---------|
| **Something you know** | Knowledge | Password, PIN |
| **Something you have** | Possession | Phone, hardware token |
| **Something you are** | Biometric | Fingerprint, face scan |

> MFA dramatically reduces the risk of compromised accounts. Even if a password is stolen, the attacker needs the second factor.

### Passwordless Authentication
Removes passwords entirely. Methods include:

| Method | How It Works |
|--------|-------------|
| **Windows Hello** | Biometric (face, fingerprint) or PIN tied to a device |
| **Microsoft Authenticator app** | Approve a notification on your phone |
| **FIDO2 security keys** | Physical USB/NFC hardware key |

> **Exam tip:** Passwordless is more secure than password + MFA because there's no password to steal.

---

## External Identities

**External identities** let people outside your organization (partners, vendors, customers) access your resources.

| Type | Who | Use Case |
|------|-----|----------|
| **B2B collaboration** | Partners, vendors | Invite external users to your Entra ID tenant |
| **B2C** | Customers | Let customers sign in with their own identity (Google, Facebook, etc.) |

---

## Conditional Access

**Conditional Access** is Entra ID's tool for automating access decisions based on conditions (signals). It's like an "if-then" policy for access.

**Signals used:**
- User or group membership
- IP location
- Device platform and state
- Application being accessed
- Risk detection (sign-in risk)

**Decisions:**
- Allow access
- Block access
- Require MFA
- Require a compliant device

### Example
> "If a user signs in from an unknown location AND is accessing a sensitive app, THEN require MFA."

```mermaid
graph LR
    A["User Sign-In<br/>(Signal)"] --> B{"Conditional<br/>Access Policy"}
    B -->|"Known device<br/>+ known location"| C["✅ Allow"]
    B -->|"Unknown location"| D["🔒 Require MFA"]
    B -->|"High risk detected"| E["❌ Block"]
```

> **Exam tip:** Conditional Access requires Entra ID Premium P1 or P2 license.

---

## Azure Role-Based Access Control (RBAC)

**RBAC** controls who has access to Azure resources, what they can do with those resources, and what areas they can access. It follows the **principle of least privilege**.

### Key Components

| Component | What It Is | Example |
|-----------|-----------|---------|
| **Security principal** | Who is requesting access | User, group, service principal |
| **Role definition** | A collection of permissions | Reader, Contributor, Owner |
| **Scope** | Where the access applies | Management group, subscription, resource group, resource |

### Built-in Roles

| Role | Permissions |
|------|------------|
| **Owner** | Full access + can assign roles to others |
| **Contributor** | Full access to manage resources, cannot assign roles |
| **Reader** | View-only access |
| **User Access Administrator** | Manage user access to Azure resources |

### How RBAC Applies

RBAC is **additive** — permissions are combined across all role assignments. If one role gives you read access and another gives write access, you have both.

RBAC is applied at a **scope**, and permissions **inherit downward** (management group → subscription → resource group → resource).

> **Don't confuse:** RBAC (Azure resource access) vs. Entra ID roles (identity management). RBAC controls what you can do with Azure resources. Entra ID roles control what you can do within the identity platform.

---

## Zero Trust Model

**Zero Trust** assumes no user, device, or network is inherently trusted — even if they're inside the corporate network.

### Core Principles

| Principle | What It Means |
|-----------|--------------|
| **Verify explicitly** | Always authenticate and authorize based on all available data points |
| **Use least privilege access** | Give only the minimum permissions needed |
| **Assume breach** | Design as if attackers are already inside the network |

> **Traditional security:** "Trust everyone inside the firewall."
> **Zero Trust:** "Trust nobody. Verify everything."

---

## Defense in Depth

**Defense in depth** is a layered approach to security. Each layer provides protection so that if one layer fails, the next one catches the threat.

### The Seven Layers

```mermaid
graph TB
    A["🏢 Physical Security<br/>Datacenter access controls"]
    B["🔐 Identity & Access<br/>MFA, Conditional Access, SSO"]
    C["🔲 Perimeter<br/>DDoS protection, firewalls"]
    D["🌐 Network<br/>NSGs, segmentation, deny by default"]
    E["🖥️ Compute<br/>VM security, patching, endpoint protection"]
    F["📱 Application<br/>Secure coding, vulnerability scanning"]
    G["📊 Data<br/>Encryption, access controls"]

    A --> B --> C --> D --> E --> F --> G
```

| Layer | What It Protects | Azure Examples |
|-------|-----------------|----------------|
| **Physical** | Datacenter buildings | Microsoft manages this |
| **Identity & Access** | User authentication | Entra ID, MFA, Conditional Access |
| **Perimeter** | Network boundary | Azure DDoS Protection, Azure Firewall |
| **Network** | Internal network traffic | NSGs, VNet segmentation |
| **Compute** | VMs and servers | Patching, endpoint protection |
| **Application** | App-level vulnerabilities | Secure development, WAF |
| **Data** | The actual data | Encryption at rest and in transit |

---

## Microsoft Defender for Cloud

**Microsoft Defender for Cloud** is a unified security management system that provides threat protection across Azure, on-premises, and multi-cloud environments.

### Key Features

| Feature | What It Does |
|---------|-------------|
| **Security posture management** | Continuously assesses your environment and provides a **Secure Score** |
| **Secure Score** | A percentage rating of your security posture with recommendations to improve |
| **Security recommendations** | Actionable suggestions to harden your environment |
| **Threat protection** | Detects and alerts on threats across compute, data, and network layers |
| **Regulatory compliance** | Dashboards showing compliance with standards (ISO, SOC, PCI, etc.) |
| **Multi-cloud** | Works with Azure, AWS, and GCP |

---

## Common Confusions — Master Comparison

These are frequently mixed up on the exam:

| Concept A | Concept B | How They Differ |
|-----------|-----------|----------------|
| **Entra ID** | **On-prem AD DS** | Entra ID = cloud, OAuth/OIDC. AD DS = on-prem, Kerberos/LDAP. Not the same thing. |
| **Entra ID** | **Entra Domain Services** | Entra ID = modern cloud identity. Domain Services = managed legacy protocols (Kerberos/LDAP) without DCs. |
| **MFA** | **Conditional Access** | MFA = a type of verification. Conditional Access = the policy engine that decides WHEN to require MFA (or block, or require compliant device). |
| **MFA** | **Passwordless** | MFA adds factors to a password. Passwordless removes the password entirely (FIDO2, Hello, Authenticator). |
| **RBAC** | **Azure Policy** | RBAC = WHO can access. Policy = WHAT is allowed. Different tools, different questions. |
| **RBAC** | **Conditional Access** | RBAC = what you can do with resources (authorization). CA = under what conditions you can sign in (authentication policy). |
| **Conditional Access** | **Azure Policy** | CA = controls sign-in conditions for users. Policy = controls what resources can be created/configured. |
| **B2B** | **B2C** | B2B = invite partners/vendors into YOUR tenant. B2C = let customers use THEIR identity (Google, Facebook) to access your app. |
| **Defender for Cloud** | **Azure Advisor (Security)** | Defender = security posture + threat detection + Secure Score. Advisor Security = just recommendations. |

---

## 🎯 Exam-Focused Notes

> **High-yield fact:** Entra ID = cloud identity service. Not the same as on-prem Active Directory.

> **High-yield fact:** MFA = something you know + something you have + something you are. Requires at least 2.

> **High-yield fact:** RBAC is additive. Owner > Contributor > Reader. Applied at scope, inherits downward.

> **High-yield fact:** Zero Trust = verify explicitly, least privilege, assume breach.

> **High-yield fact:** Defender for Cloud provides a Secure Score and works across Azure, on-prem, and multi-cloud.

> **Common trap:** Conditional Access ≠ MFA. Conditional Access can *require* MFA, but it can also block access or require a compliant device.

> **Don't confuse:** RBAC (resource access) vs. Conditional Access (sign-in conditions). RBAC = what can you do. Conditional Access = under what conditions can you sign in.

---

## Mini Recap

- **Entra ID:** Cloud identity and access management (authentication + authorization)
- **Entra Domain Services:** Managed legacy AD services (Kerberos, LDAP)
- **Authentication:** SSO, MFA, passwordless
- **External identities:** B2B (partners) and B2C (customers)
- **Conditional Access:** If-then policies for access decisions
- **RBAC:** Who can do what at which scope. Owner > Contributor > Reader.
- **Zero Trust:** Verify explicitly, least privilege, assume breach
- **Defense in depth:** Seven security layers from physical to data
- **Defender for Cloud:** Security posture, Secure Score, threat protection

---

## ✅ Practice Questions

1. **Which Entra ID feature lets you require MFA only when users sign in from unknown locations?**
   - A) RBAC
   - B) Conditional Access
   - C) Azure Policy
   - D) Microsoft Defender

   <details><summary>Answer</summary>B — Conditional Access creates if-then policies based on signals like location, device, and risk.</details>

2. **What are the three principles of the Zero Trust model?**
   - A) Trust but verify, monitor, respond
   - B) Verify explicitly, least privilege access, assume breach
   - C) Encrypt, authenticate, authorize
   - D) Detect, prevent, recover

   <details><summary>Answer</summary>B — Zero Trust: verify explicitly, use least privilege access, assume breach.</details>

3. **An admin needs to give a user view-only access to resources in a resource group. Which RBAC role should they assign?**
   - A) Owner
   - B) Contributor
   - C) Reader
   - D) User Access Administrator

   <details><summary>Answer</summary>C — Reader provides view-only access to resources.</details>

---

[← Previous: Azure Storage](azure-storage.md) | [Next: Azure Migration Tools →](azure-migration-tools.md)
