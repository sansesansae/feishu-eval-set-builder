---
name: feishu-eval-set-builder
description: "Build executable evaluation sets and Feishu-ready workbooks from PRDs, Feishu docs, XMind mind maps, Markdown specs, and existing test sheets. Use when Codex needs to design or revise PM/test/ops evaluation cases, split mixed cases into atomic single-turn or scripted multi-turn tests, define practical field schemas, compare new requirements with old workbooks, generate Feishu import workbooks, preserve dropdown-friendly fields, or prepare Codex-executable scoring sheets."
---

# Feishu Eval Set Builder

## Goal

Turn PRDs, Feishu docs, XMind mind maps, Markdown notes, and historical XLSX sheets into evaluation sets that can be reviewed, executed, scored, imported into Feishu, used for progress sync, linked to defects, and used to decide whether a release is blocked.

Prioritize executable usefulness over case volume. A good row tells people and Codex what to send, where to send it, what to compare, and how to judge pass/fail.

## Core Principles

1. Read sources before generating cases. Gather the latest PRD/body text, old workbook, mind map, and Feishu sample format first.
2. Latest requirement text wins. If old cases conflict with the newest PRD正文, update, downgrade, archive, or rewrite the old cases.
3. Preserve the user's target schema. If the user says "不要新增字段" or "按原格式", only edit content and keep headers stable.
4. Split to executable units. A mind-map category is not automatically a case; each row must be an independently executable case.
5. Separate single-turn and multi-turn. Do not merge them into one sheet unless the user explicitly asks.
6. Structure for auto-scoring. Prefer explicit input, action, expected structure, judgment method, and validation anchor over vague natural language.
7. Keep business review usable. Fields should support review, execution, status sync, defect follow-up, and release decisions.

## Standard Workflow

### 1. Build source context

Read the relevant artifacts:

- Latest Feishu PRD/wiki/doc or Markdown requirement
- Existing Excel/sheet/base test set
- XMind or mind-map source
- User-provided field rules
- Feishu document examples, especially table headers and `交互要点` writing style

Compare sources and identify:

- 新增功能
- 旧功能口径变化
- 与最新需求冲突的 case
- 可保留的旧 case
- 需要归档、降级、拒答化或改写的 case
- 未覆盖的功能、权限、异常、边界和流程节点

### 2. Confirm or infer the schema

If no schema is given, use a compact practical schema. If the user already gave fields, follow them strictly.

Load the relevant reference only when needed:

- Single-turn details: [single-turn-schema.md](references/single-turn-schema.md)
- Multi-turn details: [multi-turn-schema.md](references/multi-turn-schema.md)
- Workbook, Feishu, merge, and change-log rules: [workbook-conventions.md](references/workbook-conventions.md)

Use three field layers when designing from scratch:

- 核心评测字段: required for execution and judgment
- 协作管理字段: useful for owner/status/defect/release sync
- 后补增强字段: defer until the sheet is actually used

### 3. Convert requirements into atomic cases

Cover each requirement with executable rows. For important functions, include:

- 正向主流程
- 必填信息缺失
- 模糊表达澄清
- 用户改口
- 权限限制
- 无记录 / 数据缺失
- 不支持类型
- 高风险二次确认
- 卡片生成与提交
- 页面跳转
- 下游状态校验

Avoid rows like "验证全流程正确". Replace with concrete input, action, expected result, and validation anchor.

### 4. Split single-turn and multi-turn

Use `单轮` when one input/action and one assertion focus can define the behavior.

Use `多轮` when correctness depends on:

- 追问补槽
- 前文引用
- 对象澄清
- 用户改口
- 风险说明后确认
- 中断后继续
- 范围切换
- 多节点流程推进

If one row mixes "generate confirmation card" and "submit card/write result", split it into two single-turn rows.

Example:

- 单轮-01: input `给鲍艳镯添加20元交通补助奖励`; expect correct confirmation card
- 单轮-02: submit that card; expect downstream write result and fields are correct

### 5. Make judgment executable

For every case, make the following answerable:

- 输入文本发到哪里
- 执行动作是什么
- 实际结果抓哪一层
- 预期结果怎么结构化比较
- 通过/失败怎么判定
- 写操作如何清理或回滚
- 多轮是否在同一会话继续

Common judgment methods:

- 关键词匹配
- 字段匹配
- 卡片 JSON 匹配
- 页面跳转/URL/按钮状态
- 下游状态一致
- 人工复核

Common validation anchors:

- 回复文本
- 卡片字段
- 卡片 JSON
- 页面状态
- 工资单记录
- 黑名单状态
- 花名册字段
- 审批/申请记录

### 6. Generate or update the workbook

Default page names:

- `Codex执行说明`
- `单轮测试集`
- `多轮自动执行版`

For Feishu document sample style, use:

- `用例编号`
- `用例类型`
- `场景`
- `用户输入`
- `前置条件`
- `期望结果/回复`
- `交互要点`
- `优先级`
- `备注`

When merging into an old workbook:

- Preserve existing headers unless the user approves schema changes.
- Keep old priority values unchanged.
- Leave priority blank for new cases if the user requests it.
- Append only after header alignment.
- Prefer dropdown-friendly values for fields such as `一级模块`, `功能点`, `测试动作`, `优先级`, `是否阻断上线`.

### 7. Provide change summary

For revisions, always summarize:

- 新增了什么
- 修改了什么
- 删除或归档了什么
- 哪些旧口径被最新正文覆盖
- 哪些优先级保持不变
- 哪些新增 case 暂不排优先级
- 哪些仍需业务确认

## Interaction Point Style

`交互要点` should read like a PM/UX testing note, not a test step dump.

Good examples:

- 高风险操作先澄清范围，避免助手替用户默认选择处理路径
- 无记录时要说明是没有记录，而不是误判为未发薪
- 动作型回复要让用户明确知道已打开目标页面
- 批量场景优先跳页面处理，避免会话内逐条确认造成漏处理
- 提交前要让用户看清人员、日期、金额和原因
- 无权限提示要给出可行动下一步，如联系管理员开通权限
- 多部门场景必须先让用户选部门，避免定位到错误门店
- 卡片数量必须来自动态数据，不允许展示固定文案

Avoid writing `1. 发送... 2. 核对... 3. 判定方式...` in `交互要点`; put execution details in steps or automation fields.

## Priority Heuristic

Only fill priority when the user wants priority judgment.

- `P0`: main flow, write operation, permission/security, money/salary, blacklist, personnel transfer, release blocker
- `P1`: important experience, flow integrity, key abnormal branch, multi-turn carry-over, page jump
- `P2`: display polish, wording, low-frequency edge case, auxiliary capability

If the user says "优先级留空" or "新增暂不排优先级", leave it blank.

## Quality Gate

Before delivery, verify:

1. Every row can be executed independently.
2. Single-turn rows do not mix request generation and submit/write verification.
3. Multi-turn rows have ordered scripts and round-level expectations.
4. Expected results are structured enough to compare.
5. The latest PRD正文 is reflected and conflicting old cases are handled.
6. Workbook headers match the requested format.
7. `实际结果` and execution-result fields are blank by default.
8. The output includes a concise change summary when revising an existing set.
