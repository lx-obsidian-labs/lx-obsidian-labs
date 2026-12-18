# Engineering evidence register

**Portfolio snapshot:** [18 December 2026 GitHub audit](PORTFOLIO_AUDIT_2026-12-18.md) — 42 repositories observed (28 public, 14 private). Selected README, documentation and commit-associated workflow inspection only; this is not a complete source, dependency, security or deployment audit.

This register records evidence and next verification steps. A successful workflow validates only the checks it ran. Product maturity and engineering quality are assessed separately in [PORTFOLIO_EVALUATION.md](PORTFOLIO_EVALUATION.md).

## Latest inspected workflow evidence

| Project | Inspected commit / run | Result | Remaining verification |
| --- | --- | --- | --- |
| [LX Obsidian Portal](https://github.com/lx-obsidian-labs/lx-obsidian-portal) | [Commit](https://github.com/lx-obsidian-labs/lx-obsidian-portal/commit/5f76b28907d01f37fffaf644d3d23054062298ad) · [Verify portal #306](https://github.com/lx-obsidian-labs/lx-obsidian-portal/actions/runs/50005083644) | **Success** | Production lead delivery, browser-level contact flow and deployment health |
| [Revona CLI](https://github.com/lx-obsidian-labs/revona-cli) | [Commit](https://github.com/lx-obsidian-labs/revona-cli/commit/8d88851e19835627f48af76421652f78f24611c8) · [Python package smoke test #25](https://github.com/lx-obsidian-labs/revona-cli/actions/runs/42397248284) | **Success** | Verify workspace/shell boundaries end-to-end; security model still documents material limitations |
| [Vista Watch](https://github.com/lx-obsidian-labs/vista-watch) | [Inspected commit](https://github.com/lx-obsidian-labs/vista-watch/commit/2ef3640364d98cf18c8f97dda8e2e92405fdcd18) | **Not verified** — no push workflow run returned for this commit | Reconcile default branch and release history; run Android build, tests and release checks |
| [LX Mail Intelligence](https://github.com/lx-obsidian-labs/Lx-Mail-Intelligence) | [Commit](https://github.com/lx-obsidian-labs/Lx-Mail-Intelligence/commit/24b622e458f09eb0259de36318a906aac4111d2f) · [Validate #87](https://github.com/lx-obsidian-labs/Lx-Mail-Intelligence/actions/runs/47686621500) | **Success** | Resolve unauthenticated Workers, caller-controlled mail hosts, diagnostic route, Tauri CSP and tenant isolation before production |
| [SA Innovation College](https://github.com/lx-obsidian-labs/sa-innovation-college) | [Commit](https://github.com/lx-obsidian-labs/sa-innovation-college/commit/ed7d16dcde8a1821533a7dc1815b1bfee8b75ba9) · [Verify Next.js #4](https://github.com/lx-obsidian-labs/sa-innovation-college/actions/runs/42397603147) · [cPanel deploy #15](https://github.com/lx-obsidian-labs/sa-innovation-college/actions/runs/42397603104) | **Failure** — lint failed; build skipped. Log reports 32 errors and 14 warnings. Vercel status check also failed. | Fix React static-component error in ContactForm, resolve lint findings, build, test forms/PDF and verify deployments |
| [MMS Platform](https://github.com/lx-obsidian-labs/mms-platform) | [Commit](https://github.com/lx-obsidian-labs/mms-platform/commit/4fd8f91a4cd712f1ff8cbd63f74ea7f73fe241fc) · [Verify Next.js #3](https://github.com/lx-obsidian-labs/mms-platform/actions/runs/42397252348) | **Success** | Verify authorization, data access and real training workflows independently |

## Other inspectable engineering artifacts

| Project | Artifacts | Next verification |
| --- | --- | --- |
| [Crankified's Beauty Bar](https://github.com/lx-obsidian-labs/crankifieds-beauty-bar) | [CI](https://github.com/lx-obsidian-labs/crankifieds-beauty-bar/blob/master/.github/workflows/verify.yml), [engineering case study](https://github.com/lx-obsidian-labs/crankifieds-beauty-bar/blob/master/docs/ENGINEERING_CASE_STUDY.md) | Administrator session runtime tests, booking concurrency and deployed authentication lifecycle |
| [SA Innovation College](https://github.com/lx-obsidian-labs/sa-innovation-college) | [README](https://github.com/lx-obsidian-labs/sa-innovation-college/blob/master/README.md), [manifest](https://github.com/lx-obsidian-labs/sa-innovation-college/blob/master/package.json) | Client approval, accessibility, email/PDF flows and deployment health |
| [Edu Learn](https://github.com/lx-obsidian-labs/e-learning-platform) | [CI workflow](https://github.com/lx-obsidian-labs/e-learning-platform/blob/master/.github/workflows/test.yml) | Confirm current workflow run and application stage |
| [LX V-Rides](https://github.com/lx-obsidian-labs/Lx-VRides) — private | Product README, Flutter app foundations, architecture and API contract documentation | Maintain private visibility; verify analysis/tests and distinguish UI foundations from planned backend services |

## Evidence policy

1. Record repository, commit SHA, date and exact workflow run for each claim.
2. Score only implemented behavior; do not penalize clearly labelled roadmap work.
3. A configured workflow is not a passing workflow.
4. Mark absent evidence **Not verified**, not **Failed**.
5. A passing CI run does not prove production deployment, security or user outcomes.
6. Do not expose private source, client data, credentials or unapproved assets.
7. Preserve upstream licenses and attribution.

**Status:** The results above are commit-associated workflow evidence retrieved during this review. Re-run workflows after fixes and record new SHAs and run links.

## Follow-up findings — 18 December 2026

### LX Obsidian Portal

- The 17 December 2026 SEO/canonical-link commit `5f76b28907d01f37fffaf644d3d23054062298ad` has a completed successful push workflow: [Verify portal #306](https://github.com/lx-obsidian-labs/lx-obsidian-portal/actions/runs/50005083644).
- The combined commit-status endpoint returned no status entries, while the workflow-run endpoint independently returned the successful run. Retain the workflow run as the evidence source; do not infer additional checks.
- Remaining work is production smoke testing of lead capture, D1 persistence, notifications and live deployment health.

### Vista Watch — release and branch reconciliation

- Repository metadata currently reports default branch `ios/native-preview-1.0.11`.
- The inspected `CHANGELOG.md` on that branch identifies Android 1.0.12 / versionCode 19 as published on 17 November 2026, while 1.0.13 / versionCode 20 is explicitly in development.
- The same branch has no push workflow run returned for inspected commit `2ef3640364d98cf18c8f97dda8e2e92405fdcd18`.
- The deployment runbook contains older 1.0.9/1.0.11 release references. Reconcile the default branch, Android release source of truth, iOS preview branch, deployment runbook and website release manifest before claiming the repository is release-current. Do not change the default branch automatically.

### SA Innovation College — exact lint remediation

- Current `master` source inspection confirms `Field` is declared inside `ContactForm` in `src/components/ui/ContactForm.tsx`. This matches the React Hooks lint rule reported by the failed CI run.
- Recommended correction: move `Field` to module scope and pass the required field value, errors, setters, icon/class helpers and refs through typed props. Keep the form's behavior unchanged; then address the remaining lint errors/warnings reported by CI, run lint and build, and test contact submission and PDF generation.
- This is a client-facing application. No application source was changed as part of this portfolio audit. Confirm the permitted change scope before implementation.

### Public marketing consistency check

- The live [LX downloads page](https://www.lxobsidianportal.co.za/downloads) currently identifies Vista Watch 1.0.12 as the Android phone/TV release and clearly labels the iOS 1.0.11 artifact as unsigned. A separately indexed installation-guide PDF still uses the older Vista Cinema name and 1.0.10 version. Refresh that PDF so the downloadable collateral matches the live page, repository changelog and release manifest before using Vista as a flagship hiring case study.

## Next execution order

1. Reconcile Vista Watch branch/release documentation and website download collateral.
2. Re-run the LX Portal verification workflow after the latest SEO commit and perform a controlled production lead-capture smoke test.
3. Obtain approval for SA Innovation College's client-source lint remediation; then fix, test and record a new commit/run.
4. Resolve LX Mail Intelligence Worker authentication, tenant isolation, outbound-host restrictions and Tauri CSP before presenting it as production-ready.

## README accuracy refresh — 18 December 2026

The following project READMEs were updated and re-fetched after commit to confirm the new status text is present:

| Repository | Documentation commit | Change |
| --- | --- | --- |
| [LX Obsidian Portal](https://github.com/lx-obsidian-labs/lx-obsidian-portal) | [8782240](https://github.com/lx-obsidian-labs/lx-obsidian-portal/commit/878224031feb60a062f4d585fb7125d65c64bc6c) | Replaced stale November CI claim with the inspected 17 December successful workflow #306; explicitly separates CI from production lead-delivery verification. |
| [Revona CLI](https://github.com/lx-obsidian-labs/revona-cli) | [31ebf2b](https://github.com/lx-obsidian-labs/revona-cli/commit/31ebf2be8fe17ab873141c915ba892e89e181fa8) | Updated to inspected workflow #25 and added a clear warning that shell execution is not a hardened sandbox. |
| [Vista Watch](https://github.com/lx-obsidian-labs/vista-watch) | [83093f0](https://github.com/lx-obsidian-labs/vista-watch/commit/83093f0f336043e06673e6755a7eb633bd2993b2) | Corrected download-page branding, documented the Android release line, disclosed the default-branch mismatch and marked the inspected commit's CI as not verified. |

These were documentation-only commits. No application source, release artifact, default branch setting, deployment or signing configuration was changed.
