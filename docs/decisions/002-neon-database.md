# Neon PostgreSQL

**Status** — Selected in the [development plan](../development-plan.md). Implementation pending.

## Decision

Keep confirmed facts, workflow progress, application history, versioned text and Telegram file IDs in Neon Free.

## Why

The app can restart without losing confirmed facts. Free database usage helps protect the student credit balance.

## Trade-off

Connections may take longer after a pause. Constant polling can exhaust the free allowance. Temporary PDFs disappear when the app stops.

## What to check

Check compute hours, storage and recovery after a restart. Revisit if the free limits become too small.
