---
title: Skill — Wiki Status
type: agent
category: ai-systems
tags: [skill, status, reporting]
author: human
model: ""
created: 2026-04-19
updated: 2026-04-19
status: active
agent_type: universal
skill_trigger: /wiki-status
---

# /wiki-status

**Trigger:** `/wiki-status`
**Model:** any
**Purpose:** Report vault health and coverage at a glance — page counts, draft backlog, last operations, top categories.

## Steps

1. Read `03 System/.manifest.json` for stats and timestamps.
2. Count pages in each `02 Wiki/` subfolder.
3. Count drafts in `02 Wiki/_drafts/`.
4. Read last 10 lines of `02 Wiki/_meta/log.md`.
5. Read `02 Wiki/_meta/taxonomy.md` — count declared vs used categories and tags.
6. Output a status report as plain text. Do not write any files.

## Output format

```
T-Rez1.0 Wiki Status — YYYY-MM-DD
===================================
Pages:   concepts: N | entities: N | how-tos: N | references: N | synthesis: N | projects: N
Drafts:  N pending review
Sources: N ingested (last: YYYY-MM-DD)
Last compile:  YYYY-MM-DD
Last lint:     YYYY-MM-DD
Top categories: [list]
```
