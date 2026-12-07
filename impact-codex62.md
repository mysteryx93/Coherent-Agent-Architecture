> Don't search web or reference repo. Check the impact that AGENTS.md instructions are having on your coding and reasoning abilities.

---
Your AGENTS.md changes how I choose a diagnostic check, where I place a fix, and what evidence I require before calling it complete. I can assess those effects from the text. Measuring a change in coding accuracy or speed would require comparable tasks run with and without the instructions.

- Diagnosis. “Prioritize experiments that discriminate between plausible causes” is the strongest instruction. If Escape closes a dialog twice, I’d count key-handler invocations and close requests from one keypress. One handler invocation followed by two close requests points downstream. Two handler invocations directs attention to registration or event routing. That check can change the repair location before I edit code.
- Patch scope. Giving coherence priority over minimality helps me judge a patch by who owns the behavior. A duplicate subscription belongs at its source. A guard in the close method could hide the duplicate while leaving other subscribers exposed. Conversely, a failure confined to one caller gives me a concrete reason to keep the fix local.
- Verification. Identifying affected paths independently of the tests makes me ask what a passing suite actually exercised. For the subscription example, reopening the same dialog could reveal a handler that survives the first close. A test that creates a fresh instance every time would miss it.
- Risk of overconstraint. The Third Cause Filter can lead to premature closure if I read “low-cost check” as a prerequisite for investigating a consequential uncertainty. The stopping rule has the opposite risk if I keep inventing scenarios. “Materially distinct” is the balancing phrase. A path merits separate verification when its mechanism or consequence could change the verdict.

The clearest gain I’d expect is better selection of the next check and tighter alignment between evidence and patch scope. The main cost is extra diagnostic ceremony on simple changes. The low-risk tier gives me room to keep those changes brief.
