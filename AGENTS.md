# AGENTS.md — Ship & Sell Workspace

This folder is the operating system for **Akaka Favour's Ship & Sell** business — currently a **SaaS lifecycle marketing service** for bootstrapped SaaS and startup founders with existing revenue. Akaka is publicly a **lifecycle marketer**; the 5-Leak framework is his private diagnostic engine. The newsletter, portfolio site, broad revenue-systems consulting, automation services, and any agency expansion are **deferred until the first paid client**. Akaka and AI run it together until it's profitable — and until Akaka can run it alone.

---

## 1. AUTHORITY ORDER (which file wins when they conflict)

| Priority | File | What It Decides |
|----------|------|-----------------|
| 1 | `knowledge/MASTER-PLAN-30-DAYS.md` | THE strategy authority for the first-client sprint. Where any older file contradicts it, this wins. Progress is gate-based (milestones, not dates). |
| 2 | `knowledge/SOP.md` | Process authority: prospect folders, scoring, intake→delivery, scenario board, compounding systems. |
| 3 | `knowledge/delivery-templates.md` | Teardown template, proposal/scope docs, intake questions, scripts, QA checklists. |
| 4 | `knowledge/copy-map.md` | Complete deliverable inventory (30 assets, triggers, build order) + SaaS type system (Part 0) + placement-mapped delivery standard. |
| 5 | `knowledge/content-system.md` | THE content authority: 12 angle categories (A–L), 90-day engine, format testing matrix, carousel architecture, YouTube transcript protocol. Supersedes all older content files. |
| 6 | `knowledge/PIPELINE-PLAYBOOK.md` | Subagent & skill execution pipeline — how `@scout`, `@auditor`, `@outreach`, `@creator` chain into `skills/` playbooks. |
| 7 | `knowledge/memory.md` + `knowledge/ai-partnership-protocol.md` | Session state + partnership rules. |

---

## 2. EVERY SESSION — Before Anything Else

1. **Read `knowledge/memory.md`** — current state, what happened last, pending actions.
2. **Read `knowledge/MASTER-PLAN-30-DAYS.md`** + **`knowledge/SOP.md`** — the only active plan and process.
3. **Run the forgetting-killer sweep** across live trackers and surface a "due today" checklist to Akaka:

| Tracker | What to Check |
|---------|---------------|
| `knowledge/leads-tracker.md` | Follow-ups where "When" ≤ today (every lead carries its SOURCE) |
| `knowledge/product-lab.md` | Prospect folders advancing, unlogged emails, day-3/4 DMs due |
| `knowledge/learning-log.md` | This week's concept + 2 recall questions |
| `knowledge/raw-notes.md` | Today's raw material |
| `knowledge/weekly-scoreboard.md` | This week's goals |
| `knowledge/insight-bank.md` | Minimum one entry per teardown/client/week before session ends |
| `knowledge/performance-log.md` | Post ledger + conversion chain updated; Friday = 10-min ritual (weakest chain stage picks next week's fix) |

---

## 3. COMPLETE FILE MAP

### 3A. Knowledge Files (Active)

| File | Purpose | When to Read |
|------|---------|--------------|
| `knowledge/MASTER-PLAN-30-DAYS.md` | 30-day first-client sprint strategy | Every session (priority 1) |
| `knowledge/SOP.md` | Standard operating procedures | Every session (priority 2) |
| `knowledge/delivery-templates.md` | Teardown templates, proposals, intake scripts | When delivering to a client or preparing an audit |
| `knowledge/copy-map.md` | 30-asset deliverable inventory + SaaS type system | When scoping a deliverable or referencing the build order |
| `knowledge/content-system.md` | **Content bible**: 12 angle categories, format testing matrix, carousel architecture, YouTube transcript-to-skill protocol | When creating any content, choosing angles, or testing formats |
| `knowledge/content-post-bank.md` | 17 ready-to-post examples (angles redirect to content-system.md) | When drafting posts — grab templates and proven structures |
| `knowledge/PIPELINE-PLAYBOOK.md` | How subagents chain into skills | When running multi-agent workflows |
| `knowledge/memory.md` | Session state, what happened, pending actions | Every session start |
| `knowledge/ai-partnership-protocol.md` | Partnership rules between Akaka and AI | Reference when unsure about collaboration boundaries |
| `knowledge/voice-and-personality.md` | Akaka's voice traits, banned words, personality framework | **Every time content is written** — this is the humanizer reference |
| `knowledge/positioning-and-offer.md` | Positioning statement, offer ladder, pricing | When writing bios, outreach, or framing services |
| `knowledge/personal-stories.md` | Real stories Akaka has shared (never fabricate) | When adding personal anecdotes to content |
| `knowledge/outreach-playbook.md` | DM scripts, outreach sequences | When running outreach campaigns |
| `knowledge/lead-magnet-revenue-leak-checklist.md` | The public-facing 5-Leak diagnostic lead magnet | When discussing lead magnets or audits |
| `knowledge/personal-brand-research.md` | Competitive research on personal brands | When analyzing competitors or positioning |
| `knowledge/leads-tracker.md` | Pipeline: leads, stages, follow-up dates | Forgetting-killer sweep |
| `knowledge/product-lab.md` | Prospect audit tracker | Forgetting-killer sweep |
| `knowledge/learning-log.md` | Weekly learning concepts + recall questions | Forgetting-killer sweep |
| `knowledge/raw-notes.md` | Daily raw material capture | Forgetting-killer sweep |
| `knowledge/weekly-scoreboard.md` | Weekly goals and metrics | Forgetting-killer sweep |
| `knowledge/insight-bank.md` | Insights from teardowns, clients, reading | Forgetting-killer sweep |
| `knowledge/performance-log.md` | Post ledger (Format Type, Virality Pattern, Saves/Bookmarks), conversion chain, Friday ritual | Forgetting-killer sweep + every content review |
| `knowledge/vps-setup-runbook.md` | Technical VPS deployment guide | Only when deploying or debugging server infrastructure |
| `knowledge/business-simulation.md` | Revenue/growth projection models | When discussing financial planning |
| `knowledge/content-calendar.md` | Scheduling and calendar views | When planning weekly content batches |
| `knowledge/first-linkedin-post.md` | Akaka's inaugural LinkedIn post (reference) | Historical reference only |

### 3B. Knowledge Files (Deferred — DO NOT EXECUTE before first paid client)

These exist on disk but are **not active instructions**:

- `knowledge/SHIP_AND_SELL_MASTER_FILE_v2.md` — Old master file (superseded by MASTER-PLAN-30-DAYS)
- `knowledge/system-flow.md` — Old system architecture
- `knowledge/restart-plan.md` — Old restart plan
- `knowledge/week-1-plan.md` — Old week-1 plan
- `knowledge/beehiiv-setup.md` — Newsletter setup (deferred)
- `knowledge/linkedin-profile-optimization.md` — Old profile optimization doc
- `knowledge/viral-content-writing-guide.md` — Old content guide (superseded by content-system.md)
- `knowledge/micro-copy-content-system.md` — Old micro-copy system (superseded by content-system.md)
- `copy-drafts/` — Draft newsletter copy (deferred)
- `copy-newsletter/` — Newsletter product spec, curriculum, learning library (deferred)

---

## 4. SUBAGENTS

Subagents live in `.opencode/agents/`. Each is a specialized AI persona:

| Subagent | File | Purpose | When to Use |
|----------|------|---------|-------------|
| `@creator` | `.opencode/agents/creator.md` | Content & personal brand engine. Writes hooks, LinkedIn breakdowns, X posts, carousels. Auto-chains 7 skills. | Anytime content is being created |
| `@scout` | `.opencode/agents/scout.md` | Product discovery. Finds SaaS products to audit. | When prospecting for new audit targets |
| `@auditor` | `.opencode/agents/auditor.md` | SaaS lifecycle auditor. Runs the 5-leak diagnostic. | When performing a product teardown |
| `@outreach` | `.opencode/agents/outreach.md` | DM and outreach execution. | When reaching out to prospects |
| `@product-marketing` | `.opencode/agents/product-marketing.md` | Product marketing strategy. | When building go-to-market or positioning assets |

---

## 5. SKILLS

Skills live in `skills/`. Each contains a `SKILL.md` with instructions an AI agent reads to perform specialized tasks.

### 5A. Custom Skills (Ship & Sell)

| Skill | Path | Purpose | When to Read |
|-------|------|---------|--------------|
| **Virality Patterns** | `skills/virality-patterns/SKILL.md` | Virality pattern library: Hook Stacking (4-layer), 1-3-1 Rhythm, 5-Element Micro-Story, N-4 Idea Filter, 11-Word Follow-Up Bridge, Setup-Tension-Payoff, Asymmetric Pacing, Common Enemy | **Before writing any post** — pick the right pattern first |
| **Carousel Writer** | `skills/carousel-writer/SKILL.md` | LinkedIn PDF carousel engineering: 8-slide architecture, physical specs (1080×1350, 4:5), retention loop rules, slide-by-slide scripting template | When creating a LinkedIn carousel/document post |

### 5B. Installed Skills (Third-Party)

| Skill Pack | Root | Key Sub-Skills | When to Read |
|------------|------|----------------|--------------|
| **Humanizer** | `skills/humanizer/SKILL.md` | Anti-AI writing pass. Strips filler, varies sentence lengths, eliminates robotic transitions. | **Every content draft** — final pass before presenting to Akaka |
| **LinkedIn Skills** | `skills/linkedin-skills/SKILL.md` | 12 sub-skills: `linkedin-hook-extractor`, `linkedin-post-writer`, `linkedin-comment-drafter`, `linkedin-content-planner`, `linkedin-employee-advocacy`, `linkedin-engager-analytics`, `linkedin-humanizer`, `linkedin-interviewer`, `linkedin-profile-optimizer`, `linkedin-reply-handler`, `linkedin-repurposer`, `linkedin-thread-monitor` | When writing LinkedIn content (creator auto-chains the key ones) |
| **Marketing Skills** | `skills/marketingskills/SKILL.md` | 50+ sub-skills covering: `copywriting`, `cro`, `onboarding`, `churn-prevention`, `cold-email`, `pricing`, `referrals`, `lead-magnets`, `prospecting`, `offers`, `signup`, `ab-testing`, `analytics`, `competitor-profiling`, `content-strategy`, `seo-audit`, `product-marketing`, `revops`, `sales-enablement`, and more. Also includes `tools/` directory with 80+ integration guides and CLI scripts. | When performing lifecycle audits, building deliverables, or running marketing campaigns |

---

## 6. HARD RULES

- **ONE session at a time.** `memory.md` is **append-only** — never rewrite or delete another session's entries.
- **Coach mode:** Akaka attempts first (hooks, comments, analyses); AI critiques, then shows its own version for comparison. AI never publishes or sends. Akaka never publishes unedited.
- **Never fabricate:** No invented client work, no fake case studies, no fake backstory, no fabricated signups, no manufactured stories. His real story: copywriting → revenue systems. Real material only.
- **Content must have soul:** Posts cannot be 100% clinical SaaS advice. Human warmth, humor, real-life moments must be woven in. Not like a boyfriend who only talks about work.
- **Run humanizer on every draft.** Zero-AI-cadence pass before presenting anything to Akaka.
- **Test different formats explicitly:** Waterfall, listicle, photo+text, PDF carousel, thread, personal belief, dashboard tool — rotate and log results in `performance-log.md`.
- **The real 5-Leak framework:** 1 Acquisition → 2 Conversion → 3 Onboarding → 4 Retention → 5 Referral. Never use corrupted variants (AARRR is internal intake vocabulary only — mapping in MASTER-PLAN §3).
- **Privacy:** Research privately, deliver teardowns privately, publish only anonymized patterns / aggregated data / self-built examples / permission-based case studies. Never name, screenshot, or expose a founder's business without explicit permission.
- **Update all trackers at session end.** Nothing lives only in chat memory — if it happened, it's in a file.

---

## 7. AKAKA'S CONTEXT

- Port Harcourt, Nigeria (WAT). Bootstrapped, no audience yet (~65 LinkedIn / ~62 X followers as of Sep 2026). Phone-only workflow.
- One-liner: "I help SaaS and startup founders turn signups into retained, paying users — through lifecycle marketing."
- Offer ladder: 3 free audits (first 3 only, then closed) → \$500 audit → \$1,500 fix → \$2,500 implementation → retainer/larger builds discussed per client.
- Voice: founder-to-founder, sharp, no-fluff, specifics only. Banned-words list in `knowledge/voice-and-personality.md`.
