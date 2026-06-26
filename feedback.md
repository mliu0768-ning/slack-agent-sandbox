# Feedback on Raj's Priya Leave-Lane Update

_Source: Raj's #engineering-feed status post ("Priya leave lane is fully working end-to-end on Telegram")._
_Reviewer lens: senior code reviewer, prioritized by risk to the demo and to correctness._

## TL;DR

Strong, real progress — full Telegram flow, real Zoho round-trips, keyword EX routing, and an 18/18 test pass. But the headline "fully working end-to-end" overstates it: the most important loops (real manager approval, Tier 2 cognition) are either not exercised or not live. Close those before calling it done. Priorities below are ordered; do P0/P1 before the demo.

---

## P0 — Must fix / prove before demo

1. **The approval loop is still not proven.** Test #2/#3 say "manager approve → Zoho record," but the architecture note says `auto-approval ON`. If auto-approval is on, the manager Approve button is cosmetic — Zoho approves the record regardless, and you never exercise the real approval webhook or the "notify on decision" (L4) path. **Action:** set `auto_approve: false` with approver = `reporting_to`, then apply as employee + approve as manager. Only that proves the loop. This was already called out in last week's feedback and is the single highest-risk gap.

2. **"18/18 PASS" needs evidence, not assertion.** A self-reported pass table isn't reviewable. **Action:** for the approval, reject-with-reason, and EX4-alert cases, attach the Zoho dashboard record + the actual Telegram screenshots (or message timestamps). For the demo, a reviewer needs to see the artifact, not the checkmark.

3. **EX4 (safety) is keyword-only and that is a real correctness risk.** Safety routing matters most precisely when wording is unexpected — and keywords + a misspelling list will miss paraphrase ("I don't feel safe around my lead"). This is exactly the EX1→Tier 2 case you describe, but until Tier 2 is live, a missed safety signal silently falls through. **Action:** confirm the EX1 fallback (unrecognized → Tier 2 / human) is what catches safety paraphrases, and until the secret lands, make EX1 escalate to Gloria rather than dead-end. Document that EX4 keyword matching is a first pass, not the safety net.

---

## P1 — Important before "done"

4. **Tier 2 is "built" but not wired — don't count it as done.** The 4 nodes exist with a placeholder URL/secret; nothing has run against the live Cloud Run endpoint. "Built, needs secret" = untested. **Action:** once `N8N_REASONER_SECRET` + URL land, run the RESOLVED / RESUME_FLOW / ESCALATE_HUMAN branches each at least once and capture the response. Expect surprises in the response-handling Code node.

5. **Secret handling — verify nothing leaks.** The provisioning steps are correct (Secret Manager + IAM binding + `--update-secrets`), which is good. Two checks: (a) confirm the secret is never echoed into n8n execution logs or pasted into a node's static field that gets exported with the workflow JSON; (b) confirm the `x-reasoner-secret` header is sent over HTTPS only (it is, given the Cloud Run URL). **Do not** paste the secret value into Slack — share it via the secret store / a secure channel, not the feed.

6. **Identity map is hardcoded and uses a borrowed chat_id.** "Michael Liu (CEO) — used Rehan sir's chat_id for testing" means the CEO identity currently resolves to the wrong human — fine for a test bench, dangerous if it ships. **Action:** flag this clearly as test-only, and confirm the map is data (config/table), not inlined in node code, so adding Varsha/Riya doesn't require editing the workflow.

7. **`reporting_to` / approver matrix must be real data.** Closing the approval loop (P0) depends on Zoho having a correct manager mapping. Confirm the employee→manager relationship is set in Zoho, not faked, or the webhook fires to the wrong approver.

---

## P2 — Cleanups / follow-ups

8. **Naming as the join key.** Confirm `CL/SL/EL/LOP/COMP_OFF` are byte-identical across Zoho ↔ n8n ↔ KG. The update lists CL/SL/EL in the menu but LOP/Comp Off were part of the contract — make sure those map too.

9. **Adapter fields.** Capturing the instance JSON is the input; the finish is filling `zoho.ts` / `zoho_config.ts` `TODO(gate0)` keys from it — prune to real keys, keep the neutral shape, keep unit tests green. Route that as a Door-B PR, co-reviewed.

10. **Session timeout / escape coverage.** Good that greeting-escape and the 30-min reset are tested. Add one case: timeout *mid-approval* (manager hasn't acted) — does the employee's pending request survive, or get orphaned?

11. **Process nit.** "Fully working end-to-end" in a status post sets expectations that the auto-approval caveat then undercuts. Lead with the caveat — it builds more trust than the headline.

---

## What's genuinely strong (keep doing)

- Real Zoho API round-trips with balance changes confirmed in the dashboard — that proves integration, not just config.
- "Rent, don't rebuild": letting Zoho own accrual/holidays/approval and using n8n only to orchestrate is the right call.
- Reject-with-reason flow and weekend/past-date/duplicate validations show you're testing the unhappy paths, not just the demo path.
- Clear, specific ask to unblock (exact `gcloud` commands) — easy for the CEO to action.

---

## Suggested order of work

1. Turn off auto-approval → prove the real approval + L4 notify loop (P0 #1).
2. Attach evidence for approval / reject / EX4 cases (P0 #2).
3. Confirm EX1 fallback catches safety paraphrases until Tier 2 is live (P0 #3).
4. Land the secret → wire and test all three Tier 2 response branches (P1 #4, #5).
5. Real identity map + approver matrix (P1 #6, #7).
6. Adapter fields PR + naming check (P2 #8, #9).
