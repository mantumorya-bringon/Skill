# Claude Code Skills

A reusable set of skills for [Claude Code](https://claude.com/claude-code), for any project or tech stack.

## Senior roles

| Skill | Use it for |
|---|---|
| `/senior-product-architect` | Scope, MVP, user flows, tech stack, data model, specs, decision records |
| `/senior-ui-ux-developer` | Screens, components, responsive design, accessibility, front-end code |
| `/senior-software-engineer` | Features, APIs, databases, login, security, bug fixes |
| `/senior-qa` | Test plans, automated tests, bug reports, release checks |

## Supporting skills

- **UI and brand:** `ui-ux-pro-max`, `ui-styling`, `design-system`, `design`, `brand`, `banner-design`, `slides`
- **Design references:** `design-references`, with 134 brand `DESIGN.md` files
- **Google Stitch:** `generate-design`, `code-to-design`, `manage-design-system`, `upload-to-stitch`, `extract-design-md`, `extract-static-html`, `design-md`, `site-md`, `enhance-prompt`, `taste-design`, `stitch-loop`
- **Building from designs:** `react-components`, `react-native`, `react-vite-dashboard`, `shadcn-ui`, `remotion`
- **Browser testing:** `obscura`

`.claude/settings.json` also enables five plugins from Anthropic's marketplace: `feature-dev`, `frontend-design`, `code-review`, `commit-commands` and `pr-review-toolkit`.

## Install

**In one project:** copy `.claude/` and `CLAUDE.md` into the project root. If the project already has a `CLAUDE.md` or `.claude/settings.json`, merge them instead of overwriting.

**In all your projects:** copy the folders inside `.claude/skills/` into `~/.claude/skills/`.

Then start a new Claude Code session and type `/` to see the skills.

## Requirements

Only some skills need these:

- Python 3 for the `ui-ux-pro-max` search tool
- A Stitch API key and the Stitch MCP server for most Google Stitch skills
- The [Obscura](https://github.com/h4ckf0r0day/obscura) program for `obscura`

Keep API keys in environment variables, never in this repository.

## Credits and licences

The supporting skills come from other open-source projects and keep their own licences. See [SOURCES.md](.claude/third-party/SOURCES.md) for origins, versions and local changes.
