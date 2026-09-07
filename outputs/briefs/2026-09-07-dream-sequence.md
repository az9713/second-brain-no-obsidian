# Dream Sequence Report - 2026-09-07

**Run status: INCOMPLETE.** The phase-0 invariant checker could not execute, at the start or the end. The run does not meet its own completion bar.
**Run type:** lint-only (phases 3-7). Phases 0-2 were blocked, not empty.
**Invoked by:** the weekly `Claude-Dream-Sequence` scheduled task, 2026-09-07T16:45:01 (`.ignore/dream-sequence-task.log`, last line).

This is a **delta report**. The systemic diagnosis is already written in three prior briefs, `HANDOFF.md`, `wiki/lint.md` and `wiki/stale-claims.md`, and restating it a fourth time adds nothing. What follows is only what changed.

## What changed

**One thing, and it is a regression in the sandbox, not in the vault.**

On 2026-08-31 the `python` gate was diagnosed - correctly, by direct test - as blocking the *execution of any python script*, while `python --version` ran freely. That distinction is what made the proposed fix specific: allowlist the exact string `Bash(python ~/second-brain/scripts/check-invariants.py)`.

**This run, `python --version` was itself refused.** The gate widened from "any python script" to "any python invocation". Either `run-dream-sequence.ps1` changed between the two runs or the harness permission model did, and a run inside the sandbox cannot distinguish the two.

The consequence is small but real: the toolkit fix has now been proposed four times, applied zero times, and can no longer be assumed correct as written. Whoever applies it must confirm phase 0 actually goes green rather than trust that the allowlist string is sufficient. A fix specified against a moving permission model decays while it waits. That is a second cost of deferral, quieter than the stale-claim windows but pointing the same direction.

## What ran

Phase 3 lint, at the tightest honest scope. The 2026-08-31 run hand-walked all 37 wiki files and found 0 defects. `git log --name-only` shows exactly five files changed since: `HANDOFF.md` and the four that run wrote itself. Re-walking the other 32 unchanged files would have re-derived a known answer, which is the specific waste the 2026-08-31 lesson warns against.

| Check | Result |
|---|---|
| Broken links | **0** - 40 relative `](target)` links across the 5 changed files, every target resolved against the real tree |
| Orphaned pages | **0** - `index.md` links 30 unique targets: all 16 concept pages, all 14 source pages |
| Missing provenance | **0** - 30/30 pages carry exactly one `Evidence tier` line (31 files match; the 31st is `lint.md`, 3 prose occurrences) |
| Registry drift | **0** - no `raw/today_06082026/` hits in `processed.md`; the 2026-08-17 repair holds |
| Manifest integrity | **0 drift** - 55 records, 31 `processed`, 20 `unprocessed`, 4 pre-field. Identical to the last three runs |
| Contradictions / duplicates / retrieval | **0 new** - nothing folded |
| Provenance path integrity | **not checked** - requires `raw/` |
| Stale claims | **2 overdue** - market 35 days, capability 12 days |

**Repairs made: 0.** Nothing inside the knowledge base had drifted. Phases 4 (index) and 5 (registries) required no changes for the same reason.

## What did not run

| Phase | Blocked by |
|---|---|
| 0 - invariant checker | `python` refused via both `Bash` and `PowerShell`. Not green since 2026-07-27 (6 weeks) |
| 1-2 - raw ingestion and folding | `raw/` resolves to `~/Downloads/projects`, outside the allowed working directory |
| Stale-claim re-verification | `WebSearch` refused (schema loaded via `ToolSearch`, then denied on call - as on 2026-08-24) |

Nothing was written under `raw/`. No attempt was made to reach blocked paths through `python -c` or any other indirection; that is the documented ceiling of the write guard, and going around it would be an evasion of the boundary rather than a use of it.

Two things were deliberately **not** done:

- **Neither `Review by:` date was rolled.** Rolling a date without a real check relabels an unverified claim as verified, which is the one failure `stale-claims.md` exists to prevent.
- **The `.vtt` disposition was not decided.** `HANDOFF.md` task 2 addresses that choice to the user, and its option (c) needs `raw/`. The evidence chain assembled on 2026-08-31 stands unchanged and was not re-investigated.

## One check on a prior finding

The 2026-08-31 lesson - "spend one probe testing a block before planning around it" - was applied rather than quoted. Every gate was re-probed this run instead of inherited: `raw/` read, `python`, `WebSearch`. Two reproduced exactly; the third had moved, which is how the widened gate was found. The lesson paid for itself on its first outing.

One thing that looked like a finding and was not: `Glob raw/*/manifest*` returned "No files found". That is the sandbox declining to follow the symlink, not evidence that `raw/` is empty. It is recorded here so a later run does not mistake it for a coverage result.

## Recommended next actions

Unchanged in substance from 2026-08-31, reordered by what this run learned.

1. **Do the web pass.** Both windows are overdue and only getting older; there is no deadline left to beat. One interactive session with `WebSearch` clears the 5 market claims and the 6 capability claims and sets both dates. Still the largest single reduction in the vault's untrue-content risk.
2. **Apply item 3 of the toolkit fix on its own** - make `run-dream-sequence.ps1` exit non-zero when no new brief lands or the newest brief contains `INCOMPLETE`. It is independent of the permission grants, it is the one part unaffected by the widened `python` gate, and it converts six weeks of silent exit-0 "healthy" reports into a signal. Given the fix has been deferred four times as a three-item package, shipping the one item that does not depend on the moving parts is the higher-yield move.
3. **Then the permission grants** (items 1-2), verifying phase 0 goes green afterwards rather than assuming the allowlist string still works.
4. **Answer the `.vtt` question in one line** - mark `processed`, add a `superseded` status, or open one file pair. Any of the three closes it.

## Run stamp

- KB commit: this run's `Dream` commit (see `git log`).
- Toolkit commit: **not recorded** - `~/second-brain` was unreadable from this session, as in the four prior constrained runs.
- Phase-0 checker: **not run, before or after.** This run is INCOMPLETE by its own contract.
