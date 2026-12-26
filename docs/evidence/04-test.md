# 4. Test

[Evidence index](README.md) · [Model log](model-usage.md)

**How did we check the result?**

Record the exact command, input, expected and actual results. Include a failure and its rerun after the fix when available.

## 2026-12-26 · JF-003 · First commit checks

Codex checked the staged file list with `git ls-files` and ran `git diff --cached --check`. No whitespace errors appeared. A local Python check resolved the Markdown links, checked five draw.io diagrams and their PNG previews, and confirmed the challenge brief was unchanged.

`git check-ignore .env profile.yaml resume.pdf credentials.json` matched all four private paths. The example configuration `.env.example` remained eligible for Git. The bot and deployment workflows have yet to run.

## 2026-12-26 · JF-006 · Prompt and skill checks

`git diff --cached --check` passed. A local Python check verified the three skill headers and folder names, all twelve entries in the [prompt guide](../../prompts/README.md), relative links and the upstream license text. A scan of the instructions found no private email addresses or dependencies on the original project's local tracker and CLI paths. Live search, model calls and PDF generation remain untested.

## 2026-12-26 · JF-007 · Codex scope checks

Codex rendered and inspected the [usage diagram](../architecture/usage-modes.png) and checked that the sample job, profile and expected results reference JF-CASE-01. A fresh-session walkthrough and a comparison with the hosted bot are pending.

## Copy this for the next entry

- Date and task ID
- Goal and starting point
- Codex contribution and link to the model log
- What the developer accepted, changed or rejected and why
- Observed result, including failures or checks still pending
- Supporting file, commit, run or sanitized example
- Next action
