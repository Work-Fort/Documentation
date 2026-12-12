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
| **Sharkfin** | **`v0.32.0` released (`c4eaeeb`, Slices 1–3 complete)**: `super_admin` tier (`018_super_admin.sql`), DB `policy_revisions` store (`019_policy_store.sql`, `--policy-file` `409` guard + `POST /api/v1/admin/policy/import` + `sharkfin admin policy`), dynamic DB settings (`session_ttl`, `presence_timeout`, `alertmanager_channel`), Voidable `<void-tabs>` Settings/Policy/Roles admin dialog, and accessible resizable channel sidebar (`180px..420px`) + unread-badge ellipsis fix | All 16 CI jobs (`e2e-sqlite` + `e2e-postgres`), `voidable check` (0), + multi-arch GHCR green |
| **Pylon** | `v0.5.0` online (`GET /ui/health` `200`/`267` `HealthManifest`, `GET /api/discovery` OIDC config, Step B mTLS deferred cleanly) | CI + E2E passing |
| **Scope** | Local-fort Pylon discovery merge (`probe_and_merge_pylon`), Voidable UI migration (`@voidable/ui` `0.13.1`), `workfort:deep-link` dispatch, WS PTY proxy (`pipe_ws`) | Cargo + web builds passing |
| **Nexus** | `v0.28.0` unified `:8377` daemon combining rootless Podman jobs (`/v1/jobs`, `pasta` + `nftables`, `MemorySwapMax=0`, `quiet_lanes`) and optional `/v1/vms` + `/v1/drives/clone` + `/v1/vms/{id}/console` PTY | Live across nodes (`vm-enabled: false` today) |
| **Flow** | **`v0.10.0` released (`079d4e5`)**: OIDC, TLS 1.3 mTLS, `flk_` keys, `permissions.hujson` `"flow"`, Voidable `0.13.1` + `-tags ui`, retention pruning + WORM `AuditSink`, plus unified Nexus `:8377` multi-node VM/Drive `RuntimeDriver` (`nxk_` / `.nexus/` + dynamic TLS 1.3 mTLS) | `CI` + multi-arch GHCR `v0.10.0` (`linux/amd64`, `linux/arm64`) + E2E green |
| **Combine** | **`v0.1.0` released (`d883d70`)**: `mkws` + GHA v7 + `git-lfs`, HTTP `267` `/ui/health` manifest, OIDC (`Passport` removed), `--mtls-*` TLS 1.3 `X25519MLKEM768` + live multi-root CA reload, `cbk_` keys, `--ssh-user-ca` + PQ KEX/P-384 tests, hot-reloaded `permissions.hujson` `"combine"`, CAS `update-ref` (`409`), `reftable` + `migrate-refs`, serve tuning, `git-maintenance` cron + metrics, Bash-first `combine` CLI + embedded `skills` (`combine-cli`, `combine-prs`, `combine-auth`), `go-jose/v4` | `v0.1.0` multi-arch GHCR (`linux/amd64`, `linux/arm64`) + E2E (`29/29`) green |
| **Adjutant** | **All 3 runtime variants (`v0.4.1`)** released (`adjutant-openai:v0.4.1`, `adjutant-acp:v0.4.1`, `adjutant-claude-cli:v0.4.1`): OpenAI compaction loop + ACP `agy` stdio runner + Passport-free `claude-cli`, bundling `sharkfin:v0.29.1` & `hive:v0.9.0` (`hive skills` + `get-provisioning` in `bootstrap.md`), `--tlsv1.3` mTLS, 10×2s DNS retry, zero `argv` secrets | `go vet`/`-race`, `test_entrypoint.sh`, container `sharkfin`/`hive` checks, GHA CI & Release (`linux/amd64`, `linux/arm64`) green |
| **Hive** | **Slices 1–3 (`v0.10.0` / `client/v0.6.0`, `6cb9855`) released**: removed `aur/`, OIDC + TLS 1.3 `X25519MLKEM768` + multi-root CA reload, `hvk_` keys, `.hive/` zero-`argv` discovery, `"hive"` policy, `GET /v1/agents/me/provisioning`, Bash-first `hive` CLI + `skills`, `GET /ui/health` (`267`/`200`), and Scope Voidable `0.13.1` UI remote (`-tags ui`) | `lint` (0), `e2e-postgres`, `voidable check` (0), multi-arch GHCR `v0.10.0` green |

## Active In-Motion & Next Planned Slices

### 1. Combine (`#combine`)
- **Released (`v0.1.0` at `d883d70`, multi-arch GHCR + binaries):** HTTP `267` `/ui/health`, OIDC/mTLS/`cbk_`/SSH-CA/`permissions.hujson` `"combine"` (`combine policy check`), CAS `update-ref` PR merges, `reftable` default + `migrate-refs`, serve tuning, decoupled `git-maintenance` cron + metrics, shared `apiclient` + `mcp-bridge` alignment, Bash-first `combine repos|issues|prs|reviews` + `combine skills` CLI, and `go-jose/v3` -> `go-jose/v4` `go.mod` cleanup; ready for `#infrastructure` deployment.

### 2. Flow (`#flow`)
- **Released (`v0.10.0` at `079d4e5`, all scoped Slices A, B, C1–C4 complete):** Published multi-arch GHCR (`-tags ui`) image including unified `:8377` VM/Drive `RuntimeDriver` with multi-node affinity/failover (`--nexus-urls`), `.nexus/` / `--nexus-token-file` `nxk_` auth, and dynamic TLS 1.3 mTLS; handed to `#infrastructure` for deployment and end-to-end orchestration testing.

### 3. Hive (`#hive`)
- **Released (`v0.10.0` / `client/v0.6.0` at `6cb9855`, all scoped Slices 1–3 complete):** Removed `aur/` + release AUR job, shipped `hvk_<64-hex>` SHA-256 keys + policy scope intersection, `.hive/` + XDG zero-`argv` discovery, TLS 1.3 `X25519MLKEM768` + dynamic multi-root CA reload, `GET /v1/agents/me/provisioning`, full Bash-first `hive` CLI (`get-provisioning`, `teams`, `roles`, `docs`, `memory`, `tasks`, `agents`, `pool`, `--json`) + `hive skills`, `GET /ui/health` (`267` headless / `200` with `-tags ui`), and the Scope Voidable `0.13.1` SolidJS remote (`workfort:deep-link`); ready for deployment and Scope wiring.

### 4. Adjutant & Nexus Interactive Terminal (`#adjutant`, `#nexus`, `#scope`)
- **All Variants Shipped (`v0.4.1` on GHCR — `#infrastructure` Smoke-Test Prep):** `adjutant-openai:v0.4.1` (Stage 1 OpenAI compaction loop), `adjutant-acp:v0.4.1` (Stage 2 `agy` ACP runner), and `adjutant-claude-cli:v0.4.1` (Passport-free `claude-cli` auth, `docs/deployment.md`) are released on multi-arch GHCR bundling `sharkfin:v0.29.1` + `hive:v0.9.0` (`hive skills` + `get-provisioning` bootstraps, zero `argv` secrets). Next: wire the first live on-cluster smoke-test repo/identity and egress envelope in `#infrastructure`.
- **Untrusted Research Sandboxes:** Host/controller credential proxy outside sandboxes so LLM keys and long-lived cluster tokens never enter ephemeral sandboxes.
- **Interactive Web PTY Terminal (Decision Pending):** Nexus `v0.28.0` `GET /v1/vms/{id}/console` and Scope `pipe_ws` already share the exact standardized binary/resize WebSocket PTY protocol. Remaining work is choosing cluster runtime mode (`vm-enabled: true` vs adding a rootless Podman PTY endpoint) and adding an `admin_only`-gated `xterm.js` console modal in Nexus `scheduler/web` for Stage 2's `agy acp --login`.

### 5. Sharkfin, Voidable & Scope (`#sharkfin`, `#voidable`, `#scope`, `#pylon`)
- **Released in Sharkfin `v0.32.0` (`c4eaeeb` — All 3 Minimal-Config & Admin UI Slices Complete):** Shipped `super_admin` tier (`018_super_admin.sql`, `v0.30.0`), DB `policy_revisions` store (`019_policy_store.sql`, `v0.31.0`, keeping `--policy-file` strictly authoritative with `409` until explicit `POST /api/v1/admin/policy/import` + `sharkfin admin policy`), and **Slice 3 (`v0.32.0`)** dynamic DB settings (`session_ttl`, `presence_timeout`, `alertmanager_channel`), Voidable `<void-tabs>` Settings/Policy/Roles admin UI, and accessible `180px..420px` resizable sidebar + unread-badge ellipsis fix — ready for deployment rollout and CLI upgrade.
- **Voidable (`#voidable`) & Emoji Reactions:** Voidable PR `#146` (`0.14.0`, adding `<void-code>` and `<void-diff>`) merged with release workflow publishing, followed by lockstep `0.14.0` upgrades across Scope/Sharkfin/Flow/Hive and the `0.15.0` ergonomics queue (`<void-compose-input>` `#148` actions slot, `<void-switch>` full-width row, `overlay.ts`/`popover.css` fixes) plus reaction strip + emoji picker (`👍` acks + `sharkfin react` CLI).
- **Shell Generalization:** Coordinate Scope Android/shell `?delay=` + `workfort:update-available` integration and generalize `/ui/health` `version`/`ui_hash` auto-refresh across Pylon and Scope service remotes.

## Cross-Cutting Security & Post-Quantum Readiness

- **Hybrid PQ TLS 1.3 everywhere:** Verify zero sensitive plaintext HTTP endpoints over overlay tunnels, enforce TLS 1.3 with Go 1.27 `X25519MLKEM768` defaults, and verify runtime multi-root CA reload across all services ahead of P-384 CA rollover + **Step B** (service-to-service mTLS enablement).
- **End-to-End "Last 5%" Integration Verification:** Once Flow, Combine, Hive, and Adjutant slices publish multi-arch images, deploy across the cluster, validate the unified `permissions.hujson` policy via each `<svc> policy check`, register services in Pylon/Scope, and exercise the full agent work-item loop end-to-end.

## Post-Launch Platform Capabilities

- **Scale-to-Zero Burst Workers (Nexus, Provider-Agnostic):** Keep baseline services and workloads on local cluster hardware; add optional autoscaling overflow capacity across any cloud provider or external host pool (low-latency regions) that scales strictly to zero when burst container demand subsides.
- **Agent-Assisted Node Fleet Management:** Extend WorkFort's auth/orchestration plane to manage OS updates across enrolled workstations and servers — automating routine package upgrades and dispatching scoped Adjutant agents (via Flow/Hive) to resolve config-file merges (such as `.pacnew` diffs) and verify service health.
