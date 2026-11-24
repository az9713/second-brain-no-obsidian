# Dream Sequence Report - 2026-11-23

**Run status: INCOMPLETE.** The phase-0 invariant checker did not execute at the start or at the end. The run does not meet its own completion bar.
**Run type:** lint-only (phases 3-7). Phases 0-2 were blocked, not empty.
**Invoked by:** the weekly `Claude-Dream-Sequence` scheduled task. The log line reads `=== 2026-11-23T16:45:02 dream sequence start ===` (`.ignore/dream-sequence-task.log` line 583). That is on schedule.

This is a **delta report**. The systemic diagnosis is in the 2026-08-17 to 2026-11-09 briefs, `HANDOFF.md`, `wiki/lint.md` and `wiki/stale-claims.md`. Only what changed follows.

## Summary

- New raw files processed: 0 (blocked, not "none pending").
- Wiki pages created: 0.
- Wiki pages updated: 3 (`stale-claims.md`, `lint.md`, `log.md`). Also `HANDOFF.md` and this brief.
- Lint findings: 0 defects. 2 overdue stale-claim windows.
- Deferred actions: web pass, `.vtt` disposition, restore decision for `raw/`, toolkit fix, MMS capture check. All carry forward.

## What changed since 2026-11-09

Nothing inside the wiki. HEAD at the start was `1c8487e` (the 2026-11-09 `Dream` commit). `git status --short` returned nothing. Two facts are new.

1. **The 2026-11-16 fire produced no brief and no commit, and it logged `exit code 0`.** Log lines 567 to 582: start at 16:45:01, exit at 16:45:42, 41 seconds later. The session text says that the skill file read and the checker command were refused, and that the agent then stopped "and did not work around the block". It wrote no file and did no lint. This is a third kind of empty fire, after the 2026-08-03 and 2026-08-10 "asked for permission" fires and the two session-limit fires. It is also the seventh direct confirmation of the wrapper gap (`HANDOFF.md` task 3 item 3): a fire that did no work reported exit 0. The "no new brief" test in item 3 would have caught it.
2. **The 2026-11-09 INCOMPLETE run logged `exit code 0`** (log line 566, 16:54:58). Eighth confirmation of the same gap, counting fact 1.

The result of fact 1: 14 days passed between two lint-only runs, and no run looked at the stale-claim tables in that interval.

## Scheduled-run history, counted from the log

| Fire | Start | Result |
|---|---|---|
| 2026-07-27 to 2026-11-02 | - | 15 fires; see the 2026-11-09 brief for the rows |
| 2026-11-09 | 16:45:01 | lint-only brief, exit 0 (at 16:54:58) |
| 2026-11-16 | 16:45:01 | stopped after the refusals, no brief, exit 0 (at 16:45:42) |
| 2026-11-23 | 16:45:02 | this run, lint-only brief |

18 fires. 0 complete runs. 12 lint-only briefs (including this one). 6 fires with no brief. Last complete run: 2026-07-21 (manual). Last green checker: 2026-07-27 (manual), 119 days ago. This run read log lines 566 to 583 only.

## Gate probes this run, by tool and command string

| Tool | Command or target | Result |
|---|---|---|
| `Read` | `~/second-brain/.claude/skills/second-brain-dream-sequence/SKILL.md` | refused ("requested permissions to read ... but you haven't granted it yet") |
| `Bash` | `cd ~/Downloads/second-brain && python ~/second-brain/scripts/check-invariants.py; echo "exit=$?"` | refused ("contains multiple operations"; the `python` part and the `echo` part "require approval") |
| `Bash` | `python ~/second-brain/scripts/check-invariants.py` (alone) | refused ("This command requires approval"), at the start and at the end |
| `PowerShell` | `python ~/second-brain/scripts/check-invariants.py` (alone) | refused ("The following part requires approval") |
| `Skill` | `dream-sequence` | loaded; it only points at the unreadable toolkit `SKILL.md` |
| `Bash` | `ls raw` | refused ("may only list files in the allowed working directories") |
| `WebSearch` | query: BofA global fund manager survey November 2026 most crowded trade | refused ("requested permissions to use WebSearch") after `ToolSearch` loaded the schema |
| `Bash` | a `for` loop with shell variables, for a link check | refused ("A variable in this command can't be checked before it runs") |
| `Bash` | a pipe that contains `sed 's#...#...#'` | refused ("requires approval") |
| `Bash` | `git log`, `git status --short`, `grep -c`, `grep -o`, `wc -l`, `tail` with relative paths | ran |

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
- Broken links: **0**. `grep -ohE` over `wiki/*.md`, `wiki/concepts/*.md` and `wiki/sources/*.md` gave 88 distinct non-http strings, the same set as on 2026-11-09. Each one was matched by eye against the listing of `wiki/`. 86 are real targets, and 2 are prose strings in `lint.md`. Files outside `wiki/` were not re-scanned; none of them changed since 2026-11-09.
- Missing provenance: **0**. 30 pages carry exactly 1 `Evidence tier` line. `lint.md` has 11 prose lines with the string, as forecast; this run's entry adds 1, so the next run will count 12.
- Retrieval defects: 0 new.
- Registry drift: **0**. 0 stale `raw/today_06082026/` paths in `processed.md`.
- Manifest integrity: **0 drift**. 55 records; field `processing_status`: 31 `processed`, 20 `unprocessed`, 4 without the field. Twelfth identical count.
- Provenance path integrity: **not checked**. Requires `raw/`.
- Review-date pattern: **unchanged**. 11 lines in 4 files (`lint.md` 6, `log.md` 2, `open-threads.md` 1, `stale-claims.md` 2, at lines 24 and 36). This run added no new literal.

**Repairs made: 0.**

## Stale claims - both review dates have passed

| Window | Machine-checked line | Due | Days overdue on 2026-11-23 | Verdict age |
|---|---|---|---|---|
| Market / finance, 7-day, 5 claims | `stale-claims.md:24` | 2026-08-03 | **112** | 119 days (from 2026-07-27) |
| Model capability, 30-day, 6 claims | `stale-claims.md:36` | 2026-08-26 | **89** | 119 days (from 2026-07-27) |

Neither date was rolled. `WebSearch` was refused, so no claim was re-verified. Rolling a date without a check relabels an unverified claim as verified. The banner and both machine-checked lines in `stale-claims.md` now carry the 2026-11-23 counts. The line numbers did not change.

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
| Stale-claim re-verification | `WebSearch` refused |

## Recommended Next Actions

Unchanged from 2026-11-09, with the counts moved forward. Ordered by decay, then by shippability.

1. **Web pass.** 112 and 89 days overdue. One interactive session with `WebSearch` re-verifies 11 claims and sets 2 dates. First read `check-invariants.py` to learn whether its review-date scan covers `stale-claims.md` only or all of `wiki/`.
2. **Decide the `.vtt` disposition.** Options (a) `processed` and (b) `superseded` need no `raw/` access. Option (c) needs `raw/`.
3. **Decide what to restore from `D:` if `projects` was deleted.** The table is in `README.md`.
4. **Wrapper exits non-zero when no new brief lands or the newest brief contains `INCOMPLETE`** (`HANDOFF.md` task 3, item 3). The 2026-11-16 fire (41 seconds, no brief, exit 0) is the newest example.
5. **Permission grants** (task 3, items 1-2).
6. **Session-limit retry** (task 3, item 4).
7. **Check whether headless runs lose their MMS capture** (`Hook cancelled`, 13 log lines up to line 454). This needs an interactive session that can read `~\mms`.

## Run stamp

- KB commit: this run's `Dream` commit (see `git log`).
- Toolkit commit: **not recorded**. `~/second-brain` is unreadable from this session.
- Phase-0 checker: **not run, before or after.** Refused at the start via `Bash` and `PowerShell`, and at the end via `Bash` with the exact string, before the commit. This run is INCOMPLETE by its own contract.
