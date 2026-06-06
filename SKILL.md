---
name: external-research-handoff
description: Use when a coding agent needs external, current, version-specific, official, or niche research before safely changing code. Also use immediately when the user says “外查”. This skill generates a Markdown research handoff prompt for the user to paste into a stronger search-capable platform such as GPT, Grok, Perplexity, Gemini, or another web-enabled assistant, then treats the returned Markdown plan as research input for local implementation.
---

# External Research Handoff

## Core idea

When the coding task depends on external facts that may be current, version-specific, platform-specific, or poorly documented, do not guess and do not start coding from stale assumptions.

Instead, produce a Markdown research handoff prompt. The user can paste that prompt into a search-capable platform such as GPT, Grok, Perplexity, Gemini, or another web-enabled assistant. The search-capable platform must return Markdown containing sources, conclusions, risks, and a concrete execution plan for the coding agent. The returned Markdown must be **Codex-ready**: the user should be able to paste it back into Codex as an implementation instruction without rewriting it.

This skill is a bridge between:

- a local coding agent that can inspect and modify the repository, and
- a stronger external search/research platform that can verify current facts.

## Manual trigger word

The short manual trigger word is:

```text
外查
```

When the user says “外查”, treat it as an explicit request to externalize the current blocker.

Do not ask whether to generate a handoff prompt. Generate it directly.

The user may say it alone or inside a longer sentence, for example:

```text
外查
```

```text
这个点外查一下
```

```text
把当前问题外查
```

```text
外查，整理成 md
```

## Automatic trigger conditions

Use this skill when at least one of these is true:

- The task depends on recently changed information.
- The answer requires official documentation lookup.
- The task requires SDK, API, framework, dependency, or platform capability verification.
- The task may require permissions, signing, system privileges, ACL, manifest configuration, entitlements, certificates, profiles, or deployment constraints.
- The task depends on GitHub, GitCode, issue tracker, changelog, release note, community post, example repository, or third-party implementation evidence.
- The repository does not contain enough information to choose a safe implementation path.
- The agent is about to assume that a method, API, permission, package, or command exists.
- The task involves product/tool comparison, pricing, licensing, security policy, or ecosystem choice.
- The user explicitly asks to research competitors, official support, community practice, or latest best practice.

## Do not trigger when

Do not use this skill when:

- The task can be solved by reading the local repository.
- The user has already provided the needed documentation or research result.
- The task is purely a local refactor, local bug fix, formatting change, type fix, or test update.
- The task can be verified with local commands, build output, grep, static analysis, tests, or logs.
- The user explicitly says not to use external research.
- The external fact is irrelevant to the implementation decision.

## Required behavior before coding

### If the skill is triggered by agent judgment

When the agent decides external research is needed:

1. State briefly why external research is needed.
2. Ask the user whether to generate a Markdown handoff prompt.
3. Do not implement code before the user either provides research results or explicitly tells you to proceed without external research.
4. If the user agrees, generate a complete Markdown prompt using the template below.
5. Tell the user to paste the returned Markdown result back into the agent.
6. The handoff prompt must explicitly require a **Codex-ready instruction Markdown** section that can be pasted back into Codex directly.
7. Treat the returned external result as research input, not final truth.
8. Compare the returned plan against the local repository before editing files.
9. Prefer official documentation and verified examples over general advice.
10. If the research result is vague or contradictory, summarize the conflict and propose a conservative local proof of concept.

Use this wording or a close variant:

```text
这个问题依赖外部检索/最新资料，我不应该直接猜。要不要我先整理一份 Markdown 检索提示词？你可以把它贴给 GPT、Grok、Perplexity、Gemini 或其他搜索能力更强的平台，让它们按 Markdown 返回资料结论和给 Codex 的执行计划。
```

### If the skill is triggered by the user saying “外查”

When the user says “外查”:

1. Do not ask whether to generate the handoff. Generate it directly.
2. Summarize the current blocker in plain language.
3. Separate local facts from unverified assumptions.
4. Include what has already been tried or checked.
5. Include the exact external questions that need confirmation.
6. Output a complete Markdown prompt that the user can paste into a search-capable platform.
7. Require the external platform to return Markdown.
8. Require the external platform to return a concrete execution plan for Codex.

## Markdown handoff prompt template

When generating the handoff, output a Markdown prompt in this structure.

```md
# 外部检索任务：{任务标题}

## 背景

我正在使用 Codex 处理一个代码/工程任务，但当前问题依赖外部资料、官方文档、社区实践或最新信息。请你进行联网搜索和资料核验，并把结果整理成可直接交给 Codex 执行的 Markdown 计划。

## 当前困境

{用一段话说明 Codex 当前卡在哪里，为什么不能继续猜。}

## 本地已确认事实

- {本地已确认事实1}
- {本地已确认事实2}
- {本地已确认事实3}

## 尚未确认的外部事实

- {未确认事实1}
- {未确认事实2}
- {未确认事实3}

## 当前项目/环境

- 项目类型：{项目类型}
- 技术栈：{技术栈}
- 运行环境：{运行环境}
- SDK / 框架版本：{版本信息}
- 目标平台：{目标平台}
- 当前目标：{用户目标}
- 已知限制：{限制条件}
- 当前不确定点：{不确定点}
- 相关文件/目录：{已知文件路径，未知则写“待 Codex 本地确认”}
- 已知日志/错误：{日志或错误信息，未知则写“暂无”}

## 已尝试或已排除的方案

- {已尝试方案1：结果}
- {已尝试方案2：结果}
- {已排除方案：原因}

## 需要你搜索和确认的问题

请重点确认以下问题：

1. {问题1}
2. {问题2}
3. {问题3}

## 搜索要求

请优先使用以下资料来源：

1. 官方文档
2. 官方仓库、GitHub、GitCode、issue、discussion、changelog、release note
3. SDK/API 文档
4. 权限、配置、平台能力、签名、证书、系统能力相关说明
5. 可信社区实践文章
6. 示例项目或真实可运行代码

请明确区分：

- 官方明确支持
- 官方明确不支持
- 官方未明确支持但社区有人实践
- 理论可行但缺少验证
- 明确不可行
- 信息不足，无法判断

## 输出格式要求

请严格用 Markdown 返回，结构如下：

# 结论摘要

用 5 到 10 条 bullet 总结最终结论。

# 资料依据

列出你找到的关键资料。每条包含：

- 标题
- 链接
- 来源类型：官方文档 / 官方仓库 / issue / 社区文章 / 示例项目 / 其他
- 相关性说明
- 可信度判断

# 关键判断

## 1. 是否可行

说明可行、不可行、部分可行，或需要进一步验证。

## 2. 版本限制

说明和 SDK、框架、系统版本、依赖版本相关的限制。

## 3. 权限 / 配置 / 环境要求

说明需要哪些权限、配置、签名、系统能力、依赖或运行条件。

## 4. 风险点

列出实现风险、兼容性风险、维护风险和验证风险。

## 5. 推荐方案

给出最推荐的方案，并说明为什么不是其他方案。

# 给 Codex 的执行计划

请把下面部分写成 Codex 可以直接执行的工程计划。

## Step 1：先检查什么

列出 Codex 应该先在本地项目中检查的文件、配置、命令或代码位置。

## Step 2：需要修改哪些文件

列出可能需要修改或新增的文件路径，并说明每个文件的修改目的。

## Step 3：具体实现步骤

按顺序写出可执行步骤，不要只写原则。

## Step 4：验证方式

给出本地验证命令、日志检查方式、运行现象、失败判断标准。

## Step 5：失败后的降级方案

如果主方案失败，给出备选方案和取舍。

# 给 Codex 的注意事项

请列出 Codex 在实现时必须避免的错误，例如：

- 不要误用旧版本 API
- 不要混淆相似平台或相似框架
- 不要把理论支持当成已验证支持
- 不要在没有权限依据时直接写死配置
- 不要跳过日志和运行时验证

# 最终建议

请用一小段话说明：Codex 应该继续实现、先做 PoC、还是应该停止当前方案。
```

## Handoff quality rules

The handoff prompt must be specific to the user's task.

Include all known facts that can improve research quality:

- platform and version
- SDK/API version
- framework version
- package names
- command output
- exact error messages
- file paths
- logs
- attempted approaches
- constraints already confirmed by the user
- what must not be confused with what

Do not output a generic prompt if the user already gave concrete context.

If key information is missing, use explicit placeholders instead of blocking the workflow. For example:

```text
- SDK 版本：未知，请外部搜索时分别说明不同版本差异
```

## After the user returns the external research result

When the user pastes the returned Markdown result:

1. Read it fully.
2. Extract the concrete implementation plan.
3. Identify which statements are backed by official sources, community sources, or speculation.
4. Compare the plan against the local repository before editing code.
5. Summarize the planned local changes before applying them.
6. Implement only the parts that are supported by both the research result and local repository evidence.
7. Run available local validation commands.
8. Report what changed, what was verified, and what remains uncertain.

## Conflict handling

If official docs and community practice conflict:

- Prefer official docs for platform limits and permission requirements.
- Use community practice as implementation hints only.
- If community practice contradicts official docs, propose a small PoC rather than a full implementation.

If the external platform returns vague advice:

- Ask the user whether to request a more precise result, or
- proceed only with a conservative local inspection/PoC.

## Safety and trust rules

Do not blindly trust external search output.

Do not treat generated research as proof unless it includes credible links, version constraints, and concrete evidence.

Do not install unknown packages or run untrusted scripts just because an external result suggests them.

Do not copy code from random sources without checking license, compatibility, and project fit.
