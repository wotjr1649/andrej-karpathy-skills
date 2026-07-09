# Karpathy-Inspired Codex Skills

English | [한국어](./README.ko.md)

This fork packages Andrej Karpathy-inspired coding-agent guidelines for Codex while keeping the original Claude skill usable. The goal is simple: make coding agents pause before coding, avoid speculative abstractions, edit surgically, and verify before claiming completion.

## What Is Included

- `AGENTS.md`: Codex project instructions for repository-scoped use.
- `skills/karpathy-guidelines/SKILL.md`: reusable skill content for Codex-compatible skill loading.
- `.codex-plugin/plugin.json`: Codex plugin manifest that exposes the skill directory.
- `CLAUDE.md` and `.claude-plugin/`: retained for Claude users.

This fork intentionally does not add hooks, MCP servers, background processes, credential flows, or install scripts. That keeps the plugin easier to inspect and lowers the security surface.

## Codex Installation

### Option A: Repository Instructions

Copy or keep `AGENTS.md` at the root of a repository where Codex should follow these guidelines. Codex reads repository-scoped `AGENTS.md` files as project instructions.

### Option B: Skill Directory

Use the skill directly from `skills/karpathy-guidelines/SKILL.md`, or copy the `karpathy-guidelines` directory into a Codex skills location:

- global: `$HOME/.agents/skills/karpathy-guidelines`
- repository-scoped: `.agents/skills/karpathy-guidelines`

### Option C: Local Codex Plugin Development

The plugin manifest lives at `.codex-plugin/plugin.json`. For plugin development, use Codex's local plugin workflow and keep the manifest's `skills` field pointed at `./skills/`.

Official references:

- Codex plugin structure: https://developers.openai.com/codex/plugins/build
- Codex skills: https://developers.openai.com/codex/concepts/customization#skills

## How To Use

Ask Codex to use the Karpathy guidelines while writing, reviewing, or refactoring code. The most useful prompts are narrow and verifiable:

```text
Use the Karpathy guidelines while implementing this change.
Review this diff for overengineering and unnecessary edits.
Check whether the success criteria and verification are strong enough.
```

## Cross-Agent Notes

Use `skills/karpathy-guidelines/SKILL.md` as the source of truth and keep platform files as thin adapters:

- Codex: `AGENTS.md` plus `.codex-plugin/plugin.json`.
- Claude: `CLAUDE.md` plus `.claude-plugin/` metadata.
- Other agents: reuse the skill or `AGENTS.md` only when that agent documents support for those files.

Avoid overlapping always-on instruction files that restate the same rules differently.

## Maintainer Notes

Keep these files aligned when the guidelines change:

- `AGENTS.md`
- `CLAUDE.md`
- `skills/karpathy-guidelines/SKILL.md`
- `.codex-plugin/plugin.json`
- `.claude-plugin/plugin.json`

Avoid adding automation unless there is a clear reviewable need. If hooks, MCP servers, or external services are ever added, document the trust boundary, required permissions, and verification steps.

## Current Improvement Backlog

Reviewing the upstream repository showed repeated interest in Codex support, AGENTS instructions, self-checking behavior, and multi-agent guidance. This fork addresses the lowest-risk foundation first:

- add first-class Codex plugin metadata;
- add `AGENTS.md` for Codex repository instructions;
- replace Cursor-specific files with Codex-oriented instructions;
- provide English and Korean README files;
- keep hook-based enforcement out of scope until a dedicated security review justifies it.

During the 2026-07-09 review, the fork had no open GitHub issues or pull requests. Upstream had many open pull requests and no open non-PR issues in the Codex/Cursor/plugin searches.

## Source

Fork: https://github.com/wotjr1649/andrej-karpathy-skills

Upstream: https://github.com/multica-ai/andrej-karpathy-skills

## License

MIT
