---
title: Skill — Wiki Ingest
type: agent
category: ai-systems
tags: [skill, ingest, pipeline]
author: human
model: ""
created: 2026-04-19
updated: 2026-04-19
status: active
agent_type: ollama
skill_trigger: /wiki-ingest
---

# /wiki-ingest

**Trigger:** `/wiki-ingest`
**Model:** fast Ollama — `gemma4:e4b` or `llama3.2:3b`
**Purpose:** Read files in `00 +/`, extract concepts, assign frontmatter, write drafts to `02 Wiki/_drafts/`.

## When to use
After dropping new raw material into `00 +/`.

## Inputs
All files in `00 +/` not yet recorded in `03 System/.manifest.json`.

## Steps

1. Read `03 System/.manifest.json`. Build a list of already-processed source paths (SHA-256 hashes).
2. Scan `00 +/` for files. Skip any whose SHA-256 hash is already in `.manifest.json`.
3. For each unprocessed file:
   a. Read full content.
   b. Extract: candidate concept names, key entities, primary category (from taxonomy.md), suggested tags (from taxonomy.md, max 5), suggested `type`, quality score (0–1), language.
   c. If quality score < 0.3, flag as low-quality and note in draft frontmatter: `quality_flag: low`.
   d. Write a draft note to `02 Wiki/_drafts/YYYY-MM-DD-<concept-slug>.md` using the appropriate template from `03 System/templates/`.
   e. Set `author: llm`, `model: <model-name>`, `provenance: extracted`, `status: draft`, `sources: [<source-path>]`.
4. Update `03 System/.manifest.json`: add each processed source with its SHA-256 hash, timestamp, and list of draft files generated.
5. Append to `02 Wiki/_meta/log.md`: `[wiki-ingest] YYYY-MM-DD — N files processed, N drafts created`.
6. Commit: `git add "03 System/.manifest.json" "02 Wiki/_meta/log.md" "02 Wiki/_drafts/" && git commit -m "[wiki-ingest] YYYY-MM-DD — N drafts created"`

## Output
A summary: N files processed, N drafts created, list of draft paths, any low-quality flags.

## Notes
- Never delete source files from `00 +/`. Only mark as processed in `.manifest.json`.
- If a concept already exists in `02 Wiki/`, write the draft as an update candidate — do not overwrite the existing page directly.
