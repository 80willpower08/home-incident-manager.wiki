# Integrations

Every integration is **optional**. HIM's core is standalone — submit, evaluate, manage — and each integration plugs in when configured.

## Home Assistant

### Authentication
See [[Authentication-Modes#ha]].

### Push notifications
HA is the notification transport. Users receive push notifications on their phones via HA's mobile app service.

Config:
```
HA_URL=https://homeassistant.yourdomain
HA_TOKEN=<any long-lived token>    # used for server-side notify.X calls
HA_NOTIFY_ADMIN=mobile_app_your_phone   # admin events (review, escalated, failed)
```

Per-user notification targets (where resolutions are sent) are configured:
- **Local mode:** on the user row (Settings → Users → Edit → Notify Target)
- **HA mode:** Settings → Notification Targets (admin UI lists every submitter found in incidents)

### Finding notify service names
HA → **Developer Tools → Services** (or "Actions" in newer HA) → search `notify.`. The string after the dot is what HIM wants (e.g. `notify.mobile_app_amandas_iphone` → value: `mobile_app_amandas_iphone`).

Test with the **Test** button in Settings → Notification Targets.

### Events that fire notifications

| Event | Target |
|---|---|
| New incident submitted | Admin |
| Claude recommends an action | Admin |
| Incident escalated (auto or Claude gave up) | Admin |
| Auto-approved + resolved | Admin + submitter |
| Action failed (execution error) | Admin |
| Admin approves recommendation | — (the submitter sees resolved notification when the action completes) |
| Admin denies recommendation | Submitter |
| Admin manually closes incident | Submitter |
| Someone else comments on your incident | Submitter |

### HA REST command for auto-filed incidents
Let HA automations file incidents automatically. Add to HA's `configuration.yaml`:

```yaml
rest_command:
  him_create_incident:
    url: "https://incidents.yourdomain.com/api/incidents"
    method: POST
    headers:
      Authorization: "Bearer <an-HA-user-token-for-automation>"
      Content-Type: "application/json"
    payload: >
      {
        "title": "{{ title }}",
        "description": "{{ description | default('') }}",
        "type": "{{ type }}",
        "severity": "{{ severity | default('medium') }}"
      }
```

Example automation:
```yaml
automation:
  - alias: "HIM: camera offline"
    trigger:
      platform: state
      entity_id: binary_sensor.front_door_camera
      to: "unavailable"
      for: "00:02:00"
    action:
      service: rest_command.him_create_incident
      data:
        title: "Front door camera offline"
        type: "blueiris"
        severity: "medium"
```

## Pi-hole v6

HIM supports **Pi-hole v6** specifically (the v5 → v6 API changes were extensive).

```
PIHOLE_URL=https://10.0.0.5
PIHOLE_PASSWORD=<app-password-preferred>
```

### App passwords (recommended)

Don't use your Pi-hole web admin password directly. Create an app password:
1. Pi-hole web admin → **Settings → Web Interface → Application Passwords**
2. Create one named `HIM`
3. Use that in `PIHOLE_PASSWORD`
4. If compromised, revoke it without rotating your main password

### What HIM can do

| Capability | Endpoint |
|---|---|
| Look up if a domain is in allow/deny lists | `/api/domains/exact/<domain>` |
| Get recent query log | `/api/queries` |
| Add to allow list (exact match) | `POST /api/domains/allow/exact` |
| Add to deny list (exact match) | `POST /api/domains/deny/exact` |

Claude's action_params for Pi-hole incidents include:
- `domain` — the target domain (required)
- `category` — Claude's categorization of the domain (optional, informational)

### Self-signed cert on LAN

If Pi-hole is on HTTPS with a self-signed cert:
```
NODE_TLS_REJECT_UNAUTHORIZED=0
```

## Plex

Diagnostic-only. Shows active sessions, transcoder decisions, server health.

```
PLEX_URL=http://10.0.0.10:32400
PLEX_TOKEN=<your-plex-token>
```

**Finding the token** — https://support.plex.tv/articles/204059436-finding-an-authentication-token-x-plex-token/

Plex doesn't have a safe programmatic restart API, so action execution is limited to diagnostics for now.

## BlueIris

Placeholder. Config is honored but the service module is a stub — incidents escalate rather than execute. Contributions welcome.

```
BLUEIRIS_URL=http://blueiris.local:81
BLUEIRIS_USER=admin
BLUEIRIS_PASS=<password>
```

## Network diagnostics

No config needed. Uses `ping`, `nslookup`, `traceroute` from the container. Automatically available when a `network`-category incident is submitted.

## Adding your own integration

See the repo's `CONTRIBUTING.md#adding-an-integration`. Each service module exports:
- `diagnose(incident)`
- `act(incident, evaluation)`
- `isConfigured()`
