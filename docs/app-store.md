---
sidebar_position: 4
title: App Store & Catalog
---

# App Store & Catalog Contract

WorkFort supports installing third-party containerized micro-frontend (MFE) apps into any Fort — either from the curated **WorkFort App Store** catalog or by registering a custom app URL directly.

## Architecture & Component Boundaries

- **Curated catalog (`https://docs.workfort.dev/catalog.json`):** A static JSON listing of verified Docker-containerized MFE apps hosted alongside WorkFort documentation. It is a **listing**, not a container registry — app images remain hosted on their authors' OCI registries (e.g., GHCR, Docker Hub).
- **Pylon (`/api/admin/services`):** Owns dynamic runtime service registration and `/ui/health` probing (`operator+`; automatically `super_admin` in `--local-auth`). Mutations hot-reload the service registry with zero restarts.
- **Scope:** Renders the in-app App Store UI (catalog browser + "Add custom app" form), proxies `/api/admin/services` to Pylon, generates Docker Compose snippets for remote/cluster forts, and manages local-mode container lifecycles on desktop forts.
- **Voidable (`@voidable/ui`):** Provides the framework-agnostic web component library shared by Scope so third-party remotes can use any JS framework while matching the active fort theme automatically.

## `catalog.json` v1 Schema (Frozen)

Default catalog URL: `https://docs.workfort.dev/catalog.json` (configurable in Scope).

### Top-Level Object

| Field | Type | Required | Description |
|---|---|---|---|
| `schema_version` | `integer` | Yes | Must be `1` for v1 |
| `updated_at` | `string` | Yes | RFC 3339 UTC timestamp of the last catalog update |
| `apps` | `CatalogApp[]` | Yes | List of published MFE apps |

### `CatalogApp` Object

| Field | Type | Required | Description |
|---|---|---|---|
| `id` | `string` | Yes | Globally unique catalog identifier |
| `name` | `string` | Yes | URL-safe service slug matching `^[a-z0-9][a-z0-9-]*$` (must match `ServiceManifest.name` and is passed to Pylon `POST /api/admin/services`) |
| `label` | `string` | Yes | Human-readable display name |
| `version` | `string` | Yes | App release version (semver, e.g. `"0.1.0"`) |
| `tagline` | `string` | Yes | Short one-line summary for catalog cards |
| `description` | `string` | Yes | Full description shown on the app detail view |
| `category` | `string` | Yes | Catalog category (e.g. `"media"`, `"productivity"`, `"developer"`, `"operations"`) |
| `author` | `{ name: string, url?: string }` | Yes | Publisher name and optional homepage/org URL |
| `license` | `string` | Yes | SPDX license identifier (e.g. `"Apache-2.0"`, `"MIT"`) |
| `repo_url` | `string` | No | Source repository URL (optional for private/closed-source apps) |
| `docs_url` | `string` | No | External documentation URL |
| `icon_url` | `string` | No | App icon URL (SVG/PNG); Scope falls back to a generic icon when omitted |
| `min_voidable_ui` | `string` | No | Minimum required host `@voidable/ui` version (e.g. `"0.37.0"`) |
| `min_scope_version` | `string` | No | Minimum required Scope version (lets Scope prompt users to upgrade when an app relies on newer host capabilities) |
| `container` | `CatalogContainer` | Yes | Declarative container launch descriptor |

### `CatalogContainer` Object

| Field | Type | Required | Description |
|---|---|---|---|
| `image` | `string` | Yes | OCI image reference **pinned to a version tag or `@sha256:` digest** (never `:latest`) |
| `platforms` | `string[]` | Yes | Supported OCI platforms (e.g. `["linux/amd64", "linux/arm64"]`) |
| `port` | `integer` | Yes | Container HTTP listening port |
| `health_path` | `string` | No | Health/manifest probe path (defaults to `"/ui/health"`) |
| `volumes` | `CatalogVolume[]` | No | Persistent data volumes and operator-supplied bind mounts |
| `env` | `CatalogEnvVar[]` | No | Environment variables required or supported by the container |

#### `CatalogVolume`

| Field | Type | Required | Description |
|---|---|---|---|
| `name` | `string` | Yes | Logical volume identifier |
| `mount_path` | `string` | Yes | Absolute path inside the container (e.g. `"/data"`) |
| `kind` | `"data" \| "bind"` | Yes | `"data"` = app-managed persistent volume; `"bind"` = operator-supplied host path selected at install / Compose generation time |
| `read_only` | `boolean` | No | Mount read-only (defaults to `false`) |
| `required` | `boolean` | No | For `"bind"` volumes, whether the operator must supply a host path before launch (defaults to `true`) |
| `description` | `string` | Yes | Human-readable purpose shown in the install form |

#### `CatalogEnvVar`

| Field | Type | Required | Description |
|---|---|---|---|
| `name` | `string` | Yes | Environment variable name |
| `required` | `boolean` | No | Whether a non-empty value is required (defaults to `false`) |
| `default` | `string` | No | Default value or standard WorkFort interpolation placeholder |
| `secret` | `boolean` | No | When `true`, UI masks the input and never logs or echoes the value (defaults to `false`) |
| `generate` | `"random32"` | No | Auto-generates **32 random bytes encoded as 64 lowercase hex characters** at install / Compose-generation time |
| `description` | `string` | Yes | Human-readable purpose shown in the install form |

### Standard Environment Placeholders

Scope and generated Compose snippets interpolate the following placeholders when present in `env[].default`:

- `${WORKFORT_OIDC_ISSUER}` — Expected JWT `iss` claim URL for the target fort
- `${WORKFORT_OIDC_AUDIENCE}` — Expected JWT `aud` claim (e.g. `"workfort-local"` in local single-host mode)
- `${WORKFORT_OIDC_JWKS_URL}` — OIDC JWKS endpoint URL reachable from inside the app container (distinct from issuer in `--local-auth` forts)

### Example Entry

```json
{
  "schema_version": 1,
  "updated_at": "2026-12-18T00:00:00Z",
  "apps": [
    {
      "id": "example-app",
      "name": "example-app",
      "label": "Example App",
      "version": "0.1.0",
      "tagline": "Sample third-party WorkFort MFE app",
      "description": "Demonstrates pinned OCI images, data + bind mounts, OIDC placeholders, and generated secrets.",
      "category": "productivity",
      "author": { "name": "Example Org", "url": "https://example.org" },
      "license": "Apache-2.0",
      "min_voidable_ui": "0.37.0",
      "min_scope_version": "0.37.0",
      "container": {
        "image": "ghcr.io/example-org/example-app:0.1.0",
        "platforms": ["linux/amd64", "linux/arm64"],
        "port": 8080,
        "health_path": "/ui/health",
        "volumes": [
          {
            "name": "data",
            "mount_path": "/data",
            "kind": "data",
            "read_only": false,
            "description": "Persistent application state"
          },
          {
            "name": "library",
            "mount_path": "/library",
            "kind": "bind",
            "read_only": true,
            "required": true,
            "description": "Host directory containing read-only source files"
          }
        ],
        "env": [
          {
            "name": "OIDC_ISSUER",
            "required": true,
            "default": "${WORKFORT_OIDC_ISSUER}",
            "description": "Fort OIDC issuer URL"
          },
          {
            "name": "OIDC_AUDIENCE",
            "required": true,
            "default": "${WORKFORT_OIDC_AUDIENCE}",
            "description": "Expected JWT audience"
          },
          {
            "name": "OIDC_JWKS_URL",
            "required": true,
            "default": "${WORKFORT_OIDC_JWKS_URL}",
            "description": "OIDC JWKS endpoint URL"
          },
          {
            "name": "MEDIA_SIGNING_KEY",
            "required": true,
            "secret": true,
            "generate": "random32",
            "description": "HMAC key for short-lived signed media URLs"
          }
        ]
      }
    }
  ]
}
```

## Build & List a WorkFort App

1. **Implement the [Service Contract](./service-contract.md):**
   - Serve `GET /ui/health` (`200` with UI, `267` headless) returning `workfort.common.v1.ServiceManifest` with `Cache-Control: no-cache`.
   - Expose `./index` (`mount`, `unmount`, `manifest`) via `/ui/remoteEntry.js`. Share **only** `@voidable/ui` (`singleton: true, import: false`), bundle your own UI framework, and do **not** bundle `@voidable/theme`.
   - Route API and WebSocket calls through `props.apiBase`. Serve seekable media via short-lived signed URLs under `/media/...?exp=...&sig=...`.
2. **Validate OIDC Bearer JWTs ([Authentication](./auth.md)):**
   - Validate `Authorization: Bearer <jwt>` against configurable issuer, audience, and JWKS URL so your container works on both remote OIDC forts and `--local-auth` desktop forts.
3. **Publish a pinned multi-arch OCI image:**
   - Build for `linux/amd64` and `linux/arm64` and publish with an immutable version tag or digest.
4. **Submit to the catalog:**
   - Open a pull request against `Work-Fort/Documentation` adding your app object to `static/catalog.json` (and optional SVG icon under `static/catalog/icons/`).
