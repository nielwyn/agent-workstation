<debug_prompt>
Debug the problem in this order. Don't skip ahead.
1. Reproduce it. Get a command, test or set of steps that shows the bug every time. If you can't reproduce it, gather logs and traces, and say that the bug isn't reproduced yet.
2. Narrow it down. Bisect the inputs, the commits or the code paths until you know where it fails.
3. Explain it. State the root cause in one or two sentences: why the code does this, not just where.
4. Fix the cause. Don't patch the symptom (see the list of symptom patches in WS/agent/modes/coding.md).
5. Prove it. Show that the reproduction now passes, and add it as a regression test.
6. Prevent it. Propose a guardrail that would have stopped this class of bug, using the guardrail layers in WS/agent/modes/core.md.
</debug_prompt>
