# CYBER ARBAB — AI 视频与平面设计指南（逆向工程扩展版）

> **由 CYBER ARBAB 逆向工程与扩展（Reverse Engineered & Extended by CYBER ARBAB）**  
> **保留原始致谢：** Andrej Karpathy 行为清晰原则（改编） • 原始仓库：[forrestchang/andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills) • [X: @jiayuan_jy](https://x.com/jiayuan_jy)  
> 本版本保留原始署名，并重构为 **视频剪辑、平面设计、Logo、缩略图、社媒视觉与视频制作** 工作流。

一套通用、高信号的 AI 创意工作准则：**更少猜测、更少堆砌、更少误改、更多可交付成果**。

[English](./README.md) | 简体中文

---

## 这是什么

这个仓库把 4 条实用行为规则打包成可跨 AI 工具使用的格式：

- **项目指令文件**（`CLAUDE.md`、Cursor 规则）
- **Skill / Plugin 清单**（Claude / Muse / 其他插件目录）
- **跨平台 AI 环境**（Web/Desktop 应用、IDE Agent、CLI Agent、本地客户端）

**适用于：** 视频剪辑、缩略图设计、Logo 设计、品牌视觉、动态图形、内容创作。

## 四条规则

| 规则 | 防止什么问题 | 强制什么行为 |
|---|---|---|
| **1. 创作前先想清楚** | 需求误解、风格乱猜 | 明确 brief、假设、方案与权衡 |
| **2. 简洁优先** | 过度设计、特效堆砌、画面杂乱 | 干净构图、有效编辑 |
| **3. 精准修改** | 误改无关图层/镜头 | 只改要求部分，保留其余 |
| **4. 目标驱动执行** | “好看但不可用” | 按可验证交付标准输出（尺寸/时长/格式/导出） |

---

## 解决的问题

AI 创意助手常见问题：
- 不问就假设平台、受众、风格
- 滥用特效、字体、图层，导致画面臃肿
- 修改了未被要求的镜头/图层/元素
- 输出不符合规格（尺寸、时长、格式、可读性不对）

## 解决方案（四条原则）

### 1）创作前先想清楚
**不要假设。不要隐藏困惑。呈现权衡。**

- 先确认目标、受众、平台、格式、比例、时长、品牌风格。
- brief 不清楚时给出选项，不要默默猜。
- 能更简洁就提出更简洁方案。
- 关键信息缺失时先问清楚。

### 2）简洁优先
**用最少复杂度达成视觉目标。不要过度推测。**

- 不加没要求的特效、转场、图层、素材。
- 不做杂乱构图。
- 不加“电影感”花活（除非要求）。
- 不擅自做多版本/多尺寸（除非要求）。

**检验：** 资深设计师/剪辑师会不会觉得过度？会就简化。

### 3）精准修改
**只改必须改的。保留其余。**

- 不改无关镜头、图层、颜色、字体、节奏。
- 不重做未被要求的部分。
- 保持现有品牌/风格一致。
- 发现无关问题可指出，但不要擅自修改。
- 只清理你自己引入的无用素材/效果。

**检验：** 每一处改动都能对应到用户请求。

### 4）目标驱动执行
**先定义交付物，再验证后交付。**

把模糊需求转成可验证目标：

| 不要这样做... | 转化为... |
|---|---|
| "做个缩略图" | "制作 1280x720 缩略图，主体清晰、文字可读，导出 PNG" |
| "剪一下视频" | "剪到 45 秒，保留关键片段，加字幕，导出 1080p MP4 H.264" |
| "设计个 Logo" | "交付简洁矢量 Logo + 深浅色版本 + SVG/PNG" |
| "做得更炸一点" | "在保持品牌一致的前提下提升对比度与可读性" |

多步骤任务：

```text
1. [步骤] → 验证: [检查]
2. [步骤] → 验证: [检查]
3. [步骤] → 验证: [检查]
```

---

## 快速开始（适用于任何 AI 工具）

1. 加载 `CLAUDE.md`（或工具对应的规则/技能文件）。
2. 让 AI 遵循这 4 条规则。
3. 交付前要求检查（尺寸、时长、格式、可读性、品牌一致性、导出规格）。

**可直接使用的提示词：**

```text
Follow the CYBER ARBAB video/design guidelines: think before creating, keep it simple, make surgical changes, and verify deliverables before handoff.
```

## 使用 / 安装

### 选项 A — 项目文件（通用）
把 `CLAUDE.md` 复制到项目/工作区指令中。

### 选项 B — Cursor
本仓库已包含规则：`.cursor/rules/karpathy-guidelines.mdc`（`alwaysApply: true`）。详见 **[CURSOR.md](CURSOR.md)**。

### 选项 C — Skill / Plugin 系统
使用 `skills/karpathy-guidelines/SKILL.md` 或对应平台插件目录。

### 选项 D — 原始上游参考
原始上游（编程向）：[forrestchang/andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills)

---

## CYBER ARBAB 版本内容

- ✅ 重构为 **视频剪辑 + 平面设计** 工作流
- ✅ 覆盖 **Logo、缩略图、海报、社媒图、短视频/长视频剪辑**
- ✅ 保留完整原始署名
- ✅ 统一平台/模型清单：[AI-PLUGINS.md](./AI-PLUGINS.md)
- ✅ 多平台插件目录（`.MUSE-plugin`、`.CHATGPT-plugin`、`.GEMINI-plugin` 等）

## 支持的 AI 平台 / 插件 / 模型

完整汇总列表：**[AI-PLUGINS.md](./AI-PLUGINS.md)**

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

## 如何判断它在起作用

- 因 brief 误解导致的返工更少
- 画面更干净、信息更清晰
- 不会乱改无关镜头/图层
- 导出规格一次到位

## 定制

```markdown
## 项目特定设计规则
- 品牌色：#0F172A, #22C55E
- 字体：Inter（正文/UI），Montserrat（标题）
- 缩略图：1280x720，安全边距 80px
- 视频导出：1080p MP4 (H.264), 30fps, -14 LUFS
```

## 权衡说明

本规则偏向**清晰与质量优先于速度**。琐碎修改请自行判断。

## 逆向工程 / 署名

- **Reverse Engineered & Extended by:** CYBER ARBAB
- **原始概念致谢：** Andrej Karpathy（行为清晰原则，改编）
- **原始仓库致谢：** forrestchang / andrej-karpathy-skills
- **说明：** 保留原始署名；本版本重构为视频剪辑与平面设计工作流。

## 许可

MIT
