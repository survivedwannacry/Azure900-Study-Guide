# 🐙 Git and GitHub Basics

> **⚠️ FOUNDATIONAL EXTRA** — Supporting background material, not a core AZ-900 exam objective.

---

## What Is Git?

**Git** is a distributed version control system that tracks changes in code files. It lets multiple people work on the same project without overwriting each other's work.

### Core Concepts

| Concept | What It Is |
|---------|-----------|
| **Repository (repo)** | A project folder tracked by Git |
| **Commit** | A saved snapshot of changes |
| **Branch** | An independent line of development |
| **Merge** | Combining changes from one branch into another |
| **Pull request (PR)** | A request to merge your branch into another (includes code review) |
| **Clone** | Download a copy of a remote repo to your machine |
| **Push** | Upload your local commits to the remote repo |
| **Pull** | Download the latest changes from the remote repo |

---

## What Is GitHub?

**GitHub** is a cloud-based platform for hosting Git repositories. It adds collaboration features like pull requests, issues, project boards, and CI/CD via GitHub Actions.

> Microsoft acquired GitHub in 2018. Azure DevOps and GitHub are both Microsoft-owned platforms for code collaboration.

---

## Basic Workflow

```
1. Clone the repo          → git clone <url>
2. Create a branch         → git checkout -b feature/my-change
3. Make changes            → edit files
4. Stage and commit        → git add . && git commit -m "description"
5. Push to remote          → git push origin feature/my-change
6. Open a pull request     → on GitHub, request review and merge
```

---

## Why This Matters for Azure

Understanding Git is relevant because:

- **ARM templates and Bicep files** are stored in Git repos and deployed through CI/CD pipelines
- **Azure DevOps** includes Azure Repos, which is Git hosting
- **Infrastructure as Code** relies on version control to track infrastructure changes
- **Azure Policy** can audit resources deployed through templates in repos
- **Collaboration** on cloud projects follows the same PR-based workflow

### Git ↔ Azure Concepts Mapping

| Git Concept | Azure Parallel |
|------------|---------------|
| Repository | ARM template or Bicep project |
| Commit | A recorded infrastructure change |
| Branch | A separate environment (dev, staging, prod) |
| Pull request | A proposed infrastructure change, reviewed by team |
| Merge | Approved change deployed to the target environment |
| Revert | Rolling back a failed deployment |

> **Key insight:** When the AZ-900 exam mentions "Infrastructure as Code" and "repeatable deployments," the underlying workflow is: write template → commit to Git → deploy through pipeline. Understanding Git makes IaC click.

---

## Git vs. GitHub vs. Azure Repos

| | Git | GitHub | Azure Repos |
|---|---|---|---|
| **What** | Version control tool | Cloud Git hosting + collaboration | Cloud Git hosting (part of Azure DevOps) |
| **Owner** | Open source | Microsoft | Microsoft |
| **CI/CD** | None (just version control) | GitHub Actions | Azure Pipelines |
| **Best for** | Any project | Open source, public repos | Azure-integrated enterprise projects |

---

[← Previous: DevOps and CI/CD](devops-and-cicd.md) | [Next: IaC Tools Compared →](iac-tools-compared.md)
