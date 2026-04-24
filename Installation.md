# Installation

HIM is a Node.js app with a SQLite database. It ships as a Docker image for `linux/amd64`.

## Docker (most users)

```bash
git clone https://github.com/80willpower08/home-incident-manager.git
cd home-incident-manager
cp .env.example .env
# edit .env
docker compose up -d
```

**Data volume** — the compose file mounts `./data:/data` in the working directory. This holds:
- `incident_manager.db` (SQLite)
- `home/.claude/` if using `AI_PROVIDER=claude-cli` (Claude OAuth tokens)

Back up this directory regularly.

**Upgrading:**
```bash
git pull
docker compose pull           # only if using a tagged image instead of building locally
docker compose up -d --build  # rebuild + restart
```

Migrations run automatically on startup; existing data is preserved.

## Pre-built image

```bash
docker run -d \
  --name him \
  -p 3069:3069 \
  -v $(pwd)/data:/data \
  --env-file .env \
  80willpower08/him:latest
```

(Image name/registry to be updated once the public image is published — currently testing as `phnetsoftware/home-incident-manager:oss-latest`.)

## TrueNAS Scale (Fangtooth+)

See **[[TrueNAS-Specific-Guide]]** for the full Custom App walkthrough with every field.

## Unraid

Community App template: not yet. Manual setup via Docker UI:

| Field | Value |
|---|---|
| Repository | `80willpower08/him:latest` |
| Network Type | `bridge` |
| Port | `3069:3069` |
| Path | `/mnt/user/appdata/him → /data` |
| Variables | Each entry from `.env.example` |

## Synology DSM

Docker add-on from Package Center. Same pattern as Unraid.

## Bare Linux + systemd

```bash
sudo apt install nodejs npm  # or dnf, pacman, etc.

# clone + install deps
git clone https://github.com/80willpower08/home-incident-manager.git /opt/him
cd /opt/him
npm install --omit=dev
cp .env.example .env
sudo nano .env  # fill in

# Optional — install Claude Code CLI if you're using AI_PROVIDER=claude-cli
sudo npm install -g @anthropic-ai/claude-code
claude  # /login once to get OAuth token

# Dedicated user + systemd unit
sudo useradd -r -s /bin/false -d /opt/him him
sudo chown -R him:him /opt/him

sudo tee /etc/systemd/system/him.service > /dev/null <<'EOF'
[Unit]
Description=Home Incident Manager
After=network.target

[Service]
Type=simple
User=him
WorkingDirectory=/opt/him
EnvironmentFile=/opt/him/.env
ExecStart=/usr/bin/node /opt/him/src/server.js
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now him
sudo journalctl -u him -f
```

## Reverse proxy + HTTPS

HIM speaks plain HTTP. Put Caddy / nginx / Traefik / Cloudflare Tunnel in front for TLS.

**Caddy** (simplest):

```
incidents.example.com {
  reverse_proxy localhost:3069
}
```

**Cloudflare Tunnel** — add a public hostname in your tunnel config pointing to `http://<host-ip>:3069`. Cloudflare handles TLS.

See **[[TrueNAS-Specific-Guide]]** section on Cloudflare Tunnels for a worked example.
