# Guide: CLI / coding agents

For **Claude Code, Cursor, OpenCode, Codex, Copilot Agent**, and similar.  
Depth lives in core — this file is the door + map, not a second encyclopedia.

**Start here:** [NOTES.md](../NOTES.md) (Do this week + Top patterns + Savings cheat sheet).  
**Map:** [MAP.md](./MAP.md) · **Modes:** [MODE-MATRIX.md](../MODE-MATRIX.md) · **Orch:** [ORCH-CASES.md](../ORCH-CASES.md) · **Prompts:** [EXAMPLE-PROMPTS.md](../EXAMPLE-PROMPTS.md) · **Jev:** [TYPESAFE-JEV.md](../TYPESAFE-JEV.md).

## Do this week (CLI)

Follow NOTES **Do this week** exactly (MCP off, clear/compact, meter, dense+format-once, route before frontier). That checklist is the single ops list — not repeated here.

- Claude Code: learn `/rewind` vs `/compact` vs `/clear`; tune `/autocompact` if you miss manual compact. See [MAP](./MAP.md) P6.
- Claude Code on Bedrock/Vertex/Foundry/gateway: 1M is default — opt out via `CLAUDE_CODE_DISABLE_1M_CONTEXT=1` or `/autocompact 200k` (per model). See [MAP](./MAP.md) P6.
- Claude Code 2.1.334+: auto-compact now runs near 400K on most 1M models. Keep it for long sessions on a plan; `/autocompact 1m` restores the full window. See [MAP](./MAP.md) P6.
- Claude Code 2.1.335+: if you see "Autocompact is thrashing" and it names CLAUDE.md, trim that file first. See [MAP](./MAP.md) P4 and P6.
- Claude Code 2.1.336+: status-line `used_percentage` now counts against the auto-compact window. Codex 0.174.0+: `/status` shows live usage and rate limits. See NOTES Meter.
- Own agent loop or API harness: keep the date out of the system prompt, cap tool output once, and append rule or tool changes (Gemini `system_input`). See NOTES P5.
- API billing on Haiku: `/model haiku` then `/autocompact 100k` (per model, including Haiku subagents). See [MAP](./MAP.md) P3 and P6.
- Claude Code idle compaction (2.1.299+): long idle sessions auto-compact. Turn it off in `/config` when full detail matters. If you are about to hit a usage limit, `/compact` first — idle compaction does not run during a lockout. See [MAP](./MAP.md) P6.
- Claude Code meter: check `/usage` warnings; OTel users split cache writes by 5m / 1h; 2.1.319+ gateway users without a spend limit also get spend for today/week/month. See NOTES Meter.
- Claude Code fork mode is on by default (terminal, `-p`, SDK, desktop, VS Code). Forks reuse the parent cache. See [MAP](./MAP.md) P10.
- Noisy build / test output: one global `PreToolUse` hook filters it in every project (Cursor, Claude Code, Codex). See [MAP](./MAP.md) P8.
- Cline 4.1.x on Anthropic: check that cache reads grow during tool loops; the breakpoint can stay on the first prompt. See NOTES P5.
- Claude Code: run `/doctor prompt-audit` to find outdated rules in CLAUDE.md and skills (Anthropic, 8 Dec 2026). See NOTES P4.
- Own agent harness: after any rule, tool or effort change, check that the first call of each turn still reads almost all of the last prompt from cache. See NOTES P5.
- Own CLI or MCP tool: read your agents' transcripts for repeat pipes, then add limit flags and a "showing N of M" line. See NOTES P8.

## How to use the map

| Need | Open |
| --- | --- |
| What to do in *this* product mode (Ask/Plan/Debug) | [MODE-MATRIX.md](../MODE-MATRIX.md) |
| One agent vs multi | [ORCH-CASES.md](../ORCH-CASES.md) + NOTES Pattern 10 |
| Pasteable STE100 / MCP-off / clear cards | [EXAMPLE-PROMPTS.md](../EXAMPLE-PROMPTS.md) |
| Codex: Astra for plan/review, Sol for leaf | [MAP.md](./MAP.md) row P-AS · [ORCH Case 12](../ORCH-CASES.md#case-12-astra-plans-sol-implements-brad-groux) |
| Browser-only coworker | [browser-chat.md](./browser-chat.md) |

CLI column of [MAP.md](./MAP.md) = the action. NOTES = the why and the attributed %.

## Weekly refresh

Add scout deltas to **SOURCES** and pattern/cheat-sheet changes to **NOTES** once. Touch this guide only for new **CLI levers** (new slash command, mode name). Ban twin copies of quotes/%.

Last edit: 2026-12-09.
