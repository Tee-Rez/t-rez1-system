---
title: Skill — Cross-Linker
type: agent
category: ai-systems
tags: [skill, wikilinks, graph]
author: human
model: ""
created: 2026-04-19
updated: 2026-04-19
status: active
agent_type: ollama
skill_trigger: /cross-linker
---

# /cross-linker

**Trigger:** `/cross-linker`
**Model:** heavy Ollama — `qwen2.5:14b`
**Purpose:** Scan all wiki pages for unlinked mentions of existing concept and entity names. Insert `[[wikilinks]]` where found. Strengthens the knowledge graph.

## Steps

1. Build a lookup table: all `title:` values from pages in `02 Wiki/` → file path.
2. For each page in `02 Wiki/concepts/`, `02 Wiki/entities/`, `02 Wiki/synthesis/`:
   a. Read full body.
   b. Search for any occurrence of a title from the lookup table that is not already wrapped in `[[]]`.
   c. Replace the first occurrence per page (not every occurrence — avoid over-linking).
   d. Write the updated file.
3. Update `updated:` frontmatter field on any modified pages.
4. Append to `log.md`. Commit all modified files.

## Rules
- Never link a page to itself.
- Never create a link to a page that does not exist.
- Only link the first mention per page — not every occurrence.
- Do not modify `00 +/`, `01 Active/`, or `04 Archive/`.

## Output
Summary: N pages modified, N wikilinks inserted.
