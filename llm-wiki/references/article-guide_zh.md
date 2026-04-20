# Wiki 文章写作指南

在编译新概念或实体页面之前阅读的高质量 wiki 文章编写指南。

## 长度目标

| 页面类型 | 目标长度 | 备注 |
|-----------|--------------|-------|
| 概念页面 | 400–1200 字 | 紧凑，无填充。**硬性上限：1200。** |
| 文件夹分拆的 `index.md` | 150–400 字 | 定义 + 子页面地图 |
| 文件夹分拆下的子页面 | 400–1200 字 | 涵盖一个方面 |
| 实体页面 | 200–500 字 | 事实性，链接密集 |
| 摘要页面 | 150–400 字 | 要点，不是重写 |

避免填充。400 字的紧凑文章胜过 800 字有填充物的文章。

## 分而治之——何时分拆

如果概念页面**会**超过约 1200 字，不要将其作为单个文件编写。分拆它：

1. 创建 `wiki/concepts/<topic>/`。
2. 编写 `wiki/concepts/<topic>/index.md`：
   ```markdown
   ---
   title: <Topic>
   type: concept
   ...
   ---

   # <Topic>

   <一句话定义。>

   ## 它是什么

   <150–300 字的概述。>

   ## 子页面

   - [[<Topic>/<aspect-1>]] — <一行摘要>
   - [[<Topic>/<aspect-2>]] — <一行摘要>
   - ...

   ## 来源

   - [[summaries/...]]
   ```
3. 将每个 `<aspect-N>.md` 写成一个专注的 400–1200 字页面。
4. 更新 `wiki/index.md`，在文件夹分拆条目下显示带缩进项目符号的层次结构。

页面需要分拆的迹象：
- 字数超过 1000。
- 三个或更多 `##` 顶级部分，每个都有自己的 `###` 子部分。
- 提到多个不同概念但因为没有空间而未展开。
- 你发现自己想用 `[[Page#Section]]` 链接到特定部分——该部分可能值得有自己的页面。

## 概念页面结构

```markdown
---
title: <Title>
type: concept
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: [slug1, slug2]
tags: [tag1, tag2]
---

# <Title>

<一句话定义或核心思想。>

## 它是什么

<清晰地解释概念。假设读者具有技术素养但不熟悉这个特定主题。>

## 它如何工作

<机制、过程或结构。如果是流程、序列、层次结构或状态，使用 mermaid 图表。>

```mermaid
flowchart LR
    A --> B --> C
```

## 关键属性 / 权衡

<项目符号列表或短段落。任何公式使用 KaTeX——内联 `$...$` 或块级 `$$...$$`。>

## 与其他概念的关系

- [[相关概念 A]] — 它们如何关联
- [[相关概念 B]] — 对比或联系

## 开放问题

<wiki 目前还不知道关于这个概念的什么。这推动了未来的 ingest。>

## 来源

- [[summaries/source-slug-1]] — (日期) 一行描述
- [[summaries/source-slug-2]] — (日期) 一行描述
```

## 实体页面结构

```markdown
---
title: <Name>
type: entity
entity_type: person | tool | paper | organization
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: [slug1]
tags: [tag1]
---

# <Name>

<一句话描述。>

## 主要贡献 / 特性

<此实体在此 wiki 主题背景下的知名之处。>

## 相关概念

- [[概念 A]] — 联系

## 来源

- [[summaries/source-slug]]
```

## 摘要页面结构

摘要是单个来源的简洁表示。它们不是重写。

```markdown
---
title: summaries/<slug>
type: summary
source_url: https://...
source_type: article | paper | gist | video | podcast | ref
date: YYYY-MM-DD
ingested: YYYY-MM-DD
tags: [tag1]
---

# <Source Title>

**来源**: [<Author/Org>](<URL>) · <date>

## 关键要点

- <最重要的见解 1>
- <最重要的见解 2>
- <最重要的见解 3>

## 核心论点

<关于主要论点或发现的 2–4 句话。>

## 值得注意的引用

> "<精确引用>" — <归因>

## 引入 / 引用的概念

- [[概念 A]]
- [[实体 B]]
```

## 图表——始终用 mermaid

禁止 ASCII 艺术。任何流程、序列、层次结构或状态图都是 mermaid。示例：

流程：
````markdown
```mermaid
flowchart TB
    source[raw/article.md] --> ingest
    ingest --> summary[wiki/summaries/...]
    ingest --> concept[wiki/concepts/...]
    concept --> index[wiki/index.md]
```
````

序列：
````markdown
```mermaid
sequenceDiagram
    User->>Web: select text + comment
    Web->>Server: POST /api/audit
    Server->>FS: write audit/*.md
    Server-->>User: audit id
```
````

状态：
````markdown
```mermaid
stateDiagram-v2
    [*] --> open
    open --> resolved: audit op
    open --> deferred: add to Open Questions
```
````

## 公式——始终用 KaTeX

内联：`The loss is $\mathcal{L}(\theta) = \sum_i \ell(f_\theta(x_i), y_i)$.`

块级：
```markdown
$$
\mathcal{L}(\theta) = \frac{1}{N}\sum_{i=1}^{N} \ell\bigl(f_\theta(x_i), y_i\bigr) + \lambda \|\theta\|_2^2
$$
```

Web 查看器使用 KaTeX 在服务器端渲染数学。Obsidian 原生渲染。

## Wikilink 规则

1. **在首次提及处链接**每个实体或概念——不要等到"自然的地方"。
2. **每篇文章最多链接两次**——不要过度链接同一页面。
3. **链接存在的概念**——在创建新链接目标之前检查 `wiki/index.md`。
4. **对于文件夹分拆的页面**，用别名链接索引：`[[concepts/Foo/index|Foo]]`。
5. **反向链接审计**——写完新文章后，grep 现有文章中是否有新页面的标题，并添加传入链接。

## 处理来源之间的矛盾

当两个来源相互矛盾时：

1. 明确陈述两个主张。
2. 注明每个主张被哪个来源支持。
3. 添加到文章的"开放问题"部分**以及** wiki 的 `CLAUDE.md` 研究问题。
4. **不要**静默选择其中一个——矛盾是有价值的信号。

示例：
> 来源 A（2024）声称 X。来源 B（2026）声称 Y，这与 A 矛盾。目前尚不清楚这是反映了方法论差异还是某个来源的错误。参见 [[summaries/source-a]] 和 [[summaries/source-b]]。

如果人类后来提交解决矛盾的 `audit` 评论，更新文章并将审计移动到 `audit/resolved/`，并附上解析备注。

## 整合审计反馈

在处理针对你正在编辑的文章的开放审计时：

1. 使用 `anchor_before` / `anchor_text` / `anchor_after` 定位锚点。
2. 以最小编辑应用修正以修复问题。
3. 在前置数据中更新 `updated:` 字段。
4. 在审计文件的 `# Resolution` 部分添加一行说明发生了什么变化。
5. 将审计文件移动到 `audit/resolved/`。
6. 在当天 `log/YYYYMMDD.md` 下记录解析。
