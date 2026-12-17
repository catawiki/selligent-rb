---
name: ai-documentation-check
description: Use before git commit, git push, opening or updating a pull request, or reporting successful completion of repository work.
---

# AI Documentation Check

## Parent agent: delegate before finishing

Run this check before each commit, push, PR creation or update, and successful completion report. It applies even when documentation has already been edited. This is an agent workflow requirement, not a shell Git hook.

1. Resolve the repository root and comparison base: use the PR target if known; otherwise use `origin/master`, falling back to local `master`. Resolve its merge base with the revision being pushed or the PR head for publication. Use `HEAD` for local work. If no comparison base exists, report the check as blocked and do not proceed with the triggering action or claim successful completion.
2. Identify the current batch from the user's request, agreed scope, and changes made for that request. Inspect `git status --short` and compare committed branch changes, tracked working-tree changes, and relevant untracked files against that scope. Git status alone does not establish ownership. Build an explicit list of included files, exclusions, and relevant hunks; when a file mixes batch changes with unrelated work, provide a scoped patch or hunk descriptions rather than treating the whole file as in scope. If ownership is unclear, ask the user before including it. Preserve unrelated edits and leave the staging area unchanged: do not stage, unstage, or reset files for documentation review. Pass the resolved merge-base SHA, repository root, this skill's absolute path, the upcoming action and revision or commit mode, and the batch scope (file list, scoped patch/hunks, untracked file contents or paths, and exclusions) to the subagent.
3. Spawn a documentation subagent with a clean context. Require it to read this skill and execute the reviewer instructions below. Its write scope is `doc/ai/` only. Wait for its result before the triggering action or completion report. If delegation is unavailable, report the check as blocked; do not claim it ran.
4. Review its edits and verification results. Keep approved documentation within the identified batch. Documentation review must leave the staging area unchanged; any separately authorized commit must include only intended changes. For push or PR creation, documentation must be committed before publication, within the user's authorized Git scope.
5. If the reviewer finds no documentation update is needed, treat the check as complete and continue the task.
6. Run a fresh subagent review for each triggering action. A reviewer returning documentation edits does not itself trigger another review; wait until the next parent commit, push, PR action, or completion report. If the batch scope or its source/configuration changes while a review runs, rerun it before proceeding.

Do not commit, push, or open a PR merely because this skill was invoked; those actions require the user's task authorization.

## Documentation subagent: perform the review

When dispatched as the documentation reviewer, execute this section directly. Do not spawn another documentation reviewer or invoke the parent workflow. Return any user question to the parent.

You are reviewing source code changes in the Ruby library / SDK repository **selligent-rb**.

### Task

1. Read ALL existing files in `doc/ai/` to understand what is already documented, including `doc/ai/README.md` and `doc/ai/TEMPLATE.md`.
2. Review only the supplied batch files and hunks, using the snapshot relevant to the upcoming action.

   - **Commit:** For an ordinary index-based commit, use `git diff --cached -- <included paths>` to inspect what will be committed. For a path-specific commit or another mode that takes working-tree content, inspect the actual proposed commit using its mode and paths. Keep unrelated or unselected changes out of the review.
   - **Push or PR:** Review the scoped committed changes with `git diff <merge-base> <publish-tip> -- <included paths>`, using the revision to be pushed or the PR head, as appropriate. Local unfinished changes belong to a separate review if they will be committed before publication.
   - **Completion:** Review the scoped committed changes and any unfinished changes the task actually delivers. When both staged and unstaged work are in scope, read `git diff --cached -- <included paths>` and `git diff -- <included paths>` separately so that opposing edits stay visible. Read included untracked files directly.

   Keep the index unchanged and use the same source snapshot to verify behavior. Include deletions and renames, checking both old and new paths. For files with mixed ownership, use the supplied scoped patch or hunks to determine documentation impact. Exclude unrelated work and return missing or ambiguous scope to the parent.
3. Determine whether any existing `doc/ai/` file needs updating, or a new one should be created. Existing documentation edits do not by themselves prove that all impacted systems are covered.
4. If updates or new docs are needed, write them following the template in `doc/ai/TEMPLATE.md`. Read the relevant source from the reviewed snapshot to verify the system's behavior before writing.
5. If no documentation changes are needed, return that outcome and a brief reason to the parent.
6. Maintain `doc/ai/README.md` when documents are added, renamed, removed, or change scope. List every other Markdown document in `doc/ai/` (including the template) exactly once, with a relative link, one-sentence description, and when to read it. Keep entries concise and consistent with the documents; do not duplicate their contents. The index is a discovery table, so use this format instead of the system-document template:

   | Document | Description | Read when |
   |---|---|---|

### Rules

- Follow `doc/ai/TEMPLATE.md` exactly for structure and style. If it is missing, report the missing template to the parent; do not invent a replacement.
- Use only the identified batch changes to decide whether documentation must change. Final `doc/ai/` content must describe the system as it exists now, not the change that introduced it.
- Do not mention branches, diffs, commits, PRs, staged files, or "this change/branch" inside generated documentation unless the doc is explicitly about that workflow itself.
- Never duplicate content already covered by an existing `doc/ai/` file; link to it instead.
- Every code snippet must reference real source files. Do not use pseudocode.
- Use ASCII diagrams, not Mermaid.
- All cross-references use relative Markdown links.
- Write only within `doc/ai/`. Do not stage, unstage, or reset files, change source code, commit, push, or open PRs from the reviewer.

### Return to the parent

Report files read, the action and snapshot reviewed, the comparison base, and included batch files/hunks, untracked files, and exclusions, the documentation impact decision, files written, and validation performed. Check source paths, snippets, relative links, template structure, and diagrams against the current system. Verify that the index covers every other Markdown document exactly once and has no stale entries. If blocked, report the concrete blocker instead of claiming completion.
