# T-Rez1.0 — Agent Orientation (Codex / OpenAI Agents)

> This file mirrors CLAUDE.md and is kept in sync with it. It exists so Codex and OpenAI-based agents can discover vault orientation without relying on the CLAUDE.md filename convention.

---
title: T-Rez1.0 Vault — Agent Orientation
type: template
category: ai-systems
tags: [vault, agent, orientation, claude]
author: human
model: ""
created: 2026-04-19
updated: 2026-04-19
status: active
---

# T-Rez1.0 — Agent Orientation

## 1. Vault Identity

**Owner:** Tirso Perez
**Purpose:** Personal and professional knowledge vault using the Karpathy LLM wiki pattern. Parallel to T-Prez-Vault — not connected yet.
**Model:** Local Ollama agents for maintenance; Claude / Gemini / Codex for heavy synthesis.
**System files versioned in GitHub** — see Section 10 for what is and isn't tracked.

---

## 2. Folder Map

| Folder | Purpose |
|---|---|
| `00 +/` | Inbox — raw, unprocessed drops. Nothing lives here permanently. |
| `01 Active/` | Time-sensitive, human-maintained. Todos, working project notes, calendar. |
| `02 Wiki/` | Compiled knowledge graph. Agent-maintained. Read/write carefully. |
| `03 System/` | Agent infrastructure. Skills, templates, agents, vault config. Not exposed knowledge. |
| `04 Archive/` | Completed or inactive. Treat as read-only. |

**02 Wiki subfolders:**

| Subfolder | Contents |
|---|---|
| `_meta/` | `taxonomy.md` (vocabulary), `index.md` (inventory), `log.md` (activity) |
| `_drafts/` | Compiled pages awaiting human approval |
| `concepts/` | Abstract ideas, frameworks, theories |
| `entities/` | People, tools, orgs, places, events |
| `how-tos/` | Procedural knowledge, step-by-step guides |
| `references/` | Specs, docs, source material, quotes |
| `synthesis/` | Cross-domain LLM analysis and saved queries |
| `projects/` | LLM-maintained project sync pages (cross-link to 01 Active/) |

**Naming disambiguation:** `02 Wiki/how-tos/` = knowledge notes a human reads. `03 System/skills/` = agent instruction files an AI executes. These are intentionally different names.

---

## 3. Frontmatter Schema

### Universal — required on every note in the vault

```yaml
---
title: ""
type: concept | entity | how-to | reference | synthesis | project | todo | event | agent | template
category: ""          # must match a value in 02 Wiki/_meta/taxonomy.md
tags: []              # kebab-case; max 5 domain tags; normalized against taxonomy.md
author: human | llm | hybrid
model: ""             # required when author is llm or hybrid (e.g. ollama/qwen2.5:14b, claude-sonnet-4-6)
created: YYYY-MM-DD
updated: YYYY-MM-DD
status: active | draft | review | archived
---
```

### Wiki notes (02 Wiki/) — add these fields

```yaml
summary: ""           # 1–2 sentences; agents read this without opening full body
sources: []           # originating file paths or URLs
provenance: extracted | inferred | ambiguous
visibility: public | internal | pii
```

- `extracted` — directly pulled from a source
- `inferred` — LLM synthesis across multiple sources
- `ambiguous` — conflicting sources; needs human review

### Active notes (01 Active/todos, projects) — add these fields

```yaml
due: YYYY-MM-DD
priority: high | medium | low
linked_wiki: []       # wikilinks to 02 Wiki/projects/ sync pages
```

### System notes (03 System/) — add these fields

```yaml
agent_type: claude | gemini | codex | ollama | universal
skill_trigger: ""     # slash command that invokes this skill, e.g. /wiki-ingest
```

---

## 4. Taxonomy

The controlled vocabulary lives in `02 Wiki/_meta/taxonomy.md`. All agents MUST normalize tags and categories against it before writing any note.

**Categories:** `technology` · `ai-systems` · `consciousness` · `sacred-geometry` · `flow-arts` · `string-art` · `business` · `education` · `people` · `places` · `events` · `personal`

**Tag conventions:**
- Lowercase kebab-case only
- No special characters
- Max 5 domain tags per note
- New tags require adding to `taxonomy.md` before use
- Visibility tags (`visibility/public`, `visibility/internal`, `visibility/pii`) do not count toward the 5-tag limit

---

## 5. Agent Routing

| Task | Model |
|---|---|
| Concept extraction, quality scoring, tagging | Ollama fast — `gemma4:e4b` or `llama3.2:3b` |
| Article compilation, synthesis | Ollama heavy — `qwen2.5:14b` |
| Complex cross-domain analysis, deep synthesis | Claude Sonnet — `claude-sonnet-4-6` |
| Vault maintenance (lint, cross-link, tag normalize) | Ollama heavy |
| Code and system file analysis | Codex or Claude |

---

## 6. Skill Discovery

All skills live in `03 System/skills/`. Read the skill file before executing any operation. Each skill file specifies `skill_trigger:`, `agent_type:`, and step-by-step instructions.

| Skill file | Trigger | Model |
|---|---|---|
| `wiki-setup.md` | `/wiki-setup` | any |
| `wiki-ingest.md` | `/wiki-ingest` | fast Ollama |
| `wiki-compile.md` | `/wiki-compile` | heavy Ollama |
| `wiki-query.md` | `/wiki-query` | heavy Ollama / Claude |
| `wiki-lint.md` | `/wiki-lint` | heavy Ollama |
| `wiki-update.md` | `/wiki-update` | heavy Ollama |
| `wiki-status.md` | `/wiki-status` | any |
| `cross-linker.md` | `/cross-linker` | heavy Ollama |
| `tag-taxonomy.md` | `/tag-taxonomy` | fast Ollama |
| `wiki-export.md` | `/wiki-export` | any |
| `wiki-rebuild.md` | `/wiki-rebuild` | heavy Ollama |

---

## 7. Workflow

### Ingest — adding new knowledge

1. Drop raw source file or note into `00 +/`
2. Run `/wiki-ingest` — fast Ollama extracts concepts, assigns `type`/`category`/`tags`, writes frontmatter, saves to `02 Wiki/_drafts/`
3. Review draft: approve to publish, or reject with written feedback
4. On approval: file moves to `02 Wiki/{folder}/`; `index.md`, `log.md`, and `.manifest.json` update
5. Run `/cross-linker` to insert `[[wikilinks]]` for unlinked concept mentions

### Rejection feedback loop

Rejected drafts keep a `rejection_feedback:` field in frontmatter. The next `/wiki-compile` run injects that critique into the LLM prompt. After 5 rejections a concept is auto-blocked until explicitly re-enabled via `rejection_blocked: false`.

### Query — retrieving knowledge

1. Run `/wiki-query` with your question
2. Agent reads `index.md` first (frontmatter scan), opens full pages only when needed
3. Returns synthesized answer with `[[wikilink]]` citations
4. Saved queries become `02 Wiki/synthesis/` pages (`author: llm`)

### Maintenance — keeping the vault healthy

Run after major ingests or on a schedule:
- `/wiki-lint` — broken links, orphans, contradictions, stale pages
- `/cross-linker` — insert missing `[[wikilinks]]`
- `/tag-taxonomy` — normalize all tags against `taxonomy.md`
- `/wiki-update` — sync project sync pages, refresh `index.md` and `log.md`

### Archiving

1. Move completed or inactive note to `04 Archive/`
2. Update `status: archived` in frontmatter
3. Do not delete wikilinks pointing to the note — update them to use the archive path

---

## 8. Authorship Rules

| `author` value | Meaning | `model` field |
|---|---|---|
| `human` | Written entirely by Tirso | Leave empty |
| `llm` | Generated by an LLM | Required — e.g. `ollama/qwen2.5:14b` |
| `hybrid` | Started by one, revised by other | Required — names the LLM contributor |

Never omit `model:` when `author` is `llm` or `hybrid`. This is the primary mechanism for distinguishing human-created vs LLM-created content across the vault. Dataview queries can filter on `author` and `model` as first-class fields.

---

## 9. Wikilink Conventions

- Always use `[[double bracket]]` syntax for internal links
- Never create a wikilink to a note that does not exist yet
- Use display text when the filename is not self-explanatory: `[[02 Wiki/concepts/merkaba|Merkaba]]`
- Cross-links between `01 Active/projects/` and `02 Wiki/projects/` are allowed and encouraged
- Index notes use: `[[02 Wiki/concepts/_index|Concepts Index]]`

---

## 10. Git Conventions

### Tracked in GitHub

- `CLAUDE.md`, `AGENTS.md`, `GEMINI.md` (vault root)
- `03 System/` — all agents, skills, templates, vault-map
- `02 Wiki/_meta/taxonomy.md`
- `02 Wiki/_meta/index.md`
- `03 System/.manifest.json`

### Not tracked (.gitignore)

- `00 +/` — personal inbox
- `01 Active/` — live working notes
- `02 Wiki/` content except `_meta/` — personal knowledge
- `04 Archive/` — completed material
- `.obsidian/` — Obsidian app config

### Auto-commit message format

```
[skill-name] YYYY-MM-DD — N pages added, N drafts pending, N issues resolved
```

Every agent write operation commits with this format so every action is recoverable via `git revert`.

---

## 11. Cross-Vault Bridge

*Placeholder — T-Prez-Vault integration not yet active.*

When connected: categories will need reconciliation between T-Prez-Vault's PARA structure and T-Rez1.0's wiki categories. A migration plan will be written separately.
