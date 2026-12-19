# 90-Day Intake & Workflow Audit Checklist

Use this 25-point diagnostic to spot silent revenue leaks, broken handoffs, and double-entry admin before automating anything.

## 1. Lead Capture & Speed-to-Lead
- [ ] Every website form, booking link, and inbound channel writes to one durable system of record (never email-only).
- [ ] Submission failures surface an explicit error state instead of showing a false thank-you screen.
- [ ] First response SLA is tracked in minutes, not days, with clear owner assignment.
- [ ] Source and campaign attribution (`utm_source`, `utm_medium`, `utm_campaign`, referral tag) persist from landing page to closed deal.
- [ ] Duplicate leads from the same email or company merge cleanly instead of splitting conversation history.

## 2. CRM Hygiene & Pipeline Integrity
- [ ] Non-client noise (vendor pitches, automated notifications, bounce notices, social-only handles without contact details) is filtered out before entering active sales stages.
- [ ] Every pipeline stage has a written exit criterion and a next follow-up date.
- [ ] Follow-up sequences pause automatically the moment a prospect replies or books a call.
- [ ] Core contact records enforce minimum fields (full name, verified email or phone, organization, and market/currency).
- [ ] Weekly pipeline review takes under 15 minutes because stale deals are flagged automatically.

## 3. Quoting, Scope & Billing
- [ ] Scope documents, buildout plans, and client sign-offs live in one versioned workspace instead of scattered attachments.
- [ ] Clients can review milestones, leave section-level revision comments, and approve scope without email ping-pong.
- [ ] Billable hours or deliverable blocks reconcile directly against contracted retainers.
- [ ] Multi-currency invoices and recurring payment links sync payment receipts back to the client record automatically.
- [ ] Overdue approvals or low-balance retainers trigger proactive reminders before delivery stalls.

## 4. Reporting & Measurement
- [ ] One weekly scorecard tracks the full chain: visitors -> qualified enquiries -> discovery calls -> signed work.
- [ ] Analytics tags run through a single governed path (no double-firing pixels or conflicting form events).
- [ ] Key client portal actions (document opens, sign-offs, revision comments) trigger timely team alerts.
- [ ] Every recurring report pulls live source data rather than manual copy-paste spreadsheets.
- [ ] Error logs and webhook delivery failures are checked on a fixed daily cadence.

## 5. AI & Automation Guardrails
- [ ] External sends (emails, SMS, WhatsApp, public social posts) have explicit approval boundaries or verified recipient gates.
- [ ] Destructive writes (deletes, bulk overwrites, billing changes) always require human confirmation and a recorded prior state.
- [ ] Webhook handlers verify cryptographic signatures and enforce idempotency keys to prevent duplicate actions.
- [ ] Credentials and API tokens live strictly in environment/secret stores, never in prompts, code, or client-visible bundles.
- [ ] Every automated workflow has a documented manual fallback and kill switch.

---

Quantify the cost of fixing your top 3 bottlenecks using the free [Solvestead Admin Cost Calculator](https://solvestead.com/tools/admin-cost-calculator) or preview working operational layouts at [solvestead.com/demos](https://solvestead.com/demos).
