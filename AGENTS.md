# Portfolio Website

## Development process (every AI: Claude, Codex, Gemini/Antigravity, Cursor)

Non-trivial changes follow these six steps. Trivial PRs use `no-plan` (≤40 changed lines, no new files under `app/`, `components/`, `contexts/`, `data/`, `hooks/`, `lib/`, `types/`, no managed workflow changes).

HARD STOPS: NEVER edit code on protectedBranches or without an active plan; NEVER hand-edit .plan.md checkboxes; NEVER self-review. The trivial `no-plan` exception waives the active plan only.

1. **Plan.** Investigate read-only. Propose a plan (`blueprint` for multiple PRs), wait for approval, and quote it under Notes. Before requesting plan approval on every new project, offer `grill-me`, `grill-me-list`, or continue. Offer again at consequential decisions and name the decision.
2. **Plan doc.** Use `adw new "<Topic>"` for `docs/plans/PW-Plan-<Topic>-<YYYY-MM>.plan.md` (one PR per plan).
3. **Ticket.** Run `adw create <plan> --agent <Claude|Codex|Gemini|Other>` (To Do or `local://`). Keep `devTicketKey` on rename; no concurrent creates.
4. **Implement.** Branch, commit plan, `adw start [<plan>]`. Use `prime`/`resume` and `context-gatekeeper` (`run_compact`/`fetch_chunk`; `repo_map`→`symbol_outline`→`read_symbol`). Use `tick`/`defer`; `handoff` before stopping.
5. **Review.** Run `adw pack [<plan>] [--test]`, independent `quick-review` (`allowSelfReview: false`), and `review --agent <client> --reviewer-id <id> --verdict <pass|warn|block> --summary "..."`.
6. **Finish.** Run `adw check [<plan>]`, open/link PR (`pr` or `ship --pr <url>`), and `merge` (never mark Task Done pre-merge).

Use `response-style` for GFM, file links, and decision cards.

If `adw` fails, stop and report. Detailed flags: `dev-workflow` skill & `README.md`.
Pre-push guardrail: `adw hook install`. Universal CLI: `AI-Dev-Workflow`.
