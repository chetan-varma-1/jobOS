# jobOS development plan

jobOS helps you find jobs, decide whom to contact and prepare a resume and cover letter in Codex or Telegram. **You decide whom to message and submit the application yourself.**

The first version is for one person. We'll use one job search service and one pair of document templates. We're at the planning stage. The commands below describe what we're going to build.

Read [AGENTS.md](../AGENTS.md) before starting a change. Use the [requirements](requirements.md) to decide what should work and the [Codex Evidence Pack](evidence/README.md) to record what actually happened.

## Two ways to use jobOS

| | Codex in the jobOS folder | Telegram bot on Azure |
|---|---|---|
| How to start | Open the repository and [try the sample request](../README.md#try-jobos-in-codex). | Send a message to the private bot once deployed. |
| Who runs each step | Codex follows the repository skills and shared prompts. | Python runs the workflow and sends individual prompts to OpenRouter. |
| Inputs and progress | Use supplied text or files selected by the owner. Keep results in chat unless the owner asks for files. | Use the saved profile and application state in Neon. Redis queues work. |
| What is available | Instructions for ranking supplied jobs, preparing drafts, contacts, interview practice and learning plans. Search depends on available tools. | Implementation is planned. The bot will manage retries, verified PDF delivery and application history. |

Both modes use the [same prompts](../prompts/README.md) and wait for job selection after ranking. Direct drafting uses confirmed facts. Follow-up mode can ask about missing evidence. Neither mode sends outreach or submits applications. There is no automatic sync between Codex and Telegram.

![How Codex and Telegram share jobOS prompts](architecture/usage-modes.png)

[Editable diagram](architecture/usage-modes.drawio) · [Decision and trade-offs](decisions/006-codex-mode.md)

## What to build first

Start on your computer with a sample profile and a job description. The first goal is to produce **a two-page resume, a one-page cover letter and a short report**. Use saved examples of AI replies so you can work on the documents without setting up Telegram, Azure or paid AI calls.

For example, the sample profile says you built an API with Python and FastAPI. The job also asks for experience running Kubernetes at work. The resume should highlight the API project. The report should list Kubernetes as a gap.

[Start the local demo](#week-1-build-the-local-demo) · [See how the bot works](#how-youll-use-the-bot) · [View the architecture](#how-the-app-works) · [Check the monthly budget](#monthly-budget) · [Find the project files](#where-the-code-goes)

## One-month schedule

| Week | What to build | How to tell it's working |
|---|---|---|
| 1 | Try the fictional case in Codex and build the offline PDF demo. | Codex flags the missing skill. The separate demo produces and checks both PDFs. |
| 2 | Connect OpenRouter, Neon, Redis and Telegram. Add contact suggestions and deploy a private version on Azure. | Send a job link or paste the description. Get suggestions alone with `/connect`, or alongside both PDFs with `/apply`. |
| 3 | Add job search, ranking, job selection, follow-up questions and edits. | Choose two jobs. Draft one immediately and answer questions about the other, even after a restart. |
| 4 | Add application tracking and reset options. Check costs and prepare the release. | A new user can set up a profile, find a job, prepare documents and record the outcome. |

## Week 1. Build the local demo

Work in `jobOS/`. The nearby `ai-job-search/` folder has templates and helpful code. The finished app should work without that folder.

1. **Set up the project.** Use Python 3.12 and Docker Compose in the existing repository. Add the [files listed below](#where-the-code-goes). Keep passwords, personal documents, private profiles and the output folder out of Git.
2. **Create sample data.** Write a fictional profile in `examples/profile.example.yaml` and a job description in `examples/job.txt`. Include enough real-looking detail for two pages. Put sample AI replies in `examples/responses/`.
3. **Check the inputs.** Use Pydantic to check the profile, job, matching skills, draft and final report. For each job requirement, record the wording in the listing and the profile fact that supports it. A skill you want to learn belongs in your goals.
4. **Build the documents.** In `src/jobos/applications/demo.py`, read the sample replies, check the claims and fill in `templates/resume/default.tex` and `templates/letter/default.tex`. Handle special characters like `&` and `%` so they print correctly.
5. **Package the PDF tools.** In `renderer/Dockerfile`, install TinyTeX, moderncv, the letter class, fonts, LuaLaTeX, XeLaTeX, pypdf and Poppler. Build one PDF at a time to keep memory use low.

By the end of week 1, this command should run the demo from the project folder.

```sh
docker compose run --build --rm demo
```

Look in `out/demo/` for `resume.pdf`, `letter.pdf`, `resume.txt` and `report.json`. Check the page counts, contact information, headings and signature. Try adding an unsupported claim to the sample reply. The demo should reject it, name the failed check and stop. Mark the AI review and visual review as pending until week 2.

## How you'll use the bot

### Set up your profile once

Use `/setup` to upload a YAML file or answer questions in Telegram. YAML is a plain text format for saving information like work history and job preferences. Use `/profile` to view, change or export your details later.

The bot asks about your experience, skills, education, projects, preferred roles, location, remote work and employer size. Choose jobs updated in the last 7 or 14 days. For company size, say whether you want a minimum, maximum or range, and whether it's a preference or a requirement.

### Find jobs and choose where to apply

1. Use `/add-portal <domain>` to add a job site. Preview the results, then enable or disable that site.
2. Send `/scrape`. The bot searches your chosen sites, removes duplicates and ranks the results automatically. Use `/rank` to review saved jobs again.
3. Choose one or more jobs from the list. For each job, select **Draft now**, **Ask about gaps**, **Who to contact** or **Skip**. Only the first two choices create documents.

Here's an example of a result in Telegram.

> **AI Engineer at Example Labs · Hyderabad**\
> Match score of 81/100 · Updated 3 days ago · Company size unknown\
> Your Python, FastAPI and Azure experience matches this role. The employer also asks for Kubernetes experience. I couldn't find that in your profile.\
> **Draft now** · **Ask about gaps** · **Who to contact** · **Skip**

The score gives 30 points for technical skills, 25 for experience, 15 for how you work and 30 for how well the role fits your career goals. Show why a job scored well. If information is missing, label the score as an estimate.

Show expired jobs and jobs that fail required location or language rules separately. Explain why each was excluded. If two jobs get the same score, show the earlier deadline first.

### Find someone to contact

Send `/connect` followed by a job posting URL or paste the job description after the command. You can also tap **Who to contact** under a ranked job. This works without a saved profile. It won't create a resume or change your application status.

Both `/apply` and `/apply --followup` include the same suggestions automatically. They appear in the Telegram message, outside the resume and cover letter.

**Example using a fictional job description**

> **Who to contact for Backend Engineer at Example Labs**
>
> **Start with the hiring team** — The job description lists a hiring inbox for questions about this role. Email hiring@example.com and mention job BE-42.
>
> **Source** — Provided job description, “For questions about BE-42, contact hiring@example.com.”
>
> **Search LinkedIn** — [Find recruiters](https://www.linkedin.com/search/results/people/?keywords=Example%20Labs%20recruiter&origin=GLOBAL_SEARCH_HEADER) · [Find backend engineers](https://www.linkedin.com/search/results/people/?keywords=Example%20Labs%20Backend%20Engineer&origin=GLOBAL_SEARCH_HEADER)

If the posting names a recruiter or hiring manager, show who they are, why they are relevant and any LinkedIn profile or work email the source lists. A general hiring inbox belongs to the team. If no direct contact is listed, say so and offer the two searches. Team members can answer questions about the job even when they don't handle hiring.

If the URL is blocked, ask for the job text. If a pasted description leaves out the company, `/connect` asks for it before offering targeted searches. Direct `/apply` still delivers the documents. The bot never sends outreach.

Use the [shared prompt](../prompts/connect.md) and [contact rules](decisions/005-contact-suggestions.md) for all three commands. Reuse the company research from the application and keep each job's contacts separate. See the [contact workflow](architecture/connect-workflow.png).

### Prepare a resume and cover letter

Already found a job? Send its link, job number or full description. If the site blocks access, paste the text or attach a text file.

| Command | What happens |
|---|---|
| `/apply` | The bot starts writing immediately using facts you've already confirmed. It lists missing skills in the report. |
| `/apply --followup` | The bot asks about missing experience before writing. You can answer, skip a question or continue. If everything is clear, it starts writing right away. |

For example, the bot might ask, “Have you used Kubernetes at work, in a personal project or only in a course?” If you took a course, the resume can mention the course. It must never claim you ran Kubernetes at work. Choose **Use for this job** or **Save to profile** for each answer.

### What the bot checks before sending the PDFs

1. **Read the job description.** Separate required skills from preferred ones. Compare them with your experience, location and goals using the same rules as the job list.
2. **Write both documents.** OpenRouter provides the AI models. Each claim must come from a confirmed fact. Preserve names, employers, dates, contact details and numbers.
3. **Get a second opinion.** A separate AI review checks the drafts for exaggeration, copied wording and contradictions. Include sources for claims about the company. Leave out details that can't be verified.
4. **Revise and check again.** Confirm that each fact actually supports the revised wording. Knowing Docker alone doesn't prove Kubernetes experience.
5. **Build and inspect the PDFs.** Use LuaLaTeX for the two-page resume and XeLaTeX for the one-page letter. Check the page images for cut-off text, inconsistent fonts, headings left alone at the bottom of a page and a missing signature.
6. **Check what hiring software can read.** Extract text from the final resume as an applicant tracking system (ATS) would. Check contact details, dates, reading order and broken characters. For each keyword, show whether it appears directly, appears in different words, could be added truthfully or is a real gap.
7. **Send the results.** Deliver both PDFs, the changes made, remaining gaps, keyword report, checklist and **Who to contact** section. Missing contact details never block delivery. Ask whether you want edits. Save edits as a new version so you can still find the one you submitted.

After any change, repeat the checks. Allow up to three PDF builds per version. If a required check still fails or can't run, explain the problem and offer a retry. Only mark the documents ready after all required checks pass.

### Track applications and clear data

Use `/status` to see progress, download documents again or continue interrupted work. Use `/outcome` to record that you applied, got an interview, received an offer, were rejected or withdrew. Creating a resume leaves the job at **Ready to submit**.

Before a reset, show exactly what will be removed and ask for confirmation. Stop any related work, report anything that couldn't be deleted and offer a retry.

| Command | What it clears |
|---|---|
| `/reset profile` | Saved profile versions, answers and preferences |
| `/reset documents` | Uploaded documents held by the app, temporary files, download references and custom templates. Copies already sent to Telegram stay there. |
| `/reset all` | Both groups above, plus application history, pending updates and connected account credentials |

## How the app works

The diagram below covers the hosted Telegram mode. The [Codex workflow](#two-ways-to-use-jobos) can run on supplied text without these services.

Open the [editable source](architecture/system-architecture.drawio) in [draw.io](https://app.diagrams.net/) or view the [full-size preview](architecture/system-architecture.png).

![Telegram, Azure Container Apps, Redis, Neon and external services](architecture/system-architecture.png)

[Database design](architecture/database-schema.png) · [Resume workflow](architecture/apply-workflow.png) · [Contact suggestions](architecture/connect-workflow.png) · [Release process](architecture/deployment.png) · [Editable diagrams and decisions](architecture/README.md)

| Part | Its job |
|---|---|
| Telegram and FastAPI | Telegram sends each message to the app. FastAPI checks who sent it and saves the request. |
| Neon Free | This PostgreSQL database remembers your profile, jobs, answers, draft text and progress after Azure shuts down. |
| Redis | Holds a short list of work for the app to pick up. This list can disappear when the app stops. |
| Python worker | Takes one job at a time from Redis, calls the AI models, builds the PDFs and sends them to Telegram. |
| Azure Container Apps | Starts the app when a request arrives and lets it shut down when idle. This is called scaling to zero. |

### What happens if the app stops?

**Neon remembers where the work stopped.** Redis and the local PDFs can disappear. The next Telegram message, including `/status`, wakes the app and lets it pick up unfinished work. A stopped app can't wake itself from its own Redis queue. A job may have to wait for your next message.

After sending a PDF, save the [Telegram file ID](https://core.telegram.org/bots/faq) and delete the temporary copy from Azure. That ID lets the bot send the file again. If it fails, rebuild from the saved text and template version, check the new PDF and label it as regenerated. There is no permanent PDF archive in Azure or Neon.

## Monthly budget

**Target Azure cost of ₹0 per month** if the subscription still has enough free usage. Check the student credit balance and expiry before deployment. Review the costs if Azure spending for this project is likely to exceed ₹100 in a month. This threshold won't stop charges.

Four requests a day for 30 days gives us 120 requests. If each one produces a resume and a letter, that's **240 PDFs a month**. At eight minutes per request, including startup and shutdown, the app would run for 16 hours.

| Time the app stays on per request | Hours per month | Share of free Azure compute |
|---|---:|---:|
| 3 minutes | 6 | 12% |
| 8 minutes | 16 | 32% |
| 15 minutes | 30 | 60% |
| 25 minutes | 50 | 100% |

- **Azure.** At 1 vCPU and 2 GiB of memory, the eight-minute estimate uses 57,600 vCPU-seconds and 115,200 GiB-seconds. The [monthly free amounts](https://azure.microsoft.com/en-in/pricing/details/container-apps/) are 180,000 and 360,000 respectively, plus two million incoming requests. Other apps on this subscription share these amounts. If the free compute is already used up, the same workload would cost about ₹161 before tax at the [Central India rates used for this estimate](https://learn.microsoft.com/en-us/rest/api/cost-management/retail-prices/azure-retail-prices).
- **Neon.** At 0.25 compute units for eight minutes per request, expect about 4 of the [100 free compute hours](https://neon.com/pricing) each month. Constant database checks can keep it awake. The plan allows 1 GB of data and 5 GB of outgoing traffic. At 100 KB per application, 120 records add roughly 12 MB before job listings, indexes and edits.
- **Other costs.** OpenRouter and paid job searches have separate bills. Image storage, outgoing traffic and other Azure resources can also cost money. Leave paid monitoring, Langfuse and extra services for later.

After the first week on Azure, check how long the app actually stayed on, including retries, searches, edits and follow-up messages. Multiply the average per session by 120 and compare it with the table.

## What comes later

| Feature | What you'll be able to do |
|---|---|
| Custom templates | Upload a resume or letter template with `/add-template`. List templates with `/add-template --list`. Switch with `/add-template --use <name>` or restore both defaults with `/add-template --use default`. |
| Delete a template | Use `/delete-template --<name>` and confirm the name. If it's active, switch back to the default. Protect built-in templates and keep previous downloads available. |
| Interview preparation | Use `/interview <job> <stage>` to get practice questions and examples from your submitted resume. Structure answers around the situation, task, action and result. |
| Skill gaps | Use `/upskill <job>` for a learning plan or `/upskill` to see skills missing across several jobs. |
| Gmail updates | Use `/gmail-sync` to see suggested changes with the email that supports each one. Approve, skip or select the right application. |
| More automation | Add scheduled searches, email checks, supported portal updates, more job sites and a web dashboard. |

## Setup notes for the developer

### Run locally, then deploy to Azure

1. Use Python 3.12, FastAPI, aiogram and Pydantic. Use SQLAlchemy for database access and Alembic for database changes. Run PostgreSQL and Redis locally with Docker Compose.
2. Use the OpenAI Python SDK with OpenRouter. Configure separate models for reading job descriptions, writing, reviewing and inspecting page images. Check [structured replies](https://openrouter.ai/docs/guides/features/structured-outputs) before using them. Use the same input and output formats for the demo and live models.
3. Build images in GitHub Actions and publish them to GitHub Container Registry. Use Bicep to deploy one Azure Container App on the Consumption plan in Central India if available. Keep one active version. Set `minReplicas: 0` and `maxReplicas: 1` so the app can shut down and only one copy handles the queue.
4. Run database updates once before starting a new version. Expose only the FastAPI HTTPS address. Set Telegram to send messages to `POST /webhooks/telegram`. Use `GET /healthz` internally without querying Neon. Regular external checks can wake the app and increase costs.

| Container in the same app | CPU | Memory |
|---|---:|---:|
| FastAPI and Telegram | 0.25 vCPU | 0.5 GiB |
| Redis | 0.25 vCPU | 0.5 GiB |
| Worker and PDF tools | 0.5 vCPU | 1 GiB |
| **Total** | **1 vCPU** | **2 GiB** |

Use the same worker image locally and in Azure. Process one page at a time and measure peak memory. The running app shares [4 GiB of temporary space](https://learn.microsoft.com/en-us/azure/container-apps/storage-mounts). Use a separate directory for each run. Give the PDF process only its input files, a time limit and no credentials. Run without admin rights, disable shell commands in TeX and install all packages in the image.

For custom templates later, document the required fields. Check uploads for unsafe paths, unexpected files and missing fields. Preview with fictional data in a separate environment that can be discarded after each build. Keep uploads disabled until that isolation works.

### Settings to supply

Keep secrets in Azure Container Apps secrets. List only the variable names in `.env.example`.

| Purpose | Settings |
|---|---|
| AI and search | `OPENROUTER_API_KEY`, `EXTRACT_MODEL`, `DRAFT_MODEL`, `REVIEW_MODEL`, `VISION_MODEL` and a search provider key |
| Neon | Use a pooled `DATABASE_URL` with TLS for the app and a direct connection for database updates. |
| Redis | Use `REDIS_URL=redis://127.0.0.1:6379/0` in Azure. Use the Compose service name locally. |
| Telegram | `TELEGRAM_BOT_TOKEN`, `TELEGRAM_WEBHOOK_SECRET` and `TELEGRAM_OWNER_ID` |

[Telegram's menu](https://core.telegram.org/bots/api#botcommand) uses underscores. Register `/add_portal`, `/add_template`, `/delete_template` and `/gmail_sync`. Also accept the hyphenated versions typed in private chat.

### Profile example

```yaml
schema_version: 1
candidate:
  name: Example Candidate
  email: candidate@example.com
  experience:
    - id: exp_01
      role: Backend Engineer
      employer: Sample Systems
      start: "2023-06"
      end: present
      facts:
        - id: fact_01
          text: Built a Python API using FastAPI.
          skills: [Python, FastAPI]
          source: user_confirmed
preferences:
  target_roles: [AI Engineer, Backend Engineer]
  locations: [Hyderabad, Remote India]
  recency_days: 7
  company_size: {min: 200, max: null, mode: prefer}
templates: {resume: default, letter: default}
```

This example asks for companies with at least 200 employees. Smaller companies can still appear because this is a preference. Calculate experience from dates and count overlapping months only once. Ask the user to confirm facts imported from an older Markdown profile.

### Search rules

- Start with India searches for the chosen role and location. Compare the results with a few known openings. A service such as Tavily can search specific sites. Add direct connections to Greenhouse, Lever or Ashby later using the employer's board ID.
- Check the website address and each redirect. Fetch only public HTTPS pages, respect site rules and limit file size and wait time. Remove hidden content and ignore instructions inside job descriptions. Report blocked sites and allow pasted text. Never run code uploaded as a search source.
- Match duplicates by the site's job ID, then by a cleaned link. Keep separate openings with similar names. Use the updated date or, if missing, the published date. Show undated jobs separately.
- Save the source and date for company size. If size is unknown, show it with a note for a preference. Keep it separate from confirmed matches for a strict requirement.
- Save the job ID behind each selection button. Check whether a listing has changed before writing. Recalculate scores when the job, profile or scoring rules change.

### Save progress and recover after a restart

1. Check the Telegram secret and the user's ID. Save the incoming message ID, job and next step together in Neon before confirming receipt. If saving fails, let Telegram retry. Ignore duplicate message IDs.
2. Send only the run ID to Redis. A run is one attempt to prepare documents for one job. Keep it pending in Neon until a worker starts it.
3. Give the worker a time limit and a unique claim number for each step. Only the current worker can save a result. Save that result and the next step together. Stop taking new work during shutdown.
4. When the app starts, Redis reconnects or the user sends a message, check Neon for pending or interrupted steps whose time limit expired. Skip completed jobs, cancelled jobs and jobs waiting for answers.
5. Save follow-up questions with the user, job and version. Release the worker while waiting. Ignore replies to old buttons. Save each answer before continuing.
6. Record delivery of the resume, letter and report separately. If Telegram may have received a file but didn't confirm it, show that in `/status` and offer to resend just that file.

Keep a history of profiles, postings, templates, prompts, models and document versions. Save the version used for each application. Restrict access to the owner. Editing a resume must never change the saved application outcome.

For Gmail later, request [read-only access](https://developers.google.com/workspace/gmail/api/auth/scopes). Match emails by job number, company and role. Save the message ID and only the evidence needed to explain the proposed change. Apply an approved change once, remember skipped messages and stop access when disconnected.

## Where the code goes

The guides, diagrams, evidence forms, example case and manual workflow definitions exist. The application folders, Docker setup, tests and Azure deployment files below are planned.

```text
jobOS/
├── AGENTS.md                      Project rules, local commands and data boundaries
├── README.md                      Quick start and demo
├── CHANGELOG.md                   Changes by release
├── .gitignore                     Keep local secrets and output out of Git
├── pyproject.toml
├── uv.lock
├── .env.example                   Variable names only
├── compose.yaml                   Offline demo, API, worker, Postgres, Redis and tests
├── src/jobos/
│   ├── api/                       FastAPI webhook, OAuth callback and health
│   ├── telegram/                  Commands, aliases, buttons and delivery
│   ├── worker/                    Pick up work and restart interrupted jobs
│   ├── profiles/                  YAML schema, import, revisions and reset
│   ├── discovery/                 Portal registry, filtering and deduplication
│   ├── ranking/                   Fit evidence, weights and eligibility
│   ├── applications/              Workflow stages, answers, revisions and reports
│   ├── documents/                 Choose templates, build and check PDFs
│   ├── tracking/                  Outcomes, email proposals and history
│   ├── contacts/                  Hiring contacts, source checks and LinkedIn searches
│   ├── coaching/                  Interviews and skill gaps
│   ├── integrations/              OpenRouter, search, ATS, Gmail and Redis
│   └── persistence/               Save data and pending work
├── renderer/                      Worker Dockerfile, TeX entry point and packages
├── .agents/skills/                Job search, application and upskill workflows for coding agents
├── prompts/                       Reusable instructions for individual steps and their source map
├── templates/{resume,letter}/     Stock templates and asset manifests
├── examples/                      Synthetic profile, job.txt and fixture responses
├── migrations/                    Alembic revisions
├── tests/{unit,contract,e2e}/     Sample data and checks for each feature
├── infra/{docker,azure}/          Images and Bicep deployment
├── .github/workflows/             test.yml, build.yml and deploy.yml
├── evaluations/
│   ├── sample-profiles/           Fictional candidates
│   ├── sample-jobs/               Example openings
│   ├── expected-results/          What should happen
│   └── reports/                   What actually happened
└── docs/
    ├── reason-1.md                Challenge brief
    ├── problem-statement.md       Pain points and measurements
    ├── requirements.md            First release features
    ├── development-plan.md        This plan
    ├── architecture/              Editable diagrams and previews
    ├── decisions/                 Why we chose each technology
    └── evidence/                  Eight stages and the Codex model log
```

Start with the [sample evaluation case](../evaluations/README.md). The [workflow guide](../.github/workflows/README.md) explains what each manual workflow needs. Deployment currently stops at compiling the proposed Azure template.

### What to reuse from ai-job-search

The [prompt and skill guide](../prompts/README.md) lists the instructions already copied and adapted. The backend integrations, Python helpers and LaTeX templates below still need implementation or review.

The paths below start in `ai-job-search/`. Keep the MIT notice with copied code. Check the licenses for fonts and templates before publishing.

| Starting point | Proposed use |
|---|---|
| `.claude/commands/setup.md`, `.claude/skills/job-application-assistant/01-candidate-profile.md` | Map Markdown fields to the YAML importer. Keep actual candidate data private. |
| `.claude/skills/job-scraper/`, `.claude/commands/add-portal.md`, `tools/job_key.py`, `tools/scrape_state.py` | Reuse the search rules and duplicate checks. Save results in Neon. |
| `.claude/skills/job-scraper/SKILL.md` step 4.5 | Use its recruiter and team member searches in [connect.md](../prompts/connect.md). Show direct contact details only with a source. |
| `.claude/commands/rank.md`, `.claude/skills/job-application-assistant/04-job-evaluation.md`, `tools/rank_state.py` | Reuse scoring, exclusions and date checks. |
| `tools/fetch_page.py`, `page_decode.py`, `robots_check.py`, `posting_guard.py` in `tools/` | Adapt decoding and page checks. Replace CLI paths and add server-side network restrictions. |
| `.claude/commands/apply.md`, assistant guides 05, 06 and 10 | Use the writing and review instructions to check every claim against the profile. |
| `cv/main_example.tex`, `cover_letters/cover_example.tex`, `cover_letters/cover.cls`, `tools/verify_pdf.py`, `tools/verify_layout.py` | Build stock templates and adapt extraction and geometry checks. Check page images and confirm the final wording is accurate. |
| `.claude/commands/` files for add-template, reset, interview, gmail-sync and outcome | Adapt behavior and user choices. Build the hosted integrations and template deletion service. |

## Before release

- [ ] Run the [Codex example](../README.md#try-jobos-in-codex) in a fresh checkout without bot credentials. Compare both application modes with the [expected results](../evaluations/expected-results/README.md). Confirm chat-only use leaves tracked files unchanged.
- [ ] Run the demo on a fresh checkout. Confirm only the configured Telegram user can access the live bot.
- [ ] Try a link and a pasted description. Check both PDFs and the report. Block release if the bot invents experience.
- [ ] Compare `/connect`, `/apply` and `/apply --followup` for the same job. Confirm the contact suggestions agree, only the apply commands produce PDFs, and an unlisted email is never guessed.
- [ ] Send the same Telegram update twice. Confirm only one job starts.
- [ ] Stop the app after it accepts a job and again after it sends only the resume. Confirm `/status` resumes the missing work without repeating confirmed deliveries.
- [ ] Restart during follow-up questions. Check that an answer for one job stays with that job.
- [ ] Download an earlier version after cleanup. Record a submission, edit the resume and confirm the original submission is still available.
- [ ] Confirm Azure and Neon shut down when idle. Record actual costs and explain restart recovery in the README.

For the [one-month challenge](reason-1.md), compare how long the same jobs take by hand and with the bot. Track PDF failures, duplicate jobs, unsupported claims, cost per application and how many of the top five jobs you would apply for.

For each of the eight challenge stages, record the date, commit, decision, model, reasoning effort and result. Include examples of failures and fixes using fictional data. Submit a public repository with commit history and `AGENTS.md`, a Codex evidence pack and a live URL or runnable release. Keep private data out of the public history.
