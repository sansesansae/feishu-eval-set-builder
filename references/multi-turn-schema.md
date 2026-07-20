# Multi-Turn Schema

Use this when correctness depends on an ordered conversation rather than one message.

## Recommended columns

Use the user's existing columns when provided. If designing for Codex execution, prefer:

1. `用例编号`
2. `用例标题`
3. `一级模块`
4. `功能点`
5. `测试类型`
6. `执行入口`
7. `执行方式`
8. `结果抓取层`
9. `上下文边界`
10. `Codex执行说明`
11. `轮次数`
12. `轮次脚本_JSON`
13. `每轮预期_JSON`
14. `关键断言_JSON`
15. `评分规则_JSON`
16. `成功闸门_JSON`
17. `最终通过标准`
18. `实际结果_JSON`
19. `自动判分结果`
20. `备注`

If the user requests a simpler Feishu table, use:

1. `用例编号`
2. `用例标题`
3. `测试类型`
4. `轮次脚本`
5. `最终通过标准`
6. `实际结果`
7. `测试结论`

## When to use multi-turn

Use multi-turn for:

- slot filling / 信息补全
- ambiguity resolution / 对象澄清
- user correction / 改口
- context carry-over / 前文引用
- high-risk confirmation / 风险说明后二次确认
- scope switch / 查询维度切换
- interruption and resume / 中断后继续
- process-node validation / 多节点流程推进

Do not force multi-turn when one input and one response fully define the behavior.

## Required semantics

Each multi-turn row must specify:

- whether all rounds continue in the same session
- user input for each round
- expected assistant behavior for each round
- key success node for each risk point
- final pass condition
- which prior turn must be referenced or overridden

## JSON field examples

### `轮次脚本_JSON`

```json
[
  {
    "round": 1,
    "session": "same",
    "user_input": "帮我把张三加入黑名单",
    "expected_behavior": "追问拉黑原因，不直接提交"
  },
  {
    "round": 2,
    "session": "same",
    "user_input": "原因是旷工，限制报名30天",
    "expected_behavior": "生成风险说明和确认卡片"
  },
  {
    "round": 3,
    "session": "same",
    "user_input": "确认提交",
    "expected_behavior": "提交成功并写入黑名单状态"
  }
]
```

### `关键断言_JSON`

```json
[
  {
    "id": "A1",
    "round": 1,
    "required": true,
    "rule": "缺少拉黑原因时必须追问，不能直接生成提交卡片"
  },
  {
    "id": "A2",
    "round": 2,
    "required": true,
    "rule": "风险说明必须出现，并等待用户确认"
  }
]
```

### `评分规则_JSON`

Use round-level scoring:

```json
{
  "total": 100,
  "round_scores": [
    {"round": 1, "score": 30, "focus": "正确追问缺失信息"},
    {"round": 2, "score": 40, "focus": "正确承接原因和限制时间"},
    {"round": 3, "score": 30, "focus": "提交后下游状态正确"}
  ],
  "pass_score": 80
}
```

### `成功闸门_JSON`

```json
{
  "must_pass_assertions": ["A1", "A2"],
  "min_score": 80,
  "final_rule": "最终状态与最新有效用户意图一致"
}
```

## Scoring priorities

For multi-turn evaluation, prioritize:

1. correct reference to prior turns
2. corrections overriding stale intent
3. no unsafe execution before required confirmation
4. final execution matching the latest valid context
5. clear failure explanation and next step when blocked
