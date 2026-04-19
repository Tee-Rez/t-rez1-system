---
title: Vault Map — Structure Reference for Agents
type: reference
category: ai-systems
tags: [vault, system, orientation]
author: human
model: ""
created: 2026-04-19
updated: 2026-04-19
status: active
---

# Vault Map

Quick structural reference for agents. For full orientation read the root `CLAUDE.md`.

```
T-Rez1.0/
├── CLAUDE.md              ← READ THIS FIRST — full schema, workflow, conventions
├── AGENTS.md              ← same as CLAUDE.md for Codex
├── GEMINI.md              ← same as CLAUDE.md for Gemini
├── .gitignore
│
├── 00 +/                  ← DROP ZONE — process with /wiki-ingest
│   └── _README.md
│
├── 01 Active/             ← HUMAN-MAINTAINED — do not auto-modify
│   ├── todos/
│   ├── projects/
│   └── calendar/
│
├── 02 Wiki/               ← AGENT-MAINTAINED KNOWLEDGE GRAPH
│   ├── _meta/
│   │   ├── taxonomy.md    ← VOCABULARY SOURCE OF TRUTH
│   │   ├── index.md       ← page inventory (auto-updated)
│   │   └── log.md         ← activity record (append-only)
│   ├── _drafts/           ← compiled pages awaiting approval
│   ├── concepts/
│   ├── entities/
│   ├── how-tos/
│   ├── references/
│   ├── synthesis/
│   └── projects/          ← cross-links to 01 Active/projects/
│
├── 03 System/             ← AGENT INFRASTRUCTURE — read skills before acting
│   ├── CLAUDE.md          ← system-level routing and skill index
│   ├── agents/            ← agent definition files
│   ├── skills/            ← skill files — read before running any operation
│   ├── templates/         ← note templates per type
│   ├── _meta/
│   │   └── vault-map.md   ← this file
│   └── .manifest.json     ← SHA-256 delta tracking
│
└── 04 Archive/            ← READ-ONLY — completed and inactive notes
    └── exports/           ← wiki graph exports
```

## Key rules for agents

1. Read root `CLAUDE.md` before any operation
2. Read the relevant `03 System/skills/` file before running any skill
3. Always normalize tags against `02 Wiki/_meta/taxonomy.md`
4. Never create wikilinks to non-existent notes
5. Never modify `01 Active/` without explicit human instruction
6. Always update `index.md`, `log.md`, and `.manifest.json` after any write operation
7. Every write operation commits to git with the standard message format
