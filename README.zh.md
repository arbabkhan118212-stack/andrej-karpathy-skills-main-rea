# CYBER ARBAB — Karpathy AI 编码指南（逆向工程扩展版）

> **由 CYBER ARBAB 逆向工程与扩展（Reverse Engineered & Extended by CYBER ARBAB）**  
> **保留原始致谢：** [Andrej Karpathy 的观察](https://x.com/karpathy/status/2015883857489522876) • 原始仓库：[forrestchang/andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills) • [X: @jiayuan_jy](https://x.com/jiayuan_jy)  
> 本版本保留完整原始署名，并扩展了全平台 AI 应用 / IDE / CLI / 模型 / 插件覆盖。

一套通用、高信号的 AI 编码行为准则：**更少猜测、更少臃肿、更少误伤代码、更多可验证结果**。

[English](./README.md) | 简体中文

---

## 这是什么

这个仓库把 4 条高价值的 LLM 编码行为规则打包成可直接接入多种 AI 工作流的格式：

- **项目指令文件**（`CLAUDE.md`、Cursor 规则）
- **Skill / Plugin 清单**（Claude / Muse / 其他插件目录）
- **跨平台 AI 环境**（Web/Desktop 应用、IDE Agent、CLI Agent、本地客户端）

**核心思想：** 不要只让 Agent “去写代码”，而是给它一套强约束规则：先想清楚、保持简单、精准修改、用结果验证。

## 四条规则（核心系统）

| 规则 | 防止什么问题 | 强制什么行为 |
|---|---|---|
| **1. 编码前思考** | 静默假设、隐藏困惑 | 明确假设、权衡方案、先澄清 |
| **2. 简洁优先** | 过度设计、代码膨胀 | 用最小代码解决真实需求 |
| **3. 精准修改** | 顺手重构、误伤无关代码 | 只改任务必须改的部分 |
| **4. 目标驱动执行** | “看起来完成了”但没验证 | 写测试/检查并循环验证 |

---

## 问题来源（为什么需要它）

来自 Andrej Karpathy 的观察：

> "模型会代你做错误假设，然后不假思索地执行。它们不管理自身的困惑，不寻求澄清，不呈现矛盾，不展示权衡，在应该提出异议时也不反驳。"

> "它们真的很喜欢把代码和 API 搞复杂，堆砌抽象概念，不清理死代码……明明 100 行能搞定的事情，非要实现成 1000 行的臃肿架构。"

> "它们有时仍会改动或删除自己理解不足的代码和注释，即使这些内容与任务本身无关。"

## 解决方案（四条原则详解）

### 1）编码前思考
**不要假设。不要隐藏困惑。呈现权衡。**

- 明确说明假设；不确定就先问。
- 存在多种解释时，列出来，不要默默选一个。
- 有更简单方案时要提出异议。
- 困惑时停下来，指出不清楚的点。

### 2）简洁优先
**用最少的代码解决问题。不要过度推测。**

- 不做超出需求的功能。
- 不为一次性代码做抽象。
- 不加未要求的“灵活性/可配置性”。
- 不处理不可能发生的场景。
- 200 行能写成 50 行就重写。

**检验：** 资深工程师会不会觉得过度复杂？如果会，就简化。

### 3）精准修改
**只碰必须碰的。只清理自己造成的混乱。**

- 不“顺手改进”相邻代码/注释/格式。
- 不重构没坏的东西。
- 匹配现有风格。
- 发现无关死代码只提示，不擅自删除。
- 只清理由你改动产生的无用导入/变量/函数。

**检验：** 每一行改动都能追溯到用户请求。

### 4）目标驱动执行
**定义成功标准。循环验证直到达成。**

把模糊指令转成可验证目标：

| 不要这样做... | 转化为... |
|---|---|
| "添加验证" | "为无效输入编写测试，然后让它们通过" |
| "修复 bug" | "编写重现 bug 的测试，然后让它通过" |
| "重构 X" | "确保重构前后测试都能通过" |

多步骤任务使用简短计划：

```text
1. [步骤] → 验证: [检查]
2. [步骤] → 验证: [检查]
3. [步骤] → 验证: [检查]
```

---

## 快速开始（适用于任何 AI 工具）

1. 把 `CLAUDE.md`（或对应工具的规则/技能文件）加载到项目中。
2. 让 Agent 遵循这 4 条规则。
3. 对非琐碎改动要求验证（测试/构建/lint/运行）。

**可直接搭配使用的提示词：**

```text
Follow the Karpathy guidelines: think before coding, keep it simple, make surgical changes, and verify with explicit success criteria.
```

## 安装 / 使用方式

### 选项 A — Claude Code 插件（原始上游）
```text
/plugin marketplace add forrestchang/andrej-karpathy-skills
/plugin install andrej-karpathy-skills@karpathy-skills
```

### 选项 B — 项目文件（通用）
将 `CLAUDE.md` 复制到项目根目录（或追加到现有指令文件）。

### 选项 C — Cursor
本仓库已包含提交好的规则：`.cursor/rules/karpathy-guidelines.mdc`（`alwaysApply: true`）。  
详见 **[CURSOR.md](CURSOR.md)**。

### 选项 D — CYBER ARBAB 本地扩展版（多插件）
使用本仓库中的插件目录/清单（Claude/Muse 以及所有已生成的 AI 插件目录），或直接引用 `skills/karpathy-guidelines/SKILL.md`。

---

## CYBER ARBAB 版本新增内容

- ✅ **保留完整原始署名**（Karpathy + forrestchang）
- ✅ **CYBER ARBAB 逆向工程与扩展封装**
- ✅ **统一平台/插件/模型清单：** [AI-PLUGINS.md](./AI-PLUGINS.md)
- ✅ **多 AI 生态插件目录**（`.MUSE-plugin`、`.CHATGPT-plugin`、`.GEMINI-plugin` 等）
- ✅ **可移植核心文件：** `CLAUDE.md`、`SKILL.md`、Cursor 规则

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

- **diff 更干净**（只有请求相关改动）
- **代码更简单**（第一次就不过度设计）
- **先提问再实现**（不再事后补救）
- **PR 更聚焦**（没有顺手重构）

## 定制

这套规则应与项目特定规则一起使用，例如：

```markdown
## 项目特定指南
- 使用 TypeScript 严格模式
- 所有 API 端点必须有测试
- 遵循 src/utils/errors.ts 中现有的错误处理模式
```

## 权衡说明

本规则偏向**谨慎而非速度**。对于拼写修复、明显的一行修改等琐碎任务，请自行判断。

## 逆向工程 / 署名

- **Reverse Engineered & Extended by:** CYBER ARBAB
- **原始概念致谢：** Andrej Karpathy
- **原始仓库致谢：** forrestchang / andrej-karpathy-skills
- **说明：** 保留原始署名；本版本由 CYBER ARBAB 扩展平台/模型/插件覆盖。

## 许可

MIT
