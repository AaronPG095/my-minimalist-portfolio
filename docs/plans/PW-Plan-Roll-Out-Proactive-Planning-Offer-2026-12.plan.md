---
title: Plan - Feature: Roll Out Proactive Planning Offer
ticket: https://app.notion.com/p/PW-Plan-Feature-Roll-Out-Proactive-Planning-Offer-4290b9c6786f81ef91e0eaa81c5b4326
status: planned
devTicketKey: PW:PW-Plan-Roll-Out-Proactive-Planning-Offer-2026-12
agent: Codex
---

# Roll Out Proactive Planning Offer

## Summary

Offer one-at-a-time grilling, batch questions, or continuing at the two approved planning triggers. Keep this repository's Universal installation.

## Context

The fleet rollout uses reviewed source 80854c2b4701c9045ac3fa6bc68194bd927e2597. The pilot and product wave are merged. The default branch lacks the planning offer.

## Open questions

None.

## Acceptance criteria

- [ ] AC1: The planning rules match the pinned workflow and offer both formats and continuing before new-project approval and again at consequential decisions. Tracker config and repository-specific guidance are preserved.
- [ ] AC2: The exact pinned Universal instruction, shared CLI and skill resolve correctly. The rollout diff touches only this plan and the planning rule.

## Steps

- [ ] Apply the pinned rollout and verify the resulting diff and target settings (AC1).
- [ ] Run verification and record the results (AC2).

## Risks

Keep the rollout separate from product work and preserve the repository's workflow mode and config.

## Out of scope

Product, tracker, branch rule, and unrelated workflow changes.

## Notes

Aaron approved the fleet rollout and asked to continue after Wave 2.

> Wave 3 covers Context Gatekeeper MCP, Durable Workflow Engine, Local LLM Router Proxy, MCP Audit, and the portfolio.

## Progress log
