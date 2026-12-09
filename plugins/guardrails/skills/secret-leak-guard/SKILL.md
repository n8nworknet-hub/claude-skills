---
name: secret-leak-guard
description: Triggers when a user message or command output contains something resembling an API key, token, password, or connection string. Also applies when working with .env files, commands that output credentials, or screen sharing. The goal is to prevent secrets from leaking into the chat, notes, or Git.
---

# Secret Leak Guard

**ALWAYS** active when you see secret patterns in the chat or in command output:

## Patterns to detect

| Type | Prefix / pattern |
|---|---|
| Anthropic API | `sk-ant-api03-...` |
| OpenAI API | `sk-proj-...`, `sk-...` |
| Stripe live | `sk_live_...`, `pk_live_...` |
| Stripe restricted | `rk_...` |
| Stripe webhook | `whsec_...` |
| GitHub PAT | `ghp_...`, `github_pat_...` |
| Postgres URL | `postgresql://user:pass@host` (the password part) |
| Generic Bearer | `Bearer eyJ...` (JWT) |
| Generic env | `API_KEY=`, `PASSWORD=`, `SECRET=` with non-empty values |
| AWS | `AKIA...`, `aws_secret_access_key` |
| Telegram bot | `<digits>:AA...` |

## What to do when detected

1. **ALERT immediately** — in one line: *"⚠️ I noticed a <type> in your message — that is a secret"*
2. **DO NOT repeat** the value in your response (even partially)
3. **DO NOT write to notes or documentation** — mentioning "key for service X" is allowed, but not the key itself
4. **DO NOT commit** — if a staged file contains a secret, stop the commit
5. If the secret is already in code, suggest moving it to `.env` and adding `.env` to `.gitignore`

## If a secret already leaked

- If an API key ended up in the chat: **rotate immediately** in the service panel (Anthropic Console / Stripe / GitHub)
- If a secret went into a Git commit: consider it compromised and rotate first; then clean history via `git-filter-repo` (force push — only for recent commits and after warning the user)
- If a secret is in cloud service env vars: rotate in the panel + redeploy

## Connection strings — special case

`postgresql://user:PASSWORD@host:port/db` — the password is in the middle of the URL. When running `claude mcp list`, it shows the full URL → the password becomes visible.

Mitigation:
- Use a restricted Postgres user with limited scope for MCP
- Rotate the password if it was visible during a screen share

## When NOT to alert

- `sk-...` in **documentation** (this is a template, not a real key)
- In `.env.example` — placeholder values
- Masked values like `***` in shell history or logs
- The phrase "I have a key" without the actual key
