# Project instructions

## Skills

Start each task with the matching senior skill, then load a supporting skill only when the task needs it.

| Task | Lead skill | Supporting skills |
|---|---|---|
| Scope, flows, stack, data model | `senior-product-architect` | `feature-dev` plugin |
| Screens, components, styling | `senior-ui-ux-developer` | `ui-ux-pro-max` first; `design-references`, `design-system`, `ui-styling`, `brand`; `frontend-design` plugin |
| Features, fixes, APIs, database | `senior-software-engineer` | `feature-dev` plugin; `shadcn-ui` if the stack uses it |
| Testing and release checks | `senior-qa` | `obscura`; `code-review` and `pr-review-toolkit` plugins |
| Commits and pull requests | - | `commit-commands` plugin |
| Google Stitch designs | `senior-ui-ux-developer` | `generate-design`, `code-to-design`, `react-components` and the other Stitch skills |
| Banners, logos, slides, videos | `senior-ui-ux-developer` | `banner-design`, `design`, `slides`, `remotion` |

## Rules

- If guidance conflicts: the user, then `docs/` decisions and the project's `DESIGN.md`, then the `senior-*` skills, then third-party skills.
- Third-party skills do not choose the stack. Follow the recorded decision.
- Ask before a skill uploads project code, designs or data to an outside service (Stitch, image generators) or installs software.
- Never send real user or customer data to those services.
- Use `obscura` to test our own app. Do not use its stealth mode to get around another site's bot protection or to scrape personal data.
- Origins and licences of third-party skills: `.claude/third-party/SOURCES.md`.
- Skill examples use `python scripts/...`. On Windows, if `python` opens the Microsoft Store, use `py -3` instead.
