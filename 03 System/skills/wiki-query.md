---
title: Skill — Wiki Query
type: agent
category: ai-systems
tags: [skill, query, retrieval]
author: human
model: ""
created: 2026-04-19
updated: 2026-04-19
status: active
agent_type: universal
skill_trigger: /wiki-query
---

# /wiki-query

**Trigger:** `/wiki-query`
**Model:** heavy Ollama (`qwen2.5:14b`) for local; Claude Sonnet (`claude-sonnet-4-6`) for complex cross-domain questions
**Purpose:** Answer questions using compiled wiki knowledge. Return answers with `[[wikilink]]` citations.

## When to use
When you want to retrieve or synthesize knowledge already in the wiki.

## Steps

1. Read `02 Wiki/_meta/index.md` — scan the page inventory and frontmatter summaries.
2. Identify which pages are most relevant to the query. Open full page bodies only for the top candidates.
3. Synthesize an answer grounded in the wiki content. Cite sources using `[[wikilinks]]`.
4. If the question cannot be answered from existing wiki content, state what is missing and suggest running `/wiki-ingest` with relevant sources.
5. If the user adds `--save` flag: write the query and answer as a new page to `02 Wiki/synthesis/YYYY-MM-DD-<query-slug>.md` using the synthesis template. Set `author: llm`, `model: <model-name>`, `provenance: inferred`.
6. If saved: update `index.md`, append to `log.md`, commit.

## Output
Answer with inline `[[wikilink]]` citations. If saved, path to the synthesis page.
