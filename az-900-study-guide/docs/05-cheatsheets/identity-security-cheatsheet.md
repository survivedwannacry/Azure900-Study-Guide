# 🔐 Cheatsheet: Identity & Security

## Identity Services

| Service | What It Does | Key Fact |
|---------|-------------|----------|
| **Microsoft Entra ID** | Cloud identity & access management | NOT the same as on-prem AD DS |
| **Entra Domain Services** | Managed legacy AD (Kerberos, LDAP) | No domain controllers to manage |
| **SSO** | One login for multiple apps | Fewer passwords to manage |
| **MFA** | 2+ verification factors | Something you know + have + are |
| **Passwordless** | No password needed | Windows Hello, Authenticator, FIDO2 |
| **Conditional Access** | If-then access policies | Requires Entra ID Premium |
| **External Identities** | B2B (partners) / B2C (customers) | Let outsiders access your resources |

## RBAC Built-in Roles

| Role | Can Manage Resources | Can Assign Roles |
|------|:-------------------:|:----------------:|
| **Owner** | ✅ | ✅ |
| **Contributor** | ✅ | ❌ |
| **Reader** | View only | ❌ |
| **User Access Admin** | ❌ | ✅ |

> RBAC is **additive** — permissions combine across role assignments
> RBAC is applied at a **scope** and **inherits downward**

## Zero Trust Principles

| Principle | Meaning |
|-----------|---------|
| **Verify explicitly** | Always authenticate using all available signals |
| **Least privilege** | Give minimum permissions needed |
| **Assume breach** | Design as if attackers are already inside |

## Defense in Depth — 7 Layers

Physical → Identity & Access → Perimeter → Network → Compute → Application → Data

> You ALWAYS protect: **Data** (innermost layer)
> Provider ALWAYS protects: **Physical** (outermost layer)

## Security Tools

| Tool | Purpose |
|------|---------|
| **Microsoft Defender for Cloud** | Security posture + threat protection |
| **Secure Score** | Percentage rating of your security posture |
| **Conditional Access** | Context-based access decisions |
| **NSGs** | Network-level traffic filtering |
| **Azure Firewall** | Managed cloud firewall |
| **DDoS Protection** | Protects against distributed denial-of-service attacks |

## Key Distinctions

- **RBAC** = who can access what resource (authorization)
- **Conditional Access** = under what conditions can you sign in (authentication policy)
- **Azure Policy** = what resources can be created and how (compliance)
- **Resource Locks** = prevent accidental deletion/modification (protection)
