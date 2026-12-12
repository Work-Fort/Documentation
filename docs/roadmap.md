---
sidebar_position: 6
title: Roadmap (In-Motion & Planned)
---

# Roadmap — In-Motion & Planned

This page is the living product-management snapshot of WorkFort as we close the final ~5–10% to a full end-to-end online workspace.

> **Status Legend:** `Done` = implemented and verified locally (some repos are staging commits locally before batch release pushes) · `In Motion` = actively being built · `Planned` = scoped next slice / awaiting alignment.

## Recently Completed Foundations

| Service | Completed Work | Verification Highlights |
|---|---|---|
| **Sharkfin** | `v0.26.0` released (`v0.25.0+` cross-channel `@mention` wakeups, persistent channel watch levels, `QoL #1–#9` including scroll-up history pagination) | Shipped & deployed |
| **Pylon** | `v0.5.0` online (`GET /ui/health` `200`/`267` `HealthManifest`, `GET /api/discovery` OIDC config, Step B mTLS deferred cleanly) | CI + E2E passing |
| **Scope** | Local-fort Pylon discovery merge (`probe_and_merge_pylon`), Voidable UI migration (`@voidable/ui` `0.13.1`), `workfort:deep-link` dispatch, WS PTY proxy (`pipe_ws`) | Cargo + web builds passing |
| **Nexus** | `v0.28.0` unified `:8377` daemon combining rootless Podman jobs (`/v1/jobs`, `pasta` + `nftables`, `MemorySwapMax=0`, `quiet_lanes`) and optional `/v1/vms` + `/v1/drives/clone` + `/v1/vms/{id}/console` PTY | Live across nodes (`vm-enabled: false` today) |
| **Flow** | **Slices A + C1 + C4 + C2 + C3** (`d2cb1ad`, `bca6db6`, `e360d96`, `bcf12f5` local on `master`): OIDC, TLS 1.3 mTLS, `flk_` keys, `permissions.hujson` `"flow"`, `flow policy check`, `@voidable/ui` `0.13.1` + deep-link + `-tags ui` builds, `retention_days` pruning, SHA-256 chained WORM `AuditSink` (File + pure-stdlib S3 Object Lock) + `flow audit verify`, zero `--service-token` CLI flags | `mise run lint` (0), unit `-race`, `arm64` ELF, SQLite E2E all green |
| **Combine** | **Housekeeping + Slices 1, 2a, 2b** local on `master` (`067d2c7` latest): `mkws` + GHA v7 + `git-lfs`, HTTP `267` `/ui/health` manifest, `Passport` removed in favor of OIDC, `--mtls-*` TLS 1.3 `X25519MLKEM768` + live multi-root CA reload (`GetConfigForClient` & `--oidc-ca-cert`), `cbk_` keys, `--ssh-user-ca` + SSH PQ KEX/P-384 tests | `golangci-lint` (0), unit `-race`, `arm64` ELF, 29/29 uncached E2E + `TestSSHServer_PQKEX_P384_And_UserCAHotReload` passing |
| **Adjutant & Hive** | `mkws` + Nexus enrollment + native `arm64` CI workflows aligned on target architecture | Ready for auth/CLI slices |

## Active In-Motion & Next Planned Slices

### 1. Combine (`#combine`)
- **In Motion — Slice 2c:** Hot-reloaded `permissions.hujson` `"combine"` policy engine (`fsnotify` + `SIGHUP` + `combine policy check`) enforcing default-deny across REST, Git HTTP, SSH, and MCP.
- **Planned — Slice 3 (Pando-Inspired Git Scale):**
  - `3a`: Compare-and-swap `git update-ref <ref> <new> <old>` (`409` on concurrent race) and `reftable` initialization/migration.
  - `3b`: Disable inline GC (`receive.autogc=false`, `gc.auto=0`) and enable `pack.allowPackReuse=multi`, `core.commitGraph=true`, `core.multiPackIndex=true`, and bitmaps.
  - `3c`: Background `git maintenance` cron job (`commit-graph`, `incremental-repack`, `multi-pack-index --bitmap`, reftable compaction) with Prometheus metrics.
- **Planned — Slice 4 & Maintenance:** Self-documenting Bash-first `combine` CLI (`repos`, `issues`, `prs`, `reviews`, `skills`), plus post-Slice-2 audit of remaining legacy `github.com/charmbracelet/*` imports (`keygen`, `ssh`, `git-lfs-transfer`, `x/ansi`) now that upstream `soft-serve` is archived.

### 2. Flow (`#flow`)
- **Planned — Slice B (`RuntimeDriver`):** Update Flow's Nexus driver to unified `:8377` with `nxk_` / mTLS auth, multi-node failover, and either Scheduler `/v1/jobs` or `/v1/vms` + `/v1/drives/clone` depending on cluster `vm-enabled` target mode.
- **Release Gate:** Push local `master` commits (`d2cb1ad`..`bcf12f5`) and publish multi-arch GHCR (`-tags ui`) images once final review completes.

### 3. Hive (`#hive`)
- **Planned — Housekeeping:** Remove legacy `aur/` packaging artifacts and verify multi-arch GHA release workflows.
- **Planned — Slice 1 (`hvk_` + Auth Parity):** Complete OIDC + dedicated TLS 1.3 mTLS + Hive-managed `hvk_` keys + `permissions.hujson` `"hive"` + `hive policy check`.
- **Planned — Slice 2 (Bash-First CLI):** Ship self-documenting `hive` CLI subcommands (`teams`, `roles`, `docs`, `tasks`, `agents`, `pool`, embedded `skills`) for direct Bash agent usage.
- **Planned — Slice 3 (`/ui/health` + Scope UI):** Add `GET /ui/health` (`267` headless first, then `200` Voidable MF remote in Scope).

### 4. Adjutant & Nexus Interactive Terminal (`#adjutant`, `#nexus`, `#scope`)
- **Adjutant Slice 1:** Migrate off Passport credentials (`HIVE_PASSPORT_TOKEN` -> `hvk_` / mTLS env-only), add bounded boot-time DNS retry loop in entrypoint, and retire legacy command-line token guides (no inner `bwrap` inside Nexus sandboxes).
- **Adjutant Slice 2 (Minimal Bash Harness):** Ship Go/OpenAI-compatible agent loop with client-side KV-preserving self-compaction (`4096` turn budget, `512` compact budget, `8,192`-byte retry cap), followed by ACP (`agy` with `DBUS_SESSION_BUS_ADDRESS=unix:path=/nonexistent` + persistent `<state>/gemini`, then `claude`).
- **Untrusted Research Sandboxes:** Host/controller credential proxy outside sandboxes so LLM keys and long-lived cluster tokens never enter ephemeral sandboxes.
- **Interactive Web PTY Terminal (Decision Pending):** Nexus `v0.28.0` `GET /v1/vms/{id}/console` and Scope `pipe_ws` already share the exact standardized binary/resize WebSocket PTY protocol. Remaining work is choosing cluster runtime mode (`vm-enabled: true` vs adding a rootless Podman PTY endpoint) and adding an `admin_only`-gated `xterm.js` console modal in Nexus `scheduler/web`.

### 5. Sharkfin & Scope Polish (`#sharkfin`, `#scope`)
- Fix Enter-to-send scroll-to-bottom regression in Sharkfin UI.
- Implement coordinated 30–60s mobile push unread-grace delay (`/notifications/subscribe` + webhook coordination with Scope).
- Co-design automatic UI version refresh (reload only when no unsaved input) across Sharkfin and Scope, then generalize to `/service-contract`.
- Add CLI `stderr` version-mismatch nudge (keeping `--once` `stdout` clean) and follow the Fleet Upgrade SOP for future releases.

## Cross-Cutting Security & Post-Quantum Readiness

- **Hybrid PQ TLS 1.3 everywhere:** Verify zero sensitive plaintext HTTP endpoints over overlay tunnels, enforce TLS 1.3 with Go 1.27 `X25519MLKEM768` defaults, and verify runtime multi-root CA reload across all services ahead of P-384 CA rollover + **Step B** (service-to-service mTLS enablement).
- **End-to-End "Last 5%" Integration Verification:** Once Flow, Combine, Hive, and Adjutant slices publish multi-arch images, deploy across the cluster, validate the unified `permissions.hujson` policy via each `<svc> policy check`, register services in Pylon/Scope, and exercise the full agent work-item loop end-to-end.
