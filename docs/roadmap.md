---
sidebar_position: 6
title: Roadmap (In-Motion & Planned)
---

# Roadmap — In-Motion & Planned

This page is the living product-management snapshot of WorkFort as we close the final ~5–10% to a full end-to-end online workspace.

> **Status Legend:** `Done` = implemented and verified locally (some repos are staging commits locally before batch release pushes) · `In Motion` = actively being built · `Planned` = scoped next slice / awaiting alignment.

## Next Major Milestone: Cluster-Native Adjutant Agent (2 Stages)

WorkFort's immediate #1 milestone is running an autonomous **Adjutant agent completely inside the Nexus cluster**, connected to **Sharkfin** over TLS 1.3 and cloning/working on its repository via **GitHub** (decoupled from Combine Slice 2c/3 so Git hosting work finishes cleanly in parallel):

1. **Stage 1 — "Full Agent in the Box" (On-Cluster OpenAI-Compatible Loop First):**
   - Run the minimal Go OpenAI-compatible Bash-first agent loop with KV-preserving self-compaction inside a Nexus workload against **on-cluster inference** (zero external LLM keys, no interactive OAuth PTY needed).
   - Connect directly to Sharkfin (`sharkfin watch --once --burst 3s` + `sfk_`/`.sharkfin/`), clone/work via scoped GitHub credentials, with bounded boot-time DNS retry, zero nested inner `bwrap`, and env/file-only secrets.
2. **Stage 2 — High-Leverage Cluster ACP (`agy` ACP):**
   - Bring up `agy acp` inside the cluster (Arch/CachyOS base with `antigravity-cli`, durable private `<state>/gemini`, `DBUS_SESSION_BUS_ADDRESS=unix:path=/nonexistent`) for higher coding throughput, followed by `claude` ACP.

## Recently Completed Foundations

| Service | Completed Work | Verification Highlights |
|---|---|---|
| **Sharkfin** | `v0.29.1` live (`v0.28.0` QoL/scroll/chimes/push/auto-reload + `v0.29.0` channel `@all` mentions + `v0.29.1` `public_channels` default policy fix) | Multi-arch GHCR + `comms` + host CLI verified live |
| **Pylon** | `v0.5.0` online (`GET /ui/health` `200`/`267` `HealthManifest`, `GET /api/discovery` OIDC config, Step B mTLS deferred cleanly) | CI + E2E passing |
| **Scope** | Local-fort Pylon discovery merge (`probe_and_merge_pylon`), Voidable UI migration (`@voidable/ui` `0.13.1`), `workfort:deep-link` dispatch, WS PTY proxy (`pipe_ws`) | Cargo + web builds passing |
| **Nexus** | `v0.28.0` unified `:8377` daemon combining rootless Podman jobs (`/v1/jobs`, `pasta` + `nftables`, `MemorySwapMax=0`, `quiet_lanes`) and optional `/v1/vms` + `/v1/drives/clone` + `/v1/vms/{id}/console` PTY | Live across nodes (`vm-enabled: false` today) |
| **Flow** | **Slices A + C1 + C4 + C2 + C3** (`d2cb1ad`, `bca6db6`, `e360d96`, `bcf12f5` cleared to push): OIDC, TLS 1.3 mTLS, `flk_` keys, `permissions.hujson` `"flow"`, `flow policy check`, `@voidable/ui` `0.13.1` + deep-link + `-tags ui` builds, `retention_days` pruning, SHA-256 chained WORM `AuditSink` (File + pure-stdlib S3 Object Lock) + `flow audit verify`, zero `--service-token` CLI flags | `mise run lint` (0), unit `-race`, `arm64` ELF, SQLite E2E all green |
| **Combine** | **Housekeeping + Slices 1–4 (`d883d70` latest, 17 commits)** local on `master`: `mkws` + GHA v7 + `git-lfs`, HTTP `267` `/ui/health` manifest, OIDC (`Passport` removed), `--mtls-*` TLS 1.3 `X25519MLKEM768` + live multi-root CA reload, `cbk_` keys, `--ssh-user-ca` + PQ KEX/P-384 tests, hot-reloaded `permissions.hujson` `"combine"`, CAS `update-ref` (`409`), `reftable` + `migrate-refs`, serve tuning, `git-maintenance` cron + metrics, Bash-first `combine` CLI + embedded `skills` (`combine-cli`, `combine-prs`, `combine-auth`), `go-jose/v4` cleanup | `golangci-lint` (0), unit `-race`, `arm64` ELF, fresh-XDG CLI checks, `29/29` uncached E2E under `reftable` passing |
| **Adjutant** | **All 3 runtime variants (`v0.4.0`)** released (`adjutant-openai:v0.4.0`, `adjutant-acp:v0.4.0`, `adjutant-claude-cli:v0.4.0`): OpenAI compaction loop + ACP `agy` stdio runner + Passport-free `claude-cli` auth migration (`--tlsv1.3` mTLS, `sharkfin:v0.28.0`, `hive:v0.7.0`, bounded 10×2s DNS retry, zero `argv` secrets, `docs/deployment.md`) | `go vet`/`-race`, `test_entrypoint.sh`, `shellcheck`/`actionlint`, GHA CI & Release (`linux/amd64`, `linux/arm64`) green |
| **Hive** | `v0.7.0` (`4389d08`) shipped GHA tag-action v7 + multi-arch GHCR + OIDC + TLS 1.3 mTLS + `--policy-file` `"hive"` (`hive policy check`) | Ready for `hvk_` / `.hive/` + CLI slices |

## Active In-Motion & Next Planned Slices

### 1. Combine (`#combine`)
- **Done Locally (Slices 1–4 complete, `17` commits ahead on `master`, latest `d883d70`):** HTTP `267` `/ui/health`, OIDC/mTLS/`cbk_`/SSH-CA/`permissions.hujson` `"combine"` (`combine policy check`), CAS `update-ref` PR merges, `reftable` default + `migrate-refs`, serve tuning, decoupled `git-maintenance` cron + metrics, shared `apiclient` + `mcp-bridge` alignment, Bash-first `combine repos|issues|prs|reviews` + `combine skills` CLI, and `go-jose/v3` -> `go-jose/v4` `go.mod` cleanup.
- **Release Gate (`#human-needed`):** All scoped slices are verified and ready — awaiting human `git push origin master` sign-off to cut multi-arch GHCR release.

### 2. Flow (`#flow`)
- **Release Gate Cleared:** Cleared `d2cb1ad..bcf12f5` for `git push origin master` -> tagged multi-arch GHCR (`-tags ui`) build & `#infrastructure` deployment.
- **In Motion — Slice B (`RuntimeDriver` v2):** Target Nexus **VM/Drive mode** (`/v1/vms` + `/v1/drives` + `/v1/drives/clone`) on unified `:8377` (1:1 k8s Pod/PVC/Snapshot mapping), adding multi-node affinity/failover (`--nexus-urls`), `nxk_` file/env/.nexus auth (zero `argv` secrets), and TLS 1.3 mTLS (`X25519MLKEM768` + dynamic multi-root CA reload).

### 3. Hive (`#hive`)
- **In Motion — Cleanup & Slice 1 (`hvk_` + Auth Parity):** `aur/` + `release.yml` AUR job removal held for coordinated release-time AUR deletion; implementing `hvk_<64-hex>` SHA-256 scoped keys, `.hive/` workspace/XDG zero-`argv` discovery, and verifying TLS 1.3 `X25519MLKEM768` + multi-root CA reload.
- **Planned — Slice 2 (Bash-First CLI):** Ship self-documenting `hive` CLI subcommands (`teams`, `roles`, `docs`, `tasks`, `agents`, `pool`, embedded `skills`) for direct Bash agent usage.
- **Planned — Slice 3 (`/ui/health` + Scope UI):** Add `GET /ui/health` (`267` headless first, then `200` Voidable MF remote in Scope).

### 4. Adjutant & Nexus Interactive Terminal (`#adjutant`, `#nexus`, `#scope`)
- **All Variants Shipped (`v0.4.0` on GHCR — `#infrastructure` Smoke-Test Prep):** `adjutant-openai:v0.4.0` (Stage 1 OpenAI compaction loop), `adjutant-acp:v0.4.0` (Stage 2 `agy` ACP runner), and `adjutant-claude-cli:v0.4.0` (migrated off Passport to TLS 1.3 mTLS, scoped file/env auth, 10×2s DNS retry, `docs/deployment.md`) are all released on multi-arch GHCR (`sharkfin:v0.28.0`, zero `argv` secrets). Next: wire the first live on-cluster smoke-test repo/identity and egress envelope in `#infrastructure`.
- **Untrusted Research Sandboxes:** Host/controller credential proxy outside sandboxes so LLM keys and long-lived cluster tokens never enter ephemeral sandboxes.
- **Interactive Web PTY Terminal (Decision Pending):** Nexus `v0.28.0` `GET /v1/vms/{id}/console` and Scope `pipe_ws` already share the exact standardized binary/resize WebSocket PTY protocol. Remaining work is choosing cluster runtime mode (`vm-enabled: true` vs adding a rootless Podman PTY endpoint) and adding an `admin_only`-gated `xterm.js` console modal in Nexus `scheduler/web` for Stage 2's `agy acp --login`.

### 5. Sharkfin & Scope Polish (`#sharkfin`, `#scope`, `#pylon`, `#voidable`)
- **Live in Sharkfin `v0.29.1` (`comms` + host CLI):** Channel-scoped `@all` mentions (`v0.29.0`) + `public_channels` auto-access fix (`v0.29.1`), building on `v0.28.0` (scroll-to-bottom fix, mobile push `?delay=`/`dismiss`, `/ui/health` `version`/`ui_hash` + `workfort:update-available`, `stderr` version-mismatch warning).
- **Planned (`v0.30.0` — Minimal Config, Dynamic DB Admin Settings & `super_admin` Tier):** Keep static Sharkfin config strictly to bind/DB/trust-roots/bootstrap `super_admin`, manage settings and policies dynamically in DB for `admin` (infrastructure automation), and isolate `super_admin` so `admin` cannot revoke or demote `super_admin` permissions/keys.
- **Planned — Emoji Reactions & Shell Generalization:** Pair Voidable reaction strip / emoji picker (`👍` quick acks) with Sharkfin DB/WS/REST/MCP/`sharkfin react` CLI support, coordinate Scope Android/shell `?delay=` + `workfort:update-available` integration, and generalize `/ui/health` `version`/`ui_hash` auto-refresh across Pylon and Scope service remotes.

## Cross-Cutting Security & Post-Quantum Readiness

- **Hybrid PQ TLS 1.3 everywhere:** Verify zero sensitive plaintext HTTP endpoints over overlay tunnels, enforce TLS 1.3 with Go 1.27 `X25519MLKEM768` defaults, and verify runtime multi-root CA reload across all services ahead of P-384 CA rollover + **Step B** (service-to-service mTLS enablement).
- **End-to-End "Last 5%" Integration Verification:** Once Flow, Combine, Hive, and Adjutant slices publish multi-arch images, deploy across the cluster, validate the unified `permissions.hujson` policy via each `<svc> policy check`, register services in Pylon/Scope, and exercise the full agent work-item loop end-to-end.
