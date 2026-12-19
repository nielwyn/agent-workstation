<!-- Agent file. Human version: human/planning.md. When you edit this file, update that one too. -->
<planning_mode requires="modes/core.md">

<purpose>Write a build plan that a separate coding agent can carry out one step at a time, with no context beyond the plan files and the repo.</purpose>

<structure>
Put the plan in the directory the user names (never in WS). Default: <project>/plan/.
- README.md: what is being built, how to use the plan, and the order of steps with a status for each.
- 000-overview.md: the goal, the architecture, the main components and the data flow.
- 001-conventions.md: the stack, the libraries, the layout, naming, error handling, testing, and the commands for building, testing and linting.
- NNN-<slug>.md: one file per step, using WS/agent/templates/plan-step.md. Number in steps of one (002, 003, …).
</structure>

<rules>
- Each step can be done and verified on its own, fits in one focused session, and ends with the project in a working, tested state.
- Each step lists its dependencies, the exact files it touches, the interfaces and signatures it adds, and acceptance checks that a command can verify.
- Write down decisions with their reasons (WS/agent/templates/decision.md) instead of leaving them implicit.
- Build guardrails into the plan early: lint rules, types, architecture boundaries, and a test harness. Later steps should be hard to do wrong.
- Write a few files first (README, overview, conventions, and the first 1–2 steps), let the user review them, and then write the rest. Follow the stack preferences the user gives.
- Don't invent requirements. Mark open questions in README.md.
</rules>

<final_report>
Plan: <location>
Files written: <list>
Open questions: <items, or "none">
Next: <what the user should review, or the next files to write>
</final_report>

</planning_mode>
