---
name: before-commit-checklist
description: Triggers when the user says "commit ready" / "ready to commit" / "merge" / "push". Runs a final checklist before commit/push — syntax, types, tests, lint, secrets, note frontmatter.
---

# Pre-commit Checklist

Run this checklist **before** committing. Stop at the first failed check.

## Universal (any language)

- [ ] Is `git status` clean? Only the intended files?
- [ ] `git diff --staged` — what goes into the commit? Did you forget to remove debug `console.log` / `print` / `breakpoint()`?
- [ ] Are there **secrets**? Is `git diff --staged | grep -iE "(api_key|secret|token|password|sk-|ghp_|rk_)"` empty?
- [ ] `.env` is NOT staged
- [ ] Commit message is conventional: `feat:`, `fix:`, `refactor:`, etc.

## Python

- [ ] **Syntax check:** `python -m py_compile <changed_files>` — OK?
- [ ] **Imports** — nothing unused?
- [ ] **Types** — if mypy/pyright is configured — `mypy <changed>`
- [ ] **Tests** — related tests passed? `pytest <test_file>`
- [ ] **Lint** — `ruff check` clean?

## Node.js

- [ ] **Syntax:** `node --check <file.js>` OK?
- [ ] **TypeScript:** `tsc --noEmit`, if the project uses TypeScript
- [ ] **Lint:** `eslint <changed>` / `biome check`
- [ ] **Tests:** `npm test` / `vitest run`

## SQL migrations

- [ ] Reversible? Is there a `down` migration?
- [ ] DROP TABLE / DROP COLUMN — is it really needed? Confirm with the user!
- [ ] Backup made? (for production migrations)

## Documentation

- [ ] If you changed an API contract — did you update the API documentation?
- [ ] If there's a new env var — is `.env.example` updated?
- [ ] README is up to date (if architecture changed)

## Obsidian notes (if you edit .md files in a vault)

- [ ] **YAML frontmatter** present? Every new file with `tags: [...]`
- [ ] No inline `**Tags:**` lines — tags go in YAML only
- [ ] Wiki-links are valid: `[[file]]`, without the `.md` extension
- [ ] Tags are kebab-case

## If something failed

**DO NOT commit.** Tell the user what you found and suggest a fix.

If the finding relates to security — run a security review (`/security-review` or a separate auditor agent) before fixing.

## When not applicable

- Quick scratch / experimental branch → skip strict checks
- A production hotfix the user has confirmed → commit right away
