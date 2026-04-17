# 🖥️ Cheatsheet: Azure Compute Services

| Service | Type | Best For | Key Fact |
|---------|------|----------|----------|
| **Azure VMs** | IaaS | Full OS control, lift-and-shift | You manage the OS |
| **VM Scale Sets** | IaaS | Auto-scaling identical VMs | Auto-scales based on demand |
| **Availability Sets** | IaaS | HA within a datacenter | Fault domains + update domains |
| **Azure Virtual Desktop** | PaaS/DaaS | Remote desktops | Multi-session Windows 10/11 |
| **Azure App Service** | PaaS | Web apps, APIs | No VM management needed |
| **Azure Container Instances** | PaaS | Simple container runs | Fastest way to run a container |
| **Azure Kubernetes Service** | PaaS | Container orchestration at scale | For complex multi-container apps |
| **Azure Functions** | Serverless | Event-driven code | Pay per execution, zero idle cost |

## Quick Decision Tree

```
Need full OS control?
  → Yes → Azure VMs (+ Scale Sets for auto-scaling)
  → No → Need to run containers?
    → Yes → Simple? → ACI. Complex? → AKS.
    → No → Event-driven short tasks?
      → Yes → Azure Functions
      → No → Web app or API?
        → Yes → Azure App Service
```

## Key Comparisons

**VM Scale Sets vs. Availability Sets:**
- Scale Sets = **auto-scale** identical VMs (horizontal scaling)
- Availability Sets = protect against **hardware failure** (fault/update domains)

**Containers vs. VMs:**
- Containers = lightweight, seconds to start, share host OS
- VMs = heavy, minutes to start, full OS isolation
