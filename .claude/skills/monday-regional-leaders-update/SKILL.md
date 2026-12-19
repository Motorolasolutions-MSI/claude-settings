---
name: monday-regional-leaders-update
description: Use to prepare the Monday 7:00 AM regional leaders meeting update for Global Logistics Procurement & Trade Operations — a 5-minute talk track plus a one-page brief grouped by region (NA, LACR, EMEA, APAC, Global) covering last week's wins and savings, red items, carrier/trade/market changes regions must act on, decisions or help needed, and this week's focus. Triggers on "Monday update", "regional leaders meeting", "7am meeting prep", "what do I tell the regions", "prep my Monday", "weekly update to the team", or any request for a Monday-morning team briefing, even if the meeting is not named.
---

# Monday 7:00 AM Regional Leaders Update

Audience: regional logistics / trade leaders. They need to know **what changed
that affects their region, what they must do this week, and what you need from
them** — not a status recital. Target: speakable in 5 minutes, readable in 2.

Default time zone: **America/Chicago** (7:00 AM CT). If the user's regions or
time zone differ, ask once and use their answer.

## Step 1 — Gather (last Monday 00:00 → now)

Pull what is available; skip silently what is not, and list gaps in "Sources" at
the end.

| Source | What to take |
|---|---|
| **Meeting Action Log** sheet (written by `post-meeting-actions`) | Actions closed, overdue, and due this week, with Region and $ impact |
| **Priorities tracker** (from `weekly-priority-alignment`, if present) | Status changes 🟢/🟡/🔴, slipped dates |
| **Gmail** (last 7 days) | Carrier/forwarder/broker notices: GRIs, PSS, surcharges, capacity/embargo, service disruptions, customs/tariff notices |
| **Calendar** (this week) | Negotiations, RFP milestones, QBRs, contract deadlines the regions should know about |
| **Market/trade context** (optional, only if asked or a skill is available: `worldmonitor:chokepoint-check`, `jet-fuel-daily-tracker`, `trade-regulatory-update`, `msi-ocean-fsc-index`) | Only items with a concrete regional impact |
| **User's pasted notes** | Always wins over anything inferred |

Every figure carries its source (`per FedEx notice 12/15`, `Action Log row 42`).
Unverified figures are labelled `unverified`. Never estimate savings that are not
in a source — write `$ TBD`.

## Step 2 — Decide what earns airtime

Include an item only if it passes at least one test:

1. A region must **act** this week (rate change effective, cutoff, compliance deadline).
2. It **changes cost or service** materially for a region (state the $ or % and the lane).
3. You need a **decision, data, or help** from a regional leader.
4. It is a **win** worth recognizing (savings booked, issue resolved) — name the person.

Everything else goes in the appendix or is dropped. Anything 🔴 or overdue >7
days must appear, even if uncomfortable.

## Step 3 — Produce

### A. One-page brief

```
GLOBAL LOGISTICS PROCUREMENT & TRADE OPS — REGIONAL LEADERS UPDATE
Week of <Mon date> | Prepared <date/time CT>

HEADLINE (1–2 sentences): net position for the week — on track / at risk, biggest move.

WINS & VALUE LAST WEEK
- <Initiative>: $X (Y%) — <one line, source>. Thanks: <name/region>.

ACTION NEEDED BY REGION
NA     - <what> | by <date> | owner
LACR   - ...
EMEA   - ...
APAC   - ...
GLOBAL - ...

WATCH LIST (🔴 / 🟡)
- 🔴 <item> — impact, what we're doing, date of next update

MARKET & CARRIER CHANGES
- <Carrier/lane/regulation> — effective <date> — impact — action

ASKS OF THE REGIONAL LEADERS
1. <Specific ask> — from <who> — by <date>

THIS WEEK'S FOCUS (max 3)
1. ...

Sources: <list>; gaps: <what could not be checked>
```

Rules: regions with nothing get "No change." (one line — do not pad).
Max 3 bullets per region. Lead with the action verb. Dollars before percentages.

### B. 5-minute talk track

Short spoken script, ~600 words, in this order: headline (20 s) → wins with
names (45 s) → region-by-region actions (2 min) → red items (1 min) → asks
(45 s) → focus (30 s). Mark each section with its time budget.

### C. Optional outputs (offer, don't assume)

- Gmail **draft** of the brief to the regional leaders distribution list
  (ask for the list the first time; never send without "send").
- 1-slide version via `msi-brand-deck` / `msi-executive-summary` if present.
- Save the brief as a dated Google Doc in the "Global Logistics Procurement and
  Trade Operations Priorities" folder, newest on top.

## Step 4 — After the meeting

Remind the user that commitments made in the 7:00 AM meeting should be run
through `post-meeting-actions` so they land in the Action Log and show up in
next Monday's update — closing the loop.

## Scheduling (optional)

If the user wants this ready automatically, offer a scheduled task for
**Monday 6:15 AM America/Chicago** that runs this skill and leaves the brief as
a Gmail draft and Doc. Create it only on the user's explicit request.

## Quality checks before handing over

- [ ] Every region present (or "No change.")
- [ ] Every 🔴 / >7-days-overdue item present
- [ ] Every $ figure has a source or is marked `unverified` / `$ TBD`
- [ ] Every ask has an owner and a date
- [ ] No confidential contract rates in anything going to a broad list without the user's OK
- [ ] Talk track ≤ ~600 words
