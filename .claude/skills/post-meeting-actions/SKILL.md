---
name: post-meeting-actions
description: Use right after any meeting to turn the transcript, notes, or recap email into an approved action plan and then carry it out — follow-up emails, calendar holds, tracker rows, Jira tasks, doc updates, and supplier asks. Plans first, waits for one approval, then executes and logs every action to the Meeting Action Log that feeds the Monday regional leaders update. Triggers on "post-meeting", "action the meeting", "do the follow-ups", "close out this call", "send the recap", "what do I owe from that call", or when the user pastes a transcript or meeting notes and says "handle it", even if no tool is named. Covers carrier/forwarder/broker QBRs and MBRs, rate negotiations, RFP clarification calls, trade/customs reviews, and internal MSI alignment meetings.
---

# Post-Meeting Actions — Plan, Approve, Execute, Log

The point of this skill is that nothing promised in a meeting is left to memory.
It runs in four phases and **never skips the approval gate** between planning and
doing.

```
1. CAPTURE  → 2. PLAN  → [ APPROVAL GATE ]  → 3. EXECUTE  → 4. LOG & REPORT
```

## Inputs

- Transcript (Teams / Zoom / Plaud / Granola export), rough notes, or a recap email.
- Optional: meeting title, date, attendees. If missing, infer from the text and
  mark `(inferred)`. Pull the calendar event (`Google_Calendar:search_events`)
  for the meeting date/title to confirm attendees and the invite list.
- If the counterparty (which carrier / supplier / internal team) is unclear,
  ask once before planning — everything downstream is keyed on it.

## Phase 1 — Capture

If the `msi-meeting-capture` skill is available, use its extraction rules
(decisions, MSI-owes vs Supplier-owes, commercial figures with references,
risks, counterpart cards). Otherwise extract at minimum:

| Block | Rule |
|---|---|
| **Decisions** | What, who decided, final vs pending (and pending whose approval). |
| **Commitments** | Split **I owe / MSI owes / Supplier owes**. Owner, action, due date (exact date; convert "next week" → date, mark `(inferred)`), source quote. |
| **Commercial figures** | Rate, surcharge, PSS/GRI, minimums, savings. Carrier + contract/SOW ref + lane/region + currency + effective date. Missing ref → `REF MISSING`. Label `stated in meeting, not verified against contract`. |
| **Risks / escalations** | Service failures, capacity, customs/trade compliance exposure, notice-period breaches. |
| **Regional relevance** | Tag each item NA / LACR / EMEA / APAC / Global — the Monday update groups by this. |

Do not invent owners or dates. Unknown = `TBD — confirm` and it becomes a
question in the plan.

## Phase 2 — Plan

Convert every commitment the **user or MSI** owns, and every supplier commitment
that needs a chase, into a typed action. Present the plan as one table:

| # | Action type | What exactly | Target (person / doc / system) | Due | Reversible? | Needs |
|---|---|---|---|---|---|---|

**Action types and the default tool for each:**

| Type | Default execution | Default mode |
|---|---|---|
| `recap-email` | Gmail draft to attendees: decisions, owners, dates, figures (with the "not verified" label) | **Draft** |
| `supplier-ask` | Gmail draft to the supplier contact with the specific ask + due date | **Draft** |
| `internal-ask` | Gmail draft / Slack message to the internal owner | **Draft** |
| `calendar-hold` | Calendar event for the follow-up / deadline, attendees from the invite list | Create (private hold unless told to invite) |
| `tracker-update` | Row(s) in the priorities tracker Sheet / weekly-priority-alignment doc | Write |
| `task` | Jira issue (Atlassian) or a row in the Meeting Action Log if no project named | Write |
| `doc-update` | Append to the relevant Drive doc (contract file, RFP log, scorecard) | Write |
| `analysis` | Run another skill (e.g. `rate-increase-impact`, `supplier-contract-review`, `savings-baseline-builder`) and attach output | Run |
| `escalation` | Draft to the leader named, with the risk, $ exposure, and the decision needed | **Draft** |

Rules for the plan:

1. **Order by due date, then by blast radius** (external > internal > personal).
2. **Group sends**: one recap email to all attendees beats five separate notes.
3. **Flag conflicts** — a date that collides with an existing calendar event,
   a figure that contradicts the tracker, an owner who was not in the meeting.
4. **List open questions** at the bottom (`TBD — confirm` items). Ask them in
   the same message as the plan.
5. Show a draft of every outbound message inline (subject + body) so the user
   approves the words, not just the intent.

## Approval gate

End Phase 2 with a single explicit question, e.g.:

> Approve all 7 actions as planned? You can reply "go", "go except 3 and 5",
> or edit any line.

Do nothing outward-facing before the answer. Treat partial approvals literally.

**Hard rules (apply even after "go"):**

- Emails and chat messages to anyone are created as **drafts** unless the user
  says "send" for that item. Never send to an external party (carrier, broker,
  forwarder, supplier) without an explicit "send" for that specific message.
- Never commit MSI to a rate, volume, award, or contract term in any message.
  Use "for discussion" / "subject to internal approval" language.
- Never delete or overwrite existing tracker rows or calendar events — append
  or update a status field only.
- Do not put confidential rates or contract terms in Slack channels or
  calendar descriptions visible to externals.

## Phase 3 — Execute

Execute approved items in plan order. Before each write, look at the target
(read the sheet tab, search the calendar, find the existing thread so the reply
threads properly). After each item, record result: `done`, `drafted`,
`skipped (not approved)`, `failed — <reason>`.

If a connector is unavailable or unauthorized, do not stop the run: produce the
artifact locally (draft text, `.ics` content, CSV row) and mark it
`manual — connector unavailable`.

## Phase 4 — Log & report

1. **Meeting Action Log** (Google Sheet, Drive folder "Global Logistics
   Procurement and Trade Operations Priorities"; create the sheet if missing and
   say so). One row per action:

   `Meeting date | Meeting | Counterparty | Region | Action | Owner | Due | Status | Link (draft/event/issue) | $ impact | Notes`

   This log is the input for `monday-regional-leaders-update` — keep Region and
   Status accurate.

2. **Report back** in chat, short:
   - ✅ Done / 📝 Drafted (with links) / ⏭️ Skipped / ⚠️ Failed or manual
   - Open questions still unanswered
   - Next deadline and who owns it

## Example plan row set (illustrative)

| # | Type | What | Target | Due | Rev? |
|---|---|---|---|---|---|
| 1 | recap-email | Recap of DHL GF Q4 QBR: 3 decisions, 6 actions | 5 attendees | Today | Draft |
| 2 | supplier-ask | Request APAC→NA air PSS breakdown by lane, effective 1 Jan | DHL GF account lead | +3 business days | Draft |
| 3 | calendar-hold | Hold to review PSS data | Self | +4 business days | Yes |
| 4 | tracker-update | Mark "DHL GF 2027 rate validation" 🟡, add PSS risk | Priorities Sheet | Today | Yes |
| 5 | escalation | PSS ~$X/mo exposure, decision on spot vs contract | Leader | +1 business day | Draft |
