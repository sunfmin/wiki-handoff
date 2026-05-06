---
name: wiki-handoff
description: Use when the user says "handoff", "wrap up", "capture this for next session", "write this to the wiki", or at the end of a substantive working session. Digests the session's decisions, learnings, deferred work, and gotchas into wiki pages following the project's wiki/CLAUDE.md schema, then commits and pushes. If the project has no wiki/ directory or no wiki/CLAUDE.md yet, initializes one from the llm-wiki seed gist before proceeding.
---

# Wiki Handoff

## Overview

End-of-session ritual: capture what was learned, decided, built, or
deferred into the project's wiki so a future session (or future-you on
another machine) can pick up cold. Then commit and push.

The wiki schema is project-specific. Always read `wiki/CLAUDE.md` first
to learn this project's page categories, frontmatter, index, and log
conventions before writing.

## When to Use

- User says: "handoff", "wrap this up", "capture this", "write this to
  the wiki", "ingest this session"
- End of a substantive session: built a new component/package, learned a
  non-obvious technique, made a deferred decision, hit a platform gotcha
  and worked around it
- Before going dormant on a project for a while

**Don't use when:**
- Trivial sessions (one-line bugfix, formatting). The git log is enough.
- Information is already obvious from `git log` / `git blame` / the
  code itself. The wiki is for *non-derivable* knowledge.

If the project has no `wiki/` directory, or `wiki/` exists but has no
`CLAUDE.md` schema yet, run the **Initialize Wiki** step below before
proceeding with the handoff workflow.

## Initialize Wiki (first-time setup)

Trigger: no `wiki/` directory, OR `wiki/` exists but has no
`wiki/CLAUDE.md` (no schema yet).

1. `mkdir -p wiki/entities wiki/concepts wiki/sources wiki/comparisons wiki/raw`
2. Fetch the seed schema from
   `https://gist.githubusercontent.com/karpathy/442a6bf555914893e9891c11519de94f/raw/ac46de1ad27f92b28ac95459c782c07f6b8c964a/llm-wiki.md`
   and write it to `wiki/CLAUDE.md`. This document defines the
   three-layer architecture (raw / wiki / schema), the ingest/query/lint
   operations, and the index/log conventions this skill assumes.
3. Create empty `wiki/index.md` with a top-level `# Index` heading and
   one section per category (Entities, Concepts, Sources, Comparisons).
4. Create empty `wiki/log.md` with a top-level `# Log` heading.
5. Commit as a separate scope: `wiki: initialize from llm-wiki seed`.
6. Then proceed with the normal handoff workflow below — the freshly
   written `wiki/CLAUDE.md` is now the schema to follow.

Tell the user the wiki was initialized from the seed and point them at
`wiki/CLAUDE.md` so they can adjust the schema to fit the project before
the next handoff.

## What to Capture vs Skip

The wiki is for things you can't recover by reading the code.

| Capture | Skip |
|---|---|
| Decisions and the reasons behind them | Function signatures and file structure |
| Approaches that were tried and failed, and why | Code patterns (the code shows them) |
| Platform gotchas and workarounds | Anything in CLAUDE.md already |
| Capture-surface rankings, comparison tables | Re-narration of what `git log` already says |
| Relationships between components | Step-by-step what-I-did blow-by-blow |
| Deferred work + the actual blocker | "We decided to use X" without the why |

## Workflow

1. **Read the schema.** Open `wiki/CLAUDE.md` (or equivalent). Note page
   categories, frontmatter shape, the index/log formats, and any
   project-specific topic scope. If the file is missing, run
   **Initialize Wiki** above first.
2. **Inventory the session.** From the conversation, list:
   - New things introduced → entity pages
   - Concepts/techniques that recur → concept pages (only if non-trivial)
   - External sources cited → source pages (only if a `raw/` doc exists)
   - Existing pages that need an update
3. **Read existing pages you plan to touch.** Extend, don't overwrite.
   If new info contradicts, flag it inline rather than silently editing.
4. **Write the pages.** Follow frontmatter exactly. Cross-link with
   `[[wikilinks]]`. Be terse — wiki pages are reference, not essays.
   A 5-line page is fine if that's all there is.
5. **Update `wiki/index.md`.** One line per new page in the right
   category: `- [[page-name]] — one-line summary`.
6. **Append to `wiki/log.md`.** Follow the project's exact prefix
   format. Default: `## [YYYY-MM-DD] <op> | <short title>` followed by
   a 1–3 line note. Use today's actual absolute date — never "today" or
   "yesterday".
7. **Commit per scope.** Run `git log --oneline -10` to see the project's
   commit style. Match it (e.g. `wiki: <subject>`). Split unrelated work
   into separate commits.
8. **Push.** `git push`. Confirm `git status` is clean afterwards.

## Frontmatter Template (default — verify against wiki/CLAUDE.md)

```yaml
---
title: <page title>
type: entity | concept | source | comparison | overview | note
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: [list of raw/ filenames cited, or []]
tags: [optional]
---
```

## Page Type Quick Reference

| Path | Use when | Body shape |
|---|---|---|
| `wiki/entities/<name>.md` | A concrete *thing* exists in the project | What it is, layout, surface area, cross-refs, open follow-ups |
| `wiki/concepts/<name>.md` | A non-trivial idea/technique that recurs | Definition, when to apply, gotchas |
| `wiki/sources/<slug>.md` | Summarizing a `raw/` document | One-paragraph summary + key points + link to raw |
| `wiki/comparisons/<name>.md` | Comparing two or more approaches | Tradeoff table, recommendation |

## Pre-push Sanity

Before `git push`, in this order:

1. `git status` — only the files you intended.
2. `git log --oneline -5` — commit messages follow project style.
3. `git diff origin/<branch>..HEAD` — review what's about to land.

If any commit message reads "what I did" instead of "what changed and
why", reword before pushing.

## Common Mistakes

- **Skipping `wiki/CLAUDE.md`.** Different projects use slightly
  different page shapes. Always read it first.
- **Overwriting existing pages.** Read them first; extend.
- **Padding with code or file structure.** That's already in the code
  and `git log`. The wiki captures *why* and *what surprised us*.
- **Forgetting the `log.md` entry.** Without it, the operation is
  invisible to a `grep "^## \["` audit.
- **Forgetting `index.md`.** New pages must be discoverable from the
  catalog, not just by file scan.
- **Relative dates.** "Today" / "yesterday" / "Thursday" rot. Always
  write the absolute YYYY-MM-DD.
- **Committing but not pushing.** A handoff that lives only on your
  machine is not a handoff.
- **Single mega-commit.** Match the project's split style — usually
  `<scope>: <subject>` with one commit per scope (e.g. one for code,
  one for `wiki:`).

## Red Flags — Stop and Fix

- About to write a wiki page without reading `wiki/CLAUDE.md` → stop, read it
- About to write `## [today]` or `## [yesterday]` → use the YYYY-MM-DD
- Page has no inbound links from `index.md` → orphan; add the index entry
- Commit message is `update wiki` → too vague; name the page or topic
- `git push` fails for auth → don't `--force`; ask the user
