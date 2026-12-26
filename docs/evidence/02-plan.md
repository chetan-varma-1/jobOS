# 2. Plan

[Evidence index](README.md) · [Model log](model-usage.md)

**What belongs in the first month and why?**

Link the plan, diagrams and decisions. Explain a trade-off and what would change the choice.

## 2026-12-26 · JF-001 · In progress

The [build plan](../development-plan.md) and [design notes](../architecture/README.md) cover the proposed system. The [Redis decision](../decisions/003-redis-queue.md) explains why an interrupted job can wait for the next message.

Codex organized existing project information into linked documents. No commit reference is available yet.

## 2026-12-26 · JF-002 · Contact suggestions

The owner requested recruiter suggestions in both apply modes and a separate command for a job URL or pasted description. Codex reviewed step 4.5 in the ai-job-search skill and adapted its two LinkedIn searches into a [shared prompt](../../prompts/connect.md). Direct contact details require a source. See [decision 005](../decisions/005-contact-suggestions.md) and the [model log](model-usage.md).

The prompt and workflow design are available. The Telegram handler, source checks and live delivery remain to be built. No commit reference is available yet.

## 2026-12-26 · JF-007 · Direct Codex use

The owner wants to use jobOS inside Codex as well as Telegram. Codex added [requirement R9](../requirements.md) and documented [two ways to use jobOS](../development-plan.md#two-ways-to-use-jobos). The repository skills coordinate Codex requests. The planned Python backend will call OpenRouter using the same prompts. Separate session histories avoid an implicit dependency on hosted storage.

## Copy this for the next entry

- Date and task ID
- Goal and starting point
- Codex contribution and link to the model log
- What the developer accepted, changed or rejected and why
- Observed result, including failures or checks still pending
- Supporting file, commit, run or sanitized example
- Next action
