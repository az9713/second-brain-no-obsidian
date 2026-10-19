# Second Brain Knowledge Base

This folder is the durable knowledge-base root for the local second-brain system.

```text
<knowledge-base-root>
```

It stores a linked source mount, synthesized wiki pages, lint state, and output artifacts. Reusable agent operations now live in the global toolkit at:

```text
<global-toolkit-root>
```

Claude-discoverable copies of the global skills and commands are installed under:

```text
<claude-config-root>\skills
<claude-config-root>\commands
```

## What lives here

| Path | Purpose |
|---|---|
| `raw/` | Local-only read-only source mount pointing at the user's projects/source tree. |
| `wiki/` | Synthesized source pages, concept pages, registries, logs, and lint state. |
| `outputs/` | Generated briefs, memos, reports, and other artifacts. |
| `templates/` | Source, concept, and dream-report templates. |
| `docs/` | Architecture and usage documentation. |

## What no longer lives here

Reusable operating files (skills, commands, scripts, `AGENTS.md`, `CLAUDE.md`) were moved to the global toolkit; the full mapping is in [Global toolkit split](docs/global-toolkit-split.md).

## Current state (2026-10-15): archive until `raw/` has sources again

`raw/` is an NTFS junction to `~\Downloads\projects`. The owner backed `projects` up to `D:\Downloads_projects_10142026` and plans to delete it. After the delete, `raw/` is a dead link. The wiki pages, `outputs/` and `docs/` stay readable and editable. The dream sequence and `capture-folder` read `raw/`, so they find no sources until `Downloads\projects` exists again. If the owner creates a new `~\Downloads\projects`, `raw/` works again with no change.

Wiki pages cite 5 paths under `raw/` (checked 2026-10-15 by text search over `wiki\`, 8 files). A citation resolves only if that folder exists in the new `projects`:

| Cited path | In the D: backup | Cited in |
|---|---|---|
| `raw/_CORE/_claude_code/claude_subagents_herk__GOOD_ONE` | yes | `sources\2026-06-09-nate-herk-claude-subagents.md`, `processed.md`, `source_manifest.jsonl`, `lint.md` |
| `raw/graphify_obsidian_chase_ai` | yes | `sources\2026-06-08-chase-ai-graphify-obsidian.md`, `processed.md`, `source_manifest.jsonl`, `lint.md` |
| `raw/today_MMDDYYYY_brain_dump` | yes | `processed.md`, `source_manifest.jsonl`, `source_scan_skipped.jsonl`, `lint.md` |
| `raw/inbox` | no (missing on C: before the backup) | `sources\2026-06-08-draft-review-kit-repo.md`, `sources\2026-06-08-katie-parrott-draft-review-kit-every.md`, `lint.md` |
| `raw/today_06082026` | no (missing on C: before the backup) | `source_manifest.jsonl`, `source_scan_skipped.jsonl`, `lint.md` |

To restore a cited folder, copy it from `D:\Downloads_projects_10142026\<path>` into the same path under the new `projects`. Do not run the dream sequence or `capture-folder` against an empty `projects`. The guard `~\second-brain\scripts\guard-raw-write.py` blocks writes under `Downloads\projects`; this folder is outside it. Backup records: `~\Downloads\windows_diagnostics\copy_receipt_2026-10-14\RECEIPT.md`.

## Root resolution

Global skills resolve the knowledge-base root in this order:

1. Use the `SECOND_BRAIN_ROOT` environment variable if set.
2. Otherwise use `<knowledge-base-root>`.

## Minimal workflow

From any project folder, use:

```text
capture <external-source-folder>
run dream sequence
```

`capture <external-source-folder>` registers text-like source files already available under:

```text
<knowledge-base-root>\raw\
```

By default, capture skips build artifacts, dependency folders, caches, binaries, and oversized files. It writes metadata to `wiki/source_manifest.jsonl`; it does not copy source files.

`run dream sequence` updates:

```text
<knowledge-base-root>\wiki\
<knowledge-base-root>\outputs\
```

## Documentation

- [Architecture and usage guide](docs/second-brain-architecture-and-usage.md)
- [Docs index](docs/index.md)
- [Global toolkit split](docs/global-toolkit-split.md)
- [Selective capture policy](docs/selective-capture.md)
- [Two-brain boundary policy](docs/two-brain-boundary.md)

## Development origin

This system was inspired by Jay's YouTube walkthrough of a Claude Code-maintained second brain that avoids Obsidian, vector databases, and heavy RAG infrastructure.

