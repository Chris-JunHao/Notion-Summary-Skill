# notion-summary-skill

`notion-summary-skill` 是一个 Agent-neutral 的 Notion Summary Skill 工作流包，用于对 Notion 页面及其附属笔记进行总结或二次加工。它把需求判断、结构探测、确认、正文读取、内容加工、写入和偏好沉淀固定为一套可维护流程，使用户不必每次重新向 Agent 解释完整要求。

## V1 能做什么

- 指导 Agent 在确认前轻量探测入口页面、直接子页面或 database 结构。
- 在读取正文前生成可读的确认卡片。
- 所有用户决策统一使用 A / B / C / Other 选择；只有选择 `Other` 后才要求输入自定义内容。
- 支持 6 个主加工模式和 5 个可选附加模块。
- 在用户确认后读取正文、生成结果页面并通过 Notion MCP 或等价工具写入。
- 使用 `user_config.yaml` 沉淀经过允许的长期偏好。
- 处理输出命名、放置位置和同名页面冲突。

## V1 不做什么

本项目不是 CLI 工具、SaaS 产品、自动化 runner、Notion 全仓库索引工具、全 workspace 扫描工具或本地脚本集合。V1 不实现 Notion API 客户端、后端服务、自动调度，也不包含任何本地执行脚本。

## 文件结构

```text
notion-summary-skill/
├─ SKILL.md
├─ user_config.yaml
├─ references/
│  ├─ confirmation-card.md
│  ├─ output-templates.md
│  ├─ config-schema.md
│  ├─ notion-mcp-setup.md
│  └─ agent-adapters.md
└─ examples/
   ├─ general-summary.md
   ├─ ideas-extraction.md
   └─ product-requirements.md
```

## 快速开始

1. 将 `notion-summary-skill/` 放入 Agent 可读取的工作区。
2. 配置 Notion MCP 或具备等价能力的 Notion 工具。
3. 要求 Agent 根据 `notion-summary-skill/SKILL.md` 执行总结或加工任务。
4. 第一次使用时，明确允许或拒绝 Agent 写入 `user_config.yaml`；拒绝不会影响单次任务执行。

## 使用示例

用户可以提出：

> 请总结这个 Notion 页面，提取主要结论，并把结果放在原页面下。

Agent 应先检查配置、轻量探测结构并展示 A / B / C / Other 确认卡片。Agent 先给出 2-3 个清晰选项；只有用户选择 `Other` 时，才请求自定义页面名、输出位置、页面链接或其他具体内容。只有用户明确确认后，Agent 才读取正文并写入结果。完整示例见 `notion-summary-skill/examples/`。

## 隐私边界

确认前不得读取正文。默认只探测标题、直接子页面标题、层级、最近更新时间及少量 database 属性；不得扫描整个 Notion workspace，不得递归读取全部子页面、relation 页面或链接页面。Agent 不得覆盖旧 summary 页面、移动原页面、擅自创建 Hub / Database，或保存高风险权限为默认行为。

## 后续开发方向

- 根据真实使用反馈扩充加工模式与模板。
- 增加更多 Agent 平台适配说明。
- 完善配置迁移和版本兼容策略。
- 在保持强确认和最小读取原则的前提下评估更细粒度的 Notion 工具能力。
