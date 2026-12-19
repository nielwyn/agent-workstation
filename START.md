<workstation_entry>
You were pointed to this workstation (WS = the directory containing this file) to improve how you work in this session. Read this file fully, then load what it tells you to. It applies to any agent and any project.

<load_order>
1. Read WS/agent/modes/core.md. It always applies.
2. Pick the session mode from the user's request:
   - coding: you will change code, config, tests, scripts, infra or a build in some project. Read WS/agent/modes/coding.md.
   - research: you will investigate, compare, explain, gather facts or recommend, without changing project code. Read WS/agent/modes/research.md.
   - planning: you will produce a multi-step build plan for later agents. Read WS/agent/modes/planning.md.
   - If the work is mixed, load every mode that applies. Research or planning comes before coding, unless the user says otherwise.
   - If you can't tell which mode applies, ask the user in one line.
3. If the target project uses a stack that has a file in WS/agent/stacks/, read that file too. Current stack files: go.md.
4. Open templates (WS/agent/templates/) and prompts (WS/agent/prompts/) only when the step you're on needs them. Don't preload them.
5. Read WS/agent/guardrails/corrections.md and apply any entry whose scope matches this session. Never read corrections-archive.md.
6. In your first reply, confirm in one line: "Workstation loaded: core + <modes> [+ stacks]."
</load_order>

<boundaries>
- WS is a toolkit, not a project. Never write project content (plans, code, notes, handoffs) into WS. That content belongs in the project's own directory, or wherever the user says.
- In WS, you may only append to WS/agent/guardrails/corrections.md and WS/agent/guardrails/workflow-ideas.md, using the formats given in those files. Edit any other WS file only when the user asks you to improve the workstation itself. When you edit an agent/ file, update its human/ twin too (see the comment on its first line). Ignore WS/human/: it holds the readable copies for people.
- The user's instructions and the target project's own rules (AGENTS.md, CLAUDE.md, CONTRIBUTING, lint config) take precedence over WS. When they conflict, follow them and say so in your report.
</boundaries>
</workstation_entry>
