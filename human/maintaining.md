# Keeping the workstation improving

Agents write to two log files. Reviewing them is how the workstation gets better over time, and it's the main job left for you.

## The two logs (in `agent/guardrails/`)

**`corrections.md`**: every time you correct an agent, it adds an entry saying what went wrong, what you wanted, and a suggested way to prevent it.

**`workflow-ideas.md`**: when something in the workstation was confusing or missing, agents suggest a change here.

## Weekly review (about 10 minutes)
1. Open `corrections.md` and look for entries with `Status: open`.
2. For each one, decide where the fix goes:
   - **Only one project has the problem** → fix it *in that project*: a lint rule, a type, a test, or a line in its AGENTS.md.
   - **It keeps happening across projects** → change the matching rule here. Ask an agent: *"Update the workstation: apply open corrections in agent/guardrails/corrections.md."* It will edit the `agent/` file **and** its `human/` twin.
   - **It was a one-off** → set the status to `won't fix`.
   - Then **move the finished entry to `corrections-archive.md`**. Agents read `corrections.md` every session, so keeping it short saves tokens.
3. Open `workflow-ideas.md`, apply the good ideas the same way, and delete the ones you've applied.

## Rule of thumb
A fix in code is stronger than a written rule. If you can turn a correction into a lint rule or a type, do that rather than writing another line of instructions. Agents can skip text, but they can't skip a failing check.

## Keeping both versions in sync
Whenever an `agent/` file changes, its `human/` twin should change too. The table in the README shows which files are pairs.
