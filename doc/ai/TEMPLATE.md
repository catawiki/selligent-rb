# Prompt: Generate `doc/ai/` Documentation

You are generating technical documentation for the `doc/ai/` directory for this repository. System documents each cover one system/subsystem. The discovery index, `README.md`, uses the table described below instead. Follow these rules strictly.

## Documentation Discovery Index

Maintain [README.md](README.md) when documents are added, renamed, removed, or change scope. It is the starting point before feature or fix planning: list every other Markdown document in `doc/ai/` (including this template) exactly once, using relative links and this table:

| Document | Description | Read when |
|---|---|---|

Use a one-sentence description of each document's scope and brief guidance for when to read it. Derive descriptions from the document's Overview or opening scope statement; do not repeat implementation details. Keep the index concise. System documents retain the structure below, including their short Overview.

## Research Phase

Before writing anything:
1. **Read ALL existing files in `doc/ai/`** to understand scope boundaries — never duplicate what another doc already covers.
2. **Read the actual source code** — the real entry points and implementation. Extract actual identifiers, signatures, and repository-relative paths.
3. **Trace the full flow** — start from the actual trigger, such as a user action, API request, library call, schedule, or event. Follow the relevant code paths through to the response or side effect.
4. **Identify design patterns** — look for the patterns the code actually uses, such as adapters, registries, factories, handlers, and fallbacks.

## Document Structure

Use this exact section order. Omit a section only if it genuinely doesn't apply.

```
# Title (system name)

## Overview
  → 2-4 sentences. What it does, when it runs, what triggers it.

## High-Level Flow
  → ASCII art diagram using pipe characters (|), arrows (v, →), boxes (┌─┐).
  → Show the happy path AND the fallback/default path.
  → Show the actual trigger and outcome. Follow the entry point through dispatch to its response, return value, state change, or other side effect.

## Design Patterns
  → List each pattern as an H3 (###).
  → For each: 1-2 sentences + a SHORT code snippet from the ACTUAL codebase.
  → Only include patterns you can point to in real code.

## Key Components
  → Markdown table: Component | Location | Purpose
  → Use relative paths from app root.
  → Include the components that own each step in this repository.

## [Inventory Table] (context-dependent)
  → If the system has a registry of items (actions, strategies, filters, automations),
    list them in a table with: Name | Class | Key Properties | Description.

## Configuration
  → How is the system configured? Environment settings, manifests, registries, config files?
  → Mark any one-time historical tooling (imports, migrations, setup scripts) as such.

## Adding a New [Item]
  → Numbered steps (### 1, ### 2, ...).
  → Each step: brief explanation + code snippet showing what to create/modify.
  → Always include a "Write tests" step at the end.

## Error Handling
  → Bullet list: rollback patterns, fallback behavior, logging conventions.

## Related Documentation
  → Bullet list of relative markdown links to other doc/ai/ files.
  → One line each: [filename.md](filename.md) — what it covers and how it relates.
```

## Style Rules

1. **Concise** — No introductions like "In this document we will...". No conclusions. No filler.
2. **Technical** — Write for engineers who will maintain this repository and its interfaces.
3. **Source-backed examples** — Use code from actual source files and add a comment with the file path. Never invent pseudocode.
4. **ASCII diagrams** — Use simple pipe-and-arrow ASCII art. No mermaid, no images. Keep diagrams under 30 lines. Show branching with `├──` and `└──`.
5. **Tables over prose** — When listing components, strategies, actions, or filters, always use a markdown table.
6. **No duplication** — If another `doc/ai/` file covers a topic in depth, link to it instead of re-explaining. For example, if documenting a system overview, don't re-document a single component that has its own deep-dive doc.
7. **Relative links** — All cross-references use relative markdown paths: `[filename.md](filename.md)`.
8. **Historical context** — If tooling was used once (imports, migrations, setup scripts) and is no longer the workflow, say so explicitly: _"Historical note: ..."_

## Sanity Check (MANDATORY before finalizing)

After writing the doc, verify:
- [ ] `README.md` lists every other Markdown document exactly once, with current descriptions, reading guidance, and working relative links
- [ ] No section content overlaps with existing `doc/ai/` files
- [ ] All file paths in "Key Components" table point to real files
- [ ] Source excerpts match the actual code.
- [ ] "Related Documentation" links point to real `doc/ai/*.md` files
- [ ] The "Adding a New X" guide is actionable — someone could follow it step-by-step
- [ ] The ASCII diagram follows the actual trigger through dispatch to the response or side effect.

## Repository guidance

Keep the Selligent Ruby client's configuration and endpoint examples aligned with its public API and YARD documentation. Useful starting points include `lib/selligent/client.rb`, `lib/selligent/configuration.rb`.
