---
title: Skill — Wiki Setup
type: agent
category: ai-systems
tags: [skill, setup, vault]
author: human
model: ""
created: 2026-04-19
updated: 2026-04-19
status: active
agent_type: universal
skill_trigger: /wiki-setup
---

# /wiki-setup

**Trigger:** `/wiki-setup`
**Model:** any
**Purpose:** Verify or re-scaffold the vault folder structure, create missing _meta files, and confirm CLAUDE.md is present and valid.

## When to use
- On first vault initialization
- After a folder structure change
- When `index.md` or `taxonomy.md` are missing

## Steps

1. Read `CLAUDE.md` at vault root. Confirm it is present and contains the required sections (Folder Map, Frontmatter Schema, Taxonomy, Agent Routing, Skill Discovery, Workflow).
2. Check that all required folders exist: `00 +/`, `01 Active/todos`, `01 Active/projects`, `01 Active/calendar`, `02 Wiki/_meta`, `02 Wiki/_drafts`, `02 Wiki/concepts`, `02 Wiki/entities`, `02 Wiki/how-tos`, `02 Wiki/references`, `02 Wiki/synthesis`, `02 Wiki/projects`, `03 System/agents`, `03 System/skills`, `03 System/templates`, `03 System/_meta`, `04 Archive`, `04 Archive/exports`.
3. Create any missing folders.
4. Check that `02 Wiki/_meta/taxonomy.md` exists. If not, report as missing — do not auto-create.
5. Check that `02 Wiki/_meta/index.md` and `02 Wiki/_meta/log.md` exist. Create stubs if missing.
6. Check that `03 System/.manifest.json` exists. Create stub if missing.
7. Report: list of folders confirmed, files confirmed, anything created or missing.

## Output
A text report listing what was verified and what was created or fixed.
