# Planning mode

Readable version of `agent/modes/planning.md`. Used when you ask an agent for a build plan that other agents will carry out later.

## What you get
A folder in your project (default: `plan/`) containing:

| File | Contents |
|---|---|
| `README.md` | What's being built, the order of steps, and the status of each |
| `000-overview.md` | Goal, architecture, main parts, how data flows |
| `001-conventions.md` | Stack, libraries, folder layout, naming, testing, and the commands to run |
| `002-…`, `003-…` | One file per step |

Each step file has the same sections: **Goal, Depends on, Files, Interfaces, Tasks, Acceptance, Out of scope**. A coding agent can open one step file and finish it without reading anything else.

## The rules it follows
- Each step is small enough for one session, and leaves the project working and tested.
- Acceptance checks are commands you can run, not vague goals.
- Decisions are written down with their reasons.
- Guardrails come early: lint rules, types and a test setup, so later steps are hard to get wrong.
- **It writes only the first few files** (README, overview, conventions and one or two steps) and waits for your review before writing the rest.
- It doesn't invent requirements. Open questions go in the README.

## Tip
After the plan is approved, start each coding session with:
```
Read ~/Documents/agent-workstation/START.md and follow it — coding mode. Do plan/003-*.md.
```
