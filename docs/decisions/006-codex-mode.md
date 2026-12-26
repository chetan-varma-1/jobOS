# Using jobOS in Codex

**Decision** — Include direct Codex use in the first release alongside the planned Telegram bot. The [two modes](../architecture/usage-modes.png) use one set of prompts.

In Codex, the owner supplies a profile and job text to the relevant repository skill. Codex can return a draft in chat without the hosted application. For Telegram, Python will manage the workflow, use OpenRouter and store progress in Neon.

## Why

The owner can work on a job from the repository before the bot is deployed. Keeping the evaluation and writing rules together makes changes easier to review.

## Trade-off

Codex sessions and the bot have separate state and may have different tools. Exact wording can vary. Only report searches, reviews and PDF checks that ran. Keep private sessions out of project evidence.

## What to check

Use [JF-CASE-01](../../evaluations/README.md) in each mode. Compare supported claims, gaps, selection and follow-up behavior. Check contact sourcing and distinguish text drafts from verified PDFs.
