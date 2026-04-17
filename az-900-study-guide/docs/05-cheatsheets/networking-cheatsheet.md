# 🌐 Cheatsheet: Azure Networking

## Core Services

| Service | What It Does | Key Fact |
|---------|-------------|----------|
| **VNet** | Private network in Azure | Regional, isolated by default |
| **Subnet** | Segment within a VNet | Organize resources, apply NSGs |
| **VNet Peering** | Connect two VNets privately | NOT transitive |
| **Azure DNS** | Host DNS records | Not a domain registrar |
| **VPN Gateway** | Encrypted tunnel over internet | IPsec, lower cost |
| **ExpressRoute** | Private dedicated connection | NOT over internet, NOT encrypted by default |
| **NSG** | Network security rules | Firewall at subnet/NIC level |
| **Public Endpoint** | Service exposed to internet | Has public IP |
| **Private Endpoint** | Service inside your VNet | No public exposure |

## VPN Gateway vs. ExpressRoute

| | VPN Gateway | ExpressRoute |
|---|:-:|:-:|
| **Path** | Public internet | Private connection |
| **Encrypted** | ✅ Yes (IPsec) | ❌ Not by default |
| **Bandwidth** | Up to ~10 Gbps | Up to 100 Gbps |
| **Latency** | Variable | Low, consistent |
| **Cost** | Lower | Higher |
| **Best for** | SMBs, remote access | Enterprise, regulated |

## VPN Connection Types

| Type | Connects |
|------|----------|
| **Site-to-Site (S2S)** | On-prem network ↔ Azure VNet |
| **Point-to-Site (P2S)** | Single device ↔ Azure VNet |
| **VNet-to-VNet** | Azure VNet ↔ Azure VNet |

## Key Rules

- VNets are **regional** — one VNet = one region
- Peering is **not transitive** (A↔B + B↔C ≠ A↔C)
- ExpressRoute does **NOT** go over the internet
- Azure DNS **cannot** purchase domain names
- NSG rules: lower priority number = evaluated first
