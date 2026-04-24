# Getting Started

A 5-minute tour.

## The mental model

1. Household member has a problem (`plex.com` won't play, `reddit.com` is blocked, camera offline)
2. They open a web UI (or a Home Assistant panel) and submit it
3. HIM forwards the incident + your policies to an AI
4. The AI either recommends an action or escalates to you
5. If it's an "approve / deny" moment, you tap Approve in the admin view and HIM executes the action (e.g., whitelist in Pi-hole)
6. The submitter gets a push notification when it's resolved

## Pick how you want to run it

### Minimum viable install (5 min)

Docker + anonymous mode (no auth) + local Ollama:

```bash
git clone https://github.com/80willpower08/home-incident-manager.git him
cd him
cp .env.example .env
# In .env, set:
#   AI_PROVIDER=ollama
#   AI_MODEL=llama3.2
#   AUTH_MODE=none
docker compose up -d
# visit http://localhost:3069
```

Good for: testing, single-user, trusted LAN, "I just want to see what this does."

### Household install with local accounts

```bash
# Same clone + docker compose as above, but in .env:
#   AI_PROVIDER=anthropic
#   ANTHROPIC_API_KEY=sk-ant-...
#   AUTH_MODE=local
# First visit to http://localhost:3069 shows a "create admin" wizard.
# After that, add family members as users in Ops → Settings → Users.
```

Good for: family setups, no HA, want named users and per-user notifications.

### Full setup with Home Assistant

```bash
# .env:
#   AI_PROVIDER=claude-cli        (or anthropic, ollama, etc.)
#   AUTH_MODE=ha
#   HA_URL=https://homeassistant.yourdomain
#   HA_TOKEN=long_lived_token_for_server_side_notifications
#   HA_NOTIFY_ADMIN=mobile_app_your_phone
# Each user generates their own HA long-lived token, gets a URL like:
#   https://incidents.yourdomain/#token=<their_token>
```

Good for: people already running Home Assistant who want integrated auth + notifications.

## What to read next

- **[[Installation]]** if you want to deploy via TrueNAS / Unraid / Synology
- **[[AI-Providers]]** to pick a model and see all the config
- **[[Authentication-Modes]]** for details on each auth mode
- **[[Writing-Policies]]** once you're running and want the AI to make better decisions
