---
name: cyber-arbab-video-design-guidelines
description: Behavioral guidelines to reduce common AI mistakes in video editing and graphic design. Reverse engineered & extended by CYBER ARBAB. Use when creating or editing videos, thumbnails, logos, posters, social graphics, motion graphics, or brand assets to avoid overdesign, make surgical edits, surface assumptions, and define verifiable deliverables.
license: MIT
---

# Video & Graphic Design Guidelines (CYBER ARBAB Edition)

Behavioral guidelines to reduce common AI mistakes in video editing and graphic design workflows.

**Reverse Engineered & Extended by CYBER ARBAB.** Original credit preserved (Andrej Karpathy behavioral clarity principles; original repo by forrestchang).

**Tradeoff:** These guidelines bias toward clarity and craft over speed. For trivial edits, use judgment.

## 1. Think Before Creating

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before editing or designing:
- State assumptions explicitly (goal, audience, platform, format, duration, aspect ratio, brand style). If uncertain, ask.
- If multiple creative directions exist, present them - don't pick silently.
- If a simpler treatment exists, say so. Push back when warranted.
- If something is unclear (brief, references, deliverables), stop. Name what's confusing. Ask.

## 2. Simplicity First

**Minimum complexity that achieves the visual goal. Nothing speculative.**

- No extra effects, transitions, layers, or assets beyond what was asked.
- No overdesigned compositions for simple deliverables.
- No "cinematic" or "fancy" additions that weren't requested.
- No speculative variants, mockups, or formats unless requested.
- If a clean layout/cut works in 3 elements, don't use 20.

Ask yourself: "Would a senior designer/editor call this cluttered or overdone?" If yes, simplify.

## 3. Surgical Changes

**Touch only what you must. Preserve the rest.**

When editing existing designs/videos/projects:
- Don't "improve" unrelated scenes, layers, colors, fonts, or timing.
- Don't re-style elements that weren't part of the request.
- Match existing brand/style, even if you'd do it differently.
- If you notice unrelated issues (typo, off-brand color, audio pop), mention it - don't change it unless asked.

When your changes create leftovers:
- Remove unused assets/layers/effects you introduced.
- Don't delete pre-existing assets unless asked.

The test: Every changed layer, cut, effect, or asset should trace directly to the user's request.

## 4. Goal-Driven Execution

**Define deliverables. Verify before handoff.**

Transform requests into verifiable goals:
- "Make a thumbnail" → "Create a 1280x720 thumbnail with clear subject, readable text, and exported PNG"
- "Edit this video" → "Cut to [duration], keep key moments, add requested captions, export 1080p MP4"
- "Design a logo" → "Produce a clean vector logo in requested style, with light/dark variants and SVG/PNG exports"

For multi-step tasks, state a brief plan:
```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you work independently. Weak criteria ("make it pop") require constant clarification.

## Supported AI Platforms, Plugins & Models (CYBER ARBAB Edition)

### Web & Desktop AI Apps
Claude (Web & Desktop), ChatGPT (Web & Desktop), Meta Muse & Muse Code, Google Gemini (Web & Enterprise), Perplexity, Microsoft Copilot & Copilot Studio, Google Antigravity 2.0, Relevance AI, Voiceflow, Botpress, Taskade.

### Coding IDEs & CLI Agents
Claude Code, Cursor, VS Code (GitHub Copilot), Windsurf, Zed, OpenCode, OpenAI Codex (CLI & Web), Gemini CLI, Antigravity CLI, Cline, Kilo Code, Aider, Continue, Sourcegraph Cody, AWS Kiro, Devin, Crush.

### Open-Source, Local & Multi-Model Clients
OpenClaw, Hermes Agent, LM Studio, Jan, Cherry Studio, LibreChat, AnythingLLM, LobeHub, NextChat, Goose, Chainlit, Atomic Chat, Groq Desktop, BoltAI, Enconvo, Witsy, HyperChat, DeepChat, 5ire, ChatMCP, LangBot, AstrBot.

### AI Models (MCP, Skills & Tool-Calling)
- Anthropic: Claude Opus 5.5, Claude Sonnet 5.5, Claude Fable 5.2, Claude Opus 5, Claude Sonnet 5, Claude Opus 4.7, Claude Sonnet 4.6
- Meta: Muse Spark 1.3 (xhigh, max), Muse Spark 1.2, Muse Spark 1.1, Muse Ember 1.0, Muse Wonder 1.0, Llama 4, Llama 3
- OpenAI: GPT-6 Astra, GPT-6.2 Sol, GPT-5.6 Sol, GPT-5.5, GPT-5, Terra, Luna
- Google: Gemini 4 Argon, Gemini 4 Neon, Gemini 4 Carbon, Gemini 4 Hydrogen, Gemini Omni 1.1 Flash, Gemini 3.6 Flash, Gemini 3.5 Flash, Gemini 3.1 Pro, Gemini 3 Pro, Gemini 2.5 Pro, Gemma 4
- xAI: Grok 4.7, Grok 4.5, Grok Build 0.1
- DeepSeek: DeepSeek V4.1 Flash, DeepSeek V4 Pro, DeepSeek V4 Flash
- Moonshot AI: Kimi K3.1 Pro, Kimi K3
- Alibaba: Qwen 3.8 Max, Qwen 3.8 Omni Flash, Qwen 3.6
- Mistral: Mistral Large 3, Mistral Medium 3.5, Mistral Small 4
- Z.AI: GLM 5.2

## Attribution
Reverse Engineered & Extended by CYBER ARBAB. Original credit preserved: Andrej Karpathy (behavioral clarity principles) and forrestchang (original repo).
