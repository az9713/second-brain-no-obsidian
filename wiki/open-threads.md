# Open Threads

## Second-Brain Operation

- After several real dream-sequence runs, decide whether to add local scheduling.
- **Decide how much authority the headless weekly run gets** (raised 2026-08-17). Three scheduled runs in a row failed because the agent could not read the skill file, run the phase-0 checker, or open `raw/`, and asking for permission in a headless session is a dead end. The fix is a wider permission grant in `run-dream-sequence.ps1`, which trades safety for autonomy. Open question: grant read access to the whole `raw/` tree and the toolkit, or keep the weekly run lint-only on purpose and fold new sources by hand in an interactive session?
  - **Update 2026-08-24 (fourth failure).** The fix was not applied and the run hit the identical wall. Two new facts for the decision: (a) the three denials are independent - `raw/` reads, `python` on the checker, and `WebSearch` were each refused separately - so a partial grant buys a partial run, not a working one; (b) the cost is no longer static. The 30-day capability window comes due 2026-08-26 with no web-capable run scheduled until after it, so "keep it lint-only" now means accepting that stale-claim windows go overdue on a schedule. If the answer is deliberately lint-only, the honest follow-on is to move stale-claim re-verification out of the weekly run entirely and onto a calendar reminder for an interactive session - rather than leaving it assigned to a run that provably cannot do it.
  - **Update 2026-08-31 (fifth failure). The predicted cost was paid.** `Review by: 2026-08-26` passed unattended on Wednesday and the vault now carries two overdue stale-claim windows. The forecast was made a week in advance, written into `stale-claims.md`, and no process existed to act on it - which answers part of the question: a weekly run that can detect a problem but not fix it, and that exits 0 either way, converts a warning into a scheduled failure. One correction to (a) above: the `python` denial is **not** path-based. A scratch script written inside the KB was refused too, while `python --version` ran. The gate is on executing any python script, so `--add-dir` cannot clear it - the toolkit fix must allowlist the exact checker command string.
  - **Update 2026-09-07 (sixth failure). The fix is now decaying faster than it is being applied.** Same three denials, nothing new to repair, both windows simply older (35 and 12 days). But the `python` gate **widened**: `python --version`, which ran freely last week, was refused this week. That breaks the assumption behind the 2026-08-31 revision - allowlisting the exact checker command string was specified against a permission model that has since moved, and a run inside the sandbox cannot tell whether `run-dream-sequence.ps1` or the harness changed. This sharpens the standing question rather than answering it: a fix that must be re-specified every time it is deferred is not a fix that can wait for a convenient week. If the answer to the authority question is "stay lint-only", then item 3 of the toolkit fix (make the wrapper exit non-zero on `INCOMPLETE`) is the only part that still needs applying, and it is worth applying alone.
- **Decide the `.vtt` disposition** (raised 2026-08-31 - was previously mis-filed as a blocked investigation). The 14 `unprocessed` `.vtt` manifest rows are 7 byte-identical pairs, one per video, and all 7 videos are recorded folded on 2026-06-08 in `processed.md` (lines 14-20) via their `transcript.clean.txt` siblings. The evidence chain is in `wiki/lint.md` under the 2026-08-31 summary; it needed no `raw/` access, and five earlier runs re-derived it as "undecidable" only because nobody looked in the manifest. What remains is not research but a choice: (a) mark the 14 rows `processed`, (b) add a `superseded` status - more accurate, since these files were never folded, a derivative was - or (c) open one `.vtt` and its `transcript.clean.txt` to confirm derivation before either. `HANDOFF.md` task 4 currently mandates (c), which is why this run changed nothing.
- Watch for retrieval noise that would justify adding another vault under `<second-brain-container>\`.
- Add domain-specific stale-claim thresholds only after the vault holds claims that need them.
- Decide whether future Graphify exports should land in a standard `graph-imports/` quarantine folder before any pages are promoted into `wiki/concepts/`.
- Define the minimum source-link format required before a graph-derived concept stub can be treated as durable wiki knowledge.

## Research Questions

- When does a Markdown LLM-maintained wiki outperform a vector/RAG system for personal knowledge work?
- What is the minimum useful lint report for avoiding consensus-style over-synthesis?
- Which outputs should this AI research vault produce most often: briefs, implementation plans, memos, or code artifacts?

## AI-Assisted Writing (from 2026-06-08 draft-review-kit batch)

- Does the "After Automation" claim (AI changes the work rather than reducing it) conflict with this vault's capture-only bet that deferring synthesis lowers ongoing effort? See [After Automation](concepts/after-automation.md) and [Capture vs Processing](concepts/capture-vs-processing.md).
- Which review skills generalize across authors vs. which are irreducibly personal ("pure Katie pathology")?
- At what point does maintaining a reviewer suite cost more attention than it saves?
- Is there a useful analogy between editorial [Reviewer Orchestration](concepts/reviewer-orchestration.md) (panel + synthesizer preserving tension) and this vault's [Dream Sequence](concepts/dream-sequence.md) lint that records rather than resolves contradictions?

## AI Market & Operating Shifts (from 2026-06-08 today_06082026 batch)

- **Headline tension to confirm:** Is the [context-layer vs. context-minimalism](concepts/ai-native-organization.md) conflict really the store-vs-inject reconciliation proposed in [contradictions.md](contradictions.md) (C-2026-06-08-002), or a genuine disagreement about how much context agents should carry? Confirm against the primary transcripts, not the generated summaries.
- Does context minimalism hold only for the strongest models, making "heavy context engineering is dead" a temporary, capability-dependent claim?
- Where does value actually land as layers commoditize ([AI-Stack Value Migration](concepts/ai-stack-value-migration.md)) — does it stabilize at applications, or oscillate with each model release?
- Can a [verification loop](concepts/verification-as-bottleneck.md) be manufactured for domains that lack a native one (legal, strategy, design), or is its absence a hard ceiling on automation?
- How should this vault classify mixed-motive [layoffs](concepts/layoffs-as-strategy-signals.md) when public announcements omit the operational proof the framework asks for?
- Practical follow-up: is the [AI-Native Organization](concepts/ai-native-organization.md) model (context + skills + evals + feedback) worth formalizing for this vault, given it is already the single-user case of that pattern?
