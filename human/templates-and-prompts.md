# Templates and prompts

The files in `agent/templates/` and `agent/prompts/`. Agents use them automatically when needed, but you can use them yourself too.

## Templates (fill-in forms)

| Template | Use it when… | Who fills it |
|---|---|---|
| `task-brief.md` | You want to hand off a task clearly: goal, done-when, out of scope, context | **You**. Copy it, fill it in and paste it to the agent |
| `plan-step.md` | Writing one step of a build plan | The agent, in planning mode |
| `handoff.md` | A session ends before the work is done. It's saved as `HANDOFF.md` in the project, so the next session can pick up | The agent |
| `decision.md` | Recording an important choice and why it was made (like your saga-orchestration decision) | Either of you |
| `research-report.md` | Saving research you'll want again: the answer, findings, conflicts, sources | The agent, in research mode |

## Prompts (instructions you can trigger)

| Prompt | What it does | How to trigger |
|---|---|---|
| `review.md` | A careful code review where every finding has to be backed by something it ran or by a concrete risk | *"Review this diff using the workstation review prompt"* |
| `debug.md` | Debugging in a fixed order: reproduce, narrow down, explain, fix the cause, prove it, prevent it | *"Debug this using the workstation debug prompt"* |

Coding agents also run `review.md` on their own changes before reporting, when the change is more than a few lines.
