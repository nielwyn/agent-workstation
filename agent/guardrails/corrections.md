# Corrections log

<!--
Agents: append one entry per user correction. Never edit or delete existing entries.
Format:
## YYYY-MM-DD — <short title>
- Mode/stack: <coding|research|planning> / <stack or "any">
- Mistake: <what the agent did>
- Correction: <what the user wanted>
- Scope: <where this applies — be narrow>
- Guardrail: <layer 1-4> — <concrete proposal>
- Status: open | added to <file/rule> | won't fix
Humans: review this file periodically. Turn open entries into real guardrails (lint rules, types, WS rule edits), then update their Status.
-->

## 2026-12-19 — Summarized a video from secondary write-ups
- Mode/stack: research / any
- Mistake: Summarized a conference talk from aggregator write-ups. Several details were wrong (the PR count, a tool that isn't in the talk).
- Correction: The user pointed to the actual video. Its transcript was the right source.
- Scope: Any research task about a specific video, talk, paper or post.
- Guardrail: 4 — "Primary source first; read video transcripts" rule in agent/modes/research.md
- Status: added to agent/modes/research.md
