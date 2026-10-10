# System Flow — File Order & Session Protocol (v3)

> **STATUS: DEFERRED — SUPERSEDED.** The authority order now lives in `AGENTS.md`: MASTER-PLAN-30-DAYS.md → SOP.md → delivery-templates.md → memory/protocol → trackers. This file described the OLD 23-file system (newsletter-era). Kept as reference only — do not follow its reading order.

---

## GROUP 1 — SESSION CORE (read in this order, every session, no exceptions)

| # | File | Why it's here |
|---|------|---------------|
| 0 | `AGENTS.md` (workspace root) | Auto-loaded at session start — the bootstrap. If a session somehow missed it, read it first. |
| 1 | `memory.md` | Current state: what happened, what's pending, what's next. |
| 2 | `ai-partnership-protocol.md` | The operating agreement: division of labor, coach mode, sweeps, lead engine, milestones. |

## GROUP 2 — LIVE TRACKERS (sweep every session start, update every session end)

| # | File | Sweep question |
|---|------|----------------|
| 3 | `leads-tracker.md` | Which follow-ups are DUE today? |
| 4 | `product-lab.md` | Which trials expire within 3 days? Which emails aren't logged yet? |
| 5 | `learning-log.md` | What's this week's concept? Quiz Akaka on last week's. |
| 6 | `raw-notes.md` | What material exists? What's missing for today's content? |
| 7 | `weekly-scoreboard.md` | Which process goals are behind? What's due before Friday? |

## GROUP 3 — CONTENT ENGINE (when creating anything)

| # | File | Use |
|---|------|-----|
| 8 | `week-1-plan.md` | The current week's plan (becomes week-2-plan.md, etc. — always the live week file) |
| 9 | `first-linkedin-post.md` | Ready-to-post pieces waiting to go live |
| 10 | `SHIP_AND_SELL_MASTER_FILE_v2.md` | Source of truth — what to write about (frameworks, hooks, ICP, offers) |
| 11 | `viral-content-writing-guide.md` | How to structure LinkedIn posts and X threads |
| 12 | `micro-copy-content-system.md` | How to write X short-form |
| 13 | `personal-stories.md` | The human lane — story bank, 1x/week rotation |

## GROUP 4 — SETUP & RUNBOOKS (only when doing that specific task)

| # | File | Task |
|---|------|------|
| 14 | `restart-plan.md` | Day 1–7 launch spine (setup checkboxes) |
| 15 | `beehiiv-setup.md` | Newsletter setup steps |
| 16 | `lead-magnet-revenue-leak-checklist.md` | Building the lead magnet |
| 17 | `linkedin-profile-optimization.md` | LinkedIn profile edits |

## GROUP 5 — REFERENCE (only when stuck or reworking)

| # | File | When |
|---|------|------|
| 18 | `voice-and-personality.md` | Voice/tone questions, banned words |
| 19 | `positioning-and-offer.md` | Reworking ICP, offers, pillars |
| 20 | `content-calendar.md` | Weekly rhythm questions |
| 21 | `outreach-playbook.md` | Outreach templates and targets |

## GROUP 6 — ARCHIVE (do not follow)

| # | File | Note |
|---|------|------|
| 22 | `personal-brand-research.md` | One-time research; contains outdated advice |

---

## THE SESSION LOOP

```
SESSION START
  AGENTS.md (auto) → memory.md → ai-partnership-protocol.md
       │
       ▼
SWEEP GROUP 2 → "Due today" checklist to Akaka
       │
       ▼
TODAY'S JOB (from week plan / sweep)
  ├── Content? → Group 3 (coach mode: Akaka attempts first)
  ├── Outreach? → leads-tracker + outreach-playbook
  ├── Setup task? → Group 4
  └── Stuck? → Group 5
       │
       ▼
SESSION END → update Group 2 trackers → APPEND one-line log to memory.md
```

## IF/THEN QUICK MAP

- New chat session? → AGENTS.md auto-loads → start at Group 1.
- Founders to engage? → leads-tracker (due today) → outreach-playbook (templates).
- Writing today's post? → week plan → Master File → writing guides → Akaka's hook attempt → AI critique → draft.
- Product signed up? → product-lab.md entry BEFORE anything else.
- Goal check? → weekly-scoreboard.md (Friday review = the ritual).
- Something went well/badly? → raw-notes.md (swipe file or lesson).

## CADENCE (who runs what, when)

| When | What | Who |
|------|------|-----|
| Mon–Sat 8:00 AM | Daily loop: sweep → checklist → content task → lead search | Scheduled automation + Akaka |
| Friday 6:00 PM | Review: scoreboard check, 3 questions, one pattern to double | Scheduled automation + Akaka |
| Sunday 5:00 PM | Batch: next week's goals set + full content batch drafted | Scheduled automation + Akaka |
| Newsletter send | Scheduled inside Beehiiv (Fridays per beehiiv-setup.md) | Beehiiv |
