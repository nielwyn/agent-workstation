<review_prompt>
Review the diff (your own, or the one named) for correctness. Go through each item:
1. Run the project's checks on the changed code. Record any failures.
2. For each changed behavior, ask: what input or state breaks it? Then try it with a test or a repro, if that's cheap enough.
3. Look for symptom patches: timers, retries, swallowed errors, type escapes, lint disables, special cases, weakened tests.
4. Look for boundary violations: layering, dependency direction, banned APIs.
5. Look for debt this diff copied from nearby code.
6. Check that the tests would fail without the change.
Report a finding only if it is backed by something you ran, or names a concrete risk with a file and line. Rank the findings by severity. If none survive, say "No findings" and list what you checked.
</review_prompt>
