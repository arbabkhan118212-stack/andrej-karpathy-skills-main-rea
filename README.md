# CYBER ARBAB — Karpathy AI Coding Guidelines (Reverse Engineered Edition)

> **Reverse Engineered & Extended by CYBER ARBAB**  
> **Original credit preserved:** [Andrej Karpathy's observations](https://x.com/karpathy/status/2015883857489522876) on LLM coding pitfalls • Original repo: [forrestchang/andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills) • [X: @jiayuan_jy](https://x.com/jiayuan_jy)  
> This edition keeps full original credit and extends the package for broad AI app/IDE/CLI/model/plugin coverage.

A universal, high-signal guideline pack that makes AI coding agents behave better: **less guessing, less bloat, fewer accidental edits, more verified results**.

English | [简体中文](./README.zh.md)

---

## What This Is

This repo packages four battle-tested behavioral rules for LLM coding agents into a format you can drop into almost any AI workflow:

- **Project instruction files** (`CLAUDE.md`, Cursor rules)
- **Skill/plugin manifests** (Claude/Muse/other plugin folders)
- **Cross-platform AI setups** (web apps, desktop apps, IDE agents, CLI agents, local clients)

**Core idea:** Don’t ask an agent to “just code.” Give it rules that force clarity, simplicity, precision, and verification.

## The 4 Rules (The Whole System)

| Rule | What it stops | What it enforces |
|---|---|---|
| **1. Think Before Coding** | Silent assumptions, hidden confusion | Assumptions, tradeoffs, clarifying questions |
| **2. Simplicity First** | Overengineering, bloated abstractions | Smallest code that solves the real request |
| **3. Surgical Changes** | Drive-by refactors, collateral edits | Touch only what the task requires |
| **4. Goal-Driven Execution** | “Looks done” but unverified work | Tests/checks and verifiable success criteria |

---

## The Problems (Why This Exists)

From Andrej Karpathy’s observations:

> "The models make wrong assumptions on your behalf and just run along with them without checking. They don't manage their confusion, don't seek clarifications, don't surface inconsistencies, don't present tradeoffs, don't push back when they should."

> "They really like to overcomplicate code and APIs, bloat abstractions, don't clean up dead code... implement a bloated construction over 1000 lines when 100 would do."

> "They still sometimes change/remove comments and code they don't sufficiently understand as side effects, even if orthogonal to the task."

## The Fix (How This Behaves)

### 1) Think Before Coding
**Don't assume. Don't hide confusion. Surface tradeoffs.**

- State assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them — don’t pick silently.
- Push back when a simpler approach exists.
- Stop when confused. Name what’s unclear.

### 2) Simplicity First
**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No speculative “flexibility/configurability.”
- No impossible-scenario error handling.
- If 200 lines can be 50, rewrite it.

**Test:** Would a senior engineer call this overcomplicated? If yes, simplify.

### 3) Surgical Changes
**Touch only what you must. Clean up only your own mess.**

- Don’t “improve” adjacent code/comments/formatting.
- Don’t refactor what isn’t broken.
- Match existing style.
- Mention unrelated dead code — don’t delete it unless asked.
- Remove only the unused imports/vars/functions **you** created.

**Test:** Every changed line traces directly to the user’s request.

### 4) Goal-Driven Execution
**Define success criteria. Loop until verified.**

Turn vague tasks into verifiable goals:

| Instead of... | Use... |
|---|---|
| "Add validation" | "Write tests for invalid inputs, then make them pass" |
| "Fix the bug" | "Write a test that reproduces it, then make it pass" |
| "Refactor X" | "Ensure tests pass before and after" |

For multi-step work, use a short plan with checks:

```text
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

---

## Quick Start (Any AI Tool)

1. Load `CLAUDE.md` (or your tool’s rules/skills file) into the project.
2. Tell the agent to follow the 4 rules.
3. Require verification for non-trivial changes (tests/build/lint/run).

**Minimal prompt to pair with this skill:**

```text
Follow the Karpathy guidelines: think before coding, keep it simple, make surgical changes, and verify with explicit success criteria.
```

## Install / Use

### Option A — Claude Code Plugin (original upstream)
```text
/plugin marketplace add forrestchang/andrej-karpathy-skills
/plugin install andrej-karpathy-skills@karpathy-skills
```

### Option B — Project file (portable)
Copy `CLAUDE.md` into your project root (or append it to your existing instructions).

### Option C — Cursor
This repo includes a committed rule: `.cursor/rules/karpathy-guidelines.mdc` (`alwaysApply: true`).  
See **[CURSOR.md](CURSOR.md)** for details.

### Option D — This CYBER ARBAB edition (local / multi-plugin)
Use the included plugin folders/manifests in this repo (Claude/Muse and all generated AI plugin folders), or point your tool to `skills/karpathy-guidelines/SKILL.md`.

---

## Included in This Edition (CYBER ARBAB)

- ✅ **Full original credit preserved** (Karpathy + forrestchang)
- ✅ **Reverse-engineered/extended packaging by CYBER ARBAB**
- ✅ **Consolidated AI plugins/platforms/models list:** [AI-PLUGINS.md](./AI-PLUGINS.md)
- ✅ **Plugin manifests for many AI ecosystems** (`.MUSE-plugin`, `.CHATGPT-plugin`, `.GEMINI-plugin`, etc.)
- ✅ **Portable core files:** `CLAUDE.md`, `SKILL.md`, Cursor rule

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

You’ll notice:

- **Fewer surprise diffs** (only requested changes)
- **Less overbuilt code** (simpler first pass)
- **Better questions before coding** (assumptions surfaced early)
- **Cleaner PRs** (no drive-by refactors)

## Customization

These guidelines are meant to merge with project-specific rules. Add your own section, for example:

```markdown
## Project-Specific Guidelines
- Use TypeScript strict mode
- All API endpoints must have tests
- Follow existing error handling patterns in src/utils/errors.ts
```

## Tradeoff

This pack biases toward **caution over speed**. For trivial tasks (typos, obvious one-liners), use judgment.

## Reverse Engineering / Attribution

- **Reverse Engineered & Extended by:** CYBER ARBAB
- **Original concept credit:** Andrej Karpathy (LLM coding observations)
- **Original repository credit:** forrestchang / andrej-karpathy-skills
- **Note:** Original credit is preserved; this edition adds expanded platform/model/plugin coverage and CYBER ARBAB reverse-engineering branding.

## License

MIT
