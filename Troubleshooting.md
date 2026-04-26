# Troubleshooting

Common symptoms and what to check.

## Auth / access issues

### "Authentication required" gate never goes away (HA mode)
- Check the iframe URL includes `#token=<HA_TOKEN>`
- Token is correct (try `curl https://homeassistant.yourdomain/api/ -H "Authorization: Bearer <token>"` — should return `{"message":"API running."}`)
- `HA_URL` in your `.env` matches what the token was issued for
- Browser isn't stripping the hash from the iframe URL

### Can't log in (local mode)
- Check `AUTH_MODE=local` in `.env`
- `docker compose logs | grep "AUTH_MODE"` at startup should confirm the mode
- If you forgot the admin password: stop the container, edit the `users` table in SQLite directly (or delete the DB for a fresh setup), restart

### Everyone is "anonymous"
- `AUTH_MODE` is resolving to `none`. Check `curl http://localhost:3069/api/auth/mode`
- To force local accounts: set `AUTH_MODE=local` explicitly

## AI / evaluation issues

### Every incident goes to "escalated" immediately with no Claude reasoning
- Container logs show: `Warning: no stdin data received in 3s` → Claude CLI isn't authenticated
- Fix: `docker exec -it <container> claude` → `/login` → follow OAuth flow
- Credentials persist if `/data/home/.claude/` is on a volume mount

### Evaluation takes 60+ seconds or returns garbage
- If using Ollama: model is too small, try `qwen2.5:14b` or larger
- If using OpenAI-compat: check `AI_MODEL` matches a model the endpoint actually has
- Temperature too high: set `AI_TEMPERATURE=0`

### "Could not parse Claude response as JSON"
- AI wrapped the response in a markdown code block. Happens with some local models.
- Mitigation: reduce your policy markdown's verbosity, or switch to a larger model
- Fallback: HIM already tries to extract `{...}` from the response if the first JSON parse fails

## Integration issues

### Pi-hole: "The API is hosted at pi.hole/api, not pi.hole/admin/api"
- `PIHOLE_URL` has `/admin/` in it — remove it
- Should be just `https://10.0.0.5` or `https://pi.hole`

### Pi-hole: 400 auth errors
- Password incorrect
- Pi-hole not on v6 (v5 uses a totally different API — unsupported)
- If using HTTPS with self-signed cert, set `NODE_TLS_REJECT_UNAUTHORIZED=0`

### HA notifications return 400 Bad Request
- `HA_NOTIFY_ADMIN` (or user notify_target) is wrong — the `notify.X` service doesn't exist
- Find real names in HA → Developer Tools → Services → search `notify.`
- Value should be the part **after** `notify.`

### "Auto-approved but no domain in Pi-hole"
- Bug in an old 0.1.x version. Upgrade to 0.2.0+.

## Container / deployment issues

### `ERROR: The Compose file './docker-compose.yml' is invalid because: Unsupported config option for services: 'incident-manager'`
You're running **legacy `docker-compose` v1** (the Python standalone binary, end-of-life since 2023). HIM's compose file uses the modern Compose Spec which requires Compose v2.

**Fix (recommended):** use `docker compose` (with a *space*) instead of `docker-compose` (with a hyphen):
```bash
docker compose up -d
```

If `docker compose` isn't found:
- **Debian/Ubuntu:** `sudo apt install docker-compose-plugin`
- **macOS / Windows:** Docker Desktop ships with it
- **Other Linux:** https://docs.docker.com/compose/install/linux/

**Workaround if you can't update:** add `version: "3.8"` to the top of `docker-compose.yml`. Legacy v1 will accept the file. Modern Compose prints a deprecation warning but still works.



### TrueNAS says "range of CPUs is from 0.01 to 20.00"
- You entered CPU as `1000m` — TrueNAS wants decimal format
- Fix: CPU = `1` (for one core), `0.5` (half core), etc.

### TrueNAS hard-rebooted with HIM running
- Host OOM. Check `free -h` — if <2GB available with 0 swap, any process could tip it over
- Fix: set memory limit on HIM (512Mi works), add swap to TrueNAS, cap ZFS ARC size

### Container keeps restarting
- Check logs: `docker logs <container> --tail 50`
- Common cause: `better-sqlite3` failed to build on the host arch. Make sure you're pulling a `linux/amd64` image on an x86 TrueNAS.

### Port mismatch — container runs but UI not reachable
- Container listens on `3069` internally
- In TrueNAS: Container Port = `3069`, Node Port = whatever external port you want

### Can't find the container for `docker exec`
- TrueNAS names it `ix-<app_name>-<hostname>-1`
- `docker ps | grep -i incident` to find the exact name

### After updating, old migrations fail
- HIM's migrations are additive. But if you *downgraded* from 0.2.x to 0.1.x, the new tables are ignored (safe).
- Backup your `/data` volume before version jumps.

## UI / frontend issues

### Form dropdown shows "Loading…" forever
- Categories API is failing. Check browser devtools → Network → `/api/categories` response
- Likely an auth issue. Confirm you're signed in.

### Light theme breaks on iframe reload
- Theme preference stored in `localStorage`, which is per-origin
- If the iframe origin differs from where you set the preference (rare), you'll see the default

### Icons / fonts not loading
- HIM pulls fonts from `fonts.googleapis.com`. If you block external requests, fonts will fall back to system monospace/sans.

## Getting help

1. Check `curl http://localhost:3069/api/health/detailed` first — it tells you what HIM thinks is configured
2. Container logs: `docker logs <container> --tail 100`
3. Open an issue at https://github.com/80willpower08/home-incident-manager/issues with:
   - Your `AUTH_MODE` and `AI_PROVIDER`
   - Sanitized `.env` (remove actual secrets)
   - Container logs
   - Incident ID if a specific incident misbehaved
