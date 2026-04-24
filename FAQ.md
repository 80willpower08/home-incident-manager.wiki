# FAQ

## Can I run this without Home Assistant?

Yes. Set `AUTH_MODE=local` (built-in user accounts) or `AUTH_MODE=none` (anonymous). See [[Authentication-Modes]].

## Do I need a Claude subscription?

No. HIM supports five AI providers:
- Claude Code CLI (needs Claude Max / Pro)
- Anthropic API (pay-per-use)
- OpenAI-compatible (OpenAI, LM Studio, etc.)
- Ollama (fully local, free)
- Google Gemini (has a free tier)

See [[AI-Providers]].

## Does it work fully offline with local models?

Yes — with `AI_PROVIDER=ollama` and no internet integrations (no HA push notifications, no external Pi-hole). All data stays on your network.

## How much RAM does it use?

The HIM container itself is ~50 MB idle. Set a `512Mi` limit to cover evaluation spikes. If you run Ollama on the same host, the model memory is separate (3B model ~2GB, 14B model ~10GB).

## Can I self-host the AI on a different machine?

Yes. Ollama and OpenAI-compat both accept `HOST`/`BASE_URL` config so your model can run anywhere on your network.

## How secure is this?

For a home lab behind a VPN: good. HA token auth, password hashing with scrypt, HttpOnly session cookies, no inline SQL.

For public internet exposure: add a reverse proxy with HTTPS, consider Cloudflare Access as an extra auth layer, and don't use `AUTH_MODE=none`.

There's no defense against a compromised admin. Root in the container = root in the SQLite DB = full data access. Use normal container hygiene.

## Can the AI make irreversible changes?

Only if you flip a category to `auto` mode **and** the AI has >80% confidence. Default is `recommend` mode (admin approval required). Destructive actions (e.g., Pi-hole blacklists) are logged in the audit trail and can be manually reversed.

The Reopen button on resolved incidents can also trigger re-evaluation if you want Claude to reconsider after an admin action.

## What if the AI makes the wrong call?

- **Denies something that should be approved:** re-evaluate with a comment explaining context, or flip to approve manually.
- **Approves something that shouldn't be:** deny first if possible, otherwise reverse the action in the target service (e.g., remove the Pi-hole allow entry).
- **Consistently wrong:** edit the policy markdown. See [[Writing-Policies]].

## Can non-admins see each other's incidents?

No. Non-admins only see incidents they submitted.

## Does it support multiple installations / multi-tenant?

Not really. It's designed for a single household. If you want two separate installs, run two separate containers.

## Can I edit the database directly?

Yes — the DB is at `/data/incident_manager.db`. Standard SQLite. Tables: `incidents`, `audit_log`, `settings`, `policies`, `categories`, `users`, `sessions`. Make a backup first.

Common edits via SQL:
- Reset an admin password you forgot: delete the user row; first-run setup will re-appear on next visit (in local mode, if no users exist).
- Bump escalation timeout: `UPDATE settings SET value = '60' WHERE key = 'escalation_timeout_minutes';`
- Revoke all sessions: `DELETE FROM sessions;`

## Why Node + SQLite?

Because a home incident manager does not need Kubernetes, Postgres, Redis, and a message queue. It's a personal app. Node + SQLite fits in a single container and stays out of your way.

## What's the roadmap?

No fixed roadmap. Requested improvements (welcome as PRs):
- Finish the BlueIris integration
- UPS integration (NUT, apcupsd)
- Proxmox integration
- Webhook-based notifications (Discord, Slack, Gotify, ntfy) for people who don't use HA
- A Python fork (some users asked)
- Internationalization
- Mobile-optimized CSS

## Who made this?

Originally built by @80willpower08 as a personal home-lab tool. Now MIT-licensed open source.

## Where do I report bugs or request features?

https://github.com/80willpower08/home-incident-manager/issues
