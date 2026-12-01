# Guide: browser chat only

For people who use **ChatGPT / Claude.ai / Gemini / similar** in the browser.  
No MCP, no `AGENTS.md`, no `/compact`, no CLI formatters.

**Core (why + figures):** [NOTES.md](../NOTES.md) · **Map:** [MAP.md](./MAP.md) · **Prompts:** [EXAMPLE-PROMPTS.md](../EXAMPLE-PROMPTS.md) (link sections; do not paste full fences here).

## Do this week (browser)

1. **New chat per unrelated task** — same as core P2.
2. **Short always-on instructions** — Project / custom instructions stay thin (P4).
3. **Pick the cheap model first** — frontier only when the ask is hard (P3).
4. **Paste less** — failing error slice, not the whole log (P7/P8).
5. **Ask for short answers** — bullets / STE100 / “no preamble” (P9). Simplify after the hard answer, not as always-on.
6. **Check usage in the product UI** — don’t retype “how many tokens?” every turn (see NOTES Meter for CLI meters; browser = vendor usage page; DeepSeek web/app shows a per-turn token card in a gray test, NOTES Meter).

## How each big idea shows up here

Use the [MAP](./MAP.md). Browser column only. One-liners:

| If you feel… | Do this | Core |
| --- | --- | --- |
| Thread is a junk drawer | New chat; optional 5-line handoff | P2, P6 |
| Model is narrating forever | “Bullets. No preamble. STE100.” | P9 → EXAMPLE-PROMPTS |
| You keep pasting the same rules | Move rules to Project instructions (short) | P4, P5 |
| Bill spiked after a huge paste | Stop dumping files; quote spans | P7, P8 |
| Side research flooded the main chat | Second chat → paste summary only | P10 |
| Several bots share one chat | One main bot routes work; skip group rooms | P10 |
| A bot routine checks apps on a timer | Use an event trigger | P10 |

## What this guide does **not** cover

CLI agents, MCP, `/compact`, formatters, DCP, Agent Teams — see [cli-agents.md](./cli-agents.md) and NOTES.

## Weekly refresh

New facts go into **NOTES / SOURCES once**. Update this file only if a **browser lever** changes (e.g. a product gains Projects / model router). Never copy a new % into this guide.

Last edit: 2026-12-01.
