---
title: Plan - Feature: Universal V5 Workflow Sync
ticket: https://app.notion.com/p/PW-Plan-Feature-Universal-V5-Workflow-Sync-42b0b9c6786f8174ae6bea720de58379
status: in-progress
devTicketKey: PW:PW-Plan-Universal-V5-Workflow-Sync-2026-12
agent: Codex
branch: codex/universal-v5-workflow-sync
worktree: my-minimalist-portfolio
reviewedBy: Codex
reviewVerdict: pass
reviewSession: codex-pw-reviewer
baseBranch: main
reviewFingerprint: 7f1e7fb8a43d37a8409fc85bddfa861bcb4e274fdd98ce9562bf6b091e3ddebf
---
# Universal V5 Workflow Sync



## Summary

Sync Universal V5 AGENTS.md (HARD STOPS, response-style), dev-workflow skill, and Cursor/Copilot bridges.

## Acceptance criteria

- [x] AGENTS.md includes HARD STOPS and response-style verified: sync.mjs --universal --ensure-bridges applied; ticket.config.json preserved
- [x] Cursor and Copilot bridges synced verified: sync.mjs --universal --ensure-bridges applied; ticket.config.json preserved
- [x] ticket.config.json preserved verified: sync.mjs --universal --ensure-bridges applied; ticket.config.json preserved

## Steps

- [x] Sync Universal V5 files and bridges verified: completed
- [x] Verify config and synced files verified: completed

## Risks

Removing vendored ADW can leave stale command references and workflows. Inspect the migration diff, preserve repository configuration, and verify normal project commands after migration.

## Out of scope

None noted.

## Notes

> Approve these fleet writes

Aaron approved completing this Universal V5 migration on 2026-12-03. Continue using the existing plan and verify the current migration branch before closeout.

## Progress log

<!-- One line per session, added with: node scripts/ticket.mjs log <plan> --agent <client> --message "<done>; next: <step>; open: <questions>" -->
- 2026-12-06 16:14 UTC, Codex (review: pass): Universal Mode V5 sync verified; stale vendored skills removed via sync.mjs --universal --ensure-bridges [reviewer: codex-pw-reviewer]
