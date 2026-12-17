# Agent AI Documentation Workflow

## Overview

Before planning or implementing a feature or bug fix, repository agents scan [README.md](README.md) and read the relevant linked documents in full, including related documentation for affected systems. Before committing, pushing, opening or updating a PR, or reporting successful completion, they delegate a reviewer that reads every existing `doc/ai/` file and checks the identified batch using the snapshot relevant to the upcoming action and leaves the staging area unchanged. The final review applies even when documentation has already been edited.

## High-Level Flow

```text
feature / bug fix
    |
    v
scan doc/ai/README.md -> read relevant full docs + related docs
    |
    +-- coverage uncertain -> inspect remaining doc/ai/ files
    |
    v
verify current source -> plan and implement
```

```text
commit / push / PR / successful completion
    |
    v
parent reads AGENTS.md and ai-documentation-check
    |
    v
resolve merge base; identify batch files/hunks; preserve index
    |
    v
delegate reviewer with clean context; wait
    |
    v
reviewer reads all doc/ai/ and scoped changes; maintains index
    |
    +-- docs needed -> write only doc/ai/ -> parent reviews result
    |
    +-- no docs needed -> check complete
    |
    v
include approved docs in intended commit;
commit docs before push / PR when authorized
    |
    v
perform authorized action / report completion
```

## Key Components

| Component | Location | Purpose |
|-----------|----------|---------|
| Repository routing | `AGENTS.md` | Requires documentation discovery before features/fixes and a fresh review at each Git/publication/completion boundary; prevents recursive delegation |
| Discovery index | `doc/ai/README.md` | Links every other Markdown document with its scope and reading guidance |
| Parent workflow | `.agents/skills/ai-documentation-check/SKILL.md` | Resolves scope, dispatches and waits for the reviewer, and handles its result |
| Reviewer instructions | `.agents/skills/ai-documentation-check/SKILL.md` | Reads all documentation and current relevant source, determines impact, maintains the index, and writes only `doc/ai/` |
| Documentation template | `doc/ai/TEMPLATE.md` | Defines system-document structure, the index table, source-backed snippets, relative links, and ASCII diagrams |

## Configuration

### Feature and Fix Discovery

Scan the index before choosing an approach or editing code. Read relevant documents in full, follow their related documentation for affected systems, and check current source to confirm behavior. If coverage is missing or uncertain, inspect the remaining `doc/ai/` files for relevant context. This startup discovery selects relevant documents; it does not replace the final review of every file.

### Final Review

Use the known PR target as the comparison base; otherwise use `origin/master`, falling back to local `master`. Resolve its merge base with the revision being pushed or the PR head for publication. Use `HEAD` for local work. Identify batch ownership from the user's request, agreed scope, and work performed. Inspect `git status --short`, committed branch changes, tracked unfinished changes, and relevant untracked files; neither status nor staging state establishes ownership.

The parent passes the repository root, resolved merge-base SHA, absolute skill path, upcoming action and revision or commit mode, and an explicit batch scope: included files, scoped patches or hunks for mixed-ownership files, included untracked files, and exclusions. Ask the user when ownership is unclear rather than including unrelated work. Preserve all unrelated edits and leave the staging area unchanged; documentation review must not stage, unstage, or reset files.

The reviewer selects changes according to what the action will use:

| Action | Changes to review |
|---|---|
| Commit | For an ordinary commit, inspect the index with `git diff --cached -- <included paths>`. For a path-specific commit or another mode that takes working-tree content, inspect the proposed content for that mode and those paths. |
| Push or PR | Review scoped committed changes with `git diff <merge-base> <publish-tip> -- <included paths>`. Use the revision being pushed or the PR head. |
| Completion | Review the committed and unfinished changes the task delivers. If both staged and unstaged work are in scope, read `git diff --cached -- <included paths>` and `git diff -- <included paths>` separately. Read included untracked files directly. |

All reads leave the index unchanged. Verify behavior using source from the reviewed snapshot. Include deletions and renames, checking old and new paths. For files containing unrelated edits, use the supplied patch or hunks to determine documentation impact. Missing or ambiguous scope is returned to the parent for clarification. The reviewer must not commit, push, open PRs, or write outside `doc/ai/`.

Each parent commit, push, PR action, or successful completion report requires a fresh subagent review. If the batch scope or its source/configuration changes while a review runs, rerun it before proceeding. The reviewer's own documentation result does not recursively dispatch another reviewer, and a dispatched reviewer executes the reviewer section directly.

The skill does not authorize Git publication. Approved documentation belongs in the intended commit, and documentation must be committed before a push or PR publication within the user's authorized scope.

If the reviewer finds no documentation impact, the check is complete and the task continues.

### Index Maintenance

When documents are added, renamed, removed, or change scope, update [README.md](README.md). List every other Markdown document in `doc/ai/`, including the template, exactly once with a working relative link, one-sentence description, and concise reading guidance. Use each document's Overview or opening scope statement to keep the index accurate without duplicating its contents.

## Error Handling

- If no comparison base exists, report the check as blocked and do not perform the triggering action or claim successful completion.
- If delegation is unavailable, report the check as blocked and do not claim it ran.
- If the template is missing, the reviewer reports the blocker instead of inventing a structure.

## Related Documentation

- [README.md](README.md) — discovery table for choosing relevant documents before feature or fix planning.
- [TEMPLATE.md](TEMPLATE.md) — required structure and validation rules for generated documentation.
