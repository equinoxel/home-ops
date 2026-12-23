# trakkar-add

Web UI for browsing mounted NFS shares and publishing files/folders to [Trackarr](../trackarr/README.md) via `trackarr-upload.mjs`.

- **URL (internal)**: `https://trakkar-add.laurivan.com` (`envoy-internal`)
- **Source & Image**: `https://giti.laurivan.com/Home/trakkar-add` (`giti.laurivan.com/home/trakkar-add:latest`)

## Prerequisites

1. **Authentik (`https://auth.laurivan.com`)**
   - Create an OAuth2/OpenID Provider + Application with slug **`trakkar-add`**.
   - Redirect URI: `https://trakkar-add.laurivan.com/api/auth/callback`.
   - Scopes: `openid`, `profile`, `email`, `groups`.
2. **Bitwarden item `trakkar-add`**
   - `TRACKARR_API_KEY`: `tk_...` from `https://bz7r2m8cpydq.laurivan.com/integrations`
   - `OIDC_CLIENT_ID`: from Authentik
   - `OIDC_CLIENT_SECRET`: from Authentik
   - `SESSION_SECRET`: `openssl rand -hex 32`
   - `REGISTRY_USERNAME`: Forgejo username
   - `REGISTRY_TOKEN`: Forgejo PAT with `Package (read)` scope (used by `trakkar-add-registry` `imagePullSecret`)

## Mounted Shares (Read-Only)

- `192.168.2.44:/mnt/Main/shares/video` → `/shares/video` (`Video`)
- `192.168.2.44:/mnt/Main/shares/audio/music` → `/shares/music` (`Music`)
