# Technical Audit — Batch 01

**Date:** 2026-12-21  
**Scope:** Static, read-only review of five repositories in the `lx-obsidian-labs` portfolio.  
**Account:** `lx-obsidian-labs`  
**Method:** Repository README, documentation index, selected package manifests, security documents, release notes and selected source/configuration paths where available.

> These are preliminary evidence-based scores, not security certifications or release approvals. No repository was checked out or built in this batch. No tests, migrations, deployment smoke tests, penetration tests, or live service checks were run. “Not verified” is not the same as “failed.”

## Scoring model

| Area | Weight | What is assessed |
|---|---:|---|
| Documentation and operational clarity | 20 | Accurate entry points, architecture, setup, status, runbooks and known limitations |
| Architecture and implementation clarity | 20 | Component boundaries, data flows, source-of-truth clarity and maintainability |
| Security and privacy readiness | 25 | Authentication, authorization, secrets, tenant isolation, abuse controls and data handling |
| Automated validation and CI evidence | 20 | Meaningful build/typecheck/test/lint workflows and evidence of passing runs |
| Release and operations discipline | 15 | Branch/release truth, artifact provenance, deployment controls and rollback evidence |
| **Total** | **100** | Preliminary portfolio-readiness evidence score |

## Results

| Repository | Docs /20 | Architecture /20 | Security /25 | Validation /20 | Release /15 | Total /100 | Status |
|---|---:|---:|---:|---:|---:|---:|---|
| LX MIS | 18 | 14 | 9 | 8 | 9 | **58** | Blocked pending build-script and security remediation |
| LX Music | 19 | 13 | 7 | 5 | 6 | **50** | Not production-ready; client/server integration and auth risks |
| Vista Watch | 18 | 15 | 13 | 7 | 8 | **61** | Release-branch reconciliation and current CI evidence required |
| LX Mail Intelligence | 19 | 15 | 5 | 9 | 7 | **55** | Critical service security blockers; do not use real mailbox credentials |
| Incognito Party | 17 | 12 | 7 | 7 | 6 | **49** | Security controls and moderation operations require proof |

Scores are deliberately conservative where evidence is missing. They are intended to prioritize work, not to compare product potential.

## Findings and required actions

### 1. LX MIS — 58/100

**Evidence inspected:** root README, documentation index, root package manifest, API workspace package manifest and security/privacy guidance.

- Documentation now gives maintainers a clear route into product, architecture, implementation and security material.
- The API build script is `tsc -p tsconfig.json || true`. This suppresses TypeScript compiler failures and can return success despite a broken API build. **Release blocker:** remove the failure suppression and make CI fail on compiler errors.
- The root `build` script only builds the shared package. The API and web workspaces need explicit, reproducible build coverage.
- The package exposes typecheck and test scripts, but this batch did not execute them or inspect passing workflow runs.
- Multi-tenant student and institutional data makes tenant isolation, role enforcement, audit trails and retention high-priority controls. The security document states the requirements; implementation and cross-tenant tests remain unverified.

**Priority:** fix the masked build failure first; then verify API/web builds, tenant isolation and authorization with separate institution fixtures.

### 2. LX Music — 50/100

**Evidence inspected:** README, documentation index, Flutter manifest, backend package manifest and security/privacy guidance.

- Documentation clearly distinguishes local Flutter persistence from the separate Express backend and does not claim end-to-end integration.
- The backend declares bcrypt/JWT dependencies, but the security notes identify a development fallback JWT secret. Production startup must fail closed when the secret is absent or weak.
- The Flutter local password verifier is documented as SHA-256 with a user identifier as salt. This is not suitable for production password storage.
- The backend manifest has start/dev/migrate scripts but no declared automated test script. The Flutter manifest includes Flutter test tooling, but no run was performed.
- Upload validation, authorization, CORS, rate limiting, media rights and takedown controls need implementation-level review and tests.

**Priority:** establish one authoritative identity/data flow, remove the fallback secret, replace the local password verifier, and add backend integration/security tests before public accounts or uploads.

### 3. Vista Watch — 61/100

**Evidence inspected:** README, documentation index, branch/release reconciliation report and changelog.

- Release documentation identifies Android 1.0.12 / versionCode 19 as published and 1.0.13 / versionCode 20 as development.
- The default branch is named `ios/native-preview-1.0.11`, while Android development and CI material are split across branches. The reconciliation report records divergence and a draft PR that was not mergeable at audit time.
- Android CI is documented on `investor-readiness/development`, not the current default branch. No passing workflow run was established for the inspected commit.
- Deployment documentation, build reports and historical release records contain version/status drift that must be reconciled without deleting historical evidence.
- This batch did not inspect or execute the Android/iOS source, validate the public update manifest, download/hash APKs, verify signing certificates or test live deployment.

**Priority:** complete the reviewed branch merge, put required CI on the canonical branch, reconcile deployment/release documents, then verify signed artifact and live manifest before any new release.

### 4. LX Mail Intelligence — 55/100

**Evidence inspected:** README, documentation index, root package manifest and security/operations document.

- Documentation is unusually explicit about prototype limitations and operational boundaries.
- Both optional Worker APIs are documented as unauthenticated and lacking tenant authorization. Wildcard CORS is not access control.
- The email relay accepts caller-selected SMTP/IMAP hosts and ports; the diagnostic route can open caller-selected sockets. These create serious abuse/egress risks and must be restricted.
- Tauri CSP is documented as unset. Account/session state is device-local, and there is no persistent secure credential vault.
- The frontend declares typecheck and build scripts. The README describes CI coverage, but this batch did not locate the workflow file at the initially expected path or inspect a passing run. There is no declared npm test script or Worker protocol test suite.
- Do not expose these Workers for unrestricted public use or connect real mailbox credentials until authentication, tenant authorization, destination restrictions, diagnostic protection and secret handling are implemented and independently checked.

**Priority:** close the unauthenticated relay/SSRF-style egress surface before feature work; add Worker protocol tests and secure desktop credential/CSP controls.

### 5. Incognito Party — 49/100

**Evidence inspected:** README, documentation index, security/privacy guidance and app package manifest.

- Documentation identifies the product as an MVP/prototype and correctly highlights anonymous-social abuse and privacy risks.
- The app manifest declares Next.js build, lint and Playwright end-to-end test scripts. Script presence is not proof of passing checks; none were run.
- Supabase RLS, cross-user access, server-only service-role access, rate limits, reporting/blocking, moderation queues and payment verification are documented requirements, not verified controls.
- The app lives under `app/`; commands must be run from that directory.
- No deployment, moderation operations or production release evidence was established in this batch.

**Priority:** inspect every Supabase policy and server mutation, add cross-account RLS tests, and verify report/block/moderation workflows before public growth.

## Batch 01 verification record

- Repository metadata and default branches were refreshed from the connected `lx-obsidian-labs` GitHub account.
- Five repositories were reviewed.
- Static documentation/configuration review completed for the paths listed above.
- No source files, repository settings, visibility, secrets, branches, deployments or production data were changed.
- No build, test, migration, device test, penetration test or production smoke test was run.
- The scores are preliminary and should be revised when executable evidence is collected.

## Next audit batch

Continue with the remaining repositories, prioritizing customer-facing services, authentication/data platforms, payment or commerce integrations, and any application with externally exposed APIs. For each repository, record the exact commit SHA, inspect actual workflow definitions and latest run results, then run safe local checks only after dependency and environment requirements are understood.
