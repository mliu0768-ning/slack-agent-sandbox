# Raj — Priya leave lane status update (Slack #engineering-feed, 3:33 AM)

Hi Sir,

Priya leave lane is fully working end-to-end on Telegram. Here's a complete update.

## WHAT'S BUILT & TESTED (All Working)

**Leave Flow (Tier 0 + Tier 1):**
- Employee sends "hi" → main menu with 4 buttons (Apply Leave, Balance, Holidays, Help)
- Apply Leave → pick type (CL/SL/EL) → enter dates → confirmation with weekday count
- Confirms → Zoho balance check + holiday overlap validation
- Valid → employee gets "Pending manager approval"
- Manager gets Telegram notification with Approve/Reject buttons
- Approve: Zoho token refresh → leave submitted → auto-approved → employee notified with updated balance
- Reject: bot asks manager for reason → manager types it → employee sees rejection with reason
- Balance & Holidays: real-time Zoho API calls, formatted and sent
- Zoho records confirmed in admin dashboard

**Exception Handling (Tier 1 Keywords):**
- EX4 (Safety): 37 keywords incl. misspellings → empathetic response + Gloria real-time alert
- EX2 (Emotional): 29 keywords → empathetic response + guides to leave menu
- EX3 (Policy Dispute): 20 keywords → redirects to Gloria
- EX1 (Unrecognized): now routes to Cloud Run Tier 2 instead of dead-end

**Architecture:**
Telegram → n8n (Tier 1 glue) → Zoho People API (Tier 0) → Cloud Run agent-reasoner (Tier 2) [BLOCKED] → Gloria/Michael (Tier 3)
- n8n: 30 nodes, 14 switch outputs, live on almochat.app.n8n.cloud
- Zoho: OAuth self-client, auto-approval ON, India DC
- Telegram: @priyahr_bot, webhook active

**Identity Map (3 users active):**
- Raj Porwal (employee) — chat_id 6259098382
- Michael Liu (CEO) — chat_id 6853271885 (used rehan sir's for testing purpose)
- Gloria Dao (HR Director) — chat_id 8772598570

**Tier 2 Cloud Run — built, needs secret.** 4 nodes wired; blocked on N8N_REASONER_SECRET + Cloud Run URL.

## TEST RESULTS (18/18 Pass)
Greeting→menu, Apply CL/SL→approve→Zoho record, Manager Reject→reason, Balance, Holidays, EX4 (incl. misspelling), EX2, EX3, greeting escape, 30-min timeout, Gloria identity, unknown-user reject, past-date validation, end<start validation, weekend exclusion, duplicate-date Zoho reject.

## NEXT STEPS (after secret)
1. Paste Cloud Run URL + secret → Tier 2 live
2. Test ambiguous messages
3. Add remaining employees (Varsha, Riya) — need Telegram chat_ids
4. Full 28-case test plan
5. Demo readiness

The one blocker is the N8N_REASONER_SECRET.
