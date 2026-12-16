# Claude Code project setup

Shared [Claude Code](https://claude.com/claude-code) instructions and plugin settings, for any project or tech stack.

## What's included

- `CLAUDE.md`: working rules that Claude follows in the project.
- `.claude/settings.json`: registers Anthropic's `claude-code-plugins` marketplace and sets which plugins are on.

| Plugin | Status | Use it for |
|---|---|---|
| `frontend-design` | On | Visual design of new or reworked screens |
| `code-review` | On | Reviewing pull requests |
| `commit-commands` | On | Commits, pushes and pull requests |
| `feature-dev` | Off | Guided feature development |
| `pr-review-toolkit` | Off | Specialised pull request review agents |

To turn a plugin on or off, change its value under `enabledPlugins` in `.claude/settings.json`.

## Install

Copy `.claude/` and `CLAUDE.md` into the project root. If the project already has a `CLAUDE.md` or `.claude/settings.json`, merge them instead of overwriting.

Then start a new Claude Code session in the project.

Keep API keys in environment variables, never in this repository.
