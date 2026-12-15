# Using This Pack in Cursor (and Other AI Tools)

> **Reverse Engineered & Extended by CYBER ARBAB**  
> Original credit preserved: Andrej Karpathy observations + original repo by forrestchang.

This repo ships the same behavioral guidelines in multiple formats so you can use them across AI coding tools.

## Cursor (this repo)

1. Open this folder in Cursor.
2. The project rule is already committed: [`.cursor/rules/karpathy-guidelines.mdc`](.cursor/rules/karpathy-guidelines.mdc) (`alwaysApply: true`).
3. Confirm in **Settings → Rules** (or the project rules UI) that `karpathy-guidelines` is active.

## Use in Another Cursor Project

Copy `.cursor/rules/karpathy-guidelines.mdc` into the target project’s `.cursor/rules/` folder (create it if needed).

## Use in Other AI Tools

- **Claude / Claude Code / most instruction-based agents:** use [`CLAUDE.md`](CLAUDE.md)
- **Skill-based systems:** use [`skills/karpathy-guidelines/SKILL.md`](skills/karpathy-guidelines/SKILL.md)
- **Plugin ecosystems:** use the matching folder in this repo (for example `.MUSE-plugin`, `.CHATGPT-plugin`, `.GEMINI-plugin`, `.OPENCODE-plugin`, etc.)
- **Full platform/model list:** see [`AI-PLUGINS.md`](AI-PLUGINS.md)

## Keep Files in Sync (for maintainers)

When changing the four principles, keep these aligned:

- [`CLAUDE.md`](CLAUDE.md)
- [`.cursor/rules/karpathy-guidelines.mdc`](.cursor/rules/karpathy-guidelines.mdc)
- [`skills/karpathy-guidelines/SKILL.md`](skills/karpathy-guidelines/SKILL.md)

## Notes

- Cursor does not read `.claude-plugin/` or `CLAUDE.md` automatically by default; it uses `.cursor/rules/`.
- Claude Code can use the plugin flow described in [`README.md`](README.md), or a project-level `CLAUDE.md`.
