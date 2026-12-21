# Documentation index — LX Obsidian Labs

**Updated:** 2026-12-21

This index provides a single entry point for company engineering documentation. It records documentation availability, **not certification that the software works in production**.

## Portfolio-level documentation

| Document | Purpose |
| --- | --- |
| [Verified CI snapshot (2026-11-07)](CI_EVIDENCE_2026-11-07.md) | Actual GitHub Actions run links, conclusions and blockers |
| [Case study template](CASE_STUDY_TEMPLATE.md) | Architecture, decisions, verification, outcomes and attribution |
| [Documentation quality standard](DOCUMENTATION_QUALITY_STANDARD.md) | Weighted 9/10 rubric, minimum README contract and verification gates |
| [Profile](README.md) | Curated introduction, project navigation and contact |
| [Repository audit](REPOSITORY_AUDIT_2026.md) | Thirty-repository inventory, risks and phased remediation |
| [Evaluation standard](PORTFOLIO_EVALUATION.md) | Evidence-based engineering scoring and maturity definitions |
| [Evidence register](ENGINEERING_EVIDENCE_REGISTER.md) | Project tests, workflows and outstanding checks |
| [Additional engineering evidence](ENGINEERING_EVIDENCE.md) | Source/manifest findings and limitations |
| [Project review template](PROJECT_REVIEW_TEMPLATE.md) | Repeatable technical assessment |
| [Contributing](CONTRIBUTING.md) | Documentation changes, attribution and collaboration |
| [Security policy](SECURITY.md) | Private vulnerability reporting |

## Flagship project entry points

| Project | Documentation | Remaining verification |
| --- | --- | --- |
| [LX Obsidian Portal](https://github.com/lx-obsidian-labs/lx-obsidian-portal) | [README](https://github.com/lx-obsidian-labs/lx-obsidian-portal/blob/master/README.md), [operations runbook](https://github.com/lx-obsidian-labs/lx-obsidian-portal/blob/master/docs/OPERATIONS_RUNBOOK.md) | [CI passed at reviewed SHA](CI_EVIDENCE_2026-11-07.md); live lead persistence and notification delivery pending |
| [Revona CLI](https://github.com/lx-obsidian-labs/revona-cli) | [README](https://github.com/lx-obsidian-labs/revona-cli/blob/main/README.md), [security model](https://github.com/lx-obsidian-labs/revona-cli/blob/main/docs/SECURITY_MODEL.md), [verification runbook](https://github.com/lx-obsidian-labs/revona-cli/blob/main/docs/VERIFICATION_RUNBOOK.md) | [CI passed at reviewed SHA](CI_EVIDENCE_2026-11-07.md); command and filesystem security pending |
| [LX Obsidian CLI](https://github.com/lx-obsidian-labs/lx-obsidian-cli) | [README](https://github.com/lx-obsidian-labs/lx-obsidian-cli/blob/main/README.md) | Upstream comparison and attributable contributions |
| [Edu Learn](https://github.com/lx-obsidian-labs/e-learning-platform) | [README](https://github.com/lx-obsidian-labs/e-learning-platform/blob/master/README.md), [verification guide](https://github.com/lx-obsidian-labs/e-learning-platform/blob/master/DOCUMENTATION_VERIFICATION.md) | [CI dependency-install failure](CI_EVIDENCE_2026-11-07.md); feature claims and deployment pending |
| [Crankified's Beauty Bar](https://github.com/lx-obsidian-labs/crankifieds-beauty-bar) | [README](https://github.com/lx-obsidian-labs/crankifieds-beauty-bar/blob/master/README.md), [case study](https://github.com/lx-obsidian-labs/crankifieds-beauty-bar/blob/master/docs/ENGINEERING_CASE_STUDY.md), [operations runbook](https://github.com/lx-obsidian-labs/crankifieds-beauty-bar/blob/master/docs/OPERATIONS_RUNBOOK.md) | [CI TypeScript failure recorded](CI_EVIDENCE_2026-11-07.md); subsequent fix requires verification; database concurrency and live authentication pending |
| [MMS Platform](https://github.com/lx-obsidian-labs/mms-platform) | [README](https://github.com/lx-obsidian-labs/mms-platform/blob/master/README.md) | [CI passed at reviewed SHA](CI_EVIDENCE_2026-11-07.md); Supabase authorization and workflows pending |
| [SA Innovation College](https://github.com/lx-obsidian-labs/sa-innovation-college) | [README](https://github.com/lx-obsidian-labs/sa-innovation-college/blob/master/README.md), [verification matrix](https://github.com/lx-obsidian-labs/sa-innovation-college/blob/master/docs/VERIFICATION_MATRIX.md) | Build, email/PDF functionality, client approval and accessibility |
| [LX Obsidian](https://github.com/lx-obsidian-labs/lx-obsidian) | [README](https://github.com/lx-obsidian-labs/lx-obsidian/blob/main/README.md) | Cross-framework detector and installation tests |
| [Brand assets](https://github.com/lx-obsidian-labs/brand-assets) | [README](https://github.com/lx-obsidian-labs/brand-assets/blob/main/README.md) | Upload approved raster exports; confirm asset inventory |

## Additional public projects documented

| Project | Documentation | Verification focus |
| --- | --- | --- |
| [Nexus AI](https://github.com/lx-obsidian-labs/nexus-ai) | [README](https://github.com/lx-obsidian-labs/nexus-ai/blob/main/README.md), [verification guide](https://github.com/lx-obsidian-labs/nexus-ai/blob/main/DOCUMENTATION_VERIFICATION.md) | Supabase permissions, implemented AI scope, build and lint |
| [EC Tech Hub](https://github.com/lx-obsidian-labs/ec-tech-hub) | [README](https://github.com/lx-obsidian-labs/ec-tech-hub/blob/master/README.md), [verification guide](https://github.com/lx-obsidian-labs/ec-tech-hub/blob/master/DOCUMENTATION_VERIFICATION.md) | Community workflows, Supabase permissions, build and lint |
| [Synapse Social](https://github.com/lx-obsidian-labs/synapse-social) | [README](https://github.com/lx-obsidian-labs/synapse-social/blob/main/README.md) | Browser extension permissions, platform compliance, monorepo tests |
| [Hookd](https://github.com/lx-obsidian-labs/hookd) | [README](https://github.com/lx-obsidian-labs/hookd/blob/master/README.md) | Nested web application tests and agent skill boundaries |
| [All Things Store](https://github.com/lx-obsidian-labs/all-things-store) | [README](https://github.com/lx-obsidian-labs/all-things-store/blob/main/README.md) | Checkout, supplier integration and webhook authorization |

## Additional project and asset documentation

| Repository | Documentation | Scope |
| --- | --- | --- |
| [Incognito Party](https://github.com/lx-obsidian-labs/incognito-party) | [README](https://github.com/lx-obsidian-labs/incognito-party/blob/main/README.md) | Anonymous social PWA; public source and privacy/release gates |
| [Mining education website](https://github.com/lx-obsidian-labs/lxobsidianportal) | [README](https://github.com/lx-obsidian-labs/lxobsidianportal/blob/master/README.md) | Separate static education site, not canonical company portal |
| [God's Clay Media](https://github.com/lx-obsidian-labs/gods-clay-media) | [README](https://github.com/lx-obsidian-labs/gods-clay-media/blob/main/README.md) | Campaign artwork, licensing and provenance |

## Additional reviewed websites

| Project | Documentation | Review focus |
| --- | --- | --- |
| [Newton's 4th Training Academy](https://github.com/lx-obsidian-labs/newtons-4th-training-academy) | [README](https://github.com/lx-obsidian-labs/newtons-4th-training-academy/blob/master/README.md), [verification guide](https://github.com/lx-obsidian-labs/newtons-4th-training-academy/blob/master/DOCUMENTATION_VERIFICATION.md) | Course content, accessibility and publication permission |
| [Alternative LX Obsidian Labs Website](https://github.com/lx-obsidian-labs/lx-obsidian-labs-website) | [README](https://github.com/lx-obsidian-labs/lx-obsidian-labs-website/blob/master/README.md), [verification guide](https://github.com/lx-obsidian-labs/lx-obsidian-labs-website/blob/master/DOCUMENTATION_VERIFICATION.md) | Canonical domain, leads, AI disclosures and Prisma |

## Publication and verification rules

1. Do not equate repository visibility with permission to publish client material.
2. Do not claim a configured CI workflow passed without a corresponding run result.
3. Do not claim a deployed URL is healthy without a live smoke test.
4. Do not claim sole authorship of third-party or upstream code.
5. Keep release blockers and missing evidence explicit.
6. Review and date documentation when significant implementation changes occur.

**Current boundary:** The portfolio index, audit and several project READMEs have been updated. Complete documentation sign-off still depends on reviewing remaining repositories, confirming client permissions and collecting build, test and deployment evidence.


## Portfolio documentation review — 21 December 2026

- [Portfolio Documentation Review](PORTFOLIO_DOCUMENTATION_REVIEW_2026-12-21.md) — current 43-repository inventory, selected README/source review, repositories updated in this pass, and remaining audit sequence. The inventory is 29 public and 14 private repositories as of this review. This is a documentation inventory, not a full technical or production audit.


## Latest portfolio documentation pass — 21 December 2026

The [portfolio review](PORTFOLIO_DOCUMENTATION_REVIEW_2026-12-21.md) now records an expanded pass across 43 repositories. Twenty repositories received substantive documentation improvements. All 43 repositories now have a documentation index or equivalent linked entry point from the root README. One empty private project received a project-brief-required document rather than invented specifications. Private repository names are intentionally omitted from this public index. Build/test/production verification and individual rubric scoring remain outstanding.

## Technical audit — 21 December 2026

- [Technical Audit Batch 01](TECHNICAL_AUDIT_BATCH_01_2026-12-21.md) — preliminary static scores and prioritized findings for five repositories. These scores are not certification; executable checks and remaining portfolio reviews are outstanding.

- [Technical Audit Batch 02](TECHNICAL_AUDIT_BATCH_02_2026-12-21.md) — preliminary static scores and prioritized findings for five additional repositories. Executable checks and remaining portfolio reviews are outstanding.
- [Technical Audit Batch 03](TECHNICAL_AUDIT_BATCH_03_2026-12-21.md) — preliminary static scores and prioritized findings for five additional repositories. Executable checks and the remaining portfolio reviews are outstanding.
- [Technical Audit Batch 04](TECHNICAL_AUDIT_BATCH_04_2026-12-21.md) — preliminary static scores and prioritized findings for five additional repositories. TextToPDF AI and Vista Operations Consoles contain critical authorization gaps requiring verification/remediation; no executable or production tests were run in this batch.

## Final consolidated technical audit — 21 December 2026

- [Final Portfolio Technical Audit](TECHNICAL_AUDIT_FINAL_PORTFOLIO_2026-12-21.md) — consolidated static assessment of the remaining 22 repositories, portfolio-wide scorecard, critical authorization/payment/data-handling findings, remediation priorities and audit limitations. This completes the repository-by-repository static review of the 42 product/project repositories in the 43-repository inventory; the central portfolio/documentation hub is excluded from product scoring. No builds, tests, penetration tests or production checks were run in this final pass.
