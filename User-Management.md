# User Management

How HIM handles household members depends on your [[Authentication-Modes|auth mode]].

## Anonymous mode (`AUTH_MODE=none`)

There's only one user — `anonymous` — and they're always admin. No user management.

Incidents are attributed to `anonymous`. Not useful if you want distinct identities.

## Local mode (`AUTH_MODE=local`)

Full user management in the app.

### First-run setup

First visit shows a "Create your admin account" wizard:
- **Username** — short, no spaces (lowercase letters, numbers, underscores, hyphens)
- **Display name** — how the name appears on incidents (e.g., `Amanda` vs username `amanda`)
- **Password** — minimum 4 characters (8+ recommended)

After setup, this user is the first admin.

### Adding more users

As an admin:
1. **Ops → Settings → Users → + Add User**
2. Fill in:
   - **Username** (their login)
   - **Display name** (shown on incidents)
   - **Password** (tell them in a secure channel)
   - **Notify target** (optional — their HA `notify.X` service name if you use HA notifications; see [[Integrations]])
   - **Admin checkbox** — check if they should be able to approve/deny/manage users
3. Save

### User experience (non-admin)

Non-admins can:
- Submit incidents (which get attributed to their display name)
- View incidents they submitted
- Add comments on their own incidents
- See when their incident was resolved

Non-admins cannot:
- See other household members' incidents
- Approve or deny recommendations
- Access settings, audit log, user management, or category/policy editing
- See the "Operations" tab at all

### Password reset

If someone forgets their password:
1. Admin opens **Settings → Users → click the user's row → Edit**
2. Enter a new password in the **Password** field (leaving it blank keeps the current one)
3. Save
4. Admin shares the new password with the user through a secure channel

No email-based password reset flow. This is a family/home-scale app; password reset via admin is fine.

### Disabling a user

No soft-disable flag. Two options:
- **Delete** the user — all their sessions are revoked immediately. Incidents they submitted stay.
- **Demote** from admin if you just want to remove privileges (uncheck the Admin box).

## HA mode (`AUTH_MODE=ha`)

Home Assistant is the source of truth — no user management inside HIM.

### Adding a household member

Each person logs into HA and generates their own long-lived access token:
1. **Profile → Security → Long-Lived Access Tokens → Create Token**
2. Name it `Incident Manager` (or anything)
3. **Copy the token — HA shows it exactly once**

Then the admin creates a per-user Home Assistant dashboard:
1. **Settings → Dashboards → Add Dashboard → Webpage**
2. URL: `https://incidents.yourdomain.com/#token=<their_token>` (or `#admin?token=<token>` for admin users)
3. **Visibility** → restrict to that user only (HA's built-in dashboard visibility control)

### Admin role

HIM reads `is_admin` from HA's user record. Set via HA's **Settings → People → user → Administrator** checkbox.

### Revoking access

Revoke the token in HA (**Profile → Security → delete the token**). HIM's cache expires within 5 minutes, and then they're locked out.

### Per-user notify targets

Since HA usernames aren't known ahead of time, the admin UI lists everyone who has submitted an incident. Set their `notify.X` target there.

## Notifications per user

Regardless of auth mode, each user can have their own HA notification target (e.g., their phone's `mobile_app_amandas_iphone`):

- **Local mode:** set it on the user record (Settings → Users → Edit)
- **HA mode:** set it in Settings → Notification Targets

See [[Integrations#Home-Assistant]] for the full notification flow.
