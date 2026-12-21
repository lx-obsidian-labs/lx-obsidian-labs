# Technical Audit — Batch 03

**Date:** 2026-12-21  
**Scope:** Static, read-only review of five additional repositories in the `lx-obsidian-labs` portfolio.  
**Method:** README, documentation index, package manifests, security/release documentation and selected implementation/deployment files.

> Scores are preliminary evidence-maturity assessments, not certifications. No checkout, build, lint, test, migration, live service operation, browser-extension installation, production deployment check or penetration test was performed. Missing evidence is not a test failure.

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
| Synapse Social | 19 | 16 | 13 | 12 | 9 | **69** | Authenticated extension handoff and live deployment evidence remain release blockers |
| The Bishop | 17 | 13 | 10 | 10 | 7 | **57** | Data rights, ingestion safety and API validation require evidence |
| LX Shopify Admin MCP | 18 | 15 | 13 | 7 | 8 | **61** | Strong mutation-safety guidance; no declared automated test script |
| PrepPro | 18 | 14 | 12 | 8 | 8 | **60** | Learner privacy, AI safety and educational-content review required |
| Crane International Academy preview | 19 | 15 | 13 | 8 | 7 | **62** | Institutional approval and deployed preview verification outstanding |

## Findings and required actions

### 1. Synapse Social — 69/100

**Evidence inspected:** README, documentation index, root workspace manifest, implementation status and NVIDIA proxy security deployment guide.

- Documentation is the strongest of this batch at distinguishing implemented, integrated, verified, released and planned capabilities.
- The NVIDIA proxy security guide describes strong intended controls: validated Supabase user tokens, explicit model allowlist, bounded request sizes, per-user quotas, fail-closed behavior and exact CORS origins.
- The same guide explicitly says the browser extension currently does not send the required user JWT. It correctly prohibits switching public extension builds to the shared proxy until a short-lived authenticated extension handoff is implemented and tested. **Treat this as a release blocker for shared proxy use by the extension.**
- The quota limits are request-count limits, not a monetary spend cap. Token usage/cost accounting is still required before enabling paid shared access.
- The implementation status says the live migration, secrets and deployment must be confirmed. No live Supabase state was checked.
- The root scripts build web and extension, but root lint/typecheck only target the web package; root tests target the extension. Add explicit checks for all packages/workspaces and worker code.
- No workflow file was found at the initially inspected path, and no current passing workflow run was verified.
- No repository visibility or access settings were changed during this audit. This review does not grant anyone repository access or change its confidentiality.

**Priority:** keep shared proxy disabled for extension builds until the short-lived handoff is implemented; verify live Supabase migration/secrets/JWT verification; add spend accounting and full-workspace CI.

### 2. The Bishop — 57/100

**Evidence inspected:** README, documentation index, root workspace manifest, API/pipeline manifests and data provenance guidance.

- The workspace has distinct API, web, shared-contract and ingestion-pipeline packages.
- Root scripts include typecheck and Vitest tests, but the API and pipeline manifests do not declare their own test/build scripts. The API's production `start` script runs TypeScript through `tsx`, rather than a separately compiled production artifact. Decide whether that is intentional and document the operational trade-off.
- The data provenance document correctly warns that a fetch command does not establish rights to redistribute source content. Record source license/terms, attribution, retrieval version and takedown process for every dataset.
- Pipeline URL fetching is a security boundary. Validate destination allowlists, block private/link-local/metadata IP ranges after DNS resolution, limit redirects, enforce response-size/time limits and use safe XML parsing. The documentation flags this but no source-level SSRF review was completed.
- The Quran-specific content workflow needs qualified editorial review and clear provenance; ingestion is not evidence of scholarly validation.
- No tests, source fetches or database builds were run.

**Priority:** implement and test safe fetch restrictions; create source-by-source rights register; add API and pipeline tests and a reproducible production build/start path.

### 3. LX Shopify Admin MCP — 61/100

**Evidence inspected:** README, documentation index, package manifest, tool safety policy and testing/release plan.

- The tool safety documentation has good explicit confirmation requirements for destructive operations, target-shop visibility, mutation budgets, audit events and no automatic retries.
- The security guide appropriately calls out session-to-shop binding, least-privilege scopes, CSRF/replay/open-redirect protection, prompt injection from merchant-controlled content and PII minimization.
- The package manifest declares build, start and lint, but no test script. The lint command uses `next lint`; verify compatibility with the actual pinned Next.js version rather than assuming it works.
- The expected chat route was not present at the initially checked path; source path discovery and a complete tool-call authorization review remain outstanding.
- No live Shopify store operation was performed. No real customer/order data was accessed.
- Explicit user confirmation must remain required for destructive actions; never retry an uncertain mutation without reconciling the store state first.

**Priority:** add automated authorization and mutation-confirmation tests; inspect the actual API route and tool builder; verify shop scoping and OAuth callback protections in a development store.

### 4. PrepPro — 60/100

**Evidence inspected:** README, documentation index, root and web package manifests, Next.js configuration and testing/release guidance.

- The product documentation clearly describes the learner-facing scope and correctly flags that NSC/CAPS alignment, past-paper rights and AI marking guidance require validation.
- The web workspace uses NextAuth, bcryptjs and SQLite via better-sqlite3. Authentication and persistence are present as dependencies, not proof of secure configuration or production-grade storage/backup.
- Security headers are configured, including content-type and frame protections. A complete header policy, CSP, cookie configuration and deployment-level behavior still need inspection.
- The product targets Grade 12 learners, potentially including minors. Minimize personal data, establish retention/deletion and incident response, and apply age-appropriate AI safeguards.
- The AI endpoints need server-side input validation, prompt-injection defenses for retrieved/uploaded study material, rate limits, provider-cost controls and clear AI-generated content disclosure.
- Package scripts include lint, typecheck and build, but no test script is declared in the inspected web manifest. No checks were executed.

**Priority:** verify NextAuth/session configuration and password handling; inspect learner data model and AI routes; add tests for auth, rate limits, prompt injection, data deletion and curriculum/content provenance.

### 5. Crane International Academy preview — 62/100

**Evidence inspected:** README, documentation index, package manifest, Worker preview implementation, preview notes and testing/quality plan.

- The project clearly identifies itself as a redesign preview, not an approved replacement for the existing official website. It does not claim to collect student applications or process payments.
- The README and preview notes state that Cloudflare accepted a Worker deployment, while independent HTTP and visual verification remain outstanding.
- The Worker source contains programme and campus descriptions, including campus addresses and phone numbers. These details must be checked against current institution-approved sources before publication; the README itself says institutional facts and branding require approval.
- The preview notes explicitly require confirmation of programme availability, registration/accreditation, contacts, fees, intake dates, logo and photo rights. No approval evidence was reviewed.
- The repository has separate Next.js and Worker execution paths. Their canonical deployment source, parity and release procedure need reconciliation.
- The package manifest declares lint and build scripts, but no test script. No build, route, accessibility or live preview check was run.
- The official CIA website and existing production site were not changed.

**Priority:** obtain written institutional content/brand approval; reconcile Next.js versus Worker deployment source; verify every programme/campus claim and all preview routes before any public launch.

## Batch 03 verification record

- Five additional repositories reviewed.
- Source paths and manifests inspected as listed above.
- No source files, repository settings, visibility, access permissions, secrets, branches, deployments or production data were changed.
- No builds, lint, tests, migrations, live API operations, supplier/store operations, data ingestion or production smoke tests were run.
- Scores are preliminary and must be updated when executable evidence is collected.

## Portfolio progress

- Batch 01: 5 repositories
- Batch 02: 5 repositories
- Batch 03: 5 repositories
- **Total reviewed: 15 of 43 repositories**
- **Remaining: 28 repositories**

Continue with the remaining portfolio in batches. Prioritize exposed APIs, authentication, customer/student data, payment integrations and production release paths. Keep all external mutations and production-affecting operations out of scope unless separately authorized.
