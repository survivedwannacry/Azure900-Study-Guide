# 🔄 DevOps and CI/CD Basics

> **⚠️ FOUNDATIONAL EXTRA** — Supporting background material. The AZ-900 may reference DevOps concepts in the context of Azure DevOps, ARM templates, and Infrastructure as Code.

---

## What Is DevOps?

**DevOps** is a set of practices that combines software **Dev**elopment and IT **Op**erations to shorten the development lifecycle and deliver software continuously with high quality.

> **Analogy:** In a traditional restaurant, the chef (developer) makes the food and throws it over the counter to the waiter (operations) to serve. If something goes wrong, they blame each other. DevOps is like making them work *together* in an open kitchen — they share responsibility from cooking to serving.

### Key Principles

| Principle | What It Means | Azure Connection |
|-----------|--------------|------------------|
| **Collaboration** | Dev and Ops work as one team | Azure DevOps brings tools together |
| **Automation** | Automate testing, building, deploying | Azure Pipelines, GitHub Actions |
| **Continuous improvement** | Monitor, learn, iterate | Azure Monitor, Application Insights |
| **Infrastructure as Code** | Treat infra like software | ARM templates, Bicep |
| **Fast feedback** | Detect problems early | Automated testing, alerts |

---

## What Is CI/CD?

| Term | Full Name | What It Does | Analogy |
|------|-----------|-------------|---------|
| **CI** | Continuous Integration | Automatically builds and tests code every time a developer pushes changes | Spell-checking your essay every time you write a new paragraph |
| **CD** | Continuous Delivery | Automatically prepares code for release to production (may need manual approval) | Packaging a finished product and placing it on the loading dock, ready to ship |
| **CD** | Continuous Deployment | Automatically deploys every change that passes tests to production | The product ships the moment it's packaged — no human intervention |

### The Pipeline Visualized

```
Developer pushes code
    → BUILD: Compile code, install dependencies
        → TEST: Run automated tests
            → STAGE: Deploy to staging environment
                → DEPLOY: Deploy to production
                    → MONITOR: Watch for issues
```

Each step is automated. If any step fails, the pipeline stops and alerts the team.

---

## Azure DevOps Services

| Service | What It Does | Think of It As |
|---------|-------------|---------------|
| **Azure Boards** | Work tracking (tasks, bugs, sprints) | A project management board (like Jira) |
| **Azure Repos** | Git repositories for source code | GitHub-like code hosting |
| **Azure Pipelines** | CI/CD automation | The conveyor belt from code to production |
| **Azure Test Plans** | Manual and automated testing tools | QA toolkit |
| **Azure Artifacts** | Package management (npm, NuGet, Maven) | A warehouse for reusable code packages |

> **GitHub Actions** is an alternative to Azure Pipelines. Since Microsoft owns GitHub, both integrate deeply with Azure.

---

## How CI/CD Relates to Azure (For AZ-900)

| AZ-900 Concept | CI/CD Connection |
|----------------|-----------------|
| **ARM templates** | Deployed through CI/CD pipelines for repeatable infrastructure |
| **Azure Policy** | Enforced during deployment — pipelines that create non-compliant resources will fail |
| **Infrastructure as Code** | The entire reason CI/CD matters for infrastructure — treat infra changes like code changes |
| **Azure Monitor / App Insights** | The "monitor" step in the pipeline — catch issues after deployment |
| **Resource tags** | Applied automatically through templates in pipelines |

---

## Why This Matters for AZ-900

The exam won't ask you to build a pipeline, but it may ask:
- Why IaC is beneficial (consistency, repeatability, version control)
- What ARM templates do (declarative, idempotent deployments)
- How Azure DevOps fits into the Azure ecosystem
- Why automation reduces human error

Understanding CI/CD makes the governance and IaC sections much more intuitive.

---

[← Previous: APIs Explained](apis-explained.md) | [Next: Git and GitHub Basics →](git-and-github-basics.md)
