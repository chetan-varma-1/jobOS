# Who to contact about a job

**Decision** — Use [one prompt](../../prompts/connect.md) for `/connect`, `/apply` and `/apply --followup`. Bring contact suggestions into the first release.

## Why

A candidate may want to ask about a role before preparing documents. A candidate who has already prepared a resume should receive the same information without running another command.

The existing ai-job-search skill generates recruiter and team searches for selected fit scores. Here, an explicit request is enough to get suggestions. A direct email or profile needs evidence from the job description or employer.

## How to build it

1. Send a URL or pasted description through the same job reader used for applications. Standalone `/connect` skips profile lookup, scoring, document generation and tracking. A shortlist button can reuse the selected posting.
2. Use the job description and public employer sources only. Do not pass the candidate's private profile to this step. During either application flow, reuse the company research and extract contact suggestions once per posting version.
3. Ask for structured fields in the existing model call where possible. For each contact keep the name or team, role, relationship to this opening, channel, exact source text, source link if available and date checked. Treat a pasted description as user-provided evidence.
4. In Python, check each direct link or address against the cited text. Check that the surrounding words identify its owner and purpose. Accept a direct LinkedIn profile only on the LinkedIn domain with an individual profile path. Reject unsupported details. Generate the two search URLs from the employer and role with a URL encoder.
5. Send a separate Telegram section. If contact research fails, provide search links where possible. A missing contact must never block the documents, trigger a new draft or change the application status.

## What to check

Use a fictional named recruiter, a general recruiting inbox, a posting without contacts and a description with no company. Verify that the same job gets the same suggestions in all three commands. Check that names and emails are never guessed. When the user selects several jobs, keep each suggestion with the correct job.
