# ZEX, Ollama and routines

Three things that already work in HivəMind with no code change: pointing a
bot at ZEX, running small models locally through Ollama, and scheduling a
routine. All configuration, done once per install.

## ZEX (your llama.cpp server)

HivəMind already has a generic OpenAI-compatible server slot, built for
exactly this (local llama.cpp-style servers, Groq, Together, and so on).

**Settings → AI and app keys → OpenAI-compatible API key**

| Field | Value |
|---|---|
| Base URL | ZEX's Tailscale address, e.g. `http://zex.<tailnet>.ts.net:<port>/v1` |
| API key | Whatever ZEX expects; a placeholder value if it checks nothing |

Save it, then assign the model under a bot's own model picker. If ZEX lists
its own models at `/v1/models`, HivəMind reads them automatically; otherwise
set the model name by hand.

## Ollama (local models, today, before the Pis)

Ollama is already wired in as a managed local server (`OllamaServer.tsx`):
start/stop, pull a model, see its status, all from the app.

**Settings → AI and app keys**, or wherever the app's Ollama card is surfaced
(the app detects a running Ollama automatically).

1. Install and start Ollama on this machine if it isn't already
   (`ollama serve`).
2. Pull a small model to test with: `ollama pull llama3.2:3b` or similar.
3. The app's Ollama card lists it; assign it to a bot like any other model.

This is a stand-in for NanoMuse before the Raspberry Pis are wired up: same
delegation pattern (`coordinate_bots`), just running on the desktop instead
of a Pi. No separate integration needed later — once a Pi runs Ollama (or
ZEX) and is reachable over Tailscale, it's the same OpenAI-compatible slot,
just pointed at a different address.

## Routines

No settings UI needed to create one — ask a bot in plain language, in chat:

> Check the Hive board every morning at 9am and post a summary.

The bot turns that into a schedule, confirms the rule, timezone and next
three run times, and the card offers Edit, Pause and Undo. To tune the
schedule by hand afterward: **Automations → Schedule** on that routine, which
offers Monthly, Yearly or a custom cron expression.

For a one-off check rather than a recurring routine ("check CI in 20
minutes"), ask for that directly — the bot uses `check_back` instead and
needs no separate setup.
