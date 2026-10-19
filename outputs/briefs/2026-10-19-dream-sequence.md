# Dream Sequence Report - 2026-10-19

**Run status: INCOMPLETE.** The phase-0 invariant checker did not execute at the start or at the end. The run does not meet its own completion bar.
**Run type:** lint-only (phases 3-7). Phases 0-2 were blocked, not empty.
**Invoked by:** the weekly `Claude-Dream-Sequence` scheduled task. The log line reads `=== 2026-10-19T16:45:01 dream sequence start ===` (`.ignore/dream-sequence-task.log` line 359). That is on time.

This is a **delta report**. The systemic diagnosis is in the 2026-08-17 to 2026-10-12 briefs, `HANDOFF.md`, `wiki/lint.md` and `wiki/stale-claims.md`. Only what changed follows.

## Summary

- New raw files processed: 0 (blocked, not "none pending").
- Wiki pages created: 0.
- Wiki pages updated: 4 (`stale-claims.md`, `lint.md`, `log.md`, `open-threads.md`). Also `HANDOFF.md` and this brief.
- Lint findings: 0 defects. 2 overdue stale-claim windows. 1 new provenance risk (planned delete of the `raw/` target).
- Deferred actions: web pass, `.vtt` disposition, toolkit fix (4 items). All carry forward.

## What changed since 2026-10-12

Nothing inside the wiki. HEAD at the start was `dcb09eb`. The two 2026-10-12 commits (`6c569e5` at 17:13:02, `dcb09eb` at 17:15:02) are that run's brief and its own correction. Three facts are new.

**1. The owner moved the KB on 2026-10-15 and plans to delete the `raw/` target.** Two uncommitted files at the start of this run record it: a new section in `README.md` and the untracked `MOVE_NOTE_2026-10-15.md`. The facts they state:

- The KB moved into `~\Downloads\projects` and back to `~\Downloads\second-brain` on 2026-10-15.
- `raw/` is an NTFS junction to `~\Downloads\projects`.
- `projects` was backed up to `D:\Downloads_projects_10142026` and is planned for deletion.
- After the delete, `raw/` is a dead link. Wiki pages cite 5 paths under `raw/`. 2 of the 5 (`raw/inbox`, `raw/today_06082026`) are not in the backup.
- "Do not run the dream sequence or `capture-folder` against an empty `projects`."

This run did not read `raw/` (gate), so it did not act against that rule. This run's `git add -A` commits both files, as the run instruction says. To reverse: `git checkout HEAD~1 -- README.md` and `git rm --cached MOVE_NOTE_2026-10-15.md`.

**2. The 2026-10-12 INCOMPLETE run logged `exit code 0`** (log line 358, 17:15:21). This is the third direct confirmation of the wrapper gap, after 2026-08-17 and 2026-10-05 (`HANDOFF.md` task 3 item 3).

**3. Two `raw/` probes gave different shapes of answer.** `Glob raw/*` returned "No files found". `ls raw` through `Bash` was refused: "may only list files in the allowed working directories". The refusal proves only that the junction still resolves outside the KB. The empty `Glob` result does not prove that `raw/` is empty: `Glob` may not follow junctions, or the gate may return an empty result with no error. Earlier runs globbed `~\Downloads\projects` directly, so their row is not comparable. Conclusion: `raw/` points outside the KB; its contents are unknown.

## Scheduled-run history, counted from the log

| Fire | Start | Result |
|---|---|---|
| 2026-07-27 | 16:55:12 | start logged, no finish, no exit code, no recorded cause |
| 2026-08-03 | 16:50:31 | asked for permission, exit 0 |
| 2026-08-10 | 16:45:01 | asked for permission, exit 0 |
| 2026-08-17 | 16:45:04 | lint-only brief, exit 0 |
| 2026-08-24 | 16:45:01 | lint-only brief, exit 0 |
| 2026-08-31 | 16:45:02 | lint-only brief, exit 0 |
| 2026-09-07 | 16:45:01 | lint-only brief, exit 0 |
| 2026-09-14 | 16:45:01 | session limit (reset 16:50), no brief, exit 1 |
| 2026-09-21 | 17:27:00 | lint-only brief, exit 0 |
| 2026-09-28 | 16:45:01 | session limit (reset 19:00), no brief, exit 1 |
| 2026-10-05 | 16:45:02 | lint-only brief, exit 0 (at 17:00:19) |
| 2026-10-12 | 17:06:47 | lint-only brief, exit 0 (at 17:15:21) |
| 2026-10-19 | 16:45:01 | this run, lint-only brief |

13 fires. 0 complete runs. 8 lint-only briefs (including this one). 5 fires with no brief. Last complete run: 2026-07-21 (manual). Last green checker: 2026-07-27 (manual), 84 days ago.

## Gate probes this run, by tool and command string

| Command | Bash | PowerShell |
|---|---|---|
| `Read` on `~/second-brain/.claude/skills/second-brain-dream-sequence/SKILL.md` | refused (permission) | n/a |
| `cd ~/Downloads/second-brain && python ~/second-brain/scripts/check-invariants.py; echo "EXIT=$?"` | refused (`python` and `echo` parts "require approval") | n/a |
| `python ~/second-brain/scripts/check-invariants.py` (alone) | refused ("requires approval"), at the start and at the end | refused ("requires approval") |
| `python --version` | ran (`Python 3.13.5`) | not probed |
| `ls raw` | refused (outside the allowed directory) | n/a |
| `Test-Path ~\Downloads\projects` | n/a | refused (outside the allowed directory) |
| `Glob raw/*` in the KB | "No files found" (not a refusal; not evidence of an empty `raw/`) | n/a |
| `git status --short`, `git log -4 --stat`, `git diff README.md` | ran | not probed |
| `grep`, `wc`, `sort`, `uniq` pipelines with relative paths | ran | n/a |
| `WebSearch` (query: Nvidia market capitalization October 2026) | refused after `ToolSearch` loaded the schema | n/a |

The `dream-sequence` Skill tool loaded, but it only points at the toolkit `SKILL.md`, which `Read` refused. This run followed the procedure as recorded in `HANDOFF.md` and the prior briefs.

## Raw Ingestion

| Raw file | Status | Notes |
|---|---|---|
| (none) | blocked | `raw/` resolves to `~/Downloads/projects`, outside the allowed directory. 20 manifest rows are `unprocessed`: 6 are superseded herk duplicates (superseding `processed` records exist), 14 are the `.vtt` pairs awaiting the user's decision. Nothing was written under `raw/`. |

## Wiki Folding

| Page | Action | Notes |
|---|---|---|
| (none) | - | Nothing to fold without `raw/`. |

## Lint Sequence

- Contradictions: 2 on file. C-2026-06-08-001 resolved; C-2026-06-08-002 open (reconciliation proposed, unconfirmed). 0 new.
- Stale claims: **2 windows overdue.** See the table below.
- Duplicate candidates: 0 new.
- Orphaned pages: **0**. `index.md` links 30 unique targets = all 16 concept pages and all 14 source pages.
- Broken links: **0**. `grep -rhoE` returns 88 distinct non-http strings: the same 86 real targets as on 2026-10-12, plus 2 prose strings in `lint.md`. Bare source-name links occur only in 2 files under `sources/`; bare concept-name links only in 13 files under `concepts/`; bare root-file links only in 4 root files.
- Missing provenance: **0**. 30 pages carry exactly 1 `Evidence tier` line. `lint.md` had 7 prose lines with the string at the start of this run, as forecast; this run's entry adds 1.
- Retrieval defects: 0 new.
- Registry drift: **0**. 0 stale `raw/today_06082026/` paths in `processed.md`.
- Manifest integrity: **0 drift**. 55 records; field `processing_status`: 31 `processed`, 20 `unprocessed`, 4 without the field. Eighth identical count.
- Provenance path integrity: **not checked**. Requires `raw/`. New risk: the planned delete of `projects` (see "What changed", item 1).
- Review-date pattern: **unchanged**. 11 lines in 4 files (`lint.md` 6, `log.md` 2, `open-threads.md` 1, `stale-claims.md` 2, at lines 24 and 36). This run added no new literal.
- Link-literal count: the placeholder link literal around the word `target` has 10 matches: 9 in `lint.md`, 1 in `log.md`. The 2026-10-12 forecast of 9 counted `lint.md` only. Not drift. This run added none; all three counts above were re-checked after this run's edits.

**Repairs made: 0.**

## Stale claims - both review dates have passed

| Window | Machine-checked line | Due | Days overdue on 2026-10-19 | Verdict age |
|---|---|---|---|---|
| Market / finance, 7-day, 5 claims | `stale-claims.md:24` | 2026-08-03 | **77** | 84 days (from 2026-07-27) |
| Model capability, 30-day, 6 claims | `stale-claims.md:36` | 2026-08-26 | **54** | 84 days (from 2026-07-27) |

Neither date was rolled. `WebSearch` was refused, so no claim was re-verified. Rolling a date without a check relabels an unverified claim as verified. The banner and both machine-checked lines in `stale-claims.md` now carry the 2026-10-19 counts. The line numbers did not change.

## Index Repair

- Changes to `wiki/index.md`: none needed.

## Registries

- Changes to `wiki/processed.md`: none.
- Changes to `wiki/source_manifest.jsonl`: none.

## What did not run

| Phase | Blocked by |
|---|---|
| 0 - invariant checker | `python <script>` refused via `Bash` and via `PowerShell` |
| 1-2 - raw ingestion and folding | `raw/` outside the allowed directory; `ls` and `Test-Path` refused |
| Stale-claim re-verification | `WebSearch` refused |

No indirection through `python -c` or another wrapper was attempted. Two decisions were deliberately not taken: neither review date was rolled, and the `.vtt` disposition was not decided.

## Recommended Next Actions

Ordered by decay, then by shippability.

1. **Web pass.** 77 and 54 days overdue. One interactive session with `WebSearch` re-verifies 11 claims and sets 2 dates. First read `check-invariants.py` to learn whether its review-date scan covers `stale-claims.md` only or all of `wiki/`. If all of `wiki/`, the 9 prose lines in `lint.md`, `log.md` and `open-threads.md` keep it red after the roll.
2. **Decide the `.vtt` disposition before `projects` is deleted.** Option (c), open one file pair, needs `raw/`. Options (a) `processed` and (b) `superseded` need no `raw/` access.
3. **Decide what to restore from `D:` after the delete.** 3 of the 5 cited `raw/` paths are in the backup; `raw/inbox` and `raw/today_06082026` are not. The table is in `README.md`.
4. **Wrapper exits non-zero when no new brief lands or the newest brief contains `INCOMPLETE`** (`HANDOFF.md` task 3, item 3). No permission prerequisite. The 2026-10-12 exit 0 is the newest example.
5. **Permission grants** (task 3, items 1-2). If `projects` is deleted, the `--add-dir` grant for it has nothing to read; the `WebSearch` and exact checker-string grants still apply.
6. **Session-limit retry** (task 3, item 4). Unchanged.

## Run stamp

- KB commit: this run's `Dream` commit (see `git log`).
- Toolkit commit: **not recorded**. `~/second-brain` is unreadable from this session.
- Phase-0 checker: **not run, before or after.** Refused via `Bash` and `PowerShell` at the start; re-attempted via `Bash` with the exact string `python ~/second-brain/scripts/check-invariants.py` at the end, refused again: `This command requires approval`. This run is INCOMPLETE by its own contract.
