# Dream Sequence Report - 2026-09-21

**Run status: INCOMPLETE.** The phase-0 invariant checker did not execute at the start or at the end. The run does not meet its own completion bar.
**Run type:** lint-only (phases 3-7). Phases 0-2 were blocked, not empty.
**Invoked by:** the weekly `Claude-Dream-Sequence` scheduled task. The log line reads `=== 2026-09-21T17:27:00 dream sequence start ===` (`.ignore/dream-sequence-task.log`, line 214). The task is scheduled for 16:45. The start was 42 minutes late. The cause is not determinable from inside the KB.

This is a **delta report**. The systemic diagnosis is written in the four prior briefs, `HANDOFF.md`, `wiki/lint.md` and `wiki/stale-claims.md`. Only what changed follows.

## What changed since 2026-09-07

Three events. None of them is inside the wiki.

**1. The 2026-09-14 scheduled run did not start a session.** The log records the start at 16:45:01, then the message `You've hit your session limit, resets 4:50pm (America/Los_Angeles)`, a `SessionEnd hook ... Hook cancelled` error, and `exit code 1` at 16:45:19. No brief exists for 2026-09-14. This is the first fire whose recorded cause is not a permission gate (the 2026-07-27 fire has no recorded cause). It is also the first fire that exited non-zero; the six fires from 2026-08-03 to 2026-09-07 all logged exit 0. The exit code came from `claude.exe` itself. The wrapper still exits 0 when a session runs and writes an `INCOMPLETE` brief, so the wrapper reports a hard failure and does not report a blocked run. That is direct evidence for `HANDOFF.md` task 3, item 3.

**2. A new untracked file sits at the KB root:** `.codex/hooks.json`, dated 2026-09-19. It registers `python -c \"import os,runpy;runpy.run_path(os.path.expanduser('~/second-brain/scripts/guard-raw-write.py'),run_name='__main__')\"` as a `PreToolUse` hook for `Write|Edit|NotebookEdit|Bash|PowerShell`. It is the Codex-harness twin of the `raw/` write guard in `.claude/settings.json`. It is not covered by `.gitignore`. The run instruction is `git add -A`, so this run's `Dream` commit includes it. `.gitignore` was not changed.

**3. The `Review by:` regex now matches 14 lines in 4 wiki files, and 12 of them are prose.** The two machine-checked lines were `stale-claims.md:19` (market, 2026-08-03) and `stale-claims.md:31` (capability, 2026-08-26) at the start of the run; after this run's banner rewrite they sit at lines 24 and 36. The other 12 are historical narrative written by the 2026-08-17 to 2026-09-07 runs, at start-of-run line numbers: `stale-claims.md:5,7`, `lint.md:62,63,115,116,139(x2),146`, `log.md:16,17`, `open-threads.md:8`. The checker's scan scope is not readable from this session. If it scans all of `wiki/`, the web pass will roll the two real dates and the checker will still fail on the 12 prose copies. This run added no new copies of the pattern. The stale-claims banner was rewritten without the pattern, which removes the two copies at `stale-claims.md:5,7`. The 10 copies in `lint.md`, `log.md` and `open-threads.md` are history and were left in place. Confirm the scan scope before the web pass. If the scope is all of `wiki/`, the web-pass session must edit those 10 lines or the checker's regex.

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
| 2026-09-14 | 16:45:01 | session limit, no brief, exit 1 |
| 2026-09-21 | 17:27:00 | this run, lint-only brief |

Exit codes read with `grep -a "exit code" .ignore/dream-sequence-task.log` (the log mixes UTF-16 output, so a plain `grep` reports a binary file). 2026-09-14 is the only non-zero exit recorded. It is the first failure whose recorded cause is not a permission gate; the 2026-07-27 fire has no recorded cause. `Get-ScheduledTaskInfo` via `PowerShell` was refused, so the 17:27 start remains unexplained.

9 fires. 0 complete runs. 5 lint-only briefs. 4 fires with no brief. Last complete run: 2026-07-21 (manual). Last green checker: 2026-07-27 (manual), 56 days ago.

## Gate probes this run, by tool and command string

| Command | Bash | PowerShell |
|---|---|---|
| `python ~/second-brain/scripts/check-invariants.py` | refused (requires approval) | first call: `pwsh timed out after 5000ms` (parser timeout, not a refusal); second call: refused (requires approval) |
| `python --version` | ran, `Python 3.13.5` | refused (requires approval) |
| `ls ~/Downloads/second-brain/raw` | refused (requires approval) | not probed |
| `Read` on `raw/graphify_obsidian_chase_ai` | refused (permission) | n/a |
| `Glob raw/*/source_manifest.jsonl`, `Glob raw/today_09*` | "No files found" - the sandbox does not follow the symlink; not a coverage finding | n/a |
| `WebSearch` | refused after `ToolSearch` loaded the schema | n/a |
| `git status --short` | ran | ran |
| `git log --oneline -3` | ran | not probed |
| `git -C ~/Downloads/second-brain log --name-only --format="== %h %ad %s" --date=short -n 3` | refused (requires approval) | not probed |
| `tail`, `wc -l`, `grep -rhoE ... \| sort \| uniq -c` inside the KB | ran | n/a |

Two cautions on reading this table. The PowerShell parser timeout on the first checker call is a harness fault, not a gate reading; the second call gave the gate reading. The 2026-08-24 note "`git` refused via `PowerShell`" did not record its command string, so `git status --short` running via `PowerShell` today is not evidence that a gate moved.

## What ran: phase 3 lint

Scope: `git status --short` shows the tree clean except `?? .codex/`, so no tracked wiki file changed since the 2026-09-07 run. The 0-defect results carry forward. Each was re-executed anyway with a whole-tree scan, not a 5-file scan.

| Check | Result |
|---|---|
| Broken links | **0**. Every relative Markdown link target across `wiki/` and `HANDOFF.md` was extracted with counts (87 distinct targets). Each resolves to one of: 16 concept pages, 14 source pages, 7 root maintenance files, `source_manifest.jsonl`. The literal `](target)` appears 6 times, all prose in backtick spans in `lint.md`, at start-of-run lines 15, 39, 56, 96 (x2), 132. The 2026-08-31 note recorded 3 at `lint.md:15,51`; the count grew because the 2026-09-07 entry added prose, and the line numbers shifted because entries are prepended. |
| Orphaned pages | **0**. `index.md` links all 16 concept pages and all 14 source pages. |
| Missing provenance | **0**. `Evidence tier` matches 34 times in 31 files: 30 pages with exactly 1, plus `lint.md` with 4 prose occurrences. |
| Registry drift | **0**. `processed.md` has 14 rows; no `raw/today_06082026/` hit. The 2026-08-17 repair holds. |
| Manifest integrity | **0 drift**. 55 records: 31 `processed` (lines 5-32, 39-41), 20 `unprocessed` (lines 33-38, 42-55), 4 pre-field (lines 1-4). Identical to the 2026-08-17, 08-24, 08-31 and 09-07 counts. |
| Contradictions / duplicates / retrieval | **0 new**. Nothing folded. |
| Provenance path integrity | **not checked**. Requires `raw/`. |
| Stale claims | **2 overdue**. See table below. |

**Repairs made: 0.** Phases 4 (index) and 5 (registries) required no change.

## Stale claims

| Window | Machine-checked line | Due | Days overdue on 2026-09-21 | Verdict age |
|---|---|---|---|---|
| Market / finance, 7-day | `stale-claims.md:24` (was 19 at run start) | 2026-08-03 | **49** | 56 days (from 2026-07-27) |
| Model capability, 30-day | `stale-claims.md:36` (was 31 at run start) | 2026-08-26 | **26** | 56 days (from 2026-07-27) |

Neither date was rolled. `WebSearch` was refused, so no claim was re-verified. Rolling a date without a check relabels an unverified claim as verified. 5 market claims and 6 capability claims wait on one interactive session with `WebSearch`.

## What did not run

| Phase | Blocked by |
|---|---|
| 0 - invariant checker | `python <script>` refused via `Bash` and via `PowerShell` |
| 1-2 - raw ingestion and folding | `raw/` resolves to `~/Downloads/projects`, outside the allowed working directory. `Read`, `Glob`, `ls` all failed. |
| Stale-claim re-verification | `WebSearch` refused |

Nothing was written under `raw/`. No indirection through `python -c` or another wrapper was attempted.

Two decisions were deliberately not taken: neither `Review by:` date was rolled, and the `.vtt` disposition (`HANDOFF.md` task 2) was not decided. The `.vtt` evidence chain from 2026-08-31 stands and was not re-investigated.

## Recommended next actions

Ordered by decay, then by shippability.

1. **Web pass.** 49 and 26 days overdue. One interactive session with `WebSearch` clears 11 claims and sets 2 dates. Before rolling the dates, confirm whether the checker scans `Review by:` in `stale-claims.md` only or in all of `wiki/`. If all of `wiki/`, the 10 prose copies in `lint.md`, `log.md` and `open-threads.md` will fail it after the roll.
2. **Wrapper exits non-zero on `INCOMPLETE`** (`HANDOFF.md` task 3, item 3). The 2026-09-14 fire shows the wrapper already passes through a hard `claude.exe` failure as exit 1. It does not do the same for a session that runs and writes `INCOMPLETE`. This item has no permission prerequisite.
3. **Permission grants** (task 3, items 1-2). Unchanged specification: `--add-dir` for the toolkit and `~/Downloads/projects`; `--allowedTools` for `WebSearch` and the exact string `Bash(python ~/second-brain/scripts/check-invariants.py)`. The `python` gate was re-probed this run through both tools and matches the 2026-08-31 and 2026-09-07 readings.
4. **Session-limit collision.** The 2026-09-14 fire at 16:45 hit a limit that reset at 16:50. If the weekly task shares a usage budget with interactive work, a start time after the reset boundary, or a retry after a `session limit` message, avoids the 5-minute collision. This is a toolkit decision.
5. **`.vtt` disposition.** One line: `processed`, `superseded`, or open one file pair. Unchanged.

## Run stamp

- KB commit: this run's `Dream` commit (see `git log`). Includes the previously untracked `.codex/hooks.json`.
- Toolkit commit: **not recorded**. `~/second-brain` is unreadable from this session.
- Phase-0 checker: **not run, before or after.** Refused via `Bash` and `PowerShell` at the start; re-attempted via `Bash` at the end and refused again (requires approval). This run is INCOMPLETE by its own contract.
