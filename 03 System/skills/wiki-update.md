---
title: Skill — Wiki Update
type: agent
category: ai-systems
tags: [skill, update, sync]
author: human
model: ""
created: 2026-04-19
updated: 2026-04-19
status: active
agent_type: ollama
skill_trigger: /wiki-update
---

# /wiki-update

**Trigger:** `/wiki-update`
**Model:** heavy Ollama — `qwen2.5:14b`
**Purpose:** Sync `02 Wiki/projects/` pages from `01 Active/projects/`, refresh `index.md`, and update `log.md`. Git-delta only — only process files changed since last run.

## Steps

1. Read `03 System/.manifest.json` for `last_updated` timestamp.
2. Find all files in `01 Active/projects/` modified after that timestamp.
3. For each changed active project file: read it and update or create the matching `02 Wiki/projects/` sync page using the `project-wiki.md` template. Set `author: llm`, `model: <model>`.
4. Rebuild `02 Wiki/_meta/index.md` — scan all `02 Wiki/` pages and write a fresh inventory.
5. Append a summary line to `02 Wiki/_meta/log.md`.
6. Update `03 System/.manifest.json` `last_updated` timestamp and stats.
7. Commit: `git add "02 Wiki/_meta/" "03 System/.manifest.json" && git commit -m "[wiki-update] YYYY-MM-DD — N project pages synced"`

## Output
Summary: N project pages synced, index.md rebuilt, log.md updated.
