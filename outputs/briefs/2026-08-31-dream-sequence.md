# Dream Sequence Report - 2026-08-31

**Run type:** lint-only (phases 3-7). Phases 0-2 were blocked, not empty.
**Run status:** INCOMPLETE against the run contract. The phase-0 invariant checker could not execute, at the start or at the end.
**Invoked by:** the weekly `Claude-Dream-Sequence` scheduled task, 2026-08-31T16:45:02 (`.ignore/dream-sequence-task.log`, last line).

## Summary

- New raw files processed: **0** - blocked. The `raw/` tree was unreadable again.
- Wiki pages created: **0**.
- Wiki pages updated: **4** - `wiki/stale-claims.md`, `wiki/lint.md`, `wiki/log.md`, `wiki/open-threads.md`.
- Lint findings: **0 repairs needed**, **2 overdue stale-claim windows** (up from one), **1 question closed** (the `.vtt` backlog), **1 corrected diagnosis** (the `python` gate), **1 systemic finding** (fifth consecutive blocked scheduled run).
- Deferred actions: re-verify the 5 market and 6 capability claims; decide the `.vtt` disposition; fix the toolkit launch flags.

## The short version

Two things happened this week, and only one of them was on the calendar.

The scheduled one: the second stale-claim window went overdue on Wednesday, exactly as last week's report predicted, in the exact manner it predicted. The vault now carries two overdue windows instead of one. That is not a surprise - it is a forecast being paid out, which is worse, because it means the warning worked and nothing downstream of the warning did.

The unscheduled one is more useful. **The `.vtt` backlog was never blocked.** For five runs it has been recorded as an undecidable hypothesis awaiting `raw/` access. This run answered it in about four minutes using files that were sitting inside the knowledge base the whole time. The rows were not marked processed - there is a standing instruction not to, and one honest gap remains - but the item stops being a weekly re-investigation and becomes a decision the user can make in one line.

The general lesson is the one worth carrying: "blocked by a missing capability" was an assumption, inherited unexamined across four consecutive reports, and it was wrong. Each run read the previous run's conclusion and re-derived it rather than re-testing it.

## Phase 0 - invariant checker: DID NOT RUN

The contract: run `python ~/second-brain/scripts/check-invariants.py`, repair any violations, re-run at the end, and treat the run as incomplete until it exits 0.

It did not run, at either end. The permission layer refused the command through both the `Bash` and `PowerShell` tools. The skill file at `~/second-brain/.claude/skills/second-brain-dream-sequence/SKILL.md` was unreadable for the same working-directory reason, so this run reconstructed the seven-phase structure from inside the KB - `HANDOFF.md`, `wiki/concepts/dream-sequence.md`, and the two prior constrained runs in `outputs/briefs/` - plus the run contract in the invoking prompt.

**Consequence:** phase 0 has not been green since 2026-07-27, five weeks. This run does not meet its own completion bar and says so rather than reporting success.

### A correction to last week's diagnosis of this exact block

The 2026-08-24 report concluded the `python` refusal was a command-approval gate tied to the checker's out-of-KB path, and inferred that `--add-dir` plus a path grant would clear it.

That inference was wrong, and this run tested it directly. A scratch lint script was written to `.ignore/lint-scratch.py` - **inside** the KB, inside the allowed working directory - and `python .ignore/lint-scratch.py` was refused too. Meanwhile `python --version` ran without any prompt.

So the gate is on **executing a python script at all**, not on where the script lives. (The 2026-08-17 report had this right in passing - "only `python --version` is auto-allowed" - and the 2026-08-24 path-based reading of it was a regression.) The practical consequence for the toolkit fix: `--add-dir` cannot restore phase 0. The `--allowedTools` entry must name the exact checker command string. The scratch script was deleted after the refusal; the checks below were done with `Grep` and shell text tools instead.

## Phases 1-2 - raw ingestion and wiki folding: BLOCKED

`raw` is a directory symlink to `~/Downloads/projects`, outside this session's allowed working directory.

| Attempt | Result |
|---|---|
| `ls raw/` (Bash) | blocked - "may only list files in the allowed working directories" |
| `Read` on the skill file (outside the KB) | permission not granted |
| `python .../check-invariants.py` via `Bash` and via `PowerShell` | requires approval; no approver in a headless run |
| `python .ignore/lint-scratch.py` (inside the KB) | requires approval - **new evidence, see above** |
| `python --version` | ran, exit 0 |
| `WebSearch` (schema loaded via `ToolSearch`, then called) | permission not granted |

Nothing was written under `raw/`. Probing stopped once each gate was established rather than hunting for a way around the permission system - in particular, no attempt was made to reach blocked paths through `python -c`, which is the documented ceiling of the `raw/` write guard and would be an evasion of the boundary rather than a use of it.

## Phase 3 - lint sequence

Every check below was re-executed this run against the real file tree. None is carried over from the previous report.

| Check | Result | How it was checked |
|---|---|---|
| Broken links | **0** | Every non-`http`, non-`#` `](target)` across the 37 wiki `.md` files was extracted **with its containing file** and resolved against the real tree. 16 concept pages, 14 source pages, 7 root maintenance files, `source_manifest.jsonl`. Relative prefixes are correct in every instance: root files use bare `concepts/`\|`sources/`, subdirectory files use `../`, sibling links are bare. |
| Orphaned pages | **0** | `index.md` lists all 16 concept pages (lines 5-10, 14-17, 21-25, 29) and all 14 source pages (lines 33-46). |
| Missing provenance | **0** | 30 source and concept pages, each with exactly one `Evidence tier:` line. 31 files match the string; the 31st is `lint.md` itself, with 2 prose occurrences. |
| Contradictions | **0 new** | Nothing folded, so nothing new could contradict anything. |
| Duplicate candidates | **0 new** | No new pages. The four pairs deliberately kept distinct on 2026-07-27 are unchanged. |
| Retrieval defects | **0** | `Query Starting Points` in `index.md` still reaches every concept cluster. |
| Registry drift | **0** | `grep -c "raw/today_06082026/" wiki/processed.md` returns 0. The 2026-08-17 repair holds. |
| Manifest integrity | **0 drift** | 55 records; 31 `processed`, 20 `unprocessed`, 4 pre-dating the field. Matches the 2026-08-17 and 2026-08-24 counts exactly. |
| Stale claims | **2 overdue** | See below. |
| Provenance path integrity | **not checked** | Requires reading `raw/`. Blocked. |

**Correction to a recorded false positive.** The 2026-08-24 report noted the `](target)` link-scan false positive at `lint.md:15`. It occurs three times - `lint.md:15` twice and `lint.md:51` - all prose inside backtick code spans describing the link check itself. A scripted checker that strips code spans before scanning would raise none of them.

### Stale claims - the forecast paid out

**Both windows are now overdue.** Neither date was rolled forward.

| Window | `Review by:` | State | Age of verdicts |
|---|---|---|---|
| Market / finance (7-day) | 2026-08-03 | **28 days overdue.** Denied `WebSearch` in three consecutive runs. | 5 weeks |
| Model capability (30-day) | 2026-08-26 | **5 days overdue.** Passed Wednesday, unattended. | 5 weeks |

The capability window is the one that matters, not because it is the older violation - it is the newer one - but because of how it happened. On 2026-08-24 this vault knew, in writing, that the date would fall before the next capable run. The warning was correct, specific, and a week early. It was written into `stale-claims.md`, `lint.md`, `open-threads.md`, `HANDOFF.md` and a brief. And the window went overdue anyway, because every process able to notice the problem was downstream of the process unable to fix it.

That is a sharper argument for the toolkit fix than any of the four previous reports made. A monitoring layer that predicts its own failures a week out, and then experiences them on schedule, is not providing safety - it is providing documentation of an absence.

Neither date was rolled. Rolling a `Review by:` date without a real check relabels an unverified claim as verified, which is precisely the failure this file exists to catch. The 5 market claims and 6 capability claims are listed in `wiki/stale-claims.md`; one interactive session with `WebSearch` clears both tables at once.

### The `.vtt` backlog - closed as a question, open as a decision

This is the run's substantive finding, and it is a finding about the previous four runs as much as about the files.

**The standing story.** 20 manifest rows carry `processing_status: unprocessed`. Six are already-superseded `claude_subagents_herk__GOOD_ONE` duplicates. The other 14 are `.vtt` caption files registered on 2026-07-27. Since 2026-07-27, every report has said the same thing: they are *probably* the caption form of transcripts already folded on 2026-06-08, confirming it means opening the files, opening the files needs `raw/`, `raw/` is blocked, so they stay.

**That was wrong, and it was checkable.** The evidence is inside the knowledge base and needs no raw file:

1. **They are 7 files, not 14.** The rows form 7 pairs - `{id}.en-orig.vtt` and `{id}.en.vtt` - and each pair shares one `sha256` and one `size_bytes`. Seven distinct hashes across fourteen rows. The two members of each pair are byte-identical.
2. **Every `.vtt` sits in a folder already recorded as folded.** All 7 video IDs - `ain0OoBx74A`, `hObRMv6qCi0`, `Hth_tLaC2j8`, `hzAcDU1FYDo`, `ktl8mNiWqMM`, `LztPaNmcWGU`, `P2HJEz3oqLs` - appear in `wiki/processed.md` at lines 14-20, dated 2026-06-08, each naming the source and concept pages it produced.
3. **The folded artifact was the cleaned text, not the caption file.** Each video folder registers exactly four files: `{id}.info.json` and `transcript.clean.txt`, both `processed` on 2026-06-08 with `pages_touched` populated, plus the two `.vtt` rows, `unprocessed` since 2026-07-27. For `Hth_tLaC2j8`: `transcript.clean.txt` is 20,805 bytes and produced `wiki/sources/2026-06-08-claude-code-one-year.md`; each `.vtt` is 199,551 bytes. That ~10x ratio is what stripping VTT cue headers, timestamps and auto-caption roll-up duplication produces.
4. **The rows say it themselves.** Their registration note: "registered 2026-07-27: .vtt was wrongly skipped as unknown_extension before the 2026-07-21 allowlist fix." They were registered to close a scanner gap, not because new content arrived.

**They were still not marked `processed`, and access is not the reason.** `HANDOFF.md` task 4 gives a standing instruction to open the files before changing any status. The evidence above establishes *identity* - same video, same folder, byte-identical pair - but not *derivation*: that `transcript.clean.txt` was produced from these captions with nothing dropped. Only opening the files settles that last step. Writing an unverified status into an append-only ledger to close a counter is the wrong trade, and overriding an explicit standing instruction is not a headless run's call to make.

There is also a wording problem the user should settle: `processed` may be inaccurate, because these files were never folded - a sibling derivative was. A `superseded` disposition would describe reality better. That is a schema decision.

**What actually changed.** The item is no longer research. It is a choice between three options, all of them one line of work, laid out in `wiki/open-threads.md`.

**The lesson that outlives the files.** Four consecutive reports carried this forward as blocked. Each read the previous conclusion and re-derived it instead of re-testing it. The 2026-08-24 report even flagged the waste - "each run spends real effort re-deriving the same undecidable hypothesis" - and still did not check whether "undecidable" was true. A conclusion inherited across reports acquires the appearance of a verified fact without ever being one. Any future run inheriting a "blocked" item from this series should spend one probe testing the block before planning around it.

## Phase 4 - index repair

**No changes.** `wiki/index.md` already covers every page and every maintenance file. Nothing missing, nothing dangling.

## Phase 5 - registries

**`wiki/processed.md` - no changes.** Verified clean: 0 hits for the pre-2026-07-27 `raw/today_06082026/` path shape. The 8 rows repaired on 2026-08-17 still carry the relinked `raw/today_MMDDYYYY_brain_dump/today_06082026/...` form. The remaining hits for the old string are historical narrative inside `lint.md` and are correct to keep.

**`wiki/source_manifest.jsonl` - no changes.** 55 records, unchanged. Nothing was folded, so nothing earned a status change; the `.vtt` rows are discussed above and deliberately left as they are.

## Phase 6 - log

One entry appended to `wiki/log.md` for 2026-08-31, recording the paid-out forecast, the `.vtt` resolution and its generalisable lesson, and the corrected `python`-gate diagnosis. Per the 2026-07-27 policy it carries the narrative git cannot hold, not a file listing.

## Phase 7 - the finding that matters most

### Five scheduled runs, one unapplied fix, and a warning system with nothing downstream of it

`.ignore/dream-sequence-task.log`:

```
=== 2026-07-27T16:55:12 dream sequence start ===        <- start, no completion line
=== 2026-08-03T16:50:31 ... asked for permission ... exit code 0 ===
=== 2026-08-10T16:45:01 ... asked for permission ... exit code 0 ===
=== 2026-08-17T16:45:04 ... lint-only half-run ...      exit code 0 ===
=== 2026-08-24T16:45:01 ... lint-only half-run ...      exit code 0 ===
=== 2026-08-31T16:45:02 dream sequence start ===        <- this run
```

Six weeks. A monitor watching exit codes has reported healthy every time.

The three-item fix has now been proposed identically twice and applied zero times, so there is no point restating it as if it were news. What is new is the cost, and it is no longer hypothetical: **the vault gained its second overdue stale-claim window this week, seven days after this same report predicted it in writing.** Prediction without capability is not risk management. Item 3 below is the one that converts silence into noise, and it remains independent of the other two.

**Proposed fix, third time of asking** (the toolkit repo is unreadable and unwritable from this session, so this stays a proposal):

1. In `~/second-brain/scripts/run-dream-sequence.ps1`, add `--add-dir` for `~/second-brain` and `~/Downloads/projects`. The `guard-raw-write.py` hook still blocks writes into `raw/`, so this grants reading only.
2. Add `--allowedTools` entries for `WebSearch` and for the **exact** command string `Bash(python ~/second-brain/scripts/check-invariants.py)`. **Revised this run:** `--add-dir` alone will not fix phase 0, because the gate is on running a python script anywhere, not on the script's location. Name the tool as well as the command - `git` was refused via `PowerShell` and accepted via `Bash` on 2026-08-24, so these gates are per-tool.
3. Make the wrapper exit non-zero when no new file lands in `outputs/briefs/`, or when the newest brief contains `INCOMPLETE`.

### A note on scope

This run was asked for the full seven phases including registered sources under `raw/`. It delivered phases 3-7. Phases 0-2 are not "found empty" - they are blocked, and the blocks are named above with the exact commands and the exact refusals.

## Recommended next actions

Ranked by what decays if deferred.

1. **Do the web pass.** Both windows are overdue now; there is no deadline left to beat, only accumulating staleness. One interactive session with `WebSearch` re-verifies the 5 market claims and the 6 capability claims and sets both `Review by:` dates. This is the largest single reduction in the vault's untrue-content risk available today.
2. **Answer the `.vtt` question in one line.** Mark the 14 rows `processed`, add a `superseded` status, or open one `.vtt` and its `transcript.clean.txt` to confirm derivation. Any of the three closes an item that has consumed part of five runs. The evidence is assembled in `wiki/lint.md` and in `wiki/open-threads.md`; no further investigation is needed.
3. **Fix the scheduler flags** (items 1-3 above), with the revision in item 2. Every Monday this is deferred produces another run exactly like this one, and this one cost a stale-claim window.
4. **Answer the standing authority question** in `wiki/open-threads.md`: does the weekly headless run get real authority, or stay deliberately lint-only? This week supplies the decisive datum. If the answer is lint-only, stale-claim re-verification must move off the weekly run and onto a calendar reminder for an interactive session - leaving it assigned to a run that provably cannot do it is what produced both overdue windows.

## Run stamp

- KB commit: this run's `Dream` commit (see `git log`).
- Toolkit commit: **not recorded** - `~/second-brain` was unreadable from this session, as in the 2026-08-17 and 2026-08-24 runs.
- Phase-0 checker: **not run, before or after.** The run does not meet its own completion bar.
