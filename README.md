# claude-skills

Claude Code skills from daily use across many projects: three plugins, eleven skills.

| Plugin | Skills | For |
| :--- | :--- | :--- |
| [`guardrails`](#guardrails) | 3 | Stop and explain before anything irreversible, keep keys out of chat and git, check before every commit |
| [`web-qa`](#web-qa) | 4 | CSS bugs, dark-mode leaks, mobile layouts, API smoke tests |
| [`content-pipeline`](#content-pipeline) | 4 | yt-dlp downloads, Google Drive, n8n workflows, posting to TikTok |

## Why

Claude Code is fast, and it improvises. These skills give it a fixed method for the jobs that go wrong when improvised: anything irreversible, CSS and mobile bugs, and third-party APIs with sharp edges.

## guardrails

A force push, a dropped table, an API key pasted into the chat: these skills make Claude slow down at exactly those moments and say, in plain words, what will be lost and whether there is a backup.


| Skill | What it does | When it fires |
| :--- | :--- | :--- |
| `explain-before-act` | Stops, explains what will happen and what can't be undone, asks about a backup, waits for an explicit "yes". Production gets a double confirmation. | Before `rm -rf`, `git reset --hard`, `git push --force`, `DROP TABLE`, deleting a cloud service, `crontab -r`, deleting `.env` and similar. Skips scratch/tmp work, single-file `rm`, and actions the user already approved. |
| `secret-leak-guard` | Warns in one line, never repeats the value, keeps it out of notes and commits, tells the user how to rotate it. | An API key, token, password or connection string in chat or command output: Anthropic, OpenAI, Stripe, GitHub, AWS, Telegram, Postgres URLs, JWTs, `KEY=` / `SECRET=` lines. Placeholders in docs and `.env.example` are ignored. |
| `before-commit-checklist` | Runs a checklist and stops at the first failure: staged diff, debug prints, secrets, `.env`, commit message, Python and Node checks, SQL migrations, docs, Obsidian notes. | The user says "ready to commit", "merge" or "push". |

## web-qa

| Skill | What it does | When it fires |
| :--- | :--- | :--- |
| `css-fix` | Finds every rule that hits the element, works out which one wins and why (specificity, cascade order), applies the smallest fix and checks computed styles in a browser. | The user describes a styling bug: hidden input, header not sticky, text missing on mobile. |
| `dark-theme-audit` | Finds how the dark theme is switched on, then scans CSS, inline HTML styles and JavaScript for light colours that leak into it, and proposes fixes with the project's own dark tokens. | The user asks to audit dark mode or sees light panels in a dark UI. |
| `mobile-check` | Screens key pages at 375, 390 and 768 px and looks for content behind fixed bars, overflow, horizontal scroll, tap targets under 44 px and iOS input zoom; reports a table of causes. | The user asks for a mobile or responsive check. |
| `api-smoke-test` | Reads the routes from the code, builds a test table per group with negative cases, runs it with curl against a local or staging server, and reports PASS / FAIL / WARN with likely causes. | The user asks to test an API or find out why a route fails. |

## content-pipeline

| Skill | What it does | When it fires |
| :--- | :--- | :--- |
| `yt-download` | Downloads video or audio with yt-dlp (best MP4, up to 1080p, MP3, metadata only). | The user wants a video or its audio from a URL. |
| `gdrive` | Lists, downloads, uploads and shares Drive files through the Drive API v3. Shares publicly only when asked. | The user works with files in Google Drive. |
| `n8n` | Lists, publishes or unpublishes, triggers (production and test webhooks) and reads executions through the n8n public API. | The user wants to run, switch on or off, or check an n8n workflow. |
| `tiktok` | Posts through the Content Posting API in the order TikTok requires (creator info → init → upload), or writes a caption and hashtags for a manual upload. | The user wants to publish a video to TikTok. |

## Install

Add the marketplace once, then install the plugins you want. Inside Claude Code:

```text
/plugin marketplace add n8nworknet-hub/claude-skills
/plugin install guardrails@n8nworknet-skills
/plugin install web-qa@n8nworknet-skills
/plugin install content-pipeline@n8nworknet-skills
```

From a terminal, the same commands start with `claude plugin` instead of `/plugin`.

Or copy a single skill folder from `plugins/<plugin>/skills/` into `~/.claude/skills/`.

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

Measured with `claude plugin details <plugin>`. The always-on part is the skill descriptions Claude keeps in context; the full skill loads only when it fires.

| Plugin | Added to every session |
| :--- | :--- |
| `guardrails` | ~230 tokens |
| `web-qa` | ~260 tokens |
| `content-pipeline` | ~230 tokens |

## Limits

- Skills change how Claude behaves; they do not hard-block anything. For hard blocking, pair `guardrails` with Claude Code [hooks](https://code.claude.com/docs/en/hooks) or `permissions.deny` rules. The skills add what a hook can't: a plain-language explanation of what will be lost.
- `content-pipeline` needs your own credentials: a Drive access token, an n8n API key, a TikTok developer app. Until TikTok audits your app, posts made through the API are private.
- `api-smoke-test` creates real records (test users). Point it at a local or staging server.

## Repo layout

```text
.claude-plugin/marketplace.json            the marketplace: n8nworknet-skills
plugins/<plugin>/.claude-plugin/plugin.json  guardrails, web-qa, content-pipeline
plugins/<plugin>/skills/<skill>/SKILL.md
```

More skills are on the way. Star or watch the repo to see them land.

## Contributing

Skill requests and pull requests are welcome: see [CONTRIBUTING.md](CONTRIBUTING.md). Before a PR, run `claude plugin validate --strict .`

## License

[MIT](LICENSE)
