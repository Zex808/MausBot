# Tim input protocol

A living brief for the project and a fixed syntax for other Tims (other Claude sessions, or people
briefed the same way) to add input. Edit this file in place as the project changes. Keep items short.

## Project brief

| Name | What it is | Repo | Status |
| --- | --- | --- | --- |
| OpenMausBot (MausBot) | Open-source chat app where each bot is a real agent. Base for the build. | `Zex808/MausBot` (fork of `milind-soni/OpenMausBot`, Apache 2.0) | Base, not yet rebranded |
| Tailscale Vault ("Volt") | Android app + Raspberry Pi/Linux WebDAV server over Tailscale. Personal drive on your own tailnet. | `Zex808/ScaledBackTails` | Plan and TODO written; app code is mostly the starter template |
| ZEX | Local model app, llama.cpp with hot-swap. **Unconfirmed.** | Best guess: `Zex808/localmind-android` ("Open Mind"), which is on-device llama.cpp with load and unload, no hot-swap | Needs confirmation |

### What the base already has (read from code, not yet run)

- Tailscale: status checks, a tailnet listener, `tailscale serve` fronting, phone pairing over the tailnet.
- Local models: Ollama detection and model facts, and an OpenAI-compatible "Other" server path for llama.cpp.
- Known gap: `onThisNetwork()` in `server/drivers/openai-compat.ts` does not count Tailscale 100.x addresses or `*.ts.net` names as local. Those servers miss local-model handling.
- No model lifecycle control: nothing unloads models or swaps them.

### Open questions

- Q-001: What exactly is ZEX? Repo, and how does the swap work: restart, a router, or one port per model?
- Q-002: Should local models (ZEX-style) be the first build, ahead of the Tailscale Vault integration?
- Q-003: Which of your machines run local models, and are they on the tailnet?

## Syntax

One block per item. Blocks are plain text, so they paste anywhere.

```
[TIM-INPUT]
id: TI-<YYYYMMDD>-<NN>
from: <name or handle>
topic: local-models | tailnet | vault | ui | rebrand | ops | other
type: idea | risk | question | answer | decision | done
priority: low | med | high
refs: <file path, URL or item id, optional>
body: <one to ten lines of plain text>
[/TIM-INPUT]
```

Rules:

1. `id` is unique. Questions are `Q-NNN`. An answer names the question it answers in `refs`.
2. `type: decision` is only for choices the user has made. Everything else is a suggestion.
3. Say what you verified and what you inferred: `[Fact]`, `[Reasoning]` or `[Speculation]` at the start of `body`.
4. Do not paste secrets, keys, tokens, Tailscale auth keys or addresses in a block. Say "key needed" and stop.
5. Keep `body` to ten lines. For more, link a file in `docs/plans/` and put the detail there.

## Prompt for other Tims

Paste this to another Claude session, with the project brief above attached:

```
You are giving input to the project described in the attached brief (docs/plans/tim-input-protocol.md).
Read the brief and the open questions. Then reply only with [TIM-INPUT] blocks using the syntax
in that file. Do not edit any file, push anything, or change settings.
Use type: question when you need a fact from the user. Use type: idea for suggestions.
Mark each claim [Fact], [Reasoning] or [Speculation]. Never include secrets or keys.
If you cannot check something, say so in its block and stop there.
```

## How the main session uses this

- Read every `[TIM-INPUT]` block, merge the ones that repeat, and add decisions to the brief.
- Answer `Q-` items from the code where you can. Ask the user only what the code cannot settle.
- When a block needs something only the user's machine has, the session may request that machine
  through its remote-computer tool. The user approves each request.
