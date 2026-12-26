# Redis in the same app

**Status** — Selected in the [development plan](../development-plan.md). Implementation pending.

## Decision

Save each request in Neon before passing its ID to Redis. On startup, reconnection or a new message, recover pending work from Neon.

## Why

A local Redis container lets one worker process jobs in order without a separate managed queue.

## Trade-off

The queue disappears when the app stops. Redis cannot wake a stopped app. An interrupted job may wait for the next message or `/status`.

## What to check

Interrupt a run before and after sending the resume. Verify recovery without duplicate deliveries. Consider an external trigger if unattended completion becomes necessary.
