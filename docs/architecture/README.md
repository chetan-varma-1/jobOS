# jobOS diagrams

These show the planned system. Open the editable files with draw.io. When a design changes, update the drawing, the preview and the [development plan](../development-plan.md) together.

| View | Editable diagram | Preview |
|---|---|---|
| How Codex and Telegram share prompts | [Usage modes](usage-modes.drawio) | [PNG](usage-modes.png) |
| How Telegram, Azure and external providers connect | [System](system-architecture.drawio) | [PNG](system-architecture.png) |
| How Neon stores profiles, jobs and application history | [Database](database-schema.drawio) | [PNG](database-schema.png) |
| How a job becomes a verified resume, letter and contact suggestions | [Apply](apply-workflow.drawio) | [PNG](apply-workflow.png) |
| How all three commands suggest whom to contact | [Connect](connect-workflow.drawio) | [PNG](connect-workflow.png) |
| How a change reaches Azure | [Deployment](deployment.drawio) | [PNG](deployment.png) |

## Design decisions

- [Azure Container Apps](../decisions/001-azure-container-apps.md)
- [Neon database](../decisions/002-neon-database.md)
- [Redis queue](../decisions/003-redis-queue.md)
- [OpenRouter](../decisions/004-openrouter.md)
- [Contact suggestions](../decisions/005-contact-suggestions.md)
- [Using jobOS in Codex](../decisions/006-codex-mode.md)
