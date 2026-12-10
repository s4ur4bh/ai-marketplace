---
name: commit-changes
description: Creates clean, atomic git commits following conventional commit style. Use when asked to commit, save work, or prepare changes for a PR.
---

# Commit Changes Skill

## Process

1. Run `git status` and `git diff` to see all changes. Also check `git diff --staged`.
2. Group related changes into logical commits — do not mix unrelated fixes in one commit.
3. For each commit:
   - Stage only the relevant files (`git add <files>`, never `git add -A` blindly).
   - Write a message in conventional commit format:
     - `feat:` new feature
     - `fix:` bug fix
     - `refactor:` behavior-preserving restructure
     - `test:`, `docs:`, `chore:`, `perf:`, `style:` as appropriate
   - Keep the subject line under 72 characters, imperative mood, no trailing period.
   - Add a body only when the *why* isn't obvious from the subject.
4. Never commit secrets (.env, credentials, keys). Check staged files before committing.
5. Never amend or force-push unless explicitly asked.

## Before committing

- Run the project's lint/typecheck/test commands if they exist.
- Confirm no debug code (console.log, print, debugger) remains unless intentional.
