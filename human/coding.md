# Coding mode

Readable version of `agent/modes/coding.md`. It explains each rule and why it exists.

## The big idea

You can trust an agent when its environment (the code, the checks, the verification tools) makes the right thing the easy thing.

### Where to put your effort, most first

| Layer | Examples | Why |
|---|---|---|
| 1. The code itself | Good API design, architecture, clear folder structure | Makes mistakes impossible |
| 2. Static analysis and tests | Lint rules, types, compilers, tests | Catches mistakes automatically, every time |
| 3. Verification | Running the app, screenshots, formal proofs | Shows it really works, and that the agent understood you |
| 4. Prose | AGENTS.md, rules, skills | Only for things that need judgment, because agents can skip text |

---

## The rules, in plain words

### 1. Understand before coding
The agent restates the task in a few lines and reads the nearby code first.
**Why:** your codebase is the agent's biggest input. It copies whatever it sees, tech debt included, so it should copy the *good* patterns, not just the most common ones.

### 2. Fix the real problem
No quick patches such as random timers, retries, swallowed errors, `any` casts or disabled lint rules. If the real fix is too big, the agent stops and tells you.
**Why:** quick patches hide the real problem. The next agent copies them, and they spread.

### 3. No excuse comments
The agent doesn't write comments or notes explaining why a hack is fine.
**Why:** the next agent reads those comments as permission. They also go stale and can't be enforced. A lint rule with a clear error message works better.

### 4. Respect the boundaries
If an architecture rule or a banned API gets in the way, the agent reports it and doesn't work around it.
**Why:** boundaries that are enforced automatically (for example, blocking imports between two layers) mean less to check in code review, but only if agents don't sneak around them.

### 5. Prove it works
The agent runs the tests and the build, runs the actual program, shows the behavior before and after the change, adds a test, and lists what it *didn't* check.
**Why:** looking over evidence (output, screenshots, tests) is faster and more reliable than reading every line yourself.

### 6. Treat corrections as signals
When you correct the agent, it fixes the problem *and* suggests a permanent guardrail. It prefers a code change, then a lint rule, then a test, and writes a rule down only as a last resort. It also shouldn't turn one small correction into a rule for everything.
**Why:** each correction that becomes an automatic check is one less thing you have to review.

### 7. Review with evidence
Every review comment should come from something the agent ran, or point to a specific risk. Vague worries don't count.

### 8. Always end with a report
The report covers what changed, what evidence there is, what wasn't verified, what was assumed, and a suggested guardrail. You can skim it in 10 seconds and decide whether to trust the change.

---

## What *you* should do (the agent can't do this part)

- When the agent suggests a guardrail, actually add it: write the lint rule or change the API.
- When you find a bad pattern, first add a lint rule to stop new copies, then clean up the old ones.
- Ban things that are easy to misuse (for example, React's `useEffect` in product code).
- Build reusable verification tools, such as a script that drives your app and a "feature map" of what's in it.
- Automate (bots and scheduled agents) only *after* all of this. Automating a sloppy process just gets you more slop, faster.
