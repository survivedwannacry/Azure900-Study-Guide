# 🌐 Azure Networking Services

> **AZ-900 Domain:** Describe Azure Architecture and Services (35–40%)
> **Objective:** Describe virtual networking, VNets, subnets, peering, Azure DNS, VPN Gateway, ExpressRoute, public and private endpoints

---

## Azure Virtual Network (VNet)

A **Virtual Network (VNet)** is the fundamental building block for your private network in Azure. It enables Azure resources to securely communicate with each other, the internet, and on-premises networks.

### Key Facts
| Aspect | Detail |
|--------|--------|
| **Scope** | A VNet exists within a single region |
| **Isolation** | Each VNet is isolated from other VNets by default |
| **Address space** | You define a private IP address range (e.g., 10.0.0.0/16) |
| **Free** | VNets themselves are free; you pay for certain features (gateways, peering traffic) |

### What VNets Enable
- Communication between Azure resources
- Communication with on-premises networks
- Filtering and routing of network traffic
- Isolation and segmentation of resources

---

## Subnets

A **subnet** is a range of IP addresses within a VNet. Subnets let you segment your VNet into smaller networks.

| Purpose | Example |
|---------|---------|
| **Organize resources** | Put web servers in one subnet, databases in another |
| **Apply security rules** | Use Network Security Groups (NSGs) at the subnet level |
| **Control traffic** | Route traffic between subnets with custom rules |

```mermaid
graph TB
    VNet["VNet: 10.0.0.0/16"]
    VNet --> Sub1["Subnet A: 10.0.1.0/24<br/>Web Servers"]
    VNet --> Sub2["Subnet B: 10.0.2.0/24<br/>Databases"]
    VNet --> Sub3["Subnet C: 10.0.3.0/24<br/>App Servers"]
```

---

## VNet Peering

**VNet peering** connects two VNets so resources in each can communicate privately — as if they were on the same network.

| Type | What It Connects |
|------|-----------------|
| **Regional peering** | Two VNets in the same region |
| **Global peering** | Two VNets in different regions |

### Key Facts
- Traffic between peered VNets uses the **Microsoft backbone network** (not the public internet)
- Peering is **not transitive** — if VNet A peers with VNet B, and VNet B peers with VNet C, VNet A does NOT automatically connect to VNet C
- Low latency, high bandwidth

---

## Azure DNS

**Azure DNS** is a hosting service for DNS domains. It lets you manage your DNS records using Azure infrastructure.

| Feature | Detail |
|---------|--------|
| **What it does** | Translates domain names (e.g., contoso.com) to IP addresses |
| **Integration** | Manages records directly in the Azure portal |
| **Reliability** | Runs on Azure's global network of name servers |
| **Not a registrar** | Azure DNS does NOT let you buy domain names — you buy them elsewhere and manage records in Azure DNS |

---

## Connecting to On-Premises Networks

### Azure VPN Gateway

A **VPN Gateway** sends encrypted traffic between an Azure VNet and an on-premises network (or another VNet) over the **public internet**.

| Feature | Detail |
|---------|--------|
| **Encryption** | IPsec/IKE tunnel |
| **Connection types** | Site-to-Site (S2S), Point-to-Site (P2S), VNet-to-VNet |
| **Uses** | Connect on-prem to Azure securely over the internet |
| **Cost** | Lower than ExpressRoute |
| **Bandwidth** | Limited by internet connection |

**Types of VPN connections:**
| Type | What It Connects |
|------|-----------------|
| **Site-to-Site (S2S)** | On-premises network ↔ Azure VNet |
| **Point-to-Site (P2S)** | Single device (laptop) ↔ Azure VNet |
| **VNet-to-VNet** | Azure VNet ↔ Azure VNet |

### Azure ExpressRoute

**ExpressRoute** creates a **private, dedicated connection** between your on-premises network and Azure. Traffic does NOT go over the public internet.

| Feature | Detail |
|---------|--------|
| **Private connection** | Through a connectivity provider (not the internet) |
| **Higher bandwidth** | Up to 100 Gbps |
| **Lower latency** | More consistent than VPN |
| **Higher cost** | Significantly more expensive than VPN Gateway |
| **Use case** | Large enterprises, regulated industries, high-throughput workloads |

### VPN Gateway vs. ExpressRoute

| Feature | VPN Gateway | ExpressRoute |
|---------|:-----------:|:------------:|
| **Goes over** | Public internet (encrypted) | Private dedicated connection |
| **Encryption** | Built-in (IPsec) | Optional (not encrypted by default) |
| **Bandwidth** | Up to ~10 Gbps | Up to 100 Gbps |
| **Latency** | Variable | Consistent, low |
| **Cost** | Lower | Higher |
| **Best for** | Small/medium businesses | Enterprise, regulated workloads |

> **Exam tip:** ExpressRoute does NOT go over the internet and is NOT encrypted by default. VPN Gateway IS encrypted but goes over the internet.

---

## Public and Private Endpoints

| Endpoint Type | What It Is | Access |
|---------------|-----------|--------|
| **Public endpoint** | A service exposed to the internet via a public IP | Accessible from anywhere |
| **Private endpoint** | A service accessed via a private IP inside your VNet | Accessible only from within the VNet |

**Private endpoints** bring Azure PaaS services (like Storage or SQL Database) into your VNet, so traffic never leaves the Microsoft network.

> Use private endpoints when you need to access Azure services without exposing them to the public internet.

---

## Network Security Groups (NSGs)

An **NSG** contains security rules that filter network traffic to and from Azure resources.

| Feature | Detail |
|---------|--------|
| **Attached to** | Subnets or individual NICs (network interfaces) |
| **Rules** | Allow or deny traffic by source, destination, port, and protocol |
| **Default rules** | Allow intra-VNet and outbound internet; deny inbound internet |
| **Priority** | Lower number = higher priority (evaluated first) |

---

## Common Confusions — Networking Edition

| Confused Pair | How to Remember |
|--------------|----------------|
| **VPN Gateway vs. ExpressRoute** | VPN = **V**ery **P**rotected, over i**N**ternet. ExpressRoute = **Express** private lane (but NOT encrypted). |
| **VNet Peering vs. VPN Gateway** | Peering = connects VNets to VNets (Azure-to-Azure). VPN Gateway = connects on-prem to Azure. |
| **Public endpoint vs. Private endpoint** | Public = has a public IP, accessible from internet. Private = has a private IP inside your VNet, no internet exposure. |
| **NSG vs. Azure Firewall** | NSG = simple allow/deny rules at subnet or NIC level. Firewall = centralized, stateful, enterprise-grade. |
| **Availability Zone vs. Region** | Zone = one building in a city (datacenter in a region). Region = the city itself. |
| **Regional peering vs. Global peering** | Regional = same Azure region. Global = different Azure regions. Both use Microsoft backbone (not internet). |

> **Analogy for VPN vs. ExpressRoute:** VPN Gateway is like sending a locked briefcase through the public mail (encrypted, but goes through public routes). ExpressRoute is like hiring a private courier with a dedicated road (private path, but the briefcase isn't locked unless you add encryption yourself).

---

## 🎯 Exam-Focused Notes

> **High-yield fact:** VNets are regional. To connect VNets across regions, use global VNet peering.

> **High-yield fact:** VNet peering is NOT transitive.

> **High-yield fact:** ExpressRoute = private, dedicated, NOT encrypted by default. VPN Gateway = public internet, encrypted.

> **Common trap:** Azure DNS hosts DNS records but does NOT sell domain names.

> **Don't confuse:** Private endpoints (PaaS into your VNet) vs. service endpoints (optimize routing to PaaS — less common on AZ-900).

---

## 🧠 Exam Essentials

> **Memorize:** VPN Gateway = internet + encrypted · ExpressRoute = private + not encrypted by default · Peering is not transitive · NSG rules: lower number = higher priority

---

## Mini Recap

- **VNet:** Private network in Azure. Regional. Isolated by default.
- **Subnets:** Segments within a VNet for organization and security.
- **Peering:** Connects VNets privately. Not transitive.
- **Azure DNS:** Host DNS records (but can't buy domains).
- **VPN Gateway:** Encrypted tunnel over the public internet.
- **ExpressRoute:** Private dedicated connection, higher cost, not encrypted by default.
- **Public endpoints:** Accessible from the internet.
- **Private endpoints:** Accessible only within your VNet.

---

## ✅ Practice Questions

1. **What is the key difference between VPN Gateway and ExpressRoute?**
   - A) VPN Gateway is private; ExpressRoute uses the internet
   - B) VPN Gateway uses the internet; ExpressRoute is a private dedicated connection
   - C) Both use the public internet
   - D) ExpressRoute is free; VPN Gateway costs money

   <details><summary>Answer</summary>B — VPN Gateway sends encrypted traffic over the public internet. ExpressRoute uses a private connection.</details>

2. **VNet A is peered with VNet B, and VNet B is peered with VNet C. Can VNet A communicate with VNet C?**
   - A) Yes, peering is transitive
   - B) No, peering is not transitive
   - C) Only if they're in the same region
   - D) Only with ExpressRoute

   <details><summary>Answer</summary>B — VNet peering is not transitive. VNet A must be directly peered with VNet C.</details>

3. **A company wants to access Azure SQL Database without exposing it to the public internet. What should they use?**
   - A) A public endpoint
   - B) A VPN Gateway
   - C) A private endpoint
   - D) Azure DNS

   <details><summary>Answer</summary>C — A private endpoint brings the service into the VNet, keeping traffic private.</details>

---

[← Previous: Azure Compute](azure-compute.md) | [Next: Azure Storage →](azure-storage.md)
