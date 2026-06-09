# notion-summary-skill

## 使用前：授权 Notion

在首次使用前，需要将 Notion MCP 注册到你的 Agent 并完成 OAuth 授权。

**Codex**

```bash
codex mcp add notion --url https://mcp.notion.com/mcp
codex mcp login notion
```

`codex mcp login notion` 会打开浏览器，按提示登录 Notion、选择工作区并批准权限，完成后返回终端等待授权完成，然后重启 Codex 或新建会话。

验证连接：

```bash
codex mcp list
codex mcp get notion
```

**Claude Code**

在终端运行，将 Notion MCP 添加到 Claude Code：

```bash
claude mcp add --transport http notion https://mcp.notion.com/mcp
```

添加后启动 Claude Code，首次调用 Notion 工具时会自动弹出浏览器授权页面，登录 Notion 并批准权限即可。

如需手动触发授权，在 Claude Code 会话中说：

```
请连接 Notion MCP 并完成授权。
```

> 参考：[Notion MCP 连接指南](https://developers.notion.com/docs/get-started-with-mcp)

---

`notion-summary-skill` 是一个 Agent-neutral 的 Notion 笔记总结工作流包，帮助用户对 Notion 页面内容进行整理或提取 Idea。

## 能做什么

- 用户只需说"帮我整理一下"，Agent 自动判断意图（整理思考 / 捕捉 Idea）。
- 确认前只读页面结构（标题、子页面标题、层级），不读正文，保护隐私。
- 生成一张简洁确认卡，说明将读什么、生成什么、写在哪里。
- 用户确认后读取正文，生成结果页面并写入 Notion。
- 处理同名页面冲突，不覆盖旧内容。

## 不做什么

不是 CLI 工具、SaaS 产品、自动化 runner 或 Notion 全仓库索引工具。不扫描整个 workspace，不递归读取所有子页面。

## 文件结构

```text
notion-summary-skill/
├─ SKILL.md           # 工作流规则（Agent 执行依据）
└─ user_config.yaml   # 用户手动配置（语言、输出位置、日期格式）
```

## 快速开始

1. 将 `notion-summary-skill/` 放入 Agent 可读取的工作区。
2. 对 Agent 说：

   > 请读取 `notion-summary-skill/SKILL.md` 并启动。

   Agent 读取文件后会**立即**检查 Notion 配置，无需额外指令。

3. 若 `notion_mcp.url` 为空，Agent 会引导你填写并完成 OAuth 授权；配置好后回复「配置好了」即可继续。
4. 按确认卡操作即可。

## 用户配置

所有配置集中在 `notion-summary-skill/user_config.yaml`，Agent 不会写入此文件。

```yaml
# Notion MCP 地址（必填）
notion_mcp:
  url: "https://mcp.notion.com/mcp"

# 输出语言：zh（中文）或 en（英文）
language: zh

# 输出位置：under_source 表示写到原页面下的新子页面
default_output: under_source

# 输出页面名称中的日期格式
date_format: YYYY-MM-DD
```

若 `notion_mcp.url` 为空，Skill 启动时会停止并提示你填写，不会执行任何 Notion 操作。

## 使用示例

> 帮我整理一下这个页面：[Notion 链接]

Agent 会轻量探测页面结构，判断意图，展示确认卡，等用户确认后再读取正文并写入结果。

**确认卡示例**

```
我来帮你「整理思考」。
（判断理由：页面包含多个散乱的会议记录子页面）

将读取：「2026 Q2 回顾」+ 3 个直接子页面
将生成：结构化摘要，含主要结论和后续行动
将写入：「整理 - 2026-06-09」，放在原页面下

A. 好，开始
B. 我想调整一下（说明调整内容，Agent 直接执行）
C. 取消
```
