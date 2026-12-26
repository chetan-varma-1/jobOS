# 6. Document

[Evidence index](README.md) · [Model log](model-usage.md)

**Could another person run the project?**

Link a README or guide change and record what happened when someone followed the steps from a fresh checkout.

## 2026-12-26 · JF-001 · In progress

The [README](../../README.md) identifies the planning stage. A working quick start and clean checkout demonstration are pending.

Codex organized existing project information into linked documents in the first commit, `75beb64`.

Codex checked all 119 local Markdown links in the initial documentation and found no broken targets. It also checked that the draw.io connectors refer to existing shapes and reviewed the new PNG previews. These checks cover documentation only.

## 2026-12-26 · JF-002 · Contact suggestions

Codex added an example to the [bot guide](../development-plan.md#find-someone-to-contact) and reviewed the [contact](../architecture/connect-workflow.png) and [application](../architecture/apply-workflow.png) previews produced with draw.io MCP. The examples use fictional data. No Telegram interaction was run. See the [model log](model-usage.md).

## 2026-12-26 · JF-004 · Project name

The owner chose **jobOS** for the repository and project. Codex updated the [README](../../README.md), [development plan](../development-plan.md), deployment output name and [five diagrams](../architecture/README.md). The planned Python import name is `jobos`. The original commit `75beb64` is still in the local history.

## 2026-12-26 · JF-005 · Backend development standards

The owner requested consistent backend design and validation rules. Codex added [backend development standards](../../AGENTS.md#backend-development-standards) covering OOP, SOLID, Pydantic validation and dataclasses for internal values. The first backend review will check how the code applies these rules.

## 2026-12-26 · JF-006 · Reuse application prompts and skills

The owner requested reusable instructions from ai-job-search. Codex selected the committed sources at `be72951` to keep local profile edits private. The [source map](../../prompts/README.md) links three adapted skills and twelve prompts, including the existing contact prompt. Automatic ranking, explicit job selection and optional follow-up questions follow the jobOS plan. See the [checks](04-test.md) for the limits of this review.

## 2026-12-26 · JF-007 · Codex quick start

Codex added a [fictional walkthrough](../../README.md#try-jobos-in-codex) and a [diagram](../architecture/usage-modes.png) showing the two modes. The [agent instructions](../../AGENTS.md#when-someone-uses-jobos-in-codex) separate personal requests from development work so private sessions stay out of the evidence pack.

## Copy this for the next entry

- Date and task ID
- Goal and starting point
- Codex contribution and link to the model log
- What the developer accepted, changed or rejected and why
- Observed result, including failures or checks still pending
- Supporting file, commit, run or sanitized example
- Next action
