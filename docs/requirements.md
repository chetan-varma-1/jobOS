# What the first release needs to do

These are first-release acceptance criteria for [both modes](development-plan.md#two-ways-to-use-jobos). Codex has repository instructions. Telegram and the PDF tools are planned. Record actual results in the [evidence pack](evidence/README.md).

| ID | Feature | How we know it works |
|---|---|---|
| R1 | Remember the profile | Import YAML or answer setup questions once. Later requests reuse the profile and search preferences. |
| R2 | Find and rank jobs | Search a chosen site, remove duplicates, explain scores and gaps, then ask which roles to prepare. Skipped jobs get no drafts. |
| R3 | Prepare a resume | Accept a job link, text or selected job. Direct mode uses confirmed facts. Follow-up mode allows answers for one job or the saved profile. |
| R4 | Review and deliver | Verify claims, inspect a two-page resume and one-page letter, check extracted text and report changes and gaps. Failures remain visible. |
| R5 | Protect progress | A repeat Telegram message creates one job. After a restart, the next request can recover incomplete work. |
| R6 | Track outcomes | Download earlier files, record submissions manually and preserve the submitted version after edits. |
| R7 | Protect private data | Only the owner can use the bot. Reset shows what will be removed and waits for confirmation. |
| R8 | Suggest whom to contact | `/connect` accepts a job URL or pasted description without a profile or draft. Both apply modes include the same suggestions. Cite direct recruiter profiles and work emails, label general inboxes and provide recruiter and team LinkedIn searches. Never guess contacts or send messages. |
| R9 | Use jobOS directly in Codex | With the fictional profile and postings, rank jobs, wait for selection, draft in both modes and suggest contacts without Telegram, OpenRouter or cloud storage. A skipped gap stays open. Report missing verification steps. Keep personal inputs and results out of tracked files. |

R1, R5, R6 and R7 describe the hosted bot's state and account management. Codex uses the inputs the owner provides. R4 applies before labeling any PDF ready in either mode. Later Telegram work includes custom templates, interview practice, recurring skill gaps, Gmail suggestions, scheduled searches and supported portal updates. The first hosted release uses one private Telegram account.
