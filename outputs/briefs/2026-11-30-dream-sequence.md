# Dream Sequence Report - 2026-11-30

**Run status: INCOMPLETE.** The phase-0 invariant checker did not execute at the start or at the end. The run does not meet its own completion bar.
**Run type:** lint-only (phases 3-7). Phases 0-2 were blocked, not empty.
**Invoked by:** the weekly `Claude-Dream-Sequence` scheduled task. The log line reads `=== 2026-11-30T17:14:40 dream sequence start ===` (`.ignore/dream-sequence-task.log` line 620). That is 29 min 40 s after the 16:45 schedule.

This is a **delta report**. The systemic diagnosis is in the 2026-08-17 to 2026-11-23 briefs, `HANDOFF.md`, `wiki/lint.md` and `wiki/stale-claims.md`. Only what changed follows.

## Act before Monday 2026-12-07: the sign-in ends

Log lines 621 to 622 hold a warning that no earlier fire logged (1 line in 628 contains the word `sign-in`):

> `Warning: this sign-in ends between 2026-12-03 and 2026-12-06 (in 2 days at the earliest). Renewing it does not move those dates. Run claude auth login before then, or use claude setup-token for unattended jobs.`

- The next fire is Monday 2026-12-07. That is 1 day after the latest end date in the message.
- Forecast, not observed: the 2026-12-07 fire fails at sign-in unless one of the two commands is run first. If it fails, no lint runs and no brief lands.
- The two commands that the message gives: `claude auth login`, or `claude setup-token` for unattended jobs.
- The phrase "in 2 days at the earliest" does not agree with the date 2026-12-03, which is 3 days after this fire. The text is quoted as logged.
- This run cannot sign in again. It is an owner action. The message says that a renewal does not move the dates, so the action is a new sign-in.

## Summary

- New raw files processed: 0 (blocked, not "none pending").
- Wiki pages created: 0.
- Wiki pages updated: 4 (`stale-claims.md`, `lint.md`, `log.md`, `open-threads.md`). Also `HANDOFF.md` and this brief.
- Lint findings: 0 defects. 2 overdue stale-claim windows.
- Deferred actions: a new sign-in (new, dated), web pass, `.vtt` disposition, restore decision for `raw/`, toolkit fix, MMS capture check. All except the first carry forward.

## What changed since 2026-11-23

Nothing inside the wiki. HEAD at the start was `6660ab8` (the 2026-11-23 `Dream` commit). `git status --short` returned nothing. Four facts are new.

1. **The sign-in warning.** See the section above.
2. **The 2026-11-23 INCOMPLETE run logged `exit code 0`** (log line 619, 16:49:32). Ninth direct confirmation of the wrapper gap (`HANDOFF.md` task 3 item 3).
3. **A second search tool was tried and refused.** `mcp__claude_ai_Exa__web_search_exa` was loaded by `ToolSearch` and called once with a public query. The refusal text is the same as for `WebSearch`. No earlier run tried it. The web block is on both tools.
4. **`Hook cancelled`: 13 hook-failure lines, unchanged.** A text search of the log gives 15 lines. Lines 496 and 552 are session summaries from 2026-11-02 and 2026-11-09 that quote the phrase. Lines 584 to 618 (the 2026-11-23 session) hold none. This does not show that MMS captured that session.

## Scheduled-run history, counted from the log

| Fire | Start | Result |
|---|---|---|
| 2026-07-27 to 2026-11-16 | - | 17 fires; see the 2026-11-09 and 2026-11-23 briefs for the rows |
| 2026-11-23 | 16:45:02 | lint-only brief, exit 0 (at 16:49:32) |
| 2026-11-30 | 17:14:40 | this run, lint-only brief |

19 fires. 0 complete runs. 13 lint-only briefs (including this one). 6 fires with no brief. Last complete run: 2026-07-21 (manual). Last green checker: 2026-07-27 (manual), 126 days ago. This run read log lines 589 to 628 and the `===` marker lines from 358 onward, and searched the whole log for two phrases (`sign-in`, `Hook cancelled`).

## Gate probes this run, by tool and command string

| Tool | Command or target | Result |
|---|---|---|
| `Read` | `~/second-brain/.claude/skills/second-brain-dream-sequence/SKILL.md` | refused ("requested permissions to read ... but you haven't granted it yet") |
| `Read` | `~\second-brain\scripts\check-invariants.py` | refused (same message) |
| `PowerShell` | the checker command followed by `; "EXIT=$LASTEXITCODE"` | refused ("Command contains expandable strings with embedded expressions"); this refusal is about the second statement |
| `Bash` | `python ~/second-brain/scripts/check-invariants.py` (alone) | refused ("This command requires approval"), at the start and at the end |
| `PowerShell` | `python ~/second-brain/scripts/check-invariants.py` (alone) | refused ("The following part requires approval") |
| `Skill` | `dream-sequence` | loaded; it only points at the unreadable toolkit `SKILL.md` |
| `Bash` | `python --version` | ran (`Python 3.13.5`) |
| `Bash` | `ls raw` | refused ("may only list files in the allowed working directories") |
| `WebSearch` | query: BofA global fund manager survey November 2026 most crowded trade | refused ("requested permissions to use WebSearch") after `ToolSearch` loaded the schema |
| `mcp__claude_ai_Exa__web_search_exa` | query: the same subject, written as a sentence | refused ("requested permissions to use mcp__claude_ai_Exa__web_search_exa") after `ToolSearch` loaded the schema |
| `Bash` | `git log`, `git status --short`, `grep -c`, `grep -ohE`, `wc -l`, `tail`, `tr -d '\000' < file` with relative paths | ran |

The run did not read or re-implement the checker. No check in this brief stands in for it.

## Raw Ingestion

| Raw file | Status | Notes |
|---|---|---|
| (none) | blocked | `raw/` resolves outside the allowed directory. 20 manifest rows are `unprocessed`: 6 are superseded herk duplicates, 14 are the `.vtt` pairs awaiting the user's decision. Nothing was written under `raw/`. |

## Wiki Folding

| Page | Action | Notes |
|---|---|---|
| (none) | - | Nothing to fold without `raw/`. |

## Lint Sequence

- Contradictions: 2 on file. C-2026-06-08-001 resolved; C-2026-06-08-002 open. 0 new.
- Stale claims: **2 windows overdue.** See the table below.
- Duplicate candidates: 0 new.
- Orphaned pages: **0**. `index.md` links 30 unique `concepts/` and `sources/` targets = all 16 concept pages and all 14 source pages.
- Broken links: **0**. `grep -ohE` over `wiki/*.md`, `wiki/concepts/*.md` and `wiki/sources/*.md` gave 88 distinct non-http strings, the same set as on 2026-11-23. Each one was matched by eye against the listing of `wiki/`. 86 are real targets, and 2 are prose strings in `lint.md`. One check was added this run, for where each link form starts: 0 sibling-form links in the 7 root files, 0 parent-form links in the root files, 0 root-form links in the 30 concept and source pages, 0 bare concept names in the 14 source pages, 0 bare source names in the 16 concept pages, and the 1 link to `source_manifest.jsonl` is in `index.md`, in the same folder as the file. So each link form resolves from the folder that holds it. Files outside `wiki/` were not re-scanned. `git diff --name-only 1c8487e HEAD` shows that the only files outside `wiki/` that changed since the 2026-11-09 commit are `HANDOFF.md` and the 2026-11-23 brief, both written by the 2026-11-23 run.
- Missing provenance: **0**. 30 pages carry exactly 1 `Evidence tier` line. `lint.md` had 12 prose lines with the string, as forecast; this run's entry adds 1, so the next run will count 13.
- Retrieval defects: 0 new.
- Registry drift: **0**. 0 stale `raw/today_06082026/` paths in `processed.md`.
- Manifest integrity: **0 drift**. 55 records; field `processing_status`: 31 `processed`, 20 `unprocessed`, 4 without the field. Thirteenth identical count.
- Provenance path integrity: **not checked**. Requires `raw/`.
- Review-date pattern: **unchanged**. 11 lines in 4 files (`lint.md` 6, `log.md` 2, `open-threads.md` 1, `stale-claims.md` 2, at lines 24 and 36). This run added no new literal.

**Repairs made: 0.** No violation was found, so `wiki/lint.md` records no repair.

## Stale claims - both review dates have passed

| Window | Machine-checked line | Due | Days overdue on 2026-11-30 | Verdict age |
|---|---|---|---|---|
| Market / finance, 7-day, 5 claims | `stale-claims.md:24` | 2026-08-03 | **119** | 126 days (from 2026-07-27) |
| Model capability, 30-day, 6 claims | `stale-claims.md:36` | 2026-08-26 | **96** | 126 days (from 2026-07-27) |

Neither date was rolled. `WebSearch` and the Exa search tool were refused, so no claim was re-verified. Rolling a date without a check relabels an unverified claim as verified. The banner and both machine-checked lines in `stale-claims.md` now carry the 2026-11-30 counts. The line numbers did not change.

## Index Repair

- Changes to `wiki/index.md`: none needed.

## Registries

- Changes to `wiki/processed.md`: none.
- Changes to `wiki/source_manifest.jsonl`: none.

## What did not run

| Phase | Blocked by |
|---|---|
| 0 - invariant checker | `python <script>` refused via `Bash` and via `PowerShell` |
| 1-2 - raw ingestion and folding | `raw/` outside the allowed directory; `ls` refused |
| Stale-claim re-verification | `WebSearch` refused; `mcp__claude_ai_Exa__web_search_exa` refused |

## Recommended Next Actions

Item 1 is new and has a date. Items 2 to 8 are unchanged from 2026-11-23, with the counts moved forward.

1. **Sign in again before Monday 2026-12-07.** Run `claude auth login`, or `claude setup-token` for the scheduled task. The log message gives 2026-12-03 to 2026-12-06 as the end of the current sign-in.
2. **Web pass.** 119 and 96 days overdue. One interactive session with web search re-verifies 11 claims and sets 2 dates. First read `check-invariants.py` to learn whether its review-date scan covers `stale-claims.md` only or all of `wiki/`.
3. **Decide the `.vtt` disposition.** Options (a) `processed` and (b) `superseded` need no `raw/` access. Option (c) needs `raw/`.
4. **Decide what to restore from `D:` if `projects` was deleted.** The table is in `README.md`.
5. **Wrapper exits non-zero when no new brief lands or the newest brief contains `INCOMPLETE`** (`HANDOFF.md` task 3, item 3). The 2026-11-23 run (INCOMPLETE, exit 0, log line 619) is the newest example.
6. **Permission grants** (task 3, items 1-2). The `--allowedTools` list must name the search tool that the run will use; both search tools are refused now.
7. **Session-limit retry** (task 3, item 4).
8. **Check whether headless runs lose their MMS capture** (`Hook cancelled`, 13 hook-failure lines up to line 454). This needs an interactive session that can read `~\mms`.

## Run stamp

- KB commit: this run's `Dream` commit (see `git log`).
- Toolkit commit: **not recorded**. `~/second-brain` is unreadable from this session.
- Phase-0 checker: **not run, before or after.** Refused at the start via `Bash` and `PowerShell`, and at the end via `Bash` with the exact string, before the commit. This run is INCOMPLETE by its own contract.
