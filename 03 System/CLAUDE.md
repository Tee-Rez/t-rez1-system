---
title: System — Agent Skill Routing
type: reference
category: ai-systems
tags: [system, skills, routing, agent]
author: human
model: ""
created: 2026-04-19
updated: 2026-04-19
status: active
---

# 03 System — Skill Routing Reference

This directory is agent infrastructure. When you are in this folder or need to run a skill operation, use this file to find the right skill.

**Root orientation:** Read `../CLAUDE.md` (vault root) first for full schema and workflow context.

## Skill Directory

| Skill | File | Trigger | Model | What it does |
|---|---|---|---|---|
| Wiki Setup | `skills/wiki-setup.md` | `/wiki-setup` | any | Scaffold vault structure |
| Wiki Ingest | `skills/wiki-ingest.md` | `/wiki-ingest` | fast Ollama | Process 00 +/ into drafts |
| Wiki Compile | `skills/wiki-compile.md` | `/wiki-compile` | heavy Ollama | Publish drafts to wiki |
| Wiki Query | `skills/wiki-query.md` | `/wiki-query` | heavy / Claude | Answer questions with citations |
| Wiki Lint | `skills/wiki-lint.md` | `/wiki-lint` | heavy Ollama | Audit vault health |
| Wiki Update | `skills/wiki-update.md` | `/wiki-update` | heavy Ollama | Sync pages, refresh index/log |
| Wiki Status | `skills/wiki-status.md` | `/wiki-status` | any | Report vault coverage |
| Cross-Linker | `skills/cross-linker.md` | `/cross-linker` | heavy Ollama | Insert [[wikilinks]] |
| Tag Taxonomy | `skills/tag-taxonomy.md` | `/tag-taxonomy` | fast Ollama | Normalize tags |
| Wiki Export | `skills/wiki-export.md` | `/wiki-export` | any | Export graph |
| Wiki Rebuild | `skills/wiki-rebuild.md` | `/wiki-rebuild` | heavy Ollama | Full recompile |

## Template Directory

| Template | File | Use for |
|---|---|---|
| Concept | `templates/concept.md` | Abstract ideas, frameworks |
| Entity | `templates/entity.md` | People, tools, orgs, places |
| How-To | `templates/how-to.md` | Procedural guides |
| Reference | `templates/reference.md` | Specs, docs, quotes |
| Synthesis | `templates/synthesis.md` | LLM cross-domain analysis |
| Project Wiki | `templates/project-wiki.md` | LLM project sync page |
| Project Active | `templates/project-active.md` | Human working project note |
| Todo | `templates/todo.md` | Action items |
| Inbox Item | `templates/inbox-item.md` | Raw drops |
