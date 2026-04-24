# HIM Wiki

Welcome to the **Home Incident Manager** wiki.

HIM is a self-hosted, AI-powered incident manager for home labs. Household members submit issues, an AI triages them, and you (the admin) approve or let it auto-resolve. This wiki walks through everything from "I just heard about this" to "I've got it in production with a local LLM and per-user notifications".

## Quick links

- **[[Getting-Started]]** — 5-minute overview, pick an auth mode, pick an AI provider
- **[[Installation]]** — Docker, TrueNAS, Unraid, Synology, bare Linux
- **[[Configuration]]** — every env var with examples
- **[[Authentication-Modes]]** — anonymous, local accounts, Home Assistant tokens
- **[[AI-Providers]]** — Claude CLI, Anthropic API, OpenAI-compatible, Ollama, Gemini
- **[[Integrations]]** — Pi-hole, Plex, Home Assistant, BlueIris
- **[[User-Management]]** — adding household members, admin vs non-admin
- **[[Writing-Policies]]** — how to structure policy markdown for good AI decisions
- **[[TrueNAS-Specific-Guide]]** — the TrueNAS Scale Custom App walkthrough with every gotcha
- **[[Troubleshooting]]** — what to check when things go sideways
- **[[FAQ]]** — common questions

## Philosophy

- **No cloud required**. Run with local Ollama models and zero external calls if you want.
- **Small blast radius**. Single Node.js process, single SQLite file, fits in 256 MB RAM.
- **Home Assistant is optional**. Nice when you have it, totally skippable if you don't.
- **Readable code**. No frameworks. Vanilla HTML/CSS/JS on the frontend, Express + better-sqlite3 on the backend.
