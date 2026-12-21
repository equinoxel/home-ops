# Trackarr

Self-hosted private BitTorrent tracker ([florianjs/trackarr](https://github.com/florianjs/trackarr)) exposed on the internal network only (`envoy-internal`).

- **Web UI**: `https://trackarr.laurivan.com`
- **Announce/Scrape**: `https://tracker.laurivan.com/announce` (and `/scrape`)

## Before Deploying

### 1. Build and Push Container Images

`florianjs/trackarr` does not publish pre-built container images. Build both images from source and push them to your registry, then update the placeholder image references in [helmrelease.yaml](./app/helmrelease.yaml):

- `ghcr.io/equinoxel/trackarr:v2.1.0` — built from the root `Dockerfile` with `--build-arg TRACKER_HTTP_URL=https://tracker.laurivan.com/announce`
- `ghcr.io/equinoxel/trackarr-tracker:v2.1.0` — built from `tracker/Dockerfile`

```bash
git clone --branch v2.1.0 --depth 1 https://github.com/florianjs/trackarr.git
cd trackarr

docker build \
  --build-arg TRACKER_HTTP_URL=https://tracker.laurivan.com/announce \
  -t ghcr.io/equinoxel/trackarr:v2.1.0 .
docker push ghcr.io/equinoxel/trackarr:v2.1.0

docker build \
  -t ghcr.io/equinoxel/trackarr-tracker:v2.1.0 ./tracker
docker push ghcr.io/equinoxel/trackarr-tracker:v2.1.0
```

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
