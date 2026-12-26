# jobOS

Use jobOS in **Codex** or, once the bot is built, in **Telegram**. Compare openings, see where your experience fits, draft a resume and cover letter, and find people to contact. You choose the roles and submit applications yourself.

## Try jobOS in Codex

Open the `jobOS` folder in Codex. Paste this request to try the [fictional example](evaluations/README.md) without setting up Telegram, Azure, Neon, Redis or OpenRouter.

> Use the job-application-assistant skill for /apply on JF-CASE-01. Read the sample profile and job from evaluations/. Use only the supplied files. Show the drafts, gaps, contacts and pending checks in chat.

Look for FastAPI in the draft and production Kubernetes experience in the gaps. Change `/apply` to `/apply --followup` to try answering or skipping the gap question. For your own job, paste the description and point Codex to a profile you choose, such as `private/profile.yaml`.

| Ask Codex | What to expect |
|---|---|
| Use job-scraper to rank these two postings against my profile. | A shortlist with reasons and a pause for your selection. |
| Use job-application-assistant for /connect on this posting. | Sourced contacts or LinkedIn searches. No profile needed. |
| Use upskill to compare these roles with my profile. | Recurring gaps and a study plan. |

These are requests you can type in chat. The [skills and prompts](prompts/README.md) provide instructions. Live searches depend on available tools. The Telegram backend and PDF renderer are still planned. Treat text as a draft until every required check has run.

## Project guides

The [development plan](docs/development-plan.md) covers both modes and the separate offline PDF demo.

- [Problem and measurements](docs/problem-statement.md)
- [First release requirements](docs/requirements.md)
- [Architecture and decisions](docs/architecture/README.md)
- [Prompts, coding agent skills and their sources](prompts/README.md)
- [Evaluation examples](evaluations/README.md)
- [Challenge brief](docs/reason-1.md) and [Codex Evidence Pack](docs/evidence/README.md)
- [Contributor instructions](AGENTS.md) and [change history](CHANGELOG.md)
