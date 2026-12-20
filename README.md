> **Archived.** These skills now live in [`workflow/`](https://github.com/gherlein/skills/tree/main/workflow) in [gherlein/skills](https://github.com/gherlein/skills).

# workflow-skills

Engineering process skills: principles, spec-driven development, capturing lessons and reverse-engineering codebases.

Part of a set split out of [gherlein-bare-skills](https://github.com/gherlein/gherlein-bare-skills). Sibling repos: go-skills, rust-skills, quality-skills, workflow-skills, repo-skills, design-skills, automation-skills.

Disclaimer: This works for me -- that's the entire guarantee. Built with AI in the loop. Use at your own risk, fork freely.

## Skills

| Skill | Description |
|---|---|
| `engineering-principles` | Full engineering discipline behind the CLAUDE.md gist: think-before-coding, simplicity-first, surgical changes, goal-driven execution, research-plan-execute-validate. |
| `spec-driven` | Treat specs (PROJECT.md, REQUIREMENTS.md, docs/DESIGN.md) as authoritative; code implements specs and is regenerated when they diverge. |
| `learn` | Document tricky problems and their solutions in CLAUDE.local.md for future reference |
| `reverse-engineer` | 10-phase framework for systematic source code analysis, component inventory, coupling analysis, and architectural documentation |

## Install

Each skill is a folder with a `SKILL.md`. Copy a folder into your agent's skills directory (e.g. `~/.claude/skills`), or add this repo as a store for [sm](https://github.com/gherlein/sm) and run `sm sync`.

Some skills refer to skills in the sibling repos by name; they work best installed together. Read a skill before installing it -- several assume a Makefile in every project and Debian/Ubuntu.

## Credits

`engineering-principles` adapts the four core guidelines from [andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) (MIT). See [NOTICE.md](NOTICE.md).

## License

MIT unless a skill's folder states otherwise. See [LICENSE](LICENSE). Third-party portions keep their original licenses; see [NOTICE.md](NOTICE.md).
