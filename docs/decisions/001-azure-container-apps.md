# Azure Container Apps

**Status** — Selected in the [development plan](../development-plan.md). Implementation pending.

## Decision

Use a single Container App on Consumption with zero to one running copy. Package the API, Redis and Python worker with its PDF tools together.

## Why

The bot gets only a few requests each day. It can start on demand and run the required fonts and LaTeX tools.

## Trade-off

The first request may take longer. HTTP scaling can interrupt background work. The cost estimate depends on free usage still being available.

## What to check

Measure startup, completion time and memory for real requests. Revisit the design if work regularly stops before delivery.
