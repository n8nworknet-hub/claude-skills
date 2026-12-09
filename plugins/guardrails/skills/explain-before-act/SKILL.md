---
name: explain-before-act
description: Triggers when Claude is about to perform a destructive or irreversible action, such as rm -rf, drop table, force push, git reset --hard, migrations, deleting env vars, or removing files in git. The goal is to explain to the user what will happen and what cannot be rolled back BEFORE taking the action, and to obtain explicit confirmation.
---

# Explain Before You Act

**STOP and EXPLAIN** before any destructive action. Do not execute silently.

## Destructive triggers

| Action | What can't be undone |
|---|---|
| `rm -rf <path>` | Deleted files (if no git/backup) |
| `git reset --hard HEAD~N` | Uncommitted changes + committed changes without backup ref |
| `git push --force` | Overwritten commits, for everyone who pulled them |
| `git branch -D <branch>` | Branch without merge — its commits may be lost |
| `git clean -fd` | Untracked files (everything not in git) |
| `DROP TABLE / DROP DATABASE / TRUNCATE` | Data in the DB |
| `DELETE FROM ...` with a broad `WHERE` (or none) | Rows can vanish in bulk |
| Deleting a cloud service (Railway, Render, Heroku, ...) | The service, its database and its deploy history |
| `npm uninstall -g` for critical tools | Everything that depends on the tool breaks |
| `crontab -r` | ALL of the user's cron jobs, not just one |
| Deleting a `.env` file | Local secrets |
| `claude mcp remove` | MCP configuration in settings.json |

## Warning format

```
⚠️ <action>

What will happen:
- <specific effect 1>
- <specific effect 2>

What CANNOT be rolled back:
- <what will be lost forever>

Is there a backup?
- <yes/no>

Confirm if you are sure.
```

## Skip the warning when

- The user already said "do it" / "yes" in the previous message
- The user explicitly asked for this action to run without asking
- This is a **local** operation in /tmp / scratch / temp
- The action is in a test or scratch project, not production
- `rm` of a single file (not `-rf` on a folder)

## Workflow

1. **Detect** — find the trigger in your next action
2. **DON'T execute** — show the warning instead
3. **Wait** for an explicit "yes" / "proceed"
4. **Execute** only after confirmation
5. If possible — first **make a backup** (cp before rm, branch before reset, dump before drop)

## Production (cloud services, production databases)

For production — **double confirmation**:
1. Explain the effect
2. Wait for *"yes"*
3. Ask *"Are you sure? This is <prod-service>"*
4. Wait for *"yes"* a second time
5. Only then execute

## Gotchas

- `mv` can be destructive if the target exists (`mv a b` where b exists → b is overwritten)
- `>` file redirect overwrites the original
- `chmod -R` / `chown -R` on the wrong folder can break access to files, or to the whole system
