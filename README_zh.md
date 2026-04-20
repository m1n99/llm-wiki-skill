# llm-wiki

**一个用于构建 Karpathy 风格 LLM 知识库的 OpenClaw / Codex Agent 技能。**

> 实验性技能——会持续迭代。
> 欢迎在 GitHub Issues 中反馈问题。

灵感来自 [Andrej Karpathy 的 llm-wiki Gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) 以及社区在其基础上所做的工作。

## 这是什么

不同于 RAG（每次查询时重新检索原始文档），这个模式让 LLM **编译**原始资料为一个持久的、交叉链接的 Markdown wiki。每次 `compile`、`ingest`、`query`、`lint` 和 `audit` 都会让 wiki 变得更加丰富。知识会随时间积累。

- **你**负责：提供原始材料、提出好问题、把握方向、对 AI 的错误进行反馈。
- **LLM**负责：所有写作、交叉引用、整理归档、处理你的反馈。

该技能附带两个配套工具：

- **`plugins/obsidian-audit/`** — Obsidian 插件：在任意页面选中文本并留下评论，评论会以锚定 markdown 文件的形式写入 `audit/`。
- **`web/`** — 本地 Node.js 预览服务器：渲染带有 mermaid、KaTeX 和 wikilinks 的 wiki，支持从浏览器选择文本并反馈，还显示每个页面的待处理审计。

两个工具共享一个 TypeScript 库（`audit-shared/`），因此从 Obsidian 和 Web 查看器写入的审计文件格式完全一致。

## 安装

```bash
# 将技能复制到 Agent 的 skills 目录
cp -r llm-wiki/ ~/.claude/skills/llm-wiki/
# 或者对于 Codex
cp -r llm-wiki/ ~/.codex/skills/llm-wiki/
```

然后在你的 Agent 配置中引用它，或者直接将 `llm-wiki/SKILL.md` 粘贴到你的 Agent 上下文中。

## 快速开始

```bash
# 1. 初始化一个新的 wiki
python3 llm-wiki/scripts/scaffold.py ~/my-wiki "My Research Topic"

# 2. 添加源材料
cp my-article.md ~/my-wiki/raw/articles/

# 3. 告诉你的 Agent："ingest raw/articles/my-article.md"

# 4. 提问："wiki 里关于 X 是怎么说的？"

# 5. 定期运行 lint
python3 llm-wiki/scripts/lint_wiki.py ~/my-wiki

# 6. 从 Web 查看器或 Obsidian 插件提交评论，然后处理
python3 llm-wiki/scripts/audit_review.py ~/my-wiki --open
# 然后告诉 Agent："audit: process the open comments"
```

## 仓库内容

```
llm-wiki-skill/
├── llm-wiki/                    ← 技能本身
│   ├── SKILL.md                 ← 主技能文件（由 Agent 读取）
│   ├── references/
│   │   ├── schema-guide.md      ← CLAUDE.md 模式模板
│   │   ├── article-guide.md     ← 文章编写指南（分而治之、mermaid、KaTeX）
│   │   ├── log-guide.md         ← log/ 文件夹规范
│   │   ├── audit-guide.md       ← 审计文件格式 + 处理流程
│   │   └── tooling-tips.md      ← Obsidian、qmd、插件 + Web
├── audit-shared/                ← 共享 TypeScript 库
│   └── src/{schema,anchor,id,serialize,index}.ts
├── plugins/obsidian-audit/      ← Obsidian 插件 — 从 vault 提交审计
└── web/                         ← 本地 Node.js 预览 + 反馈服务器
    ├── server/                  ← Express + markdown-it + KaTeX + wikilinks
    └── client/                  ← Vanilla-TS SPA，带 mermaid + 选择弹出框
```

## 运行 Web 查看器

```bash
# 一次性设置（构建 audit-shared、安装依赖、打包 client）
cd audit-shared && npm install && npm run build && cd ..
cd web && npm install && npm run build && cd ..

# 启动服务器
cd web
npm start -- --wiki "/path/to/your/wiki-root" --port 4175
# 打开 http://127.0.0.1:4175
```

## 构建 Obsidian 插件

```bash
cd audit-shared && npm install && npm run build && cd ..
cd plugins/obsidian-audit
npm install
npm run build
npm run link -- "/path/to/your/Obsidian vault"
# 在 Obsidian → 设置 → 社区插件中启用 'LLM Wiki Audit'。
```

## 使用场景

- **研究深度探索** — 在数周内阅读关于某个主题的论文/文章
- **个人 wiki** — Farzapedia 风格：将日记条目编译成个人百科全书
- **团队知识库** — 由 Slack 讨论、会议笔记、文档等提供内容
- **阅读伴侣** — 在阅读书籍时构建丰富的配套 wiki

## 相关项目

- [Karpathy 原始 Gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
- [pedronauck/skills karpathy-kb](https://github.com/pedronauck/skills/tree/main/skills/karpathy-kb) — 完整 Obsidian vault 集成
- [Astro-Han/karpathy-llm-wiki](https://github.com/Astro-Han/karpathy-llm-wiki) — 示例实现
- [qmd](https://github.com/tobi/qmd) — Markdown wiki 的语义搜索

## 许可证

MIT
