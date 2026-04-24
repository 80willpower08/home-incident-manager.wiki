# AI Providers

HIM supports five AI backends via `AI_PROVIDER`. Pick based on cost, privacy, and speed.

## Summary

| Provider | Value | Good for | Cost model |
|---|---|---|---|
| Claude Code CLI | `claude-cli` | You have Claude Max / Pro | Included in subscription |
| Anthropic API | `anthropic` | Direct API access to Claude | Pay-per-token |
| OpenAI-compatible | `openai` | OpenAI, LM Studio, vLLM, Together, Groq, etc. | Provider-specific |
| Ollama | `ollama` | Fully local, private | Free (your hardware) |
| Gemini | `gemini` | Google's free tier | Free tier, then pay |

## Common settings

```
AI_MODEL=<provider-specific>
AI_TEMPERATURE=0       # deterministic triage
AI_MAX_TOKENS=2048
```

## `claude-cli` — Claude Code CLI

Uses the `claude` binary and your Claude account's OAuth.

**Config:**
```
AI_PROVIDER=claude-cli
CLAUDE_CLI_PATH=claude   # optional — path to claude binary
```

**Setup:**
1. Install Claude Code CLI (handled automatically in the Docker image — baked in)
2. One-time interactive login inside the container:
   ```bash
   docker exec -it <container_name> claude
   ```
   Inside Claude: type `/login`, copy the URL, sign in, paste the code back. `Ctrl+D` to exit.
3. Credentials persist in `/data/home/.claude/` (mounted volume)

**Gotcha:** the CLI hangs waiting for stdin if something goes wrong. HIM times out after 2 min and escalates the incident.

## `anthropic` — Anthropic API

Direct REST to `api.anthropic.com`.

**Config:**
```
AI_PROVIDER=anthropic
ANTHROPIC_API_KEY=sk-ant-...
AI_MODEL=claude-sonnet-4-6     # or any current Anthropic model
```

Get an API key at https://console.anthropic.com. API keys and the Claude Max subscription are separate billing.

## `openai` — OpenAI-compatible endpoints

Works with OpenAI itself, LM Studio, vLLM, text-generation-webui (OAI plugin), Together, Groq, Fireworks, anyscale — anything that speaks OpenAI's chat completions API.

**Config — OpenAI:**
```
AI_PROVIDER=openai
OPENAI_API_KEY=sk-...
OPENAI_BASE_URL=https://api.openai.com/v1    # default
AI_MODEL=gpt-4o-mini
```

**Config — LM Studio (local):**
```
AI_PROVIDER=openai
OPENAI_BASE_URL=http://host.docker.internal:1234/v1
OPENAI_API_KEY=not-needed-locally
AI_MODEL=llama-3.2-3b-instruct
```

**Config — Together AI:**
```
AI_PROVIDER=openai
OPENAI_BASE_URL=https://api.together.xyz/v1
OPENAI_API_KEY=...
AI_MODEL=meta-llama/Llama-3.1-70B-Instruct-Turbo
```

## `ollama` — local models

Pull a model (`ollama pull llama3.2`), point HIM at the Ollama host.

**Config:**
```
AI_PROVIDER=ollama
OLLAMA_HOST=http://host.docker.internal:11434   # or http://<host-ip>:11434 for remote
AI_MODEL=llama3.2
```

**Model recommendations for incident triage:**

| Model | Size | Notes |
|---|---|---|
| `llama3.2` | 3B | Fast, fine for clear policy-matching decisions |
| `qwen2.5:14b` | 14B | Better reasoning, handles ambiguity well |
| `mistral-small` | 22B | Solid middle ground |
| `gpt-oss:20b` | 20B | Strong JSON output discipline |

The smaller the model, the more explicit your policy markdown needs to be. See [[Writing-Policies]].

## `gemini` — Google Gemini API

**Config:**
```
AI_PROVIDER=gemini
GEMINI_API_KEY=AIza...
AI_MODEL=gemini-2.5-flash   # default — fast and inexpensive
```

Get an API key at https://aistudio.google.com/apikey. Has a generous free tier.

## Verifying your provider is working

After configuring, hit the detailed health endpoint:

```bash
curl http://localhost:3069/api/health/detailed | jq .integrations.ai_provider
```

You should see `{ "name": "<provider>", "available": true, "model": "<model>" }`.

Then submit a test incident. If evaluation takes >60s or the result is escalated with an AI-related error, check:
- API key validity
- Model name is correct for the provider
- For Ollama: model is pulled (`ollama list`)
- For local-CLI: Claude is authenticated (`docker exec -it <container> claude /status`)

## Switching providers

Change `AI_PROVIDER` in `.env`, restart. No migration needed. Existing incidents stay as-is; new incidents use the new provider.
