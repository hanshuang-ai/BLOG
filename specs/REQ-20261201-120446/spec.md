# Feature Specification: 新增 Java 说明文档并作为博客文章发布（置于首位）

**Feature Branch**: `main`（目标仓库 `hanshuang-ai/BLOG`）

**Created**: 2026-12-01

**Status**: Settled

**Input**: User description: "在这个项目中添加一个java的说明文档作为博客内容发布（需要放置在首位），代码的时候使用gh-proxy.com这个镜像站，这样快"

## User Scenarios & Testing *(mandatory)*

### User Story 1 - 在博客文章列表首位看到一篇 Java 说明文章 (Priority: P1)

访问者打开博客时，文章列表首位出现一篇 Java 说明文档，点开后可以阅读该 Java 说明内容。

**Why this priority**: 本需求唯一内容。

**Independent Test**: 打开博客文章列表，检查首位文章是否为 Java 说明文档。

**Acceptance Scenarios**:

1. **Given** 变更已生效，**When** 打开博客文章列表，**Then** 列表**首位**是一篇 Java 说明文档文章。
2. **Given** 已打开该文章，**When** 阅读其正文，**Then** 内容是 Java 相关的说明/笔记。

### Edge Cases

- 范围边界：本需求只**新增这一篇文章**；不改动站点配置、主题与既有文章。
- 需求里「代码的时候使用 gh-proxy.com 这个镜像站」是**拉取代码的方式**说明（克隆更快），**不属于产品需求**，故不写入功能要求。
- 「位于首位」的可达性需实测：仓库**既有置顶写法**是 front-matter 的 `top: true`（`source/_posts/claude-code解析.md`、`source/_posts/大模型合集.md` 在用），主题 `themes/anzhiyu/layout/includes/mixins/post-ui.pug:28` 依 `article.top || article.sticky > 0` 渲染**置顶角标**；但**「显示角标」是否等于「排到第一位」尚未验证**（排序逻辑未见）。实现前请先本地生成确认。

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: 系统 MUST 新增一篇 **Java 说明文档**，并以**博客文章**形式发布：`source/_posts/` 下的 markdown 文章，front-matter 沿用仓库既有格式（至少含 `title`、`date`、`tags`、`categories`）。
- **FR-002**: 系统 MUST 使该文章位于**博客文章列表首位**。

### Key Entities *(include if feature involves data)*

无新增实体。

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 新增的 Java 说明文章出现在博客文章列表**首位**。
- **SC-002**: 站点其它文章与配置未被改动。

## Assumptions

- 「java 的说明文档」＝**通用 Java 说明/技术笔记**：本仓库是纯前端 Hexo 博客，**没有 Java 代码**，无法写"本项目 Java 模块说明"。
- 「位于首位」的具体实现方式（最新日期 / `top: true` 置顶等）由开发决定；本 spec 只约定可验收的结果。
- 本 spec 依据当前默认分支 `main`（`851c2db5`）的仓库结构编写。
