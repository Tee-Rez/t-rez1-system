---
title: Skill — Wiki Export
type: agent
category: ai-systems
tags: [skill, export, graph]
author: human
model: ""
created: 2026-04-19
updated: 2026-04-19
status: active
agent_type: universal
skill_trigger: /wiki-export
---

# /wiki-export

**Trigger:** `/wiki-export`
**Model:** any
**Purpose:** Export the wiki knowledge graph in a structured format for external tools or backup.

## Supported formats
- `--json` — nodes and edges as JSON (default)
- `--graphml` — GraphML XML for graph visualization tools
- `--html` — interactive HTML graph (self-contained)

## Steps

1. Read all pages in `02 Wiki/` (frontmatter only).
2. Build graph: each page is a node (title, type, category, tags, summary). Each `[[wikilink]]` is a directed edge.
3. Write output to `04 Archive/exports/wiki-export-YYYY-MM-DD.{format}`.
4. Append to `log.md`. Do not commit export files (excluded by .gitignore via `04 Archive/`).

## Output
Path to export file and graph stats: N nodes, N edges, top connected pages.
