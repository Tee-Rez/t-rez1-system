---
title: Vault Taxonomy — Controlled Vocabulary
type: reference
category: ai-systems
tags: [taxonomy, vocabulary, system]
author: human
model: ""
created: 2026-04-19
updated: 2026-04-19
status: active
---

# Vault Taxonomy

This is the single source of truth for all tags and categories in T-Rez1.0. All agents MUST normalize against this file before writing any note. All humans MUST add new tags here before using them.

---

## Note Types

These are the valid values for the `type:` frontmatter field.

| Type | Where it lives | Description |
|---|---|---|
| `concept` | `02 Wiki/concepts/` | Abstract idea, framework, theory |
| `entity` | `02 Wiki/entities/` | Person, tool, org, place, event |
| `how-to` | `02 Wiki/how-tos/` | Procedural knowledge, step-by-step guide |
| `reference` | `02 Wiki/references/` | Spec, doc, source material, quote |
| `synthesis` | `02 Wiki/synthesis/` | Cross-domain LLM analysis, saved query |
| `project` | `02 Wiki/projects/` or `01 Active/projects/` | Project page (wiki sync or active working note) |
| `todo` | `01 Active/todos/` | Action item |
| `event` | `02 Wiki/entities/` | Time-bound occurrence |
| `agent` | `03 System/agents/` | Agent definition file |
| `template` | `03 System/templates/` | Note template |

---

## Categories

These are the valid values for the `category:` frontmatter field. A note has exactly one category.

| Category | Scope | Primary wiki folder |
|---|---|---|
| `technology` | Tools, frameworks, platforms, APIs | concepts / references |
| `ai-systems` | LLMs, agents, pipelines, local models, MCP, vault system | concepts / how-tos |
| `consciousness` | Breathwork, presence, somatic, cyberdelics theory | concepts |
| `sacred-geometry` | Merkaba, torus, flower of life, constellations | concepts |
| `flow-arts` | Fire spinning, props, flow community | concepts / how-tos |
| `string-art` | STAR Arts practice, AR integration | concepts / how-tos |
| `business` | Orgs, revenue models, pitches, pricing | references / entities |
| `education` | Course design, pedagogy, curriculum | concepts / how-tos |
| `people` | Individuals | entities |
| `places` | Cities, venues, geographies | entities |
| `events` | Gatherings, festivals, shows, retreats | entities |
| `personal` | Private reflection, dreams, ideas | synthesis |

---

## Tags — Canonical List

Tags are lowercase kebab-case. Max 5 domain tags per note. Add new tags to this list before using them.

### Technology & AI
- `llm` · `ollama` · `claude` · `gemini` · `codex`
- `agent` · `mcp` · `api` · `workflow` · `pipeline`
- `obsidian` · `vault` · `markdown` · `frontmatter`
- `ar` · `vr` · `webxr` · `unity` · `three-js` · `a-frame`
- `8th-wall` · `javascript` · `python` · `typescript`

### Consciousness & Practice
- `breathwork` · `somatic` · `presence` · `embodiment`
- `cyberdelics` · `biofeedback` · `vr-therapy`
- `human-design` · `astrology` · `meditation`

### Sacred Geometry & Art
- `merkaba` · `torus` · `flower-of-life` · `constellation`
- `string-art` · `mandala` · `sacred-geometry`

### Flow Arts
- `fire-spinning` · `poi` · `staff` · `flow-state` · `flow-arts`

### Business & Education
- `star-arts` · `cyberdelic-nexus` · `course` · `curriculum`
- `revenue` · `pitch` · `proposal` · `pricing`

### People & Places
- `collaborator` · `mentor` · `student` · `community`
- `festival` · `retreat` · `venue`

### System & Workflow
- `orientation` · `system` · `taxonomy` · `vocabulary` · `skill`
- `inbox` · `draft` · `archive` · `template`

---

## Visibility Tags (system — do not count toward 5-tag limit)

| Tag | Scope |
|---|---|
| `visibility/public` | Safe for public-facing queries and exports |
| `visibility/internal` | Internal use only — exclude from filtered queries |
| `visibility/pii` | Contains personal info — exclude from filtered queries |

---

## Provenance Values (wiki notes only)

| Value | Meaning |
|---|---|
| `extracted` | Directly pulled from a source — high confidence |
| `inferred` | LLM synthesis across multiple sources — medium confidence |
| `ambiguous` | Conflicting sources — needs human review |

---

## Adding New Tags or Categories

1. Add the entry to this file with description
2. Commit the change: `git add "02 Wiki/_meta/taxonomy.md" && git commit -m "[taxonomy] add <tag-name>"`
3. Run `/tag-taxonomy` after adding to normalize existing notes
