# Knowledge Base Log

**Policy (2026-07-27):** `git log` is the authoritative change record for this repo. New entries here only for narrative git cannot hold (decisions, rationale, external events); routine "files touched" listings belong in commit messages.

## Compact history (detailed entries trimmed 2026-07-27, user-approved; full detail in git history and `outputs/briefs/`)

- **2026-06-08** - Scaffold + initial seed (Jay transcript, GPT 5.5 analysis); first source/concept pages, lint files, git init.
- **2026-06-08** - Automation upgrade: capture-folder command/skill/script, dream-sequence inbox processing, scheduling runbook; then skills moved into scoped directories; docs added; global toolkit split (data plane here, control plane in `~/second-brain`).
- **2026-06-08** - Captured + processed draft-review-kit batch (Every article + repo): 2 source pages, 4 concept pages.
- **2026-06-08** - Registered + processed today_06082026 batch (26 files): 8 source pages, 5 concept pages, 12 stale-claim watch-items. A corrupted capture log entry (PowerShell template values) was corrected during this run.
- **2026-06-08** - Registered + processed graphify_obsidian_chase_ai batch (2 files): 1 source page, 1 concept page.
- **2026-06-09** - Registered herk claude-subagents batch (3 files; accidentally double-registered - reconciled 2026-07-21).
- **2026-07-21** - Reconciliation and integrity dream run after ~6 weeks idle: herk manifest reconciled, 2 index omissions repaired, 28 provenance paths found dead (resolved 2026-07-27 - folders had moved), stale windows flagged overdue, 9 files' encoding repaired.
- **2026-07-27** - Audit implementation (see `outputs/memos/2026-07-27-audit-implementation-report.md`): invariant checker as phase 0, provenance relinked + hash-verified, weekly scheduled run hardened, raw/ write guard, toolkit git-versioned, evidence tiers, two-brain boundary policy, stale claims re-verified via web pass, tracker files folded into lint.md, 14 .vtt files registered.
- **2026-08-17** - Lint-only dream run (see `outputs/briefs/2026-08-17-dream-sequence.md`). Decision worth keeping: the weekly scheduled run is broken, not idle. `run-dream-sequence.ps1` starts `claude.exe -p` with a permission mode that blocks reading outside the KB and blocks running Python, so the agent can reach neither the skill file, nor the phase-0 checker, nor `raw/`. The 2026-08-03 and 2026-08-10 runs both ended by asking the user for permission that a headless session can never deliver; 2026-07-27 logged a start and no finish. This run refused to ask and delivered the lint half instead. Consequence recorded rather than hidden: no dream run has completed since 2026-07-21, phase 0 has not been green since then, and the 7-day stale-claim window was allowed to go 14 days overdue with nobody watching. The scheduler is not a safety net until the toolkit launch flags are fixed.
