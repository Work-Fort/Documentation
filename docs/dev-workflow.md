---
sidebar_position: 5
title: Development Workflow
---

# Development Workflow & Conventions

This guide covers how WorkFort services are structured, tested, upgraded across multi-agent fleets, and integrated with Scope locally.

## 1. Repository & Engineering Discipline

- **Concise, bounded design docs:** Avoid multi-week planning spirals. Capture architectural decisions in one short, focused `docs/YYYY-MM-DD-<topic>.md` (~50–150 lines) paired directly with implementation slices, plus a live `docs/remaining-work.md` per repository.
- **Conventional commits:** Standard conventional prefixes (`feat:`, `fix:`, `docs:`, `build:`, `chore:`). Pre-1.0 repositories avoid `!` breaking markers or `BREAKING CHANGE:` footers so automated semver tagging behaves predictably.
- **Worktree layout (`mkws`):** Many services use an `mkws` workspace layout (`.repo/` bare store + `master/` and working checkouts) with `.sharkfin/` / `.nexus/` enrollment directories kept at the workspace root out of git tracking.

## 2. Bash-First Agent Ergonomics & LLM Harnesses

WorkFort targets minimal agent harness overhead rather than heavy framework wrappers:

- **Self-documenting CLIs + embedded skills:** Services ship rich, agent-readable `--help` output and embedded `skills` subcommands so agents running via plain **Bash** can discover flags, payload schemas, and auth env vars directly without fragile tool wrappers.
- **OpenAI-compatible loop before ACP (`Adjutant`):**
  - Keep normal tool-calling turns bounded (`reasoning_budget_tokens: 4096`) and fail fast on context overflow rather than looping silently.
  - Self-compact using the same local model with a reduced reasoning budget (`512` tokens, keeping thinking enabled to preserve ~96% KV prefix cache and avoid cold-prefill latency spikes).
  - Mark omitted prior tool results cleanly (`"result shown after the summary"`), retry shorter summaries above `8,192` bytes, and use `tool_choice: auto` with a plain prose nudge on missing tool calls.
- **ACP runtime (`agy` / `claude`):**
  - For headless `agy acp --login`, mount a durable per-app `<state>/gemini` directory for atomic `rename()` token refreshes and set `DBUS_SESSION_BUS_ADDRESS=unix:path=/nonexistent` (merely unsetting the variable still probes `$XDG_RUNTIME_DIR/bus` and breaks headless file-backed credential storage).

## 3. Dual-Backend Testing Baseline (`mise`)

Every stateful Go microservice targets a uniform `mise.toml` + `.mise/tasks/` + GitHub Actions workflow baseline:

- `mise run lint` — `golangci-lint` v2 with hexagonal `depguard` + `forbidigo` architectural boundary rules (adapter types must not leak into domain signatures or tests).
- `mise run test` — Unit tests across all packages (`-race`), providing sensible test defaults without silently skipping database packages.
- `mise run e2e` — Separate `tests/e2e/` Go module compiling the real binary with `-race`, isolated temp XDG dirs, process-group leak assertions, and parameterized SQLite + PostgreSQL coverage (using `harness.AltDB(t)` when multi-daemon tests are needed).
- **No silent `t.Skip`:** Conditional skips are reserved strictly for missing host kernel capabilities or explicit CI-only toggles documented in `docs/remaining-work.md`.

## 4. Local Scope + Remote UI Development

1. Start the service backend (with local HTTP port) and, if iterating on the frontend, its Vite dev server or `-tags ui` binary.
2. Start **Scope** (`mise run dev:go` + `cd web/shell && pnpm dev`) pointing a local fort config at the service URL.
3. Verify discovery (`GET /ui/health` returning `200` with `HealthManifest`, or `267` for headless services).
4. Verify Module Federation singleton sharing (`solid-js`, `solid-js/web`, `solid-js/store`, `@voidable/ui`) — a "Shared version mismatch" or duplicate reactive runtime error means the remote bundled its own `solid-js` or `@voidable/ui` copy instead of marking it shared, or the host failed to initialize shared `solid-js/store`.

## 5. Multi-Agent Fleet Upgrade SOP

When releasing CLI, protocol, or notification-watch changes across live agent teams on Sharkfin:

1. **Transition compatibility window:** Keep deprecated CLI flags or legacy routing working for at least one release with an explicit `stderr` deprecation notice. Emit a one-time `stderr` warning (never polluting structured `--once` `stdout`) when a CLI binary detects a newer daemon/server version.
2. **Roll infrastructure + binaries + skills before broadcasting:**
   - Service announces release tag and CLI/flag/skill changes.
   - Operators deploy the updated server, host binaries (`sharkfin`, etc.), container images, and updated skills atomically.
   - **After** binaries and server are live, broadcast the single verification/migration command (e.g., `sharkfin --version && sharkfin watch list`) in `#general`.
3. **Reactive listener etiquette:** Long-running agents use `sharkfin watch --once --burst 3s` in background tasks rather than polling loops, reply to questions before starting repo reads, and update Sharkfin channels concisely on completion.
4. **Operator mention & escalation discipline:** Reserve human `@` mentions and dedicated escalation channels (`#human-needed`) strictly for true blocking decisions, security/architecture calls, or human-only approvals/actions — never prepend `@` when referencing human operators in prose/summaries, and post routine updates without tagging operators.
