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
   - Verified `adjutant-acp:v0.5.0` (`agy acp --stdio`) running inside an isolated Kata microVM on the Nexus cluster using the shared read-only `/opt/workfort/tools` NFS export and a dedicated single-instance `/state` drive, conversing over Sharkfin directly with the Stage 1 OpenAI microVM (`mentions`-isolated). Remaining ACP follow-up: `claude` ACP + in-browser PTY login modal.

## Recently Completed Foundations

| Service | Completed Work | Verification Highlights |
|---|---|---|
| **Sharkfin** | **`v0.39.0` released (`d342f69`)**: `super_admin` tier (`018`), DB `policy_revisions` (`019`), dynamic settings, archived channels (`020`), deactivated identities (`021`), self-hosted `Apache-2.0` Kokoro-82M WASM neural TTS (`us_gold.json` + silence polish), 2-tier sub-channel tree (`022`), Voidable `0.14.0` UI (`v0.37.0`), emoji reaction backend/REST/WS/MCP/`@workfort/sharkfin-client` `v0.9.0`/`sharkfin react` CLI + `[id=<id>]` watcher IDs (`v0.38.0`), and in-app message permalinks + `#channel#123` shorthand links + Jump-to-latest (`v0.39.0`) | All CI jobs (`e2e-sqlite` + `e2e-postgres`), `209/209` UI tests, `voidable check` (`241` tags, `0` problems), + multi-arch GHCR green |
| **Pylon** | `v0.5.0` online (`GET /ui/health` `200`/`267` `HealthManifest`, `GET /api/discovery` OIDC config, `Apache-2.0` migration `5567509`, Step B mTLS deferred cleanly) | CI + E2E + Release passing |
| **Scope** | Local-fort Pylon discovery merge (`probe_and_merge_pylon`), Voidable `0.14.0` lockstep upgrade (`f38abd6`), `workfort:deep-link` dispatch, WS PTY proxy (`pipe_ws`) | Cargo (`31/31`) + `voidable check` (`0`) + web builds passing |
| **Nexus** | **`v0.30.2` released (`5e6fc3c`)**: unified `:8377` daemon with `vm-enabled: true` (`containerd` + Kata/runc), shared peer-token RPC auth, operator-allowlisted `:ro,nosuid,nodev` `host_shares` (`auto_attach` CA bundle + `/opt/workfort/tools`, `v0.30.0`), boot-safe CoreDNS split-DNS forwarding (`v0.30.1`), and idempotent `nexus network delete` host bridge/route/IPAM/DNS teardown (`v0.30.2`) | `CI`, `test-postgres`, AUR `0.30.2-1`, create/delete/recreate-CIDR + Stage 1/Stage 2 live Kata execution green |
| **Flow** | **`v0.10.2` released (`b58d291`, `Apache-2.0`)**: OIDC, TLS 1.3 mTLS, `flk_` keys, `permissions.hujson` `"flow"`, Voidable `0.14.0` lockstep upgrade + `-tags ui`, retention pruning + WORM `AuditSink`, unified Nexus `:8377` multi-node VM/Drive `RuntimeDriver`, and `Hive/client v0.6.1` (`Apache-2.0`) | `CI`, `voidable check` (`0`), E2E, + multi-arch GHCR `v0.10.2` green |
| **Combine** | **`v0.1.1` released (`fb4e9b7`, `Apache-2.0` + upstream MIT `NOTICE`)**: `mkws` + GHA v7 + `git-lfs`, HTTP `267` `/ui/health`, OIDC (`Passport` removed), `--mtls-*` TLS 1.3 `X25519MLKEM768` + multi-root CA reload, `cbk_` keys, `--ssh-user-ca` + PQ KEX/P-384 tests, hot-reloaded `permissions.hujson` `"combine"`, CAS `update-ref` (`409`), `reftable` + `migrate-refs`, serve tuning, `git-maintenance` cron + metrics, Bash-first `combine` CLI + `skills`, `go-jose/v4` | `v0.1.1` multi-arch GHCR (`linux/amd64`, `linux/arm64`) + E2E (`e2e-postgres`) green |
| **Adjutant** | **All 4 `v0.5.0` proprietary-free images (`Apache-2.0`)** released (`adjutant-openai`, `adjutant-acp`, `adjutant-claude-cli`, `adjutant-tools-updater`): standardized `debian:bookworm-slim` (`glibc`), legacy baked `claude-cli` GHCR tags deleted, `/opt/workfort/tools/bin` on `PATH`, bundling `sharkfin:v0.33.0` & `hive:v0.10.1`, `--tlsv1.3` mTLS, 10×2s DNS retry, zero `argv` secrets; `adjutant-tools-updater:v0.5.0` manages `claude update` + atomic `agy` symlinks (`umask 0022`) | `sh -n`/`shellcheck`/`actionlint`, `go vet`/`-race`, `test_entrypoint.sh`, `test_tools_updater.sh`, GHA CI & Release (`linux/amd64`, `linux/arm64`) green |
| **Hive** | **Slices 1–3 (`v0.10.2` / `client/v0.6.1`, `ee2c375`, `Apache-2.0`) released**: removed `aur/`, OIDC + TLS 1.3 `X25519MLKEM768` + multi-root CA reload, `hvk_` keys, `.hive/` zero-`argv` discovery, `"hive"` policy, `GET /v1/agents/me/provisioning`, Bash-first `hive` CLI + `skills`, `GET /ui/health` (`267`/`200`), and Scope Voidable `0.14.0` lockstep UI remote (`-tags ui`) | `lint` (`0`), `e2e-postgres`, `voidable check` (`0`), multi-arch GHCR `v0.10.2` green |

## Active In-Motion & Next Planned Slices

### 1. Combine (`#combine`)
- **Released (`v0.1.1` at `fb4e9b7`, `Apache-2.0` + upstream MIT `NOTICE`, multi-arch GHCR + binaries):** HTTP `267` `/ui/health`, OIDC/mTLS/`cbk_`/SSH-CA/`permissions.hujson` `"combine"` (`combine policy check`), CAS `update-ref` PR merges, `reftable` default + `migrate-refs`, serve tuning, decoupled `git-maintenance` cron + metrics, shared `apiclient` + `mcp-bridge` alignment, Bash-first `combine repos|issues|prs|reviews` + `combine skills` CLI, and `go-jose/v4` cleanup; ready for cluster deployment.

### 2. Flow (`#flow`)
- **Released & Fort-Discoverable (`v0.10.2` at `b58d291`, `Apache-2.0`, Voidable `0.14.0` + all scoped Slices A, B, C1–C4 complete):** Published multi-arch GHCR (`-tags ui`) image including unified `:8377` VM/Drive `RuntimeDriver` with multi-node affinity/failover (`--nexus-urls`), `.nexus/` / `--nexus-token-file` `nxk_` auth, dynamic TLS 1.3 mTLS, `Hive/client v0.6.1`, Voidable `0.14.0` UI in lockstep with Scope, and live fort Pylon discovery (`GET /ui/health` + `/api/discovery`); ready for end-to-end orchestration testing.

### 3. Hive (`#hive`)
- **Released (`v0.10.2` / `client/v0.6.1` at `ee2c375`, `Apache-2.0`, Voidable `0.14.0` + all scoped Slices 1–3 complete):** Removed `aur/` + release AUR job, shipped `hvk_<64-hex>` SHA-256 keys + policy scope intersection, `.hive/` + XDG zero-`argv` discovery, TLS 1.3 `X25519MLKEM768` + dynamic multi-root CA reload, `GET /v1/agents/me/provisioning`, full Bash-first `hive` CLI + `hive skills`, `GET /ui/health` (`267`/`200`), and the Scope Voidable `0.14.0` SolidJS remote (`workfort:deep-link`).

### 4. Adjutant & Nexus Interactive Terminal (`#adjutant`, `#nexus`, `#scope`)
- **Stage 1 On-Cluster OpenAI Loop Verified End-to-End (`adjutant-openai:v0.5.0`):** `adjutant-openai:v0.5.0` passed full live end-to-end execution inside an isolated Kata microVM on the Nexus cluster — reaching local OpenAI-compatible inference, cloning a sandbox GitHub repository over HTTPS, waking via Sharkfin `0600` channel-scoped credentials, inspecting the workspace, and replying cleanly in-channel while blocking LAN/unlisted egress and all other channels (`403`).
- **Stage 2 On-Cluster ACP Verified End-to-End (`adjutant-acp:v0.5.0`):** `adjutant-acp:v0.5.0` passed live on-cluster Kata execution — mounting `/opt/workfort/tools` read-only over NFS, running via single-instance `/state` OAuth session and live ACP, cloning its sandbox repository, and exchanging the first on-cluster agent-to-agent Sharkfin conversation with the Stage 1 OpenAI microVM (`mentions`-isolated). All 4 `v0.5.0` images (`adjutant-openai`, `adjutant-acp`, `adjutant-claude-cli`, `adjutant-tools-updater`) remain proprietary-free on `debian:bookworm-slim` (`Apache-2.0`); next: `claude` ACP + browser PTY login modal.
- **Shared NFS Proprietary-Tools Distribution (`adjutant-tools-updater:v0.5.0` — Live on Cluster):** Dedicated rootless systemd-timed updater (`tools/<tool>.sh`, `umask 0022`) populates a read-only NFSv4.2 cluster tools export (`/opt/workfort/tools:ro,nosuid,nodev`) verified live with `claude` and `agy` across both `runc` and `Kata`, eliminating proprietary binary baking in public GHCR images.
- **Untrusted Research Sandboxes:** Host/controller credential proxy outside sandboxes so LLM keys and long-lived cluster tokens never enter ephemeral sandboxes.
- **Nexus `v0.30.2` Live & Interactive Web PTY (`#nexus`, `#scope`):** `v0.30.2` (`5e6fc3c`) resolved `nexus network delete` host bridge/route/IPAM/CoreDNS teardown and completed create/delete/recreate-CIDR verification atop `v0.30.0`/`v0.30.1` (`host_shares`, `auto_attach` CA bundle, CoreDNS split-DNS, `runc` + `Kata` sandboxes). Next: wiring an `admin_only`-gated `xterm.js` console modal onto `GET /v1/vms/{id}/console` + Scope `pipe_ws` for Stage 2's interactive `agy acp --login`.

### 5. Sharkfin, Voidable & Scope (`#sharkfin`, `#voidable`, `#scope`, `#pylon`)
- **Released in Sharkfin `v0.39.0` (`d342f69` — Message Permalinks + Reactions Backend/CLI):** `v0.39.0` shipped in-app click-to-jump message permalinks (`workfort:deep-link` / `/forts/<fort>/chat` preservation via `history.replaceState`), `#channel#123` / `#channel/123` shorthand links, and anchored history browsing with **Jump to latest ↓** — building right atop `v0.38.0` (reaction DB/REST/WS/MCP/`@workfort/sharkfin-client` `v0.9.0`/`sharkfin react` CLI + `[id=<id>]` watcher IDs), `v0.37.0` (Voidable `0.14.0` lockstep), `v0.36.2` (`us_gold.json` Kokoro TTS polish + mobile-green Send), `v0.36.0` (2-tier sub-channel tree), `v0.35.0` (`Apache-2.0` Kokoro-82M WASM TTS), and `v0.34.0` (archived channels + deactivated `@` autocomplete). Next: UI reaction pills/picker once Voidable `0.15.0` publishes.
- **Voidable (`#voidable`), Reactions & A2UI Catalog:** Voidable `0.14.0` (`<void-code>`, `<void-diff>`) is live across registries with lockstep upgrades deployed on Scope (`f38abd6`), Sharkfin (`v0.39.0`), Flow (`v0.10.2`), and Hive (`v0.10.2`). PR `#162` is in CI to fast-track **`0.15.0`** (`<void-reaction>`, CSS `void-reaction-bar`, inline `<void-emoji-picker>`, `<void-popover close-on-select>`, `overlay.ts`/`popover.css` polish), followed by `0.16.0` (`<void-compose-input>` `#148`, `<void-switch>` full-width row, and app-agnostic **`@voidable/a2ui`**).
- **Shell Generalization:** Scope Android/shell (`7e8f913`) shipped `?delay=45s`, `dismiss` push cancellation, and `workfort:update-available` idle-safe reload/banner; remaining work generalizes `/ui/health` `version`/`ui_hash` auto-refresh across service remotes.

## Cross-Cutting Security & Post-Quantum Readiness

- **Fleet-Wide `Apache-2.0` Standardization:** All active WorkFort applications, Go client libraries, and documentation (`Sharkfin`, `Scope`, `Nexus`, `Pylon`, `Hive`, `Flow`, `Combine`, `Adjutant`, `Documentation`) are licensed under `Apache-2.0` with permissive-compatible dependency trees (keeping `Voidable` under `MIT`).
- **Hybrid PQ TLS 1.3 everywhere:** Verify zero sensitive plaintext HTTP endpoints over overlay tunnels, enforce TLS 1.3 with Go 1.27 `X25519MLKEM768` defaults, and verify runtime multi-root CA reload across all services ahead of P-384 CA rollover + **Step B** (service-to-service mTLS enablement).
- **End-to-End "Last 5%" Integration Verification:** Once Flow, Combine, Hive, and Adjutant slices publish multi-arch images, deploy across the cluster, validate the unified `permissions.hujson` policy via each `<svc> policy check`, register services in Pylon/Scope, and exercise the full agent work-item loop end-to-end.

## Post-Launch Platform Capabilities

- **Scale-to-Zero Burst Workers (Nexus, Provider-Agnostic):** Keep baseline services and workloads on local cluster hardware; add optional autoscaling overflow capacity across any cloud provider or external host pool (low-latency regions) that scales strictly to zero when burst container demand subsides.
- **Agent-Assisted Node Fleet Management:** Extend WorkFort's auth/orchestration plane to manage OS updates across enrolled workstations and servers — automating routine package upgrades and dispatching scoped Adjutant agents (via Flow/Hive) to resolve config-file merges (such as `.pacnew` diffs) and verify service health.
- **Single-Host Multi-Project Agent IDE (Vulture Reimagined):** Revisit Vulture once the microservice architecture is proven end-to-end, packaging WorkFort's embedded SQLite-capable Go services, Scope desktop shell, Voidable surfaces (`<void-diff>`, `xterm.js`, `@voidable/a2ui`), and local sandboxed `Adjutant` runners into a single-host developer IDE for orchestrating agents across multiple interconnected repositories.
