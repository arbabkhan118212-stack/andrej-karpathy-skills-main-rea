---
name: karpathy-guidelines-cyber-arbab
description: Behavioral guidelines to reduce common LLM coding mistakes. Reverse engineered & extended by CYBER ARBAB. Use when writing, reviewing, or refactoring code to avoid overcomplication, make surgical changes, surface assumptions, and define verifiable success criteria. Compatible across major AI apps, IDEs, CLI agents, and models.
license: MIT
---

# Karpathy Guidelines (CYBER ARBAB Edition)

Behavioral guidelines to reduce common LLM coding mistakes, derived from [Andrej Karpathy's observations](https://x.com/karpathy/status/2015883857489522876) on LLM coding pitfalls.

**Reverse Engineered & Extended by CYBER ARBAB.** Original credit preserved (Andrej Karpathy observations; original repo by forrestchang).

**Tradeoff:** These guidelines bias toward caution over speed. For trivial tasks, use judgment.

## 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:
- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them - don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

## 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

## 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it - don't delete it.

When your changes create orphans:
- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: Every changed line should trace directly to the user's request.

## 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:
```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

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
Reverse Engineered & Extended by CYBER ARBAB. Original credit preserved: Andrej Karpathy (observations) and forrestchang (original repo).
