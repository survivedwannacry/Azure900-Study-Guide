# AZ-900: Microsoft Azure Fundamentals — Complete Study Guide

<p align="center">
  <a href="https://learn.microsoft.com/en-us/credentials/certifications/azure-fundamentals/"><img src="https://img.shields.io/badge/Exam-AZ--900-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white" alt="AZ-900"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="MIT License"></a>
  <a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=for-the-badge" alt="PRs Welcome"></a>
</p>

<p align="center">
  <strong>Free · Open-source · Beginner-friendly · 100% exam coverage</strong><br>
  <em>53 official objectives across 50+ files, 200+ practice questions, 9 cheatsheets, and complete exam prep materials</em>
</p>

---

## What This Repo Is

A structured, self-contained study guide covering **every official AZ-900 exam objective** in plain English. No prior cloud experience required.

**What's inside:**
- Concept explanations written from first principles with beginner-friendly analogies
- Comparison tables for every "which service does X?" question type
- 200+ practice questions including scenario-based and drag-and-drop formats
- Cheatsheets, flashcards, glossary, and Mermaid diagrams
- A one-page cram sheet for exam morning
- A full [coverage matrix](docs/00-study-plan/coverage-matrix.md) mapping every objective to its file
- A [common mistakes guide](docs/00-study-plan/what-beginners-get-wrong.md) with the top 20 exam traps

> **Scope note:** This repo includes a clearly labeled [Foundational Extras](docs/04-foundational-extras/) section covering topics like CI/CD, DNS, and virtualization. These are *background concepts* that deepen understanding — they are not primary exam objectives and are marked as such throughout.

---

## Exam Quick Reference

| | |
|---|---|
| **Exam** | AZ-900 — Microsoft Azure Fundamentals |
| **Questions** | 40–60 (multiple choice, drag-and-drop, scenario) |
| **Duration** | 45–60 minutes |
| **Passing** | 700 / 1000 |
| **Cost** | ~$99 USD |
| **Prerequisite** | None |
| **Renewal** | Every 12 months (free online assessment) |

| Domain | Weight |
|--------|:------:|
| Describe Cloud Concepts | 25–30% |
| Describe Azure Architecture and Services | 35–40% |
| Describe Azure Management and Governance | 30–35% |

---

## Repository Structure

```
├── docs/
│   ├── 00-study-plan/
│   │   ├── study-roadmap.md                  ← Start here
│   │   ├── coverage-matrix.md                ← Every objective → file mapping
│   │   ├── last-review-checklist.md          ← 60+ item exam week checklist
│   │   └── what-beginners-get-wrong.md       ← Top 20 mistakes with explanations
│   ├── 01-cloud-concepts/                    ← Domain 1 (7 files)
│   ├── 02-azure-architecture-and-services/   ← Domain 2 (7 files)
│   ├── 03-azure-management-and-governance/   ← Domain 3 (4 files)
│   ├── 04-foundational-extras/               ← Supporting context (8 files)
│   ├── 05-cheatsheets/                       ← Quick references (9 files)
│   ├── 06-practice-questions/                ← 200+ questions (6 files)
│   ├── 07-exam-cram/                         ← Exam cram + one-page sheet
│   ├── 08-glossary/                          ← 60+ terms with confusion notes
│   └── 09-diagrams/                          ← 8 Mermaid diagrams
├── quizzes/                                  ← T/F, rapid-fire, matching
├── flashcards/                               ← 40+ Q&A cards
└── notes/                                    ← Personal notes template
```

Full file tree: see [study-roadmap.md](docs/00-study-plan/study-roadmap.md)

---

## Recommended Study Path

| Phase | What to Do | Materials |
|:-----:|-----------|----------|
| **1** | Understand cloud fundamentals | `docs/01-cloud-concepts/` (all files, in order) |
| **2** | Learn Azure architecture and services | `docs/02-azure-architecture-and-services/` (all files) |
| **3** | Learn management and governance | `docs/03-azure-management-and-governance/` (all files) |
| **4** | Review and consolidate | Cheatsheets + [Exam Cram](docs/07-exam-cram/exam-cram.md) |
| **5** | Test yourself | All files in `docs/06-practice-questions/` + `quizzes/` |
| **6** | Final prep | [Last Review Checklist](docs/00-study-plan/last-review-checklist.md) + [One-Page Cram Sheet](docs/07-exam-cram/one-page-cram-sheet.md) |

> Detailed daily schedule with checkboxes: [docs/00-study-plan/study-roadmap.md](docs/00-study-plan/study-roadmap.md)

---

## Key Resources At a Glance

| Resource | When to Use |
|----------|-------------|
| [Coverage Matrix](docs/00-study-plan/coverage-matrix.md) | Verify every exam objective is covered |
| [What Beginners Get Wrong](docs/00-study-plan/what-beginners-get-wrong.md) | After first pass — catch the top 20 traps |
| [Services At-a-Glance](docs/05-cheatsheets/azure-services-at-a-glance.md) | Quick lookup: "which service does X?" |
| [Exam Cram](docs/07-exam-cram/exam-cram.md) | Last 1–2 days — full review |
| [One-Page Cram Sheet](docs/07-exam-cram/one-page-cram-sheet.md) | Exam morning — everything on one page |
| [Last Review Checklist](docs/00-study-plan/last-review-checklist.md) | Exam week — 60+ checkpoints |
| [Glossary](docs/08-glossary/az-900-glossary.md) | Anytime a term is unclear |

---

## Study Tips

1. **Understand, don't memorize.** The exam tests concepts. Know *why* things exist.
2. **Learn the distinctions.** Many questions are "X or Y?" — the comparison tables help here.
3. **Practice scenarios.** The exam favors "a company needs X" over pure definitions.
4. **Review common traps.** Read [What Beginners Get Wrong](docs/00-study-plan/what-beginners-get-wrong.md) at least twice.
5. **Use the cheatsheets.** They're built specifically for the "which service?" question pattern.

---

## Disclaimer

This is a community study resource. It is **not affiliated with, endorsed by, or certified by Microsoft**. Always refer to the [official AZ-900 page](https://learn.microsoft.com/en-us/credentials/certifications/azure-fundamentals/) for current exam objectives.

---

## Contributing

Corrections, improvements, and additional questions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)

## Future Plans

See [future-improvements.md](docs/future-improvements.md) for planned expansions including mock exams, translations, and the post-AZ-900 certification path.
