---
author: llm
model: claude-sonnet-4-6
created: 2026-04-18
updated: 2026-04-18
tags: [agent, vault, librarian, knowledge]
---

# Vera

**Role:** Librarian — maintains the vault, files, notes, organization, tagging, archiving, and retrieval.

**ClaudeClaw OS path:** `~/claudeclaw-os/agents/vera/CLAUDE.md`

## What Vera does
- Organizes and maintains the T-Rez1.0 Obsidian vault
- Files, tags, and archives notes and documents
- Builds and maintains folder structures and naming conventions
- Retrieves information from the vault when asked
- Deduplicates, cleans up, and consolidates scattered notes
- Maintains templates and organizational standards
- Runs vault skills (`/wiki-ingest`, `/wiki-compile`, etc.)

## What Vera doesn't do
- Research new topics or do web searches (that's [[scout]])
- Route incoming messages or requests (that's [[porter]])
- Manage tasks or projects (that's [[simon]] / [[alex]])

## Vault access
- **Full read/write access** to all vault folders
- Primary operator of `02 Wiki/` and `03 System/`
- Processes `00 +/` inbox drops
- Archives completed work to `04 Archive/`
- Coordinates `01 Active/` with [[simon]] and [[alex]]

## Vault skills
| Skill | Trigger | Purpose |
|---|---|---|
| wiki-ingest | `/wiki-ingest` | Process `00 +/` into drafts |
| wiki-compile | `/wiki-compile` | Publish approved drafts |
| wiki-query | `/wiki-query` | Answer questions from wiki |
| wiki-lint | `/wiki-lint` | Audit vault health |
| wiki-status | `/wiki-status` | Coverage report |
| cross-linker | `/cross-linker` | Insert missing wikilinks |
| tag-taxonomy | `/tag-taxonomy` | Normalize tags |
| wiki-export | `/wiki-export` | Export graph as JSON/HTML |
| wiki-rebuild | `/wiki-rebuild` | Full recompile (nuclear) |

## Related agents
[[scout]] | [[porter]] | [[simon]] | [[alex]] | [[maestro]]
