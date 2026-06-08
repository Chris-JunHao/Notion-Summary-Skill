# Agent Adapters

这是一个 Agent-neutral Skill Package。核心流程和安全边界只定义在 `SKILL.md`；平台差异集中在本文件，不应反向污染主控文件，也不需要创建双版本入口。

## 通用 Agent 执行原则

- 先读取 `SKILL.md`，再按任务需要读取相关 references，不必一次加载全部示例。
- 使用平台提供的 Notion MCP 或等价工具映射“结构探测、正文读取、同名检查、创建页面、写入内容”等能力。
- 将 `user_config.yaml` 视为偏好输入，不把它视为跳过本次确认的授权。
- 工具能力不足时明确说明限制，不通过更宽范围的搜索或读取规避限制。
- 向用户展示中文确认卡片；内部工具字段、mode ID 和 module ID 保持英文。

## Codex 使用建议

- 将 `notion-summary-skill/` 放在 Codex 可读取的工作区或已配置 Skill 路径中。
- 触发后以 `SKILL.md` 为主控规则，按需读取 `references/confirmation-card.md` 或 `references/output-templates.md`。
- 通过已连接的 Notion MCP 工具执行远程操作；不要为 V1 生成本地脚本或 CLI。
- 修改 `user_config.yaml` 前遵守工作区写权限和偏好风险分级。

## Claude Code 使用建议

- 将目录放入 Claude Code 可读取的项目上下文，并明确要求其遵循 `SKILL.md`。
- 将可用 Notion MCP server 的工具能力映射到本 Skill 的阶段；不要把工具可用视为用户已确认。
- 保持平台专属提示或 MCP 名称仅存在于项目配置或本适配文件中。
- 不创建 Claude 专属的第二份主流程文件，以免规则漂移。

