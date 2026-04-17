# 🏗️ Infrastructure as Code: ARM vs. Bicep vs. Terraform

> **⚠️ FOUNDATIONAL EXTRA** — ARM templates are an official AZ-900 topic. Bicep and Terraform are included here as helpful context but are not core exam objectives.

---

## Why IaC Matters

Infrastructure as Code (IaC) lets you define your cloud infrastructure in text files instead of manually configuring resources through a GUI. This brings software engineering practices (version control, code review, automated testing) to infrastructure management.

---

## Comparison of IaC Tools

| Feature | ARM Templates | Bicep | Terraform |
|---------|:------------:|:-----:|:---------:|
| **Provider** | Microsoft (native Azure) | Microsoft (native Azure) | HashiCorp (third-party) |
| **Language** | JSON | Bicep DSL (simpler than JSON) | HCL (HashiCorp Configuration Language) |
| **Azure-native** | Yes | Yes (compiles to ARM) | No (multi-cloud) |
| **Multi-cloud** | No | No | Yes (Azure, AWS, GCP, etc.) |
| **Learning curve** | Steep (verbose JSON) | Moderate (cleaner syntax) | Moderate |
| **AZ-900 relevance** | ✅ Tested directly | Mentioned but not tested deeply | Not an AZ-900 topic |

---

## Quick Syntax Comparison

### ARM Template (JSON)
```json
{
  "type": "Microsoft.Storage/storageAccounts",
  "apiVersion": "2021-02-01",
  "name": "mystorageaccount",
  "location": "eastus",
  "sku": { "name": "Standard_LRS" },
  "kind": "StorageV2"
}
```

### Bicep
```bicep
resource storageAccount 'Microsoft.Storage/storageAccounts@2021-02-01' = {
  name: 'mystorageaccount'
  location: 'eastus'
  sku: { name: 'Standard_LRS' }
  kind: 'StorageV2'
}
```

### Terraform
```hcl
resource "azurerm_storage_account" "example" {
  name                     = "mystorageaccount"
  resource_group_name      = azurerm_resource_group.example.name
  location                 = "eastus"
  account_tier             = "Standard"
  account_replication_type = "LRS"
}
```

---

## What to Know for AZ-900

- **ARM templates** are the official IaC tool for Azure — JSON, declarative, idempotent
- **Bicep** is a simpler syntax that compiles to ARM templates (may be mentioned)
- **Terraform** is multi-cloud but is NOT an AZ-900 topic
- The exam cares about the *concept* of IaC and ARM templates, not about writing actual templates

---

[← Previous: Git and GitHub Basics](git-and-github-basics.md) | [Back to Study Plan →](../00-study-plan/study-roadmap.md)
