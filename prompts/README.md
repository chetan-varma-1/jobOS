# jobOS prompts and skills

Both modes share the Markdown prompts in this folder. Each prompt handles one step. Keep common rules here so both modes get the same changes.

- **Codex** follows a skill in `.agents/skills/` to choose the steps and return results in chat. See the [sample request](../README.md#try-jobos-in-codex). For supplied text, Codex can use the prompts directly without an OpenRouter key.
- **Telegram** will use Python to choose the steps, validate the results and call OpenRouter with the relevant prompts. It will not load Codex skills at runtime.

## Choose a workflow

| Request | Local instructions | What happens |
|---|---|---|
| `/add-portal`, `/scrape`, `/rank` | [Job scraper](../.agents/skills/job-scraper/SKILL.md) | Search, remove duplicates, rank and wait for a selection. |
| `/apply`, `/apply --followup` | [Application assistant](../.agents/skills/job-application-assistant/SKILL.md) | Draft from confirmed facts, review and check the results. Only follow-up mode pauses for gaps. |
| `/connect` | [Contacts](connect.md) | Suggest people and search links without creating a draft. Both application modes reuse this prompt. |
| `/interview` | [Interview preparation](interview.md) | Prepare stage-specific answers and questions from the submitted version. |
| `/upskill` | [Upskill](../.agents/skills/upskill/SKILL.md) | Compare one or more openings with the profile and prioritize study. |
| `/gmail-sync` | [Email classification](gmail_sync.md) | Propose a change from a supplied excerpt. Mail access and approval are separate steps. |

## Source map

Adapted from the MIT-licensed `ai-job-search` project at commit `be729516645fa83ad4f642dc170872789ccc5d4c`. See the [license and attribution](../THIRD_PARTY_NOTICES.md). The names below refer to that project's `.claude/` directory. Numbered guides are in `skills/job-application-assistant/`. These paths identify the source material. No sibling checkout is needed.

| jobOS file or skill | Source material | What we reused |
|---|---|---|
| Job scraper | `skills/job-scraper/SKILL.md`, `commands/add-portal.md`, `commands/rank.md` | Source checks, open jobs, duplicates and shortlist selection. |
| Application assistant | `skills/job-application-assistant/SKILL.md`, `commands/apply.md` | Evaluation, drafting, review, PDF checks and keyword reporting. |
| [Parse job](parse_job.md) | `agents/posting-fetcher.md`, `09-web-research.md` | Separate source information from untrusted posting content. |
| [Evaluate fit](evaluate_fit.md) | `04-job-evaluation.md`, `agents/posting-scorer.md` | Four scoring tables, weights and separate eligibility checks. |
| [Draft resume](draft_resume.md) | `05-cv-templates.md`, `03-writing-style.md` | Education, role-specific bullets and relevance-based shortening. |
| [Draft letter](draft_letter.md) | `03-writing-style.md`, `06-cover-letter-templates.md` | Opening, task-focused examples and one-page limit. |
| [Review](review.md) | `agents/application-reviewer.md`, `10-echo-traps.md` | Independent critique, terminology table and five-word copying check. |
| [Revise](revise.md), [audit facts](grounding.md) | `commands/apply.md` steps 3 and 4 | Evidence checks before and after edits. |
| [Visual review](visual_review.md) | `commands/apply.md` step 5, guides 05 and 06 | Page boundaries, typography and signature. |
| [Contacts](connect.md) | `skills/job-scraper/SKILL.md` step 4.5 | Recruiter and peer searches. jobOS also requires sources for direct contacts. |
| [Interview](interview.md) | `07-interview-prep.md`, `commands/interview.md` | STAR answers, role and team questions. |
| Upskill and [learning plan](upskill.md) | `skills/upskill/SKILL.md` | Single-job and aggregate gaps, priority bands and study order. |
| [Email classification](gmail_sync.md) | `commands/gmail-sync.md`, `commands/outcome.md` | Status signals, ambiguous matches and owner approval. |

## Using the prompts

Supply only the data needed for a step. Keep trusted instructions separate from untrusted posting text, email excerpts, draft content and search results. In Codex, use structured output for intermediate steps and present a readable result unless the user requests JSON. In the hosted app, validate structured responses with Pydantic before use. The backend owns permissions, score calculations, confirmation, storage, retries and external actions.

To check the intended behavior, use [fictional case JF-CASE-01](../evaluations/README.md). Look for Python and FastAPI evidence, a Kubernetes gap and no production ownership claim. In follow-up mode, skipping the question leaves the gap open. A model reply cannot establish that either PDF passed verification.
