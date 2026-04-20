# 日志指南 — `log/` 文件夹

Wiki 的操作日志是一个**文件夹**，不是单个文件。每天一个文件，命名为 `log/YYYYMMDD.md`。这保持单个文件小，使每日活动易于扫描，并与 git diff 良好配合。

## 文件命名

- 文件名：`log/YYYYMMDD.md`（例如 `log/20260409.md`）
- 正则表达式：`^\d{8}\.md$`
- `log/` 顶部不允许其他文件。`scripts/lint_wiki.py` 会标记杂散文件。

## 文件格式

```markdown
# 2026-04-09

## [09:15] ingest | google-gemma-4-article
- 来源: raw/articles/google-gemma-4.md
- 涉及: 5 个 wiki 页面
  - summaries/google-gemma-4 (新增)
  - concepts/Gemma.md (更新)
  - entities/Google.md (更新)
  - entities/Gemma 4.md (新增)
  - index.md (更新)

## [14:30] audit | resolved 20260409-143022-a1b2
- 目标: tech/Claude_Code.md
- 变更: 根据 commit abc123 将文件计数从 ~1,900 修正为 ~1,800
- 移动到: audit/resolved/20260409-143022-a1b2.md

## [15:05] lint | 发现 2 个死链接，修复 2 个
- [[Claude Code Architecture]] → 在 2 个文件中修正为 [[tech/claude-code/Claude_Code_Architecture]]
```

规则：
- 每个文件一个 H1，匹配文件名中的 ISO 格式日期（`YYYY-MM-DD`）。
- 每个操作一个 H2，以 `## [HH:MM] <op> | <一行描述>` 开头。
- 时间为本地时间，24 小时制。
- 正文是简短的项目符号列表总结变更。用 wikilinks 链接涉及的文件。

## 日志中允许的操作

| 操作 | 何时出现 | 示例 |
|---|---|---|
| `compile`  | 结构编辑、分拆、合并、索引重建 | `## [10:00] compile \| 将 Claude Code 页面分拆为 7 个子页面` |
| `ingest`   | 新来源添加到 `raw/`，wiki 已更新 | `## [09:15] ingest \| google-gemma-4-article` |
| `query`    | 问题已回答，输出文件已写入 | `## [11:20] query \| rag-vs-llm-wiki-tradeoffs` |
| `promote`  | 输出已提升到 `wiki/concepts/` | `## [11:35] promote \| RAG vs LLM Wiki（来自查询）` |
| `lint`     | 运行 lint 并修复问题 | `## [15:05] lint \| 发现 2 个死链接，修复 2 个` |
| `audit`    | 反馈已应用并移动到 `audit/resolved/` | `## [14:30] audit \| resolved 20260409-143022-a1b2` |
| `split`    | 单个页面分拆到文件夹 | `## [10:00] split \| Claude Code → claude-code/` |
| `scaffold` | 初始 wiki 设置 | `## [08:00] scaffold \| 初始化主题知识库` |

## 快速 grep

```bash
# 一天中的所有操作
cat log/20260409.md

# 跨天的最近活动
grep -rh "^## \[" log/ | sort | tail -20

# 所有审计解析
grep -rh "^## \[.*\] audit" log/

# 特定文件上的活动
grep -rl "Claude_Code" log/
```

## 从单文件 `log.md` 迁移

如果你有现有的 `log.md`（来自 v1 技能），转换它：

1. 解析每个 `## [YYYY-MM-DD] op | description` 标题。
2. 按日期分组条目。
3. 对于每个日期 `D`，创建 `log/D.md`，日期作为 H1，每个操作作为 H2——将 `[YYYY-MM-DD]` 转换为 `[HH:MM]`（如果没有记录时间，使用 `00:00`）。
4. 删除旧的 `log.md`。

这是一次性手动操作；技能不会自动执行。

## 不应放入日志的内容

- **内容**：不要将你写的文章大块复制粘贴到日志中。日志是一个指针，不是日记。
- **长篇理由**：将设计决策和理由放在 `CLAUDE.md` 的"给 LLM 的笔记"中，不要放在日志中。
- **秘密/凭证**：绝不。
- **审计文件正文**：只有审计 ID 和一行摘要。审计文件本身已有完整内容。
