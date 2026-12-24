# Trackarr

Self-hosted private BitTorrent tracker ([florianjs/trackarr](https://github.com/florianjs/trackarr)) exposed on the internal network only (`envoy-internal`).

- **Web UI**: `https://bz7r2m8cpydq.laurivan.com`
- **Announce/Scrape**: `https://xh82h6tpfmy8.laurivan.com/announce` (and `/scrape`)

## Before Deploying

### 1. Build and Push Container Images

`florianjs/trackarr` does not publish pre-built container images. Both images (`ghcr.io/equinoxel/trackarr:v2.3.0` and `ghcr.io/equinoxel/trackarr-tracker:v2.3.0`) are built and pushed to GHCR by [.github/workflows/build-trackarr.yaml](../../../../.github/workflows/build-trackarr.yaml) (runs on workflow updates or manually via **Actions → Build Trackarr Images**).

> **Note:** On first push, GitHub creates new GHCR packages as **private**. Set both packages to **Public** under GitHub **Packages** settings (or add an `imagePullSecret`) so the cluster nodes can pull them.

To upgrade later, trigger the workflow with the new upstream tag and update `tag:` in [helmrelease.yaml](./app/helmrelease.yaml).

### 2. Create the Bitwarden Secret

Create a Bitwarden item named `trackarr` with these custom fields:

| Key | Generation / Notes |
| --- | --- |
| `DB_PASSWORD` | `openssl rand -hex 24` (**alphanumeric only** — embedded directly in `DATABASE_URL`) |
| `REDIS_PASSWORD` | `openssl rand -hex 24` |
| `NUXT_APP_SECRET` | `openssl rand -hex 32` |
| `IP_HASH_SECRET` | `openssl rand -hex 32` |
| `TRACKER_INTERNAL_TOKEN` | `openssl rand -hex 32` |

`trackarr-pginit` reuses the existing `cloudnative_pg` Bitwarden item so the `db-init` container can set the `trackarr` PostgreSQL role password (required because `trackarr-tracker` uses `tokio_postgres::NoTls` and connects via `scram-sha-256` without TLS).

## Notes

- **Database**: Uses the shared CNPG `postgres-cluster` with the `pg_trgm` extension.
- **Redis**: Dedicated `redis:7-alpine` controller with AOF persistence (`trackarr-redis` PVC) and restricted commands matching upstream `docker-compose.prod.yml`.
- **Shared Media Mounts**: Mounted on the `trackarr` web app container matching Jellyfin:
  - `192.168.2.44:/mnt/Main/shares/video` → `/media`
  - `192.168.2.44:/mnt/Main/shares/audio/music` → `/music` (read-only)
  - Note: Trackarr itself does not seed files or scan local directories; torrents are created via the browser Upload Assistant or `trackarr-upload.mjs` and seeded by a BitTorrent client. `qbittorrent` currently only mounts `Downloads/qbittorrent`, so update `qbittorrent` separately if you want it to seed existing Jellyfin libraries directly.
- **External access later**: Move the `tracker` (and optionally `app`) `HTTPRoute` `parentRefs` from `envoy-internal` to `envoy-external` when ready to share with friends outside the LAN.
