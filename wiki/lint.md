# Wiki Lint Report

## Last Lint Run

2026-11-30 (dream sequence - lint-only run; phases 0-2 blocked, see below)

## Summary (2026-11-30 run)

Report: `outputs/briefs/2026-11-30-dream-sequence.md`. Nineteenth fire of the scheduled task (log line 620, `2026-11-30T17:14:40`, 29 min 40 s late); thirteenth lint-only brief; 0 complete runs since 2026-07-21. Delta entry - the systemic diagnosis is unchanged and not restated.

- **Phase 0 checker did NOT run**, at the start or the end. Refused via `Bash` and via `PowerShell` (gate table in the brief). Not green since 2026-07-27, 126 days.
- **Phases 1-2 blocked.** `ls raw` via `Bash` refused. 0 raw files processed - blocked, not "none pending". Nothing written under `raw/`.
- Wiki pages created: 0. Wiki pages updated: 4 (`stale-claims.md`, `lint.md`, `log.md`, `open-threads.md`). Plus `HANDOFF.md` and the brief.
- **Repairs needed: 0.** HEAD at start: `6660ab8` (the 2026-11-23 commit). `git status --short` returned nothing.
- Broken links: **0**. The same 88 distinct non-http strings as on 2026-11-23: 86 real targets plus 2 prose strings in this file. Origin check: 0 sibling-form links in the 7 root files, 0 parent-form links in the root files, 0 root-form links in the 30 concept and source pages.
- Orphaned pages: **0**. `index.md` links 30 unique `concepts/`|`sources/` targets = all 16 concept and 14 source pages.
- Missing provenance: **0**. 30 pages carry exactly 1 `Evidence tier` line. This file had 12 prose lines with the string at the start of this run, as forecast; this entry adds 1, so the next run will count 13.
- Registry drift: **0**. 0 hits for `raw/today_06082026/` in `processed.md`.
- Manifest: unchanged at 55 records - 31 `processed`, 20 `unprocessed`, 4 records without the field. Thirteenth identical count.
- Contradictions: 2 on file (C-2026-06-08-001 resolved, C-2026-06-08-002 open). 0 new. Duplicates / retrieval defects: 0 new.
- Provenance path integrity: **not checked** - requires `raw/`.
- Stale claims: **2 windows OVERDUE** - market **119 days**, capability **96 days**. Neither date rolled. Both verdict sets are 126 days old.
- Review-date pattern: unchanged at 11 lines in 4 files. This entry adds no new literal.
- `.vtt` disposition: unchanged, awaiting the user's one-line decision.

### New this run: four facts outside the wiki

1. **The sign-in for the scheduled task ends before the next fire.** Log lines 621 to 622, first occurrence in the log: `Warning: this sign-in ends between 2026-12-03 and 2026-12-06 (in 2 days at the earliest). Renewing it does not move those dates. Run claude auth login before then, or use claude setup-token for unattended jobs.` The next fire is Monday 2026-12-07, 1 day after the latest end date. Forecast, not observed: that fire will fail to authenticate unless the owner runs one of the two commands first. The phrase "in 2 days" does not agree with the date 2026-12-03, which is 3 days after this fire; the text is quoted as logged.
2. **The 2026-11-23 INCOMPLETE run logged `exit code 0`** (log line 619, 16:49:32). Ninth direct confirmation of the wrapper gap (`HANDOFF.md` task 3 item 3).
3. **The Exa search tool is refused too.** `mcp__claude_ai_Exa__web_search_exa` was loaded by `ToolSearch` and called once with a public query. Result: "requested permissions to use ... but you haven't granted it yet". No earlier run tried this tool. The web block covers both search tools.
4. **`Hook cancelled`: 13 hook-failure lines, unchanged.** A text search gives 15 lines. Lines 496 and 552 are text from the 2026-11-02 and 2026-11-09 session summaries that quote the phrase. The 13 hook-failure lines are at or before line 454. Lines 584 to 618 (the 2026-11-23 session) hold none.

## Summary (2026-11-23 run)

Report: `outputs/briefs/2026-11-23-dream-sequence.md`. Eighteenth fire of the scheduled task (log line 583, `2026-11-23T16:45:02`, on time); twelfth lint-only brief; 0 complete runs since 2026-07-21. Delta entry - the systemic diagnosis is unchanged and not restated.

- **Phase 0 checker did NOT run**, at the start or the end. Refused via `Bash` and via `PowerShell` (gate table in the brief). Not green since 2026-07-27, 119 days.
- **Phases 1-2 blocked.** `ls raw` via `Bash` refused. 0 raw files processed - blocked, not "none pending". Nothing written under `raw/`.
- Wiki pages created: 0. Wiki pages updated: 3 (`stale-claims.md`, `lint.md`, `log.md`). Plus `HANDOFF.md` and the brief.
- **Repairs needed: 0.** HEAD at start: `1c8487e` (the 2026-11-09 commit). `git status --short` returned nothing.
- Broken links: **0**. The same 88 distinct non-http strings as on 2026-11-09: 86 real targets plus 2 prose strings in this file.
- Orphaned pages: **0**. `index.md` links 30 unique `concepts/`|`sources/` targets = all 16 concept and 14 source pages.
- Missing provenance: **0**. 30 pages carry exactly 1 `Evidence tier` line. This file had 11 prose lines with the string at the start of this run, as forecast; this entry adds 1, so the next run will count 12.
- Registry drift: **0**. 0 hits for `raw/today_06082026/` in `processed.md`.
- Manifest: unchanged at 55 records - 31 `processed`, 20 `unprocessed`, 4 records without the field. Twelfth identical count.
- Contradictions: 2 on file (C-2026-06-08-001 resolved, C-2026-06-08-002 open). 0 new. Duplicates / retrieval defects: 0 new.
- Provenance path integrity: **not checked** - requires `raw/`.
- Stale claims: **2 windows OVERDUE** - market **112 days**, capability **89 days**. Neither date rolled. Both verdict sets are 119 days old.
- Review-date pattern: unchanged at 11 lines in 4 files. This entry adds no new literal.
- `.vtt` disposition: unchanged, awaiting the user's one-line decision.

### New this run: two facts outside the wiki

1. **The 2026-11-16 fire did no work and logged `exit code 0`.** Log lines 567 to 582: 16:45:01 to 16:45:42, 41 seconds. The agent hit the skill-file and checker refusals, stopped, and wrote no file. No brief, no commit, no lint. Fourteen days passed between lint-only runs.
2. **The 2026-11-09 INCOMPLETE run logged `exit code 0`** (log line 566). With fact 1, the seventh and eighth direct confirmations of the wrapper gap (`HANDOFF.md` task 3 item 3).

## Summary (2026-11-09 run)

Report: `outputs/briefs/2026-11-09-dream-sequence.md`. Sixteenth fire of the scheduled task (log line 511, `2026-11-09T16:45:01`, on time); eleventh lint-only brief; 0 complete runs since 2026-07-21. Delta entry - the systemic diagnosis (2026-08-17 to 2026-10-19 entries below) is unchanged and not restated.

- **Phase 0 checker did NOT run**, at the start or the end. Refused via `Bash` and via `PowerShell` (gate table below). Not green since 2026-07-27, 105 days.
- **Phases 1-2 blocked.** `ls raw` via `Bash` refused; `Read` on one manifest `raw_file` refused; `Glob` on `~\Downloads\projects` refused. 0 raw files processed - blocked, not "none pending". Nothing written under `raw/`.
- Wiki pages created: 0. Wiki pages updated: 4 (`stale-claims.md`, `lint.md`, `log.md`, `open-threads.md`). Plus `HANDOFF.md` and the brief.
- **Repairs needed: 0.** HEAD at start: `9c654f0` (the 2026-11-02 commit). `git status --short` returned nothing, so no tracked file changed since that commit and no owner file is swept into this run's commit.
- Broken links: **0**. 88 distinct non-http strings, the same 86 real targets plus the same 2 prose strings in this file. Each string was matched by eye against the `Glob` listing of `wiki/` (37 markdown files and 2 `.jsonl` files). The second search over `README.md`, `HANDOFF.md`, the move note, `docs/` and `templates/` gave 11 links; all resolve to the 5 files in `docs/`. `outputs/` was not scanned.
- Orphaned pages: **0**. `index.md` links 30 unique `concepts/`|`sources/` targets = all 16 concept and 14 source pages.
- Missing provenance: **0**. 30 pages carry exactly 1 `Evidence tier` line. This file had 10 prose lines with the string at the start of this run, as forecast; this entry adds 1, so the next run will count 11.
- Registry drift: **0**. 0 hits for `raw/today_06082026/` in `processed.md`.
- Manifest: unchanged at 55 records - field `processing_status`: 31 `processed`, 20 `unprocessed`, 4 records without the field. Eleventh identical count.
- Contradictions: 2 on file (C-2026-06-08-001 resolved, C-2026-06-08-002 open). 0 new. Duplicates / retrieval defects: 0 new.
- Provenance path integrity: **not checked** - requires `raw/`.
- Stale claims: **2 windows OVERDUE** - market **98 days**, capability **75 days**. Neither date rolled. Both verdict sets are 105 days old.
- Review-date pattern: unchanged at 11 lines in 4 files (`lint.md` 6, `log.md` 2, `open-threads.md` 1, `stale-claims.md` 2 at lines 24 and 36). This entry adds no new literal.
- Link-literal count: the placeholder link literal around the word `target` has 10 matches in `-o` mode, the same figure as on 2026-11-02. This entry adds none.
- `.vtt` disposition: unchanged, awaiting the user's one-line decision.

### New this run: three facts outside the wiki

1. **The 2026-11-02 INCOMPLETE run logged `exit code 0`** (log line 510, 17:00:46). Sixth direct confirmation, after 2026-08-17, 2026-10-05, 2026-10-12, 2026-10-19 and 2026-10-26, that the wrapper reports success for a run whose own brief says `INCOMPLETE` (`HANDOFF.md` task 3 item 3).
2. **Log lines 457 to 509 (the 2026-11-02 session) hold no `Hook cancelled` line.** The count stays at 13 lines, all at or before line 454. This is a datum only. It does not show that the MMS session capture succeeded on 2026-11-02.
3. **The `Read` refusal on a `raw/` file names the junction target.** The call was `Read` on `raw\today_MMDDYYYY_brain_dump\today_06082026\sources.txt` (manifest line 5). The error says the path "resolves through a symlink to `~\Downloads\projects\today_MMDDYYYY_brain_dump\today_06082026\sources.txt`, which is outside the allowed working directories". So `raw/` still points at `projects`. This run cannot say whether that file, or `projects`, still exists; the refusal is a permission result.

### Gate probes, named by tool and command string (2026-11-09)

Only the probes that this run made are listed.

| Tool | Command or target | Result |
|---|---|---|
| `Read` | toolkit `second-brain-dream-sequence/SKILL.md` | refused ("requested permissions to read ... but you haven't granted it yet") |
| `Skill` | `dream-sequence` | loaded; it only points at the unreadable toolkit `SKILL.md` |
| `Bash` | `python ~/second-brain/scripts/check-invariants.py; echo "EXIT=$?"` | refused ("contains multiple operations"; the `python` part and the `echo` part "require approval") |
| `PowerShell` | the checker command followed by `; "EXIT=$LASTEXITCODE"` | refused ("Command contains expandable strings with embedded expressions"); this refusal is about the second statement, not about `python` |
| `Bash` | `python ~/second-brain/scripts/check-invariants.py` (alone) | refused ("This command requires approval"), at the start and at the end |
| `PowerShell` | `python ~/second-brain/scripts/check-invariants.py` (alone) | refused ("The following part requires approval"), at the start |
| `Bash` | `python --version` | ran (`Python 3.13.5`) |
| `Bash` | `ls raw` | refused ("may only list files in the allowed working directories") |
| `Read` | `raw\today_MMDDYYYY_brain_dump\today_06082026\sources.txt` | refused; the error names the `projects` target (fact 3 above) |
| `Glob` | `*` on `~\Downloads\projects` | refused (permission) |
| `WebSearch` | query: BofA global fund manager survey November 2026 most crowded trade | refused after `ToolSearch` loaded the schema |
| `Bash` | `git status --short`, `git log -3 --format=...`, `wc -l`, `grep` with relative paths | ran |

## Summary (2026-11-02 run)

Report: `outputs/briefs/2026-11-02-dream-sequence.md`. Fifteenth fire of the scheduled task (log line 456, `2026-11-02T16:50:28`, 5 min 28 s after the 16:45 schedule); tenth lint-only brief; 0 complete runs since 2026-07-21. Delta entry - the systemic diagnosis (2026-08-17 to 2026-10-19 entries below) is unchanged and not restated.

- **Phase 0 checker did NOT run**, at the start or the end. Refused via `Bash` and via `PowerShell` (gate table below). Not green since 2026-07-27, 98 days.
- **Phases 1-2 blocked.** `ls raw` via `Bash` refused with the same wording as on 2026-10-26; `Glob` on `~\Downloads\projects` refused. These are permission results. They show neither that `projects` exists nor that it was deleted. 0 raw files processed - blocked, not "none pending". Nothing written under `raw/`.
- Wiki pages created: 0. Wiki pages updated: 4 (`stale-claims.md`, `lint.md`, `log.md`, `open-threads.md`). Plus `HANDOFF.md` and the brief.
- **Repairs needed: 0.** HEAD at start: `49189ea` (the 2026-10-26 commit). `git status --short` returned nothing, so no owner file is swept into this run's commit.
- Broken links: **0**. Method: `grep -ohE` over `wiki/*.md`, `wiki/concepts/*.md` and `wiki/sources/*.md` gave 88 distinct non-http strings. Each one was matched by hand against the directory listing of `wiki/`, because the shell loop that tests each path was refused. 86 are real targets. The other 2 are prose strings in this file. A second `Grep` over `README.md`, `HANDOFF.md`, the move note, `docs/` and `templates/` gave 11 links; all resolve to the 5 files in `docs/`. `outputs/` was not scanned.
- Orphaned pages: **0**. `index.md` links 30 unique `concepts/`|`sources/` targets = all 16 concept and 14 source pages.
- Missing provenance: **0**. 30 pages carry exactly 1 `Evidence tier` line. This file had 9 prose lines with the string at the start of this run, as forecast; this entry adds 1, so the next run will count 10.
- Registry drift: **0**. 0 hits for `raw/today_06082026/` in `processed.md`.
- Manifest: unchanged at 55 records - field `processing_status`: 31 `processed`, 20 `unprocessed`, 4 records without the field. Tenth identical count.
- Contradictions: 2 on file (C-2026-06-08-001 resolved, C-2026-06-08-002 open). 0 new. Duplicates / retrieval defects: 0 new.
- Provenance path integrity: **not checked** - requires `raw/`.
- Stale claims: **2 windows OVERDUE** - market **91 days**, capability **68 days**. Neither date rolled. Both verdict sets are 98 days old.
- Review-date pattern: unchanged at 11 lines in 4 files (`lint.md` 6, `log.md` 2, `open-threads.md` 1, `stale-claims.md` 2 at lines 24 and 36). This entry adds no new literal.
- Link-literal count: the placeholder link literal around the word `target` has 10 matches on 9 lines (`lint.md` 9 matches on 8 lines, `log.md` 1 on 1). Count mode gives 9 and `-o` mode gives 10. The figure is unchanged from 2026-10-26. This entry adds none.
- `.vtt` disposition: unchanged, awaiting the user's one-line decision.

### New this run: two findings outside the wiki

1. **The 2026-10-26 INCOMPLETE run logged `exit code 0`** (log line 455, 17:11:39). Fifth direct confirmation, after 2026-08-17, 2026-10-05, 2026-10-12 and 2026-10-19, that the wrapper reports success for a run whose own brief says `INCOMPLETE` (`HANDOFF.md` task 3 item 3).
2. **`Hook cancelled` appears on 13 lines of `.ignore/dream-sequence-task.log`**, from line 9 to line 454. Lines 447 to 454 (the 2026-10-26 session) name two `SessionEnd` hooks: `~\mms\scripts\capture-session-end.ps1` and a plugin `session-lifecycle-hook.mjs`. So this is not new. The 2026-09-21 run quoted the phrase once, for the 2026-09-14 fire (the `SessionEnd hook ... Hook cancelled` text in the 2026-09-21 entry below and at line 13 of its brief). It did not report it as a finding, and no earlier report names either hook. This run did not read the other 10 lines or the two hooks. It cannot say whether MMS lost the session capture. Search caution: the session text in this log is UTF-16, so a plain ASCII `grep` for the phrase finds 0 lines. Use a pattern that allows a byte between letters.

### Gate probes, named by tool and command string (2026-11-02)

| Command | `Bash` | `PowerShell` |
|---|---|---|
| `Read` on the toolkit `second-brain-dream-sequence/SKILL.md` | refused (permission) | n/a |
| `python ~/second-brain/scripts/check-invariants.py; echo "exit=$?"` | refused (`python` and `echo` parts "require approval") | n/a |
| `python ~/second-brain/scripts/check-invariants.py` (alone) | refused ("requires approval"), at the start and at the end | refused ("requires approval"), at the start |
| `ls raw` | refused (outside the allowed directory) | n/a |
| `Glob *` on `~\Downloads\projects` | refused (permission) | n/a |
| `WebSearch` (query: BofA fund manager survey October 2026 most crowded trade) | refused after `ToolSearch` loaded the schema | n/a |
| `Skill` `dream-sequence` | loaded; it only points at the unreadable toolkit `SKILL.md` | n/a |
| shell `for` loop that tests each link path with `[ -e ... ]` | refused ("A variable in this command can't be checked") | n/a |
| `grep -n "=== 2026-1"` on the task log | ran, but returned only "Binary file matches"; `grep -an` gave the lines | n/a |
| `printf ... >> wiki/log.md` with the string `raw/` in the text | blocked by the `raw/` write guard hook (text match; write target was inside the KB; the `Edit` tool wrote the entry) | n/a |
| `git status --short`, `git log -3`, `wc -l`, `tail` with relative paths | ran | not probed |

## Summary (2026-10-26 run)

Report: `outputs/briefs/2026-10-26-dream-sequence.md`. Fourteenth fire of the scheduled task (log line 388, `2026-10-26T16:58:50`, 13 min 50 s after the 16:45 schedule); ninth lint-only brief; 0 complete runs since 2026-07-21. Delta entry - the systemic diagnosis (2026-08-17 to 2026-10-19 entries below) is unchanged and not restated.

- **Phase 0 checker did NOT run**, at the start or the end. Refused via `Bash` and via `PowerShell` (gate table below). Not green since 2026-07-27, 91 days.
- **Phases 1-2 blocked.** `ls raw` via `Bash` refused with the same wording as on 2026-10-19; `Glob` on `~\Downloads\projects` refused. The junction still resolves outside the KB. This run cannot tell whether `projects` was deleted. 0 raw files processed - blocked, not "none pending". Nothing written under `raw/`.
- Wiki pages created: 0. Wiki pages updated: 4 (`stale-claims.md`, `lint.md`, `log.md`, `open-threads.md`). Plus `HANDOFF.md` and the brief.
- **Repairs needed: 0.** HEAD at start: `8f51f08` (the 2026-10-19 commit). `git status --short` returned nothing, so no owner file is swept into this run's commit.
- Broken links: **0**. 88 distinct non-http strings, the same 86 real targets plus the same 2 prose strings in this file.
- Orphaned pages: **0**. `index.md` links 30 unique `concepts/`|`sources/` targets = all 16 concept and 14 source pages.
- Missing provenance: **0**. 30 pages carry exactly 1 `Evidence tier` line. This file had 8 prose lines with the string at the start of this run, as forecast; this entry adds 1, so the next run will count 9.
- Registry drift: **0**. 0 hits for `raw/today_06082026/` in `processed.md`.
- Manifest: unchanged at 55 records - field `processing_status`: 31 `processed`, 20 `unprocessed`, 4 records without the field. Ninth identical count.
- Contradictions: 2 on file (C-2026-06-08-001 resolved, C-2026-06-08-002 open). 0 new. Duplicates / retrieval defects: 0 new.
- Provenance path integrity: **not checked** - requires `raw/`. The 2026-10-19 risk (planned delete of `projects`) is unchanged and unverifiable from this run.
- Stale claims: **2 windows OVERDUE** - market **84 days**, capability **61 days**. Neither date rolled. Both verdict sets are 91 days old.
- Review-date pattern: unchanged at 11 lines in 4 files (`lint.md` 6, `log.md` 2, `open-threads.md` 1, `stale-claims.md` 2 at lines 24 and 36). This entry adds no new literal.
- Link-literal count: the placeholder link literal around the word `target` has 10 matches (9 in this file, 1 in `log.md`), the same as on 2026-10-19. This entry adds none.
- `.vtt` disposition: unchanged, awaiting the user's one-line decision.

### New this run: one finding outside the wiki

1. **The 2026-10-19 INCOMPLETE run logged `exit code 0`** (log line 387, 16:54:02). Fourth direct confirmation, after 2026-08-17, 2026-10-05 and 2026-10-12, that the wrapper reports success for a run whose own brief says `INCOMPLETE` (`HANDOFF.md` task 3 item 3).

### Gate probes, named by tool and command string

| Command | `Bash` | `PowerShell` |
|---|---|---|
| `Read` on the toolkit `second-brain-dream-sequence/SKILL.md` | refused (permission) | n/a |
| `cd ~/Downloads/second-brain && python ~/second-brain/scripts/check-invariants.py; echo "EXIT=$?"` | refused (`python` and `echo` parts "require approval") | n/a |
| `python ~/second-brain/scripts/check-invariants.py` (alone) | refused ("requires approval"), at the start and at the end | refused ("requires approval") |
| `ls raw` | refused (outside the allowed directory) | n/a |
| `Glob *` on `~\Downloads\projects` | refused (permission) | n/a |
| `WebSearch` (query: BofA fund manager survey October 2026 most crowded trade) | refused after `ToolSearch` loaded the schema | n/a |
| `Skill` `dream-sequence` | loaded; it only points at the unreadable toolkit `SKILL.md` | n/a |
| one multi-line lint command with `echo`, `ls wiki/concepts` and `grep -v ':0$'` / `grep -v ':1$'` filters | refused (those parts "require approval"); re-run as single commands, which ran | n/a |
| single `grep`, `wc`, `sort`, `uniq` pipelines with relative paths | ran | n/a |

## Summary (2026-10-19 run)

Report: `outputs/briefs/2026-10-19-dream-sequence.md`. Thirteenth fire of the scheduled task (log line 359, `2026-10-19T16:45:01`, on time); eighth lint-only brief; 0 complete runs since 2026-07-21. Delta entry - the systemic diagnosis (2026-08-17 to 2026-09-21 entries below) is unchanged and not restated.

- **Phase 0 checker did NOT run**, at the start or the end. Refused via `Bash` and via `PowerShell` (gate table below). Not green since 2026-07-27, 84 days.
- **Phases 1-2 blocked.** `raw/` still resolves outside the allowed directory (`ls raw` refused). Its contents are unknown to this run. 0 raw files processed - blocked, not "none pending". Nothing written under `raw/`.
- Wiki pages created: 0. Wiki pages updated: 4 (`stale-claims.md`, `lint.md`, `log.md`, `open-threads.md`). Plus `HANDOFF.md` and the brief.
- **Repairs needed: 0.** HEAD at start: `dcb09eb`. The two 2026-10-12 commits (`6c569e5` 17:13:02, `dcb09eb` 17:15:02) are that run's brief and its own correction, not a defect. The only uncommitted changes at start were the owner's: `README.md` (modified) and `MOVE_NOTE_2026-10-15.md` (untracked). This run's `git add -A` commits both, as instructed. To reverse: `git checkout HEAD~1 -- README.md` and delete `MOVE_NOTE_2026-10-15.md` from the index with `git rm --cached`.
- Broken links: **0**. `grep -rhoE` over `wiki/` returns 88 distinct non-http strings: the same 86 real targets as on 2026-10-12, plus the 2 prose strings in this file. Bare source-name links occur only in 2 files under `sources/`; bare concept-name links only in 13 files under `concepts/`; bare root-file links only in 4 root files (`contradictions.md`, `index.md`, `lint.md`, `open-threads.md`).
- Orphaned pages: **0**. `index.md` links 30 unique `concepts/`|`sources/` targets = all 16 concept and 14 source pages.
- Missing provenance: **0**. 30 pages carry exactly 1 `Evidence tier` line. This file has 7 prose lines with the string at the start of this run (6 + 1 from the 2026-10-12 entry, as forecast); this entry adds 1, so the next run will count 8.
- Registry drift: **0**. 0 hits for `raw/today_06082026/` in `processed.md`.
- Manifest: unchanged at 55 records - field `processing_status`: 31 `processed`, 20 `unprocessed`, 4 records without the field. Eighth identical count.
- Contradictions: 2 on file (C-2026-06-08-001 resolved, C-2026-06-08-002 open). 0 new. Duplicates / retrieval defects: 0 new.
- Provenance path integrity: **not checked** - requires `raw/`. New risk, from the owner's 2026-10-15 `README.md` section: `~\Downloads\projects` is planned for deletion. After that, `raw/` is a dead junction, and the 5 `raw/` paths cited by wiki pages resolve only if restored from `D:\Downloads_projects_10142026`. 2 of the 5 (`raw/inbox`, `raw/today_06082026`) are not in that backup. The table is in `README.md`.
- Stale claims: **2 windows OVERDUE** - market **77 days**, capability **54 days**. Neither date rolled. Both verdict sets are 84 days old.
- Review-date pattern: unchanged at 11 lines in 4 files (`lint.md` 6, `log.md` 2, `open-threads.md` 1, `stale-claims.md` 2 at lines 24 and 36). This entry adds no new literal.
- Link-literal count: the placeholder link literal quoted in earlier entries (link syntax around the word `target`) has 10 matches at the start of this run - 9 in this file, 1 in `log.md` (from the 2026-10-12 log entry). The 2026-10-12 forecast of 9 counted this file only. Not drift. This entry adds none.
- `.vtt` disposition: unchanged, awaiting the user's one-line decision. Option (c) (open one file pair) depends on `projects` still existing.

### New this run: three findings outside the wiki

1. **The 2026-10-12 INCOMPLETE run logged `exit code 0`** (log line 358, 17:15:21). Third direct confirmation, after 2026-08-17 and 2026-10-05, that the wrapper reports success for a run whose own brief says `INCOMPLETE` (`HANDOFF.md` task 3 item 3).
2. **`raw/` is about to lose its target.** The owner's 2026-10-15 `README.md` section and `MOVE_NOTE_2026-10-15.md` record that the KB was moved into `projects` and back on 2026-10-15, that `raw/` is a junction to `~\Downloads\projects`, and that `projects` is planned for deletion after a backup to `D:`. The README says: do not run the dream sequence or `capture-folder` against an empty `projects`. This run did not read `raw/` (gate), so it did not act against that rule.
3. **Two `raw/` probes gave different shapes of answer.** `Glob raw/*` returned "No files found"; `ls raw` via `Bash` was refused as outside the allowed directory. The refusal proves only that the junction still resolves outside the KB. The empty `Glob` result does not show that `raw/` is empty: `Glob` may not follow junctions, or the gate may return empty without an error. Earlier runs globbed `~\Downloads\projects` directly, so their row is not comparable.

### Gate probes, named by tool and command string

| Command | `Bash` | `PowerShell` |
|---|---|---|
| `Read` on the toolkit `second-brain-dream-sequence/SKILL.md` | refused (permission) | n/a |
| `cd ~/Downloads/second-brain && python ~/second-brain/scripts/check-invariants.py; echo "EXIT=$?"` | refused (`python` and `echo` parts "require approval") | n/a |
| `python ~/second-brain/scripts/check-invariants.py` (alone) | refused ("requires approval"), at the start and at the end | refused ("requires approval") |
| `python --version` | ran (`Python 3.13.5`) | not probed |
| `ls raw` | refused (outside the allowed directory) | n/a |
| `Test-Path ~\Downloads\projects` | n/a | refused (outside the allowed directory) |
| `Glob raw/*` in the KB | "No files found" (not a refusal; not evidence that `raw/` is empty) | n/a |
| `git status --short`, `git log -4 --stat`, `git diff README.md` | ran | not probed |
| `grep`, `wc`, `sort`, `uniq` pipelines with relative paths | ran | n/a |
| `WebSearch` (query: Nvidia market capitalization October 2026) | refused after `ToolSearch` loaded the schema | n/a |
| `Skill` `dream-sequence` | loaded; it only points at the unreadable toolkit `SKILL.md` | n/a |

## Summary (2026-10-12 run)

Report: `outputs/briefs/2026-10-12-dream-sequence.md`. Twelfth fire of the scheduled task; seventh lint-only brief; 0 complete runs since 2026-07-21. Delta entry - the systemic diagnosis (2026-08-17 to 2026-09-21 entries below) is unchanged and not restated. Line numbers in this entry are as of the start of the 2026-10-12 run.

- **Phase 0 checker did NOT run**, at the start or the end. Refused via `Bash` and via `PowerShell` (gate table below). Not green since 2026-07-27, 77 days.
- **Phases 1-2 blocked.** `raw/` unreadable (`Glob *` on `~\Downloads\projects` refused). 0 raw files processed - blocked, not "none pending". Nothing written under `raw/`.
- Wiki pages created: 0. Wiki pages updated: 4 (`stale-claims.md`, `lint.md`, `log.md`, `open-threads.md`). Plus `HANDOFF.md` and the brief.
- **Repairs needed: 0.** `git status --short` returned nothing; HEAD is `6b72d6a` (the 2026-10-05 commit). No tracked file changed between the two runs.
- Broken links: **0**. `grep -rhoE` over `wiki/` returns 88 distinct strings. 86 are real targets, each an existing file (16 concept pages, 14 source pages, 7 root maintenance files, `source_manifest.jsonl`), the same 86 as on 2026-10-05. The other 2 are prose in this file: the `](target)` literal (8 matches; 7 on 2026-10-05, the extra one is in the 2026-10-05 entry itself) and a fragment of the `sed` command string in the 2026-10-05 gate table. Bare source-name links occur only in 2 files under `sources/`; bare concept-name links only in 13 files under `concepts/`.
- Orphaned pages: **0**. `index.md` links 30 unique `concepts/`|`sources/` targets = all 16 concept and 14 source pages.
- Missing provenance: **0**. 30 pages carry exactly 1 `Evidence tier` line. This file has 6 prose lines with the string.
- Registry drift: **0**. 0 hits for `raw/today_06082026/` in `processed.md`.
- Manifest: unchanged at 55 records - 31 `processed`, 20 `unprocessed`, 4 pre-field. Seventh identical count.
- Contradictions: 2 on file (C-2026-06-08-001 resolved, C-2026-06-08-002 open). 0 new. Duplicates / retrieval defects: 0 new.
- Provenance path integrity: **not checked** - requires `raw/`.
- Stale claims: **2 windows OVERDUE** - market **70 days**, capability **47 days**. Neither date rolled. Both verdict sets are 77 days old.
- Review-date pattern: unchanged. `Grep` count mode reports 11 **lines** in 4 files (`lint.md` 6, `log.md` 2, `open-threads.md` 1, `stale-claims.md` 2 at lines 24 and 36). The 2026-10-05 figure of 12 counted **matches** (`lint.md` has 6 lines with 7 matches). Same content, different unit. This entry adds no new literal.
- `.vtt` disposition: unchanged, awaiting the user's one-line decision.

### New this run: three findings outside the wiki

1. **The Bash read gate did not recognise a POSIX-form KB path.** `tail -n 40 ~/Downloads/second-brain/.ignore/dream-sequence-task.log` was refused with "may only read the end of files from the allowed working directories ... '~\Downloads\second-brain'", although the file is inside that folder. That error text is the evidence. `git -C ~/Downloads/second-brain status --short` was also refused ("requires approval"), while `git status --short` ran. That is consistent with the same cause but does not prove it: the `-C` flag may be the trigger (a `git -C` call was also refused on 2026-09-21), and the Windows form `git -C C:/Users/...` was not probed. The chained `cd <kb> && ...` refusals of 2026-09-21 and 2026-10-05 are fully explained by the `python` gate; this run's chained attempt listed only `python` and `echo` as parts needing approval, not `cd`. In `Bash`, use paths relative to the KB root.
2. **The 2026-10-05 INCOMPLETE run logged `exit code 0`** (`.ignore/dream-sequence-task.log` line 320, at 17:00:19). Second direct confirmation, after 2026-08-17, that the wrapper reports success for a run whose own brief says `INCOMPLETE` (`HANDOFF.md` task 3 item 3).
3. **This fire started late.** Log line 321: `=== 2026-10-12T17:06:47 dream sequence start ===`, 21 min 47 s after the 16:45 schedule. Second late start after 2026-09-21 (17:27:00). Cause not determinable from inside the KB.

### Gate probes, named by tool and command string

| Command | `Bash` | `PowerShell` |
|---|---|---|
| `Read` on the toolkit `second-brain-dream-sequence/SKILL.md` | refused (permission) | n/a |
| `cd ~/Downloads/second-brain && python ~/second-brain/scripts/check-invariants.py; echo "exit=$?"` | refused (both parts "require approval") | n/a |
| `python ~/second-brain/scripts/check-invariants.py` (alone) | refused ("requires approval"), at the start and at the end | refused ("requires approval") |
| `python --version` | ran (`Python 3.13.5`) | not probed |
| `git -C ~/Downloads/second-brain status --short` | refused ("requires approval") | not probed |
| `git status --short`, `git log --oneline -3` | ran | not probed |
| `tail -n 40 ~/Downloads/second-brain/.ignore/dream-sequence-task.log` | refused (path read as outside the allowed directory) | n/a |
| `grep -rhoE ... wiki \| sort \| uniq -c`, `grep -c`, `wc -l` with relative paths | ran | n/a |
| `Glob *` in `~\Downloads\projects` | refused (permission) | n/a |
| `WebSearch` (query: Nvidia market capitalization October 2026) | refused after `ToolSearch` loaded the schema | n/a |
| `Skill` `dream-sequence` | loaded; it only points at the unreadable toolkit `SKILL.md` | n/a |

## Summary (2026-10-05 run)

Report: `outputs/briefs/2026-10-05-dream-sequence.md`. Eleventh fire of the scheduled task; sixth lint-only brief; 0 complete runs since 2026-07-21. Delta entry - the systemic diagnosis (2026-08-17 to 2026-09-21 entries below) is unchanged and not restated. Line numbers in this entry are as of the start of the 2026-10-05 run.

- **Phase 0 checker did NOT run**, at the start or the end. Refused via `Bash` and via `PowerShell` (gate table below). Not green since 2026-07-27, 70 days.
- **Phases 1-2 blocked.** `raw/` unreadable (`Glob` on `~\Downloads\projects\today_06082026` refused). 0 raw files processed - blocked, not "none pending". Nothing written under `raw/`.
- Wiki pages created: 0. Wiki pages updated: 4 (`stale-claims.md`, `lint.md`, `log.md`, `open-threads.md`). Plus `HANDOFF.md`, `.gitignore` and the brief.
- **Repairs needed: 0.** `git status --short` showed only `?? .serena/` (see finding 2); no tracked file changed since the 2026-09-21 commits.
- Broken links: **0**. Whole-tree scan of `wiki/` and `HANDOFF.md`: 86 distinct resolvable target strings (37 from root-level `wiki/*.md`, 49 from `concepts/` and `sources/`), every one an existing file - 16 concept pages, 14 source pages, 7 root maintenance files, `source_manifest.jsonl`. Bare sibling links sit only in the correct folder (0 bare source names in `concepts/`, 0 bare concept names in `sources/`). The prose literal `](target)` matches 7 times on 6 lines of this file (15, 53, 77, 94 x2, 134, 170). The 2026-09-21 run counted 87 distinct targets. No tracked file changed between the two runs, so the difference of 1 is a counting-method difference (most likely the prose literal), not a removed link. `HANDOFF.md` has 0 Markdown links.
- Orphaned pages: **0**. `index.md` links 30 unique `concepts/`|`sources/` targets = all 16 concept and 14 source pages.
- Missing provenance: **0**. 30 pages carry exactly 1 `Evidence tier` line; this file has 5 prose occurrences (was 4).
- Registry drift: **0**. `processed.md` has 14 data rows; 0 hits for `raw/today_06082026/`.
- Manifest: unchanged at 55 records - 31 `processed`, 20 `unprocessed` (6 superseded herk duplicates + 14 `.vtt`), 4 pre-field. Sixth identical count.
- Contradictions: 2 on file (C-2026-06-08-001 resolved, C-2026-06-08-002 open). 0 new. Duplicates / retrieval defects: 0 new.
- Provenance path integrity: **not checked** - requires `raw/`.
- Stale claims: **2 windows OVERDUE** - market **63 days**, capability **40 days**. Neither date rolled. Both verdict sets are 70 days old.
- Review-date pattern count: 12 hits in `wiki/` (2 machine-checked at `stale-claims.md:24,36`, 10 prose in this file, `log.md`, `open-threads.md`), unchanged by this run. This entry adds no new literal.
- `.vtt` disposition: unchanged, awaiting the user's one-line decision.

### New this run: two findings outside the wiki

1. **The 2026-09-28 fire failed on a session limit, and the reset time moved.** `.ignore/dream-sequence-task.log`: start 16:45:01, `You've hit your session limit` with reset `7pm (America/Los_Angeles)`, `exit code 1` at 16:45:14, no brief. The 2026-09-14 fire reset at 16:50. The two reset times are 2 h 10 min apart, so the reset boundary is not fixed. A fixed later start time does not avoid the collision. Only a retry after the reset time parsed from the message is robust. The 2026-10-05 fire started on schedule at 16:45:02.
2. **`.serena/` appeared untracked at the KB root at 16:45 today.** The `serena` MCP server created it when this session connected (`project.yml`, `project.local.yml`, its own `.gitignore`, empty `memories/`). It is a session artifact, not KB content, and the remote `second-brain-no-obsidian` is a public snapshot. This run added one line, `.serena/`, to `.gitignore` under "OS and editor noise", so `git add -A` does not commit it. This differs from the `.codex/hooks.json` precedent (2026-09-21), which was a user-written guard file. Reverse by deleting that line.

### Gate probes, named by tool and command string

| Command | `Bash` | `PowerShell` |
|---|---|---|
| `python ~/second-brain/scripts/check-invariants.py` (alone) | refused ("requires approval") | refused ("requires approval") |
| same, chained (`cd <kb> && ... ; echo "EXIT=$?"` / `; "EXIT=$LASTEXITCODE"`) | refused | rejected by the parser ("expandable strings with embedded expressions") - not a gate reading |
| `Read` on the toolkit `second-brain-dream-sequence/SKILL.md` | refused (permission) | n/a |
| `ls <toolkit> <toolkit>/scripts <toolkit>/.claude/skills/second-brain-dream-sequence 2>&1 \| head -50` | refused | not probed |
| `Glob *` in `~\Downloads\projects\today_06082026` | refused (permission) | n/a |
| `WebSearch` | refused after `ToolSearch` loaded the schema | n/a |
| `git status --short`, `git log --oneline -3`, `git remote -v`, `tail`, `wc`, `grep`, `cat` inside the KB | ran | not probed |
| `for f in ...; do ... done` link loop; `sed 's/^](//; ...'`; `awk -F:`; `grep -v ':0$'` | refused ("variable can't be checked" / "requires approval") | not probed |

`python --version` was not probed this run. Hand-lint pipelines in this harness must use `grep -o`, `sort`, `uniq -c` and `wc` only; loops, `sed` substitutions and `awk` are refused.

## Summary (2026-09-21 run)

Report: `outputs/briefs/2026-09-21-dream-sequence.md`. Ninth fire of the scheduled task; fifth lint-only brief; 0 complete runs since 2026-07-21. Delta entry - the systemic diagnosis below (2026-08-17 to 2026-09-07) is unchanged and not restated.

- **Phase 0 checker did NOT run**, at the start or the end. Refused via `Bash` (requires approval) and via `PowerShell` (first call: parser timeout `pwsh timed out after 5000ms`, which is a harness fault not a gate reading; second call: requires approval). Not green since 2026-07-27, 56 days.
- **Phases 1-2 blocked.** `raw/` unreadable through `Read`, `Glob` and `Bash ls`. 0 raw files processed - blocked, not "none pending". Nothing written under `raw/`.
- Wiki pages created: 0. Wiki pages updated: 4 (`stale-claims.md`, `lint.md`, `log.md`, `open-threads.md`). Plus `HANDOFF.md` and the brief.
- **Repairs needed: 0.** `git status --short` showed the tree clean except `?? .codex/`; no tracked wiki file changed since 2026-09-07.
- Broken links: **0**. Whole-tree scan this time, not 5-file: every relative Markdown link target in `wiki/` and `HANDOFF.md` extracted with counts (87 distinct targets), each resolved to one of 16 concept pages, 14 source pages, 7 root maintenance files, `source_manifest.jsonl`. The literal `](target)` appears 6 times, all backtick prose in this file - at lines 15, 39, 56, 96 (x2), 132 as numbered before this entry was prepended. The 2026-08-31 correction said 3; the count grew with the 2026-09-07 prose. Line numbers in this file shift with every prepended entry, so every line reference in this entry is "as of the start of the 2026-09-21 run" unless stated otherwise.
- Orphaned pages: **0**. `index.md` links all 16 concept and 14 source pages.
- Missing provenance: **0**. `Evidence tier` matches 34 times in 31 files: 30 pages with exactly 1; this file with 4 prose occurrences.
- Registry drift: **0**. 0 hits for `raw/today_06082026/` in `processed.md`.
- Manifest: unchanged at 55 records - 31 `processed`, 20 `unprocessed`, 4 pre-field. Fifth identical count.
- Contradictions / duplicates / retrieval defects: **0 new**.
- Provenance path integrity: **not checked** - requires `raw/`.
- Stale claims: **2 windows OVERDUE** - market **49 days**, capability **26 days**. Neither date rolled. Both verdict sets are 56 days old.
- `.vtt` disposition: unchanged, awaiting the user's one-line decision.

### New this run: three findings outside the wiki

1. **The 2026-09-14 fire failed on a usage limit, not a gate.** `.ignore/dream-sequence-task.log` line 203 onward: start 16:45:01, `You've hit your session limit, resets 4:50pm (America/Los_Angeles)`, `SessionEnd hook ... Hook cancelled`, `exit code 1` at 16:45:19. No brief exists for 2026-09-14. First non-zero exit in the series (the six fires from 2026-08-03 to 2026-09-07 all logged exit 0; 2026-07-27 logged none), and it came from `claude.exe`, not from the wrapper's own logic. The wrapper passes a hard failure through and still reports exit 0 for a session that runs and writes `INCOMPLETE`. That is the exact gap `HANDOFF.md` task 3 item 3 closes. Also: this run's fire was logged at 17:27:00 against a 16:45 schedule; cause not determinable from inside the KB.
2. **Untracked `.codex/hooks.json` at the KB root** (2026-09-19). Registers `guard-raw-write.py` as a `PreToolUse` hook for `Write|Edit|NotebookEdit|Bash|PowerShell` - the Codex twin of the `raw/` write guard in `.claude/settings.json`. Not in `.gitignore`. Committed by this run's `git add -A` per the run instruction; `.gitignore` not changed.
3. **The `Review by: YYYY-MM-DD` pattern matched 14 lines in 4 files before this run, 12 of them prose.** Machine-checked: `stale-claims.md:19,31` at the start of the run, `stale-claims.md:24,36` after this run's banner rewrite. Prose: `stale-claims.md:5,7` (rewritten out this run), this file (6 lines, 7 matches, in the 2026-08-17 to 2026-08-31 entries), `log.md:16,17`, `open-threads.md:8`. The checker's scan scope is unreadable from here. If it scans all of `wiki/`, the web pass rolls two dates and the checker still fails on the 10 remaining prose copies. This entry deliberately writes "the pattern" rather than another literal. History was not rewritten; the web-pass session decides whether to edit those 10 lines or the regex.

### Gate probes, named by tool and command string

| Command | `Bash` | `PowerShell` |
|---|---|---|
| `python ~/second-brain/scripts/check-invariants.py` | refused | parser timeout, then refused |
| `python --version` | ran (`Python 3.13.5`) | refused |
| `git status --short` | ran | ran |
| `git log --oneline -3` | ran | not probed |
| `git -C <kb> log --name-only --format="== %h %ad %s" --date=short -n 3` | refused | not probed |
| `ls <kb>/raw` | refused | not probed |
| `WebSearch` | refused (schema loaded via `ToolSearch`, call denied) | n/a |

The 2026-08-24 note "`git` refused via `PowerShell`" recorded no command string, so `git status --short` running via `PowerShell` today is not evidence a gate moved. Record command strings with every probe from now on.

## Summary (2026-09-07 run)

Report: `outputs/briefs/2026-09-07-dream-sequence.md`. Sixth consecutive blocked scheduled run. This is a **delta** entry - the systemic diagnosis is unchanged from 2026-08-31 below and is not restated.

- **Phase 0 checker did NOT run**, at the start or the end, for the fourth run running. The run is **formally incomplete** against its own contract. Not green since 2026-07-27 (6 weeks).
- **Phases 1-2 blocked again.** `raw/` unreadable (working-directory rule). 0 raw files processed - blocked, not "none pending". Nothing was written under `raw/`.
- Wiki pages created: 0. Wiki pages updated: 4 (`stale-claims.md`, `lint.md`, `log.md`, `open-threads.md`).
- **Repairs needed this run: 0.** Nothing inside the KB had drifted.
- Broken links: **0**. Scope: the 5 files changed since the last full 37-file hand-walk (`HANDOFF.md` + the 4 files the 2026-08-31 run wrote). 40 relative `](target)` links extracted and resolved against the real tree; all targets exist. No other file has changed since that walk (`git log --name-only`), so the 0 carries forward.
- Orphaned pages: **0**. `index.md` links 30 unique targets - all 16 concept pages and all 14 source pages.
- Missing provenance: **0**. 30/30 source and concept pages carry exactly one `Evidence tier` line; 31 files match the string, the 31st being this file with 3 prose occurrences.
- Registry drift: **0**. 0 hits for `raw/today_06082026/` in `processed.md`. The 2026-08-17 repair still holds.
- Manifest: unchanged at 55 records - 31 `processed`, 20 `unprocessed`, 4 pre-dating the field. Identical to the 2026-08-17, 08-24 and 08-31 counts. No status changed.
- Contradictions / duplicates / retrieval defects: **0 new** - nothing folded.
- Provenance path integrity: **not checked** - requires `raw/`.
- Stale claims: **2 windows OVERDUE**, now market **35 days** and capability **12 days**. Neither date rolled. See `stale-claims.md`.
- `.vtt` disposition: unchanged, still awaiting the user's one-line decision. Not re-investigated - the 2026-08-31 evidence chain below stands.

### New this run: the `python` gate is unchanged - and a near-miss worth recording

**The gate did not move.** `python --version` runs via `Bash` and is refused via `PowerShell`. Executing a python script is refused through both. That is exactly the 2026-08-31 diagnosis, plus the per-tool asymmetry recorded on 2026-08-24 (`git` refused via `PowerShell`, accepted via `Bash`). The toolkit fix's allowlist string stands as specified.

**The near-miss.** This run first probed `python --version` through `PowerShell` only, got a refusal, and drafted a finding that the gate had *widened* since 2026-08-31 - written into five files before a second probe through `Bash` disproved it. The 2026-08-31 lesson says to re-probe an inherited block rather than assume it. This run's addition: **a probe must name its tool.** When gates are known to differ per tool, one tool is half a probe, and half a probe can manufacture a regression that never happened. Recorded because the false version was more interesting than the true one, which is precisely when a claim needs the second check.

## Summary (2026-08-31 run)

Report: `outputs/briefs/2026-08-31-dream-sequence.md`.

- **Phase 0 checker did NOT run, for the third run running.** `python ~/second-brain/scripts/check-invariants.py` was refused at the start and again at the end. The run is **formally incomplete** against its own contract. The checks below are hand-run `Grep`/`Bash` substitutes over the KB; they are real checks re-executed this run, but narrower than a checker pass.
- **Phases 1-2 (raw ingestion, wiki folding) blocked again.** `ls raw/` was refused as targeting `~/Downloads/projects`, outside the allowed working directory. No raw file could be opened. Nothing was written under `raw/`.
- New raw files processed: 0 (blocked, not "none pending").
- Wiki pages created: 0. Wiki pages updated: 4 (`stale-claims.md`, `lint.md`, `log.md`, `open-threads.md`).
- Broken links: **0**. Every non-`http`, non-`#` `](target)` across the 37 wiki `.md` files was extracted with its containing file and resolved against the real tree: 16 concept pages, 14 source pages, 7 root maintenance files, `source_manifest.jsonl`. Every relative prefix is correct in every case - root files use bare `concepts/`|`sources/`, subdirectory files use `../`, sibling links are bare.
- Orphaned pages: **0**. `index.md` lists all 16 concept pages (lines 5-10, 14-17, 21-25, 29) and all 14 source pages (lines 33-46).
- Index repair: **none needed**.
- Missing provenance: **0**. All 30 source and concept pages carry exactly one `Evidence tier:` line. 31 files match the string; the 31st is this file, with 2 prose occurrences.
- Contradictions: **0 new** - nothing folded, so nothing new could contradict anything.
- Duplicate candidates: **0 new** - no new pages created.
- Retrieval defects: **0**. `Query Starting Points` in `index.md` still reaches every concept cluster.
- Registry drift: **0**. `grep -c "raw/today_06082026/" wiki/processed.md` returns 0. The 2026-08-17 repair still holds.
- Manifest: unchanged at 55 records, 51 carrying `processing_status` (31 `processed`, 20 `unprocessed`), 4 pre-dating the field. No status changed - see the `.vtt` finding below for why the change is now *evidenced* but still not *authorised*.
- Stale claims: **2 windows OVERDUE.** The second one arrived exactly as the 2026-08-24 run predicted. See below.

### Repairs made this run

None were needed. Every invariant reachable from inside the KB was already clean. This run's products are two flags and one resolved question.

### Correction to the recorded false positive

The `](target)` link-scan false positive occurs at **`lint.md:15` (twice) and `lint.md:51`** - three occurrences, not the one recorded on 2026-08-24. All three are prose inside backtick code spans describing the link check itself. A scripted checker that strips code spans before scanning would raise none of them.

### Stale claims - both windows are now overdue

| Window | Date | State as of 2026-08-31 |
|---|---|---|
| Market / finance (7-day) | `Review by: 2026-08-03` | **28 days overdue.** Not re-verified - `WebSearch` was denied again. Date deliberately not rolled. Verdicts are 5 weeks old. |
| Model capability (30-day) | `Review by: 2026-08-26` | **5 days overdue.** Passed on Wednesday with no capable run between the warning and the date, precisely as forecast on 2026-08-24. Not re-verified - same denial. Date deliberately not rolled. |

Neither date was rolled forward. Rolling a date without a real check would relabel an unverified claim as verified, which is the single failure this file exists to prevent.

### The `.vtt` question is now answered from inside the KB - and needs one decision, not another investigation

Five consecutive runs recorded the 14 `.vtt` rows as an "undecidable hypothesis" requiring `raw/` access. That framing was wrong. The manifest and `processed.md` already contain the evidence, and this run assembled it without opening a single raw file:

1. **They are 7 files, not 14.** The 14 rows are 7 pairs (`{id}.en-orig.vtt` / `{id}.en.vtt`); each pair shares one `sha256` and one `size_bytes`, so the two members are byte-identical. Seven distinct hashes across fourteen rows.
2. **Each `.vtt` sits in a folder already folded.** Every one of the 7 video IDs - `ain0OoBx74A`, `hObRMv6qCi0`, `Hth_tLaC2j8`, `hzAcDU1FYDo`, `ktl8mNiWqMM`, `LztPaNmcWGU`, `P2HJEz3oqLs` - has a `processed.md` row (lines 14-20) dated 2026-06-08, naming the source and concept pages it produced.
3. **The folded artifact was the cleaned text, not the caption file.** Each folder registers exactly four files: `{id}.info.json` and `transcript.clean.txt` (both `processing_status: processed`, 2026-06-08, `pages_touched` populated) plus the two `.vtt` rows (`unprocessed`, registered 2026-07-27). Example - `Hth_tLaC2j8`: `transcript.clean.txt` is 20,805 bytes and produced `wiki/sources/2026-06-08-claude-code-one-year.md`; the `.vtt` pair is 199,551 bytes each. That ~10x ratio is what stripping VTT cue headers, timestamps and auto-caption roll-up duplication produces.
4. **The rows say so themselves.** Their registration note reads: "registered 2026-07-27: .vtt was wrongly skipped as unknown_extension before the 2026-07-21 allowlist fix." They were registered to close a scanner gap, not because new content arrived.

**They were still not marked `processed`, and the reason is not access.** `HANDOFF.md` task 4 gives a standing instruction to open the files before changing any status. The evidence above establishes *identity* - same video, same folder, byte-identical pair - but not *derivation*: that `transcript.clean.txt` was produced from these captions with nothing dropped. Only opening the files settles that. Writing an unverified status into an append-only ledger to close a counter is the wrong trade, and overriding an explicit standing instruction is not a headless run's call.

Strictly, `processed` may also be the wrong word: these files were never folded - a sibling derivative was. A `superseded` disposition would be more accurate. That is a schema decision for the user.

**What changes:** this stops being a weekly re-investigation and becomes a one-line decision. See `wiki/open-threads.md` and `HANDOFF.md` task 4.

### Systemic finding - fifth consecutive scheduled run, same wall

`.ignore/dream-sequence-task.log` records `=== 2026-08-31T16:45:02 dream sequence start ===`. This run is that task. The three-item fix proposed on 2026-08-17 and repeated on 2026-08-24 has **not** been applied, so all three blocks reproduce exactly.

**New evidence, and it corrects the 2026-08-24 diagnosis.** That run concluded the `python` denial was a command-approval gate on the out-of-KB checker path, implying `--add-dir` plus a path grant would clear it. This run tested that directly: a scratch script written **inside** the KB at `.ignore/lint-scratch.py` was refused too, while `python --version` ran fine. The gate is on **executing any python script**, wherever it lives. So the toolkit fix must allowlist the exact checker command string; putting the script inside an added directory will not help. (The 2026-08-17 note that "only `python --version` is auto-allowed" was right; the 2026-08-24 path-based reading of it was not.)

## Summary (2026-08-24 run)

Report: `outputs/briefs/2026-08-24-dream-sequence.md`.

- **Phase 0 checker did NOT run, for the second run running.** `python ~/second-brain/scripts/check-invariants.py` was refused again. The run is **formally incomplete** against its own contract. The checks below are hand-run `Grep`/`Glob` substitutes over the KB; they are real checks with real results, but narrower than a checker pass.
- **Phases 1-2 (raw ingestion, wiki folding) blocked again.** `raw/` is a directory symlink to `~/Downloads/projects`; `Get-ChildItem` on it was refused as outside the allowed working directory. No raw file could be opened, so nothing could be folded and no provenance path could be re-verified.
- New raw files processed: 0 (blocked, not "none pending").
- Wiki pages created: 0. Wiki pages updated: 4 (`stale-claims.md`, `lint.md`, `log.md`, `open-threads.md`).
- Broken links: **0**. Every non-`http` `](target)` across the 37 wiki `.md` files was extracted and resolved against the real file tree (14 source pages, 16 concept pages, 7 root maintenance files, `source_manifest.jsonl`). One apparent hit is a false positive: `lint.md:15` contains the literal string `](target)` inside a backtick code span describing this very check.
- Orphaned pages: **0**. `index.md` lists all 16 concept pages (lines 5-10, 14-17, 21-25, 29) and all 14 source pages (lines 33-46).
- Index repair: **none needed**.
- Missing provenance: **0**. All 30 source and concept pages carry exactly one `Evidence tier:` line (31 files match the string; the 31st is this file's own prose).
- Contradictions: **0 new** - nothing folded, so nothing new could contradict anything.
- Duplicate candidates: **0 new** - no new pages created.
- Retrieval defects: **0**.
- Registry drift: **0**. `grep "raw/today_06082026/"` returns 0 hits in `processed.md` - the 2026-08-17 repair held. The 4 remaining hits are historical narrative in this file and are correct to keep.
- Manifest: unchanged at 55 records, 51 carrying `processing_status` (31 `processed`, 20 `unprocessed`), 4 pre-dating the field. No status changed because nothing was folded.
- Stale claims: **1 window OVERDUE (now 21 days), 1 window due in 2 days with no capable run scheduled.** See below.

### Repairs made this run

None were needed. Every invariant reachable from inside the KB was already clean; the 2026-08-17 `processed.md` path repair is holding. This run's output is flags and findings, not fixes.

### Stale claims - one overdue, one about to be

| Window | Date | State as of 2026-08-24 |
|---|---|---|
| Market / finance (7-day) | `Review by: 2026-08-03` | **21 days overdue.** Not re-verified - `WebSearch` was denied in this run too. Date deliberately not rolled. Verdicts are 4 weeks old. |
| Model capability (30-day) | `Review by: 2026-08-26` | **Not yet due (2 days out) - but structurally doomed.** The next scheduled run is 2026-08-31, after the date, and has no web access. Without the toolkit fix or a manual web pass, this becomes the second overdue window on Wednesday. |

### Systemic finding - fourth consecutive scheduled run hits the same wall

`.ignore/dream-sequence-task.log` line 80 records `=== 2026-08-24T16:45:01 dream sequence start ===`. This run is that task. The three-item fix proposed on 2026-08-17 has **not** been applied - the same three blocks reproduce exactly. Item 3 is confirmed again by line 79: the 2026-08-17 half-run logged `exit code 0`.

New evidence this run: the denial is not specific to the skill file. `Get-ChildItem` on `raw/`, `python` on the checker, and `WebSearch` were each refused independently. So widening the grant needs all three items, not just `--add-dir`.

## Summary (2026-08-17 run)

Report: `outputs/briefs/2026-08-17-dream-sequence.md`.

- **Phase 0 checker did NOT run.** `python ~/second-brain/scripts/check-invariants.py` was refused by the permission layer in this headless session (only `python --version` is auto-allowed). The run is therefore **formally incomplete** against its own contract, which requires a green checker at the end. Substitute read-only checks were done by hand with `grep`/`find` and are listed below; they cover links, index coverage, evidence tiers, and registry/manifest agreement, but not whatever else the checker asserts.
- **Phases 1-2 (raw ingestion, wiki folding) could not run.** The `raw/` symlink resolves to `~/Downloads/projects`, outside this session's allowed directory; `Read`, `ls`, and `head` on any path under `raw/` were all refused. No raw file could be opened, so nothing could be folded and no provenance path could be re-verified.
- New raw files processed: 0 (blocked, not "none pending" - see backlog below).
- Wiki pages created: 0. Wiki pages updated: 4 (`processed.md`, `stale-claims.md`, `lint.md`, `log.md`).
- Broken links: **0**. All internal Markdown link targets in the 37 wiki `.md` files resolve. Checked by extracting every `](target)` that is not `http…`, then confirming (a) no page under `sources/` or `concepts/` uses a bare root-level filename or a wrong `sources/`|`concepts/` prefix, and (b) no root-level page uses `../`.
- Orphaned pages: **0**. All 16 concept pages and all 14 source pages are listed in `index.md`.
- Index repair: **none needed**. `index.md` already covers every page; no additions or removals.
- Missing provenance: **0**. All 30 source and concept pages carry exactly one `Evidence tier:` line.
- Contradictions: **0 new** - no new sources were folded, so nothing could contradict anything.
- Duplicate candidates: **0 new** - no new pages were created.
- Retrieval defects: **0** - the `Query Starting Points` section of `index.md` still reaches every concept cluster.
- Stale claims: **1 OVERDUE window flagged**. The 7-day market/finance window (`Review by: 2026-08-03`) is 14 days past due. It was **not** re-verified: `WebSearch` was denied in this headless session. The date was deliberately left un-rolled and the overdue state written into `stale-claims.md`. The 30-day capability window (`Review by: 2026-08-26`) is not yet due.

### Repairs made this run

| Finding | Repair |
|---|---|
| `processed.md` rows 13-20 still named the pre-relink path `raw/today_06082026/...`, which no longer exists. The manifest was relinked to `raw/today_MMDDYYYY_brain_dump/today_06082026/...` on 2026-07-27 but the human-readable view was not. | All 8 rows rewritten to the relinked path with a `path relinked 2026-07-27` note. `grep -c "raw/today_06082026/" processed.md` now returns 0. Remaining hits elsewhere are historical narrative in `lint.md` and relink notes inside the two `.jsonl` ledgers - correct to keep. |
| The 7-day stale-claim window had silently gone overdue. | Overdue banner added at the top of `stale-claims.md` plus an inline warning on the `Review by: 2026-08-03` line, stating that the verdicts are 3 weeks old and were not re-checked. |

### Backlog left unprocessed (blocked, not skipped)

`source_manifest.jsonl` holds 55 records. 51 carry the `processing_status` field: 31 `processed`, 20 `unprocessed`. The other 4 (lines 1-4) predate that field - they are the two seed sources and the two draft-review-kit inbox records, and each is already complete under the older schema (a `processed_date` plus a `status` of `source_summarized_raw_excluded_from_public_snapshot` or `processed_raw_retained_in_inbox`). Noted, not "repaired": rewriting historical ledger rows to a newer schema is a migration decision for the user, not a lint action.

The 20 unprocessed rows are **not** 20 pending files:

- 6 rows are the `claude_subagents_herk__GOOD_ONE` batch (3 files registered twice, runs `20260609-063425` and `20260609-064602`). Superseding `processed` records already exist for all 3 files. Nothing pending.
- 14 rows are the `.vtt` caption files registered on 2026-07-27 (run `20260727-audit-vtt-registration`): 7 videos, each with an `.en-orig.vtt` and an `.en.vtt` that share a `sha256`, so 7 unique files.

All 7 of those videos were already folded on 2026-06-08 and re-grounded on 2026-07-27 from `transcript.clean.txt` in the same folders, so the `.vtt` files are very likely the caption form of content already in the wiki. **That is a hypothesis, not a verified fact** - confirming it needs the files opened, which this run could not do. They stay `unprocessed`.

### Systemic finding - the scheduled run keeps dying on permission prompts

`.ignore/dream-sequence-task.log` shows the weekly `Claude-Dream-Sequence` task has now failed the same way three times: 2026-08-03 and 2026-08-10 both ended with the agent asking the user for permission to read the skill file and then exiting; 2026-07-27 logged a start with no completion. This 2026-08-17 run hit the same wall and pushed through instead of asking. Net effect: no dream run has completed since 2026-07-21.

Root cause is the harness, not the model: `~/second-brain/scripts/run-dream-sequence.ps1` launches `claude.exe -p` with a permission mode that denies (a) reading anything outside the KB working directory - which is the skill file, the checker script, and the whole `raw/` tree - and (b) running any Python. Fix belongs in the toolkit repo (not writable from here); the exact change is proposed in `outputs/briefs/2026-08-17-dream-sequence.md`.

## Summary (2026-07-21 run)

- New raw files processed: 0 new content; 3 registered files from `raw/_CORE/_claude_code/claude_subagents_herk__GOOD_ONE/` reconciled - their wiki pages were created 2026-06-09 but the manifest was never marked processed. Superseding processed records appended; the accidental double registration (runs `063425` and `064602`) deduped in the superseding records.
- Broken links found: 0 across all 40 wiki pages (scripted check of internal Markdown links).
- Orphaned pages found: 0 by inbound-link check, but 2 pages were missing from `index.md` (`sources/2026-06-09-nate-herk-claude-subagents.md`, `concepts/subagent-orchestration.md`) - repaired this run.
- Stale claims: both scheduled review windows are OVERDUE (7-day market claims due 2026-06-15; 30-day model-capability claims due 2026-07-08). Flagged in `stale-claims.md`; claims not re-verified this run - re-verification needs web checks and user attention.
- Contradictions found: 0 new.
- Duplicate candidates found: 0 new.

## Raw Provenance Integrity - RESOLVED 2026-07-27

The 2026-07-21 findings below are resolved. `raw/today_06082026/` had not been deleted - it was moved to `raw/today_MMDDYYYY_brain_dump/today_06082026/` in the projects tree. All 26 manifest records were relinked to the new path and 27 files re-verified against their stored sha256 hashes (all match). The 2 draft-review-kit inbox records were relinked to the KB-local `raw.archive-20260608-184049/inbox/` snapshot. Current dead-provenance count: 0 of 35 effective records, confirmed by the new deterministic checker (`~/second-brain/scripts/check-invariants.py`), which now guards this as a standing invariant.

## Raw Provenance Integrity (2026-07-21 run) - superseded, kept for history

First integrity check of manifest paths against the linked `raw/` tree:

| Finding | Records affected | Detail |
|---|---|---|
| `raw/today_06082026/` no longer exists | 26 manifest records | The folder was moved or deleted from the user's projects tree after processing. Wiki source pages remain valid (content was synthesized before removal), but provenance paths no longer resolve and sources cannot be re-read or re-verified. |
| `raw/inbox/2026-06-08-draft-review-kit-every/` no longer under `raw/` | 2 manifest records | Content now lives only in the KB-local `raw.archive-20260608-184049/inbox/` snapshot from before the linked-raw migration. |
| Resolving correctly | herk (3 files), graphify (2 files) | No action. |

Recorded, not resolved, per policy. Options for the user: (a) accept that the today_06082026 batch is now wiki-only knowledge with dead provenance links, and annotate the affected source pages; (b) restore or re-link the folder and re-register. Encoding hygiene was also repaired this run: UTF-8 BOMs stripped from 9 wiki files and mojibake em/en dashes fixed (PowerShell 5.1 Set-Content/Out-File encoding trap - future writes should use BOM-less UTF-8).

---

## Integrity Trackers (folded in 2026-07-27)

The separate `broken-links.md`, `orphaned-pages.md`, and `duplicate-candidates.md` files were consolidated here (user-approved deletion; they held only "nothing found" status). A tracker earns its own file again when it accumulates open rows. `contradictions.md` and `stale-claims.md` remain separate - they have content.

### Broken links

None as of 2026-07-27; enforced every run by the phase-0 checker's link scan.

### Orphaned pages

None. All pages are linked from `index.md` (last repaired 2026-07-21); the checker verifies every source page is claimed by a manifest record.

### Duplicate candidates

No duplicate pages. Four candidate pairs checked and deliberately kept distinct:

| Page A | Page B | Resolution |
|---|---|---|
| `concepts/ai-native-organization.md` | `concepts/second-brain-operating-model.md` | Kept distinct - general multi-source org model vs this vault's policy; cross-linked |
| `concepts/verification-as-bottleneck.md` | `concepts/knowledge-base-lint.md` | Kept distinct - cross-source concept vs vault-specific instance; cross-linked |
| `concepts/ai-stack-value-migration.md` | `concepts/reviewer-orchestration.md` | Kept distinct - different domains; value-migration cites reviewer-orchestration as example |
| `concepts/semantic-graph-import.md` | `concepts/llm-maintained-wiki.md` / `second-brain-operating-model.md` | Kept distinct - ingestion pattern vs compiled memory vs local policy |

Policy: do not merge pages without explicit user approval.

## Previous Run

2026-06-08 (dream sequence - graphify_obsidian_chase_ai batch)

## Summary

- New raw files processed: 2 registered files from linked source `raw/graphify_obsidian_chase_ai/` (1 transcript, 1 generated summary)
- Source pages created: 1
- Concept pages created: 1
- Contradictions found: 0 new cross-source factual contradictions; 1 operational tension recorded inside [Semantic Graph Import](concepts/semantic-graph-import.md)
- Stale claims found: 1 product/workflow watch-item recorded for Graphify/Obsidian export behavior
- Duplicate candidates found: 0; `semantic-graph-import` checked against `llm-maintained-wiki` and `second-brain-operating-model`, kept distinct and cross-linked
- Orphaned pages found: 0; both new pages are linked from `index.md` and cross-link existing pages
- Broken links found: 0 in newly touched Markdown pages after local link check
- Missing provenance found: 0; source-backed claims route through the new source page, and source limitations are stated

## Provenance Note (graphify_obsidian_chase_ai batch)

This batch synthesizes a YouTube transcript plus a generated summary. Claims about Graphify, Obsidian, and Claude Code are preserved as source claims from the video/summary, not independently verified facts.

## Actions Taken (graphify_obsidian_chase_ai batch)

- Folded the linked source into [Chase AI - Graphify + Obsidian](sources/2026-06-08-chase-ai-graphify-obsidian.md).
- Created [Semantic Graph Import](concepts/semantic-graph-import.md) and linked it from core second-brain operating pages.
- Updated `index.md`, `processed.md`, `source_manifest.jsonl`, `stale-claims.md`, `duplicate-candidates.md`, `orphaned-pages.md`, `broken-links.md`, `open-threads.md`, and `log.md`.

## Actions Deferred (graphify_obsidian_chase_ai batch)

- Decide whether this vault should standardize a `graph-imports/` quarantine folder for future Graphify exports.
- Verify current Graphify command behavior before using it for a real repo import.

## Prior Run - today_06082026 batch (2026-06-08)
- New raw files processed: 26 registered files from linked source `raw/today_06082026/` (1 article + snapshot, 7 video transcript sets, 8 generated summaries, overview/manifest files)
- Source pages created: 8
- Concept pages created: 5
- Contradictions found: 1 new cross-source contradiction recorded (context-layer vs. context-minimalism, C-2026-06-08-002) — recorded, reconciliation proposed, unconfirmed; not silently resolved
- Stale claims found: 12 watch-items recorded (forecast-dense batch: 5 market/finance @ 7-day, 5 model-capability @ 30-day, 2 pre-event/product)
- Duplicate candidates found: 0 (3 candidate pairs checked and kept distinct)
- Orphaned pages found: 0 (all 13 new pages linked from `index.md`)
- Broken links found: 0 (76 internal links checked; 1 typo caught and fixed mid-run)
- Missing provenance found: 0 (every source-backed claim links to a source page; interpretation separated; second-order-summary provenance flagged on each source page)

## Provenance Note (this batch)

These source pages synthesize **generated second-order summaries** of auto-caption transcripts and a partial article body — not the primary transcripts. The "claims, not verified facts" framing is preserved on every source page's Limitations section, and forecast claims are tracked in `stale-claims.md` rather than asserted.

## Actions Taken (today_06082026 batch)

- Folded the linked source into 8 source pages and 5 cross-cutting concept pages (each concept grounded in 2+ sources).
- Recorded the headline cross-source tension (context layer vs. context minimalism) in `contradictions.md` and inside `concepts/ai-native-organization.md`; proposed but did not assert a reconciliation.
- Added an "AI Market & Operating Shifts" concept section, 8 source entries, and 5 query starting points to `index.md`.
- Marked all 26 manifest records processed programmatically with per-file `pages_touched`; added 8 rows to `processed.md`.
- Added 12 stale-claim watch-items with review dates; added batch research questions to `open-threads.md`.
- Corrected the corrupted prior `log.md` capture-folder entry (`$sourceName`/`$runId`/`aw/`) — noted as a provenance-integrity fix, not a silent history rewrite.

## Actions Deferred (today_06082026 batch)

- Confirm the context-layer/minimalism reconciliation against the primary transcripts.
- Re-check pre-event Apple WWDC claims once actual announcements/reporting land.
- Recommended output (not auto-created): a one-page "what changed in AI this week" brief synthesizing the 8 sources — offered in the dream report.

## Prior Run — draft-review-kit batch (2026-06-08)

## Summary

- New raw files processed: 23 (1 captured batch: article + repo)
- Source pages created: 2
- Concept pages created: 4
- Contradictions found: 0 new cross-source contradictions (productive tensions recorded inside concept pages)
- Stale claims found: 2 watch-items recorded
- Duplicate candidates found: 0
- Orphaned pages found: 0
- Broken links found: 0 (32 internal Markdown links checked, all resolve)
- Missing provenance found: 0
- Retrieval defects found: 0

## Contradictions

No new cross-source contradiction in this batch. The Draft Review Kit sources surface productive tensions (system-working vs. writer-losing; "more work" framing of [After Automation](concepts/after-automation.md) vs. this vault's [Capture vs Processing](concepts/capture-vs-processing.md) low-friction bet). These are recorded as "Contradictions or Tensions" sections inside the relevant concept pages rather than as cross-source factual contradictions in [contradictions.md](contradictions.md).

## Stale Claims

See [stale-claims.md](stale-claims.md). Two watch-items added for the Draft Review Kit batch (plugin/install mechanics and model-release-sensitivity of naming conventions).

## Duplicate Candidates

`review-skills` and `ai-writing-tells` were checked for overlap; kept separate (one is the mechanism, one is the catalog of what it catches). (Tracker file folded into this report 2026-07-27.)

## Orphaned Pages

All 6 new pages are linked from `wiki/index.md` and cross-link each other. (Tracker file folded into this report 2026-07-27.)

## Broken Links

All 32 internal links in the new pages were verified to resolve. (Tracker file folded into this report 2026-07-27.)

## Missing Provenance

No missing provenance. Every source-backed claim links to one of the two new source pages; interpretation is separated under "Interpretation" sections. SHA-256 hashes for `raw_text.txt` and the repo README are recorded on the source pages.

## Retrieval Problems

None. New query starting points were added to `wiki/index.md` for review skills, the Draft Review Kit, and AI writing tells.

## Actions Taken

- Folded the draft-review-kit capture batch into 2 source pages and 4 concept pages.
- Added an "AI-Assisted Writing" section and 3 query starting points to `wiki/index.md`.
- Verified all internal links resolve.

## Actions Deferred

- Reconcile the "more work" thesis ([After Automation](concepts/after-automation.md)) against the vault's capture-only low-friction bet once more sources accumulate.
- Re-check the repo's "subset of article skills" status and install commands if the upstream repo changes.

## Prior Runs

### 2026-06-08 — initial seed

- New raw files processed: 2; Wiki pages created: 7.
- Contradictions: 1 policy tension recorded. Stale/duplicate/orphan/broken/provenance/retrieval: 0.
- Made lint a first-class dream-sequence phase; created separate lint state files; linked all initial concept pages from `wiki/index.md`.


