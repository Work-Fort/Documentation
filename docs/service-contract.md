---
sidebar_position: 3
title: Service Contract
---

# Service Contract

WorkFort services conform to a shared HTTP health/discovery contract, TypeScript Module Federation remote interface (for UI services), standardized WebSocket PTY protocol, and multi-arch release layout.

## 1. Go HTTP Discovery Contract (`GET /ui/health`)

Every service exposes `GET /ui/health` returning JSON matching Pylon's `domain.HealthManifest` alongside an explicit status code distinguishing UI-enabled binaries from healthy headless APIs:

| HTTP Status | Meaning | Pylon / Scope Interpretation |
|---|---|---|
| `200 OK` | Service healthy and ships embedded UI (`remoteEntry.js` present) | `connected: true`, `ui: true` |
| `267` | Service healthy, headless / no UI built | `connected: true`, `ui: false` |
| Non-200/267 or network error | Service unreachable | `connected: false` |

> **Migration note:** HTTP `267` replaces legacy `503` for healthy headless services so load balancers and health checks do not confuse "API-only" with "down."

### `HealthManifest` Payload

```json
{
  "name": "flow",
  "label": "Flow",
  "route": "/flow",
  "setup_mode": false,
  "admin_only": false,
  "display": "nav",
  "ws_paths": [],
  "notification_path": null
}
```

| Field | Type | Notes |
|---|---|---|
| `name` | `string` | Unique remote & route identifier |
| `label` | `string` | Human-readable label shown in Scope nav/app launcher |
| `route` | `string` | Base route prefix (e.g., `/flow`, `/combine`, `/chat`) |
| `setup_mode` | `bool` | Signals initial onboarding state when applicable |
| `admin_only` | `bool` | Restricts UI visibility to admin principals |
| `display` | `"nav" \| "menu"` | `"nav"` places service in primary navigation bar; `"menu"` places it in overflow/app menu |
| `ws_paths` | `[]string` | Registered WebSocket subpaths proxied by Scope (`pipe_ws`) |
| `notification_path` | `*string` | Optional notification stream endpoint |

### Embedded UI Asset Serving

UI-enabled Go binaries compile web assets via `-tags ui` and serve under `/ui/`:

- `/ui/remoteEntry.js` and HTML entrypoints: `Cache-Control: no-cache`
- `/ui/assets/*` (content-hashed chunks/CSS): `Cache-Control: public, max-age=31536000, immutable`

## 2. Scope Frontend Remote Contract (Voidable + SolidJS)

Service UIs are built as Vite Module Federation remotes (`@module-federation/vite`) exposing `./index` in `remoteEntry.js`.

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

Remotes mount cleanly into an arbitrary `HTMLElement` using SolidJS `render(...)` and track disposal callbacks per element (e.g., via `WeakMap<HTMLElement, () => void>`):

```ts
import { render } from 'solid-js/web';

const roots = new WeakMap<HTMLElement, () => void>();

export function mount(el: HTMLElement, props: MountProps) {
  const dispose = render(() => <AppShell connected={props.connected} route={props.route} />, el);
  roots.set(el, dispose);
}

export function unmount(el: HTMLElement) {
  roots.get(el)?.();
  roots.delete(el);
}
```

### Shared MF Singletons

Scope and Voidable remotes share reactive runtime singletons so signals, stores, and Voidable component styles stay unified without version-split errors:

```ts
// vite.config.ts
federation({
  name: 'myservice',
  filename: 'remoteEntry.js',
  exposes: { './index': './src/index.tsx' },
  shared: {
    'solid-js': { singleton: true },
    'solid-js/web': { singleton: true },
    'solid-js/store': { singleton: true },
    '@voidable/ui': { singleton: true },
  },
})
```

- Install `@voidable/ui` and `@voidable/theme` (matching Scope's pinned release, currently `0.15.0`) plus `solid-js` (`^1.9.0`).
- **Do not share `@solidjs/router`:** Module Federation's dev virtual module handling does not cleanly share ESM-only `@solidjs/router`; remotes receive initial `route` via `MountProps` and live updates via `workfort:deep-link` instead.
- Use `props.apiBase ?? ''` when calling backend endpoints so requests flow through Scope's `/forts/{fort}/api/{service}/...` proxy with BFF auth headers injected automatically.

### Deep-Link Navigation Contract

Scope normalizes incoming routes and notifies already-mounted remotes via `window` custom events:

- **Initial mount:** `props.route` carries the requested sub-route/query/hash when mounted.
- **In-place navigation:** Scope dispatches `window.CustomEvent('workfort:deep-link', { detail })` where `detail` includes `{ rawRoute, serviceRoute, path, search, hash, channel, messageId }`. (For `/chat`, Scope also emits `workfort:open-channel`.)

### In-Progress Enhancement: UI Version Refresh

Sharkfin and Scope are co-designing a pattern to detect updated remote builds automatically and refresh the web view cleanly when no unsaved composer input is active (preserving draft/scroll state). Once finalized, this pattern will be standardized across all Scope remotes.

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
