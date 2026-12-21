# Technical Audit — Batch 02

**Date:** 2026-12-21  
**Scope:** Static, read-only review of five additional repositories in the `lx-obsidian-labs` portfolio.  
**Method:** README, documentation index, selected package manifests, security guidance, Prisma schema and selected integration scripts.

> Scores are preliminary evidence-maturity assessments, not certifications. No checkout/build/test/database mutation, deployment smoke test, penetration test or live integration test was performed. Missing evidence is not treated as a test failure.

## Scoring model

| Area | Weight |
|---|---:|
| Documentation and operational clarity | 20 |
| Architecture and implementation clarity | 20 |
| Security and privacy readiness | 25 |
| Automated validation and CI evidence | 20 |
| Release and operations discipline | 15 |
| **Total** | **100** |

## Results

| Repository | Docs /20 | Architecture /20 | Security /25 | Validation /20 | Release /15 | Total /100 | Status |
|---|---:|---:|---:|---:|---:|---:|---|
| LXPORTAL CRM | 18 | 14 | 5 | 7 | 7 | **51** | Credential-storage and tenant-isolation proof required |
| Mining Education Website (`lxobsidianportal`) | 18 | 12 | 8 | 4 | 6 | **48** | Static/admin/form security and publication checks outstanding |
| Nexus AI | 17 | 12 | 8 | 6 | 6 | **49** | No automated test script; auth/RLS/AI data controls unverified |
| EC Tech Hub | 17 | 12 | 8 | 6 | 6 | **49** | RLS, moderation and privacy controls unverified |
| All Things Store | 18 | 14 | 9 | 8 | 7 | **56** | Payment/webhook/supplier behavior and operational safeguards need tests |

## Findings and required actions

### 1. LXPORTAL CRM — 51/100

**Evidence inspected:** README, documentation index, security/privacy guidance, web package manifest and Prisma schema.

- Multi-tenant model is represented in the schema through Tenant, UserTenantRole and tenant-linked business records. Schema relationships alone do not prove tenant isolation in every query or server action.
- The schema includes a `StudentCredential.studentPassword` string field. The storage semantics were not established in this static review. **High-priority review:** determine whether this is ever a reusable plaintext password; if so, stop storing it, use a one-time credential handoff or an approved secrets vault, and rotate exposed credentials. If it is encrypted, document key management, access controls, rotation and audit evidence.
- Student and contact data require strict tenant scoping, server-side role checks, access auditing and retention/deletion controls.
- The web package declares build and lint scripts plus Prisma generate/migrate/push/seed operations. No commands were run.
- The related `lxportal-crm-2` repository remains a potential duplicate; owner confirmation is needed before either becomes a second production source of truth.

**Priority:** inspect all reads/writes for tenant enforcement; trace the student credential lifecycle; add cross-tenant authorization tests and safe backup/restore evidence.

### 2. Mining Education Website (`lxobsidianportal`) — 48/100

**Evidence inspected:** README, documentation index and security/privacy guidance.

- The README correctly distinguishes this static education website from the primary company portal.
- The repository includes administrative, application and referral pages. Their existence does not prove authentication or secure server-side handling.
- Confirm that privileged pages do not expose administrative data and that form submissions use a trusted backend with validation, spam controls and rate limits.
- The repository has no root Node package manifest in the inspected baseline. Static checks, accessibility checks, link checks and deployment ownership remain unverified.
- Course resources and institution branding require publication-rights and approval checks.

**Priority:** inspect every admin/form page, remove any embedded privileged data, verify server-side authorization and submission handling, and run accessibility/link/content review.

### 3. Nexus AI — 49/100

**Evidence inspected:** README, documentation index, package manifest, verification matrix and security/privacy guidance.

- The README intentionally avoids claiming that Supabase or AI workflows are operational based solely on dependencies.
- The root manifest declares build and lint but no automated test script.
- Supabase RLS, server/client boundaries, authentication, rate limiting, AI prompt/data handling and safe Markdown rendering are documented review requirements, not verified implementation.
- No workflow file was found at the initially checked path; workflow configuration and passing run evidence remain outstanding.
- Feature scope and deployment status remain unconfirmed.

**Priority:** map implemented routes and server actions, test Supabase permissions with separate accounts, add focused tests for AI/data boundaries and publish reproducible CI evidence.

### 4. EC Tech Hub — 49/100

**Evidence inspected:** README, documentation index, package manifest, verification matrix and security/privacy guidance.

- The README separates repository structure from claims of live community functionality.
- The manifest declares Next.js build and lint scripts but no automated test script.
- RLS, moderator authorization, abuse reporting, moderation audit/appeals, privacy, upload validation and rate limiting are requirements in the security document; actual enforcement remains unverified.
- No workflow file was found at the initially checked path. No build, lint, moderation or deployment check was run.

**Priority:** verify every public write path and moderator action server-side, test Supabase RLS, and add tests for reporting, moderation and user-data lifecycle.

### 5. All Things Store — 56/100

**Evidence inspected:** README, documentation index, package manifest, security/privacy guidance and supplier webhook-registration script.

- Documentation identifies external supplier sync and webhook-registration scripts as operationally sensitive.
- The package uses `next lint`; the README itself flags compatibility uncertainty with the installed Next.js version. Confirm the command against the pinned dependency version and replace it with a supported lint invocation if necessary.
- The webhook-registration script enables product, stock, order and logistics callbacks at the configured base URL. It logs the callback URL and registration response. This is an external account mutation; do not run it against production without an approved change window and reviewed credentials.
- The registration script does not establish whether the inbound webhook handler verifies signatures, rejects replay, validates payloads or processes events idempotently. Those controls must be inspected separately.
- Payment signature verification, server-authoritative prices, duplicate event handling, supplier retries, inventory reconciliation and customer-data protection remain unverified.

**Priority:** inspect inbound webhook handlers and checkout/payment routes; add signature/replay/idempotency tests; validate supplier sync in staging with dry-run/rollback controls.

## Batch 02 verification record

- Five additional repositories reviewed.
- Source paths and manifests inspected as listed above.
- No source files, repository settings, visibility, secrets, branches, deployments or production data were changed.
- No build, lint, tests, migration, supplier operation, payment test or production smoke test was run.
- All scores remain preliminary pending executable and workflow evidence.

## Remaining work

Continue the portfolio review in batches. For high-risk systems, obtain exact source and workflow evidence before assigning a final readiness score. Do not run supplier, payment, webhook, CRM database or other production-affecting operations without explicit authorization and a controlled test environment.
