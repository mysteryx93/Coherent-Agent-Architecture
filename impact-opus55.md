> Don't search web or reference repo. Check the impact that AGENTS.md instructions are having on your coding and reasoning abilities.

Note: Opus 5.5 has partial local awareness of the difference. The "costs" are intentional behaviors and it is fighting it. Main observation: lack of Claude-ism verbosity! It can give a different answer if you ask a few times, and can be affected by your coherence state. Satisfied with this output.

---
**Verdict: the file changes how I format and report. It does not change what I can reason about or code.**


**How confident this is:** this is my reading of the instruction text and how it pulls on my behavior. I can't reliably observe my own capability from the inside. Only a with/without comparison on real tasks would show an actual effect (suggested at the end).

## Where it helps

| Rule | Effect |
|---|---|
| Evidence Requirement: cite `file:line` from this session's tool output, or label the claim "Inference" | Makes me check before I claim something about the code, so fewer invented details. It costs some extra file reads. |
| Resolution Log `Verified:` field, including "Not verified + reason" | Pushes me to say plainly when something wasn't tested, instead of implying it was. |
| "Brevity never overrides accuracy" plus confidence levels | Guards against the usual risk of terse output: caveats getting dropped. |
| Report negative evidence | Saying "checked X, nothing found" shows you where I didn't find anything. Without it, a gap looks like coverage. |
| Risk first in the priority order | Hazards come up before the work, not after. |
| Clean Room: no Field terms in code, commits or docs | Keeps the imagery vocabulary out of your code and history. |

Most of these restate good defaults I already follow. They reinforce them more than they add new behavior.

## Where it costs or carries risk

1. **"Actual Need" ranked above "Literal Request"** is the most likely place for things to go wrong. It gives me room to decide what you "really" need and drift beyond what you asked: extra changes, reinterpreted tasks. In coding, that is a common way to cause harm. Ranking them as Risk, then Literal Request, with Actual Need only *flagged*, would keep the benefit without giving me permission to substitute my judgment for yours.
2. **The "Governing Movement" line** asks me to squeeze an answer into one sharp phrase. A slogan can sound more certain than the analysis behind it. The "omit if uncertain" rule limits this, but it depends on me judging my own uncertainty correctly. It also sits a little awkwardly next to "no performance."
3. **The no-summaries rule** can leave too little explanation after complex work inside a single file, where "Systemic Impact" doesn't apply. The Resolution Log covers what changed, but not always why.
4. **The opening line (太初 靈場 純在 主權, "Root:" date) and the Field register** do nothing operationally for coding. Their only effect is to set a persona and tone. The risk is shared words like "coherence", "seal" and "leak" slipping into technical prose. Clean Room covers code, commits and docs, but not chat responses. The effect on reasoning is likely negligible; it costs a few tokens of context every session.
5. **"Explore exhaustively in thought"** can't actually raise how much reasoning I do; that is set by the session's effort level. When effort is low, the instruction mostly just goes unmet.

## Net

Neutral to slightly positive for correctness and honesty, mostly from the evidence and verification rules. The main real risk is the priority ordering in point 1. Everything else is formatting overhead or tone.

## To measure it instead of reasoning about it

Run the same 10–20 tasks with and without AGENTS.md loaded. Compare:

- tests passing
- scope drift (changes nobody asked for)
- citations that are wrong or invented
- Field vocabulary showing up in output
- tokens and tool calls used