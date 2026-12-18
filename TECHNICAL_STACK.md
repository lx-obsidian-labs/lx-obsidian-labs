# Technical Stack and Engineering Capabilities

This document is a recruiter-facing index of technologies represented in selected LX Obsidian Labs repositories and their committed documentation. It is not a self-awarded proficiency score. Use linked projects to inspect the actual implementation.

## Languages

| Technology | Evidence / context |
| --- | --- |
| TypeScript | LX Mail Intelligence frontend; web application work |
| JavaScript | LX Obsidian Portal build tooling and web application code |
| Python | Revona CLI package and automated tests |
| Kotlin | Vista Watch Android application; LX VPN Android implementation |
| Dart | LX V-Rides Flutter foundations |
| Rust | Tauri desktop application shell and native commands in LX Mail Intelligence |
| SQL | D1/PostgreSQL-backed application data and persistence |
| HTML / CSS | Portal and web interfaces |

## Frameworks and application platforms

| Technology | Project evidence |
| --- | --- |
| React | LX Mail Intelligence |
| Vite | LX Mail Intelligence frontend |
| Tauri 2 | LX Mail Intelligence desktop shell |
| Flutter | LX V-Rides passenger and driver foundations |
| Android / Jetpack Compose | LX VPN and native Android application work |
| Node.js | Portal build tooling and JavaScript tooling |
| Cloudflare Workers | Portal and optional LX Mail Intelligence service endpoints |

## Cloud, delivery and infrastructure

- Cloudflare Pages, Pages Functions, Workers, D1 and Wrangler
- GitHub Actions workflow configuration
- Node package management and lockfile-based installs
- Android Gradle build tooling
- Rust and Tauri desktop build toolchain
- CI build/test automation and release documentation

A configured deployment or workflow is not itself evidence that a current deployment or CI run succeeded. Check the repository's workflow history and release records.

## AI and integrations

- NVIDIA NIM integration in Vista Watch through an authenticated Cloudflare Worker, as documented by the project
- Cloudflare Workers AI integration path in LX Mail Intelligence, with documented limitations
- AI-assisted developer workflow and agent tooling in Revona CLI
- External content and media service integrations in product repositories

Model availability, credentials, provider configuration and production security must be verified per project.

## Engineering practices

- Requirements analysis and product scoping
- Repository and architecture documentation
- API boundary and integration design
- Automated tests and CI configuration
- Security reviews and threat-boundary documentation
- Secrets management and environment configuration
- Debugging, release preparation and change management
- Honest status reporting: implemented, planned, unverified and known limitations

## Selected repositories

- [LX Obsidian Portal](https://github.com/lx-obsidian-labs/lx-obsidian-portal)
- [Revona CLI](https://github.com/lx-obsidian-labs/revona-cli)
- [Vista Watch](https://github.com/lx-obsidian-labs/vista-watch)
- [LX Mail Intelligence](https://github.com/lx-obsidian-labs/Lx-Mail-Intelligence)
- [LX V-Rides](https://github.com/lx-obsidian-labs/Lx-VRides) — private repository
- [LX VPN](https://github.com/lx-obsidian-labs/lx_vpn) — private repository

## How to evaluate this stack

For any technology, inspect:

1. The source files where it is used.
2. The project manifest and pinned runtime/toolchain.
3. The test suite and latest workflow result.
4. The deployment or packaging configuration.
5. The documented limitations and security controls.

This portfolio intentionally avoids assigning unsupported proficiency levels. Demonstrated implementation and reproducible evidence are stronger than a long list of buzzwords.
