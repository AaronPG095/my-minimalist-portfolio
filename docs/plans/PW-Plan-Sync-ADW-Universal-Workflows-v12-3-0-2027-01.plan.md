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
reviewedBy: Gemini
reviewVerdict: pass
reviewSession: 928d0e4d-37af-415f-9db2-a961cd0459c7
reviewProvenance: session-id
baseBranch: main
reviewFingerprint: 051fca5145e00d164ac22a8f25029482f1e69027cdfad1bd4e7967895ca0d21b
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
- 2027-01-02 13:22 UTC, Gemini (review: pass): Workflow files pin @v12.3.0 with single-quoted workflow-ref: 'v12.3.0'; no app code or secrets modified. [reviewer: 928d0e4d-37af-415f-9db2-a961cd0459c7]
