---
name: coder-review
description: Comprehensive code review checklist covering correctness, security, performance, and style. Use when reviewing pull requests, diffs, or files before merge.
---

# Code Review Skill

Use this checklist when reviewing code. Severity order: correctness > security > performance > maintainability > style.

## Correctness

- Does the code do what it claims? Check edge cases: empty inputs, null/undefined, zero, negatives, Unicode.
- Are all error paths handled? Look for swallowed exceptions and missing awaits.
- Do concurrent/async paths have race conditions or unhandled rejections?
- Are off-by-one errors, boundary conditions, and integer overflow possible?

## Security

- No secrets, tokens, or credentials in code or logs.
- User input is validated and sanitized before use (SQL, shell, HTML, paths).
- Authorization checks exist on every privileged operation.
- Dependencies added are pinned and reputable.

## Performance

- No N+1 queries, unbounded loops, or unnecessary allocations in hot paths.
- Large data sets are streamed/paginated rather than loaded fully into memory.
- Caching is used where appropriate and invalidated correctly.

## Maintainability

- Functions do one thing; names describe intent.
- No dead code, commented-out blocks, or TODOs without issue references.
- Public APIs have types/docs consistent with the codebase.
- New abstractions earn their complexity — is there a simpler option?

## Process

- Tests cover the change; existing tests still pass.
- Commits are atomic and messages explain *why*.
- Breaking changes are documented and communicated.
