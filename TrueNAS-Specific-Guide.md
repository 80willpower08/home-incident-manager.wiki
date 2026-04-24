# TrueNAS Scale (Fangtooth+) Deployment Guide

Complete walkthrough of deploying HIM as a Custom App, with the gotchas that tripped me up during the original deployment.

Requirements: **TrueNAS Scale 24.10 (Electric Eel)** or newer. This version switched Apps to native Docker/Docker Compose — which is what Custom Apps use.

## Step 1 — Prepare storage

Create a dataset for the app data.

1. **Datasets** → pick your apps pool → **Add Dataset**
2. Name: `him` (or whatever you prefer)
3. Save

Path will be something like `/mnt/<your-pool>/apps/him`. The TrueNAS Apps system auto-creates an ixVolume for the container, but having a parent dataset keeps things tidy.

## Step 2 — Deploy the Custom App

**Apps → Discover Apps → Custom App**.

The form is broken into sections. Here's every field:

### Application Name
`home-incident-manager` (or `him`, or whatever)

### Image Configuration
| Field | Value |
|---|---|
| Image repository | `80willpower08/him` (or `phnetsoftware/home-incident-manager` for now) |
| Image tag | `oss-latest` (or pin e.g. `0.2.1`) |
| Pull Policy | **Always pull the image** |

### Container Configuration
| Field | Value |
|---|---|
| Hostname | `home-incident-manager` (becomes container name) |
| Entrypoint | (leave empty — image has its own) |
| Command | (leave empty) |
| Timezone | Your timezone |

### Environment Variables

Click **Add** for each row. Copy from your filled-out `.env`:

| Name | Value |
|---|---|
| `AI_PROVIDER` | e.g. `claude-cli` |
| `AUTH_MODE` | e.g. `local` (or `ha` if using HA) |
| *(plus provider-specific keys)* | |
| *(plus optional integrations: `HA_URL`, `PIHOLE_PASSWORD`, etc.)* | |
| `NODE_TLS_REJECT_UNAUTHORIZED` | `0` (only if your LAN services use self-signed certs) |

See [[Configuration]] for the full list.

### Networking
**Ports** — click Add:
| Field | Value |
|---|---|
| Container Port | `3069` |
| Node Port | `3069` (or any free port on TrueNAS) |
| Protocol | `TCP` |
| Host IP | *leave blank* |

**⚠️ Gotcha:** If you set Container Port to something other than `3069`, the app won't respond — it listens on 3069 inside the container. Node Port (external) can be anything.

### Storage Configuration
Click **Add**. Use **ixVolume (Dataset created automatically by the system)** — cleanest option:
| Field | Value |
|---|---|
| Type | ixVolume |
| Dataset Name | `data` |
| Mount Path | `/data` |
| Read Only | off |

(Host Path works too if you want full control. Pick a path under the `/mnt/<pool>/apps/him/data` dataset you created earlier.)

### Portal Configuration (optional but nice)
Makes the app card clickable in the Apps UI:
| Field | Value |
|---|---|
| Portal Name | `Web UI` |
| Scheme | `HTTP` |
| Host | *leave blank* |
| Port | (your Node Port, e.g. `3069`) |
| Path | `/` |

### Resources Configuration ⚠️ IMPORTANT
**Always set limits.** Unbounded containers can OOM the whole NAS.

| Field | Value |
|---|---|
| CPU | `1` (one full core) — **NOT** `1000m`, TrueNAS expects decimal format |
| Memory | `512Mi` (or `256Mi` if you're tight) |

**⚠️ Gotcha:** The CPU field accepts values `0.01` to `20.00`. If you enter `1000m` intending "1000 millicores", TrueNAS interprets it as "1000 CPUs" and refuses to deploy.

### Restart Policy
`Unless Stopped`

### Skip these
- Devices: empty
- Privileged: off
- Capabilities: empty
- Custom User: off (let the container run as its default)
- Host Network: off
- Nameservers/Search Domains/DNS Options: empty
- Labels: empty

### Click Install

Wait ~30 seconds for the container to pull and start. Watch **Apps → Installed Applications** for a green "Running" status.

## Step 3 — First-run setup

Assuming `AUTH_MODE=local`:
1. Open `http://<truenas-ip>:3069`
2. You'll see the "Create your admin account" wizard
3. Username, display name, password → submit
4. You're logged in and looking at the admin queue

Add more users in **Ops → Settings → Users → + Add User**.

## Step 4 — If `AI_PROVIDER=claude-cli`, authenticate Claude once

```bash
docker exec -it ix-home-incident-manager-home-incident-manager-1 claude
```

(The container name is `ix-<app-name>-<hostname>-1` — TrueNAS prefixes it. Run `docker ps` to confirm.)

Inside Claude:
- Type `/login`
- Copy the printed URL, open in a browser, authorize
- Copy the code and paste it back into the terminal
- `Ctrl+D` to exit

Credentials persist in `/data/home/.claude/`.

## Step 5 — HTTPS via Cloudflare Tunnel (optional but recommended)

If you want to access HIM from outside your LAN or embed it in an HA iframe served over HTTPS:

1. [one.dash.cloudflare.com](https://one.dash.cloudflare.com) → **Networks → Tunnels**
2. Select an existing tunnel (or create one)
3. **Configure → Public Hostname → Add a public hostname**
4. Fill in:
   - **Subdomain:** `incidents`
   - **Domain:** `yourdomain.com`
   - **Service Type:** `HTTP`
   - **URL:** `<truenas-ip>:3069`
5. Save

After ~30 seconds: `curl https://incidents.yourdomain.com/api/health` should return `{"status":"ok"}`.

### Restricting access via Cloudflare WAF

If your HIM is public via tunnel but you only want it accessible through your Home Assistant iframe:

1. Cloudflare dashboard → your zone → **Security → WAF → Custom rules**
2. Create rule:
   - **When:** `http.host eq "incidents.yourdomain.com" AND NOT http.referer contains "homeassistant.yourdomain.com"`
   - **Action:** Block
3. Deploy

Some browsers strip the Referer header, which will break the iframe for those users. A safer alternative is Cloudflare Access with email auth.

## Common gotchas

- **Container won't start, "range of CPUs is from 0.01 to 20.00":** you entered `1000m` instead of `1`. Edit the app → fix CPU.
- **"No such container" when trying `docker exec`:** the TrueNAS container name is `ix-<app>-<hostname>-1`. Run `docker ps | grep -i incident` to find it.
- **TrueNAS rebooted itself while HIM was running:** host memory exhaustion. Set a memory limit on the app (512Mi is plenty). Consider adding swap to TrueNAS — zero swap is dangerous.
- **App shows running but UI returns nothing:** port mismatch. Container Port must be `3069`, Node Port is whatever you exposed.
- **Auth gate doesn't go away:** in HA mode, the URL needs `#token=<your_ha_token>`. In local mode, the token comes from a session cookie — make sure you're accessing the same origin.
- **Claude CLI times out:** not authenticated. `docker exec -it <container> claude` → `/login`.

See [[Troubleshooting]] for more.
