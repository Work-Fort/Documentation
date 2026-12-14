---
sidebar_position: 1
title: Architecture
---

# Platform Architecture

WorkFort is a modular, self-hostable workspace for software teams and AI agents. Services are independent binaries (primarily Go microservices with embedded SolidJS frontends) coordinated through a unified shell, discovery proxy, authentication contract, and compute scheduler.

## System Topology

```text
Browser / Desktop / Mobile
          │
          ▼
   Scope (Tauri + SolidJS MF Host)
     ├── Voidable UI (@voidable/ui, @voidable/theme)
     ├── BFF / OIDC Session Proxy ──────────────────────► OIDC Provider (JWT + groups)
     └── Service Discovery ──► Pylon (/api/services, /api/discovery)
                                  │
         ┌────────────────────────┼────────────────────────┐
         ▼                        ▼                        ▼
   HTTP /ui/health           MF Remote Assets         WebSocket / PTY Proxy
   (200 UI | 267 Headless)   (/ui/remoteEntry.js)     (ws_paths, Bearer JWT)
         │
         ▼
  WorkFort Microservices (Go 1.27+, TLS 1.3 mTLS + OIDC + scoped keys + permissions.hujson)
   ├── Sharkfin  (real-time channels, DMs, mentions, cursors, webhooks)
   ├── Hive      (teams, hierarchical roles, docs, tasks, agent pool claims/leases)
   ├── Combine   (Git hosting, LFS, SSH/HTTP, issues, pull requests)
   ├── Flow      (SDLC workflow engine, bots, WORM audit sink, RuntimeDriver)
   ├── Adjutant  (agent harness: OpenAI-compatible compaction loop & ACP runtime)
   └── Nexus     (node runtime daemon on :8377: rootless Podman jobs + VMs/drives)
```

## Core Architectural Decisions

1. **Scope + Voidable Own the UI Stack**
   - `@workfort/ui` and `@workfort/auth` are retired.
   - All shared UI components and design tokens come from **Voidable** (`@voidable/ui` and `@voidable/theme` on SolidJS).
   - The **WorkFort application** (internal codename: **Scope**) owns the micro-frontend shell, chrome, navigation, deep-link routing, authentication proxy, desktop/mobile Tauri wrappers, and local single-host container orchestration.

2. **Dynamic Module Federation via Pylon Discovery**
   - Service UIs are compiled as standalone Vite Module Federation remotes and embedded into their Go binaries (`-tags ui`).
   - **Pylon** polls each configured service's `GET /ui/health` endpoint and distinguishes UI-bearing services (`200`) from healthy headless APIs (`267`).
   - Scope loads discovered `ui: true` remotes on demand without rebuilding or redeploying the shell.

3. **Passport Retired in Favor of Standards-Based Auth**
   - Human/browser traffic authenticates via generic **OIDC** Bearer JWTs (with configurable `groups` claim mapping) injected by the shell BFF/gateway.
   - Service-to-service and agent traffic authenticates via dedicated **TLS 1.3 mTLS** (Go 1.27+ hybrid post-quantum `X25519MLKEM768` defaults and hot-reloaded multi-root trust bundles) and **self-generated SHA-256-hashed scoped API keys**.
   - Authorization is governed by a shared, hot-reloaded `permissions.hujson` policy file evaluated locally by each service.

4. **Compute & Agent Execution Model**
   - **Nexus** provides a single `:8377` daemon surface supporting both rootless sandboxed OCI jobs (`/v1/jobs`, cgroup/network isolated without requiring nested sandboxes inside containers) and optional Firecracker/VM + btrfs snapshot-cloning workloads (`/v1/vms`, `/v1/drives` when `vm-enabled: true`, backed by **Anvil** kernels).
   - **Adjutant** replaces earlier experimental agent wrappers (Vulture is permanently retired), focusing on a minimal Bash-first workflow that supports both **ACP execution** (`agy`, `claude`) and **native in-binary API mode** — Anthropic base URL + API key, OpenAI-compatible proxies (e.g., Langfuse or local models with client-side KV-cache-preserving compaction), and GitHub Copilot (via GitHub authentication).
   - **Untrusted / research sandboxes** never hold upstream LLM keys or long-lived cluster credentials inside the sandbox; credentials remain on a host/controller proxy bound to revocable per-sandbox tokens.

## Request & Discovery Lifecycle

1. **Discovery (`Pylon` -> `Scope`)**: Scope calls `/forts/{fort}/api/services` (backed by Pylon or local fort probes). Each service health check hits `GET {service}/ui/health` and reads its `HealthManifest`.
2. **Remote Loading (`Module Federation`)**: For every enabled service returning `200` (`ui: true`), Scope registers `/forts/{fort}/api/{service}/ui/remoteEntry.js` via `@module-federation/runtime` and invokes `loadRemote("{name}/index")`.
3. **Authentication Injection (`BFF Proxy`)**: Browser session cookies never cross to downstream microservices. Scope exchanges or attaches `Authorization: Bearer <oidc_jwt>` on both HTTP proxy requests and WebSocket upgrades before forwarding to `/forts/{fort}/api/{service}/*`.
4. **Embedded Static Delivery**: Service binaries serve `/ui/assets/*` with `Cache-Control: public, max-age=31536000, immutable` and `/ui/remoteEntry.js` with `Cache-Control: no-cache`.

## Related Documentation

- [Services Catalog](/services) — Role and interface summary for each repository.
- [Service Contract](/service-contract) — `GET /ui/health`, `HealthManifest`, MF singletons, deep links, and PTY WebSockets.
- [Authentication & Security](/auth) — OIDC, TLS 1.3 mTLS, scoped keys, `permissions.hujson`, and post-quantum posture.
- [Roadmap](/roadmap) — Current status, active slices, and remaining work.
