# Gabrielle Sales Bot — Build Spec
**Source:** Loom handoff by Jessica Gonzalez · May 27, 2026  
**Processed by:** Claude (Cowork) · May 28, 2026  
**Status:** In Review — pending clarifications (see bottom)  
**Architecture:** n8n → AWS → Hub (legacy ClawBot → IP is formally deprecated, disregard)

---

## Bot Settings

### Identity
- **bot_name:** Gabrielle Sales
- **archetype:** Sales follow-up / Account management
- **voice_description:** Warm but direct. First-person. Addresses contacts by first name. Professional and personable — reads like a real salesperson, not a template blast. Never sounds automated.
- **owner:** Jessica Gonzalez
- **phase:** Phase 1

### Purpose & Trigger
- **purpose:** Generate follow-up email drafts for sales deals across multiple stages (follow-up, close-lost, stale contacts, cross-sell). Surface them as human-loop tasks for review and approval before any email is sent.
- **trigger_source:** HubSpot deal owner (NOT contact owner — critical distinction)
- **pre_filter_method:** HubSpot segments and lists created by Jess. These pre-filter the contact universe before AI touches anything. Do NOT use contact-level AI filtering — use native HubSpot segment logic as the primary gate.

### Operational Rules
- **send_cap_daily:** 300–400 emails per day (hard cap)
- **delay_between_sends:** 3–10 seconds, round-robin between sends (to avoid Gmail spam filters)
- **approval_required:** YES — 100% human approval before any email is sent. No autonomous sending in Phase 1.
- **rejection_reason_capture:** Required on every rejected draft. Developers must surface the rejection reason to learn what patterns to avoid.
- **autonomous_sending:** No. Target: move toward autonomous sending over 3–6 months as approval patterns emerge.

### Data Sources (Read Access)
- **hubspot_deals:** Primary — reads deal stage, deal owner, contact info, last activity
- **hubspot_segments:** Primary filter — Jess creates segments that scope which contacts qualify
- **hubspot_notes:** Secondary — read before drafting to avoid repeating what was already said
- **gmail_threads:** Secondary — read Gmail thread history for that contact to get full context. Requires shared Gmail access (see clarifications)

### Task Queue UX (Hub)
Each task surfaced in the Hub must include:
- Link to HubSpot contact
- Link to HubSpot deal (when relevant)
- Phone number (when relevant)
- Email draft
- "Why is this here?" — a one-liner reason so reviewer can assess at a glance
- **Actions available:**
  - Edit (manual edit of the email draft)
  - Edit with AI (rewrite via AI on reviewer request)
  - Snooze (X days — reviewer not ready, don't show again until then)
  - Reject (requires rejection reason — free text, stored for learning loop)
  - Approve → sends back to Airtable/AWS backend → email sent

### Guardrails
- **never_do_this:**
  - Never send an email without human approval
  - Never trigger based on contact owner — only deal owner
  - Never send to contacts not in the pre-filtered HubSpot segment
  - Never rapid-fire emails (enforce 3–10 sec delay between each)
  - Never exceed 300–400 emails/day cap
  - Never bypass rejection reason on reject action
- **approval_rules:** 100% HITL in Phase 1. Approve action in Hub triggers send via Airtable/AWS backend.

### Phase Boundary
- **Phase 1 (this spec):** All items above — send cap, delays, Gmail + HubSpot reading, segment-based filtering, deal owner trigger, rejection reason capture, human approval gate
- **Phase 2+ (NOT in this spec):** Bot brain — MD files containing sales knowledge ("if this, then that" logic for HV sales context). Jess will fill these when ready. Do not block Phase 1 build on this.
- **Phase 3 (NOT in this spec):** Autonomous sending for patterns that always get approved

---

## Workflows — Phase 1 Build Queue

> These are the workflows Jess has marked "Ready for Dev" in the SSOT. Build in order listed.

---

### Workflow 1: DFU-01 — Deal Follow-Up (Active Negotiations)
- **workflow_id:** DFU-01
- **linked_bot:** Gabrielle Sales
- **status:** Ready for Dev
- **department:** Sales
- **trigger:** Cron — fires daily at 8am EST (transitioning from cron to AWS execution via scheduler)
- **pre_filter:** HubSpot segment — active deals in Negotiation stage with specific conditions. Jess has pre-built this segment (87 contacts qualify as of huddle). Workflow reads from the segment, not from full CRM.
- **conditions:**
  - Deal in Negotiation stage
  - No sales_since_activity within threshold days for that stage
  - Contact not on suppression list
  - DNC (Do Not Contact) flag = false
- **action:** Draft follow-up email → surface as task in Hub → reviewer approves → send
- **output_destination:** Hub (human-loop task) → on Approve → Airtable/AWS → email send
- **contains_pii:** Yes (email addresses, deal amounts, contact names)
- **approval_required:** Yes
- **sample_template:** Stage-based — Jess has provided sample templates per deal stage. Reference these as few-shot examples, do not ignore them.
- **implementation_notes:**
  - Read Gmail thread for contact before drafting
  - Read HubSpot notes for contact before drafting
  - Based on deal owner (not contact owner)
  - List is pre-filtered by HubSpot segment — workflow does NOT need to filter itself

---

### Workflow 2: CL-01 — Close Lost Follow-Up
- **workflow_id:** CL-01
- **linked_bot:** Gabrielle Sales
- **status:** Ready for Dev
- **department:** Sales
- **trigger:** [needs_input — trigger cadence not explicitly stated in Loom, likely cron or deal stage change]
- **pre_filter:** HubSpot segment — closed-lost deals meeting specific criteria (Jess has defined these)
- **conditions:**
  - Deal marked Closed-Lost
  - Days since close within re-engagement window
  - Not on suppression list
- **action:** Draft re-engagement email → surface as task in Hub → reviewer approves → send
- **sample_input_example (from huddle screenshot):**
  ```json
  {
    "deal": { "dealname": "VSP Vision Care - Hand Sanitizer Multiple Locations", "amount": "137200", "closedate": "2026-03-01", "days_since_closed": "16" },
    "contact": { "name": "Rachel Ko", "email": "ko@nvu.com" },
    "company": "VSP Vision Care",
    "last_email": "MFC Hand Sanitizer Removal Quote",
    "date": "2026-03-10",
    "reason": "We went with a local vendor who came in lower..."
  }
  ```
- **contains_pii:** Yes
- **approval_required:** Yes
- **implementation_notes:** Same Gmail + HubSpot notes reading as DFU-01

---

### Workflow 3: STL-01 — Stale Lead Re-engagement
- **workflow_id:** STL-01
- **linked_bot:** Gabrielle Sales
- **status:** Ready for Dev
- **department:** Sales
- **trigger:** [needs_input — cadence not explicit in Loom]
- **pre_filter:** HubSpot segment — stale leads meeting Jess's filter criteria
- **action:** Draft re-engagement message → Hub → approve → send
- **contains_pii:** Yes
- **approval_required:** Yes

---

### Additional Workflows (mentioned in Loom, details TBD)
Jess referenced these workflows in passing. Details to be confirmed in follow-up:
- Cross-sell workflow
- VIP contact workflow
- Growth contacts workflow

---

## Clarifications Needed Before Build

> These are gaps from the Loom where the spec is incomplete. Rafa should surface these to Jess before development starts on the affected workflows.

1. **Gmail shared access setup:** Jess mentioned "we should have access to everybody's Gmail." How is this currently set up? Is there a shared Gmail service account, OAuth per user, or does this need to be provisioned? This affects the Gmail threads read capability.

2. **CL-01 and STL-01 trigger cadence:** DFU-01 fires daily at 8am EST. What's the cadence for CL-01 (Close Lost) and STL-01 (Stale Lead)? Weekly? On deal stage change? On a different cron?

3. **Rejection reason storage:** Where do rejection reasons get stored for the learning loop? In `task_queue_sales` as a new field? In a separate table? Who reviews them and on what cadence?

4. **Success metrics:** How do we measure that Gabrielle is working? Open rate? Reply rate? Deals moved to next stage? Number of approved vs. rejected drafts? This is needed before eval harness.

5. **Phase 1 vs Phase 2 confirmation on brain:** Confirm that the MD files for sales knowledge (Gabrielle's "brain") are Phase 2 and do NOT block the Phase 1 build.

6. **Snooze behavior:** When a reviewer snoozes a task for X days, does it re-surface after X days regardless of deal activity, or does it re-evaluate the deal conditions first?

---

## Notes for Daniel and Dario

- **Do NOT reference ClawBot anywhere in the build.** Architecture is n8n → AWS → Hub.
- Jess's philosophy: pre-filter in native tools (HubSpot), so AI receives a clean list and does less thinking. This reduces breakage. Honor this in every workflow — the AI should process a curated segment, not make its own contact selection decisions.
- The Hub task UX (Edit / Edit with AI / Snooze / Reject with reason / Approve) is the same interaction pattern Robin Bot uses. Reference that implementation.
- The 3–10 second delay and 300–400/day cap are non-negotiable for Jess. Implement as hard limits, not soft recommendations.

---

*Processed from Loom transcript. Jess retains editorial control — run major architectural decisions by her before finalizing.*
