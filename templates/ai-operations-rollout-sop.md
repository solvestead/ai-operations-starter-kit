# AI Operations Rollout SOP (Human-in-the-Loop Standard)

A lightweight standard operating procedure for shipping AI workflows and operational automations without silent failures or brand risk.

## Phase 1: Shadow Mode (Days 1 to 7)
1. Connect read-only data inputs (inbox sync, webhook listener, CRM lookup).
2. Generate draft classifications, summaries, or responses into an internal review queue.
3. Log accuracy against human decisions daily. Do not enable autonomous external sends until precision exceeds 95% across at least 25 real records.

## Phase 2: Guarded Execution (Days 8 to 21)
1. Enable one-click human approval for external communications, billing updates, and public content publishing.
2. Enforce strict input validation and schema checks on every API and webhook boundary.
3. Require cryptographic signature verification (HMAC / SHA-256) on all inbound billing or third-party webhooks.
4. Add deduplication keys (`event_id` or `source_id`) so retries never double-credit balances or send duplicate notifications.

## Phase 3: Production Monitoring & Rollback
1. **Daily Health Check:** Confirm zero unhandled webhook errors, clean bounce rates (<2% on outbound email), and expected queue depth.
2. **Hard Approval Locks:** Keep permanent human gates on:
   - Production code deployments and schema drops
   - Paid ad spend, billing changes, or refunds
   - Legal contracts, pricing commitments, and destructive bulk deletes
3. **One-Switch Rollback:** Every scheduled automation or webhook worker must support immediate pause via config or feature flag without taking down the core application.

---

Maintained by [Solvestead](https://solvestead.com). Explore interactive operational system demos at [solvestead.com/demos](https://solvestead.com/demos).
