# Single-Turn Schema

Use this when a case can be executed with one input/action and one assertion focus.

## Recommended columns

Use the user's existing columns when provided. If designing from scratch, prefer:

1. `用例编号`
2. `用例标题`
3. `一级模块`
4. `功能点`
5. `测试类型`
6. `输入文本` or `input-prompt`
7. `执行动作`
8. `前置条件`
9. `测试数据`
10. `测试步骤`
11. `预期结果`
12. `判定方式`
13. `校验锚点`
14. `实际结果`
15. `测试结论`
16. `优先级`
17. `是否阻断上线`
18. `备注`

## Field intent

- `输入文本` / `input-prompt`: must be its own column for automation.
- `执行动作`: distinguish `发消息`, `提交卡片`, `点击按钮`, `跳转页面`, `查询状态`, `人工复核`.
- `前置条件`: required data state before execution.
- `测试数据`: concrete fixture or input sample; avoid hiding the primary input only here if there is an input column.
- `测试步骤`: executable steps, written as `1. 2. 3.`
- `预期结果`: structured result to compare.
- `判定方式`: keyword, field, card JSON, downstream-state, page-state, or manual-review rule.
- `校验锚点`: where to check, such as reply text, card field, card JSON, payroll record, blacklist state, roster field, page URL.
- `实际结果`: leave blank for execution.
- `测试结论`: leave blank unless results are already known.

## Split rule

If a row contains both request generation and submit/write verification, split it.

Example:

```text
单轮-01：输入“给鲍艳镯添加20元交通补助奖励”，预期返回正确的确认卡片。
单轮-02：对这张确认卡片执行提交动作，预期成功写入且字段正确。
```

This separates intent/card generation from real write behavior and makes failures easier to locate.

## Writing rules

### `测试步骤`

Good:

```text
1. 向目标 Bot 发送“给鲍艳镯添加20元交通补助奖励”。
2. 等待助手返回奖惩确认卡片。
3. 核对卡片中的员工、项目、金额和备注。
```

Bad:

```text
1. 走完整链路验证正确性。
```

### `预期结果`

Prefer structured, comparable expectations:

```text
1. 返回可提交确认卡片。
2. 卡片展示员工=鲍艳镯、项目=交通补助、金额=20元。
3. 提交前不写入正式记录。
```

### `判定方式`

Use one or more of:

- `关键词匹配`
- `字段匹配`
- `卡片JSON匹配`
- `页面状态一致`
- `下游状态一致`
- `人工复核`

### `交互要点`

When the target schema has `交互要点`, do not put steps there. Use concise PM-style notes:

```text
提交前要让用户看清人员、项目和金额，避免误操作。
```

## Coverage checklist

For each feature, consider whether single-turn cases are needed for:

- exact intent
- colloquial intent
- unsupported intent
- no record / missing data
- permission denied
- confirmation-card generation
- confirmation-card submission
- page jump
- downstream state check
