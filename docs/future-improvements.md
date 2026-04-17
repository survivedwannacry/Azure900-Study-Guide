# 🔮 Future Improvements & Expansion Ideas

This document tracks ideas for expanding and improving this study guide over time.

---

## 🟢 High Priority

### Content Additions
- [ ] **Add Azure AI services overview** — AZ-900 exam updates may include Azure OpenAI, Cognitive Services, and AI-related questions
- [ ] **Add Azure IoT section** — IoT Hub, IoT Central, Azure Sphere are occasionally referenced
- [ ] **Add Azure Big Data & Analytics section** — Azure Synapse, HDInsight, Databricks, Data Lake
- [ ] **Add Azure DevOps services section** — Azure Boards, Repos, Pipelines, Test Plans, Artifacts
- [ ] **Expand Microsoft Defender for Cloud** — deeper coverage of Secure Score, security alerts, workload protections
- [ ] **Add SLA calculation examples** — composite SLAs, how to calculate combined uptime for multi-service architectures

### Practice & Assessment
- [ ] **Full-length mock exam** — 40–60 questions timed at 45–60 minutes, simulating the real exam
- [ ] **Drag-and-drop style questions** — matching exercises (match service to category)
- [ ] **Interactive flashcard app** — build a simple React/HTML artifact for spaced repetition
- [ ] **Per-topic confidence tracker** — checklist where learners rate their confidence (1–5) per topic

### Quality Improvements
- [ ] **Add Microsoft Learn links** — link each topic to the corresponding official Microsoft Learn module
- [ ] **Add "real-world example" callouts** — practical scenarios for every concept (e.g., "a real company using ExpressRoute")
- [ ] **Cross-reference between files** — ensure every file links to related topics in other sections
- [ ] **Add page-level table of contents** — for longer files, add a TOC at the top

---

## 🟡 Medium Priority

### Additional Study Formats
- [ ] **Printable PDF study guide** — generate a combined, printer-friendly version
- [ ] **Anki flashcard export** — export flashcards in Anki-compatible format
- [ ] **Audio study notes** — scripts for text-to-speech review
- [ ] **Video script outlines** — structured scripts if someone wants to create video content from this repo
- [ ] **Mind maps** — visual topic relationship maps for each domain

### Localization
- [ ] **Spanish translation** — `translations/es/`
- [ ] **Portuguese translation** — `translations/pt/`
- [ ] **German translation** — `translations/de/`
- [ ] **Japanese translation** — `translations/ja/`

### Tooling
- [ ] **GitHub Actions CI** — lint markdown, check broken links, validate Mermaid diagrams
- [ ] **Auto-generated table of contents** — script to rebuild README repo map from file structure
- [ ] **Changelog** — track content updates with dates

---

## 🔵 Low Priority / Nice to Have

- [ ] **Comparison with other cloud certifications** — how AZ-900 relates to AWS Cloud Practitioner, GCP Cloud Digital Leader
- [ ] **Career path guide** — what to study after AZ-900 (AZ-104, AZ-204, AZ-305, SC-900, AI-900, DP-900)
- [ ] **Hands-on lab guides** — step-by-step Azure portal exercises (create a VM, set up a VNet, configure RBAC)
- [ ] **Cost estimation exercises** — use the real Pricing Calculator to estimate costs for given scenarios
- [ ] **Community Q&A section** — curated answers to frequently asked questions from learners
- [ ] **Dark mode optimized diagrams** — ensure Mermaid diagrams look good in both light and dark GitHub themes
- [ ] **Badge/progress system** — gamified study tracker

---

## Content Tracking: AZ-900 Exam Updates

Microsoft periodically updates the AZ-900 skills measured. When updates occur:

1. Compare new skills outline against this repo's coverage
2. Add new topics as needed
3. Mark deprecated topics as "legacy" or remove them
4. Update the exam cram and glossary
5. Update the README with the revision date

**Last verified against:** AZ-900 skills measured (check [official page](https://learn.microsoft.com/en-us/credentials/certifications/azure-fundamentals/) for latest version)

---

## How to Contribute

See [CONTRIBUTING.md](../CONTRIBUTING.md) for guidelines on submitting improvements.

---

## Post-AZ-900 Certification Path

```
AZ-900 (Azure Fundamentals)
    │
    ├── AZ-104 (Azure Administrator)
    │       └── AZ-305 (Azure Solutions Architect)
    │
    ├── AZ-204 (Azure Developer)
    │
    ├── AI-900 (Azure AI Fundamentals)
    │       └── AI-102 (Azure AI Engineer)
    │
    ├── DP-900 (Azure Data Fundamentals)
    │       └── DP-203 (Azure Data Engineer)
    │
    ├── SC-900 (Security, Compliance, Identity Fundamentals)
    │       └── SC-300 (Identity & Access Administrator)
    │
    └── AZ-400 (Azure DevOps Engineer)
```

---

[Back to README →](../README.md)
