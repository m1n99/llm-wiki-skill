# CLAUDE.md 模式指南

`CLAUDE.md`（某些工具也读取为 `AGENTS.md`）是 wiki 主题的**模式文档**。它告诉 LLM Agent 范围、规范、当前状态和开放问题——每个会话都应将其与 `wiki/index.md` 一起阅读。

## 为什么它很重要

没有模式，LLM 会创建不一致的页面名称、重叠的文章，并偏离 wiki 的预期范围。有了维护良好的模式，LLM 就成为一个有纪律、一致的 wiki 维护者。

**与 wiki 共同演进**——在每次主要 compile、ingest 批次或结构变更后更新。

## 完整模板

```markdown
# <Topic Title> 知识库

> 模式文档——每个会话开始时与 wiki/index.md 一起阅读。

## 范围

本 wiki 涵盖的内容：
- <涵盖领域的项目符号列表>

本 wiki 故意排除的内容：
- <范围外领域的项目符号列表>

## 操作

本 wiki 遵循 llm-wiki 技能的五种操作：`compile`、`ingest`、`query`、`lint`、`audit`。
每个操作追加条目到 `log/YYYYMMDD.md`。

## 命名规范

### 页面
- **概念页面**（`wiki/concepts/`）：首字母大写的名词短语。例如，"Market Making Strategy"，而非 "market making" 或 "MarketMakingStrategy"。
- **文件夹分拆概念**（`wiki/concepts/<topic>/`）：当一个主题作为单页会超过约 1200 字时使用。包含 `index.md` + 每个方面的单独文件。
- **实体页面**（`wiki/entities/`）：专有名词。例如，"Andrej Karpathy"、"Obsidian"、"Avellaneda-Stoikov Model"。
- **摘要页面**（`wiki/summaries/`）：kebab-case 源 slug。例如，"karpathy-llm-wiki-gist"。

### Wikilinks
- 始终使用 `[[页面标题]]`——精确的页面标题，区分大小写。
- 对于文件夹分拆的页面，链接到索引：`[[concepts/Foo/index|Foo]]`。
- 在每个实体或概念的首次提及处链接。不要在同一篇文章中将同一页面链接超过两次。

### 前置数据
每个 wiki 页面都有 YAML 前置数据：
```yaml
---
title: <页面标题>
type: concept | entity | summary
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: [此页面引用的 raw/ slug 列表]
tags: [相关标签]
---
```

### 图表和公式
- 所有图表都是 **mermaid**。禁止 ASCII 艺术。
- 所有公式都是 **KaTeX**（内联 `$...$` 或块级 `$$...$$`）。

### 原始文件政策
- 小型文本来源 → 复制到 `raw/<subfolder>/`。
- 大型二进制文件 → 在 `raw/refs/<slug>.md` 创建指针文件，包含 `kind: ref` 前置数据和 `external_path` 字段。不要复制二进制文件。

## 当前文章

### 概念
- [[<概念标题>]] — 一行摘要
- [[concepts/<Topic>/index|<Topic>]] — （文件夹分拆）一行摘要
    - [[<Topic>/<aspect-1>]] — ...

### 实体
- [[<实体名称>]] — 一行摘要

### 摘要
- [[summaries/<slug>]] — 源标题（日期）

## 开放研究问题

- <应推动未来 ingest/query 工作的问题>
- <wiki 目前覆盖不好的内容>
- <文章之间注意到的矛盾或空白>

## 研究空白

待摄入的来源：
- [ ] <URL 或论文标题> — 为什么它相关

## 审计待办

每个目标的开放审计数量（运行 `audit_review.py --open` 后填写）：
- <文件> — N 个开放
- ...

## 给 LLM 的笔记

<任何特殊指令：语气、深度级别、语言（中文/英文）、如何处理矛盾等>
```

## 什么使模式变好

**良好的范围定义**防止蔓延。关于"LLM 记忆技术"的 wiki 应该排除"LLM 训练"，尽管它们相关。

**明确的命名规范**防止 wikilinks 损坏。如果你决定概念页面使用首字母大写，执行它——损坏的 wikilink 是一个孤立页面。

**维护的文章列表**让 LLM 知道在创建新页面之前已存在什么。最常见的错误是创建名称略有不同的重复文章。

**开放的研究问题**给 LLM 方向。没有它们，LLM 默认摄入最明显的来源，而错过你真正的问题。

**审计待办**显示人类标记为错误的内容。AI 应在每个会话开始时浏览它，以决定在摄入新材料之前是否运行 `audit` 操作。

## 更新频率

- 每个新概念页面后：在"当前文章"中添加。
- 每个 ingest 批次后：更新"待摄入来源"清单。
- 每次 lint 后：更新"研究空白"。
- 每次 audit 后：刷新"审计待办"数量。
- 每月：审查范围，删除过时研究问题。
