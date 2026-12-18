# GitHub Portfolio Audit — 18 December 2026

**Account:** [@lx-obsidian-labs](https://github.com/lx-obsidian-labs)  
**Scope:** Connected account repository inventory, selected public README files and supporting engineering documentation.  
**Method:** GitHub repository metadata and selected committed files were inspected through the connected account. This is a documentation and portfolio audit, not a complete source-code, dependency, secret, license, CI, deployment or penetration audit.

## Executive summary

The account exposes **42 repositories: 28 public and 14 private** at the time of inspection. This breadth can support a compelling engineering portfolio, but repository quantity alone does not establish engineering quality. The strongest next step is to make the most relevant work easy to evaluate and to improve the consistency of repository metadata and evidence.

The public account inventory returned empty descriptions and empty primary-language metadata for all 42 entries in the connected listing. This is a significant discoverability gap: recruiters scanning repository cards receive little context before opening a project. Repository descriptions, topics, canonical project naming, pinned work and clear READMEs should be prioritized.

The profile README has been refreshed to communicate Nathan Vilane's engineering positioning, founder story, service areas, representative projects, technical toolkit, contact channels and evidence-first working principles.

## Inventory snapshot

| Measure | Observed |
| --- | ---: |
| Total repositories | 42 |
| Public repositories | 28 |
| Private repositories | 14 |
| Repositories with a description in returned metadata | 0 |
| Repositories with a primary language in returned metadata | 0 |

The empty language field is a metadata observation, not proof that a repository contains no source code or that GitHub's language analysis is definitively empty. Confirm and correct repository metadata through GitHub's repository settings/API.

## Priority public projects

| Priority | Repository | Observed project positioning | Portfolio action |
| --- | --- | --- | --- |
| P0 | [lx-obsidian-labs](https://github.com/lx-obsidian-labs/lx-obsidian-labs) | Profile and portfolio hub | Keep as the canonical account README; maintain truthful project links and contact details |
| P0 | [lx-obsidian-portal](https://github.com/lx-obsidian-labs/lx-obsidian-portal) | LX company website; Node build, Cloudflare Pages Functions and D1 | Verify live contact delivery, accessibility, deployment and CI; clarify canonical relationship to other similarly named sites |
| P0 | [revona-cli](https://github.com/lx-obsidian-labs/revona-cli) | Python developer/agent tooling | Verify default-branch tests, workspace and shell boundaries, installation and provenance |
| P0 | [vista-watch](https://github.com/lx-obsidian-labs/vista-watch) | Android entertainment application with AI integration and Android TV support | Reconcile default branch and current release state; provide clean screenshots, reproducible build instructions and security review |
| P1 | [Lx-Mail-Intelligence](https://github.com/lx-obsidian-labs/Lx-Mail-Intelligence) | React, TypeScript, Vite, Tauri 2 and Rust desktop prototype | Resolve documented unauthenticated Worker and outbound relay risks before production claims |
| P1 | [Lx-VRides](https://github.com/lx-obsidian-labs/Lx-VRides) | Flutter passenger/driver product foundation | Keep private until intended public disclosure; current README clearly states major backend features are not implemented |
| P1 | [sa-innovation-college](https://github.com/lx-obsidian-labs/sa-innovation-college) | Education web platform | Confirm client approval, accessibility, content permissions and production evidence |
| P1 | [mms-platform](https://github.com/lx-obsidian-labs/mms-platform) | Mining/training digital platform | Add a concise architecture overview, role/access model and reproducible verification |
| P1 | [Lx_pocket_business](https://github.com/lx-obsidian-labs/Lx_pocket_business) | Mobile business productivity application | Document user workflows, app architecture, privacy and release status |
| P1 | [lx-music](https://github.com/lx-obsidian-labs/lx-music) | Android application | Publish build prerequisites, test status, screenshots and release notes |

## Repository naming and brand clarity

The inventory includes multiple repositories with related names or overlapping company/product identities:

- `lx-obsidian-portal`, `lx-obsidian-labs-website`, and `lxobsidianportal`
- `lx-obsidian` and `lx-obsidian-cli`
- `lxportal-crm` and `lxportal-crm-2`
- `vista-watch` and `vista-operations-consoles`

Do not rename, archive, merge or delete these automatically. First identify each repository's canonical purpose, deployment, history, dependencies and owner/client obligations. Add a short explanation to each README where names may confuse visitors.

## Important evidence discovered

### LX Obsidian Portal

The README identifies a Node.js build, Cloudflare Pages Functions and D1-backed lead persistence as the intended implementation. It also explicitly states that production lead delivery and current deployment status remain unverified. Its case study documents build and verification scripts and a GitHub Actions workflow; it does not claim independently verified production behavior.

### Revona CLI

The security model explicitly warns that Revona is experimental and is not a sandbox. Shell execution is opt-in but allowed programs can execute arbitrary code. Workspace boundaries and outbound host policy remain limitations. Preserve this transparency and verify the default-branch workflow before claiming the tool is secure for autonomous use.

### Vista Watch

The README describes a native Android application and its release history. The changelog now contains a 1.0.13 development section and a 1.0.12 published entry, while repository metadata returned `ios/native-preview-1.0.11` as the default branch. Reconcile the default branch, release tags, website download links and README before recruiters rely on release claims.

### LX Mail Intelligence

The committed security guide states that the Workers are unauthenticated, the email relay accepts caller-supplied mail-server hosts, a diagnostic route can open caller-selected sockets, and the Tauri CSP is unset. This is a valuable engineering disclosure. Keep the project clearly labelled as a prototype until these issues are addressed and independently tested.

### LX V-Rides

The README describes separate passenger and driver Flutter foundations and an initial API contract. It also states that authentication, dispatch, GPS streaming, payments, push notifications and realtime trip events are not implemented. This is the correct level of honesty; do not market it as a live ride-hailing service yet.

## Latest inspected CI evidence

The following results were retrieved for the latest commit returned by GitHub commit search in each repository during this review. A successful workflow is evidence only for the checks that workflow actually ran; it does not certify production readiness.

| Repository | Inspected commit | Workflow result | Interpretation |
| --- | --- | --- | --- |
| [LX Obsidian Portal](https://github.com/lx-obsidian-labs/lx-obsidian-portal/commit/5f76b28907d01f37fffaf644d3d23054062298ad) | `5f76b28907d01f37fffaf644d3d23054062298ad` | [Verify portal run #306](https://github.com/lx-obsidian-labs/lx-obsidian-portal/actions/runs/50005083644) — **success** | Workflow completed successfully for this commit. |
| [Revona CLI](https://github.com/lx-obsidian-labs/revona-cli/commit/8d88851e19835627f48af76421652f78f24611c8) | `8d88851e19835627f48af76421652f78f24611c8` | [Python package smoke test #25](https://github.com/lx-obsidian-labs/revona-cli/actions/runs/42397248284) — **success** | Workflow completed successfully; security limitations in the README remain separate and unresolved. |
| [Vista Watch](https://github.com/lx-obsidian-labs/vista-watch/commit/2ef3640364d98cf18c8f97dda8e2e92405fdcd18) | `2ef3640364d98cf18c8f97dda8e2e92405fdcd18` | No push workflow run returned for this commit | **Not verified by this check.** This is not proof that the application fails to build. |
| [LX Mail Intelligence](https://github.com/lx-obsidian-labs/Lx-Mail-Intelligence/commit/24b622e458f09eb0259de36318a906aac4111d2f) | `24b622e458f09eb0259de36318a906aac4111d2f` | [Validate run #87](https://github.com/lx-obsidian-labs/Lx-Mail-Intelligence/actions/runs/47686621500) — **success** | Validation workflow completed successfully; documented Worker security gaps remain open. |
| [SA Innovation College](https://github.com/lx-obsidian-labs/sa-innovation-college/commit/ed7d16dcde8a1821533a7dc1815b1bfee8b75ba9) | `ed7d16dcde8a1821533a7dc1815b1bfee8b75ba9` | [Verify Next.js run #4](https://github.com/lx-obsidian-labs/sa-innovation-college/actions/runs/42397603147) — **failure**; [cPanel deploy run #15](https://github.com/lx-obsidian-labs/sa-innovation-college/actions/runs/42397603104) — **failure** | Lint failed before the build step ran. The inspected log reports 32 errors and 14 warnings. The Vercel status check on the same commit also reported failure. |
| [MMS Platform](https://github.com/lx-obsidian-labs/mms-platform/commit/4fd8f91a4cd712f1ff8cbd63f74ea7f73fe241fc) | `4fd8f91a4cd712f1ff8cbd63f74ea7f73fe241fc` | [Verify Next.js run #3](https://github.com/lx-obsidian-labs/mms-platform/actions/runs/42397252348) — **success** | Verification workflow completed successfully; the Vercel status check on the same commit also reported success. |

### SA Innovation College — actionable CI defect

The failed lint job identifies a React Hooks `react-hooks/static-components` error in `src/components/ui/ContactForm.tsx`: the `Field` component is declared inside the parent component's render scope and then instantiated during render. The lint output reports 32 errors and 14 warnings across the project. The production build step was skipped after lint failed.

Recommended repair sequence:

1. Move `Field` to module scope and pass the required form state and handlers through explicit props, or replace it with a typed field-rendering helper that does not create nested React component types during render.
2. Re-run the repository's lint command and address all remaining errors rather than suppressing the rule globally.
3. Resolve accessibility warnings, especially missing image `alt` attributes.
4. Run the production build and relevant contact/application/PDF flow tests.
5. Confirm the cPanel and Vercel deployment integrations separately; do not infer deployment health from a successful local build.

This audit records the failure and diagnosis; it does not modify the client-facing application code.

## Recommended remediation order

### Phase 1 — Profile conversion and discovery

- Maintain the profile README as the single entry point.
- Set a concise GitHub profile bio and location manually if the connected integration does not expose account profile editing.
- Pin six projects: Portal, Revona CLI, Vista Watch, SA Innovation College, MMS Platform and LX Mail Intelligence (only if clearly labelled prototype).
- Add accurate repository descriptions and topics to every public project.
- Add a consistent visual identity and a small number of genuine screenshots to selected project READMEs.

### Phase 2 — Technical evidence

- Verify default-branch CI for each featured repository.
- Run project-specific lint, tests and production builds in clean environments.
- Add architecture diagrams and documented trade-offs.
- Record supported runtimes, exact setup commands and environment variables.
- Add security, privacy, threat-model and secret-handling documentation where appropriate.
- Confirm licenses, upstream attribution and client publication rights.

### Phase 3 — Portfolio quality

- Produce concise case studies for two or three strongest completed projects.
- Link working demos only after checking availability and ownership.
- Add screenshots from real builds, not concept mockups represented as shipped functionality.
- Record release versions, checksums and reproducible build evidence.
- Review stale, duplicate and experimental repositories individually; archive only with explicit owner approval.

## Guardrails

1. Do not claim a technology solely because it appears in a dependency file.
2. Distinguish source-confirmed implementation from planned functionality.
3. A configured GitHub Actions workflow is not proof of a passing run.
4. A public URL is not proof of production readiness.
5. A successful local build is not proof of deployed behavior.
6. Do not publish client data, secrets, private repository code or unapproved screenshots.
7. Do not claim sole authorship of upstream or derivative work; preserve licenses and attribution.
8. Do not change default branches, visibility, repository names or archival status without a deliberate review.

## Next review

Repeat the inventory after descriptions, topics and featured READMEs are updated. Capture commit SHAs and workflow run URLs for all verification claims. The next audit should inspect actual source and workflow results for the P0 repositories.

**Maintainer:** Nathan Vilane — LX Obsidian Labs  
**Portfolio:** https://github.com/lx-obsidian-labs  
**Website:** https://www.lxobsidianportal.co.za
