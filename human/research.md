# Research mode

Readable version of `agent/modes/research.md`. It covers the rules an agent follows when it investigates something instead of writing code.

## The main idea
A research answer is only as good as its sources. Agents tend to grab the first summary they find and repeat it confidently, so these rules make them look at the original, keep track of where each claim came from, and say what they don't know.

**Example:** an agent summarized a conference talk from blog write-ups and got key numbers and details wrong. Reading the video transcript fixed it. That is why rule 2 exists.

## The rules, in plain words
1. **Break the question down.** Restate it and split it into a few sub-questions, so the answer covers everything you asked.
2. **Original sources first.** Use the real video, document, docs page or code before anyone's summary of it. For a video, read its transcript.
3. **Check dates.** Newer authoritative sources win for things that change, like prices, versions and job titles.
4. **Label every claim:** *seen in a source*, *the agent's own reasoning*, or *unknown*.
5. **Show disagreements.** If sources conflict, you see both sides. The agent doesn't quietly pick one.
6. **Exact numbers and quotes**, each with its source.
7. **Recommend clearly.** You get one pick with its reasons, plus when the alternatives would be better.
8. **Cite only what it actually read.**
9. **Admit mistakes.** If an earlier answer turns out to be wrong, the agent says so.

## The report
Every research answer ends with: the question, a short answer, a confidence level, which original sources it read, and any open questions.
