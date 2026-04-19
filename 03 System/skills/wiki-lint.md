---
title: Skill — Wiki Lint
type: agent
category: ai-systems
tags: [skill, lint, maintenance]
author: human
model: ""
created: 2026-04-19
updated: 2026-04-19
status: active
agent_type: ollama
skill_trigger: /wiki-lint
---

# /wiki-lint

**Trigger:** `/wiki-lint`
**Model:** heavy Ollama — `qwen2.5:14b`
**Purpose:** Audit vault health — find broken links, orphaned pages, contradictions, missing frontmatter, and stale content.

## When to use
After major ingests, weekly, or before a `/wiki-export`.

## Steps

1. Read all pages in `02 Wiki/` (frontmatter only first pass).
2. Check each page for:
   - **Missing required frontmatter fields:** `title`, `type`, `category`, `tags`, `author`, `created`, `updated`, `status` — flag any missing
   - **Invalid field values:** `type`, `category`, or `tags` not in `taxonomy.md` — flag each
   - **Missing `model` field** when `author` is `llm` or `hybrid` — flag each
   - **Broken wikilinks:** `[[links]]` pointing to files that don't exist
   - **Orphaned pages:** pages with no incoming wikilinks from any other page
   - **Stale pages:** `updated` date more than 90 days old with `status: active` — flag for review
3. Check `02 Wiki/_meta/taxonomy.md` for tags used in notes but not defined — report as undeclared tags.
4. Scan for contradictions: two pages with conflicting factual claims about the same entity or concept. Flag pairs for human review.
5. Write a lint report to `02 Wiki/_meta/lint-YYYY-MM-DD.md` with all findings grouped by severity: Error (broken links, missing required fields) / Warning (orphans, stale, undeclared tags) / Info (minor style issues).
6. Append to `log.md`. Commit lint report.

## Output
Path to lint report. Summary: N errors, N warnings, N info items.
