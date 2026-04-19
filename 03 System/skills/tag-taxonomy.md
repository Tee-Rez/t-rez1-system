---
title: Skill — Tag Taxonomy
type: agent
category: ai-systems
tags: [skill, tags, taxonomy]
author: human
model: ""
created: 2026-04-19
updated: 2026-04-19
status: active
agent_type: ollama
skill_trigger: /tag-taxonomy
---

# /tag-taxonomy

**Trigger:** `/tag-taxonomy`
**Model:** fast Ollama — `gemma4:e4b` or `llama3.2:3b`
**Purpose:** Normalize all tags across the vault against `02 Wiki/_meta/taxonomy.md`. Fix casing, kebab-case violations, and undeclared tags.

## Steps

1. Read `02 Wiki/_meta/taxonomy.md` — build the canonical tag list.
2. Scan every `.md` file in `02 Wiki/` and `03 System/`.
3. For each file's `tags:` frontmatter field:
   a. Convert any non-kebab-case tags to kebab-case (e.g. `FlowArts` → `flow-arts`).
   b. Check each tag against the canonical list. If not found, flag it as undeclared.
   c. If a close match exists in the canonical list (edit distance ≤ 2), replace with the canonical form.
   d. Write the corrected frontmatter back to the file.
4. Report: N files updated, list of undeclared tags found (for human to add to taxonomy.md).
5. Commit all modified files.

## Output
Summary: N files updated, list of undeclared tags requiring human addition to taxonomy.md.
