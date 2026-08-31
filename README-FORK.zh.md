# README-FORK.zh.md — 本仓库 fork 说明（中文）

> 本文件是 **llm_wiki** 在本系统（ChangeWiki 多版本演化分析）中的本地分支增补说明。
> 上游官方 README（`README.md` / `README_CN.md` / `README_JA.md` / `README_KO.md`）完整保留，未做改动；本文件只记录我们在本地做的差异与接入方式。

## 1. 仓库身份

| 项 | 值 |
|----|-----|
| 上游项目 | [nashsu/llm_wiki](https://github.com/nashsu/llm_wiki)（Karpathy LLM Wiki 桌面实现） |
| 本地形态 | 上游仓库的 **vendor 克隆**（`origin = git@github.com:nashsu/llm_wiki.git`），非 GitHub fork |
| 公开仓库 | [xjtu-enre/llm_wiki](https://github.com/xjtu-enre/llm_wiki)（本地 fork 落地后的公开地址） |
| 当前分支 | `fix/agent-deep-research-write` |
| 许可证 | GPL-3.0（`mcp-server/` 单独 MIT） |

## 2. 本地改动点

当前分支只比上游主干多 **1 个提交**（另含少量未提交的工作区改动）：

| 提交 | 说明 | 文件 |
|------|------|------|
| `6bedd64` fix: agent 工具计划兼容 legacy `action`/`params` 数组格式 | 让 Chat Agent 的工具计划既能解析新版对象格式、也能兼容旧版数组格式，避免深度研究等场景下计划解析失败 | `src-tauri/src/agent/runtime.rs`（+82/−1） |

工作区另有未提交的 `src-tauri/Cargo.toml` 修改（内容未核实，请按需提交或还原）。

其它本地分支（均基于上游 main，不再维护）：`pr-467-ingest-concurrency`、`start-up`、`start-up-multi`、`test-parallel-ingest`。

## 3. 在本系统中的作用

llm_wiki 是 ChangeWiki 多版本演化分析系统的**知识库底座**：

1. **承接演化分析产物**：Java BFF（ChangeWiki_BFF）的 `/migrate` 把版本对比分析结果导入本项目的知识库目录（知识文件 → `wiki/` 页面、其余文件 → `raw/sources/`），`/rebuild-links` 回填 `[[…]]` 图谱边，再经 `/sources/rescan` 重建索引。
2. **对外暴露 HTTP API**：桌面应用常驻运行 `127.0.0.1:19828`（前缀 `/api/v1`），提供 `/health`、`/projects`、`/files`、`/files/content`、`/reviews`、`/search`、`/graph`、`/sources/rescan`、`/chat`（SSE）、`/chat/{sid}/cancel` 等 12 个端点。
3. **被消费面**：统一前端的知识图谱、语义搜索、文件浏览、审查列表、AI 问答五个面板，全部经 ChangeWiki_BFF 代理调用本 API。

## 4. 快速开始（简要）

完整安装说明见上游 [README.md](README.md)（英文）与 [README_CN.md](README_CN.md)（中文）。最简运行：

```bash
npm install
npm run tauri dev        # 打开桌面窗口，同时启动 127.0.0.1:19828 HTTP API
```

- 🔑 **Token**：如开启 API 认证，在应用内 Settings → API + MCP 设置，或设置环境变量 `LLM_WIKI_API_TOKEN`；`/chat` 与 `/pages/embed` 强制校验 token
- 👩‍💻 **项目结构**：每个知识库项目含 `purpose.md`、`schema.md`、`wiki/`（YAML frontmatter + `[[wikilink]]` 页面）、`raw/sources/`（原始资料）、`.llm-wiki/`（应用状态 + LanceDB 向量库）
- 🤖 **MCP server**：`mcp-server/` 目录，`npm run mcp:build` 后即可作为 MCP 客户端配置使用（代理调用本地 API）
- 📦 **Release**：打 `v*` tag 触发 GitHub Actions 构建多平台安装包

---

> 🧭 本仓库是 ChangeWiki 多版本演化分析系统的一部分，系统架构总览见 [ChangeWiki_Backend/README.md](https://github.com/xjtu-enre/ChangeWiki_Backend)。