# Contributing to claude-skills

## Ways to help

You can contribute in two ways:

1. Open an issue using the "Skill request" template if you have a task you repeat often with Claude Code.
2. Send a pull request with a new skill or a fix.

## Skill structure

A skill is one folder containing a `SKILL.md` file located at:

```
plugins/<plugin>/skills/<skill-name>/SKILL.md
```

The folder name must be kebab-case and match the `name` in the frontmatter.

The `SKILL.md` file starts with YAML frontmatter containing two keys:

- `name`: The skill name.
- `description`: What the skill does and when it should fire, written so Claude can match it to a request.

## Rules for a new skill

- Written in English.
- Generic: No company names, private paths, emails, or real keys. Use placeholders only.
- One job per skill.
- Keep it short (under about 150 lines).
- Tell Claude what to do, not what the skill "is".
- Tested by you in a real Claude Code session at least once.

Place new skills in an existing plugin if they fit its theme. Otherwise, propose a new plugin in an issue first.

## Test before you send

Run validation:

```bash
claude plugin validate --strict .
```

It must print "Validation passed".

To test locally:

```bash
claude plugin marketplace add ./
claude plugin install <plugin>@n8nworknet-skills
```

Start a new session and trigger the skill.

## Pull request checklist

- [ ] Skill follows the structure and rules above.
- [ ] Validation passed (`claude plugin validate --strict .`).
- [ ] Tested locally as described.
- [ ] PR description includes: what the skill does, a short example of it firing, and how you tested it.

## Reporting a problem

If an existing skill fires when it shouldn't or misses a case, open an issue with:

- The prompt you used.
- What Claude did.

## License

By contributing, you agree your work is released under the MIT license of this repository.
