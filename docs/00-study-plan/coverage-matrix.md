# 📋 AZ-900 Coverage Matrix

Every official exam objective mapped to the file(s) that cover it, with scope classification.

> **Core** = directly tested on the AZ-900 exam
> **Supporting** = helpful background that deepens understanding but is not a primary exam objective

---

## Domain 1: Describe Cloud Concepts (25–30%)

### 1.1 Describe cloud computing

| Official Objective | Covered In | Scope |
|--------------------|-----------|:-----:|
| Define cloud computing | `01-cloud-concepts/cloud-computing-basics.md` | Core |
| Describe the shared responsibility model | `01-cloud-concepts/shared-responsibility-model.md` | Core |
| Define cloud models (public, private, hybrid) | `01-cloud-concepts/cloud-models.md` | Core |
| Identify appropriate use cases for each cloud model | `01-cloud-concepts/cloud-models.md` | Core |
| Describe the consumption-based model | `01-cloud-concepts/consumption-based-model.md` | Core |
| Compare cloud pricing models | `01-cloud-concepts/consumption-based-model.md` | Core |
| Describe serverless | `01-cloud-concepts/consumption-based-model.md`, `02-azure-architecture-and-services/azure-compute.md` | Core |

### 1.2 Describe the benefits of using cloud services

| Official Objective | Covered In | Scope |
|--------------------|-----------|:-----:|
| Describe the benefits of high availability and scalability | `01-cloud-concepts/benefits-of-cloud.md` | Core |
| Describe the benefits of reliability and predictability | `01-cloud-concepts/benefits-of-cloud.md` | Core |
| Describe the benefits of security and governance | `01-cloud-concepts/benefits-of-cloud.md` | Core |
| Describe the benefits of manageability in the cloud | `01-cloud-concepts/benefits-of-cloud.md` | Core |
| Describe SLAs and composite SLAs | `01-cloud-concepts/sla-reference.md` | Core |

### 1.3 Describe cloud service types

| Official Objective | Covered In | Scope |
|--------------------|-----------|:-----:|
| Describe Infrastructure as a Service (IaaS) | `01-cloud-concepts/iaas-paas-saas.md` | Core |
| Describe Platform as a Service (PaaS) | `01-cloud-concepts/iaas-paas-saas.md` | Core |
| Describe Software as a Service (SaaS) | `01-cloud-concepts/iaas-paas-saas.md` | Core |
| Identify appropriate use cases for IaaS, PaaS, SaaS | `01-cloud-concepts/iaas-paas-saas.md` | Core |

---

## Domain 2: Describe Azure Architecture and Services (35–40%)

### 2.1 Describe the core architectural components of Azure

| Official Objective | Covered In | Scope |
|--------------------|-----------|:-----:|
| Describe Azure regions | `02-azure-architecture-and-services/azure-regions-and-zones.md` | Core |
| Describe region pairs | `02-azure-architecture-and-services/azure-regions-and-zones.md` | Core |
| Describe sovereign regions | `02-azure-architecture-and-services/azure-regions-and-zones.md` | Core |
| Describe availability zones | `02-azure-architecture-and-services/azure-regions-and-zones.md` | Core |
| Describe Azure datacenters | `02-azure-architecture-and-services/azure-regions-and-zones.md` | Core |
| Describe Azure resources and resource groups | `02-azure-architecture-and-services/azure-hierarchy.md` | Core |
| Describe subscriptions | `02-azure-architecture-and-services/azure-hierarchy.md` | Core |
| Describe management groups | `02-azure-architecture-and-services/azure-hierarchy.md` | Core |
| Describe the hierarchy of resource groups, subscriptions, and management groups | `02-azure-architecture-and-services/azure-hierarchy.md`, `09-diagrams/mermaid-diagrams.md` | Core |

### 2.2 Describe Azure compute and networking services

| Official Objective | Covered In | Scope |
|--------------------|-----------|:-----:|
| Compare compute types (containers, VMs, functions) | `02-azure-architecture-and-services/azure-compute.md` | Core |
| Describe VM options (VMs, Scale Sets, availability sets, Azure Virtual Desktop) | `02-azure-architecture-and-services/azure-compute.md` | Core |
| Describe resources required for VMs | `02-azure-architecture-and-services/azure-compute.md` | Core |
| Describe application hosting options (web apps, containers, VMs) | `02-azure-architecture-and-services/azure-compute.md` | Core |
| Describe virtual networking (VNets, subnets, peering, Azure DNS, VPN Gateway, ExpressRoute) | `02-azure-architecture-and-services/azure-networking.md` | Core |
| Define public and private endpoints | `02-azure-architecture-and-services/azure-networking.md` | Core |

### 2.3 Describe Azure storage services

| Official Objective | Covered In | Scope |
|--------------------|-----------|:-----:|
| Compare Azure Storage services | `02-azure-architecture-and-services/azure-storage.md` | Core |
| Describe storage tiers | `02-azure-architecture-and-services/azure-storage.md` | Core |
| Describe redundancy options | `02-azure-architecture-and-services/azure-storage.md` | Core |
| Describe storage account options and storage types | `02-azure-architecture-and-services/azure-storage.md` | Core |
| Identify options for moving files (AzCopy, Storage Explorer, Azure File Sync) | `02-azure-architecture-and-services/azure-storage.md` | Core |
| Describe migration options (Azure Migrate, Azure Data Box) | `02-azure-architecture-and-services/azure-migration-tools.md` | Core |

### 2.4 Describe Azure identity, access, and security

| Official Objective | Covered In | Scope |
|--------------------|-----------|:-----:|
| Describe Microsoft Entra ID | `02-azure-architecture-and-services/azure-identity-and-security.md` | Core |
| Describe Microsoft Entra Domain Services | `02-azure-architecture-and-services/azure-identity-and-security.md` | Core |
| Describe authentication methods (SSO, MFA, passwordless) | `02-azure-architecture-and-services/azure-identity-and-security.md` | Core |
| Describe external identities | `02-azure-architecture-and-services/azure-identity-and-security.md` | Core |
| Describe Conditional Access | `02-azure-architecture-and-services/azure-identity-and-security.md` | Core |
| Describe Azure RBAC | `02-azure-architecture-and-services/azure-identity-and-security.md` | Core |
| Describe the Zero Trust model | `02-azure-architecture-and-services/azure-identity-and-security.md` | Core |
| Describe the defense-in-depth model | `02-azure-architecture-and-services/azure-identity-and-security.md`, `09-diagrams/mermaid-diagrams.md` | Core |
| Describe Microsoft Defender for Cloud | `02-azure-architecture-and-services/azure-identity-and-security.md` | Core |

---

## Domain 3: Describe Azure Management and Governance (30–35%)

### 3.1 Describe cost management in Azure

| Official Objective | Covered In | Scope |
|--------------------|-----------|:-----:|
| Describe factors that can affect costs in Azure | `03-azure-management-and-governance/azure-cost-management.md` | Core |
| Compare the Pricing calculator and the Total Cost of Ownership (TCO) calculator | `03-azure-management-and-governance/azure-cost-management.md` | Core |
| Describe Cost Management capabilities | `03-azure-management-and-governance/azure-cost-management.md` | Core |
| Describe the purpose of tags | `03-azure-management-and-governance/azure-cost-management.md` | Core |

### 3.2 Describe features and tools in Azure for governance and compliance

| Official Objective | Covered In | Scope |
|--------------------|-----------|:-----:|
| Describe the purpose of Microsoft Purview | `03-azure-management-and-governance/azure-governance.md` | Core |
| Describe the purpose of Azure Policy | `03-azure-management-and-governance/azure-governance.md` | Core |
| Describe the purpose of resource locks | `03-azure-management-and-governance/azure-governance.md` | Core |

### 3.3 Describe features and tools for managing and deploying Azure resources

| Official Objective | Covered In | Scope |
|--------------------|-----------|:-----:|
| Describe the Azure portal | `03-azure-management-and-governance/azure-governance.md` | Core |
| Describe Azure Cloud Shell (including Azure CLI and Azure PowerShell) | `03-azure-management-and-governance/azure-governance.md` | Core |
| Describe the purpose of Azure Arc | `03-azure-management-and-governance/azure-governance.md` | Core |
| Describe Infrastructure as Code | `03-azure-management-and-governance/azure-governance.md` | Core |
| Describe Azure Resource Manager and ARM templates | `03-azure-management-and-governance/azure-governance.md` | Core |

### 3.4 Describe monitoring tools in Azure

| Official Objective | Covered In | Scope |
|--------------------|-----------|:-----:|
| Describe the purpose of Azure Advisor | `03-azure-management-and-governance/azure-management-tools.md` | Core |
| Describe Azure Service Health | `03-azure-management-and-governance/azure-management-tools.md` | Core |
| Describe Azure Monitor (including Log Analytics, alerts, Application Insights) | `03-azure-management-and-governance/azure-monitoring.md` | Core |

---

## Foundational Extras (Supporting Context)

| Topic | Covered In | Scope |
|-------|-----------|:-----:|
| How cloud computing works under the hood | `04-foundational-extras/how-cloud-works.md` | Supporting |
| Basic networking and DNS | `04-foundational-extras/networking-basics.md` | Supporting |
| Virtualization and containers | `04-foundational-extras/virtualization-and-containers.md` | Supporting |
| What APIs are | `04-foundational-extras/apis-explained.md` | Supporting |
| DevOps and CI/CD basics | `04-foundational-extras/devops-and-cicd.md` | Supporting |
| Git and GitHub basics | `04-foundational-extras/git-and-github-basics.md` | Supporting |
| ARM vs. Bicep vs. Terraform | `04-foundational-extras/iac-tools-compared.md` | Supporting |
| Shared responsibility in real projects | `04-foundational-extras/shared-responsibility-in-practice.md` | Supporting |

---

## Coverage Summary

| Domain | Official Objectives | Files Covering Them | Status |
|--------|:-------------------:|:-------------------:|:------:|
| 1. Cloud Concepts | 16 | 7 files | ✅ Complete |
| 2. Azure Architecture & Services | 25 | 7 files | ✅ Complete |
| 3. Management & Governance | 12 | 4 files | ✅ Complete |
| **Total** | **53** | **18 core files** | **✅ 100% covered** |

---

[Back to README →](../README.md)
