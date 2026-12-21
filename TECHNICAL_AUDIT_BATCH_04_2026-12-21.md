# Portfolio Technical Audit — Batch 04

**Date:** 21 December 2026  
**Scope:** Five additional repositories in the `lx-obsidian-labs` portfolio.  
**Method:** Static review of repository trees, documentation, selected source files, manifests, tests and CI workflows. No production data or secrets were accessed.

## Important interpretation

Scores are preliminary evidence-maturity assessments, not security certifications or statements that a product is production-ready. A higher score means the inspected repository provides stronger engineering evidence; it does not guarantee defect-free behavior.

| Dimension | Weight |
|---|---:|
| Documentation and operational clarity | 20 |
| Architecture and implementation clarity | 20 |
| Security and privacy readiness | 25 |
| Automated validation and CI evidence | 20 |
| Release and operations discipline | 15 |
| **Total** | **100** |

## Executive summary

| Repository | Score | Priority | Main conclusion |
|---|---:|---|---|
| TextToPDF AI | **31/100** | Critical | Unauthenticated file/job routes expose document and job data; upload handling and conversion isolation need urgent redesign. |
| Vista Operations Consoles | **51/100** | Critical | Client-side administrator-claim gating is not an authorization boundary; production Firestore rules were not present in the inspected repository tree. |
| Revona Desktop | **63/100** | High | Electron isolation and OS-backed secret storage are good foundations; configurable MCP endpoints lack SSRF controls and IPC/provider security tests are incomplete. |
| LX V-Rides | **67/100** | High before pilot | Strong product boundaries and explicit non-production status; no backend/auth/dispatch/payment implementation, and native location permissions are not yet in generated runners. |
| LX VPN | **69/100** | High before public release | Honest feature scope, conservative profile handling, unit tests and a build workflow; real-device, gateway, certificate and leak tests remain outstanding. |

## 1. TextToPDF AI — 31/100

**Reviewed:** root README, backend security documentation, backend security/session module, file upload and job APIs, converter, Python requirements, frontend package manifest, backend and frontend CI workflows.

### Critical findings

1. **Job endpoints have no visible authentication or ownership checks.** `GET /jobs/`, `GET /jobs/{job_id}`, `GET /jobs/{job_id}/download` and `GET /jobs/{job_id}/voice` query job records by ID without an authentication dependency or owner filter in the inspected route module. This can expose job metadata and generated documents across users if these routes are reachable in the deployed API.
2. **File upload routes have no visible authentication or ownership boundary.** `POST /files/upload` returns a server filesystem path and original filename. The single-file route checks `UploadFile.size` only when present; the multi-file route has no corresponding size check. Neither route visibly validates content type, extension allowlist, streaming byte limits, malware status or cleanup.
3. **The backend security module is a database session provider, not an authentication layer.** JWT/password libraries in requirements do not establish that routes are protected.
4. **Untrusted document conversion is a high-risk execution boundary.** The architecture uses LibreOffice, Poppler, Tesseract, PDF libraries and HTML-to-PDF tooling. The reviewed security document correctly calls for worker isolation, resource ceilings and network restrictions, but implementation evidence for those controls was not established in the inspected files.
5. **Frontend CI is fragile.** The workflow marks Node setup `continue-on-error: true`; the frontend lint script is `next lint`, which should be verified against the pinned Next.js toolchain. Backend CI runs compile/import sanity checks but no backend test suite was visible in the workflow.

### Required remediation before production

- Put authentication and per-user authorization on every file, job, download and voice route; use opaque ownership-bound identifiers and deny cross-user access.
- Stop returning absolute filesystem paths; return opaque file IDs and store metadata separately from internal storage paths.
- Enforce streaming upload byte limits on every upload path, including multi-file uploads; validate content by inspection, not filename alone.
- Use private temporary storage, strict retention/deletion, malware scanning where appropriate, and isolated conversion workers with CPU, memory, time, filesystem and network restrictions.
- Disable unrestricted network fetches during HTML/document rendering to prevent SSRF and local-file access.
- Add cross-tenant authorization tests, upload fuzzing, conversion abuse tests and deletion/retention tests. Make CI fail on any setup, lint, type or test failure.

**Release assessment:** Do not expose the current API publicly with sensitive user documents until the authentication, authorization and upload blockers are closed and verified.

## 2. Vista Operations Consoles — 51/100

**Reviewed:** root README, security documentation, Firebase client configuration, profile data utilities, main console entry point, Playwright tests, package manifest and Cloudflare deployment configuration.

### Findings

1. **Administrator gating appears in the browser application.** The UI tracks an `authorized` state and the test suite verifies that a non-admin custom claim does not trigger Firestore reads. This is useful UI behavior, but it is not a security boundary. Firebase Authentication ID tokens and client-side checks cannot replace Firestore Security Rules.
2. **No Firestore rules file was present in the inspected repository tree.** The repository documentation itself says administrator claims must be enforced server-side and in Firestore rules. The actual deployed rules and their release history were not independently inspected. This is a critical unresolved verification gap, not proof that deployed rules are absent.
3. **The console processes sensitive viewer information.** Profile views and CSV exports include identifiers, email addresses and phone numbers. Least-privilege access, field minimization, export controls and retention need explicit verification.
4. **Positive engineering evidence:** browser-session Firebase persistence is configured; the UI avoids Firestore requests when signed out; profile values are escaped before HTML rendering; CSV formula injection is mitigated; and Playwright tests cover admin/non-admin flows, permission failures, filtering, exports, keyboard behavior and mobile layout.
5. **The tests mock Firebase identity and Firestore responses.** They validate front-end behavior, not deployed security rules, actual Firebase custom-claim issuance, or real production data access.

### Required remediation

- Confirm and test deployed Firestore rules that require a valid authenticated user with the administrator claim for every viewer-document read; default-deny all other access.
- Add emulator-based rules tests for unauthenticated users, ordinary users, admins, direct document reads, list queries and alternate collection paths.
- Review claim provisioning and revocation, admin account lifecycle, and audit logging.
- Minimize personal data in the console and exports; restrict export capability to explicitly authorized roles and define retention.
- Add a deployment gate that verifies the exact rules version deployed to the intended Firebase project.

**Release assessment:** Treat as an administrative console handling personal information. Do not infer security from the UI's administrator badge or the mocked browser tests.

## 3. Revona Desktop — 63/100

**Reviewed:** README, security and release documentation, Electron main process, preload bridge, SSE parser and package scripts.

### Positive evidence

- BrowserWindow enables `contextIsolation`, disables `nodeIntegration` and enables the renderer sandbox.
- The preload exposes a narrow API rather than raw `ipcRenderer`.
- Provider credentials use Electron `safeStorage`; saving fails when OS encryption is unavailable rather than silently persisting plaintext.
- External window creation is denied by default, with HTTPS links handed to the system browser.
- SSE parsing has a maximum event size and dedicated unit tests.
- The README clearly states that MCP tool execution in chat is not implemented and that Windows installers are unsigned.

### High-priority findings

1. **MCP server URL validation and SSRF protections are not visible.** The MCP test flow performs POST requests directly to the configured `server.url`, with caller-configured headers. There is no visible scheme/host allowlist, loopback/private/link-local address policy, DNS-rebinding defense or redirect policy in the inspected function. Because MCP URLs can be configured to local services, define a deliberate local-server exception model rather than applying a simplistic public-only rule.
2. **MCP response bodies are read without an evident strict byte ceiling.** Bound response size and validate JSON-RPC response shape, protocol version and session behavior.
3. **IPC hardening needs broader evidence.** The preload bridge is narrow, but the inspected documentation calls for payload size/identifier/path validation. Dedicated IPC authorization, malformed payload and renderer-origin tests were not found in the reviewed test scripts.
4. **Plugin instructions are injected as system messages.** They are not executable code in the current design, but must be treated as untrusted prompt content; the UI should make trust boundaries clear and avoid granting plugins implicit authority.
5. **Release discipline:** README warns that Windows packages are unsigned. No CI workflow was present in the inspected repository tree, and the release document explicitly says no test result is claimed.

### Required remediation

- Add a documented MCP endpoint policy, DNS/IP validation, redirect blocking or revalidation, private-network threat model, bounded response bodies and timeouts.
- Validate all IPC payloads in the main process; reject oversized messages and malformed IDs; add tests for every exposed bridge method.
- Add provider endpoint tests, cancellation/timeouts, secret persistence tests, plugin prompt-injection tests and export-path tests.
- Add reproducible CI for typecheck, unit tests and build; record artifact hashes and signing state.
- Sign production Windows builds before broad distribution.

**Release assessment:** Good desktop isolation foundations, but MCP endpoint handling and test coverage need hardening before recommending broad use with arbitrary remote MCP servers.

## 4. LX V-Rides — 67/100

**Reviewed:** README, architecture and backend proposal, location permission policy, Flutter CI, passenger ViewModel and driver request screen.

### Positive evidence

- Passenger and driver apps are separated with clear role boundaries.
- The architecture correctly places identity, fares, dispatch, trip state and payments under server authority.
- The README explicitly states that this is not yet a live ride-hailing service and identifies missing authentication, dispatch, payments, realtime and driver verification.
- The backend proposal documents idempotency, versioned trip transitions, payment reconciliation, private document storage and outbox processing.
- Location permission guidance is appropriately foreground-only for passenger pickup and explicitly rejects premature background tracking.
- CI runs Flutter analysis and tests for the core package and both apps, with a dependent Android APK build job.

### Gaps and risks

1. **No backend is implemented in this repository.** The backend architecture is a proposal, not deployed infrastructure. No booking, dispatch, identity, fare authority, payment or driver verification service is available from the reviewed source.
2. **Native runner folders and permission declarations are not yet generated/verified.** The docs state that Android runner projects must be generated and the required location permissions added. Therefore physical permission prompts and device behavior are not yet verified.
3. **Driver onboarding is currently informational.** The README says the form does not save or transmit personal information; identity documents and verification are not connected.
4. **Location privacy and reliability still need integration tests.** The one-shot foreground adapter is a good boundary, but no end-to-end test proves actual Android permission handling, location timeouts, stale coordinates or network transport.
5. **CI uses a stable Flutter SDK for analysis/test jobs but pins a specific Flutter version for the APK job.** Align versions to avoid different toolchains validating and building the same commit.

### Required remediation before pilot

- Implement backend authentication and role/resource authorization before any real passenger or driver data is collected.
- Add API contract tests for fare quote ownership/expiry, booking idempotency, driver assignment concurrency, trip state transitions and reconnect recovery.
- Generate native runners and verify permission prompts on supported Android devices.
- Keep background driver location disabled until separate legal, product and platform approval.
- Add payment provider webhook authentication, deduplication and ledger reconciliation before taking money.
- Align Flutter versions across CI jobs and capture signed build/release evidence.

**Release assessment:** Strong and appropriately honest foundation. Keep the product in prototype/test status until the backend and device-level safety gates are met.

## 5. LX VPN — 69/100

**Reviewed:** README, security and privacy documentation, OpenVPN profile validator, VPN input validator, platform IKEv2 engine, VPN service stub, Android manifest and Android debug workflow.

### Positive evidence

- The README clearly states the actual product scope: Android platform-managed IKEv2/IPsec only, with no supplied VPN server and no SSH/SNI/custom-payload transport.
- The platform engine uses Android's IKEv2 profile and VPN manager rather than pretending an unimplemented OpenVPN tunnel is active.
- The OpenVPN profile validator rejects a set of dangerous directives and imposes a configuration-size limit.
- The VPN input validator rejects malformed hostnames and line breaks in identity/username fields.
- The OpenVPN service stub explicitly avoids establishing a fake TUN interface.
- Unit tests exist for profile safety, release version parsing and input validation.
- CI runs unit tests, lint, APK assembly, APK alignment/signature metadata checks and test-kit packaging.

### Gaps and risks

1. **No real-device or gateway verification is claimed.** The README explicitly states that the build is unverified on a real device and requires a reachable IKEv2 gateway with a certificate trusted by Android.
2. **No DNS, IPv6 or traffic-leak test evidence is present.** These are essential VPN correctness and privacy tests, not optional polish.
3. **The embedded OpenVPN service is a stub.** Its presence in the manifest must not be presented as a working OpenVPN engine. The current working path is platform IKEv2/IPsec.
4. **Connection-state visibility is limited on older Android versions.** The app documentation accurately notes that Android 11–12 users must check system VPN settings.
5. **Credential lifecycle and operational controls remain incomplete.** Credential rotation, profile removal, network transitions, captive portal handling and robust reconnect/failure behavior are still release gates.
6. **Debug APK signing verification is not equivalent to a signed production release.** The workflow validates APK metadata but does not establish a production signing and distribution process.

### Required remediation before public release

- Test against a controlled IKEv2 gateway with trusted server certificates on each supported Android version.
- Run DNS, IPv6, IPv4, kill-switch, reconnect, sleep/wake, captive portal and network-switch leak tests.
- Verify profile provisioning, revocation, credential rotation and deletion behavior.
- Publish a privacy policy and complete Google Play VPN-service disclosures.
- Separate the implemented IKEv2 feature from the future OpenVPN transport in UI, documentation and release notes.
- Establish a signed release pipeline and retain build provenance and hashes.

**Release assessment:** Better engineering discipline than a typical early VPN prototype, but it is not ready for sensitive traffic or broad public distribution until independent device and leak testing is completed.

## Cross-portfolio priority queue

1. **P0 — TextToPDF AI:** implement authentication and ownership checks on file/job routes; eliminate path disclosure; enforce bounded uploads and isolate converters.
2. **P0 — Vista Operations Consoles:** verify and test deployed Firestore rules and custom-claim enforcement; restrict personal-data export.
3. **P1 — Revona Desktop:** implement safe MCP URL/network policy, response-size limits and IPC security tests.
4. **P1 — LX V-Rides:** keep pilot gated on backend identity/authorization, server-side fare/dispatch and real-device location tests.
5. **P1 — LX VPN:** complete gateway, certificate, leak and reconnection testing; create a signed release path.

## Audit limitations

- This batch is based on static inspection of the listed repository files and GitHub tree metadata.
- No code was changed in the five audited repositories.
- No local builds, lint commands, unit tests, integration tests, emulator tests, penetration tests, device tests, database-rule deployments or production smoke tests were run in this audit.
- The presence of a workflow does not mean it passed. The presence of a security document does not prove the control is implemented.
- Firebase rules and deployed infrastructure were not independently inspected. Missing files in the repository tree are recorded as evidence gaps, not proof of missing deployed controls.
- Findings should be rechecked against the exact deployed commit before release decisions.

