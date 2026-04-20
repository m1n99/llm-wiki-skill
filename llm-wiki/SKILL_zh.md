---
name: llm-wiki
description: >-
  构建和维护 Karpathy 风格的 LLM 知识库——一个自我编译的 Obsidian markdown wiki，
  Agent 从原始资料中提取内容，编译成交叉链接的概念/实体/摘要页面，
  基于语料库回答问题，检测图中死链接/孤立页面/覆盖空白/审计形状，
  并处理来自 Obsidian 或本地 Web 查看器的人类反馈。
  适用于：（1）为任何研究主题搭建新知识库，（2）将文章/论文/PDF/网页
  摄入到 raw/，（3）从现有原始材料编译或重构 wiki 文章，（4）基于 wiki
  回答问题并将持久答案写回，（5）运行 lint 检查死链接/孤立页面/覆盖空白/审计格式，
  （6）处理来自 audit/ 目录的人类反馈并应用修正。
  不适用于：一般笔记记录、日常日记或非 wiki 类型的 Obsidian 使用。
---

# LLM Wiki — Karpathy 知识库模式

> **实验性技能——持续迭代中。**
> 作者：Lewis Liu (lylewis@outlook.com) · 灵感来自 [Karpathy 的 llm-wiki Gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)

## 核心思想

不同于 RAG（每次查询时重新检索原始文档），LLM **编译**原始资料为一个持久的、交叉链接的 wiki。每次 ingest、query、lint 和 audit 都会让 wiki 更加丰富。知识会随时间积累——人类通过结构化反馈渠道参与，而不是让临时修正消失在聊天记录中。

- **你**负责：提供原始材料、提出好问题、把握方向、对 AI 的错误进行反馈。
- **LLM**负责：所有写作、交叉引用、整理归档、处理你的反馈。

Wiki 是一个活的文化产物，具有**五种操作**——`compile`、`ingest`、`query`、`lint`、`audit`。每个会话开始时都要阅读 `CLAUDE.md` 和 `wiki/index.md`。

## 目录结构

```
<wiki-root>/
├── CLAUDE.md          ← 模式：范围、规范、当前文章、空白
├── log/               ← 每日操作日志（每天一个文件）
│   ├── 20260409.md
│   └── 20260410.md
├── audit/             ← 人类反馈收件箱（每条评论一个文件）
│   ├── 20260409-143022-claude-code-size.md
│   └── resolved/      ← 已处理的反馈，带解析备注归档
├── raw/               ← 不可变的原始文档（LLM 只读不写）
│   ├── articles/
│   ├── papers/
│   ├── notes/
│   └── refs/          ← 大型二进制文件的指针文件，存放在 raw/ 外部
├── wiki/              ← LLM 生成的知识（LLM 写，你读）
│   ├── index.md       ← 主目录——每个页面，按类别结构化
│   ├── concepts/      ← 概念/主题页面（超过 1200 字时分拆到子文件夹）
│   ├── entities/      ← 人物、工具、论文、组织
│   └── summaries/     ← 每个源的摘要页面
└── outputs/
    └── queries/       ← 查询答案（将持久性答案提升到 wiki/）
```

`CLAUDE.md` 是**模式文件**——最重要的配置。它告诉 LLM wiki 的范围、命名规范、当前文章列表、开放问题和研究空白。每个会话开始时阅读它。阅读 `references/schema-guide.md` 了解其中应包含的内容。

## 核心原则

四条规则管理以下所有内容。如果以后的指令与其中一条相矛盾，在行动前向用户标记。

### 1. 分而治之

单个概念页面**绝不**应该试图端到端地涵盖一个复杂主题。目标：**每页 400–1200 字**。当一个主题超过这个范围时：

- 创建子文件夹：`wiki/concepts/<topic>/`
- 在 `wiki/concepts/<topic>/index.md` 放置一个简短的索引页面——定义、子页面列表、一行摘要
- 将每个方面放在自己的文件中：`wiki/concepts/<topic>/<aspect>.md`
- 在 `wiki/index.md` 中通过缩进项目符号显示层次结构

真实 wiki 中的示例布局：
```
wiki/tech/claude-code/
├── index.md                         （概述 + 子页面链接）
├── Claude_Code_Architecture.md
├── Claude_Code_Agent_Framework.md
├── Claude_Code_Bridge_System.md
├── Claude_Code_Query_Engine.md
├── Claude_Code_Skills_Plugins.md
├── Claude_Code_State_Management.md
└── Claude_Code_Tool_System.md
```

一个涵盖所有七个方面的巨大文件将无法阅读和链接。七个专注的文件 + 一个索引页面给你导航、选择性阅读、清晰的反向链接和小范围的审计目标。

### 2. 图表用 Mermaid，公式用 KaTeX

- **任何流程图、序列图、层次结构图或状态图**必须用 mermaid 编写——绝不使用 ASCII 艺术。ASCII 框很快就会过时且无法注释。
  ````
  ```mermaid
  flowchart LR
      A[raw/article.md] --> B[summary]
      B --> C[concept page]
      C --> D[index.md]
  ```
  ````
- **任何公式**必须用 KaTeX 编写：内联 `$f(x) = \sum_i w_i x_i$` 或块级 `$$...$$`。

两者都在 Web 查看器中渲染（服务器端 KaTeX，客户端 mermaid），Obsidian 默认设置下也能渲染。

### 3. 原始文件政策

小型基于文本的来源（md、txt、小型 pdf、小型图片）→ 复制到 `raw/<subfolder>/`。

大型二进制文件（视频、模型权重、安装程序、数据集、超过 10 MB 的大型 PDF）→ **不要复制**。取而代之：

- 在 `raw/refs/<slug>.md` 创建一个指针文件，包含：
  ```yaml
  ---
  kind: ref
  external_path: /Volumes/external/models/llama-3-70b/
  size: ~140 GB
  ---
  ```
  后面附上简要描述，说明它是什么以及为什么对这个 wiki 重要。
- Wiki 页面像任何其他来源一样引用 `[[raw/refs/<slug>]]`。

这保持了 wiki 仓库对 git 友好和可移植性。

### 4. Audit 是人类反馈的接口

Wiki 是 AI 写的；它有时会出错。原始资料是人类写的；它们会相互矛盾。`audit/` 目录是人类纠正两者的方式，而不会将修正丢失在聊天历史中。

- 人类通过 Obsidian 插件或 Web 查看器提交反馈。每条反馈是一个 `audit/` 中的文件，包含 YAML 前置数据（锚点、目标、严重性）和一个 markdown 正文。
- AI **必须**定期运行 `audit` 操作——永不静默忽略 `audit/*.md` 文件。
- 当反馈被应用时，文件移动到 `audit/resolved/`，附加上 `# Resolution` 部分，并在 `log/YYYYMMDD.md` 中记录日志。

参见 `references/audit-guide.md` 了解完整的文件格式和处理流程。

---

## 五种操作

Wiki 上的每个操作都是这五种之一。每个操作追加条目到当天的日志文件（`log/YYYYMMDD.md`）。

### 1. `compile`

从现有的 `raw/` 材料（重新）构建 wiki 内容——包括分拆过大页面、合并近似重复项，以及重建 `index.md`。

**何时运行**：大量 ingest 批次之后、现有页面超过 1200 字、`index.md` 不再反映实际情况时，或用户说"清理 wiki"时。

**步骤**：
1. 阅读 `CLAUDE.md`、`wiki/index.md` 和目标子树中的每个文件。
2. 对于每个超过约 1200 字的页面：计划分拆到 `concepts/<topic>/`，包含索引 + 子页面。在写入前向用户确认计划。
3. 对于每对近似重复的页面：提出合并。确认后重写。
4. 重新生成 `wiki/index.md`，确保每个页面只出现一次。
5. 记录日志：`## [HH:MM] compile | <所做的工作——涉及的文件、分拆、合并>`

### 2. `ingest`

添加新来源。**一个来源通常涉及 5–15 个 wiki 页面。**

**步骤**：
1. 将来源保存到正确的子文件夹：
   - 网页文章 → `raw/articles/<slug>.md`
   - 论文 → `raw/papers/<slug>.md`（大型 PDF 的提取文本）
   - 笔记 → `raw/notes/<slug>.md`
   - 大型二进制文件 → `raw/refs/<slug>.md` 指针文件（见原始文件政策）
2. 完整阅读来源。
3. 创建 `wiki/summaries/<slug>.md`（200–400 字——关键要点，不是重写；见 `references/article-guide.md`）。
4. 在 `wiki/concepts/` 创建或更新相关概念页面。遵守分而治之：如果概念页面将超过 1200 字，分拆而不是塞入。
5. 在 `wiki/entities/` 为任何新引用的人物/工具/论文/组织创建或更新实体页面。
6. 更新 `wiki/index.md`，使新页面出现在正确的类别下。
7. 记录日志：`## [HH:MM] ingest | <slug> — <一行描述>（涉及 N 个页面）`

### 3. `query`

基于 wiki 回答问题，**不是**一般知识。

**步骤**：
1. 阅读 `wiki/index.md`。按类别扫描相关页面。
2. 完全阅读已识别的页面；跟随一层 wikilinks。
3. 如果 wiki 没有足够材料，说明情况并建议下一步摄入什么，而不是编造。
4. 综合答案，用 `[[页面名称]]` 引用页面。
5. 保存到 `outputs/queries/<YYYY-MM-DD>-<question-slug>.md`。
6. 如果答案具有持久性（比较、分析或新综合）→ 将清理后的版本提升到 `wiki/concepts/`，添加到 `index.md`。
7. 记录日志：`## [HH:MM] query | <question-slug>`（如果提升，另有一条 `## [HH:MM] promote | ...` 记录）。

### 4. `lint`

健康检查。运行：

```bash
python3 scripts/lint_wiki.py <wiki-root>
```

脚本报告：
- **死 wikilinks** — `[[Target]]` 其中 `Target.md` 不存在
- **孤立页面** — 没有入站 wikilinks 的页面
- **缺失索引条目** — 未在 `wiki/index.md` 中列出的页面
- **频繁链接的缺失页面** — `[[X]]` 被引用 3+ 次但没有页面
- **log/ 格式** — `log/` 中的杂散文件或错误文件名
- **audit/ 格式** — `audit/*.md` 中的格式错误的 YAML 前置数据
- **Audit 目标解析** — 每个开放审计的 `target` 文件必须存在

对于每个问题，提出修复方案，确认用户，然后应用。记录日志：`## [HH:MM] lint | 发现 N 个问题，修复 M 个`。

### 5. `audit`

处理来自 `audit/` 的人类反馈。

**步骤**：
1. 运行 `python3 scripts/audit_review.py <wiki-root> --open` 获取分组列表。
2. 对于每个开放审计，阅读文件。使用 `anchor_before` / `anchor_text` / `anchor_after` 窗口定位目标文件中的确切范围（行号可能已偏移）。
3. 决定操作：
   - **接受**：对目标文件应用修正。
   - **部分接受**：应用有意义的部分，在解析中注明其余部分。
   - **拒绝**：在解析中解释原因——反馈可能基于对范围的误读或矛盾来源。
   - **推迟**：添加到 `CLAUDE.md` 的"开放研究问题"，并留下带评论的审计。
4. 对于已应用的审计，追加 `# Resolution` 部分到审计文件：
   ```markdown
   # Resolution

   2026-04-10 · accepted.
   修正了文件计数（从"~1,900"更正为"~1,800"，依据 commit abc123）。
   Updated: tech/Claude_Code.md 第 47–48 行。
   ```
5. 将文件从 `audit/` 移动到 `audit/resolved/`。文件名不变。
6. 记录每个已解析的审计：
   ```
   ## [HH:MM] audit | resolved 20260409-143022-a1b2 — <一行描述>
   ```
7. 永不删除审计文件。拒绝的审计也进入 `resolved/`，附上拒绝理由作为其解析的一部分——这是有价值的历史。

参见 `references/audit-guide.md` 了解完整的审计文件格式。

---

## 工具

| 工具 | 用途 |
|------|------|
| [Obsidian](https://obsidian.md) | 浏览 wiki 的 IDE；图形视图显示连接 |
| **`plugins/obsidian-audit/`** | Obsidian 插件——选中文本 → 添加反馈 → 写入 `audit/` |
| **`web/`** | 本地 Node.js 服务器——预览带有渲染的 mermaid/math 的 wiki；选择 → 反馈 → `audit/` |
| `scripts/scaffold.py` | 引导新的 wiki 目录树 |
| `scripts/lint_wiki.py` | 七轮健康检查 |
| `scripts/audit_review.py` | 按目标文件分组开放/已解决的审计 |
| [qmd](https://github.com/tobi/qmd) | 可选本地语义搜索（超过 100 页时有用） |

Obsidian 插件和 Web 查看器都以**相同格式**和**相同锚点算法**写入审计文件，因此从任一地方提交的反馈都可以由任一地方解析。

## 启动新的 wiki

```bash
python3 scripts/scaffold.py <wiki-root> "<Topic Title>"
```

创建完整树（包括 `log/<today>.md`、`audit/`、`audit/resolved/`）、基于新模板的空白 `CLAUDE.md`，以及带有推荐类别布局的空白 `wiki/index.md`。

脚手架之后：
1. 填写 `CLAUDE.md`——定义范围、命名规范、初始研究问题。
2. 开始摄入来源。
3. 提问以建立 `outputs/queries/`；提升持久答案。
4. 定期运行 `lint`。
5. 每当新反馈积累时运行 `audit`。

## `wiki/index.md` 格式

LLM 在每次 compile 时重建 `index.md`，在每次 ingest 时触及它。格式：

```markdown
# Index — <Topic>

> 一句话描述 wiki 的范围。

## 🔖 导航
- [[#Concepts]] · [[#Entities]] · [[#Summaries]] · [[#Open Questions]]

## Concepts
### <Category A>
- [[concepts/Foo]] — 一行摘要
- [[concepts/Bar/index|Bar]] — （文件夹分拆）一行摘要
    - [[concepts/Bar/aspect-1]] — ...
    - [[concepts/Bar/aspect-2]] — ...

### <Category B>
- ...

## Entities
- [[entities/Andrej Karpathy]] — AI 研究员，llm-wiki 模式的作者

## Summaries (chronological)
- 2026-04-09 — [[summaries/llm-wiki-gist]] — Karpathy 原始 Gist

## Open Questions
- Q1: ...
```

规则：
- 每个 wiki 页面必须在 `index.md` 中恰好出现一次。`lint` 强制执行此规则。
- 文件夹分拆的概念通过缩进项目符号显示层次结构。
- `index.md` + `CLAUDE.md` 一起是 AI 在会话开始时读取的内容。

## `log/` 格式

详见 `references/log-guide.md`。最低要求：

- 每天一个文件：`log/YYYYMMDD.md`
- H1 = 日期；每个操作的 H2 使用 `## [HH:MM] <op> | <一行描述>`
- Ops：`compile`、`ingest`、`query`、`lint`、`audit`、`promote`、`split`、`scaffold`

快速 grep 历史：`grep -rh "^## \[" log/ | tail -20`。

## 使用场景

- **研究深度探索** — 在数周内阅读关于某个主题的论文/文章；wiki 随你的理解而发展，审计轨迹防止 AI 错误静默积累
- **个人 wiki** — 将日记条目、笔记、想法编译成个人百科全书；对你不同意的任何内容稍后发表评论，AI 纠正它
- **团队知识库** — 由 Slack 讨论、会议笔记、文档等提供内容；团队成员通过 Web 查看器提交修正
- **阅读伴侣** — 在阅读时提交每章内容；最终构建丰富的配套 wiki

## 参考资料

- `references/schema-guide.md` — `CLAUDE.md` 中应包含的内容
- `references/article-guide.md` — 如何写好 wiki 文章（长度、wikilinks、mermaid、数学、分而治之）
- `references/log-guide.md` — `log/` 文件夹规范
- `references/audit-guide.md` — 审计文件格式、锚点策略、处理流程
- `references/tooling-tips.md` — Obsidian 设置、Web Clipper、qmd、插件 + Web 安装
