# external-research-handoff

> A Codex Skill that turns a coding-agent blocker into a structured external research prompt.
>
> 一个用于 Codex 的 Skill：当本地 Agent 遇到需要外部确认的问题时，把当前困境整理成 Markdown，让用户拿去问 GPT / Grok / Perplexity / Gemini 等搜索能力更强的平台，再把返回的 Markdown 执行计划贴回 Codex。

## English

### What is this?

`external-research-handoff` is a Codex Skill for situations where a local coding agent should not guess.

Some engineering tasks depend on fresh, version-specific, official, or community-verified information. Examples include SDK support, API behavior, permissions, system capabilities, signing requirements, changelogs, GitHub/GitCode issues, pricing, licensing, or third-party tool comparisons.

When that happens, this skill asks Codex to pause local implementation and create a Markdown research handoff prompt. The user can paste that prompt into a search-capable platform, then paste the returned Markdown plan back into Codex for implementation.

This is not an automatic search tool. It is a low-setup handoff workflow for users who do not want to configure MCP servers, API keys, or built-in web search for their coding agent.

### Core workflow

```text
Codex hits an external-knowledge blocker
        ↓
Codex generates a Markdown research handoff
        ↓
User pastes it into GPT / Grok / Perplexity / Gemini / another search-capable tool
        ↓
The external tool returns Codex-ready Markdown with sources, conclusions, risks, and an execution plan
        ↓
User pastes the result back into Codex
        ↓
Codex compares it with the local repository and continues implementation
```

### Explicit trigger

Use this two-character trigger when you want Codex to stop guessing and externalize the current blocker:

```text
外查
```

Example prompts:

```text
外查
```

```text
这个点外查一下
```

```text
外查，整理成 md
```

When the user says `外查`, Codex should generate the Markdown handoff directly instead of asking whether to generate one.

### When to use

Use this skill when the task depends on information that cannot be safely verified from the local repository, such as:

- SDK/API/framework support
- official documentation or release notes
- system permissions, signing, ACL, profiles, entitlements, or capabilities
- GitHub/GitCode issues and community implementation evidence
- third-party tool comparisons
- licensing, pricing, or security policy
- current best practices that may have changed

### When not to use

Do not use this skill for normal local development tasks such as:

- reading existing source code
- refactoring
- fixing local type errors
- formatting
- writing tests based on local behavior
- running build or test commands
- checking logs that are already available locally

If the answer can be verified locally, Codex should verify it locally.

### Installation

Copy this folder into your Codex skills directory.

User-scoped installation:

```bash
mkdir -p ~/.agents/skills
cp -R external-research-handoff ~/.agents/skills/
```

Project-scoped installation:

```bash
mkdir -p .agents/skills
cp -R external-research-handoff .agents/skills/
```

### Optional AGENTS.md guardrail

For stronger behavior, add the content from:

```text
templates/AGENTS-snippet.md
```

to your project-level `AGENTS.md`.

This gives Codex a fallback rule even when the skill is not automatically selected.

### Repository structure

```text
external-research-handoff/
├── SKILL.md
├── README.md
├── templates/
│   ├── AGENTS-snippet.md
│   └── research-request-template.md
└── examples/
    ├── openharmony-sdk12-permission.md
    └── user-requested-blocker-handoff.md
```

### What the external platform should return

The generated research prompt asks the external platform to return **Codex-ready Markdown**. The user should be able to paste the returned result back into Codex without rewriting it.

It must contain:

- conclusion summary
- source list with links and credibility judgment
- feasibility judgment
- version constraints
- permission, configuration, and environment requirements
- risks
- recommended solution
- Codex-ready instruction section that can be pasted back directly
- Codex execution plan
- validation plan
- fallback plan

### Important rule

External research is input, not truth.

After the user pastes the external result back into Codex, Codex should compare it with the local repository, SDK files, build output, logs, and user-provided constraints before editing code.

### Example use case

A user is working on an OpenHarmony SDK 12 project and needs to confirm whether a system permission requires system signature, ACL configuration, or a specific system capability.

Instead of guessing, the user types:

```text
外查
```

Codex then produces a Markdown prompt that asks a search-capable tool to verify official documentation, SDK behavior, community evidence, risks, and a local execution plan.

---

## 中文

### 这是什么？

`external-research-handoff` 是一个给 Codex 使用的 Skill，用来处理“本地代码 Agent 不应该继续猜”的场景。

有些工程问题依赖外部资料、最新信息、特定版本文档或社区验证经验。例如 SDK 是否支持某个 API、权限是否需要系统签名、是否需要 ACL、系统能力是否存在、官方文档有没有说明、GitHub/GitCode issue 有没有真实案例、第三方工具怎么选、价格/许可证/安全策略是否变化等。

遇到这类问题时，这个 Skill 会让 Codex 暂停直接实现，先生成一份 Markdown 外部检索提示词。用户把它贴给 GPT、Grok、Perplexity、Gemini 或其他搜索能力更强的平台，再把对方返回的 Markdown 计划贴回 Codex，由 Codex 结合本地仓库继续实现。

它不是自动搜索工具，而是一个低配置的“外部检索交接工作流”。适合不想配置 MCP、API Key、联网搜索能力的 Codex 使用场景。

### 核心流程

```text
Codex 遇到外部知识卡点
        ↓
Codex 生成 Markdown 外部检索提示词
        ↓
用户贴给 GPT / Grok / Perplexity / Gemini / 其他搜索平台
        ↓
外部平台返回可直接贴回 Codex 的 Markdown 资料结论、风险和执行计划
        ↓
用户把结果贴回 Codex
        ↓
Codex 对照本地仓库后继续实现
```

### 主动触发词

当你认为 Codex 已经开始猜、绕圈，或者需要把当前困境抛给外部搜索平台确认时，直接输入两个字：

```text
外查
```

示例：

```text
外查
```

```text
这个点外查一下
```

```text
外查，整理成 md
```

当用户说 `外查` 时，Codex 应该直接生成 Markdown 外部检索提示词，不再反问“要不要生成”。

### 适用场景

适合这些问题：

- SDK / API / 框架是否支持
- 官方文档、release note、changelog 核验
- 系统权限、签名、ACL、profile、entitlement、系统能力要求
- GitHub / GitCode issue、社区案例、真实实现经验
- 第三方工具选型
- 许可证、价格、安全策略
- 可能随时间变化的最佳实践

### 不适用场景

不要用于普通本地开发任务，例如：

- 阅读已有源码
- 重构
- 修本地类型错误
- 格式化
- 根据本地行为写测试
- 运行构建或测试命令
- 分析已经在本地拿到的日志

如果问题可以在本地验证，Codex 应该优先在本地验证，而不是外查。

### 安装方式

把这个目录复制到 Codex skills 目录。

用户级安装：

```bash
mkdir -p ~/.agents/skills
cp -R external-research-handoff ~/.agents/skills/
```

项目级安装：

```bash
mkdir -p .agents/skills
cp -R external-research-handoff .agents/skills/
```

### 可选：AGENTS.md 兜底规则

如果希望规则更稳定，可以把下面文件里的内容：

```text
templates/AGENTS-snippet.md
```

加入项目根目录的 `AGENTS.md`。

这样即使 Skill 没有被自动选中，Codex 也有一条兜底规则，遇到外部事实问题时不要硬猜。

### 目录结构

```text
external-research-handoff/
├── SKILL.md
├── README.md
├── templates/
│   ├── AGENTS-snippet.md
│   └── research-request-template.md
└── examples/
    ├── openharmony-sdk12-permission.md
    └── user-requested-blocker-handoff.md
```

### 外部平台需要返回什么？

生成的检索提示词会要求外部平台返回 **可直接贴回 Codex 的 Markdown**。用户不应该再手动改写一遍。

它必须包含：

- 结论摘要
- 资料来源与链接
- 资料可信度判断
- 可行性判断
- 版本限制
- 权限、配置和环境要求
- 风险点
- 推荐方案
- 可直接贴回 Codex 的指令区
- 给 Codex 的执行计划
- 验证方式
- 失败后的降级方案

### 重要原则

外部搜索结果只是研究输入，不是最终真相。

用户把外部平台返回的 Markdown 贴回 Codex 后，Codex 还应该对照本地仓库、SDK 文件、构建输出、运行日志和用户约束，再决定是否修改代码。

### 示例场景

用户正在做 OpenHarmony SDK 12 项目，需要确认某个系统权限是否需要系统签名、ACL 配置或特定 system capability。

用户不想让 Codex 乱猜，于是输入：

```text
外查
```

Codex 会整理出一份 Markdown 检索提示词，让外部搜索平台去核验官方文档、SDK 行为、社区实践、风险和本地执行计划。
