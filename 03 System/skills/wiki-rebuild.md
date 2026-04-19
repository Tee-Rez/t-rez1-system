---
title: Skill — Wiki Rebuild
type: agent
category: ai-systems
tags: [skill, rebuild, pipeline]
author: human
model: ""
created: 2026-04-19
updated: 2026-04-19
status: active
agent_type: ollama
skill_trigger: /wiki-rebuild
---

# /wiki-rebuild

**Trigger:** `/wiki-rebuild`
**Model:** heavy Ollama — `qwen2.5:14b`
**Purpose:** Full recompile of all wiki pages from source material. Use when the taxonomy has changed significantly or pages need to be regenerated from scratch.

## Warning
This replaces all LLM-authored pages. Human-authored pages (`author: human`) are never touched.

## Steps

1. Read `03 System/.manifest.json` for all processed sources.
2. Archive current `02 Wiki/` LLM-authored pages: copy to `04 Archive/wiki-snapshot-YYYY-MM-DD/`.
3. Delete all pages where `author: llm` or `author: hybrid` from `02 Wiki/` subfolders (not `_meta/`).
4. Reset `03 System/.manifest.json` hashes so all sources are reprocessed.
5. Run `/wiki-ingest` on all sources.
6. Run `/wiki-compile` on all generated drafts.
7. Run `/cross-linker`.
8. Run `/tag-taxonomy`.
9. Run `/wiki-update` to sync project pages.
10. Append to `log.md`. Commit.

## Output
Summary of pages archived, pages rebuilt, and any errors.
