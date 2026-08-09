

Guidance for Claude Code when working in this repository. Read this before touching schema, permissions, or the Action handlers — this project is graded on one live end-to-end scenario, and small permission mistakes break it silently.

## Project Summary

A mini n8n for chaining AI agent steps, multi-tenant by organization, built on nhost (Postgres + Hasura + Auth + Storage + Functions), GraphQL, and a Next.js frontend. See `PROMPT.md` for the full brief and build order — follow that order unless explicitly told otherwise.

## Tech Stack

- **Backend**: nhost (managed Postgres + Hasura GraphQL Engine + Auth + Serverless Functions)
- **DB**: PostgreSQL, migrations via `nhost`/`hasura` CLI
- **API**: Hasura GraphQL — queries, mutations, subscriptions, Actions, Event Triggers
- **Frontend**: Next.js (App Router) + React, GraphQL client (urql or Apollo — pick one and stay consistent)
- **LLM**: real API call for `llm_call` steps (Groq/OpenRouter/Gemini free tier); if unavailable, a stubbed function with a disclosed artificial delay — never silently fake it

## Repository Layout (expected)

```
/hasura/              # Hasura metadata, migrations, seeds
/functions/           # nhost serverless functions (Action handlers, scheduled fn)
  triggerWorkflowRun.ts
  approveStep.ts
  scheduledTick.ts    # if using cron trigger
/web/                 # Next.js app
/PROMPT.md
/CLAUDE.md
/WRITEUP.md
```

## Core Domain Model

`organizations → org_members → workflows → workflow_steps / workflow_triggers`
`workflows → workflow_runs → step_runs`

- `organizations`: usage quota (calls used / allowed per period)
- `org_members`: `user_id`, `org_id`, `role` (`owner` | `editor` | `viewer`)
- `workflows`: belongs to an org
- `workflow_steps`: ordered, `type`, `config JSONB`
- `workflow_triggers`: `type`, tied to a workflow
- `workflow_runs`: one per execution; `status` must support `pending | running | paused | completed | failed`
- `step_runs`: one per step per run; `status`, `input`, `output`, `error`, `attempt_count`, `approved_by`, `approved_at`

Do not rename the relationship shape even if you rename fields — the grading scenario walks org → members → workflows → steps/triggers → runs → step_runs.

## Step Types

`llm_call`, `http_request`, `db_write`, `notify` (event-trigger-based), `conditional_branch`, `approval_gate`

## Trigger Types

`manual`, `webhook` (Hasura Action as inbound endpoint), `scheduled` (cron via scheduled function), `database_event` (Hasura Event Trigger on a watched table)

## Permission Model — Two Layers, Never Conflate Them

**Layer 1 — org + role scoping (Hasura declarative permissions).**
Every table's permission rule must join through `org_members` on `X-Hasura-User-Id`, scoped to the row's `org_id`. Role alone is never sufficient — an editor role in Org A must never satisfy a check against Org B's data. When adding or editing a Hasura permission, always ask: "does this rule reference the caller's own org_id, or just their role?" If just role, it's wrong.

- `owner`: full control — workflows, steps, triggers, org membership
- `editor`: create/edit workflows and steps, trigger runs — cannot manage members
- `viewer`: read-only, cannot trigger a run

**Layer 2 — step-level gating (mixed enforcement).**
- Restricting *who can add* a `db_write`, webhook trigger, or `notify` step to `owner` only → enforce via Hasura insert permissions on `workflow_steps`/`workflow_triggers`, scoped by step `type` where Hasura's column presets/checks allow it.
- Restricting *who can resume* an `approval_gate` → this is a runtime decision (must check current run status is `paused`, approver's org, approver's role, all atomically) and **must live in the `approveStep` Action handler**, not in Hasura permissions. Do not attempt to fake this with a database permission — it will not be atomic with the resume logic and will not satisfy the assignment's grading criteria.

When implementing or reviewing any permission-related code, explicitly state which layer it belongs to and why a plain role check or plain org check isn't sufficient on its own.

## Action Handlers

### `triggerWorkflowRun(workflow_id)`
1. Verify caller is `owner`/`editor` in the workflow's org (re-check server-side even though Hasura also gates the Action call — defense in depth).
2. Check org quota isn't exhausted; reject before creating a run if it is.
3. Create `workflow_run` (status `running`).
4. Execute steps in order:
   - `llm_call` / `http_request`: real external call, at least one retry with backoff on failure, record `attempt_count` and `error` on `step_runs`.
   - `conditional_branch`: branch on the previous step's output; record which branch was taken.
   - `db_write`: write result to app tables.
   - `notify`: fire via Event Trigger, don't inline the delivery logic in the Action.
   - `approval_gate`: set `workflow_run.status = paused`, set the `step_run` to `awaiting_approval`, **stop execution** — do not continue past it.
5. Update `step_runs` and `workflow_runs` throughout so subscriptions reflect state live — write incrementally, not in one batch at the end.
6. On full completion, increment org quota usage.

### `approveStep(step_run_id)`
1. Look up the `step_run` and its run/workflow/org.
2. Verify caller is `owner`/`editor` in that org (reject otherwise, regardless of role in any other org).
3. Verify the run is actually `paused` on this step (reject stale/duplicate approvals).
4. Set `approved_by`, `approved_at`, mark the run `running` again, and resume execution from the next step — reuse the same execution loop as `triggerWorkflowRun`, don't duplicate it.

## GraphQL Surface

- Query: org's workflows with steps, triggers, most recent run status (use a relationship + `order_by: {created_at: desc}, limit: 1`, or a computed field).
- Mutation: create/edit workflow + steps + triggers (consider one nested mutation or a small set of coordinated mutations — keep step ordering consistent).
- Mutation: `approveStep` (the Action, not a raw table mutation).
- Subscription: `step_runs(where: {workflow_run_id: {_eq: $id}})` ordered by step index/created_at, driving the frontend's live view.
- One aggregation: org-level usage this month or average run duration, as a computed field or Postgres view — implement as an actual view/function, not a client-side reduce.

## Frontend Notes

- Auth + org context via nhost; every query/mutation must run with the user's session so Hasura permissions actually apply (never bypass with an admin secret client-side).
- Run button hidden for `viewer` — but this is cosmetic; the real gate is Hasura/Action-side.
- Approval UI only meaningfully shown to `owner`/`editor`, but again, the handler is the real gate.
- Use the `step_runs` subscription for live updates — no polling, no manual refresh.

## Testing / Self-Verification Checklist

Before considering any phase done, verify by attempting to break it:

- As an Org B `editor`, try to fetch Org A's `workflows` by known/guessed ID → must return empty, not an error leaking existence.
- As an Org B user, call `approveStep` with an Org A `step_run_id` → must be rejected inside the Action, not just filtered from the UI.
- As a `viewer`, call `triggerWorkflowRun` → must be rejected.
- Force an `llm_call`/`http_request` failure → confirm retry happens and `attempt_count` increments, and it eventually lands in `failed` with an `error` populated if retries are exhausted.
- Exhaust org quota → confirm `triggerWorkflowRun` refuses to create a new run.
- Watch the subscription during a run with an `approval_gate` → confirm it shows `paused`/`awaiting_approval` live, without refresh, and updates again immediately on approval.

## Conventions

- Keep Hasura metadata and migrations committed and in sync — never make console-only changes that aren't exported back to `/hasura`.
- Prefer Postgres views/functions for aggregation over doing it in JS.
- Keep Action handler logic in `/functions`, typed, with the execution loop factored so `triggerWorkflowRun` and the post-approval resume path share it instead of diverging.
- Document any stubbed pieces (LLM API, notify delivery) clearly in the README and in code comments — don't let a stub look like a real integration.

## Out of Scope / Don't Gold-Plate

Don't add step or trigger types beyond the required list, don't build a plugin system, don't add multi-tenant billing — none of that is graded and it dilutes time better spent on the Final Task scenario and cross-org isolation.