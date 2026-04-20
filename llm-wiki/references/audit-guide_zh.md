# 审计指南 — 人类对 wiki 内容的反馈

`audit/` 目录是人类反馈的接口。每个反馈一个文件，YAML 前置数据 + markdown 正文。反馈由 Obsidian 插件或 Web 查看器生成，**在 `audit` 操作期间由 AI 消费**。

## 为什么存在

AI 写的内容有时会出错。原始来源相互矛盾。聊天中的反馈在对话结束时就会消失。审计目录给修正一个持久的、基于位置的归宿，每个工具（Obsidian 插件、Web 查看器、AI、lint 脚本）都能理解。

## 目录布局

```
<wiki-root>/audit/
├── 20260409-143022-claude-code-size.md    ← 开放反馈
├── 20260409-150110-rag-definition.md      ← 开放反馈
└── resolved/
    ├── 20260408-110505-typo-gemma.md      ← 已处理，带解析
    └── 20260407-180012-rejected-scope.md  ← 已拒绝，带理由
```

- `audit/*.md` — 开放反馈，尚未处理。
- `audit/resolved/*.md` — 已处理的反馈。永不删除任何内容；拒绝保留其理由。

## 文件格式

文件名：`YYYYMMDD-HHMMSS-<短slug>.md`。前缀是创建时间戳（本地时间）；slug 是从选定文本或评论派生的人类可读提示。

```markdown
---
id: 20260409-143022-a1b2
target: tech/Claude_Code.md
target_lines: [45, 52]
anchor_before: "## 技术概览\n\n| 维度 | 详情 |\n|------|------|\n"
anchor_text: "| **规模** | ~1,900 个文件，512,000+ 行代码 |"
anchor_after: "\n| **语言** | TypeScript（strict 模式） |"
severity: warn
author: lewis
source: obsidian-plugin
created: 2026-04-09T14:30:22+08:00
status: open
---

# Comment

实际应该是 ~1,800 个文件，参考 2026-03-31 commit abc123 的 tree。
`find . -type f | wc -l` 当时是 1817。这个数字直接影响下面几个估算。

# Resolution

<!-- 在审计被处理并移动到 resolved/ 时填写 -->
```

### 前置数据字段

| 字段 | 类型 | 必需 | 备注 |
|---|---|---|---|
| `id` | string | 是 | 唯一 ID：`YYYYMMDD-HHMMSS-<4hex>`。必须与文件名前缀匹配。 |
| `target` | string | 是 | 相对于 wiki 根的路径。必须是存在的文件（lint 检查）。 |
| `target_lines` | `[int, int]` | 是 | 写时的最佳努力 1-indexed 包含行范围。可能偏移。 |
| `anchor_before` | string | 是 | 选定内容前最多约 80 个字符。逐字保留换行符。 |
| `anchor_text` | string | 是 | 精确选定的文本。逐字。 |
| `anchor_after` | string | 是 | 选定内容后最多约 80 个字符。逐字。 |
| `severity` | enum | 是 | `info`、`suggest`、`warn`、`error` 之一。 |
| `author` | string | 是 | 自由文本。Obsidian 插件默认为 OS 用户名；Web 查看器有配置。 |
| `source` | enum | 是 | `obsidian-plugin`、`web-viewer`、`manual` 之一。 |
| `created` | ISO 8601 | 是 | 带时区的时间戳。 |
| `status` | enum | 是 | `audit/` 中的文件为 `open`，`audit/resolved/` 中的为 `resolved`。 |

### 严重性语义

- **info** — "值得关注但没有错"。示例：额外上下文、替代措辞。
- **suggest** — "考虑这个"。示例：改写、重组织。
- **warn** — "看起来有问题"。示例：过时数字、歧义句子。
- **error** — "这是错的"。示例：事实错误、损坏链接、错误归因。

AI 应首先处理 `error` 和 `warn`，然后 `suggest`，然后 `info`。

## 锚点策略

仅行号是脆弱的——文件中任何早期编辑都会使其失效。因此每个审计文件都带有基于文本的**锚点窗口**以及行号。

写入时（Obsidian 插件 / Web 查看器）：
1. 从选择范围捕获 `target_lines`。
2. 提取 `anchor_text` = 精确选定的字符。
3. 提取 `anchor_before` = 选定开始前最多 80 个字符（钳制到文件开头）。
4. 提取 `anchor_after` = 选定结束后最多 80 个字符（钳制到文件结尾）。

读取时（AI 在 `audit` 期间、audit_review.py、两个工具）：
1. 尝试 `target_lines`——检查该行范围内的文本是否包含 `anchor_text`。
2. 如果没有，在整个文件中搜索 `anchor_text`。如果正好一个匹配，使用它。
3. 如果多个匹配，使用 `anchor_before + anchor_text + anchor_after` 作为组合搜索键。
4. 如果仍然没有匹配，锚点是**陈旧的**——在 `audit` 操作期间向用户标记。不要静默丢弃；询问是重新锚定、拒绝还是归档。

此算法位于 `audit-shared/src/anchor.ts`，是所有工具的单一真相来源。

## 处理流程（`audit` 操作）

参见 `SKILL.md` → "五种操作" → `audit` 获取规范版本。简而言之：

1. `python3 scripts/audit_review.py <wiki-root> --open` → 获取分组列表。
2. 对于每个开放审计：
   - 阅读文件，使用锚点定位目标中的范围。
   - 决定：接受 / 部分 / 拒绝 / 推迟。
   - 在目标文件中应用最小编辑以修复问题。
   - 追加 `# Resolution` 部分到审计文件。
   - 将前置数据中的 `status: open` → `status: resolved`。
   - 将文件移动到 `audit/resolved/`。
   - 追加 `## [HH:MM] audit | resolved <id> — <一行摘要>` 条目到 `log/YYYYMMDD.md`。
3. 如果审计被推迟（例如，无法解决的矛盾），将文件留在 `audit/` 中，并将问题添加到 `CLAUDE.md` 的"开放研究问题"，并引用审计 ID。

## 解析部分格式

```markdown
# Resolution

2026-04-10 · accepted.
修正了文件计数（从"~1,900"更正为"~1,800"，依据 commit abc123）。
更新: tech/Claude_Code.md 第 47–48 行。
日志: [[log/20260410#1430 audit]]
```

字段：
- 日期 · 决定（`accepted`、`partial`、`rejected`、`deferred`）。
- 1–3 句关于你做了什么以及为什么。
- 涉及哪些文件（对于非平凡编辑）。
- 日志条目指针。

对于 `rejected` 审计：解释**为什么**——最常见的是"超出 CLAUDE.md 范围"或"与更权威的来源 X 矛盾"。拒绝的审计仍然移动到 `resolved/`，这样它们不会被再次处理，但如果范围发生变化，它们仍然可见。

## 工具

- **`scripts/lint_wiki.py`** 验证审计文件格式并确保每个 `target` 文件存在。
- **`scripts/audit_review.py`** 列出和分组审计。
- **`plugins/obsidian-audit/`** 在 Obsidian 中从选中文本写入审计文件。
- **`web/`** 在本地 Web 查看器中从选中文本写入审计文件。
- **`audit-shared/`** — TypeScript 库，实现插件和 Web 服务器使用的模式、锚点算法、ID 生成器和 YAML（反）序列化。
