# Adding / removing a service behind Cloudflare Tunnel

Architecture: **direct cloudflared YAML routing** — no reverse proxy, no wildcard DNS/ingress.
Each hostname must be explicitly routed in `cloudflared/config.yml` and have its own DNS record.

## Adding a new HTTP service

1. **Pick a loopback port** that is free on the Pi:
   ```bash
   sudo ss -tlnp | grep ':<PORT>\b' && echo 'in use' || echo 'free'
   ```
   Existing tunnel ports: `9220` gitea, `9090` linkding, `9610` aiomanager, `17608` milo-api, `17609` onepace. Reserve a new one (e.g. next free in `17xxx` range).

2. **Write the compose file** (under `projects/<name>/` for personal apps or `setups/<name>/` for infra) with a **loopback-only** port binding. Keep the port number free of IP addresses so `${VAR}` overrides stay valid:
   ```yaml
   services:
     myapp:
       image: myapp:latest
       container_name: myapp
       restart: unless-stopped
       ports:
         - "127.0.0.1:17610:8080"   # loopback only; NEVER "17610:8080" or "0.0.0.0:..."
       env_file:
         - .env
       volumes:
         - ./data:/data
   ```
   - Never add `0.0.0.0:` bindings for web apps.
   - For external apps that need their public URL (OAuth callbacks, etc.), set it in `.env` (e.g. `PUBLIC_URL=https://myapp.vasujain.me`).
   - Keep secrets in `.env` (ignored by git); add safe defaults to `.env.example`.

3. **Start locally and verify before touching the tunnel:**
   ```bash
   cd /home/pi/homelab/projects/<name>   # or setups/<name>
   docker compose up -d
   docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
   curl -sS -m 10 -o /dev/null -w '%{http_code}\n' http://127.0.0.1:17610/
   ```

4. **Add an explicit ingress rule** in `/home/pi/homelab/cloudflared/config.yml`, **above** the final `- service: http_status:404` catch-all:
   ```yaml
     - hostname: myapp.vasujain.me
       service: http://127.0.0.1:17610
   ```
   Notes:
   - HTTPS origin with a self-signed cert: add `originRequest: { noTLSVerify: true }` under the rule.
   - WebSockets/SSE work over `http://` automatically; no extra option.
   - Non-HTTP protocols: use `ssh://localhost:22`, `tcp://localhost:5432`, `unix:/path.sock`; SSH rules are currently not exposed.
   - Do **not** add `*.vasujain.me` wildcards.

5. **Create the explicit DNS route** (Cloudflare CNAME → tunnel; proxied):
   ```bash
   cloudflared tunnel route dns --overwrite-dns pi-homelab-local myapp.vasujain.me
   ```

6. **Validate and restart cloudflared** (required for config changes):
   ```bash
   cloudflared --config /etc/cloudflared/config.yml tunnel ingress validate
   cloudflared --config /etc/cloudflared/config.yml tunnel ingress rule https://myapp.vasujain.me
   sudo systemctl restart cloudflared
   systemctl is-active cloudflared
   curl -sS -m 5 http://127.0.0.1:20241/ready   # -> {"status":200,"readyConnections":4,...}
   ```

7. **Smoke test through Cloudflare:**
   ```bash
   curl -sS -m 15 -o /dev/null -w '%{http_code}\n' https://myapp.vasujain.me/
   ```
   Expect your app's status (200/302). First request may take a second for DNS propagation.

8. **Document and commit**:
   - Add the service to the route table in `docs/INFRASTRUCTURE.md`.
   - `git add` only the compose file, `cloudflared/config.yml`, docs (not `.env`/data):
     ```bash
     cd /home/pi/homelab
     git add cloudflared/config.yml docs/INFRASTRUCTURE.md projects/<name>/docker-compose.yml
     git commit -m "Add <name> tunnel service"
     ```

## Removing a service

1. Stop and remove the container: `cd <compose dir> && docker compose down` (add `--volumes` only if data should go too).
2. Remove its `hostname:` block from `cloudflared/config.yml`.
3. Validate + restart cloudflared (same commands as step 6). Confirm `curl https://<hostname>/` now fails (typically Cloudflare 502/1033) or returns the tunnel catch-all.
4. Remove the DNS CNAME in Cloudflare Dashboard → DNS → Records (the `cloudflared` CLI cannot delete DNS records). If the user provides an API token, do it via API.
5. Remove the row from `docs/INFRASTRUCTURE.md` and commit the config/doc changes.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| `502 Bad Gateway` through the public hostname | Container down, wrong port, or origin only bound to a different address; test `curl http://127.0.0.1:<port>/` on the Pi |
| `404` from Cloudflare Tunnel with plain text | No matching ingress rule (fell through to `http_status:404`) — check `cloudflared tunnel ingress rule https://host` |
| `530` / `1033` Cloudflare error | DNS record points to a tunnel with no active connectors, or DNS missing — check `cloudflared tunnel info pi-homelab-local` and the DNS record target |
| Local `curl` works but public fails | DNS record not created/updated, or cloudflared not restarted after config edit |
| Config error on restart | Run `cloudflared --config /etc/cloudflared/config.yml tunnel ingress validate`; check `journalctl -u cloudflared -n 50 --no-pager` |

Useful checks:
```bash
cloudflared tunnel list
cloudflared tunnel info pi-homelab-local
curl -s http://127.0.0.1:20241/metrics | grep -E 'cloudflared_tunnel_ha_connections|cloudflared_tunnel_total_requests'
sudo journalctl -u cloudflared -n 50 --no-pager
```
