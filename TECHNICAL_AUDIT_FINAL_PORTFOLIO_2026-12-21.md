# Portfolio Technical Audit — Final Consolidated Batch

**Date:** 21 December 2026  
**Scope:** The 22 remaining product, client, utility and research repositories in the 43-repository portfolio inventory. The central `lx-obsidian-labs` repository is a documentation/portfolio hub and is excluded from product scoring.  
**Method:** Repository-tree inspection plus targeted review of READMEs, security/architecture documents, manifests, workflows and selected API/source files. This is a static evidence review, not a penetration test or production certification.

## Scoring rubric

| Dimension | Weight |
|---|---:|
| Documentation and operational clarity | 20 |
| Architecture and implementation clarity | 20 |
| Security and privacy readiness | 25 |
| Automated validation and CI evidence | 20 |
| Release and operations discipline | 15 |
| **Total** | **100** |

Scores represent evidence maturity in the reviewed snapshot. They do not guarantee defect-free operation or production readiness. Repositories that are briefs, static sites, asset libraries or early prototypes are scored against their actual declared scope, not against features they do not claim to implement.

## Executive scorecard

| Repository | Score | Priority | Principal concern / conclusion |
|---|---:|---|---|
| LX Obsidian Labs Website | **54/100** | Critical | PayFast notify endpoint currently acknowledges callbacks without visible signature verification, payment reconciliation or persistence; creator APIs need a complete route-auth/rate-limit review. |
| Hookd | **62/100** | High | Good trust-boundary documentation and upload controls; admin relies on a shared API key and uploaded FICA/media files are written under public web storage. |
| LXPORTAL CRM 2 | **42/100** | Critical | Student credentials are generated with Math.random, persisted as a password field, and returned in API responses; lead lookup is not tenant-scoped before credential creation. |
| Edu Learn (e-learning-platform) | **51/100** | Critical | Paid-course enrollment checks for any completed order rather than a matching course/entitlement; AI chat accepts caller-supplied history without strict schema/size validation. |
| MMS Platform | **44/100** | Critical | Sampled admin layout contains no server-side role guard; actual protection may exist in nested routes, but must be proven. Supabase RLS and operational workflows remain unverified. |
| LX Obsidian Portal | **66/100** | High | Security review is candid; chat model allowlist, CSP hardening, webhook data governance and server-source packaging still need closure. |
| Revona CLI | **53/100** | High | Explicitly experimental and not a sandbox; shell opt-in, workspace-unbounded file access and unrestricted outbound fetching are unsafe for untrusted repositories or production credentials. |
| MadeInAfrica.com | **32/100** | Planning only | Strong proposed architecture and governance principles, but the reviewed repository is primarily a charter/specification set, not evidence of a working marketplace. |
| SA Innovation College | **56/100** | High | Application endpoint handles highly identifying applicant information; public form endpoints need consistent rate limits, schema bounds, spam controls and privacy/retention evidence. |
| Vyralynx | **12/100** | Not yet scorable | Project brief required; no implementation specification or executable product evidence to assess. |
| Newton’s 4th Training Academy | **74/100** | Medium | Static-first approach, threat model and CI are sensible; institutional approval, deployed headers, accessibility and content governance remain release gates. |
| LX Obsidian (framework detector) | **56/100** | Medium | Documentation and CI are present; detector correctness, compatibility matrix, false-positive/negative tests and cross-platform install behavior need executable evidence. |
| Crankified’s Beauty Bar | **67/100** | High | Booking route has rate limiting, validation and conflict handling; verify admin authorization, database concurrency, authentication and production payment/order paths. |
| LX Obsidian CLI | **58/100** | High | Extensive architecture and operations documentation and broad CI; establish upstream provenance/licence compliance, reproducible build provenance and security boundaries for provider/terminal integrations. |
| God’s Clay Media | **43/100** | Medium | Media/content repository; provenance, licences, model/source attribution and publication permissions are the main risks. |
| Brand Assets | **62/100** | Medium | Lightweight asset repository; establish canonical/approved asset inventory, source-file provenance, licence and versioning rules before wider reuse. |
| LX Pocket Business | **64/100** | High before public release | Detailed security and data-handling design; verify actual local encryption/backup behavior, restore safety, SDK disclosures, ads consent and signed release pipeline. |
| PRIMORA | **58/100** | Critical before untrusted execution | Interpreter now uses a custom expression parser rather than Python eval; still treat as experimental until resource budgets, capability isolation and process sandboxing are implemented and tested. |
| Obsidian Research | **53/100** | High before public release | Server-side provider-key boundary is documented; shared app bearer token is explicitly test-only and requires per-user authentication, rate limits, quotas and privacy controls before public release. |
| Pracfolio | **61/100** | Medium | Good offline-first data/privacy architecture; README states profile, attachments, PDF, backup/restore and final packaging are incomplete. Do not describe as release-ready. |
| RIVET SOCIETY | **55/100** | Critical before cloud/health/social launch | Current app is local-first; health, biometric, social, AI and billing features are future scope. Backend authorization, consent ledger, RLS, data isolation and safety tests are not yet release evidence. |
| Freefall | **68/100** | High | Strong user disclosure and action-confirmation design; screen capture and live mouse/keyboard control are high impact. Chromium password-field masking is explicitly unverified on real Macs, and CLI capture path has narrower protections. |

## Critical findings and required actions

### P0 — LXPORTAL CRM 2: student credential handling and tenant isolation

The inspected `student-credentials` route:
- Generates passwords using `Math.random()`, which is not suitable for security credentials.
- Persists the generated value in the `studentPassword` field.
- Returns the credential object and plaintext password in the API response.
- Looks up a lead by `leadId` without including `context.tenantId` in that lookup before writing a credential under the caller's tenant.

**Required:** Replace this mechanism with a proper student identity/invitation flow using a cryptographically secure one-time token or identity-provider invitation; store only appropriately hashed secrets if passwords are genuinely required; never return or persist reusable plaintext passwords; scope lead and assigned-agent lookups to the authenticated tenant; add cross-tenant regression tests. Treat this as a release blocker until fixed.

### P0 — Edu Learn: paid-course entitlement validation

The inspected enrollment action checks whether the user has *any* completed order before enrolling them in a paid course. The query is not visibly constrained to the requested course, matching plan, or entitlement scope. This risks granting access based on an unrelated purchase.

The AI assistant route accepts `history` from the request and appends it to the prompt without a strict message schema, role allowlist, content-length cap or total request-size limit.

**Required:** Use a server-authoritative entitlement record linked to the specific course/plan, validate order status and expiry, and enforce idempotent enrollment. Validate AI history roles and message lengths, cap body size and tokens, reject forged system/developer messages, and add authorization/abuse tests.

### P0 — LX Obsidian Labs Website: payment callback

The inspected PayFast notification route reads the raw request body, logs its size and returns `200 OK`. No provider signature/ITN validation, amount/currency/merchant verification, order-state transition, replay protection or durable payment reconciliation is visible in that route.

**Required:** Do not treat callback receipt as payment confirmation. Implement the provider's documented ITN validation and server-to-server verification, bind the callback to a known order and exact amount/currency, enforce idempotency and valid state transitions, and add signed/invalid/replayed callback tests. Until then, disable any workflow that grants paid value from this endpoint.

### P0 — MMS Platform: admin authorization evidence

The inspected `src/app/admin/layout.tsx` renders the admin shell and sidebar without an evident server-side authentication/role check. A layout alone does not prove that nested pages or APIs are unprotected; the current evidence is insufficient.

**Required:** Verify every admin page and mutation route independently. Centralize server-side role checks, default-deny unauthenticated/non-admin users, verify Supabase RLS policies and add integration tests for direct URL/API access, not just navigation visibility.

### P0 — PRIMORA: untrusted code execution

The current interpreter source uses a PRIMORA-owned tokenizer/parser and does not use Python `eval`/ `exec`, which is a meaningful improvement over the unsafe prototype described in the older security document. However, language-level parsing is not an OS sandbox.

**Required:** Enforce source/token/depth/iteration/fuel/time/memory/output limits; run untrusted programs in a low-privilege isolated process; expose no ambient filesystem/network/process capabilities; add hostile-input and resource-exhaustion tests. Keep untrusted execution disabled until those controls are verified.

## Other high-priority findings

### Hookd
Positive evidence includes explicit untrusted-input rules, authenticated upload sessions, role/category checks, rate limits, MIME allowlists, size limits and audit logging. However:
- Admin operations use a shared `x-admin-key` secret rather than individual identity and role-based auditability.
- Uploads, including FICA documents, are written below `public/uploads` and returned as public URLs. Sensitive identity documents should not be publicly addressable.
- MIME metadata is checked, but file signatures/content should also be inspected.
- Add private object storage with short-lived scoped access, malware/content inspection, retention/deletion controls and per-admin identity.

### Revona CLI
The security model accurately warns that the application is not a sandbox. Shell is disabled by default and invoked with argument arrays, but permitted interpreters/package managers can still execute arbitrary code. File tools lack a workspace boundary and web fetching lacks an outbound host policy. Keep it away from untrusted repositories and production credentials until capability restrictions, path confinement, outbound network policy and approval gates exist.

### SA Innovation College
The application route caps raw request size and validates several core fields, but collects identity number, date of birth, address and emergency contact information and sends it through email. The contact endpoint has no comparable body-size cap in the inspected source. Add per-IP rate limiting, strict per-field schema/length limits, abuse controls, secure delivery/storage, retention/deletion policy and a POPIA-aligned data-flow review. Reference generation should use a cryptographically secure random source if it is relied on as an identifier.

### LX Obsidian Portal
The security review correctly records unresolved model allowlisting, CSP allowances for unsafe inline/eval, possible personal-data webhooks and sandbox isolation of AI-generated HTML. Close these items with tests and deployed-header verification rather than treating the review document as proof of remediation.

### Crankified’s Beauty Bar
The booking endpoint has several good controls: rate limiting, input normalization, service selection validation, availability checks and handling of database exclusion conflicts. Verify the admin login/status API routes, race-safe database constraints, referral/discount integrity, order/payment authorization and real production persistence. Keep personal contact data out of logs.

### Obsidian Research
The README accurately labels the shared app bearer-token model as controlled-testing only. Do not distribute a broadly shared token in a public client. Add per-user identity, server-side quotas and abuse monitoring, token revocation, data-retention controls and production entitlement verification before Play Store scale.

### LX Pocket Business
The security document is detailed and appropriately distinguishes requirements from evidence. Confirm actual Room/database encryption claims, backup exclusion, authenticated backup format, restore staging/rollback, file-provider grants, CSV formula safety, AdMob consent and data disclosures on real devices. Do not claim encryption at rest unless the implementation proves it.

### RIVET SOCIETY
The README distinguishes shipped local-first functionality from future cloud, health, social and monetization scope. Keep sensitive domains out of release until per-user backend authorization, consent ledger, provenance, deletion/retention, server-verified entitlements and cross-user tests exist. Health/biometric and journal data must never flow to ads or public social features by default.

### Freefall
The security documentation is unusually explicit about screen sharing, live input control, confirmations, local logs and credential handling. The remaining risk is substantial because the app can observe/control the desktop. Verify password-field masking on real macOS builds and across browser versions, narrow the CLI capture path, test kill-switch and held-key release behavior, and make provider data-flow and permissions clear before each session.

## Lower-risk / scope-limited repositories

- **Newton’s 4th Training Academy:** static-first architecture avoids unnecessary account/data exposure. Verify deployed security headers, accessibility and academy approval for content and claims.
- **Pracfolio:** remain offline-first; validate imported JSON paths, attachment lifecycle, transactional restore and PDF exports before calling the app complete.
- **MadeInAfrica.com:** architecture is explicitly proposed, not ratified. Do not market it as a functioning marketplace. Complete ADRs, implementation, provider/legal review and a controlled pilot first.
- **Vyralynx:** project brief is still required. No product or technical claims should be inferred from the repository name.
- **God’s Clay Media / Brand Assets:** treat them as content/asset governance repositories, not executable product systems. Track source, rights, approvals, canonical versions and permitted publication uses.
- **LX Obsidian and LX Obsidian CLI:** maintain compatibility and provenance evidence. For the CLI repository, verify upstream licensing, attribution and the precise scope of LX-authored changes before claiming ownership of upstream implementation.

## Portfolio-wide priority order

1. **P0:** CRM 2 student credential and tenant-boundary correction.
2. **P0:** Edu Learn course entitlement and AI history validation.
3. **P0:** Website PayFast callback verification and reconciliation.
4. **P0:** MMS admin route and Supabase authorization verification.
5. **P0:** PRIMORA execution limits and process isolation before untrusted code.
6. **P1:** Hookd private FICA storage and individual admin identity.
7. **P1:** Revona CLI workspace/network boundaries.
8. **P1:** Obsidian Research per-user authentication and quotas.
9. **P1:** SA Innovation College privacy, retention and public form abuse controls.
10. **P1:** Freefall real-device screen redaction and live-control safety verification.
11. **P1:** LX Pocket Business and RIVET SOCIETY privacy/security tests before broader feature release.
12. **P2:** Close operational, accessibility, provenance and release evidence across the remaining scope-limited repositories.

## Audit limitations and change record

- All 22 repositories in this batch were inventoried. Selected source files and documents were inspected in depth; some low-risk documentation/asset repositories were assessed primarily from their README, docs index and repository tree.
- This is a static review. No local build, lint, unit/integration test, emulator/device test, penetration test, production smoke test, database migration or deployed security-rule inspection was performed in this batch.
- CI workflow files are evidence that checks are configured, not proof that the latest run passed.
- Scores are conservative preliminary assessments and should be updated against exact deployed commits after remediation and executable verification.
- No application source code, secrets, repository visibility, collaborator permissions, branch protection or deployments were changed. Only this portfolio audit report and the central documentation index were updated.
