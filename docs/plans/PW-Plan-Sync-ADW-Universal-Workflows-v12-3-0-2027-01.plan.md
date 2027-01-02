---
title: Plan - Chore: Sync ADW Universal Workflows v12.3.0
ticket: https://app.notion.com/p/PW-Plan-Chore-Sync-ADW-Universal-Workflows-v12-3-0-4490b9c6786f818fa2f1c589361d6463
status: planned
priority: 
state: 
due: 
appetite: S
version: 
impact: 
dependsOn: 
devTicketKey: PW:PW-Plan-Sync-ADW-Universal-Workflows-v12-3-0-2027-01
agent: Gemini
---
# Sync ADW Universal Workflows v12.3.0

## Summary

Pin `.github/workflows/plan-check.yml` and `.github/workflows/ticket-done.yml` to `AI-Dev-Workflow@v12.3.0` with single-quoted `workflow-ref: 'v12.3.0'` for PR https://github.com/AaronPG095/my-minimalist-portfolio/pull/24.

## Context

- Upstream `AI-Dev-Workflow` tagged `v12.3.0` with quoted `workflow-ref` rendering and fail-closed verification fixes.
- Existing build/test CI checks on this PR already pass.

## Open questions

None

## Acceptance criteria

- [x] AC1: Reusable workflows (`plan-check.yml` and `ticket-done.yml`) pin `@v12.3.0` with single-quoted `workflow-ref: 'v12.3.0'`. verified: plan-check.yml and ticket-done.yml pinned to @v12.3.0 with single-quoted workflow-ref: 'v12.3.0'

## Steps

- [x] Sync universal workflows via `sync.mjs --universal --pin v12.3.0`. (AC1) verified: Synced via sync.mjs --universal --pin v12.3.0 and pre-push/CI build checks passed

## Risks

- Low: workflow-only pin update; zero application code changed.

## Out of scope

No application code or dependency changes.

## Notes

> User approval (2027-01-02): "Do all." (Approve adding stamped workflow-sync plan docs to pass `plan-check` and merge all 7 open v12.3.0 fleet PRs.)

## Progress log

<!-- One line per session/review, added with `ticket.mjs log` or `ticket.mjs review` -->
