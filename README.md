# 🧰 ciberman-agent-skills

My personal agent skills: the ones I use every day, mostly opinionated helpers for docs, writing and GitHub chores. Nothing official and no promises, so take what's useful. They work in Claude Code, Codex, Gemini CLI and other agents that read `SKILL.md` folders.

## 🧰 Skills

- **`write-like-a-human`**: write and review chat replies, PRs, docs, UI text and store pages so they read like a person wrote them.
- **`csharp-docblock-writing`**: aggressively review and fix the quality of C# XMLDoc and `//` comments on changed code. Other languages in scope get the same pass.
- **`php-docblock-writing`**: the same, for PHP / Laravel docblocks.
- **`taylor-would-be-proud-about-your-docs`**: audit the PHP docs in your worktree against the style Laravel itself uses, by reading the framework source instead of guessing at it.
- **`artisan-docs-writer`**: write docs in Laravel's expressive style.
- **`org-prs`**: list all open PRs across a GitHub org or account, with CI status.
- **`pending-releases`**: find repos with unreleased commits and show their pending changelogs.
- **`create-github-release`**: cut a release with an auto-generated calver tag and notes, behind a confirmation step.
- **`release-all`**: cut calver releases across an org's deployable repos that have pending commits.
- **`merge-all-dependabot-prs`**: review and merge Dependabot PRs across an org's deployable repos, catching the rare bad one.

## 📦 Installing

### Claude Code

```bash
claude plugin marketplace add jhm-ciberman/ciberman-agent-skills
claude plugin install ciberman@ciberman
```

Then turn on auto-update: run `/plugin`, open the **Marketplaces** tab, select **ciberman** and turn auto-update on.

The skills show up with the `ciberman:` prefix, like `/ciberman:php-docblock-writing`, or Claude picks one from its description.

### Codex

```bash
codex plugin marketplace add jhm-ciberman/ciberman-agent-skills
codex plugin add ciberman@ciberman
```

Codex updates its git marketplaces on startup.

### Gemini CLI

```bash
gemini extensions install https://github.com/jhm-ciberman/ciberman-agent-skills --auto-update
```

### Other agents

```bash
npx skills add jhm-ciberman/ciberman-agent-skills -g
```

This one doesn't update on its own. Run `npx skills update -g` to get new versions.

## 👨‍💻 Development

Each skill is a folder in `skills/` with a `SKILL.md`. Push to `main` and every agent picks up the change on its next update. There is no version to bump: Claude Code and Gemini CLI use the latest commit.

## 🔒 License

MIT.
