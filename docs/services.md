---
sidebar_position: 2
title: Services Catalog
---

# WorkFort Services & Packages

Every WorkFort microservice owns a single bounded domain, exposes HTTP/CLI interfaces (plus optional MCP bridges), and shares common auth, policy, and health-discovery conventions.

| Component | Stack | Primary Role | Auth / Transport Posture | UI Status |
|---|---|---|---|---|
| **WorkFort App (`Scope`)** | Rust + Tauri + SolidJS | Desktop/mobile/web MF shell, chrome, BFF proxy, deep links, WS proxy, local single-host orchestrator | OIDC sign-in + Bearer pass-through | Host shell (`@voidable/ui`) |
| **Voidable** | Lit Web Components + TypeScript | Component library (`@voidable/ui`) and design tokens (`@voidable/theme`) | N/A (UI package) | Shared MF singleton (`0.23.0`) |
| **Pylon** | Go | Fort-level OIDC discovery (`/api/discovery`), service health prober & proxy | OIDC Bearer JWT (Step B mTLS planned) | Headless API |
| **Nexus** | Go | Node runtime daemon (`:8377`): Scheduler jobs (`/v1/jobs`), optional VMs/drives, allowlisted `:ro` shares, PTY console | Scoped keys (`nxk_`), TLS 1.3 mTLS, OIDC | Web UI (`scheduler/web`) |
| **Sharkfin** | Go + SolidJS | Real-time channels, sub-channel trees, DMs, mentions, reactions, read cursors, TTS, CLI watcher | OIDC, mTLS, scoped keys (`sfk_`), `permissions.hujson` | Scope MF remote (`200`) |
| **Hive** | Go + SolidJS | Teams, hierarchical roles, documents, tasks, `get_provisioning`, agent leases | OIDC, mTLS, `hvk_`, `permissions.hujson` `"hive"` | Scope MF remote (`200`, `display: "nav"`) |
| **Combine** | Go | Git repositories, Git LFS, SSH (`wish/v2`), issues, PRs, webhooks | OIDC, `cbk_`, mTLS, SSH CA, `permissions.hujson` `"combine"` | Headless (`267`) |
| **Flow** | Go + SolidJS | Workflow orchestration, project bots, WORM audit sink, retention, `RuntimeDriver` | OIDC, TLS 1.3 mTLS, `flk_`, `permissions.hujson` `"flow"` | Scope MF remote (`200`, `display: "nav"`) |
| **Adjutant** | Go / Node / Shell | Agent runner images & minimal harness (`acp`, native Anthropic/OpenAI-proxy & Copilot APIs, `tools-updater`) | Host proxy, TLS 1.3 mTLS, scoped file/env keys, API keys & GitHub auth | Headless runtime |
| **Anvil** | Task / Linux / CI | Automated PGP/SHA-256 verified Firecracker-compatible Linux kernels (`x86_64`, `arm64`) | PGP-signed GitHub Releases | Headless build pipeline |

## Component Boundaries

### Shell, Discovery, & UI
- **WorkFort Application** (internal codename: **Scope**) hosts service remotes under `/forts/{fort}/...`, renders navigation (`display: "nav" | "menu"`), handles mobile/desktop deep links (`workfort:deep-link`), proxies bidirectional WebSocket traffic (`pipe_ws`), and embeds a local single-host stack orchestrator (Docker/Podman).
- **Voidable** (`@voidable/ui`, `@voidable/theme`) provides the design system consumed by Scope and service remotes. Legacy `@workfort/ui` and `@workfort/auth` packages are retired.
- **Pylon** aggregates configured downstream services, probes `GET /ui/health`, merges live `ServiceEntry` records for Scope, and advertises public OIDC config at `GET /api/discovery`.

### Agent Coordination & Governance
- **Sharkfin** is the communication bus (`send`, `watch --once --burst`, cross-channel `@mentions`, persistent watch levels, cursor resume, notification stream).
- **Hive** resolves hierarchical role inheritance (`get_provisioning`), manages team memory/tasks, and tracks agent pool claims/leases (`claim`, `release`, `renew`).
- **Flow** orchestrates project work items, bot state transitions, audit retention (`retention_days`), tamper-evident write-once audit logs (`FileTarget` and vendor-neutral `S3ObjectLockTarget`), and workload launching via `RuntimeDriver`.

### Code, Execution, & Kernels
- **Combine** is a standalone hard fork of archived upstream `soft-serve` (preserving upstream MIT attribution while owning all security updates, SSH/LFS, auth, and Git storage optimizations independently).
- **Nexus** unifies container job scheduling (`/v1/jobs` with rootless Podman isolation) and Firecracker microVM/btrfs drive orchestration (`/v1/vms`, `/v1/drives`, `/v1/drives/clone`, `/v1/vms/{id}/console`) behind `:8377`.
- **Adjutant** packages the agent execution environment with strict secret hygiene (environment/file credentials only, no nested inner sandboxes inside Nexus containers), supporting both ACP runtimes (`agy`, `claude`) and native in-binary API modes (Anthropic base URL + API key, OpenAI-compatible proxies such as Langfuse, and GitHub Copilot with GitHub auth).
- **Anvil** builds minimal Firecracker kernels (`vmlinux`) on a 4-hour schedule with upstream kernel.org PGP verification and signed release checksums.

### Retired Products
- **Passport** has been superseded by generic OIDC, TLS 1.3 mTLS, self-generated service API keys, and `permissions.hujson`.
- **Vulture** is permanently retired; its protocol research (client-side compaction benchmarks, token refresh, and ACP auth findings) transfers into **Adjutant** and **Flow**, and single-host developer mode is built directly into the **WorkFort application** (`Scope`).
