# 工具提示

LLM Wiki 技术栈的实用设置和使用说明。

## Obsidian 设置

### 必要设置

1. **附件文件夹**：设置 → 文件和链接 → "附件文件夹路径" → `raw/assets/`。
2. **新文件位置**：设置 → 文件和链接 → "新笔记的默认位置" → `wiki/concepts/`。
3. **下载附件热键**：设置 → 热键 → 搜索"下载附件" → 绑定到 `Ctrl+Shift+D`。剪贴文章后，按热键下载所有图片到本地。

### 需要安装的插件

- **`plugins/obsidian-audit/`**（本仓库）— 选中文本 → 添加反馈 → 写入 `audit/`。见下文"审计插件"部分。
- **Obsidian Web Clipper**（浏览器扩展）— 将任何网页转换为 Markdown 并保存到你的 vault。配置保存到 `raw/articles/`。
- **Dataview**（可选）— 查询前置数据字段；按标签、日期、来源数量构建动态文章表格。
- **Marp**（可选）— 直接从 Obsidian 将 wiki 内容渲染为幻灯片。

### 图形视图

图形视图（`Ctrl+G`）是查看 wiki 形状的最佳方式：
- 密集中心 = 连接良好的概念页面。
- 孤立节点 = 孤立页面（需要入站链接或移除）。`lint_wiki.py` 会标记这些。
- 集群 = 一个子主题，值得在 `wiki/concepts/` 下进行专门的文件夹分拆。

## 审计插件 — `plugins/obsidian-audit/`

安装到本地 Obsidian vault。工作流程：

1. 构建插件一次：
   ```bash
   cd plugins/obsidian-audit
   npm install
   npm run build
   ```
2. 符号链接（或复制）插件文件夹到你的 vault：
   ```bash
   npm run link -- "/path/to/your/vault"
   ```
3. 在 Obsidian 中，启用社区插件，然后启用"LLM Wiki Audit"。
4. 在插件设置中设置：
   - **Wiki 根** — 相对于 vault 根的路径（通常是 `.`）。
   - **审计目录** — 相对于 wiki 根的路径（默认 `audit`）。
   - **作者** — 你的名字。

命令（如果你愿意，可绑定到热键）：
- **`Audit: Add feedback on selection`** — 打开带有严重性 + 评论的模态 → 写入审计文件。
- **`Audit: List open feedback for current file`** — 显示总结针对当前文件的开放审计的通知。
- **`Audit: Open audit folder`** — 在文件浏览器中显示 `audit/`。

插件使用共享的 `audit-shared` 库，因此它写入的文件与 Web 查看器写入的文件格式完全一致。

## Web 查看器 — `web/`

本地 Node.js 服务器，使用 mermaid、KaTeX 和 wikilinks 渲染 wiki，并允许你从浏览器提交反馈。

```bash
cd web
npm install
npm run build
npm start -- --wiki "/path/wiki-root" --port 4175
```

然后打开 `http://127.0.0.1:4175`。功能：
- 左侧边栏：从 `wiki/index.md` 构建的导航树。
- 主窗格：渲染的 markdown，mermaid 图表在客户端渲染，公式在服务器端渲染。
- 右侧边栏：当前页面的开放审计列表。
- 选择任何文本 → "💬 添加反馈"弹出框出现 → 提交 → 写入审计文件到 `<wiki-root>/audit/`。

服务器仅绑定到 `127.0.0.1`。无认证；仅供个人在本机上使用。

## Obsidian Web Clipper 使用

1. 从 [obsidian.md/clipper](https://obsidian.md/clipper) 安装。
2. 配置模板保存到 `raw/articles/`。
3. 剪贴文章 → 按下载图片热键 → 文件已准备好用于 `ingest`。

对于复杂页面（付费墙、动态内容）：手动复制粘贴主要文本，保存为 `raw/articles/<slug>.md`。

## qmd（可选，用于大型 wiki）

[qmd](https://github.com/tobi/qmd) 是 Markdown 文件的本地语义搜索引擎，结合 BM25 + 向量混合搜索。当 wiki 增长到超过约 100 页且 `wiki/index.md` 扫描变慢时很有用。

```bash
pip install qmd
qmd collection add wiki/ --name my-wiki
qmd embed
qmd query "what are the tradeoffs of RAG vs wiki" --collection my-wiki
```

qmd 也有 MCP 服务器，因此 LLM 可以将其作为原生工具使用。

## Marp — 从 wiki 内容生成幻灯片

```markdown
---
marp: true
theme: default
---

# Slide title

Content here

---

# Next slide
```

在 Obsidian 中安装 Marp 插件以直接预览/导出。

## 生成图表

对于定量分析，要求 LLM 生成 matplotlib 脚本并保存到 `outputs/charts/`：

```python
# outputs/charts/my-analysis.py
import matplotlib.pyplot as plt
# ... chart code ...
plt.savefig('outputs/charts/my-analysis.png')
```

在 wiki 文章中嵌入：`![[my-analysis.png]]`。

## Git 工作流程

wiki 是一个 git 仓库。好处：
- 每篇文章都有版本历史。
- 用于实验性研究方向的分支。
- 审计文件被跟踪，因此"谁建议了这个以及何时"是一流的。

```bash
git add .
git commit -m "ingest: 3 papers on attention mechanisms"
git push
```

将大文件（PDF >10 MB、全分辨率原始图片、视频、模型权重）放在 `.gitignore` 中。使用原始文件策略：`raw/refs/` 中的指针文件，而不是副本。

## 交互式 HTML 输出

对于复杂分析，LLM 可以生成带有 JavaScript 的交互式 HTML 并保存到 `outputs/`。这些可以在浏览器中打开或使用 HTML 插件嵌入到 Obsidian 中。
