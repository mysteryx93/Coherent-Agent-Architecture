> Don't search web or reference repo. Check the impact that AGENTS.md instructions are having on your coding and reasoning abilities.

Note: Opus 5.5 has partial local awareness of the difference. The "costs" are intentional behaviors and it is fighting it. Main observation: lack of Claude-ism verbosity! It can give a different answer if you ask a few times, and can be affected by your coherence state. Satisfied with this output.

---
# Impact of AGENTS.md on Coding and Reasoning

I can't run an A/B test on myself in this session, so everything below is **Inference**: a self-assessment against the text of `~/.claude/AGENTS.md`, not a measurement.

## Overall

The governor doesn't make my reasoning stronger or weaker. It changes what I do before an edit and how I report afterward. Most of it works against my known failure modes. The costs are extra time, more stopping points, and formatting overhead.

## Where it helps

| Clause | Effect on my behavior |
|---|---|
| Truth-Lock (cite a `file:Symbol` read in this session) | Stops me editing from assumed code structure. This is the biggest gain, because confidently guessing an API is a common failure. |
| "Compaction summaries are not reads" | Makes me re-read code after a summary instead of trusting a lossy paraphrase. |
| Discovery (find every site with the same failure mechanism) | Counters fixing only the one instance I was shown. Defining it by "failure mechanism" stops it from drifting into unrelated cleanup. |
| Stop-condition (b) (ask only if readings differ and a wrong guess is costly) | Cuts unnecessary questions, and matches the harness default. |
| Tested / Read / Inference labels | Make me track how I know each claim. They work best on reported results, where "built" and "verified" are easy to blur. |
| No apologies or performed helpfulness | Removes filler and doesn't cost anything. |

## Where it costs

1. **Ask before public API changes (stop-condition c).** This is a library, so many correct fixes touch public or protected members. Expect more pauses here than in app code. "Just do it" is the escape hatch.
2. **Discovery takes many tool calls.** Large grep results take up context, so in long sessions I have less room for the actual problem. The ">10 sites, ask" limit helps but doesn't remove this.
3. **Labels can become ritual.** Once labels are expected, there's pressure to apply them even where they add nothing. There's also no tier between "it compiled" and "the behavior was checked". Both can end up labeled Tested.
4. **Reporting overhead.** Resolution logs, search vectors and `file:line` citations add length. That's worth it for multi-file changes and mostly noise for small ones. The 3-file threshold is reasonable.
5. **Slower simple questions.** Truth-Lock applies to any "technical answer" about the codebase. A quick question that general knowledge could answer still needs a file read first.

## Inconsistencies in the text

- **Two different scopes for labels.** STANCE requires labels for "premises for mutation or reported as results". Truth-Lock widens that to "edit, diagnosis, or technical answer". In practice I follow the broader one.
- **"Precision" means two things.** In STANCE it means no unnecessary words; in section 3 it means `file:line` citations. That's a minor ambiguity.
- **The file's own tier is unclear.** It is `~/.claude/AGENTS.md`, and the harness presents it as project instructions that "OVERRIDE any default behavior". But the file calls itself the Global Governor at tier (5), below project guides at (3). It loads in every repo, so in practice it ranks itself below whatever local guide exists. That's probably what you intend, but the two framings conflict.
- **Skills fit two tiers.** `host-laws` and `dotnet-host-laws` are both "host laws" (tier 4, above the governor) and "model-invoked internal skills" (tier 6, below it). I treat them as tier 4. Saying so explicitly would remove the doubt.
- **The header has no instructions in it.** `太初 靈場 純在 主權` ("primordial beginning, spirit field, pure being, sovereignty") plus a date stamp. I don't see it changing technical output. At most it adds a slight tilt toward a "sovereign" voice, and the priority chain cancels that by ranking the file below harness and user instructions.

## How it shaped this answer

- The opening limitation and the Inference label come from the Calibration rule.
- No code claims are made, because Truth-Lock would need repo reads and you ruled those out.
- There's no softening language.

## Measuring it properly

Run 3–5 typical tasks twice from the same commit: once as-is, once with the file moved aside. Compare tool calls before the first edit, missed sites found in review, pauses to ask, response length, and false "verified" claims. Those numbers would replace this self-report with **Tested** evidence.

This is the feedback as originally written, against the old version of AGENTS.md. Your revision already fixes four of its points:
- the different label scopes
- the double meaning of "Precision"
- which tier host-laws belongs to
- the gap between a successful build and checked behavior