# XBuyer 旗舰博文发布 Runbook（W3 发射）

> 目标文章：`Let Your AI Agent Actually Buy Things: Building on XBuyer's MCP Server`
> 站内真实地址（canonical，已上线验证）：**https://xbuyer.com/blog/agentic-commerce**

## 物料清单
- 站内文章页（canonical 源）：https://xbuyer.com/blog/agentic-commerce
- GitHub 可读源：`blog-agentic-commerce.md`
- dev.to 草稿（带 frontmatter）：`dev.to-draft.md`
- MCP 示例仓库：https://github.com/angmnon/xbuyer-mcp-example
- 等待列表：https://xbuyer.com/waitlist

---

## 1. dev.to 发布（二选一）

### A. 编辑器粘贴（最稳，推荐）
1. 打开 https://dev.to/new
2. 把 `dev.to-draft.md` **全文**粘贴进编辑器，dev.to 会自动识别 frontmatter（`published: false` 先存草稿）。
3. Save as draft 预览排版 → 确认无误后点 **Publish**。
4. 发布前把 `published` 改为 `true`（或在后台点 Publish）。

### B. API 一键发（需 dev.to API Key）
1. 到 https://dev.to/settings 右上角 **Generate API Key** 复制。
2. 导出环境变量并发送（正文用 `dev.to-draft.md` 全文）：
   ```bash
   export DEVTO_KEY=你的key
   # 把 dev.to-draft.md 正文读入变量后发送
   BODY=$(cat dev.to-draft.md)
   curl -X POST https://dev.to/api/articles \
     -H "api-key: $DEVTO_KEY" \
     -H "Content-Type: application/json" \
     -d "{\"article\": $(python3 -c "import json,sys; print(json.dumps({'title':'Let Your AI Agent Actually Buy Things: Building on XBuyer\'s MCP Server','published':false,'tags':['agenticcommerce','mcp','aiagents','llm'],'canonical_url':'https://xbuyer.com/blog/agentic-commerce','body_markdown':open('dev.to-draft.md').read()})))" }"
   ```
   > 实操建议用方法 A，更直观且避免 JSON 转义踩坑。

---

## 2. Hacker News（只能手动提交）
- 提交页：https://news.ycombinator.com/submit
- **Title 建议**：`Let your AI agent actually buy things: an MCP-based spend-control plane`
- **URL**：`https://xbuyer.com/blog/agentic-commerce`
- **发射时段**：美东工作日约 9–11am ET 提交；前 2 小时自顶一条说明动机的评论（非刷票）。
- HN 对"自推"敏感：标题客观、正文不夸张、评论区真诚答疑，遵守 https://news.ycombinator.com/newsguidelines。

---

## 3. 来源归因（配合埋点）
所有外部分享的 waitlist 链接统一带 `?source=`：
- dev.to：`https://xbuyer.com/waitlist?source=devto`
- HN：`https://xbuyer.com/waitlist?source=hn`
- 站内 `/api/event` 已支持 `source` 维度复盘（见 `analytics-spec.md`）。

---

## 4. 发布前检查清单
- [x] canonical 已上线且返回 200（已实测）
- [x] `og:title` / `og:description` 正确（已实测）
- [x] 红线合规：无「2–5 天快送 / 全网最低价」承诺；11–13 天时效、+20% 透明加价、EU VAT 待注册均已声明
- [x] MCP 示例仓库公开（https://github.com/angmnon/xbuyer-mcp-example）
- [x] waitlist 链接带 `?source=`
- [ ] dev.to API Key 就位（需人工提供，否则走编辑器粘贴）
- [ ] Resend 域名在后台点 **Verify**（否则确认/通知邮件暂发不出）

---

## 5. 发射后（24–72h）
- 监控 `/api/event` 的 `source` 分布 + `waitlist` 表增量。
- 真诚回复 dev.to / HN 评论，引导到 waitlist。
- **不刷票、不自顶多帖**，遵守社区规则。
