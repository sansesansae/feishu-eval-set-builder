# feishu-eval-set-builder

Build executable evaluation sets and Feishu-ready workbooks from PRDs, Feishu docs, XMind mind maps, Markdown specs, and historical test sheets.

This skill is designed for workflows where a product, QA, or ops team needs more than a loose checklist. It helps turn requirement inputs into assets that can actually be reviewed, executed, scored, merged, imported into Feishu, and used for release decisions.

## What This Skill Does

- Reads the latest requirement sources before generating cases
- Converts scattered requirement bullets into executable evaluation cases
- Splits single-turn and multi-turn cases correctly
- Reuses practical schemas instead of bloated one-off tables
- Produces Feishu-friendly workbook structures
- Preserves operational usefulness for review, execution, bug tracking, and release gating

## Repository Layout

```text
.
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── multi-turn-schema.md
    ├── single-turn-schema.md
    └── workbook-conventions.md
```

## Key Files

- `SKILL.md`
  The main skill definition, workflow, quality bar, and output rules.

- `agents/openai.yaml`
  Metadata for display name, short description, and default invocation prompt.

- `references/single-turn-schema.md`
  Recommended schema and writing rules for executable single-turn cases.

- `references/multi-turn-schema.md`
  Recommended schema and JSON-oriented structure for multi-turn conversation cases.

- `references/workbook-conventions.md`
  Workbook page naming, merge rules, Feishu-style field conventions, and change-summary guidance.

## Typical Use Cases

- Turn a PRD into a single-turn test set
- Turn a PRD into a multi-turn scripted evaluation set
- Split an old mixed workbook into executable single-turn and multi-turn pages
- Merge a new incremental test set into an existing Feishu import workbook
- Prepare Codex-friendly scoring sheets for later execution

## Suggested GitHub Usage

If you want to publish this as a standalone GitHub repository:

1. Create a new repository named `feishu-eval-set-builder`
2. Copy this directory as the repository root
3. Add a license if you want public distribution
4. Commit the current files
5. Push to your GitHub remote

## Notes

- This directory is intentionally kept lightweight and portable.
- It does not include local installation automation or repo-specific tooling.
- If you later want this repo to support direct installation, you can add release notes, examples, and install instructions on top of this structure.
