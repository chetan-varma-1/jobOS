# Working on jobOS

jobOS helps one person find roles and prepare an honest resume and cover letter in Codex or Telegram. The user chooses the jobs and submits each application.

## When someone uses jobOS in Codex

For a job search or application request, follow the [skill and prompt guide](prompts/README.md). Read the matching `SKILL.md` and only the shared prompts needed for the request. Recognize plain language and jobOS command names in chat. Keep the application workflow separate from repository development.

- Use the profile, postings and history the user supplies or designates. Return results in chat by default. Save private files only on request under an agreed private location such as `private/` or `out/`. Do not add personal sessions to Git, the changelog or challenge evidence.
- Use Codex for the requested task without requiring the hosted bot or OpenRouter. Do not assume access to Telegram state. If a tool or a required check is unavailable, state the limitation and return any useful partial results.
- For a request to change jobOS itself, follow the development instructions below. The product rules apply in both modes.

## Before starting development

1. Read [the challenge brief](docs/reason-1.md) and the relevant part of [the development plan](docs/development-plan.md). The brief defines the submission and judging criteria. Keep it unchanged unless the owner asks to update it.
2. Check the actual files and Git history if available. The plan describes future work too. Pick the smallest change that demonstrates the requested behavior.
3. Choose a Codex model and reasoning effort suited to the work when you can control them. A wording change usually needs less thought than deciding how to recover an interrupted job. Record what you actually used and why.

## What to update as you work

Update the relevant files alongside the change. A single task can cover several stages. Link to the same result instead of repeating it.

| When this changes | Update |
|---|---|
| The problem, who it affects or the manual baseline | [Problem statement](docs/problem-statement.md) and [Understand](docs/evidence/01-understand.md) |
| A feature, command, release target or success condition | [Requirements](docs/requirements.md), [plan](docs/development-plan.md) and [Plan](docs/evidence/02-plan.md) |
| How data moves, a service choice, cost or recovery behavior | The relevant [diagram](docs/architecture/README.md), its preview, the plan and a numbered note in `docs/decisions/` with the choice, reason and downside |
| Working code or a user-visible fix | [Build](docs/evidence/03-build.md) and [Changelog](CHANGELOG.md) under Unreleased |
| Checks, failures or fixes | [Test](docs/evidence/04-test.md) with actual results. Keep fictional examples and reports in [evaluations](evaluations/README.md). |
| A review finding or decision | [Review](docs/evidence/05-review.md) with the impact, action and follow-up |
| Setup, commands or examples | [README](README.md) and [Document](docs/evidence/06-document.md) |
| A release or deployment | [Ship](docs/evidence/07-ship.md), README and changelog with the working URL or release, commit and run instructions |
| A repeated task becomes automatic | [Automate](docs/evidence/08-automate.md) with the workflow and a real run link |

## Keep the Codex Evidence Pack accurate

- For each meaningful Codex task, add a dated entry to the appropriate [stage](docs/evidence/README.md) and [model log](docs/evidence/model-usage.md). Use one task ID in both places. Update the index when a stage's status changes.
- State the goal, what Codex did, what you checked or changed yourself and the observed result. Link a file, diff, commit, run or sanitized screenshot. Include failures and important changes of direction.
- Keep Codex development choices separate from OpenRouter calls inside jobOS. If the model, effort or commit is unavailable, say so. Never invent settings, timings, results or links. Add commit references once they exist.
- Mark work as planned, in progress or verified based on evidence. A checklist, workflow definition or proposed command alone does not prove anything ran.
- Keep the eight stage names as our working labels. The brief names only the first and last. Follow any official naming the owner supplies later.

## Backend development standards

Apply these rules to every backend change and check them during code review.

- **Object-oriented programming (OOP).** Keep related state and behavior together. Encapsulate business rules in focused classes and prefer composition over inheritance.
- **SOLID principles.** Give each class one responsibility. Design services so new implementations can extend behavior and safely replace existing ones. Keep interfaces small and inject dependencies so business logic depends on abstractions. For example, a resume drafter should accept a model client that can use OpenRouter in production or saved replies in tests.
- **Pydantic for validation.** Use Pydantic to validate configuration, YAML profiles, API payloads, Telegram updates and structured model responses before the application uses them. Report invalid fields clearly.
- **Dataclasses for value objects.** Use Python's `@dataclass` for internal objects that group already validated values, such as a match score and its supporting facts. Use `frozen=True` when the values should stay fixed. A standard dataclass does not validate types at runtime.

## Product rules

- For job search, application preparation, interview practice and skill gaps, use the matching [local skill and prompts](prompts/README.md). Use only available tools and report missing checks. Never load a personal profile or application history from a neighboring project.
- When a user sends `/connect` with a posting URL or pasted job description, follow [the contact prompt](prompts/connect.md) and return the suggestions directly. For `/apply` and `/apply --followup`, use that same prompt to add a separate “Who to contact” section to each job's report. Never invent a recruiter, guess an address or send outreach.

- Use plain English and the word **resume**. Preserve upstream filenames when pointing to existing examples.
- Draft only from confirmed facts. Missing experience stays in the gap report. Ask questions only in follow-up mode. Never treat a generated resume as a submitted application.
- In the Telegram backend, keep Redis and PDFs temporary. Save progress in Neon before acknowledging work. Preserve the ability to continue after a restart. Revisit the [monthly budget](docs/development-plan.md#monthly-budget) when changing resources.
- Use fictional examples in public files. Keep real resumes, emails, tokens, credentials and private transcripts out of Git and the evidence pack. Retain attribution for reused code and templates.

## Before handing off

Describe what changed, which checks actually ran and what remains open. Keep the [submission checklist](docs/evidence/README.md#submission-checklist) current. The challenge needs a public GitHub repository with meaningful commit history and this file, a Codex Evidence Pack, and either a working URL or a runnable release.
