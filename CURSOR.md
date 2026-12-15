# Using This Pack in Cursor (and Other AI Tools)

> **Reverse Engineered & Extended by CYBER ARBAB**  
> Original credit preserved: Andrej Karpathy behavioral clarity principles (adapted) + original repo by forrestchang.

This repo ships the same **video editing + graphic design** behavioral guidelines in multiple formats for use across AI tools.

## Cursor (this repo)

1. Open this folder in Cursor.
2. The project rule is already committed: [`.cursor/rules/karpathy-guidelines.mdc`](.cursor/rules/karpathy-guidelines.mdc) (`alwaysApply: true`).
3. Confirm in **Settings → Rules** (or the project rules UI) that the rule is active.

## Use in Another Cursor Project

Copy `.cursor/rules/karpathy-guidelines.mdc` into the target project’s `.cursor/rules/` folder (create it if needed).

## Use in Other AI Tools

- **Claude / instruction-based agents:** use [`CLAUDE.md`](CLAUDE.md)
- **Skill-based systems:** use [`skills/karpathy-guidelines/SKILL.md`](skills/karpathy-guidelines/SKILL.md)
- **Plugin ecosystems:** use the matching folder in this repo (for example `.MUSE-plugin`, `.CHATGPT-plugin`, `.GEMINI-plugin`, `.OPENCODE-plugin`, etc.)
- **Full platform/model list:** see [`AI-PLUGINS.md`](AI-PLUGINS.md)

## Keep Files in Sync (for maintainers)

When changing the four principles, keep these aligned:

- [`CLAUDE.md`](CLAUDE.md)
- [`.cursor/rules/karpathy-guidelines.mdc`](.cursor/rules/karpathy-guidelines.mdc)
- [`skills/karpathy-guidelines/SKILL.md`](skills/karpathy-guidelines/SKILL.md)

## Notes

- Cursor uses `.cursor/rules/` (not `.claude-plugin/` or `CLAUDE.md` automatically by default).
- This edition is tuned for video editing and graphic design deliverables (logos, thumbnails, social graphics, video exports).
