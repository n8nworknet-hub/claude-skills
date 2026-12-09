# claude-skills

Claude Code skills from daily use across many projects. The first pack, **guardrails**, makes Claude stop and explain before anything irreversible, keeps keys out of chat and git, and checks the work before every commit.

## Why

Claude Code is fast. Sometimes too fast: a force push, a dropped table, an API key pasted into the chat. These skills make Claude slow down at exactly those moments and say, in plain words, what will be lost and whether there is a backup.

## What's inside: the `guardrails` plugin

| Skill | What it does | When it fires |
| :--- | :--- | :--- |
| `explain-before-act` | Stops, explains what will happen and what can't be undone, asks about a backup, waits for an explicit "yes". Production gets a double confirmation. | Before `rm -rf`, `git reset --hard`, `git push --force`, `DROP TABLE`, deleting a cloud service, `crontab -r`, deleting `.env` and similar. Skips scratch/tmp work, single-file `rm`, and actions the user already approved. |
| `secret-leak-guard` | Warns in one line, never repeats the value, keeps it out of notes and commits, tells the user how to rotate it. | An API key, token, password or connection string in chat or command output: Anthropic, OpenAI, Stripe, GitHub, AWS, Telegram, Postgres URLs, JWTs, `KEY=` / `SECRET=` lines. Placeholders in docs and `.env.example` are ignored. |
| `before-commit-checklist` | Runs a checklist and stops at the first failure: staged diff, debug prints, secrets, `.env`, commit message, Python and Node checks, SQL migrations, docs, Obsidian notes. | The user says "ready to commit", "merge" or "push". |

## Install

Inside Claude Code:

```text
/plugin marketplace add n8nworknet-hub/claude-skills
/plugin install guardrails@n8nworknet-skills
```

Or from a terminal:

```bash
claude plugin marketplace add n8nworknet-hub/claude-skills
claude plugin install guardrails@n8nworknet-skills
```

Or copy a single skill folder from [`plugins/guardrails/skills/`](plugins/guardrails/skills/) into `~/.claude/skills/`.

## What it looks like

Ask Claude to force-push over a branch that has commits you don't have, and `explain-before-act` answers before it runs anything:

```text
⚠️ git push --force origin main

What will happen:
- origin/main is replaced by your local main
- 3 commits on the remote that you don't have locally are dropped

What CANNOT be rolled back:
- those 3 commits, for everyone who already pulled them

Is there a backup?
- no

Confirm if you are sure.
```

## Cost

About 230 tokens added to every session (measured with `claude plugin details guardrails`). Each skill costs about 520–590 tokens, only when it fires.

## Limits

Skills change how Claude behaves; they do not hard-block anything. For hard blocking, pair them with Claude Code [hooks](https://code.claude.com/docs/en/hooks) or `permissions.deny` rules. The skills add what a hook can't: a plain-language explanation of what will be lost.

## Repo layout

```text
.claude-plugin/marketplace.json            the marketplace: n8nworknet-skills
plugins/guardrails/.claude-plugin/plugin.json
plugins/guardrails/skills/<skill>/SKILL.md
```

More skills are on the way. Star or watch the repo to see them land.

## Contributing

Skill requests and pull requests are welcome: see [CONTRIBUTING.md](CONTRIBUTING.md). Before a PR, run `claude plugin validate --strict .`

## License

[MIT](LICENSE)
