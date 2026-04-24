# Configuration

Everything is env vars. Start from `.env.example` and fill in what applies.

## Required

| Var | Example | Notes |
|---|---|---|
| `AI_PROVIDER` | `claude-cli` | One of `claude-cli`, `anthropic`, `openai`, `ollama`, `gemini` |

That's it for required. HIM runs with just this, in anonymous mode.

## Auth

| Var | Example | Notes |
|---|---|---|
| `AUTH_MODE` | `auto` (default) | `auto`, `none`, `local`, or `ha`. See [[Authentication-Modes]]. |

Auto-detect logic:
- `HA_URL` set → `ha`
- else if local users exist in DB → `local`
- else → `none` (and a warning is logged)

## AI provider

Common optional settings honored by all providers:

| Var | Default | Notes |
|---|---|---|
| `AI_MODEL` | provider-specific | Model identifier |
| `AI_TEMPERATURE` | `0` | Lower = more deterministic |
| `AI_MAX_TOKENS` | `2048` | Response cap |

Provider-specific — see [[AI-Providers]] for all of these in context:

- Claude CLI: `CLAUDE_CLI_PATH`
- Anthropic API: `ANTHROPIC_API_KEY`
- OpenAI-compatible: `OPENAI_API_KEY`, `OPENAI_BASE_URL`
- Ollama: `OLLAMA_HOST`
- Gemini: `GEMINI_API_KEY`

## Home Assistant (optional)

Used for two purposes:
1. Auth (if `AUTH_MODE=ha` or auto-detected)
2. Push notifications (via `HA_NOTIFY_ADMIN` and the per-user targets in the Settings UI)

| Var | Example | Notes |
|---|---|---|
| `HA_URL` | `https://homeassistant.yourdomain` | Base URL of your HA instance |
| `HA_TOKEN` | `eyJhbGc...` | Long-lived access token for **server-side** notify calls. Any HA user's token works. |
| `HA_NOTIFY_ADMIN` | `mobile_app_your_phone` | Service name minus `notify.` prefix |

Per-user notify targets are set in the admin UI, not env vars.

## Integrations (all optional)

| Var | Notes |
|---|---|
| `PIHOLE_URL`, `PIHOLE_PASSWORD` | Pi-hole v6 only |
| `PLEX_URL`, `PLEX_TOKEN` | Plex Media Server |
| `BLUEIRIS_URL`, `BLUEIRIS_USER`, `BLUEIRIS_PASS` | Placeholder — module still in progress |

See [[Integrations]] for setup per service.

## Server

| Var | Default | Notes |
|---|---|---|
| `PORT` | `3069` | HTTP port |
| `DB_PATH` | `./incident_manager.db` | SQLite file. Set to `/data/incident_manager.db` in containers. |

## TLS

| Var | Notes |
|---|---|
| `NODE_TLS_REJECT_UNAUTHORIZED` | Set to `0` only if your LAN services (Pi-hole, etc.) use self-signed certs. Do **not** set in production. |

## Diagnostic endpoint

`GET /api/health/detailed` returns the active AI provider, which integrations think they're configured, memory, and uptime. Useful for first-run verification.

```bash
curl http://localhost:3069/api/health/detailed | jq
```

## Reloading config

Env vars are read at process start. After changing `.env`, restart the container:

```bash
docker compose restart
```

The SQLite DB in `/data` survives; only the process restarts.
