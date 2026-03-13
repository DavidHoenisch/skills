---
name: jj-vcs
description: Use Jujutsu (jj) version control for cloning, committing, rebasing, and pushing. Use when the user or codebase uses jj, Jujutsu, or when running jj commands, working with jj repos, or migrating from Git to jj.
---

# Using Jujutsu (jj) VCS

Quick reference for the [jj](https://docs.jj-vcs.dev/latest/) version control system. Docs: <https://docs.jj-vcs.dev/latest/>.

## Core concepts (different from Git)

- **Working copy is a commit.** The working copy has a commit ID; edits auto-amend that commit on the next `jj` command. There is no separate "staging area."
- **Change ID** (e.g. `kntqzsqt`) is stable across rewrites; **commit ID** (e.g. `5d39e19d`) changes when the commit is amended or rebased. Prefer change IDs in scripts.
- **No `git add`.** File changes are tracked automatically. To untrack a path, add to `.gitignore` and run `jj file untrack <path>`.
- **Bookmarks** are like Git branches but do not move when you create a commit; move them explicitly with `jj bookmark move`.

## Essential commands

| Task | Command |
|------|--------|
| Clone (Git URL) | `jj git clone <url>` |
| Status | `jj st` or `jj status` |
| Set commit message | `jj describe` or `jj describe -m "message"` |
| New commit on top of current | `jj new` or `jj new -m "message"` |
| New commit on top of rev | `jj new <rev>` (e.g. `jj new main`) |
| Commit (describe + new in one) | `jj commit -m "message"` |
| Diff (working copy or rev) | `jj diff` or `jj diff -r <rev>`; `jj diff --git` for Git-style diff |
| Log | `jj log`; `jj log -r <revset>` for custom set |
| Rebase | `jj rebase -s <source> -o <destination>` (rebases source and descendants onto destination) |
| Squash working copy into parent | `jj squash` (like `git commit --amend`) |
| Edit existing commit in working copy | `jj edit <rev>` |
| Abandon a commit | `jj abandon <rev>` |
| Undo last operation | `jj undo` |
| List operations | `jj op log` |

## Revsets (revision sets)

Use with `-r` / `--revisions` (e.g. `jj log -r 'main::@'`).

| Expression | Meaning |
|------------|--------|
| `@` | Working copy commit |
| `@-` | Parent of working copy |
| `root()` | Virtual root commit |
| `bookmarks()` | All bookmark tips |
| `main`, `feature` | Bookmark name (if unique) |
| `x-` | Parents of x |
| `x+` | Children of x |
| `::x` | Ancestors of x (including x) |
| `x::` | Descendants of x (including x) |
| `x..y` | Ancestors of y not ancestors of x (same as Git) |
| `x & y` | Intersection; `x | y` union; `~x` complement; `x ~ y` in x not in y |

Examples: `jj log -r 'main::@'` (from main to working copy); `jj new your-feature-` (new commit on parent of `your-feature`).

## GitHub / Git remote workflow

- **Push:** `jj git push` (current branch); `jj git push -c <rev>` to push a change and auto-create a bookmark; `jj git push --change @-` to push parent of working copy.
- **No direct pull.** Update with:
  1. `jj git fetch`
  2. `jj rebase -o main` (rebase your working copy’s branch onto `main`; use `-b <bookmark>` per branch if several).
- **Create/track bookmark:** `jj bookmark create bar -r @-` then `jj bookmark track bar` then `jj git push`.

## Resolving conflicts

Conflicts can appear after rebase. Resolve by:

1. `jj new <conflicted-rev>` — create a commit on top of the conflicted one.
2. Edit conflict markers in files or use `jj resolve`.
3. `jj diff` to verify.
4. `jj squash` — move resolution into the conflicted commit. Descendants are rebased automatically.

## Moving content between commits

- **Squash into parent:** `jj squash` (working copy into parent); `jj squash -r <rev>` (that rev into its parent).
- **Interactive squash (choose hunks):** `jj squash -i` (or `-r <rev>`).
- **Edit diff of a commit:** `jj diffedit -r <rev>`.
- **Split a commit:** `jj split` (interactive).

## Operation log and undo

- `jj op log` — list operations (rebase, squash, commit, etc.).
- `jj undo` — revert the last operation.
- View repo at a past operation: `jj log --at-op=<op-id>`.

## Init and config

- **New repo (colocated with Git):** `jj git init` (creates `.jj` next to `.git`; Git will be in detached HEAD).
- **User identity:** `jj config set --user user.name "Name"` and `jj config set --user user.email "email"`.

## When to prefer jj over Git commands

- Use `jj` for status, log, diff, commit, rebase, and push in a jj repo so the operation log and working-copy model stay consistent.
- In a colocated repo, `jj` and `git` can be used together; `jj` syncs its view with Git automatically.

## Additional reference

- Revset language and full revset reference: [reference.md](reference.md).
- Official docs: [Installation](https://docs.jj-vcs.dev/latest/install-and-setup/), [Tutorial](https://docs.jj-vcs.dev/latest/tutorial/), [GitHub guide](https://docs.jj-vcs.dev/latest/github/), [Glossary](https://docs.jj-vcs.dev/latest/glossary/).
