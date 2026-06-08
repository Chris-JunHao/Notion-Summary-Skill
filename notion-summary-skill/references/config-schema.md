# `user_config.yaml` 配置说明

风险等级：低风险偏好可保存；中风险偏好保存前必须确认；高风险偏好不保存为默认。一次性授权不等于长期偏好。

## 顶层字段

| 字段 | 默认值 | 含义 | 风险 |
| --- | --- | --- | --- |
| `version` | `1` | 配置 schema 版本 | 低 |
| `language` | 见下文 | 输出语言策略 | 低 |
| `naming` | 见下文 | 页面命名格式与标签 | 低；可能冲突的固定目标名为中 |
| `placement` | 见下文 | 默认放置和外部位置确认 | 默认子页面为低；固定外部位置为中 |
| `modes` | 见下文 | 可用主模式和附加模块 | 低 |
| `recommendation` | 见下文 | 附加模块推荐上限 | 低 |
| `confirmation` | 见下文 | 强确认策略 | 降低确认强度为高，禁止保存 |
| `privacy` | 见下文 | 探测能力和默认读取边界 | 扩大默认读取为高，禁止保存 |
| `preference_saving` | 见下文 | 偏好分级保存策略 | 策略本身为中；弱化保护为高 |

## `language`

| 字段 | 默认值 | 含义 | 风险 |
| --- | --- | --- | --- |
| `policy` | `follow_user_input` | 跟随用户当前输入语言 | 低 |
| `allow_user_override` | `true` | 允许单次指定输出语言 | 低 |

## `naming`

| 字段 | 默认值 | 含义 | 风险 |
| --- | --- | --- | --- |
| `date_format` | `YYYY-MM-DD` | 自动名称中的日期格式 | 低 |
| `child_page_pattern` | `{mode_label} - {date}` | 原页面下的命名模式 | 低 |
| `external_location_pattern` | `{mode_label} - {source_title} - {date}` | Hub / Database 中的命名模式 | 低 |
| `allow_user_override` | `true` | 允许本次自定义页面名 | 低 |
| `mode_labels` | schema 中的 6 个标签 | 将 mode ID 映射为页面名标签 | 低 |

模板必须保留足以避免混淆的来源或日期信息。同名冲突始终进入确认流程。

## `placement`

| 字段 | 默认值 | 含义 | 风险 |
| --- | --- | --- | --- |
| `default` | `child_page` | 默认在来源页面下创建子页面 | 低 |
| `allow_agent_recommendation` | `true` | 允许 Agent 推荐更合适的已存在位置 | 低 |
| `require_confirmation_for_external_location` | `true` | 外部 Hub / Database 写入前必须确认 | 关闭为高，禁止保存 |

保存某个固定外部 Hub / Database 为默认位置属于中风险，必须确认。创建新 Hub / Database 不属于可保存偏好。

## `modes`

`main_modes` 包含 `general_summary`、`work_points`、`ideas`、`todos`、`product_requirements`、`dev_records`。每项 `enabled` 默认均为 `true`，表示可被选为唯一主模式，风险为低。

`add_on_modules` 包含 `keywords`、`todos`、`ideas`、`decision_points`、`risks`。每项 `enabled` 默认均为 `true`，风险为低。启用不表示每次自动添加。

## `recommendation`

| 字段 | 默认值 | 含义 | 风险 |
| --- | --- | --- | --- |
| `add_on_module_policy` | `conservative` | 默认少推荐附加模块 | 低 |
| `default_max_add_on_modules` | `1` | 未明确要求时的推荐上限 | 低 |
| `explicit_request_max_add_on_modules` | `3` | 用户强明确要求时的绝对上限 | 低 |

## `confirmation`

| 字段 | 默认值 | 含义 | 风险 |
| --- | --- | --- | --- |
| `strategy` | `strong` | 使用强确认流程 | 高风险保护项 |
| `require_confirmation_before_reading_body` | `true` | 正文读取前必须确认 | 设为 `false` 为高，禁止保存 |
| `require_confirmation_before_writing` | `true` | 写入前必须有确认；方案变化需再次确认 | 设为 `false` 为高，禁止保存 |
| `show_preference_changes_only_when_changed` | `true` | 只在配置变化时展示偏好区块 | 低 |

V1 不允许用配置跳过确认。

## `privacy.structure_probe`

| 字段 | 默认值 | 含义 | 风险 |
| --- | --- | --- | --- |
| `allow_page_title` | `true` | 可探测入口页面标题 | 低 |
| `allow_child_page_title` | `true` | 可探测直接子页面标题 | 低 |
| `allow_page_hierarchy` | `true` | 可探测必要层级关系 | 低 |
| `allow_last_edited_time` | `true` | 可读取最近更新时间 | 低 |
| `allow_database_properties` | `true` | 可读取少量 database 属性 | 低到中，需最小化 |
| `read_body_before_confirmation` | `false` | 确认前禁止正文读取 | 设为 `true` 为高，禁止保存 |

## `privacy.defaults`

`allow_workspace_scan`、`allow_recursive_children`、`allow_relation_pages`、`allow_linked_pages`、`allow_overwrite_existing_summary` 默认全部为 `false`。它们分别控制 workspace 扫描、递归子页面、relation 页面、链接页面和覆盖旧 summary；任何一项设为默认允许都属于高风险，不得保存为默认。

## `preference_saving`

| 字段 | 默认值 | 含义 | 风险 |
| --- | --- | --- | --- |
| `strategy` | `tiered` | 按风险分级保存 | 中 |
| `low_risk_auto_save` | `true` | 允许保存低风险偏好；首次写配置仍尊重用户允许或拒绝 | 低 |
| `medium_risk_requires_confirmation` | `true` | 中风险偏好保存前必须确认 | 高风险保护项 |
| `high_risk_never_save_as_default` | `true` | 高风险行为永不成为默认 | 高风险保护项 |

## 偏好保存分级

- 低风险偏好：语言、日期格式、mode label、常用主模式等，可保存。
- 中风险偏好：固定外部位置、默认纳入直接子页面、固定附加模块组合等，保存前必须确认。
- 高风险偏好：跳过确认、workspace 扫描、递归读取、relation / 链接页面读取、覆盖或移动页面等，不保存为默认。

