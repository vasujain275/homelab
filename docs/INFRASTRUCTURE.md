# Homelab Infrastructure — Raspberry Pi

Host: `raspberrypi` (`192.168.1.50`), Debian 12 bookworm arm64, kernel 6.12.47+rpt-rpi-2712.
Repo: `/home/pi/homelab` (GitHub: `vasujain275/homelab`).

## Cloudflare Tunnel (locally-managed, YAML-driven)

- **Tunnel**: `pi-homelab-local`, UUID `8a4d71d6-648b-4be1-9049-d802c2d03ff6`
- **Config source of truth**: `cloudflared/config.yml` in this repo
- **Active symlink**: `/etc/cloudflared/config.yml -> /home/pi/homelab/cloudflared/config.yml`
- **Credentials**: `/home/pi/.cloudflared/8a4d71d6-648b-4be1-9049-d802c2d03ff6.json` (mode 400, owner pi, **not in git**)
- **Service**: `cloudflared.service` (systemd, root), runs:
  `cloudflared --no-autoupdate --config /etc/cloudflared/config.yml tunnel run`
  (no tunnel token in the unit; apt package from `pkg.cloudflare.com`, currently `2026.12.2`)
- **Ingress**: explicit hostname rules only, then `http_status:404` catch-all. **No wildcards** (DNS or ingress) — subdomains under `vasujain.me` remain free for non-tunnel uses.
- **Metrics**: `http://127.0.0.1:20241/ready` and `/metrics`
- **Logs**: `sudo journalctl -u cloudflared -n 100 --no-pager`

### Traffic path

```
Internet
  │  explicit Cloudflare DNS record per hostname (proxied CNAME -> 8a4d71d6-648b-4be1-9049-d802c2d03ff6.cfargotunnel.com)
  ▼
cloudflared on Pi (config: /etc/cloudflared/config.yml -> repo cloudflared/config.yml)
  ▼  http://127.0.0.1:<loopback port>   (loopback-only bindings; no LAN/public app ports)
Docker container
```

### Live tunnel routes

| Hostname | Origin (loopback) | Compose / source | Notes |
|---|---|---|---|
| `git.vasujain.me` | `http://127.0.0.1:9220` | `setups/gitea/docker-compose.yml` | Gitea web UI. Container `gitea`; Gitea's own SSH stays on `:9222` (LAN) for now. |
| `linkding.vasujain.me` | `http://127.0.0.1:9090` | `setups/linkding/docker-compose.yml` | Linkding |
| `aiomanager.vasujain.me` | `http://127.0.0.1:9610` | `setups/stremio/aiomanager/docker-compose.yml` | AIOManager |
| `milo-api.vasujain.me` | `http://127.0.0.1:17608` | `projects/milo/docker-compose.yml` | Milo API + internal Postgres (postgres not exposed) |
| `onepace.vasujain.me` | `http://127.0.0.1:17609` | `projects/onepace-debrid/docker-compose.yml` | OnePace Debrid (`/` returns 302) |

All five hostnames have explicit Cloudflare DNS records pointing at tunnel `8a4d71d6-648b-4be1-9049-d802c2d03ff6`.

### Other services on the Pi (not tunneled)

| Service | Port / scope | Notes |
|---|---|---|
| AdGuard Home | `192.168.1.50:80`, DNS `:53` | LAN DNS/filtering; not in tunnel |
| Gitea SSH | `0.0.0.0:9222 -> 22` | Container's internal sshd; left LAN-exposed per user decision for now |
| Redis | `127.0.0.1:6379` | Local dependency |
| Watchtower | no published ports | Auto-updates labelled containers (`onepace`, `milo`) |
| tailscaled | Tailscale IP `100.105.193.56` | `RunSSH=true` enabled; test `ssh pi@100.105.193.56` from tailnet client |
| zerotier-one | `:9993` | No networks joined currently |
| Host sshd (`ssh.service`) | `0.0.0.0:22` | Still enabled for admin access. `ssh.vasujain.me` tunnel route removed from new config. **Do not purge OpenSSH until Tailscale SSH login is verified from a tailnet client (or physical console access is available).** |

## Removed / stale

- **Syncthing** — fully purged on 2026-12-21 (`syncthing@pi.service` disabled, package purged, apt repo/keyring removed, state + empty `~/Sync` removed, repo `setups/syncthing` removed, README/Immich references removed). The Obsidian vault `~/notes` was preserved; only Syncthing metadata inside it was removed. Tunnel route `syncthing.vasujain.me` is **not** in the new config.
- **`ssh.vasujain.me`** — removed from new tunnel ingress. Host OpenSSH still running pending Tailscale SSH fallback verification.
- **Old token-managed tunnels** (deleted from Cloudflare on 2026-12-21): `pi-homelab` (`a4f75493-f6ba-4da1-9867-2617ed46f28f`) and unused `homelab-1` (`15d20098-cf10-4b51-a51a-07606eeba181`). `cloudflared tunnel list` now shows only `pi-homelab-local`. The old token was removed from `/etc/systemd/system/cloudflared.service`.
- **Stale Cloudflare dashboard routes/DNS records** from the previous remotely-managed tunnel — remove in Cloudflare Dashboard (Networking → Tunnels / DNS → Records):
  `notes.vasujain.me`, `task-genie.vasujain.me`, `aiostreams.vasujain.me`, `uptime.vasujain.me`, `wud.vasujain.me`, `plant-health-api.vasujain.me`, `infinte.vasujain.me`, `sparkyfitness.vasujain.me`, `papra.vasujain.me`, `syncthing.vasujain.me`, `ssh.vasujain.me`; plus cross-host `studentsync-api.vasujain.me` and `shelfwise.vasujain.me` (pointed at `192.168.1.75`, currently down).
  `cloudflared` CLI cannot delete DNS records; delete manually or provide a scoped API token.
- Old repo setups under `setups/` and old projects under `projects/` may remain in git for historical reasons; only entries in the live tunnel routes table above are exposed.

## Adding / removing services

See **`docs/ADDING_A_SERVICE.md`** for the full runbook. Short version for a new HTTP app:

1. Bind app on `127.0.0.1:<port>` in compose (e.g. `"127.0.0.1:17610:8080"`), no `0.0.0.0`.
2. Add explicit `hostname` + `service: http://127.0.0.1:<port>` entry in `cloudflared/config.yml` above catch-all.
3. `cloudflared tunnel route dns --overwrite-dns pi-homelab-local <hostname>`
4. `cloudflared --config /etc/cloudflared/config.yml tunnel ingress validate && sudo systemctl restart cloudflared`
5. Verify `http://127.0.0.1:<port>/` then `https://<hostname>/`; update this doc and commit.

## Maintenance

- **Update cloudflared** (apt-managed):
  ```bash
  sudo apt-get update && sudo apt-get install --only-upgrade cloudflared
  # restart happens via package/service; verify:
  cloudflared --version && systemctl is-active cloudflared
  ```
- **Reload config**: restart `cloudflared.service` (no hot-reload for local config).
- **Tunnel/DNS view**: `cloudflared tunnel list`, `cloudflared tunnel info pi-homelab-local`.
- **Journal**: volatile (`/run/log/journal`) and logs vanish on reboot.
- **Tailscale SSH test (before removing OpenSSH)**:
  From a device logged into tailnet `tail139e1.ts.net`:
  ```bash
  ssh pi@100.105.193.56
  ```
  If the tailnet ACL blocks it, add an `ssh` rule allowing your user in Tailscale admin console. Once confirmed, host OpenSSH can be disabled/purged (`sudo systemctl disable --now ssh.service`, `sudo apt-get purge -y openssh-server`), then remove `sshd` references from README and delete `~/.ssh/authorized_keys`. Keep `/home/pi/.ssh/id_ed25519` client key if outbound Git-over-SSH is needed.
