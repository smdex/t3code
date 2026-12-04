---
name: t3-agent-config
description: Per-repo configuration the engineering skills read - where issues live (beads, `bd`), the triage label vocabulary, and how to consume domain docs (glossary, ADRs). Read this before using to-tickets, triage, to-spec, wayfinder, or any skill that files, fetches, labels, or comments on issues, or that names domain concepts.
---

# T3 Code agent configuration

Three things engineering skills need to know about this repo. Each section is the whole file it replaces; edit here.

## Issue tracker: beads

Issues and specs for this repo live in beads (`bd`), a local issue tracker backed by a Dolt database in `.beads/`. Nothing is filed to GitHub.

#### Setup

Run `bd init -p t3` once per repository. It creates `.beads/` in the main checkout's root (not per worktree); every worktree of that repository shares the one database. Nothing in this file works until `.beads/` exists.

Because `origin` is a fork, `bd` infers the `contributor` role and silently routes `bd list` / `bd ready` to a private planning store, which returns nothing. Fix it once with `git config beads.role maintainer`; the setting lives in the shared `.git/config`, so it covers every worktree.

#### Conventions

Run all commands from the repo root; `bd` auto-discovers `.beads/`. In scripts, pass `--json` to `bd create` and parse the `id` from the output; `--silent` printed nothing in `bd` 1.3.4.

- **Create an issue**: `bd create "title" -t <type> -l <labels> --priority <0-4>`. Types: `bug|feature|task|epic|chore|decision|spike|story`. Put long text in the description with `--body-file <file>` (or `--stdin`). For several independent issues at once, write `## <title>` headings in a file and pass `-f <file>`; `--parent` cannot be combined with `-f`.
- **Read an issue**: `bd show <id> --json`. Without `--json`, `bd show` opens a pager; prefer `--json`.
- **List issues**: `bd list -s open --json -n 0`. Add `-l <label>` (AND), `--label-any <a>,<b>` (OR), `-t <type>`, `--parent <id>`, or `-p <0-4>` to filter. `--json` is always flat; the default output is a tree.
- **Make an issue a child of a parent**: `bd create "title" --parent <parent-id>`, or `bd update <child> --parent <parent-id>`. Children get IDs like `<parent-id>.1` and inherit the parent's labels.
- **Blocking**: `bd dep add <blocked-id> <blocker-id>` (also `bd dep <blocker> --blocks <blocked>`). Remove with `bd dep remove <blocked-id> <blocker-id>`. Any open blocker makes the blocked issue not ready.
- **Count open blockers**: `bd dep list <id> --json` returns the issues it depends on; count those whose `status` is not `closed`. `bd ready --json` lists only unblocked open issues.
- **Comment on an issue**: `bd comment <id> "text"`. List comments with `bd comments <id>`.
- **Apply / remove labels**: `bd update <id> --add-label <label>` / `--remove-label <label>`.
- **Close**: post the explanation with `bd comment <id> "text"`, then `bd close <id> --reason "..."`.
- **Claim**: `bd update <id> --claim` sets assignee and `in_progress` in one step.

When a skill or the user names an issue by bare number (`42`), try `bd show 42` first; if that fails, try `t3-42` before asking. A `bd-` prefix is never valid here.

#### When a skill says "publish to the issue tracker"

Create a beads issue with `bd create`.

#### When a skill says "fetch the relevant ticket"

Read it with `bd show <id> --json`.

#### Wayfinding operations

Used by `/wayfinder`. The **map** is a single parent issue with **child** issues as tickets.

- **Map**: `bd create "<effort> name" -t epic -l wayfinder:map`, body holding the Notes / Decisions-so-far / Fog. Update it with `bd update <map-id> -d "..."`.
- **Child ticket**: `bd create "<question>" --parent <map-id> -l wayfinder:<type>` (`research`/`prototype`/`grilling`/`task`). Once claimed, the ticket is assigned to the driving dev.
- **Blocking**: see **Blocking** under Conventions.
- **Frontier query**: `bd list --parent <map-id> -s open --ready --json -n 0` returns unblocked open children. Claimed issues leave this list on their own, because `--claim` moves them to `in_progress`. First in creation order wins.
- **Claim**: `bd update <n> --claim`, the session's first write.
- **Resolve**: `bd comment <n> "<answer>"`, then `bd close <n> --reason resolved`, then append a context pointer (gist + link) to the map's Decisions-so-far with `bd update <map-id> -d "..."`.

## Triage labels

The skills speak in terms of five canonical triage roles. This file maps those roles to the actual label strings used in this repo's issue tracker.

| Label in mattpocock/skills | Label in our tracker | Meaning                                  |
| -------------------------- | -------------------- | ---------------------------------------- |
| `needs-triage`             | `needs-triage`       | Maintainer needs to evaluate this issue  |
| `needs-info`               | `needs-info`         | Waiting on reporter for more information |
| `ready-for-agent`          | `ready-for-agent`    | Fully specified, ready for an AFK agent  |
| `ready-for-human`          | `ready-for-human`    | Requires human implementation            |
| `wontfix`                  | `wontfix`            | Will not be actioned                     |

When a skill mentions a role (e.g. "apply the AFK-ready triage label"), use the corresponding label string from this table.

Edit the "Label in our tracker" column to match whatever vocabulary you actually use.

## Domain docs

How the engineering skills should consume this repo's domain documentation when exploring the codebase.

#### Before exploring, read these

- **`docs/internals/00_glossary.md`**: the project's shared domain vocabulary.
- **`docs/adr/`**: read ADRs that touch the area you're about to work in.

If any of these files don't exist, **proceed silently**. Don't flag their absence; don't suggest creating them upfront. The `/domain-modeling` skill (reached via `/grill-with-docs` and `/improve-codebase-architecture`) creates them lazily when terms or decisions actually get resolved.

#### File structure

Single-context repo:

```
/
├── docs/
│   ├── internals/
│   │   └── 00_glossary.md
│   └── adr/
│       ├── 0001-event-sourced-orders.md
│       └── 0002-postgres-for-write-model.md
└── packages/
```

#### Use the glossary's vocabulary

When your output names a domain concept (in an issue title, a refactor proposal, a hypothesis, a test name), use the term as defined in the glossary. Don't drift to synonyms the glossary explicitly avoids.

If the concept you need isn't in the glossary yet, that's a signal: either you're inventing language the project doesn't use (reconsider) or there's a real gap (note it for `/domain-modeling`).

#### Flag ADR conflicts

If your output contradicts an existing ADR, surface it explicitly rather than silently overriding:

> _Contradicts ADR-0007 (event-sourced orders), but worth reopening because…_
