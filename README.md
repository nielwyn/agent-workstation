# agent-workstation

A toolkit that makes any AI agent session work better. It contains no projects.

## Which folder is for whom

| You are…     | Read                                                                        | Don't bother with                        |
| ------------ | --------------------------------------------------------------------------- | ---------------------------------------- |
| **A human**  | **`human/`**: start with [`human/00-start-here.md`](human/00-start-here.md) | `agent/`: dense rules written for agents |
| **An agent** | **`START.md`**, which tells you what to load from `agent/`                  | `human/`                                 |

Each rules file in `agent/` has a readable twin with the same name in `human/`:

| Agent file (dense)                   | Human version (readable)         |
| ------------------------------------ | -------------------------------- |
| `agent/modes/core.md`                | `human/core.md`                  |
| `agent/modes/coding.md`              | `human/coding.md`                |
| `agent/modes/research.md`            | `human/research.md`              |
| `agent/modes/planning.md`            | `human/planning.md`              |
| `agent/stacks/go.md`                 | `human/go.md`                    |
| `agent/templates/`, `agent/prompts/` | `human/templates-and-prompts.md` |
| `agent/guardrails/` (logs)           | `human/maintaining.md`           |

Inspired by Lauren Tan's talk ["All Code Is Slop (Except Mine)"](https://www.youtube.com/watch?v=O_zcc6Xl12g).

## Quick start

Paste this at the start of any agent session:

```
Read agent-workstation/START.md and follow it.
```
