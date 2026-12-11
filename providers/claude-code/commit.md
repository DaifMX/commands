---
description: "Commit staged and unstaged changes to the current branch using an Angular-style commit message that satisfies semantic-release conventions."
argument-hint: "Optional: branch name or commit scope"
---

Commit staged and unstaged changes to the current branch using an Angular-style commit message that satisfies semantic-release conventions.

## Flags

| Flag | Meaning |
|------|---------|
| `-b`, `--branch <name>` | Commit on branch `<name>`; create it if it does not exist |
| `-p`, `--push` | Push after committing |
| `-r`, `--pull-request [base]` | Push, then open a pull request. `base` is the optional target branch; defaults to the repo's default branch |

Short flags may be combined (`-br feat/example`, `-pb feat/x`). Positional values are consumed in flag order: `-br feat/example dev` means branch `feat/example`, PR base `dev`. `-r` implies `-p`. Remaining non-flag arguments are paths for `git add`.

## Instructions

Follow these steps exactly:

### 0. Parse arguments and select the branch

Parse the flags above first. If `-b <name>` was given:

1. Run `git fetch origin`.
2. If `<name>` already exists locally or on `origin`, `git switch <name>` (track the remote if needed) and skip the rest of this step.
3. Otherwise create it from the most up-to-date development branch:
   - List candidates among `origin/dev`, `origin/develop`, `origin/development`, `origin/test`, `origin/main`, `origin/master` that exist.
   - Prefer the development-most one (`dev`/`develop`/`development`, then `test`, then the default branch) whose tip is ahead of or equal to the others; if a more-development branch has the newest commits, use it, otherwise fall back to the next one (compare with `git rev-list --count A..B`).
   - `git switch --no-track -c <name> <chosen-origin-branch>` (uncommitted changes carry over; if checkout conflicts, stash with `git stash -u`, switch, `git stash pop`). `--no-track` is required: without it the new branch's upstream becomes the base branch (e.g. `origin/dev`) and the push ends up on dev.
   - Tell the user which base branch was used.

### 1. Gather context

Run these in parallel:
- `git status --short` — list all changed/untracked files
- `git diff HEAD` — full diff of all changes (staged + unstaged)
- `git log --oneline -5` — recent commits to match style/scope patterns

If `git diff HEAD` is empty and there are no untracked files, tell the user there is nothing to commit and stop.

### 2. Determine what to stage

If the user passed path arguments to this command (e.g. `/commit src/` or `/commit -u`), excluding the flags from the Flags table and their values, use those as the paths/flags for `git add`. Otherwise stage everything with `git add -A`.

Do NOT stage files that look like secrets or credentials (`.env`, `*.key`, `*.pem`, `credentials.*`). Warn the user if any such files are detected among the changes.

### 3. Craft the commit message

Analyse the diff and produce an Angular-style message:

```
<type>(<scope>): <subject>

[optional body]

[optional footer(s)]
```

**Type** — choose the single best fit:

| Type | When to use | semantic-release effect |
|------|-------------|------------------------|
| `feat` | New feature or capability | MINOR bump |
| `fix` | Bug fix | PATCH bump |
| `perf` | Performance improvement | PATCH bump |
| `revert` | Reverts a previous commit | PATCH bump |
| `docs` | Documentation only | no release |
| `style` | Formatting, whitespace | no release |
| `refactor` | Code restructure, no behavior change | no release |
| `test` | Adding or fixing tests | no release |
| `build` | Build system, dependencies | no release |
| `ci` | CI/CD pipeline changes | no release |
| `chore` | Housekeeping, tooling | no release |

**Scope** (optional) — a short noun naming the subsystem affected, e.g. `(auth)`, `(api)`, `(bot)`, `(db)`. Derive it from the files changed. Omit if changes span many areas.

**Subject** — imperative mood, lowercase, no trailing period, ≤72 chars total for the header line.

**Ticket ID** — if an internal ticket (e.g. Jira) is involved, append its ID in square brackets at the very END of the commit message (the last line of the header if there is no body/footer, otherwise the last line of the whole message), e.g. `feat(dashboard): now the dashboard is green [XMGPLAT-12345]`. Take the ID from the user's arguments, the branch name, or recent commits; never place it in the type, scope, or start of the subject, and never invent one. Omit it when no ticket is involved.

**Breaking changes** — if the diff removes a public API, changes a contract, or is otherwise backward-incompatible:
- Append `!` after the type/scope: `feat(api)!: rename endpoint`
- Add a `BREAKING CHANGE: <description>` footer (triggers MAJOR bump)

**Body** (optional) — explain the *why*, not the *what*. Wrap at 72 chars. Skip if the subject is self-explanatory.

**Footer** — besides `BREAKING CHANGE`, you may add issue references: `Closes #42`.

### 4. Commit

Run:
```
git commit -m "$(cat <<'EOF'
<generated message here>
EOF
)"
```

Show the user the exact commit message before committing so they can see what will be used.

### 5. Push (optional)

If `-p`/`--push` or `-r`/`--pull-request` was given, push without asking: `git push -u origin <current-branch>`.

Always push with exactly `git push -u origin <current-branch>`, so the remote branch has the same name as the local one. Never use a plain `git push`, and never use a `HEAD:<other-name>` refspec such as `HEAD:dev`, even if git suggests one. If `git rev-parse --abbrev-ref @{u}` shows an upstream with a different name (e.g. `origin/dev` on a feature branch), run `git branch --unset-upstream` first. If the current branch is itself `dev`/`develop`/`main`/`master` and no `-b` was given, ask before pushing to it.

Otherwise, ask the user:
> "Push to `origin/<branch>`? (yes/no)"

and push only if they confirm.

### 6. Pull request (only with `-r`)

1. Base = the value given after `-r` (e.g. `dev`), else the default branch (`gh repo view --json defaultBranchRef -q .defaultBranchRef.name`).
2. If the current branch equals the base, stop and tell the user a PR cannot target itself.
3. If a PR already exists for the branch (`gh pr list --head <branch> --json url`), report its URL instead of creating another.
4. Otherwise run `gh pr create --base <base> --head <branch> --title "<commit subject>" --body "<short summary from the commit body/diff>"` and capture the URL. Use all commits on the branch relative to the base for the summary, not just the last one.

### 7. Report

Print:
- The commit SHA (from `git rev-parse --short HEAD`)
- The branch name (and base branch used if it was newly created)
- Whether it was pushed
- The PR URL and base, if one was opened

---

## Angular Commit Examples

```
feat(bot): add /ask agent command with OpenRouter integration

fix(auth): prevent token expiry from crashing the startup sequence

chore(deps): update spring-boot to 3.4.1

docs: add OCI deployment guide to README [XMGPLAT-12345]

feat(dashboard): now the dashboard is green [XMGPLAT-12345]

feat(api)!: replace v1 endpoints with v2 REST interface

BREAKING CHANGE: all /v1/* routes are removed; migrate to /v2/*

Closes #42
[XMGPLAT-12345]
```

## Angular Incorrect Commit Examples
```
add /ask agent command with OpenRouter integration

auth: prevent token expiry from crashing the startup sequence

XMGPLAT-12345: update spring-boot to 3.4.1

docs(XMGPLAT-12345): add OCI deployment guide to README

feat(api)!: XMGPLAT-12345

feat(dashboard): [XMGPLAT-12345] now the dashboard is green

feat(dashboard): now the dashboard is green XMGPLAT-12345
```
