# CYBER ARBAB — AI Video & Graphic Design Guidelines (Reverse Engineered Edition)

> **Reverse Engineered & Extended by CYBER ARBAB**  
> **Original credit preserved:** Andrej Karpathy behavioral clarity principles (adapted) • Original repo: [forrestchang/andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills) • [X: @jiayuan_jy](https://x.com/jiayuan_jy)  
> This edition keeps original credit and rebuilds the system for **video editing, graphic design, logos, thumbnails, social creatives, and video production workflows**.

A universal, high-signal guideline pack that makes AI creative assistants behave better: **less guesswork, less clutter, fewer accidental edits, more deliverable-ready outputs**.

![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)
![AI Guidelines](https://img.shields.io/badge/AI-Guidelines-blue.svg)
![Video Editing](https://img.shields.io/badge/Video-Editing-orange.svg)
![Graphic Design](https://img.shields.io/badge/Graphic-Design-purple.svg)
![CYBER ARBAB](https://img.shields.io/badge/Reverse%20Engineered%20by-CYBER%20ARBAB-black.svg)

**Keywords:** AI video editing guidelines, AI graphic design workflow, thumbnail design prompt system, logo design AI rules, YouTube thumbnail AI, social media design AI, video editor AI assistant, prompt engineering for designers, creative AI skill pack, AI design system prompts.

English | [简体中文](./README.zh.md)

---

## What This Is

This repo packages four practical behavioral rules for AI-assisted creative work into formats you can use across AI tools:

- **Project instruction files** (`CLAUDE.md`, Cursor rules)
- **Skill/plugin manifests** (Claude/Muse/other plugin folders)
- **Cross-platform AI setups** (web apps, desktop apps, IDE agents, CLI agents, local clients)

**Built for:** video editors, thumbnail designers, logo designers, brand designers, motion designers, and content creators.

## The 4 Rules

| Rule | What it stops | What it enforces |
|---|---|---|
| **1. Think Before Creating** | Wrong assumptions, vague briefs, random style choices | Clear brief, assumptions, options, tradeoffs |
| **2. Simplicity First** | Overdesigned visuals, effect spam, clutter | Clean composition and purposeful edits |
| **3. Surgical Changes** | Unwanted edits to unrelated layers/scenes | Only requested changes, preserve the rest |
| **4. Goal-Driven Execution** | “Looks cool” but unusable output | Verifiable deliverables (size, format, duration, export) |

---

## The Problems This Solves

AI creative assistants often:
- assume the audience/platform/style without asking
- overcomplicate designs with unnecessary effects, fonts, and layers
- change parts of a video/design that were not requested
- deliver “nice-looking” work that misses specs (wrong size, duration, format, readability)

## The Fix (How It Works)

### 1) Think Before Creating
**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before editing or designing:
- Confirm goal, audience, platform, format, aspect ratio, duration, and brand style.
- If the brief is ambiguous, present options (not silent guesses).
- Push back when a simpler visual treatment works better.
- Stop and ask when key details are missing.

### 2) Simplicity First
**Minimum complexity that achieves the visual goal. Nothing speculative.**

- No extra effects, transitions, layers, or assets beyond the request.
- No cluttered compositions.
- No “cinematic” extras unless asked.
- No random variants/formats unless requested.

**Test:** Would a senior designer/editor call this overdone? If yes, simplify.

### 3) Surgical Changes
**Touch only what you must. Preserve the rest.**

- Don’t alter unrelated scenes, layers, colors, fonts, or timing.
- Don’t restyle untouched elements.
- Match the existing brand/style.
- Mention unrelated issues, but don’t silently fix them unless asked.
- Remove only unused assets/effects you introduced.

**Test:** Every changed layer/cut/effect traces directly to the request.

### 4) Goal-Driven Execution
**Define deliverables. Verify before handoff.**

Turn vague asks into verifiable outputs:

| Instead of... | Use... |
|---|---|
| "Make a thumbnail" | "Create a 1280x720 thumbnail, readable text, clear subject, export PNG" |
| "Edit this video" | "Cut to 45s, keep key moments, add captions, export 1080p MP4 H.264" |
| "Design a logo" | "Deliver clean vector logo + light/dark variants + SVG/PNG exports" |
| "Make it pop" | "Increase contrast/readability while keeping brand colors and layout consistent" |

For multi-step work:

```text
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

---

## Quick Start (Any AI Tool)

1. Load `CLAUDE.md` (or your tool’s rules/skills file).
2. Tell the AI to follow the 4 rules.
3. Require deliverable checks (dimensions, duration, format, readability, brand consistency, export).

**Prompt to use:**

```text
Follow the CYBER ARBAB video/design guidelines: think before creating, keep it simple, make surgical changes, and verify deliverables before handoff.
```

## Use / Install

### Option A — Project file (portable)
Copy `CLAUDE.md` into your project/workspace instructions.

### Option B — Cursor
This repo includes a committed rule: `.cursor/rules/karpathy-guidelines.mdc` (`alwaysApply: true`).  
See **[CURSOR.md](CURSOR.md)**.

### Option C — Skill/plugin systems
Use `skills/karpathy-guidelines/SKILL.md` or the matching plugin folder for your platform.

### Option D — Original upstream reference
Original coding-focused upstream concept: [forrestchang/andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills)

---

## Included in This Edition (CYBER ARBAB)

- ✅ Rebuilt for **video editing + graphic design** workflows
- ✅ Covers **logos, thumbnails, posters, social creatives, reels/shorts, long-form video edits**
- ✅ Full original credit preserved
- ✅ Consolidated AI platforms/models list: [AI-PLUGINS.md](./AI-PLUGINS.md)
- ✅ Multi-platform plugin folders (`.MUSE-plugin`, `.CHATGPT-plugin`, `.GEMINI-plugin`, etc.)

## Supported AI Platforms / Plugins / Models

Full consolidated list: **[AI-PLUGINS.md](./AI-PLUGINS.md)**

### Web & Desktop AI Apps
- Claude (Web & Desktop)
- ChatGPT (Web & Desktop)
- Meta Muse & Muse Code
- Google Gemini (Web & Enterprise)
- Perplexity
- Microsoft Copilot & Copilot Studio
- Google Antigravity 2.0
- Relevance AI
- Voiceflow
- Botpress
- Taskade

### Coding IDEs & CLI Agents
- Claude Code
- Cursor
- VS Code (GitHub Copilot)
- Windsurf
- Zed
- OpenCode
- OpenAI Codex (CLI & Web)
- Gemini CLI
- Antigravity CLI
- Cline
- Kilo Code
- Aider
- Continue
- Sourcegraph Cody
- AWS Kiro
- Devin
- Crush

### Open-Source, Local & Multi-Model Clients
- OpenClaw
- Hermes Agent
- LM Studio
- Jan
- Cherry Studio
- LibreChat
- AnythingLLM
- LobeHub
- NextChat
- Goose
- Chainlit
- Atomic Chat
- Groq Desktop
- BoltAI
- Enconvo
- Witsy
- HyperChat
- DeepChat
- 5ire
- ChatMCP
- LangBot
- AstrBot

### AI Models (MCP, Skills & Tool-Calling)
- **Anthropic:** Claude Opus 5.5, Claude Sonnet 5.5, Claude Fable 5.2, Claude Opus 5, Claude Sonnet 5, Claude Opus 4.7, Claude Sonnet 4.6
- **Meta:** Muse Spark 1.3 (xhigh, max), Muse Spark 1.2, Muse Spark 1.1, Muse Ember 1.0, Muse Wonder 1.0, Llama 4, Llama 3
- **OpenAI:** GPT-6 Astra, GPT-6.2 Sol, GPT-5.6 Sol, GPT-5.5, GPT-5, Terra, Luna
- **Google:** Gemini 4 Argon, Gemini 4 Neon, Gemini 4 Carbon, Gemini 4 Hydrogen, Gemini Omni 1.1 Flash, Gemini 3.6 Flash, Gemini 3.5 Flash, Gemini 3.1 Pro, Gemini 3 Pro, Gemini 2.5 Pro, Gemma 4
- **xAI:** Grok 4.7, Grok 4.5, Grok Build 0.1
- **DeepSeek:** DeepSeek V4.1 Flash, DeepSeek V4 Pro, DeepSeek V4 Flash
- **Moonshot AI:** Kimi K3.1 Pro, Kimi K3
- **Alibaba:** Qwen 3.8 Max, Qwen 3.8 Omni Flash, Qwen 3.6
- **Mistral:** Mistral Large 3, Mistral Medium 3.5, Mistral Small 4
- **Z.AI:** GLM 5.2

---

## How to Know It's Working

- Fewer revisions caused by misunderstood briefs
- Cleaner designs with better readability
- No random changes to unrelated scenes/layers
- Exports match requested specs the first time

## Customization

Add project-specific rules, for example:

```markdown
## Project-Specific Design Rules
- Brand colors: #0F172A, #22C55E
- Fonts: Inter (UI), Montserrat (headings)
- Thumbnail size: 1280x720, safe margins 80px
- Video exports: 1080p MP4 (H.264), 30fps, -14 LUFS audio
```

## Tradeoff

This pack biases toward **clarity and craft over speed**. For trivial edits, use judgment.

## Who This Is For

- Video editors using AI (short-form, long-form, reels, YouTube, TikTok)
- Graphic designers using AI (logos, thumbnails, posters, banners, ads)
- Content creators who need consistent, spec-accurate outputs
- Teams building AI design/video workflows with Claude, ChatGPT, Gemini, Cursor, OpenCode, and other tools

## Use Cases

- YouTube thumbnail design with clear brief + export specs
- Logo design with clean vector deliverables and variants
- Social media post/carousel design with brand consistency
- Short-form video editing (Reels/Shorts/TikTok) with verified duration/format
- Long-form video editing with surgical cuts and caption/subtitle rules
- Brand asset generation without overdesign or random style drift

## SEO Keywords / GitHub Topics

i-video-editing ideo-editing-ai graphic-design-ai 	humbnail-design logo-design i-design-guidelines prompt-engineering creative-ai youtube-thumbnail social-media-design claude-skills cursor-rules i-workflow design-system ideo-production content-creation cyber-arbab

## Reverse Engineering / Attribution

- **Reverse Engineered & Extended by:** CYBER ARBAB
- **Original concept credit:** Andrej Karpathy (behavioral clarity principles, adapted)
- **Original repository credit:** forrestchang / andrej-karpathy-skills
- **Note:** Original credit is preserved; this edition is rebuilt for video editing and graphic design workflows.

## License

MIT


