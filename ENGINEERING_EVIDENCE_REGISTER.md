# Engineering evidence register

**Current portfolio snapshot:** [18 December 2026 GitHub audit](PORTFOLIO_AUDIT_2026-12-18.md) — 42 repositories observed (28 public, 14 private). Metadata inventory, selected README and documentation inspection only; full source, CI, security, license and deployment verification remain incomplete.

This is an evidence index, not a claim that CI is passing. Development stage and engineering quality are assessed separately under [the portfolio rubric](PORTFOLIO_EVALUATION.md).

| Project | Inspectable engineering artifacts | Next verification |
| --- | --- | --- |
| [Revona CLI](https://github.com/lx-obsidian-labs/revona-cli) | [Python CI](https://github.com/lx-obsidian-labs/revona-cli/blob/main/.github/workflows/python-package.yml), [tests](https://github.com/lx-obsidian-labs/revona-cli/tree/main/tests), [security model](https://github.com/lx-obsidian-labs/revona-cli/blob/main/docs/SECURITY_MODEL.md) | Verify default-branch CI and regression coverage for shell and workspace boundaries; confirm provenance and install instructions |
| [LX Obsidian Portal](https://github.com/lx-obsidian-labs/lx-obsidian-portal) | [CI](https://github.com/lx-obsidian-labs/lx-obsidian-portal/blob/master/.github/workflows/verify.yml), [contact tests](https://github.com/lx-obsidian-labs/lx-obsidian-portal/blob/master/tests/contact-api.test.cjs), [case study](https://github.com/lx-obsidian-labs/lx-obsidian-portal/blob/master/docs/ENGINEERING_CASE_STUDY.md) | Confirm current CI conclusion and real lead delivery |
| [Vista Watch](https://github.com/lx-obsidian-labs/vista-watch) | [README](https://github.com/lx-obsidian-labs/vista-watch#readme), [changelog](https://github.com/lx-obsidian-labs/vista-watch/blob/ios/native-preview-1.0.11/CHANGELOG.md) | Reconcile default branch with latest development/release history; verify reproducible Android build, release artifacts and AI/voice flows |
| [LX Mail Intelligence](https://github.com/lx-obsidian-labs/Lx-Mail-Intelligence) | [README](https://github.com/lx-obsidian-labs/Lx-Mail-Intelligence#readme), [security and operations](https://github.com/lx-obsidian-labs/Lx-Mail-Intelligence/blob/main/docs/SECURITY-AND-OPERATIONS.md), [implementation status](https://github.com/lx-obsidian-labs/Lx-Mail-Intelligence/blob/main/docs/IMPLEMENTATION-STATUS.md) | Resolve unauthenticated Worker APIs, caller-controlled mail hosts, diagnostic route, Tauri CSP and tenant isolation before production use |
| [Crankified's Beauty Bar](https://github.com/lx-obsidian-labs/crankifieds-beauty-bar) | [CI](https://github.com/lx-obsidian-labs/crankifieds-beauty-bar/blob/master/.github/workflows/verify.yml), [case study](https://github.com/lx-obsidian-labs/crankifieds-beauty-bar/blob/master/docs/ENGINEERING_CASE_STUDY.md) | Execute administrator session runtime tests; test booking concurrency and deployed authentication lifecycle |
| [SA Innovation College](https://github.com/lx-obsidian-labs/sa-innovation-college) | [README](https://github.com/lx-obsidian-labs/sa-innovation-college/blob/master/README.md), [manifest](https://github.com/lx-obsidian-labs/sa-innovation-college/blob/master/package.json) | Confirm content approvals, email/PDF flows, accessibility, CI and deployed site |
| [MMS Platform](https://github.com/lx-obsidian-labs/mms-platform) | [CI](https://github.com/lx-obsidian-labs/mms-platform/blob/master/.github/workflows/verify.yml) | Run lint/build; verify authorization, training workflows and client document publication rights |
| [Edu Learn](https://github.com/lx-obsidian-labs/e-learning-platform) | [CI](https://github.com/lx-obsidian-labs/e-learning-platform/blob/master/.github/workflows/test.yml) | Confirm stage and run results |
| [LX V-Rides](https://github.com/lx-obsidian-labs/Lx-VRides) | [Product README](https://github.com/lx-obsidian-labs/Lx-VRides#readme), architecture and API contract documentation (private repository) | Maintain private visibility; verify Flutter analysis/tests and clearly separate implemented UI foundations from planned backend services |

## Evidence policy

1. Record the commit SHA and date of each review.
2. Score implemented, claimed behavior; do not penalize unfinished roadmap features.
3. Distinguish a configured workflow from a successful run.
4. Mark missing results **Not verified**, never automatically **Failed**.
5. Cite tests, reproducible commands, security boundaries and release artifacts before assigning a high score.
6. Do not publish private repository implementation details, client information, credentials or unapproved assets.

**Status:** This register lists inspectable engineering artifacts. CI success, deployment status and complete end-to-end functionality have not been independently verified in this register.
