# THE COPY MAP — Everything I Write, and When

> **STATUS: ACTIVE** — The complete inventory of deliverables across the signup→payment journey, with the trigger for each. The rule that prevents misapplication: **you never write something because the calendar says so — you write it because a specific user state exists.** If a client asks for an asset, check the map: is the trigger real for THEIR product? If not, say so in the audit.
> Leak tags use the real 5-leak framework. Pairs with `delivery-templates.md` (templates) and `SOP.md` §10 (taxonomy summary).

---

## PART 0 — SaaS type system (run FIRST on every audit + recurring carousel series)

The type decides everything downstream: what TTV means, which leak to check first, what shape the sequence takes.

| SaaS type | THE activation event (their real TTV) | Check this leak FIRST | Sequence shape |
|---|---|---|---|
| **Usage-based** (API, AI, metered) | First *meaningful* consumption — not signup | Conversion — idling on free tier | Behavioral, usage-milestone triggered ("3 of 10 credits used"); never calendar-based |
| **Seat-based / team** | The SECOND teammate active | Onboarding — the single-player death | Two sequences: admin copy ≠ invited-user copy |
| **Service-replacement** (AI writer, schedulers) | First output they'd actually ship | Conversion — the trust gap | Proof-heavy; show output quality in email #1, address the fear directly |
| **Dev / infrastructure** | First successful integration call | Retention — implementer vs invoice-payer split | Two parallel tracks: technical + business-case; zero hype |
| **Prosumer / solo** | First job-to-be-done completed in <10 min | Onboarding — complexity kills | Minimal: fewest emails, every one earning its open; JTBD language |

**TTV is the teachable framework:** TTV isn't one number — it's defined by SaaS type. That's the public framework Akaka teaches and uses in diagnosis, discussed until dominant. One carousel per type = a 5-week recurring series.

---

## STAGE 0 — Before signup (Leak 1: Acquisition — they're deciding whether to believe you)

| # | Asset | Trigger/when | One job |
|---|-------|--------------|---------|
| 1 | Landing page promise section | Audit shows vague promise / wrong audience | One promise, one CTA, the right person believes it |
| 2 | Signup flow microcopy | Friction at the form | Remove hesitation at the exact moment it happens |
| 3 | Pricing page copy | Choice paralysis / tier confusion | Make choosing easy — tiers defined by who they're FOR |

## STAGE 1 — Day 0: just signed up (Leak 3: Onboarding)

| # | Asset | Trigger/when | One job |
|---|-------|--------------|---------|
| 4 | Welcome email | Immediate, every signup | ONE first action toward the first win — never just a greeting |
| 5 | First-run in-app copy (empty states, tooltips, checklist) | First session | Product explains itself; carry them to first win before confusion |
| 6 | Setup nudge | Behavioral: key action NOT done by day 1–2 | Same first action, new angle, one obstacle removed |

## STAGE 2 — Days 2–7: reaching first value (Leak 3)

| # | Asset | Trigger/when | One job |
|---|-------|--------------|---------|
| 7 | First-value email | Day 2–3, or after first meaningful action | "Here's what working looks like — go do that" |
| 8 | Feature spotlight | Day 3–5 | ONE feature tied to THEIR goal, never a list |
| 9 | Stalled-user nudge | Behavioral: inaction after starting | Diagnose-by-copy: name the stuck point, offer the 60-second path |
| 10 | Milestone celebration | Behavioral: user hit a milestone | Lock in the win + name the next step |

## STAGE 3 — Trial conversion (Leak 2: Conversion — where the money is)

| # | Asset | Trigger/when | One job |
|---|-------|--------------|---------|
| 11 | Mid-trial check-in | ~Day 7 of a 14-day trial | Re-open the product before habit dies; surface progress |
| 12 | Trial-ending warning | 2–3 days before expiry | Deadline decision: lead with what they BUILT, then the clock |
| 13 | Trial-expired last chance | Day of expiry + 1–2 | Final honest push, loss-framed: what they lose access to |
| 14 | Free-plan upgrade nudges | Behavioral: about to hit a plan limit | The product's success creates the reason; copy just names it — never generic "upgrade now" |
| 15 | Objection-handling email | Quiet trials | Answer the silent "is this worth it?" (case study, guarantee, FAQ) |

## STAGE 4 — They paid: revenue ops (Leak 2 — protecting money won)

| # | Asset | Trigger/when | One job |
|---|-------|--------------|---------|
| 16 | Payment receipt | On payment | Confirm + reassure + first next step — a boring receipt is a wasted touch |
| 17 | Failed-payment / dunning sequence (pre-dunning, retry, grace, final) | Card failure events | **Fastest money in the map** — recover charges lost to dumb reasons |
| 18 | Plan-change confirmations | Upgrade/downgrade event | Confirm + restate value + what changed in access |

## STAGE 5 — Retention (Leak 4 — do they come back?)

| # | Asset | Trigger/when | One job |
|---|-------|--------------|---------|
| 19 | Usage summary / value recap | Monthly | Make invisible value visible so cancelling feels like losing something |
| 20 | Unused-value reminder | Behavioral: paying for untouched features | Activate dormant value before they audit the spend |
| 21 | New feature announcement / changelog digest | On ship | A reason to log back in — HONEST RULE: if nothing's shipped in months, no email fixes this; say so |
| 22 | Inactivity re-engagement | Behavioral: 14–30 days dormant | One easy re-entry path, not a guilt trip |
| 23 | Plan-tier care (pro retention, top-tier human check-ins) | Ongoing | Best customers should feel noticed |

## STAGE 6 — Cancellation & win-back (Leak 4's last line)

| # | Asset | Trigger/when | One job |
|---|-------|--------------|---------|
| 24 | Cancellation flow (exit survey, pause, downsave, save offer) | They click "cancel" | **Highest-leverage sequence on the list; almost nobody writes it.** Match the reason for leaving with a reason to stay |
| 25 | Cancellation confirmation | After cancellation | Door open, no bitterness, what they keep |
| 26 | Post-cancel win-back | 30/60/90 days | Re-approach only with something genuinely new |

## STAGE 7 — Referral & feedback (Leak 5 — last, don't force it early)

| # | Asset | Trigger/when | One job |
|---|-------|--------------|---------|
| 27 | Review / testimonial request | Right after a SUCCESS moment, never random | Catch peak satisfaction |
| 28 | Referral ask | Same trigger window | Referring should feel like helping a friend |
| 29 | Feedback / NPS request | Periodic or post-milestone | Route problems BEFORE they become cancellations |
| 30 | Community / webinar invitations | Only if the client runs them | Belonging is retention |

---

## Connective tissue — written for EVERY email above

- Subject line + preview text (decides whether anything else gets read)
- The single ask (two asks = zero asks)
- Trigger + timing entry: calendar, behavior, or user-state? Which exact condition fires it?
- The metric it should move — no metric = the delete test fails = don't send it

## Build order if hired full-time from scratch

1. **Week 1–2: audit, don't write.** Sign up, go through everything, fill this checklist FOR their product (exists / missing / weak). Get baselines: signups/week, activation %, trial-to-paid, month-1 retention.
2. **Deliver the map** — gap analysis prioritized by revenue impact. That becomes the contract.
3. **Build in money order, not calendar order:** 11–15 (trial→paid) → 4–9 (onboarding to first value) → 17 (dunning, fast win) → 24 (cancellation flow) → 19–23 (retention) → 27–29 (referral) last.
4. **Instrument:** one metric per sequence → 30-day check vs baseline.

## The two rules that prevent wrong recommendations

1. **Behavioral beats calendar.** When a trigger exists, build the triggered version — it always outperforms "day X."
2. **Diagnosis before deliverable.** You never write asset #14 because the client asked; you write it because the audit showed free users hitting limits with no email behind it. If the audit doesn't support the asset, say so.

## Delivery standard: placement-mapped copy

Every deliverable arrives annotated with where it lives — this section → pricing page row two, this line → the empty state inside the app, this → the tooltip at step 3, this → the cancel screen. Never a floating Google Doc. The annotations quietly prove screen/flow awareness without a word about background. Also a content post: "your copywriter hands you a doc and wishes you luck — here's what should arrive instead."
