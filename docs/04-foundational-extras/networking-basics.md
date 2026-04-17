# 🌐 Basic Networking for Cloud Learners

> **⚠️ FOUNDATIONAL EXTRA** — Supporting background material, not a core AZ-900 exam objective.

---

## Core Networking Concepts

| Concept | What It Is |
|---------|-----------|
| **IP Address** | A unique numerical label for every device on a network (like a street address) |
| **Public IP** | An address reachable from the internet |
| **Private IP** | An address only reachable within a private network (e.g., 10.x.x.x, 192.168.x.x) |
| **Subnet** | A smaller segment within a larger network |
| **Port** | A numbered endpoint for a specific type of traffic (HTTP = 80, HTTPS = 443, SSH = 22, RDP = 3389) |
| **Protocol** | A set of rules for communication (TCP, UDP, HTTP, HTTPS) |
| **Firewall** | A device/software that filters traffic based on rules |
| **Load Balancer** | Distributes incoming traffic across multiple servers |

---

## DNS Basics

**DNS (Domain Name System)** translates human-readable domain names into IP addresses.

```
You type: www.microsoft.com
DNS resolves to: 20.70.246.20
Your browser connects to: 20.70.246.20
```

### How DNS Works (Simplified)
1. You enter a URL in your browser
2. Your computer asks a DNS resolver: "What's the IP for this domain?"
3. The resolver queries DNS servers (root → TLD → authoritative)
4. The authoritative DNS server returns the IP address
5. Your browser connects to that IP

### Common DNS Record Types

| Record | Purpose |
|--------|---------|
| **A** | Maps a domain to an IPv4 address |
| **AAAA** | Maps a domain to an IPv6 address |
| **CNAME** | Maps a domain to another domain name (alias) |
| **MX** | Directs email to a mail server |
| **TXT** | Stores text information (often used for verification) |

> **Azure connection:** Azure DNS hosts your DNS records. When you configure a custom domain for an App Service, you create DNS records.

---

## How This Helps with Azure

Understanding physical networking concepts makes Azure networking intuitive:

| Physical Concept | Azure Equivalent | What Changes |
|-----------------|-----------------|-------------|
| Physical network | Virtual Network (VNet) | Software-defined, no cables needed |
| Network switch | Subnet routing | Automatic within a VNet |
| Hardware firewall | NSG / Azure Firewall | Rules defined in the portal, not on a physical device |
| Load balancer appliance | Azure Load Balancer | Managed, auto-scales |
| DNS server | Azure DNS | Hosted on Microsoft's global network |
| VPN hardware | VPN Gateway | Managed, no physical device to maintain |
| Dedicated leased line | ExpressRoute | Private connection via a partner, not your own cable |

### Key Takeaway

> The same networking principles that govern physical networks also govern cloud networks. VNets, subnets, firewalls, load balancers, DNS — they all work the same way conceptually. The difference is that in the cloud, they're software-defined and managed, so you configure them through a portal or CLI instead of plugging in cables.

### Ports to Know

| Port | Protocol | Why It Matters |
|:----:|----------|---------------|
| 22 | SSH | Connect to Linux VMs |
| 80 | HTTP | Unencrypted web traffic |
| 443 | HTTPS | Encrypted web traffic |
| 3389 | RDP | Connect to Windows VMs |

> When you create NSG rules in Azure, you'll specify these port numbers. Knowing what they mean helps you configure security correctly.

---

[← Previous: How Cloud Works](how-cloud-works.md) | [Next: Virtualization and Containers →](virtualization-and-containers.md)
