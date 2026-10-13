# Dream Sequence Report - 2026-10-12

**Run status: INCOMPLETE.** The phase-0 invariant checker did not execute at the start or at the end. The run does not meet its own completion bar.
**Run type:** lint-only (phases 3-7). Phases 0-2 were blocked, not empty.
**Invoked by:** the weekly `Claude-Dream-Sequence` scheduled task. The log line reads `=== 2026-10-12T17:06:47 dream sequence start ===` (`.ignore/dream-sequence-task.log` line 321). That is 21 min 47 s after the 16:45 schedule.

This is a **delta report**. The systemic diagnosis is in the 2026-08-17 to 2026-10-05 briefs, `HANDOFF.md`, `wiki/lint.md` and `wiki/stale-claims.md`. Only what changed follows.

## Summary

- New raw files processed: 0 (blocked, not "none pending").
- Wiki pages created: 0.
- Wiki pages updated: 4 (`stale-claims.md`, `lint.md`, `log.md`, `open-threads.md`). Also `HANDOFF.md` and this brief.
- Lint findings: 0 defects. 2 overdue stale-claim windows.
- Deferred actions: web pass, `.vtt` disposition, toolkit fix (4 items). All carry forward.

## What changed since 2026-10-05

Nothing inside the wiki. `git status --short` returned nothing at the start, and HEAD was `6b72d6a`, the 2026-10-05 commit. Three facts are new. None of them is inside the wiki.

**1. The `Bash` read gate did not recognise a POSIX-form KB path.** Two commands on files inside the KB were refused when the path was written in POSIX form:

- `tail -n 40 ~/Downloads/second-brain/.ignore/dream-sequence-task.log` - refused: "Claude Code may only read the end of files from the allowed working directories for this session: '~\Downloads\second-brain'". The file is inside that folder. This error text is the evidence.
- `git -C ~/Downloads/second-brain status --short` - refused: "requires approval". This is consistent with the same cause but does not prove it. The `-C` flag may be the trigger: a `git -C` call was also refused on 2026-09-21. The Windows form `git -C C:/Users/...` was not probed.

`git status --short` with no path ran. `grep` and `wc` with relative paths ran. The chained `cd <kb> && ...` refusals of 2026-09-21 and 2026-10-05 are fully explained by the `python` gate: this run's chained attempt listed only `python` and `echo` as the parts that needed approval. `HANDOFF.md` "How to work" now says: use relative paths in `Bash`.

**2. The 2026-10-05 INCOMPLETE run logged `exit code 0`** (log line 320, 17:00:19). The brief of that run says `INCOMPLETE` in its first line. The wrapper still reported success. This is the gap that `HANDOFF.md` task 3 item 3 closes.

**3. Second late start.** This fire started at 17:06:47. The 2026-09-21 fire started at 17:27:00. All other fires started between 16:45:01 and 16:55:12. Cause not determinable from inside the KB.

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
| 2026-10-12 | 17:06:47 | this run, lint-only brief |

12 fires. 0 complete runs. 7 lint-only briefs (including this one). 5 fires with no brief. Last complete run: 2026-07-21 (manual). Last green checker: 2026-07-27 (manual), 77 days ago.

## Gate probes this run, by tool and command string

| Command | Bash | PowerShell |
|---|---|---|
| `Read` on `~/second-brain/.claude/skills/second-brain-dream-sequence/SKILL.md` | refused (permission) | n/a |
| `cd ~/Downloads/second-brain && python ~/second-brain/scripts/check-invariants.py; echo "exit=$?"` | refused (both parts "require approval") | n/a |
| `python ~/second-brain/scripts/check-invariants.py` (alone) | refused ("requires approval"), at the start and at the end | refused ("requires approval") |
| `python --version` | ran (`Python 3.13.5`) | not probed |
| `git -C ~/Downloads/second-brain status --short` | refused ("requires approval") | not probed |
| `git status --short`, `git log --oneline -3` | ran | not probed |
| `tail -n 40 ~/Downloads/second-brain/.ignore/dream-sequence-task.log` | refused (path read as outside the allowed directory) | n/a |
| `grep -rhoE ... wiki \| sort \| uniq -c`, `grep -c`, `wc -l` (relative paths) | ran | n/a |
| `Glob *` in `~\Downloads\projects` | refused (permission) | n/a |
| `WebSearch` (query: Nvidia market capitalization October 2026) | refused after `ToolSearch` loaded the schema | n/a |

The `dream-sequence` Skill tool loaded, but it only points at the toolkit `SKILL.md`, which `Read` refused. This run followed the procedure as recorded in `HANDOFF.md` and the prior briefs. The log was read with the `Read` and `Grep` tools instead of `tail`.

## Raw Ingestion

| Raw file | Status | Notes |
|---|---|---|
| (none) | blocked | `raw/` resolves to `~/Downloads/projects`, outside the allowed directories. 20 manifest rows are `unprocessed`: 6 are superseded herk duplicates (superseding `processed` records exist), 14 are the `.vtt` pairs awaiting the user's decision. Nothing was written under `raw/`. |

## Wiki Folding

| Page | Action | Notes |
|---|---|---|
| (none) | - | Nothing to fold without `raw/`. |

## Lint Sequence

Scope: no tracked file changed since `6b72d6a`. Each check was re-run anyway.

- Contradictions: 2 on file. C-2026-06-08-001 resolved; C-2026-06-08-002 open (reconciliation proposed, unconfirmed). 0 new.
- Stale claims: **2 windows overdue.** See the table below.
- Duplicate candidates: 0 new.
- Orphaned pages: **0**. `index.md` links 30 unique targets = all 16 concept pages and all 14 source pages.
- Broken links: **0**. `grep -rhoE` returns 88 distinct strings. 86 are real targets and each is an existing file - the same 86 as on 2026-10-05. 2 are prose in `lint.md`: the `](target)` literal and a fragment of a `sed` command in the 2026-10-05 gate table. Bare source-name links occur only in 2 files under `sources/`; bare concept-name links only in 13 files under `concepts/`.
- Missing provenance: **0**. 30 pages carry exactly 1 `Evidence tier` line. `lint.md` had 6 prose lines with the string at the start of this run; this run's `lint.md` entry adds 1.
- Retrieval defects: 0 new.
- Registry drift: **0**. 0 stale `raw/today_06082026/` paths in `processed.md`.
- Manifest integrity: **0 drift**. 55 records: 31 `processed`, 20 `unprocessed`, 4 pre-field. Seventh identical count.
- Provenance path integrity: **not checked**. Requires `raw/`.
- Review-date pattern: **unchanged**. 11 lines in 4 files (`lint.md` 6, `log.md` 2, `open-threads.md` 1, `stale-claims.md` 2, at lines 24 and 36). The 2026-10-05 brief said 12 because it counted matches; `lint.md` has 7 matches on 6 lines. This run added no new literal.

Two counts differ from the 2026-10-05 brief and are not drift: the review-date count (lines against matches, above) and the `](target)` literal (8 matches at the start of this run, 7 on 2026-10-05; the extra one is in the 2026-10-05 `lint.md` entry). This run's `lint.md` entry adds 1 more, so the next run will count 9.

**Repairs made: 0.**

## Stale claims - both review dates have passed

| Window | Machine-checked line | Due | Days overdue on 2026-10-12 | Verdict age |
|---|---|---|---|---|
| Market / finance, 7-day, 5 claims | `stale-claims.md:24` | 2026-08-03 | **70** | 77 days (from 2026-07-27) |
| Model capability, 30-day, 6 claims | `stale-claims.md:36` | 2026-08-26 | **47** | 77 days (from 2026-07-27) |

Neither date was rolled. `WebSearch` was refused, so no claim was re-verified. Rolling a date without a check relabels an unverified claim as verified. The banner and both machine-checked lines in `stale-claims.md` now carry the 2026-10-12 counts. The line numbers did not change.

## Index Repair

- Changes to `wiki/index.md`: none needed.

## Registries

- Changes to `wiki/processed.md`: none.
- Changes to `wiki/source_manifest.jsonl`: none.

## What did not run

| Phase | Blocked by |
|---|---|
| 0 - invariant checker | `python <script>` refused via `Bash` and via `PowerShell` |
| 1-2 - raw ingestion and folding | `raw/` outside the allowed directories; `Glob` refused |
| Stale-claim re-verification | `WebSearch` refused |

No indirection through `python -c` or another wrapper was attempted. Two decisions were deliberately not taken: neither review date was rolled, and the `.vtt` disposition was not decided.

## Recommended Next Actions

Ordered by decay, then by shippability. Unchanged from 2026-10-05 except for the day counts.

1. **Web pass.** 70 and 47 days overdue. One interactive session with `WebSearch` re-verifies 11 claims and sets 2 dates. First read `check-invariants.py` to learn whether its review-date scan covers `stale-claims.md` only or all of `wiki/`. If all of `wiki/`, the 10 prose matches (on 9 lines) in `lint.md`, `log.md` and `open-threads.md` keep it red after the roll.
2. **Wrapper exits non-zero when no new brief lands or the newest brief contains `INCOMPLETE`** (`HANDOFF.md` task 3, item 3). No permission prerequisite. The 2026-10-05 exit 0 is the newest example.
3. **Permission grants** (task 3, items 1-2). Unchanged: `--add-dir` for the toolkit and `~/Downloads/projects`; `--allowedTools` for `WebSearch` and the exact string `Bash(python ~/second-brain/scripts/check-invariants.py)`.
4. **Session-limit retry** (task 3, item 4). Detect the `session limit` message, parse the reset time, wait, retry once.
5. **`.vtt` disposition.** One line: `processed`, `superseded`, or open one file pair. Unchanged.

## Run stamp

- KB commit: this run's `Dream` commit (see `git log`).
- Toolkit commit: **not recorded**. `~/second-brain` is unreadable from this session.
- Phase-0 checker: **not run, before or after.** Refused via `Bash` and `PowerShell` at the start; re-attempted via `Bash` with the exact string `python ~/second-brain/scripts/check-invariants.py` at the end, refused again: `This command requires approval`. This run is INCOMPLETE by its own contract.
