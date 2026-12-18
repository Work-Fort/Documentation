---
sidebar_position: 3
title: Service Contract
---

# Service Contract

WorkFort services conform to a shared HTTP health/discovery contract, TypeScript Module Federation remote interface (for UI services), standardized WebSocket PTY protocol, and multi-arch release layout.

## 1. HTTP Discovery Contract (`GET /ui/health`)

Every service exposes `GET /ui/health` returning ProtoJSON matching `workfort.common.v1.ServiceManifest` (unknown fields ignored) alongside an explicit status code distinguishing UI-enabled binaries from healthy headless APIs:

| HTTP Status | Meaning | Pylon / Scope Interpretation |
|---|---|---|
| `200 OK` | Service healthy and ships embedded UI (`remoteEntry.js` present) | `connected: true`, `ui: true` |
| `267` | Service healthy, headless / no UI built | `connected: true`, `ui: false` |
| Non-200/267 or network error | Service unreachable or manifest dropped | `connected: false` (`ui: false`) |

> **Probing & proxy boundary notes:**
> - HTTP `267` replaces legacy `503` for healthy headless services so load balancers and health checks do not confuse "API-only" with "down." Pylon rejects `503` and drops the manifest.
> - Do **not** return HTTP `218` on `/ui/health` for onboarding/setup — setup mode is signaled via the `setup_mode: true` boolean inside a `200` or `267` `ServiceManifest` (`218` is reserved for degraded-connected non-`/ui/health` custom `health_path` probes).
> - **Unauthenticated `/ui/health` & `probe_url`:** Pylon probes `GET /ui/health` without a bearer token or client certificate and follows HTTP redirects. Services sitting behind forward-auth or mTLS must exempt `/ui/health` (a `302` login redirect fails manifest decoding) or register an unauthenticated internal `probe_url` reachable from Pylon. Keep the path ending in `/ui/health` — any custom `health_path` forces `ui: false`.
> - **Proxy boundary & reachability:** **Pylon** serves discovery, `/ui/health` probing, `/api/theme`, `/api/services`, and dynamic `/api/admin/services` CRUD only — it does not proxy service API or WebSocket traffic. **Scope** proxies `/forts/{fort}/api/{service}/*` directly to each service's Pylon-advertised `url` (`base_url`), so the registered `url` must be reachable from both the Scope Web BFF and desktop/mobile Scope clients, while an optional `probe_url` only needs to be reachable from Pylon.

### `workfort.common.v1.ServiceManifest` Payload

```json
{
  "name": "flow",
  "label": "Flow",
  "route": "/flow",
  "setup_mode": false,
  "admin_only": false,
  "display": "nav",
  "version": "v0.10.4",
  "ui_hash": "2b0cd9b09a65e1d1",
  "ws_paths": [],
  "notification_path": null
}
```

| Field | Type | Notes |
|---|---|---|
| `name` | `string` | Unique URL-safe slug (`^[a-z0-9][a-z0-9-]*$`) used as remote & proxy route identifier |
| `label` | `string` | Human-readable label shown in Scope nav/app launcher |
| `route` | `string` | Base route prefix (e.g., `/flow`, `/combine`, `/chat`) |
| `setup_mode` | `bool` | Signals initial onboarding state when applicable |
| `admin_only` | `bool` | **UI-advisory only** — hints Scope to restrict nav/menu visibility to admin principals. `GET /api/services` returns the full catalog to any authenticated fort user and Pylon does not proxy API traffic, so services **must** validate the fort OIDC JWT and enforce admin group/role authorization on every API and WebSocket route themselves |
| `display` | `"nav" \| "menu"` | `"nav"` places service in primary navigation bar; `"menu"` places it in overflow/app menu |
| `version` | `string` (optional) | Running service build/release version (forwarded by Pylon `/api/services`) |
| `ui_hash` | `string` (optional) | Deterministic 16-hex SHA-256 prefix over embedded UI entrypoints (omitted on headless `267` responses) |
| `ws_paths` | `[]string` | Registered WebSocket subpaths proxied by Scope (`pipe_ws`) |
| `notification_path` | `*string` | Optional notification stream endpoint |

### Embedded UI Asset Serving

UI-enabled Go binaries compile web assets via `-tags ui` and serve under `/ui/`:

- `GET /ui/health`, `/ui/remoteEntry.js`, and HTML entrypoints: `Cache-Control: no-cache`
- `/ui/assets/*` (content-hashed chunks/CSS): `Cache-Control: public, max-age=31536000, immutable`

## 2. Scope Frontend Remote Contract (Framework-Agnostic + Voidable)

Service UIs are built as Vite Module Federation remotes (`@module-federation/vite`) exposing `./index` in `/ui/remoteEntry.js`. Scope loads `{name}/index` as an ES module (`type: 'module'`) from `/forts/{fort}/api/{service.name}/ui/remoteEntry.js?v={ui_hash || version}`.

### Required Exports (`ServiceModule`)

```ts
export interface MountProps {
  fort?: string;
  apiBase?: string;
  connected: boolean;
  route?: string;
}

export interface ServiceManifest {
  name: string;
  label: string;
  route: string;
  display: 'nav' | 'menu';
}

export interface ServiceModule {
  mount(el: HTMLElement, props: MountProps): void;
  unmount(el: HTMLElement): void;
  manifest: ServiceManifest;
  mountSidebar?(el: HTMLElement): void;
  unmountSidebar?(el: HTMLElement): void;
}
```

Remotes mount imperatively into `el` using **any frontend framework** (Solid, React, Vue, Svelte, Lit, Angular, or vanilla JS) and clean up in `unmount(el)` (for example via `WeakMap<HTMLElement, () => void>`). Scope's `ServiceMount` mounts once per service — periodic service polls and in-app route changes do not remount the remote.

```ts
// Example imperative mount (works with any framework)
const roots = new WeakMap<HTMLElement, () => void>();

export function mount(el: HTMLElement, props: MountProps) {
  const dispose = mountApp(el, props);
  roots.set(el, dispose);
}

export function unmount(el: HTMLElement) {
  roots.get(el)?.();
  roots.delete(el);
}
```

### Shared MF Singletons & Theme Separation

Scope (`v0.36.0+`) isolates application frameworks and shares **only `@voidable/ui`** as a non-strict Module Federation singleton:

```ts
// vite.config.ts
federation({
  name: 'myservice',
  filename: 'remoteEntry.js',
  exposes: { './index': './src/index.tsx' },
  shared: {
    '@voidable/ui': { singleton: true, import: false },
  },
})
```

- **Do not share `solid-js`, `solid-js/web`, `solid-js/store`, `@solidjs/router`, or `lit`:** Scope does not expose framework runtimes in its host `shared` map (`lit` is already resolved inside the shared `@voidable/ui` peer bundle). Bundle your own chosen UI framework inside your remote.
- **Share `@voidable/ui` (currently `0.37.0`) when used:** `@voidable/ui` is optional in `shared` if an MFE does not use Voidable components, and **required** with `{ singleton: true, import: false }` if it does, to avoid duplicate custom-element registration. Every `<void-*>` custom element guards `customElements.define()`, injects zero CSS on import, and stores shared registries on `globalThis` via `Symbol.for(...)`. Because `customElements` is window-global (first-defined wins), declare your minimum compatible `@voidable/ui` version (`min_voidable_ui` in the [App Store catalog](./app-store.md)).
- **Do not share `@workfort/auth`:** Third-party MFEs do not need `@workfort/auth` in `shared` (Scope retains it only for legacy compatibility pending retirement). Scope's Web BFF and Tauri proxy already attach the fort's OIDC `Authorization: Bearer <jwt>` header on every `/forts/{fort}/api/{service.name}/*` HTTP and WebSocket request.
- **Do not bundle `@voidable/theme` CSS:** Scope loads `@voidable/theme` once and drives `data-theme`, `data-void-theme`, `data-void-skin`, and `--void-*` CSS custom properties on `<html>`. Because Voidable renders in Light DOM, `<void-*>` elements inside any framework inherit the active fort theme automatically.
- **API & WebSocket base URL:** Always call backend endpoints via `props.apiBase ?? ''` (`/forts/{fort}/api/{service.name}`) so requests traverse Scope's proxy with `Authorization: Bearer <jwt>` injected automatically.

### Host Globals Guaranteed Before `mount()`

Scope initializes the following read-only globals before calling `mount(el, props)`:

| Global | Purpose |
|---|---|
| `window.__WORKFORT_HOUR_CYCLE__` | User time format preference (`'h23' \| 'h12'`) |
| `window.__WORKFORT_TIME_ZONE__` | Active IANA time zone string |
| `window.__WORKFORT_TIME_ZONE_OFFSETS__` | Time zone offset lookup map |
| `window.__WORKFORT_ENTITIES__` | Cross-service entity resolver (`{ prefixes, resolve(ids, opts), navigate(route) }`, batching `POST /v1/refs` up to 100 IDs for `wi_`, `stp_`, `trn_`, `doc_`) |
| `window.__WORKFORT_MEDIA__` | Tauri desktop/Android loopback proxy for streaming media playback and large uploads |

### Deep-Link & Shell Navigation Contract

Scope normalizes incoming routes and coordinates navigation via `window` custom events:

- **Initial mount:** `props.route` carries `/forts/{fort}{path}{search}{hash}`.
- **In-place navigation:** Scope dispatches `window.CustomEvent('workfort:deep-link', { detail })` where `detail` includes `{ rawRoute, serviceRoute, path, search, hash, channel, messageId }`. (For `/chat`, Scope also emits `workfort:open-channel`.)
- **Navigating to another shell route:** Remotes dispatch `window.dispatchEvent(new CustomEvent('workfort:open-route', { detail: '/...' }))`.

### Streaming Media (`Range` / `206`) & Large Uploads

- **Seekable / streaming media (signed URLs):** Because browser `<audio>` / `<video>` elements cannot attach custom headers, serve seekable media under `/media/...` (one or more safe path segments, e.g. `/media/{id}` or `/media/clips/{id}`) protected by short-lived HMAC query parameters (`?exp=<unix>&sig=<hmac>`). Both `scope-server` (via `props.apiBase`) and Tauri desktop/Android (via `window.__WORKFORT_MEDIA__.baseUrl(fort, service)`) forward `GET`/`HEAD` requests under `/media/...` with `Range`/`206` streaming and **without** Bearer tokens or cookies.
- **Large multipart / binary uploads:** Requests using `POST`, `PUT`, or `PATCH` with `multipart/*`, `application/octet-stream`, `audio/*`, `video/*`, `image/*`, or `Content-Length > 10 MiB` stream without body buffering through `scope-server` (90s idle timeout, 15m post-body response timeout) and through `window.__WORKFORT_MEDIA__` on Tauri (authenticated via `uploadHeaders` / `x-workfort-media-secret`).

### WebAuthn / Hardware-Key Step-Up (Out-of-Band System Browser)

Inside Scope, MFEs execute under Scope's document origin rather than the service's own HTTPS domain:

- **Scope Web:** Scope's own HTTPS origin
- **Tauri Desktop (Linux / macOS):** `tauri://localhost` (custom scheme — `navigator.credentials` WebAuthn is unsupported)
- **Tauri Desktop (Windows) & Android:** `http(s)://tauri.localhost` (non-registrable origin; Android WebView also lacks native WebAuthn)

Services that require WebAuthn/FIDO2 step-up (such as hardware-key unlock ceremonies or time-bounded elevation grants) must run the ceremony **out-of-band in the system browser** rather than calling `navigator.credentials` inside the MFE:

1. From the MFE, open the service's own HTTPS unlock URL using `window.open(unlockUrl, '_blank')`.
2. Scope's external-link handler automatically routes `_blank` external HTTPS links to the OS or Android system browser, where native USB/NFC FIDO2 works directly against the service's real RP ID.
3. Once approved, the MFE observes the active grant over its normal Scope-proxied API (`/forts/{fort}/api/{service.name}/*`).

### UI Version Refresh & Idle-Safe Reload (`workfort:update-available`)

All UI-bearing remotes participate in centralized update detection without per-remote polling boilerplate:

- **Backend & discovery:** Services emit `version` and deterministic `ui_hash` on `GET /ui/health` with `Cache-Control: no-cache`; **Pylon** forwards both optional fields (`omitempty`) on `/api/services` (and sends `Cache-Control: no-cache` on probes).
- **Shell cache-busting & diffing (`Scope`):** Scope diffs `(version, ui_hash)` per tracked service, appends `?v=<ui_hash || version>` to `/ui/remoteEntry.js`, updates unregistered remote entries cleanly via `registerRemotes(..., { force: true })`, and dispatches `workfort:update-available` (`{ service, version, ui_hash }`) whenever an already-loaded remote changes in-session.
- **Idle-safe reload & opt-out (`data-wf-busy="true"`):** Scope auto-reloads with a per-service `sessionStorage` loop guard when idle; active dictation, recent user input, open `<void-dialog open>` / `<dialog open>` modals, non-empty visible inputs/composers, or any non-modal DOM subtree marked `data-wf-busy="true"` defer automatic reload and surface a manual `<void-banner>` prompt instead.

## 3. Standardized Interactive WebSocket PTY Protocol

Services exposing terminal or console WebSockets declare their path in `ws_paths` and adhere to Scope/Nexus's standardized PTY contract:

- **Auth & upgrade:** Browser traffic flows through `/forts/{fort}/api/{service}/{ws_path}` with Scope injecting `Authorization: Bearer <jwt>` on the WebSocket upgrade (never tokens in query strings).
- **Initial sizing:** Query parameters `?cols=<n>&rows=<n>` on connect.
- **Terminal I/O:** Binary WebSocket frames carry raw PTY stdin/stdout byte streams.
- **Resize & exit control:** Text frames carry JSON control messages — client-to-server resize events and server-to-client exit notifications:
  ```json
  { "type": "resize", "cols": 120, "rows": 40 }
  { "type": "exit", "exit_code": 0 }
  ```
- **Upstream HTTP rejection close codes:** When an upstream WebSocket handshake fails or is rejected by policy, Scope maps the HTTP status to an RFC 6455 close code (`4400` for `400`, `4401` for `401`, `4403` for `403`, `4404` for `404`, `4000 + status` for other `4xx`, or `4502` fallback) with the trimmed rejection body so UI terminals can distinguish auth denials from missing sessions.

## 4. Build & Release Contract

- **Dual-architecture containers & binaries:** CI releases publish multi-arch container images (`linux/amd64`, `linux/arm64`) and native release binaries (building Go with `-tags ui` for services that ship frontends).
- **Automated tagging:** Tag releases from `master` using upstream semver tag automation (`default_bump: false`, avoiding `!` / `BREAKING CHANGE:` markers pre-1.0).
- **Zero deployment leakage:** Public repositories, docs, Dockerfiles, and tests must contain zero organization-specific hostnames, CA bundles, credentials, or internal domain names.
- **App Store distribution:** Third-party containerized MFE apps can be listed in the curated WorkFort App Store catalog (`catalog.json`) or registered directly via Pylon `/api/admin/services`. See the [App Store & Catalog Contract](./app-store.md).
