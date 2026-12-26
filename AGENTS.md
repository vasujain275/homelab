# AGENTS.md — Homelab Raspberry Pi

This repo (`/home/pi/homelab`) is the source of truth for the Raspberry Pi homelab at `192.168.1.50` (Debian 12 arm64, Docker Compose).

## Read first

- `docs/INFRASTRUCTURE.md` — architecture, live tunnel routes, service inventory, maintenance.
- `docs/ADDING_A_SERVICE.md` — step-by-step runbook for adding/removing an HTTP service behind Cloudflare Tunnel.

## Golden rules (do not break these)

1. **Never use wildcard DNS or wildcard tunnel ingress.** Every hostname must be an explicit DNS record and an explicit `hostname:` entry in `cloudflared/config.yml`. The user reserves subdomains under `191227.xyz` for other, non-tunnel uses.
2. **Never expose application ports on `0.0.0.0`.** Bind web services to loopback only: `"127.0.0.1:<port>:<container-port>"`. Only `cloudflared` on the host should reach origins. (Exception: Gitea's separate SSH port `9222` is intentionally LAN-exposed for now.)
3. **Cloudflare Tunnel config source of truth is `cloudflared/config.yml`** in this repo. `/etc/cloudflared/config.yml` is a symlink to it — never edit the `/etc` path directly, edit the repo file.
4. **Never commit secrets**: `.env`, `*.json` tunnel credentials in `/home/pi/.cloudflared/`, API tokens, certs. The tunnel credential JSON lives outside the repo at `/home/pi/.cloudflared/<uuid>.json`.
5. **Stage explicit paths only** when committing (`git add path1 path2`). The working tree frequently has unrelated uncommitted changes from the user; never `git add -A` or `git commit -a`.
6. **Validate and smoke-test** after any tunnel change (commands below). Remove stale ingress rules/DNS when retiring a service.

## Current tunnel facts

- Tunnel: `pi-homelab-local` (locally-managed), UUID `8a4d71d6-648b-4be1-9049-d802c2d03ff6`
- Config symlink: `/etc/cloudflared/config.yml -> /home/pi/homelab/cloudflared/config.yml`
- Credentials: `/home/pi/.cloudflared/8a4d71d6-648b-4be1-9049-d802c2d03ff6.json` (root systemd can read; mode 400, owner `pi`; never commit)
- Service: `cloudflared.service` runs `/usr/bin/cloudflared --no-autoupdate --config /etc/cloudflared/config.yml tunnel run` (no token in unit)
- Public domain: `191227.xyz` (`git`, `linkding`, `aiomanager`, `milo-api`, `onepace`), plus the intentional Gitea alias `git.vasujain.me`. All other `vasujain.me` tunnel routes/DNS records are removed.
- Old token-managed tunnels `pi-homelab` / `homelab-1` have been deleted from Cloudflare; only `pi-homelab-local` exists.

## Cheat sheet

```bash
# Edit ingress
$EDITOR /home/pi/homelab/cloudflared/config.yml

# Validate before restart ([OK] expected)
cloudflared --config /etc/cloudflared/config.yml tunnel ingress validate
cloudflared --config /etc/cloudflared/config.yml tunnel ingress rule https://example.191227.xyz

# Route DNS (explicit per hostname; overwrite existing record)
cloudflared tunnel route dns --overwrite-dns pi-homelab-local example.191227.xyz

# Reload cloudflared (restart is required for local config changes)
sudo systemctl restart cloudflared
systemctl is-active cloudflared
curl -s http://127.0.0.1:20241/ready

# Smoke test
curl -sS -m 10 -o /dev/null -w '%{http_code}\n' http://127.0.0.1:<port>/
curl -sS -m 15 -I https://<hostname>/

# Logs / status
journalctl -u cloudflared -n 50 --no-pager
docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
sudo ss -tlnp | grep -E ':(9220|9090|9610|17608|17609)\b'
```

## Safety notes

- SSH to the Pi (`pi@192.168.1.50`) is available on the LAN, and Tailscale SSH is also enabled (`ssh pi@100.105.193.56` from a tailnet device). Host OpenSSH is intentionally left enabled; do not disable or purge it unless the user explicitly asks.
- Only Docker services explicitly listed in `docs/INFRASTRUCTURE.md` are routed. Applications live under `projects/` and `setups/`.
- Deleting a DNS record is not supported by `cloudflared` CLI; use the Cloudflare dashboard/API or list the record for the user to remove.
