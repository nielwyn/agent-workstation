# Start here

## What this is
A set of rules and templates that any AI agent can load at the start of a session to work more carefully: fixing real problems instead of patching symptoms, proving its work, citing real sources, and learning from your corrections.

The idea: you can trust agents when their environment makes the right thing the easy thing.

## How to use it

**1. Start a session.** Paste this as your first message:
```
Read ~/Documents/agent-workstation/START.md and follow it.
```
The agent replies with something like *"Workstation loaded: core + coding + go"*, so you know it worked.

**2. Optional: choose the mode yourself.** Add the mode to that message:
- `… — coding mode`: it will change code
- `… — research mode`: it will investigate or answer questions, without changing code
- `… — planning mode`: it will write a step-by-step build plan

If you don't name one, the agent works out the mode from your request.

**3. Work normally.** At the end of each task the agent gives you a short report: what it did, its evidence, what it didn't check, and a suggested guardrail.

**4. Correct it when it's wrong.** The agent fixes the problem, suggests a way to prevent it, and logs it in `agent/guardrails/corrections.md`.

**5. Every week or so, review the logs.** See [`maintaining.md`](maintaining.md).

## What's in `human/`
| File | What you'll learn |
|---|---|
| [`core.md`](core.md) | Rules for every session: honesty, corrections, communication |
| [`coding.md`](coding.md) | How the agent writes and proves code |
| [`research.md`](research.md) | How the agent researches and cites |
| [`planning.md`](planning.md) | How the agent writes plans for other agents |
| [`go.md`](go.md) | Go-specific defaults |
| [`templates-and-prompts.md`](templates-and-prompts.md) | The fill-in templates and reusable prompts, and when to use each |
| [`maintaining.md`](maintaining.md) | How to keep the workstation improving |
| [`saving-tokens.md`](saving-tokens.md) | How to stretch a limited plan without hurting results |

## Three rules of the workstation
1. **No projects inside it.** Your plans and notes live in each project's own folder.
2. **Agents can only add to the two log files.** They can't rewrite the rules unless you ask.
3. **You win.** Your instructions, and a project's own rules, override the workstation.
