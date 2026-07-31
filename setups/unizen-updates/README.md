# Unizen OTA updates — Xavia server

Self-hosted [Xavia OTA](https://github.com/xavia-io/xavia-ota) server for
Unizen's Expo app. Implements the `expo-updates` protocol, so the app points
`updates.url` here instead of EAS. No MAU caps, no per-user cost — runs on the
Pi behind a Cloudflare Tunnel.

## Topology

```
Expo app (expo-updates) ──► unizen-updates.vasujain.me ──► Cloudflare Tunnel ──► localhost:13279 ──► xavia-ota:3000
                                                                                                 └─► postgres:5432 (unizen_ota)
                                                                                                 └─► ./local-releases (update blobs)
```

## Services

| Service | Image | Purpose |
|---|---|---|
| `unizen-updates` | `xaviaio/xavia-ota:latest` | OTA server + admin dashboard (arm64 ✓) |
| `unizen-updates-db` | `postgres:16-alpine` | tracking DB; schema auto-applied on first boot from `./schema/` |

Watchtower on this Pi auto-updates both images (daily poll, `WATCHTOWER_CLEANUP`).

## First-time setup

```bash
cd /home/pi/homelab/setups/unizen-updates
cp .env.example .env
# fill in .env, then:
# PRIVATE_KEY_BASE_64:
openssl ecparam -genkey -name prime256v1 -noout | base64 -w0
# ADMIN_PASSWORD / UPLOAD_KEY: any long random strings
openssl rand -base64 24

docker compose up -d
docker compose ps          # both healthy?
curl http://localhost:13279 # responds?
```

## Cloudflare Tunnel

Map in the CF tunnel dashboard (the tunnel already running on this Pi):

```
unizen-updates.vasujain.me  →  http://localhost:13279
```

`HOST` in `.env` must be the public hostname (no trailing slash).

## Admin dashboard

`https://unizen-updates.vasujain.me/dashboard` — password is `ADMIN_PASSWORD`.
Manage releases, see installed-user tracking, rollback.

## Publishing an update

Server: live at `https://unizen-updates.vasujain.me` (port 13279, CF tunnel).

### Server keypair (already set up)

Xavia signs manifests with **RSA-SHA256** — EC keys do NOT work. The private key
lives only in `.env` (`PRIVATE_KEY_BASE_64`), the matching X.509 cert is
committed at `apps/mobile/certs/ota-updates-cert.pem`. If you ever need to
regenerate:

```bash
openssl genrsa -out key.pem 2048
base64 -w0 key.pem   # → PRIVATE_KEY_BASE_64 in .env
openssl req -new -x509 -key key.pem -days 3650 -subj "/CN=Unizen OTA" -out cert.pem
```

### App config (done — ships with next release)

`apps/mobile/app.json`:

```json
"runtimeVersion": { "policy": "fingerprint" },
"updates": {
  "enabled": true,
  "url": "https://unizen-updates.vasujain.me/api/manifest",
  "checkAutomatically": "ON_LOAD",
  "fallbackToCacheTimeout": 0,
  "codeSigningCertificate": "./certs/ota-updates-cert.pem",
  "codeSigningMetadata": { "keyid": "main", "alg": "rsa-v1_5-sha256" }
}
```

The `/api/manifest` path is required (expo-updates fetches the manifest there).
Adding/removing `expo-updates` or the cert changes the fingerprint → every
release ships with OTA enabled from now on.

### Publish a JS-only update

```bash
cp <xavia repo>/scripts/build-and-publish-app-release.sh ./
./build-and-publish-app-release.sh <runtimeVersion> https://unizen-updates.vasujain.me "$UPLOAD_KEY"
```

Interactive (answers y). `<runtimeVersion>` = the fingerprint of the installed
binary (read `Updates.runtimeVersion` from the app, or the value in
`metadata.json` after `expo export`). Or upload via the admin dashboard UI
(same `/api/upload` endpoint).

A fingerprint change (native config) still requires a new Play Store release —
the server only serves updates whose runtimeVersion matches the installed binary.

## Backup

- `./local-releases/` — update blobs
- `pgdata` docker volume — release metadata
- `.env` — secrets (private key = signing authority, treat like the keystore)

Back up all three; restoring = `docker compose up -d` after restoring paths.
