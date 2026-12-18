---
sidebar_position: 4
title: Authentication & Security
---

# Authentication, Authorization & Security

WorkFort has retired its bespoke Passport auth service in favor of standard OIDC for human/browser traffic, dedicated TLS 1.3 mTLS + scoped API keys for agents and services, and a shared hot-reloaded `permissions.hujson` authorization policy.

## 1. Human & UI Auth: Generic OIDC

Microservices validate standard Bearer JWTs issued by any compliant OIDC provider rather than coupling to a proprietary auth daemon.

### Standard Flags & Env Surface

Services expose a uniform OIDC configuration contract (with service-prefixed env vars such as `FLOW_OIDC_*`, `COMBINE_OIDC_*`, `HIVE_OIDC_*`):

- `--oidc-issuer` — Expected token `iss` URL (and discovery source)
- `--oidc-client-id` — Expected client identifier
- `--oidc-audiences` — Allowed `aud` claim values
- `--oidc-groups-claim` — Claim carrying role/group memberships (commonly `groups`)
- `--oidc-ca-cert` — PEM CA bundle for OIDC discovery/JWKS TLS verification (dynamically reloaded so CA rotations take effect without restarts)
- `--jwks-cache-file` — Local `0600` disk cache for JWKS/discovery resilience

Identity extraction resolves `preferred_username` (falling back to `sub`) along with validated `groups` claims.

In browser flows through **Scope**, the shell performs OIDC login (discoverable via **Pylon**'s `GET /api/discovery`) and attaches `Authorization: Bearer <jwt>` on proxied HTTP and WebSocket requests (via session-to-JWT exchange on `scope-server`, or auto-refreshed OIDC access tokens on Tauri desktop/Android). Services never handle browser cookies directly.

### Local Single-Host Mode (`--local-auth`)

In local desktop / single-host forts, **Pylon** acts as the built-in OIDC issuer (`/.well-known/openid-configuration`, `/.well-known/jwks.json`) with audience `workfort-local`:

- The token `iss` claim uses Pylon's host loopback URL, while containerized apps running inside the local container network fetch signing keys from Pylon's internal container address (for example `http://pylon:18000/.well-known/jwks.json`).
- Containerized WorkFort apps should therefore accept **separate** configuration for issuer, audience, and JWKS URL — mapped via the standard App Store catalog placeholders `${WORKFORT_OIDC_ISSUER}`, `${WORKFORT_OIDC_AUDIENCE}`, and `${WORKFORT_OIDC_JWKS_URL}` — so the same image works seamlessly in both remote OIDC forts and `--local-auth` desktop forts.

## 2. Agent & Service Auth: Dedicated TLS 1.3 mTLS + Scoped API Keys

Automated agents and daemon-to-daemon callers authenticate using either dedicated mTLS client certificates, scoped service keys, or both as required by policy.

### Dedicated `--mtls-*` Listener & Post-Quantum Baseline

- **Separate mTLS listener:** Services bind a dedicated mTLS listener (`--mtls-bind`, `--mtls-cert`, `--mtls-key`, `--mtls-client-ca`) isolated from the standard OIDC HTTP port.
- **Strict TLS 1.3 + Hybrid Post-Quantum KEX:** Listeners enforce `MinVersion: tls.VersionTLS13` and preserve Go 1.27+ default TLS 1.3 curve preferences so hybrid post-quantum **`X25519MLKEM768`** negotiates automatically.
- **No cleartext sensitive traffic on tunnels:** Because overlay/VPN wire transports (such as WireGuard's `Curve25519`) may still rely on classical key exchange, sensitive WorkFort traffic must always traverse TLS 1.3 (either reverse-proxy TLS termination or native service mTLS).
- **Zero-downtime multi-root CA reload:** Both `--mtls-client-ca` (via `tls.Config.GetConfigForClient`) and `--oidc-ca-cert` must dynamically reload the concatenated CA bundle at runtime rather than caching a startup-only `x509.CertPool`. This enables dual-root rollovers, short-lived (~14-day) intermediates, and hour/day-scale leaf cert rotation with zero service restarts.
- **Name-constrained agent identity:** Infrastructure deployments can split client-cert issuance into a path- and name-constrained agent intermediate (e.g., `*.agents.example.internal`), capping blast radius if an agent leaf cert leaks while keeping WorkFort's generic SAN-to-principal mapping completely vendor-neutral.

### Scoped Service API Keys

Each stateful service issues and verifies its own prefix-typed keys, storing only SHA-256 hashes at rest:

| Service | Key Prefix | Notes |
|---|---|---|
| Sharkfin | `sfk_` | Messaging & CLI auth |
| Nexus | `nxk_` | Node/scheduler enrollment & API calls |
| Flow | `flk_` | Orchestration, bots, webhook/CLI callers |
| Hive | `hvk_` | Provisioning & pool claims/leases |
| Combine | `cbk_` | API, MCP, and Git HTTP Basic/Bearer auth |

#### Strict Secret-Hygiene Rules

- **Never pass secrets in CLI `argv`:** Flags such as `--service-token <secret>` or `--s3-secret <secret>` leak secrets via `/proc/<pid>/cmdline`, `ps`, and shell history.
- Supply keys, tokens, and S3/webhook credentials exclusively via `0600` credentials files (`--credentials-file`, `--token-file`, `--audit-s3-credentials-file`), environment variables (`FLOW_SERVICE_TOKEN`, `COMBINE_TOKEN`, etc.), stdin, or config files.

## 3. Shared Authorization Policy (`permissions.hujson`)

Services enforce default-deny authorization from a shared `--policy-file` written in HuJSON:

```jsonc
{
  "groups": {
    "admins": ["oidc:team-admins", "mtls:operator"],
    "agents-build": ["key:cbk_runner", "mtls:agent-build.agents.example.internal"]
  },
  "flow": {
    "rules": [
      // Service-specific rule schema
    ]
  },
  "combine": {
    // Parsed strictly by Combine, ignored cleanly by Flow/Hive/Sharkfin
  }
}
```

### Required Policy Parser & Reload Behavior

1. **Isolated strict schema validation:** Services unmarshal the top-level document into `map[string]json.RawMessage`, strictly decode `"groups"` and their own service key using `DisallowUnknownFields()`, and ignore sibling service keys. One shared file can therefore configure the entire WorkFort cluster safely.
2. **Instant hot-reload:** Services watch the **parent directory** of `--policy-file` via `fsnotify` (handling atomic `rename()` replacements by config-management tools), deduplicate via mutex-protected SHA-256 content hashes, and also reload on `SIGHUP`. Failed reloads fail closed/preserve the last known valid policy with clear error logging.
3. **Offline CI validation (`<svc> policy check`):** Every service ships `<svc> policy check <policy-file> [tests-file]` so infrastructure pipelines can validate syntax, schema, and allow/deny test assertions before deploying policy changes.

## 4. Isolating Untrusted / Research Agent Sandboxes

When running untrusted models or autonomous research workloads in ephemeral sandboxes:

- Keep upstream LLM provider keys and long-lived Sharkfin/Hive/Nexus credentials **outside** the sandbox behind a host/controller HTTP proxy bound to ephemeral, revocable per-sandbox tokens.
- If a sandbox requires direct messaging or repository access, issue minimal-scope credentials mapped to a dedicated restricted group in `permissions.hujson` (hot-reloaded on grant/revocation).
- Never embed inner sandboxes (`bwrap`) inside Nexus workload containers; **Nexus** is the container/VM isolation boundary.
