# Karpathy-Inspired Agent Guidelines

English | [한국어](./README.ko.md)

This is an unofficial community fork of the upstream Claude-focused guideline project. The fork exists to fill the missing Codex distribution path while keeping Claude Code support intact.

The content is still the same kind of lightweight behavioral guidance: make coding agents surface assumptions, avoid speculative abstractions, edit surgically, and verify before claiming completion.

This fork is not affiliated with or endorsed by Andrej Karpathy, OpenAI, Anthropic, or the upstream maintainers.

## Why This Fork Exists

The upstream repository is primarily framed around Claude Code: a `CLAUDE.md` file, a Claude plugin install path, and Cursor rules. That is useful, but it does not give Codex users a first-class install surface.

This fork adds the missing Codex pieces:

- `AGENTS.md` for Codex repository-scoped instructions.
- `.codex-plugin/plugin.json` for Codex plugin packaging.
- `.agents/plugins/marketplace.json` so the GitHub repository can be added as a Codex marketplace.
- English and Korean README instructions for Codex and Claude installation.

It also keeps Claude support:

- `CLAUDE.md` for Claude Code project memory.
- `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` for Claude plugin installation.

No hooks, MCP servers, install scripts, credential flows, telemetry, or data collection are included.

## Install For Codex

### Git Marketplace Install

Use the release tag so installs are stable and repeatable. The examples below are valid after the `andrej-karpathy-skills--v1.0.1` tag has been pushed. Maintainers should merge the release PR, tag the merge commit, and then announce or smoke-test the Git marketplace install:

```text
codex plugin marketplace add wotjr1649/andrej-karpathy-skills --ref andrej-karpathy-skills--v1.0.1
codex plugin add andrej-karpathy-skills@karpathy-skills
```

Start a new Codex thread after installing or updating a plugin so the new plugin metadata and skills are picked up.

### Repository Instructions

If you want the guidelines to apply automatically in a specific repository, copy `AGENTS.md` into that repository root. Codex reads repo-scoped `AGENTS.md` before it starts work in that repo.

Use this path for always-on project behavior.

## Install For Claude Code

### Git Marketplace Install

Use the same release tag for Claude Code. The command below also assumes `andrej-karpathy-skills--v1.0.1` exists on the remote.

```text
claude plugin marketplace add wotjr1649/andrej-karpathy-skills@andrej-karpathy-skills--v1.0.1
claude plugin install andrej-karpathy-skills@karpathy-skills
```

After installing, restart Claude Code or run `/reload-plugins` in an active session.

### Project Memory

If you want the guidelines to apply automatically in a specific Claude Code project, copy `CLAUDE.md` into that repository root. Claude Code reads project `CLAUDE.md` files at session startup.

Use this path for always-on project behavior.

## How Loading Works

There are two different behaviors:

| Surface | Loaded automatically at session start? | What it is for |
|---|---:|---|
| `AGENTS.md` | Yes, in Codex when present in the repo path | Always-on Codex project guidance |
| `CLAUDE.md` | Yes, in Claude Code when present in the repo path | Always-on Claude project guidance |
| Codex plugin skill | Not the full skill. Codex sees skill metadata and can choose it when relevant. | Reusable workflow/guidance across repos |
| Claude plugin skill | Not the full skill. Claude sees skill metadata and can load it automatically when relevant. | Reusable workflow/guidance across repos |

So installing the plugin does not inject the full guideline text into every turn like a persistent mode. It makes the skill available, and the model can invoke it when the task matches. For deterministic always-on behavior, use `AGENTS.md` for Codex or `CLAUDE.md` for Claude Code.

## Usage

The plugin is intended to trigger from normal coding requests where the guidance is relevant, especially writing, reviewing, refactoring, or checking verification quality.

Good prompts:

```text
Review this diff for overengineering and unnecessary edits.
Implement this change with minimal unrelated edits.
Check whether the verification story is strong enough.
```

You should not need to manually load the skill in normal use. If the agent does not apply the guidance when expected, make the request more specific or use the project-level `AGENTS.md` / `CLAUDE.md` path instead.

## Maintainer Notes

Keep these files aligned when the guideline behavior changes:

- `AGENTS.md`
- `CLAUDE.md`
- `skills/karpathy-guidelines/SKILL.md`
- `.codex-plugin/plugin.json`
- `.claude-plugin/plugin.json`
- `.claude-plugin/marketplace.json`
- `.agents/plugins/marketplace.json`

For Claude, keep the explicit plugin version in `.claude-plugin/plugin.json`. The Claude marketplace entry intentionally omits `version` so `plugin.json` remains the single version source.

For each release:

```text
git tag andrej-karpathy-skills--v1.0.1
git push origin andrej-karpathy-skills--v1.0.1
```

Then smoke-test the Git-backed install path:

```text
codex plugin marketplace add wotjr1649/andrej-karpathy-skills --ref andrej-karpathy-skills--v1.0.1 --json
codex plugin list --available --json
codex plugin add andrej-karpathy-skills@karpathy-skills --json
claude plugin marketplace add wotjr1649/andrej-karpathy-skills@andrej-karpathy-skills--v1.0.1
claude plugin install andrej-karpathy-skills@karpathy-skills
```

These commands mutate local plugin configuration, so use a test profile or run them only when you intentionally want to add this Git marketplace locally.

## Sources

- Fork: https://github.com/wotjr1649/andrej-karpathy-skills
- Upstream: https://github.com/multica-ai/andrej-karpathy-skills
- Codex customization: https://developers.openai.com/codex/concepts/customization
- Codex plugin structure: https://developers.openai.com/codex/plugins/build
- Claude Code skills: https://code.claude.com/docs/en/skills
- Claude Code memory: https://code.claude.com/docs/en/memory
- Claude plugin marketplaces: https://code.claude.com/docs/en/plugin-marketplaces

## License

MIT
