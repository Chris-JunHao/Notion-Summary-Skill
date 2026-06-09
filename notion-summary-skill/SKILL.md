---
name: notion-summary-skill
description: Agent-neutral workflow for summarizing or transforming Notion pages and attached notes with structure-only probing, mandatory confirmation before body reads, controlled Notion writes, and optional preference persistence. Use when a user asks to summarize, extract work points, collect ideas, derive todos, organize product requirements, or整理 technical and development notes from a Notion page, database, or root page.
---

# Notion Summary Skill

## Skill 定位

本项目是一个 Agent-neutral 的 Notion Summary Skill 工作流包。执行该 Skill 的 Agent 必须用它固定 Notion 笔记总结与二次加工流程，并通过 `user_config.yaml` 沉淀获准保存的长期偏好。

它不是 CLI 工具、SaaS 产品、自动化 runner、Notion 全仓库索引工具、全 workspace 扫描工具或本地脚本集合。

## 触发条件

当用户要求对 Notion 页面、database 中的页面、根页面或其附属笔记执行下列任务时，执行该 Skill：

- 总结普通笔记或一组直接子页面。
- 提取工作要点、Ideas、待办事项。
- 整理产品需求或技术 / 开发记录。
- 对已有 Notion 内容进行结构化二次加工并写回 Notion。

## 单次任务流程

执行该 Skill 的 Agent 必须按以下顺序执行：

```text
用户提出需求
→ Agent 检查 user_config.yaml
→ Agent 判断用户意图
→ 用户提供 Notion 入口页面 / database / 根页面
→ Agent 做轻量结构探测
→ Agent 推荐执行方案
→ 用户确认
→ Agent 读取正文
→ Agent 生成加工结果
→ Agent 写入 Notion
→ 如有必要，询问是否保存偏好
```

若入口位置不明确，Agent 必须先提供 A / B / C / Other 入口选择；只有用户选择 `Other` 后，才请求用户提供页面链接或其他页面名。Agent 不得用 workspace 扫描代替入口选择。

## 全局交互规则

所有需要用户决策的交互，必须使用 **A / B / C / Other** 选择格式。

1. Agent 不得要求用户从零手打选择，也不得先提出开放式问题。
2. Agent 必须先给出 2-3 个清晰、可直接选择的推荐选项；不适用的字母选项可以省略，但不得增加 `D`、`E` 等选项。
3. `Other` 用于用户自定义输入、提供页面链接、指定其他页面名、指定其他输出位置，或表达不在现有选项中的需求。
4. 每个选项必须使用用户能理解的人话说明结果和影响，不能只展示 mode ID、配置字段或工具参数。
5. 高风险动作必须保留明确的取消或不执行选项；如选项不足，将 `C` 设置为“取消本次任务”或“不执行该动作”。
6. 用户选择 `Other` 后，Agent 才请求其输入具体内容；该追问必须限定为当前决策所需的信息。
7. 不允许出现“你想怎么总结？”“请输入你的偏好。”“要放在哪里？”等开放式问题。应先展示“A / B / C / Other”选择。
8. 用户仅回复字母时，Agent 必须按最近一张仍待确认的选择卡解释，不得把模糊回复视为其他授权。

该规则适用于候选页面、页面未找到、加工模式、读取范围、是否包含子页面、附加模块、页面命名、输出位置、同名冲突、偏好保存、中风险读取授权和任务取消。具体模板见 [references/confirmation-card.md](references/confirmation-card.md)。

## 读取策略与隐私边界

确认前只允许读取：

- 页面标题。
- 直接子页面标题。
- 页面层级。
- 最近更新时间。
- database 属性定义或任务必要的少量属性。
- `tag`、`status`、`type` 等少量属性值。

确认前禁止读取页面正文或子页面正文。

默认禁止：

- 扫描整个 Notion workspace。
- 递归读取所有子页面。
- 读取 relation 页面。
- 读取页面中链接到的其他页面。
- 覆盖旧 summary 页面。
- 移动原页面。
- 擅自创建 Hub / Database。
- 擅自保存高风险偏好。

用户确认后，Agent 只能读取确认卡片所列范围内的正文。若工具无法区分结构元数据与正文，Agent 必须停止探测并说明限制，不能以技术限制为由提前读取正文。

## 主加工模式

每次任务必须选择且只能选择 1 个主模式：

| Mode ID | 名称 | 用途 |
| --- | --- | --- |
| `general_summary` | 通用摘要 | 压缩原文并保留主要观点、事实与结论 |
| `work_points` | 工作要点提取 | 整理进展、结论、责任与后续动作 |
| `ideas` | Idea / 思考收集 | 提取想法、假设、洞察和可发展方向 |
| `todos` | 待办事项提取 | 提取可执行任务、责任人、时间和状态 |
| `product_requirements` | 产品需求整理 | 整理背景、用户问题、需求、约束和验收 |
| `dev_records` | 技术 / 开发记录整理 | 整理技术背景、方案、实现、问题和后续工作 |

## 附加模块

可用模块为 `keywords`（关键词）、`todos`（待办事项）、`ideas`（Ideas）、`decision_points`（待决策点）、`risks`（风险 / 问题）。

- 默认推荐 0-1 个附加模块。
- 用户明确提出多个加工目标时，可以推荐 2 个。
- 用户强明确要求时，最多允许 3 个。
- `keywords` 是可选附加模块，不强制。
- 输出结构为 1 个主模式加 0-1 个默认附加模块；用户明确要求时可增加到 2-3 个。
- 不强制使用“概览”。

具体模块结构见 [references/output-templates.md](references/output-templates.md)。

## 自动命名规则

Agent 必须根据放置位置推荐名称，并在确认卡片中展示：

- 放在原页面下：`{mode_label} - {date}`
- 放到 Hub / Database：`{mode_label} - {source_title} - {date}`

`date` 使用 `user_config.yaml` 的 `naming.date_format`。Agent 必须先提供推荐名称和 A / B / C / Other 选项；只有用户选择 `Other` 后才请求自定义名称。命名偏好只能在风险等级允许且确认后保存。

## 放置规则

- 默认在原页面下创建新子页面。
- Agent 可以根据用户意图推荐已存在的 Hub / Database，但外部位置必须确认。
- 未经用户明确确认，不得创建新的 Hub / Database、移动原页面或扩大写入范围。
- 写入前必须检查目标位置是否存在同名页面。

## 同名页面处理规则

若目标位置已有同名页面，Agent 必须：

1. 不覆盖旧页面。
2. 不自动创建新版本。
3. 说明冲突并推荐新名称。
4. 等待用户确认后再写入。

使用以下交互：

```text
目标位置已存在同名页面。

A. 使用建议名称新建：「Summary - 2026-06-08 v2」
B. 我选择另一个已有位置
C. 取消本次任务
Other. 我输入自定义页面名
```

## 偏好保存规则

Agent 必须区分单次授权与长期偏好：

- 低风险偏好可保存，例如语言跟随策略、常用主模式、低风险命名样式。
- 中风险偏好保存前必须确认，例如默认外部放置位置、默认读取直接子页面、默认附加模块组合。
- 高风险偏好不得保存为默认，例如 workspace 扫描、递归读取、读取 relation / 链接页面、覆盖旧页面或跳过确认。
- 只有配置确有变化时，确认卡片才展示偏好变化。
- 一次性权限不得被静默写入 `user_config.yaml`。
- 配置更新不得改变 `version` 或引入未在 schema 中说明的高风险默认值。
- 需要询问是否保存偏好时，必须提供“长期保存 / 仅本次使用 / 取消 / Other 部分保存”的选择，不得直接要求用户输入偏好。

## 强确认规则

- 读取正文前必须确认执行方案。
- 写入 Notion 前，如果命名、位置或范围与已确认方案不同，必须再次确认。
- V1 不支持默认跳过确认。
- 即使 `user_config.yaml` 中存在偏好，偏好也只能用于生成推荐方案，不能替代本次确认。
- 用户取消或未明确选择时，不得读取正文或写入 Notion。

## 完整确认卡片骨架

Agent 必须使用自然、可理解的中文展示方案，避免只给技术参数表：

```text
我建议本次将「{source_title}」处理为「{mode_name}」。

将读取：
- 当前页面：「{source_title}」
- 直接子页面：{children_count} 个
- 不读取更深层子页面
- 不读取 relation / 链接页面
- 不扫描整个 Notion workspace

将生成：
- 主加工模式：{main_mode}
- 附加模块：{add_on_modules}
- 内容包括：{mode_modules}

将写入：
- 位置：{output_location}
- 页面名：{proposed_title}

请选择：

A. 按推荐方案执行
B. 修改读取范围或加工方式
C. 取消本次任务
Other. 自定义页面名、输出位置或其他要求
```

只有本次涉及新增或修改 `user_config.yaml` 时，增加：

```text
将保存的偏好：
- {preference_changes}

不会保存为默认的行为：
- {one_time_permissions}
```

若某项不适用，Agent 应使用“无”或符合场景的自然语言，不得隐藏关键读取或写入范围。扩展规则与示例见 [references/confirmation-card.md](references/confirmation-card.md)。

## References 文件索引

- [references/confirmation-card.md](references/confirmation-card.md)：确认卡片规则、变体与冲突示例。
- [references/output-templates.md](references/output-templates.md)：主模式和附加模块的轻量输出模板。
- [references/config-schema.md](references/config-schema.md)：配置字段、默认值与风险等级。
- [references/notion-mcp-setup.md](references/notion-mcp-setup.md)：所需 Notion 工具能力与 V1 技术边界。
- [references/agent-adapters.md](references/agent-adapters.md)：通用、Codex 与 Claude Code 的适配建议。
