# 📊 Mermaid Diagrams for AZ-900

All key visual concepts rendered as Mermaid diagrams. GitHub renders these natively in markdown.

---

## Azure Resource Hierarchy

```mermaid
graph TB
    Root["🏢 Root Management Group"]
    Root --> MG1["Management Group: IT"]
    Root --> MG2["Management Group: Finance"]
    MG1 --> Sub1["💳 Subscription: Dev"]
    MG1 --> Sub2["💳 Subscription: Prod"]
    MG2 --> Sub3["💳 Subscription: Finance"]
    Sub1 --> RG1["📁 RG: Dev-WebApp"]
    Sub2 --> RG2["📁 RG: Prod-WebApp"]
    Sub2 --> RG3["📁 RG: Prod-Database"]
    Sub3 --> RG4["📁 RG: Finance-Reports"]
    RG1 --> R1["⚙️ App Service"]
    RG2 --> R2["⚙️ App Service"]
    RG3 --> R3["⚙️ SQL Database"]
    RG4 --> R4["⚙️ Storage Account"]
```

> Policies and RBAC inherit downward. Tags do NOT inherit.

---

## Cloud Models

```mermaid
graph LR
    subgraph Public Cloud
        A["☁️ Provider-owned<br/>Shared infrastructure<br/>No CapEx<br/>Most scalable"]
    end
    subgraph Private Cloud
        B["🏢 Organization-owned<br/>Dedicated infrastructure<br/>Most control<br/>Higher CapEx"]
    end
    subgraph Hybrid Cloud
        C["☁️ Public"] <--> D["🏢 Private"]
    end
```

---

## IaaS vs. PaaS vs. SaaS — Responsibility Stack

```mermaid
graph TB
    subgraph IaaS
        direction TB
        I1["☁️ Physical<br/>Infrastructure"]
        I2["👤 OS"]
        I3["👤 Runtime"]
        I4["👤 Applications"]
        I5["👤 Data"]
    end
    subgraph PaaS
        direction TB
        P1["☁️ Physical<br/>Infrastructure"]
        P2["☁️ OS"]
        P3["☁️ Runtime"]
        P4["👤 Applications"]
        P5["👤 Data"]
    end
    subgraph SaaS
        direction TB
        S1["☁️ Physical<br/>Infrastructure"]
        S2["☁️ OS"]
        S3["☁️ Runtime"]
        S4["☁️ Applications"]
        S5["👤 Data"]
    end
```

> ☁️ = Provider manages | 👤 = Customer manages

---

## Azure Networking Overview

```mermaid
graph TB
    Internet["🌐 Internet"]
    Internet --> PubEP["Public Endpoint"]
    Internet --> VPN["VPN Gateway<br/>(Encrypted over internet)"]
    Internet -.->|"NOT via internet"| ER["ExpressRoute<br/>(Private dedicated)"]
    
    subgraph Azure VNet
        PubEP --> Sub1["Subnet A<br/>Web Tier"]
        VPN --> Sub1
        ER --> Sub1
        Sub1 --> Sub2["Subnet B<br/>App Tier"]
        Sub2 --> Sub3["Subnet C<br/>DB Tier"]
        PrivEP["Private Endpoint<br/>(PaaS in VNet)"] --> Sub3
    end
    
    OnPrem["🏢 On-Premises"] --> VPN
    OnPrem --> ER
```

---

## Defense in Depth

```mermaid
graph TB
    L1["🏢 Physical Security<br/>(Datacenter access)"]
    L2["🔐 Identity & Access<br/>(MFA, Conditional Access)"]
    L3["🛡️ Perimeter<br/>(DDoS, Firewall)"]
    L4["🌐 Network<br/>(NSGs, segmentation)"]
    L5["🖥️ Compute<br/>(Patching, endpoint protection)"]
    L6["📱 Application<br/>(Secure code, WAF)"]
    L7["📊 Data<br/>(Encryption, access controls)"]
    
    L1 --> L2 --> L3 --> L4 --> L5 --> L6 --> L7
```

> Outermost = Physical (provider). Innermost = Data (customer).

---

## Identity and Access Flow

```mermaid
graph LR
    User["👤 User"] --> Auth["Authentication<br/>(Who are you?)<br/>Entra ID"]
    Auth --> CA{"Conditional<br/>Access<br/>Policy"}
    CA -->|"Trusted device +<br/>known location"| Allow["✅ Access Granted"]
    CA -->|"Unknown location"| MFA["🔒 Require MFA"]
    CA -->|"High risk"| Block["❌ Access Blocked"]
    MFA --> Allow
    Allow --> RBAC["Authorization<br/>(What can you do?)<br/>RBAC Role Check"]
    RBAC --> Resource["⚙️ Azure Resource"]
```

---

## Azure Monitor Ecosystem

```mermaid
graph TB
    Sources["📡 Data Sources<br/>VMs, Apps, Networks,<br/>Databases, Custom"]
    Sources --> AM["Azure Monitor"]
    AM --> Metrics["📈 Metrics<br/>(real-time numbers)"]
    AM --> Logs["📋 Logs<br/>(detailed records)"]
    Metrics --> Alerts["🔔 Alerts<br/>(notifications)"]
    Logs --> LA["🔍 Log Analytics<br/>(KQL queries)"]
    LA --> Alerts
    AM --> AI["💡 Application Insights<br/>(app performance)"]
    Alerts --> AG["📧 Action Groups<br/>(email, SMS, webhook)"]
```

---

## Governance and Management Tool Relationships

```mermaid
graph TB
    subgraph Governance
        Policy["Azure Policy<br/>(enforce rules)"]
        Locks["Resource Locks<br/>(prevent changes)"]
        RBAC["RBAC<br/>(who can access)"]
        Purview["Microsoft Purview<br/>(data governance)"]
    end
    subgraph Management
        Portal["Azure Portal<br/>(web GUI)"]
        CLI["Azure CLI<br/>(bash-style)"]
        PS["Azure PowerShell<br/>(verb-noun)"]
        Shell["Cloud Shell<br/>(browser CLI)"]
    end
    subgraph Monitoring
        Monitor["Azure Monitor"]
        Advisor["Azure Advisor"]
        Health["Service Health"]
        Defender["Defender for Cloud"]
    end
    Portal --> ARM["Azure Resource Manager"]
    CLI --> ARM
    PS --> ARM
    Shell --> ARM
    ARM --> Resources["⚙️ Azure Resources"]
```

---

## Storage Redundancy

```mermaid
graph LR
    subgraph "Single Region"
        LRS["LRS<br/>3 copies<br/>1 datacenter"]
        ZRS["ZRS<br/>3 copies<br/>3 zones"]
    end
    subgraph "Cross Region"
        GRS["GRS<br/>6 copies<br/>LRS + LRS"]
        GZRS["GZRS<br/>6 copies<br/>ZRS + LRS"]
    end
    LRS -->|"Add zones"| ZRS
    LRS -->|"Add region"| GRS
    ZRS -->|"Add region"| GZRS
```

---

[Back to Study Plan →](../00-study-plan/study-roadmap.md)
