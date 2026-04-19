---
title: Skill — Wiki Compile
type: agent
category: ai-systems
tags: [skill, compile, pipeline]
author: human
model: ""
created: 2026-04-19
updated: 2026-04-19
status: active
agent_type: ollama
skill_trigger: /wiki-compile
---

# /wiki-compile

**Trigger:** `/wiki-compile`
**Model:** heavy Ollama — `qwen2.5:14b`
**Purpose:** Compile approved draft pages into fully-formed wiki articles with wikilinks, summaries, and cross-references.

## When to use
After human approval of one or more drafts in `02 Wiki/_drafts/`.

## Steps

1. Scan `02 Wiki/_drafts/` for files with `status: draft` (not `rejection_blocked: true`).
2. For each draft:
   a. Read the draft content and frontmatter.
   b. Check if a page already exists in `02 Wiki/{folder}/` for this concept. If yes, read the existing page to merge rather than replace.
   c. Read relevant pages from `02 Wiki/` using `index.md` to find related concepts (scan frontmatter only unless deeper reading is needed).
   d. Generate a complete article: `summary`, body with `[[wikilinks]]` to related pages, `sources` list, `provenance: inferred` if synthesizing across multiple sources.
   e. Set `author: llm`, `model: <model-name>`, `status: active`.
   f. Write to the correct `02 Wiki/{folder}/` path based on the note's `type`.
   g. If `rejection_feedback:` exists in the draft frontmatter, include that critique in your compile prompt and address it.
3. Move processed drafts to `02 Wiki/_drafts/compiled/` (do not delete — keep as source record).
4. Update `02 Wiki/_meta/index.md` with new/updated pages.
5. Append to `02 Wiki/_meta/log.md`.
6. Update `03 System/.manifest.json` stats.
7. Commit: `git add "02 Wiki/" "03 System/.manifest.json" && git commit -m "[wiki-compile] YYYY-MM-DD — N pages published"`

## Rejection blocking
If a concept has been rejected 5 or more times (count `rejection_feedback` entries), set `rejection_blocked: true` in the draft and skip it. Report blocked concepts in output.
