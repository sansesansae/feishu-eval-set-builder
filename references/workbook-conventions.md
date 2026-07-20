# Workbook Conventions

Use these conventions when producing Feishu-ready XLSX files or content intended for Feishu Sheets/Base/Docs.

## Default pages

Preferred page order:

1. `Codex执行说明`
2. `单轮测试集`
3. `多轮自动执行版`

Optional pages:

- `变更说明`
- `归档用例`
- `字段说明`

## `Codex执行说明`

Include this page when the workbook may be used for automated or semi-automated execution.

Recommended rows:

- 执行目标
- 测试入口: interface, page, card, Bot conversation, or manual Feishu operation
- 执行方式: HTTP API, SSE, WebSocket, Feishu message, card click, page operation
- 环境信息: dev, test, pre, production shadow
- 鉴权信息: robot identity, user account, cookie, token, tenant, employee perspective
- 输入读取规则
- 前置条件处理
- 测试数据准备方式
- 结果采集层级
- 判定规则
- 提交型 case 规则
- 生成型 case 规则
- 清理/回滚规则
- 多轮上下文边界
- 回填规则

## Feishu document sample style

When the user asks to follow a Feishu document's sample table, common headers are:

1. `用例编号`
2. `用例类型`
3. `场景`
4. `用户输入`
5. `前置条件`
6. `期望结果/回复`
7. `交互要点`
8. `优先级`
9. `备注`

Use `交互要点` for concise product/UX notes, not execution steps.

Good:

```text
动作型回复要让用户明确知道已打开目标页面，减少继续追问。
```

Bad:

```text
1. 发送请求。2. 检查回复。3. 判定方式为字段匹配。
```

## Single-turn page conventions

- Keep headers stable across versions.
- Leave `实际结果`, `测试结论`, and execution result columns blank by default.
- If old rows have priority values, do not change them unless requested.
- If the user says new cases should not be prioritized, leave `优先级` blank.
- Dropdown-friendly fields include `一级模块`, `功能点`, `测试动作`, `优先级`, `是否阻断上线`, `当前状态`, `测试类型`.

Suggested status values:

- `待评测`
- `进行中`
- `通过`
- `不通过`
- `阻断`
- `新增待评审`

## Multi-turn page conventions

- Keep one row per conversation case.
- Keep JSON-bearing columns stable if automation is expected.
- Round scripts must be ordered and readable by both humans and Codex.
- Use `same session` unless the case explicitly tests new-session behavior.

Suggested status values:

- `待执行`
- `通过`
- `不通过`
- `阻断`

## Merge rules

When merging a new workbook into an existing master workbook:

1. Compare sheet names.
2. Compare headers before appending rows.
3. Append only when headers are aligned.
4. If headers differ, reconcile schema first instead of blindly appending.
5. Preserve old case IDs and priorities.
6. Use new IDs for new rows; do not overwrite old rows unless the user asked for replacement.
7. If the user asks "原有 case 不变", append or mark additions only.

## Requirement comparison rules

When comparing a latest Feishu document with an old workbook:

- List what the document adds that the workbook lacks.
- List what the workbook has that the document no longer supports.
- List wording or business-rule conflicts.
- Separate "must update" from "could improve".
- If the user says "严格按照正文", do not rely on inferred behavior from old examples.

## Change summary template

Use this concise summary after a revision:

```text
本次新增：
- ...

本次修改：
- ...

本次删除/归档：
- ...

保持不变：
- ...

待确认：
- ...
```

## Naming conventions

Name output files explicitly.

Good examples:

- `B端灵工助手_评测集_最新版需求修订版_Icn8全量覆盖版.xlsx`
- `B端助手1.2.3_Icn8功能测试集_飞书示例字段版.xlsx`
- `评测集主表_合并新版单轮多轮.xlsx`

Bad examples:

- `最终版.xlsx`
- `new.xlsx`
