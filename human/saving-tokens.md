# Saving tokens

How to stretch a limited plan (like Claude Pro) without getting worse results. The agent side is already handled: `agent/modes/core.md` has a `token_budget` section that every session loads. The rest is up to you.

## What the agent does automatically
- Scales its process to the task. Small fixes get a short restatement, one check and a short report.
- Searches before reading, and reads only the lines it needs.
- Keeps command output short, and runs narrow tests before the full suite.
- Batches tool calls, and edits files instead of rewriting them.
- Doesn't start subagents unless you ask.
- Stops after two failed attempts instead of retrying endlessly.
- Writes no preamble, no recaps and no repeated summaries.

## What you can do (biggest savings first)

1. **Start fresh between unrelated tasks.** Every message resends the whole conversation, so a long chat gets more expensive with each turn. In Claude Code, `/clear` starts over, and `/compact` shrinks a long session you want to continue.
2. **Pick the right model.** In Claude Code, switch with `/model`. Use a smaller model (Sonnet, or Haiku for simple edits) for routine work, and save the biggest model for hard design or debugging.
3. **Be specific up front.** Name the files, the goal and what counts as "done" (`agent/templates/task-brief.md` helps). A vague request leads to exploring, guessing and redoing, which is the most expensive outcome.
4. **Only load the workstation when it helps.** For a quick question or a one-line fix, skip `START.md`. Don't `@`-import the whole workstation into a global `CLAUDE.md`, or every session pays for it.
5. **Turn off tools you aren't using.** Every connected MCP server (browser, docs, Drive and so on) adds its tool descriptions to each request. In Claude Code, use `/mcp` to disable the ones you don't need.
6. **Paste only what matters.** Give the 20 relevant lines of an error or log, not 2,000.
7. **Plan, then execute.** For bigger work, get a plan first (planning mode), approve it, and then run each step in a fresh session using `HANDOFF.md`. That's cheaper than one giant session.
8. **Keep the logs short.** Agents read `agent/guardrails/corrections.md` every session. After you apply an entry, move it to `corrections-archive.md`, which agents never read.

## What not to cut
Don't tell the agent to skip tests or verification to save tokens. A wrong change that you have to debug later costs far more than the check would have.
