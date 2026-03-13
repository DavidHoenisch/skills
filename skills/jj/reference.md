# jj reference

## Revset functions (selection)

Use with `jj log -r '...'`, `jj new <rev>`, etc. Symbol resolution order: commit ID, change ID, Git ref, bookmark, tag.

| Function | Meaning |
|----------|--------|
| `all()` | All visible commits (and ancestors of explicitly mentioned hidden) |
| `root()` | Virtual root commit |
| `bookmarks([pattern])` | Local bookmark targets; e.g. `bookmarks(*push*)` |
| `remote_bookmarks([name], [remote=]remote)` | Remote bookmark targets |
| `heads(x)` | Commits in x with no descendants in x |
| `roots(x)` | Commits in x with no ancestors in x |
| `ancestors(x, [depth])` | Same as `::x` with optional depth |
| `descendants(x, [depth])` | Same as `x::` with optional depth |
| `parents(x, [depth])` | Same as `x-` |
| `children(x, [depth])` | Same as `x+` |
| `mine()` | Commits authored by current user |
| `author(pattern)`, `author_email(pattern)` | Filter by author |
| `description(pattern)`, `subject(pattern)` | Filter by commit message |
| `files(expression)` | Commits touching paths matching fileset |
| `conflicts()` | Commits with unresolved conflicts |
| `divergent()` | Divergent changes |
| `reachable(srcs, domain)` | Commits reachable from srcs within domain (e.g. `reachable(@, mutable())` for your stack) |
| `at_operation(op, x)` | Evaluate x as of operation op (from `jj op log`) |
| `present(x)` | x if all exist, else `none()` |
| `latest(x, [count])` | Latest count commits in x by committer date |

## Operator binding (strong to weak)

`f(x)` > `x+` `x-` > `..` `::` `x..y` `..x` `x..` > `~x` > `x ~ y` > `x & y` > `x | y`. Use parentheses to disambiguate.

## Glossary (short)

- **Change** — A commit as it evolves; the change ID stays stable across rewrites.
- **Bookmark** — Named pointer to a commit (like a Git branch); does not auto-advance on new commits.
- **Working-copy commit** — The single commit that represents the current working copy; one per workspace.
- **Visible commits** — Commits shown by `jj log -r 'all()'`; abandoned/rewritten commits become hidden.
- **Colocated** — `.jj/` next to `.git/`; jj and Git share the same repo; Git is in detached HEAD.
- **Operation** — Snapshot of visible commits/bookmarks; `jj undo` reverts the last operation.

## CLI options for revisions

- `-r` / `--revisions <revset>` — Limit to revisions matching the revset.
- `--at-operation <op-id>` — View repo state at that operation (from `jj op log`).

## Useful revset examples

- `main::@` — From main up to working copy.
- `bookmarks() & ~remote_bookmarks()` — Local-only bookmark tips.
- `remote_bookmarks()..@` — Ancestors of @ not on any remote.
- `mine() & bookmarks() & ~remote_bookmarks()` — Your local, unpushed work.
