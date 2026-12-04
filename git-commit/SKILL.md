---
name: git-commit
description: >-
  Inspects all current uncommitted Git changes, groups them into the maximum
  number of meaningful file-level commits using strict conventional prefixes
  (feat, fix, style, chore, doc), previews the commit plan for confirmation
  (unless "no double check" / "بدون دبل چک" is specified), commits all changes,
  and verifies the working directory is clean.
---

# Smart Git Commit

Automatically analyze all uncommitted changes in the repository, split them into logical, atomic file-level commits, and verify a clean working tree afterward.

## Workflow

### 1. Inspect All Uncommitted Changes
1. Run `git status --porcelain` and `git diff` (and `git diff --cached` if anything is already staged).
2. If there are no uncommitted changes at all, inform the user that the working tree is already clean and stop.
3. For untracked files (`??`), read their contents (or relevant headers/summaries for large files) to understand what they are.
4. **Sensitive file guard**: Never auto-stage or commit potentially sensitive files (e.g., `.env`, `.env.*`, `*.pem`, `*.key`, credentials, tokens, or secrets). Exclude them from the commit plan and warn the user explicitly at the end if any remain uncommitted.
5. If some files were already staged (`git diff --cached`), unstage everything (`git reset`) so all changes can be evaluated and grouped cleanly together.

### 2. Group Changes & Draft Commit Messages
1. Group changes at the **file level** into the **maximum number of meaningful, logically coherent commits** (do not split a single file into hunks; keep each file in one commit).
2. Write a short, meaningful **English** commit message for each group using **strictly** one of these 5 prefixes:
   - `feat:` — new feature or capability
   - `fix:` — bug fix
   - `style:` — formatting, whitespace, CSS/UI styling, or lint-only changes with no logic change
   - `chore:` — maintenance, dependencies, config, build, tooling, or general housekeeping
   - `doc:` — documentation, README, comments-only, or guide updates
3. **No body or description**: Each commit message must be a single concise subject line only (e.g., `feat: add user login endpoint`).

### 3. Confirmation (Double-Check)
- **Skip confirmation** if the user's prompt includes `"no double check"` or `"بدون دبل چک"` (or a clear equivalent). Proceed directly to Step 4.
- **Otherwise**, present a quick, simple list of the planned commits—showing only each commit message and its files—and ask for confirmation:
  ```text
  1. `feat: add auth middleware`
     - src/middleware/auth.ts
  2. `doc: update API usage examples`
     - README.md
  ```
- Wait for the user to reply with confirmation (e.g., `OK`, `تایید`, `yes`) before running any `git commit` commands.

### 4. Execute Commits
For each planned commit in order:
1. Stage the group's files: `git add -- <file1> <file2> ...`
2. Commit with the single-line message: `git commit -m "<type>: <short message>"`
3. If a pre-commit hook or `git commit` command fails, stop immediately and report the error to the user.

### 5. Final Verification
1. Run `git status --short` after all commits finish.
2. Confirm to the user that the git working directory is clean (or list any intentionally skipped sensitive files that were left uncommitted).
