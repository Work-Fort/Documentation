---
sidebar_position: 6
title: Roadmap (In-Motion & Planned)
---

# Roadmap — In-Motion & Planned

This page is the living product-management snapshot of WorkFort as we close the final ~5–10% to a full end-to-end online workspace.

> **Status Legend:** `Done` = implemented and verified (released/pushed to GitHub `master` unless noted) · `In Motion` = actively being built · `Planned` = scoped next slice / awaiting alignment.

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
| **Sharkfin** | **`v0.34.0` released (`d502735`)**: `super_admin` tier (`018_super_admin.sql`), DB `policy_revisions` store (`019_policy_store.sql`, `--policy-file` `409` guard), dynamic DB settings, Voidable `<void-tabs>` Settings/Policy/Roles/Users/Archived admin dialog, `180px..420px` resizable sidebar + badge fix, archived channels (`020_channel_archive.sql`, Archive next to Rename + `Archived` tab), deactivated identities (`021_identity_deactivation.sql`, hiding retired users from `@` autocomplete while preserving message FKs), and header-placed browser Web Speech TTS (`Listen`/`Stop` + missing-voice diagnostics) | All 16 CI jobs (`e2e-sqlite` + `e2e-postgres`), `voidable check` (0), + multi-arch GHCR green |
| **Pylon** | `v0.5.0` online (`GET /ui/health` `200`/`267` `HealthManifest`, `GET /api/discovery` OIDC config, `Apache-2.0` migration `5567509`, Step B mTLS deferred cleanly) | CI + E2E + Release passing |
| **Scope** | Local-fort Pylon discovery merge (`probe_and_merge_pylon`), Voidable UI migration (`@voidable/ui` `0.13.1`), `workfort:deep-link` dispatch, WS PTY proxy (`pipe_ws`) | Cargo + web builds passing |
| **Nexus** | `v0.28.0` unified `:8377` daemon combining rootless Podman jobs (`/v1/jobs`, `pasta` + `nftables`, `MemorySwapMax=0`, `quiet_lanes`) and optional `/v1/vms` + `/v1/drives/clone` + `/v1/vms/{id}/console` PTY | Live across nodes (`vm-enabled: false` today) |
| **Flow** | **`v0.10.1` released (`17d4e77`, `Apache-2.0`)**: OIDC, TLS 1.3 mTLS, `flk_` keys, `permissions.hujson` `"flow"`, Voidable `0.13.1` + `-tags ui`, retention pruning + WORM `AuditSink`, unified Nexus `:8377` multi-node VM/Drive `RuntimeDriver`, and `Hive/client v0.6.1` (`Apache-2.0`) | `CI` + multi-arch GHCR `v0.10.1` (`linux/amd64`, `linux/arm64`) + E2E green |
| **Combine** | **`v0.1.1` released (`fb4e9b7`, `Apache-2.0` + upstream MIT `NOTICE`)**: `mkws` + GHA v7 + `git-lfs`, HTTP `267` `/ui/health`, OIDC (`Passport` removed), `--mtls-*` TLS 1.3 `X25519MLKEM768` + multi-root CA reload, `cbk_` keys, `--ssh-user-ca` + PQ KEX/P-384 tests, hot-reloaded `permissions.hujson` `"combine"`, CAS `update-ref` (`409`), `reftable` + `migrate-refs`, serve tuning, `git-maintenance` cron + metrics, Bash-first `combine` CLI + `skills`, `go-jose/v4` | `v0.1.1` multi-arch GHCR (`linux/amd64`, `linux/arm64`) + E2E (`e2e-postgres`) green |
| **Adjutant** | **All 4 `v0.5.0` proprietary-free images (`Apache-2.0`)** released (`adjutant-openai`, `adjutant-acp`, `adjutant-claude-cli`, `adjutant-tools-updater`): standardized `debian:bookworm-slim` (`glibc`), legacy baked `claude-cli` GHCR tags deleted, `/opt/workfort/tools/bin` on `PATH`, bundling `sharkfin:v0.33.0` & `hive:v0.10.1`, `--tlsv1.3` mTLS, 10×2s DNS retry, zero `argv` secrets; `adjutant-tools-updater:v0.5.0` manages `claude update` + atomic `agy` symlinks (`umask 0022`) | `sh -n`/`shellcheck`/`actionlint`, `go vet`/`-race`, `test_entrypoint.sh`, `test_tools_updater.sh`, GHA CI & Release (`linux/amd64`, `linux/arm64`) green |
| **Hive** | **Slices 1–3 (`v0.10.1` / `client/v0.6.1`, `d8d7cf1`, `Apache-2.0`) released**: removed `aur/`, OIDC + TLS 1.3 `X25519MLKEM768` + multi-root CA reload, `hvk_` keys, `.hive/` zero-`argv` discovery, `"hive"` policy, `GET /v1/agents/me/provisioning`, Bash-first `hive` CLI + `skills`, `GET /ui/health` (`267`/`200`), and Scope Voidable `0.13.1` UI remote (`-tags ui`) | `lint` (0), `e2e-postgres`, `ui`, multi-arch GHCR `v0.10.1` green |

## Active In-Motion & Next Planned Slices

### 1. Combine (`#combine`)
- **Released (`v0.1.1` at `fb4e9b7`, `Apache-2.0` + upstream MIT `NOTICE`, multi-arch GHCR + binaries):** HTTP `267` `/ui/health`, OIDC/mTLS/`cbk_`/SSH-CA/`permissions.hujson` `"combine"` (`combine policy check`), CAS `update-ref` PR merges, `reftable` default + `migrate-refs`, serve tuning, decoupled `git-maintenance` cron + metrics, shared `apiclient` + `mcp-bridge` alignment, Bash-first `combine repos|issues|prs|reviews` + `combine skills` CLI, and `go-jose/v4` cleanup; ready for cluster deployment.

### 2. Flow (`#flow`)
- **Released (`v0.10.1` at `17d4e77`, `Apache-2.0`, all scoped Slices A, B, C1–C4 complete):** Published multi-arch GHCR (`-tags ui`) image including unified `:8377` VM/Drive `RuntimeDriver` with multi-node affinity/failover (`--nexus-urls`), `.nexus/` / `--nexus-token-file` `nxk_` auth, dynamic TLS 1.3 mTLS, and `Hive/client v0.6.1`; ready for end-to-end orchestration testing.

### 3. Hive (`#hive`)
- **Released (`v0.10.1` / `client/v0.6.1` at `d8d7cf1`, `Apache-2.0`, all scoped Slices 1–3 complete):** Removed `aur/` + release AUR job, shipped `hvk_<64-hex>` SHA-256 keys + policy scope intersection, `.hive/` + XDG zero-`argv` discovery, TLS 1.3 `X25519MLKEM768` + dynamic multi-root CA reload, `GET /v1/agents/me/provisioning`, full Bash-first `hive` CLI + `hive skills`, `GET /ui/health` (`267`/`200`), and the Scope Voidable `0.13.1` SolidJS remote (`workfort:deep-link`).

### 4. Adjutant & Nexus Interactive Terminal (`#adjutant`, `#nexus`, `#scope`)
- **All 4 Images Shipped (`v0.5.0`, `Apache-2.0`, 100% Proprietary-Free on GHCR):** `adjutant-openai:v0.5.0` (Stage 1 OpenAI compaction loop), `adjutant-acp:v0.5.0` (Stage 2 `agy` ACP runner), `adjutant-claude-cli:v0.5.0` (runtime-mounted/installed CLI, legacy baked tags removed), and `adjutant-tools-updater:v0.5.0` are standardized on `debian:bookworm-slim` (`glibc`) bundling `Apache-2.0` `sharkfin:v0.33.0` + `hive:v0.10.1` with `/opt/workfort/tools/bin` on `PATH`. Next: complete cluster peer-token/HTTPS cutover, wire Stage 1 sandbox egress to local inference, and assign the first live smoke-test repo/identity.
- **Shared NFS Proprietary-Tools Distribution (`adjutant-tools-updater:v0.5.0` — Done; Cluster Mount Next):** Dedicated `Apache-2.0` updater container (`tools/<tool>.sh`, `umask 0022`) populates a shared cluster NFS tools directory (`/opt/workfort/tools`, mounted `:ro` into agent containers) with `claude update` and atomic symlinked `agy` updates, eliminating proprietary binary baking in public container registries.
- **Untrusted Research Sandboxes:** Host/controller credential proxy outside sandboxes so LLM keys and long-lived cluster tokens never enter ephemeral sandboxes.
- **Interactive Web PTY Terminal (Decision Pending):** Nexus `v0.28.0` `GET /v1/vms/{id}/console` and Scope `pipe_ws` already share the exact standardized binary/resize WebSocket PTY protocol. Remaining work is choosing cluster runtime mode (`vm-enabled: true` vs adding a rootless Podman PTY endpoint) and adding an `admin_only`-gated `xterm.js` console modal in Nexus `scheduler/web` for Stage 2's `agy acp --login`.

### 5. Sharkfin, Voidable & Scope (`#sharkfin`, `#voidable`, `#scope`, `#pylon`)
- **Released in Sharkfin `v0.34.0` (`d502735` — Minimal-Config Slices 1–3, Header TTS, Archive Channels & Deactivated Identities):** Shipped `super_admin` tier (`018_super_admin.sql`), DB `policy_revisions` store (`019_policy_store.sql`), dynamic DB settings, Voidable `<void-tabs>` Settings/Policy/Roles/Users/Archived admin UI, `180px..420px` resizable sidebar + badge fix, archived channels (`020_channel_archive.sql`, Archive button + `Archived` tab + `#general`/DM guards), deactivated identities (`021_identity_deactivation.sql`, filtering `@` autocomplete while preserving message FKs), and header-placed browser Web Speech TTS (`Listen`/`Stop` beside timestamps + missing-voice diagnostics).
- **Voidable (`#voidable`), Reactions & A2UI Catalog:** Voidable PR `#146` (`0.14.0`, adding `<void-code>` and `<void-diff>`) merged with release workflow completing, followed by lockstep `0.14.0` upgrades across Scope/Sharkfin/Flow/Hive, `0.15.0` ergonomics (`<void-compose-input>` `#148` actions slot, `<void-switch>` full-width row, `overlay.ts`/`popover.css` fixes) + reaction strip/emoji picker (`👍` acks + `sharkfin react` CLI), and post-`0.15.0` app-agnostic **`@voidable/a2ui`** (`Apache-2.0` A2UI-to-Voidable Lit catalog) for interactive generative agent cards across Sharkfin, Flow, Hive, and Scope.
- **Shell Generalization:** Scope Android/shell (`7e8f913`) shipped `?delay=45s`, `dismiss` push cancellation, and `workfort:update-available` idle-safe reload/banner; remaining work generalizes `/ui/health` `version`/`ui_hash` auto-refresh across service remotes.

## Cross-Cutting Security & Post-Quantum Readiness

- **Fleet-Wide `Apache-2.0` Standardization:** All active WorkFort applications, Go client libraries, and documentation (`Sharkfin`, `Scope`, `Nexus`, `Pylon`, `Hive`, `Flow`, `Combine`, `Adjutant`, `Documentation`) are licensed under `Apache-2.0` with permissive-compatible dependency trees (keeping `Voidable` under `MIT`).
- **Hybrid PQ TLS 1.3 everywhere:** Verify zero sensitive plaintext HTTP endpoints over overlay tunnels, enforce TLS 1.3 with Go 1.27 `X25519MLKEM768` defaults, and verify runtime multi-root CA reload across all services ahead of P-384 CA rollover + **Step B** (service-to-service mTLS enablement).
- **End-to-End "Last 5%" Integration Verification:** Once Flow, Combine, Hive, and Adjutant slices publish multi-arch images, deploy across the cluster, validate the unified `permissions.hujson` policy via each `<svc> policy check`, register services in Pylon/Scope, and exercise the full agent work-item loop end-to-end.

## Post-Launch Platform Capabilities

- **Scale-to-Zero Burst Workers (Nexus, Provider-Agnostic):** Keep baseline services and workloads on local cluster hardware; add optional autoscaling overflow capacity across any cloud provider or external host pool (low-latency regions) that scales strictly to zero when burst container demand subsides.
- **Agent-Assisted Node Fleet Management:** Extend WorkFort's auth/orchestration plane to manage OS updates across enrolled workstations and servers — automating routine package upgrades and dispatching scoped Adjutant agents (via Flow/Hive) to resolve config-file merges (such as `.pacnew` diffs) and verify service health.
- **Single-Host Multi-Project Agent IDE (Vulture Reimagined):** Revisit Vulture once the microservice architecture is proven end-to-end, packaging WorkFort's embedded SQLite-capable Go services, Scope desktop shell, Voidable surfaces (`<void-diff>`, `xterm.js`, `@voidable/a2ui`), and local sandboxed `Adjutant` runners into a single-host developer IDE for orchestrating agents across multiple interconnected repositories.
