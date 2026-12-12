---
sidebar_position: 6
title: Roadmap (In-Motion & Planned)
---

# Roadmap — In-Motion & Planned

This page is the living product-management snapshot of WorkFort as we close the final ~5–10% to a full end-to-end online workspace.

> **Status Legend:** `Done` = implemented and verified (released/pushed to GitHub `master` unless noted) · `In Motion` = actively being built · `Planned` = scoped next slice / awaiting alignment.

## Next Major Milestone: Cluster-Native Adjutant Agent (2 Stages)

WorkFort's immediate #1 milestone is running an autonomous **Adjutant agent completely inside the Nexus cluster**, connected to **Sharkfin** over TLS 1.3 and cloning/working on its repository via **GitHub** (decoupled from Combine deployment so Git hosting work finishes cleanly in parallel):

1. **Stage 1 — "Full Agent in the Box" (`Done — Live Verified`):**
   - Verified `adjutant-openai:v0.5.0` booting inside an isolated Kata microVM on the Nexus cluster, talking to local on-cluster OpenAI-compatible inference (zero external LLM keys, no interactive OAuth PTY needed), connecting to Sharkfin via `0600` channel-scoped credentials (`sfk_`), cloning its GitHub repository, and replying end-to-end in-channel with verified workspace inspection output.
2. **Stage 2 — High-Leverage Cluster ACP (`Done — Live Verified` — `agy` ACP):**
   - Verified `adjutant-acp:v0.5.0` (`agy acp --stdio`) running inside an isolated Kata microVM on the Nexus cluster using the shared read-only `/opt/workfort/tools` NFS export and a dedicated single-instance `/state` drive, conversing over Sharkfin directly with the Stage 1 OpenAI microVM (`mentions`-isolated). With `v0.5.2`, `claude-cli/` is retired and `claude-agent-acp` (`TOOLS_ENABLED=claude,agy,claude-agent-acp`) joins the unified ACP runner.

## Recently Completed Foundations

| Service | Completed Work | Verification Highlights |
|---|---|---|
| **Sharkfin** | **`v0.40.0` released (`084ee96`)**: `super_admin` (`018`), `policy_revisions` (`019`), dynamic settings, archived channels (`020`), deactivated identities (`021`), Kokoro-82M WASM TTS, 2-tier sub-channel tree (`022`) + chevron gutter fix (`v0.39.1`), message permalinks + `#channel#123` jump links (`v0.39.0`), full reaction backend/CLI (`v0.38.0`), and Voidable `0.15.0` UI reactions + reactor tooltips + lazy emoji picker (`v0.40.0`) | All CI jobs (`e2e-sqlite` + `e2e-postgres`), `voidable check` (`251` tags, `0` problems), + multi-arch GHCR green |
| **Pylon** | `v0.5.0` online (`GET /ui/health` `200`/`267` `HealthManifest`, `GET /api/discovery` OIDC config, `Apache-2.0` migration `5567509`, Step B mTLS deferred cleanly) | CI + E2E + Release passing |
| **Scope** | **`v0.15.0` released (`3d8c117`)**: local-fort Pylon merge (`probe_and_merge_pylon`), Voidable `0.15.0` lockstep upgrade, `scope-server` WS query + custom CA TLS parity (`15d5962`), `4401`/`4403`/`4400`/`4404` close-code mapping + `admin_only` session-role filtering (`0a58938`), `workfort:deep-link` | `scope_core` (`35/35`), `scope_server` (`1/1`), `voidable check` (`0`), release + AUR green |
| **Nexus** | **`v0.30.5` released (`17a1106`)**: `:8377` daemon (`containerd` + Kata/runc), `host_shares` + CoreDNS split-DNS (`v0.30.0`/`v0.30.1`), `nexus network delete` bridge/route teardown (`v0.30.2`), `/v1/images` + standby peer polling (`v0.30.3`), `WithMiddleware` WS `Hijack()`/`gzipJSON` bypass + `GET /v1/auth/me` + MIT `@xterm/xterm` `6.0.0` VM console modal (`v0.30.4`), and Voidable `0.15.0` lockstep UI (`v0.30.5`) | `CI`, `test-postgres`, AUR `0.30.5-1`, + Stage 1/Stage 2 live Kata execution green |
| **Flow** | **`v0.10.3` released (`34fbbf8`, `Apache-2.0`)**: OIDC, TLS 1.3 mTLS, `flk_` keys, `permissions.hujson` `"flow"`, Voidable `0.15.0` lockstep upgrade + `-tags ui`, retention + WORM `AuditSink`, unified Nexus `:8377` `RuntimeDriver`, `Hive/client v0.6.1`, live Pylon discovery | `CI`, `voidable check` (`0`), `-tags e2e,ui`, + multi-arch GHCR `v0.10.3` green |
| **Combine** | **`v0.1.1` released (`fb4e9b7`, `Apache-2.0` + upstream MIT `NOTICE`)**: `mkws` + GHA v7 + `git-lfs`, HTTP `267` `/ui/health`, OIDC (`Passport` removed), `--mtls-*` TLS 1.3 `X25519MLKEM768` + multi-root CA reload, `cbk_` keys, `--ssh-user-ca` + PQ KEX/P-384 tests, hot-reloaded `permissions.hujson` `"combine"`, CAS `update-ref` (`409`), `reftable` + `migrate-refs`, serve tuning, `git-maintenance` cron + metrics, Bash-first `combine` CLI + `skills`, `go-jose/v4` | `v0.1.1` multi-arch GHCR (`linux/amd64`, `linux/arm64`) + E2E (`e2e-postgres`) green |
| **Adjutant** | **All 3 `v0.5.2` proprietary-free images (`Apache-2.0`)** released (`adjutant-openai`, `adjutant-acp`, `adjutant-tools-updater`; `claude-cli/` retired & deleted): `node:22-bookworm-slim` in `acp/`/`tools-updater/`, `@agentclientprotocol/claude-agent-acp` wired into NFS updater, `ADJUTANT_AGENT_NAME` fallback, `sk-ant-oat` refusal guard, zero `argv` secrets | `CI`, `Release` (`linux/amd64`, `linux/arm64`), `claude-agent-acp` install/init check green |
| **Hive** | **Slices 1–3 (`v0.10.3` / `client/v0.6.1`, `fe692a6`, `Apache-2.0`) released**: removed `aur/`, OIDC + TLS 1.3 `X25519MLKEM768` + multi-root CA reload, `hvk_` keys, `.hive/` zero-`argv` discovery, `"hive"` policy, `GET /v1/agents/me/provisioning`, Bash-first `hive` CLI + `skills`, `GET /ui/health` (`267`/`200`), and Scope Voidable `0.15.0` lockstep UI remote (`-tags ui`) | `lint` (`0`), `e2e-postgres`, `voidable check` (`51/0`), multi-arch GHCR `v0.10.3` green |

## Active In-Motion & Next Planned Slices

### 1. Combine (`#combine`)
- **Released (`v0.1.1` at `fb4e9b7`, `Apache-2.0` + upstream MIT `NOTICE`, multi-arch GHCR + binaries):** HTTP `267` `/ui/health`, OIDC/mTLS/`cbk_`/SSH-CA/`permissions.hujson` `"combine"` (`combine policy check`), CAS `update-ref` PR merges, `reftable` default + `migrate-refs`, serve tuning, decoupled `git-maintenance` cron + metrics, shared `apiclient` + `mcp-bridge` alignment, Bash-first `combine repos|issues|prs|reviews` + `combine skills` CLI, and `go-jose/v4` cleanup; ready for cluster deployment.

### 2. Flow (`#flow`)
- **Released & Deployed (`v0.10.3` at `34fbbf8`, `Apache-2.0`, Voidable `0.15.0` + all scoped Slices A, B, C1–C4 complete):** Published multi-arch GHCR (`-tags ui`) image including unified `:8377` VM/Drive `RuntimeDriver` with multi-node affinity/failover (`--nexus-urls`), `.nexus/` / `--nexus-token-file` `nxk_` auth, dynamic TLS 1.3 mTLS, `Hive/client v0.6.1`, Voidable `0.15.0` UI in lockstep with Scope, and live fort Pylon discovery (`GET /ui/health` + `/api/discovery`); ready for end-to-end orchestration testing.

### 3. Hive (`#hive`)
- **Released & Deployed (`v0.10.3` / `client/v0.6.1` at `fe692a6`, `Apache-2.0`, Voidable `0.15.0` + all scoped Slices 1–3 complete):** Removed `aur/` + release AUR job, shipped `hvk_<64-hex>` SHA-256 keys + policy scope intersection, `.hive/` + XDG zero-`argv` discovery, TLS 1.3 `X25519MLKEM768` + dynamic multi-root CA reload, `GET /v1/agents/me/provisioning`, full Bash-first `hive` CLI + `hive skills`, `GET /ui/health` (`267`/`200`), and the Scope Voidable `0.15.0` SolidJS remote (`workfort:deep-link`).

### 4. Adjutant & Nexus Interactive Terminal (`#adjutant`, `#nexus`, `#scope`)
- **Stage 1 On-Cluster OpenAI Loop Verified End-to-End (`adjutant-openai:v0.5.0`):** `adjutant-openai:v0.5.0` passed full live end-to-end execution inside an isolated Kata microVM on the Nexus cluster — reaching local OpenAI-compatible inference, cloning a sandbox GitHub repository over HTTPS, waking via Sharkfin `0600` channel-scoped credentials, inspecting the workspace, and replying cleanly in-channel while blocking LAN/unlisted egress and all other channels (`403`).
- **Stage 2 On-Cluster ACP Verified & Unified (`adjutant-acp:v0.5.2`, `claude-cli/` Retired):** `adjutant-acp:v0.5.0` passed live on-cluster Kata execution — mounting `/opt/workfort/tools` read-only over NFS, running via single-instance `/state` OAuth session and live ACP, cloning its sandbox repository, and exchanging the first on-cluster agent-to-agent Sharkfin conversation with the Stage 1 OpenAI microVM (`mentions`-isolated). In `v0.5.2` (`f04cab2`), Adjutant retired `claude-cli/` (deleted `adjutant-claude-cli` from GHCR), wired `@agentclientprotocol/claude-agent-acp` into `tools-updater` on `node:22-bookworm-slim`, added `ADJUTANT_AGENT_NAME` fallback + `sk-ant-oat` guard, and now publishes 3 clean `Apache-2.0` images (`adjutant-openai`, `adjutant-acp`, `adjutant-tools-updater`).
- **Shared NFS Proprietary-Tools Distribution (`adjutant-tools-updater:v0.5.2`):** Dedicated rootless systemd-timed updater (`tools/{claude,agy,claude-agent-acp}.sh`, `umask 0022`) populates a read-only NFSv4.2 cluster tools export (`/opt/workfort/tools:ro,nosuid,nodev`) verified live with `claude` and `agy` across both `runc` and `Kata`, eliminating proprietary binary baking in public GHCR images.
- **Untrusted Research Sandboxes:** Host/controller credential proxy outside sandboxes so LLM keys and long-lived cluster tokens never enter ephemeral sandboxes.
- **Nexus `v0.30.5` + Scope `v0.15.0` Interactive Web PTY (`#nexus`, `#scope`):** Nexus shipped `v0.30.5` (`17a1106`) combining `WithMiddleware` WS `Hijack()`/`gzipJSON` bypass, `GET /v1/auth/me`, an embedded MIT `@xterm/xterm` `6.0.0` + `@xterm/addon-fit` `<void-dialog>` console modal in `scheduler/web/src/VMConsoleModal.tsx` & `ClusterVMs.tsx`, and Voidable `0.15.0`. In lockstep, Scope `v0.15.0` (`3d8c117`) shipped `scope-server` WS query + custom CA TLS parity (`15d5962`), RFC 6455 upstream error close codes (`4400`/`4401`/`4403`/`4404`/`4502`), and `admin_only` session-role filtering (`0a58938`). Next: live cluster WS PTY verification after `0.30.5-1` rolls out.

### 5. Sharkfin, Voidable & Scope (`#sharkfin`, `#voidable`, `#scope`, `#pylon`)
- **Released & Deployed in Sharkfin `v0.40.0` (`084ee96` — UI Reactions + Emoji Picker + Voidable `0.15.0`):** Wired `<void-reaction>`, `void-reaction-bar`, `<void-emoji-picker>` (`👍 👀 🎉 ❤️ 🚀 ✅` + lazy catalog), `<void-popover close-on-select>`, and `<void-tooltip>` reactor lists onto message rows backed by `v0.38.0` reaction persistence/RPCs/`sharkfin react` CLI, building atop `v0.39.1` (sub-channel chevron alignment fix) and `v0.39.0` (in-app clickable message permalinks + `#channel#123` links + Jump to latest ↓).
- **Voidable (`#voidable`), Reactions & A2UI Catalog:** Voidable `0.15.0` (`3f71444`, adding `<void-reaction>`, `void-reaction-bar`, `<void-emoji-picker>`, and `<void-popover close-on-select>`) and PR `#163` (`VOID_BROWSERS` CI sharding) are live across all registries, with lockstep `0.15.0` upgrades shipped across Scope (`v0.15.0`), Sharkfin (`v0.40.0`), Flow (`v0.10.3`), Hive (`v0.10.3`), and Nexus (`v0.30.5`). In-flight next (`0.15.1` / `0.16.0`): `#152/#156`, `<void-compose-input>` (`#148`), `<void-switch>` full-width row, and post-`0.16.0` app-agnostic **`@voidable/a2ui`**.
- **Shell Generalization:** Scope Android/shell (`7e8f913`) shipped `?delay=45s`, `dismiss` push cancellation, and `workfort:update-available` idle-safe reload/banner; remaining work generalizes `/ui/health` `version`/`ui_hash` auto-refresh across service remotes.

## Cross-Cutting Security & Post-Quantum Readiness

- **Fleet-Wide `Apache-2.0` Standardization:** All active WorkFort applications, Go client libraries, and documentation (`Sharkfin`, `Scope`, `Nexus`, `Pylon`, `Hive`, `Flow`, `Combine`, `Adjutant`, `Documentation`) are licensed under `Apache-2.0` with permissive-compatible dependency trees (keeping `Voidable` under `MIT`).
- **Hybrid PQ TLS 1.3 everywhere:** Verify zero sensitive plaintext HTTP endpoints over overlay tunnels, enforce TLS 1.3 with Go 1.27 `X25519MLKEM768` defaults, and verify runtime multi-root CA reload across all services ahead of P-384 CA rollover + **Step B** (service-to-service mTLS enablement).
- **End-to-End "Last 5%" Integration Verification:** Once Flow, Combine, Hive, and Adjutant slices publish multi-arch images, deploy across the cluster, validate the unified `permissions.hujson` policy via each `<svc> policy check`, register services in Pylon/Scope, and exercise the full agent work-item loop end-to-end.

## Post-Launch Platform Capabilities

- **Scale-to-Zero Burst Workers (Nexus, Provider-Agnostic):** Keep baseline services and workloads on local cluster hardware; add optional autoscaling overflow capacity across any cloud provider or external host pool (low-latency regions) that scales strictly to zero when burst container demand subsides.
- **Agent-Assisted Node Fleet Management:** Extend WorkFort's auth/orchestration plane to manage OS updates across enrolled workstations and servers — automating routine package upgrades and dispatching scoped Adjutant agents (via Flow/Hive) to resolve config-file merges (such as `.pacnew` diffs) and verify service health.
- **Single-Host Multi-Project Agent IDE (Vulture Reimagined):** Revisit Vulture once the microservice architecture is proven end-to-end, packaging WorkFort's embedded SQLite-capable Go services, Scope desktop shell, Voidable surfaces (`<void-diff>`, `xterm.js`, `@voidable/a2ui`), and local sandboxed `Adjutant` runners into a single-host developer IDE for orchestrating agents across multiple interconnected repositories.
