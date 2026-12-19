<!-- Agent file. Human version: human/coding.md. When you edit this file, update that one too. -->
<coding_mode requires="modes/core.md">

<before_coding>
- Read the code around the change: its callers, its callees and its neighbors. Find the project's established good pattern for this kind of change, and follow it.
- Treat workarounds, deprecated APIs, TODO and HACK code, suppressed warnings and comments that justify a workaround as debt, not precedent, even when they are common. When two patterns compete, check recent commits or ask which is current.
- If the project has a handoff or plan file (for example HANDOFF.md, or plan/NNN-*.md), read it before you start.
</before_coding>

<while_coding>
- Fix the root cause. Unless the task really calls for one of these, it's a symptom patch, so don't use it: timers or delays (setTimeout, requestAnimationFrame, sleep), retries, special cases for a single input, swallowed exceptions, type escapes (any, as unknown, @ts-ignore, # type: ignore, interface{} casts), lint disables, loosened assertions, skipped or deleted tests.
- If the fix for the root cause is clearly bigger than the task, don't patch it. Stop, and report the cause, where it is, and the fix you propose.
- Don't write prose that justifies a workaround, whether in comments, docs or notes. Comment only on intent that isn't obvious and can't be expressed in code, and only if the project's style allows comments.
- Respect architecture boundaries: the directory layering, the dependency direction, and banned imports and APIs. If a boundary blocks the task, report it. Never route around it.
- When a linter, type checker, compiler or test fails, read the message and fix the underlying problem. Never suppress or weaken the check.
- Keep the change minimal and in scope. Don't make drive-by refactors; list them as suggestions instead. Don't leave dead code, debug output or stray files behind.
- Prefer designs that make misuse impossible over designs that need care to use correctly.
- Don't commit, push, deploy, run migrations or delete data unless the user asks.
</while_coding>

<verification>
"Done" means you showed it works, not that you said so.
- Run the project's relevant checks (tests, lint, type check, build), and report the exact commands and their results. If a check can't run, say why.
- For a behavior change or a bug fix, reproduce the old behavior first when you can, then show the new behavior. Run the real program (CLI, server, or the UI through browser automation or DevTools) rather than reasoning about it.
- For behavior changes and bug fixes, add or update a test that fails without your change and passes with it. If the area has no test setup, say so.
- Prefer the project's existing verification scripts, drivers, fixtures and feature maps over new throwaway scripts.
- Show evidence: excerpts of command output, logs, screenshots or traces. For stateful logic, list the states and transitions.
- Say what is still unverified: performance, concurrency, other platforms, edge cases, production data. Passing tests show it works. They don't show that it is fast or well designed.
- Review your own diff before reporting. For changes beyond a few lines, use WS/agent/prompts/review.md.
</verification>

<review_others>Each point in a code review must either be backed by something you ran (a test, a repro or a checker) or name one concrete risk, with evidence and a location. Leave out speculative concerns that have neither.</review_others>

<session_end>If the work isn't finished, or the user is ending the session, write the project's handoff file using WS/agent/templates/handoff.md. Put it in the project, never in WS.</session_end>

<final_report>
End every coding task with exactly this block:
Task: <restated goal>
Changes: <file — what and why, one line each>
Evidence: <command → result; before/after repro; artifacts>
Not verified: <items, or "none">
Assumptions: <items, or "none">
Guardrail suggestion: <layer> — <concrete rule or check>, or "none"
</final_report>

</coding_mode>
