# Authentication Modes

HIM supports three auth modes. Set via `AUTH_MODE=<mode>` in `.env`, or leave as `auto` to let HIM pick based on what you've configured.

## `none` — anonymous

No login, every request is a synthetic admin user named `anonymous`.

**When to use:**
- Testing / first-time installation
- Single-user deployments
- Trusted LAN, no one else has network access
- HIM sits behind another auth layer (Cloudflare Access, reverse proxy basic auth, etc.)

**Don't use if:**
- You expose HIM to the internet directly
- Multiple household members need distinct identities in incident history
- You need per-user notifications

Setup:
```
AUTH_MODE=none
```

Or just don't set `HA_URL`, don't create any local users — auto-detect will land on `none`.

## `local` — built-in user accounts

Username + password with salted scrypt-hashed storage. Sessions via HttpOnly cookies. Users managed through the admin UI.

**When to use:**
- Family setup with distinct accounts
- You don't have Home Assistant (or don't want to couple auth to it)
- Self-contained — no external identity provider

Setup:
```
AUTH_MODE=local
```

First visit to the web UI shows a "create admin account" wizard. After that, sign in with username + password. Admins can add more users in Ops → Settings → Users.

**Password storage:**
- Algorithm: scrypt (N=16384, r=8, p=1)
- 16-byte random salt per user
- 32-byte hash output
- Timing-safe comparison

**Sessions:**
- 32-byte random token, stored in `sessions` table
- 30-day sliding expiry
- HttpOnly cookie, `SameSite=Lax`, `Secure` on HTTPS
- Invalidated on logout, user deletion, or session sweep

**Revoking access:**
- Delete the user → kills all their active sessions
- Or change their password → old sessions are not invalidated automatically (yet), but the user can't use old passwords

## `ha` — Home Assistant tokens

Each user generates an HA long-lived access token. The token IS their identity. HIM validates every request against HA's WebSocket `auth/current_user` endpoint. Admin role comes from HA's user flag.

**When to use:**
- You already run Home Assistant
- You want HA to be the source of truth for who's an admin
- Households that share HA already

Setup:
```
AUTH_MODE=ha
HA_URL=https://homeassistant.yourdomain
HA_TOKEN=<long-lived token for server-side notify calls>
```

Each household member:
1. HA → Profile → Security → Create Token
2. Copy the token
3. Admin pastes it into the iframe URL: `https://incidents.yourdomain/#token=<paste>`
4. Save the dashboard

Validation is cached server-side for 5 minutes per token (reduces load on HA). If you revoke a token in HA, it stops working within 5 minutes on HIM's end.

**Demoting someone from admin in HA** — within 5 minutes they lose the Ops tab and admin actions. Their existing incidents stay.

## Comparison

| | none | local | ha |
|---|---|---|---|
| Setup effort | zero | 30s (first-run wizard) | per-user token generation in HA |
| Identity | single "anonymous" user | display_name from users table | HA user's name |
| Admin role | everyone admin | `is_admin` column | HA admin flag |
| Revocation | n/a | delete user | revoke HA token |
| Session storage | n/a | DB sessions + HttpOnly cookie | no sessions; validated per request with cache |
| Multi-user | no | yes | yes |
| External dependency | none | none | HA must be reachable |

## Mixing modes

You can't run two modes at the same time, but you can migrate between them:

- `none` → `local`: set `AUTH_MODE=local` and restart. First-run wizard appears.
- `local` → `ha`: set `AUTH_MODE=ha` and add HA_URL. Existing local users sit in the DB (ignored) but are retained — you can flip back.
- `ha` → `local`: flip `AUTH_MODE`, restart. First-run wizard appears if no local users exist.

Your incident history (with the actor names baked in) is preserved across mode switches.
