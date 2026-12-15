---
name: isolate-worktree
description: "Give a unit of work its own workspace before starting. Use when beginning feature work, before executing a plan, or when two tasks might share a git working tree — detects existing isolation first, prefers native tools over raw git."
---

# Isolate Worktree

Before starting work that will produce commits, make sure it has a workspace
other work is not using.

## Why this exists

Two agents (or an agent and you) sharing one working tree do not fail loudly.
They interleave: `git status` shows a mixture, one task's failing test looks
like the other's regression, and `git add -A` commits someone else's
half-finished work. The damage is discovered late, when untangling it costs
more than the isolation would have.

Worked case: two tasks were run in one tree by mistake. The result was a test
failure that belonged to neither task's changes, a type-check error from the
other task's incomplete module, and every commit needing careful per-file
staging to avoid picking up the neighbour's edits. The work survived, but the
verification of both tasks was compromised — neither could be trusted to have
passed on its own changes alone.

## Step 0: Detect existing isolation

Do not create anything before checking whether you already have isolation:

```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
```

**Submodule guard** — `GIT_DIR != GIT_COMMON` is also true inside a submodule,
which is not isolation:

```bash
git rev-parse --show-superproject-working-tree 2>/dev/null
```

- `GIT_DIR != GIT_COMMON` and not a submodule → already in a linked worktree.
  Report the path and branch, then skip to Step 2.
- Otherwise → a normal checkout. Decide whether isolation is needed.

## Step 1: Isolate

**Prefer the harness's native tool.** If a tool named like `EnterWorktree`,
`WorktreeCreate`, or a `/worktree` command exists, use it: it handles placement,
branch creation, and cleanup in a way the harness can track. Raw `git worktree
add` alongside a native tool creates state the harness cannot see — the single
most common mistake here.

Use the git fallback only when no native tool exists:

```bash
# Prefer an existing project-local directory; default to .worktrees/
ls -d .worktrees 2>/dev/null || ls -d worktrees 2>/dev/null

# A project-local worktree directory must be git-ignored
git check-ignore -q .worktrees || echo "ADD TO .gitignore FIRST"

git worktree add ".worktrees/$BRANCH" -b "$BRANCH"
```

If a declared worktree location appears in your instructions, use it without
asking. Otherwise confirm with the user before creating one, unless they have
already asked for isolation.

## Step 2: Establish a clean baseline

Before writing any code, know what "failing" means in this workspace:

```bash
# Match the project's actual command
npm test / cargo test / pytest / go test ./... / pnpm test
```

**If the baseline is red, say so before starting.** A pre-existing failure is
not yours to fix, but it is yours to know about: without a baseline you cannot
tell your regression from the neighbour's. Report the failures and ask whether
to proceed.

If the baseline is red for a reason unrelated to the task, record which tests
were already failing. That note is what makes the later "my changes pass"
claim meaningful.

## Anti-patterns

- **Starting work before checking isolation.** The check is three commands; the
  cost of skipping it is discovered at commit time.
- **Creating a worktree inside a worktree.** Run Step 0 first.
- **`git worktree add` when a native tool exists.** Phantom state.
- **Un-ignored project-local worktree.** `git status` gets polluted with the
  worktree's own contents.
- **Skipping the baseline.** Then "tests pass" means nothing — you cannot tell
  your failures from what was already broken.
