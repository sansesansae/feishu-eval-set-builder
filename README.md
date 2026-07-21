[English] | [简体中文](./README_CN.md)

---

# easy-eval-test-builder

Turn PRDs, Feishu docs, XMind mind maps, Markdown notes, and historical test sheets into executable evaluation sets and Feishu-ready workbooks.

## Overview

This skill is built for product, QA, and ops workflows where a loose checklist is not enough. It helps teams create evaluation assets that can actually be reviewed, executed, scored, merged, imported into Feishu, and used for release decisions.

## Why This Exists

Many requirement artifacts are rich in intent but weak in execution. A PRD may describe what should happen, while an old workbook shows how a team used to test it, and a mind map shows category coverage without telling anyone what to actually send, where to send it, or how to judge pass or fail.

`easy-eval-test-builder` bridges that gap by turning messy source material into practical evaluation outputs with execution value.

## What It Helps You Produce

- Executable single-turn test sets
- Scripted multi-turn evaluation sets
- Feishu-ready workbook structures
- Codex-friendly scoring sheets
- Merged evaluation workbooks for ongoing requirement revisions

## What It Optimizes For

- Testability over vague completeness
- Atomic, executable cases instead of category dumps
- Clear separation of single-turn and multi-turn behavior
- Feishu-friendly output structure
- Review, execution, defect tracking, and release gating usefulness

## Repository Layout

```text
.
├── SKILL.md
├── LICENSE
├── agents/
│   └── openai.yaml
└── references/
    ├── multi-turn-schema.md
    ├── single-turn-schema.md
    └── workbook-conventions.md
```

## Key Files

### `SKILL.md`

The main skill definition. It contains:

- the workflow
- conversion rules
- single-turn vs multi-turn split guidance
- workbook output rules
- quality checks before delivery

### `agents/openai.yaml`

Metadata for display name, short description, and the default invocation prompt.

### `references/single-turn-schema.md`

Guidance for designing executable single-turn evaluation rows, including:

- recommended columns
- field intent
- split rules
- writing rules
- coverage checklist

### `references/multi-turn-schema.md`

Guidance for designing executable multi-turn conversation cases, including:

- recommended columns
- round script structure
- JSON-oriented assertion fields
- scoring guidance

### `references/workbook-conventions.md`

Conventions for building Feishu-ready workbooks, including:

- page naming
- instruction page structure
- merge rules
- Feishu-style field conventions
- change-summary guidance

## Typical Use Cases

- Turn a PRD into a reviewable and executable test set
- Split an old mixed sheet into single-turn and multi-turn pages
- Update an existing workbook against the newest requirement text
- Build a Feishu import workbook for PM, QA, or ops review
- Prepare a workbook for later Codex-assisted execution and scoring

## Suggested Usage Pattern

Use this skill when you have one or more of the following:

- a Feishu doc or wiki page
- a PRD in Markdown
- a mind map or XMind export
- an old workbook that no longer matches the latest requirement

The skill works best when the latest requirement text is treated as the source of truth and older sheets are treated as structure references rather than behavioral truth.

## Design Principles

- Read real source material first
- Prefer the latest requirement wording
- Convert broad bullets into executable units
- Do not mix single-turn generation and submission verification in one row
- Keep output useful for both humans and automation

## Publishing Notes

This repository is intentionally lightweight. It contains the skill and its reference material, without adding extra local tooling or repo-specific automation.

If you want to build on top of it later, common next steps are:

- add worked examples
- add before/after workbook samples
- add installation instructions for your preferred skill runtime
- add release notes as the skill evolves

## License

MIT. See [LICENSE](./LICENSE).
