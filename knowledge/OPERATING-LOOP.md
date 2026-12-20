# Ship & Sell Operating Loop

> **STATUS: ACTIVE** — The execution router. It tells an agent what to check, why it matters, and what to do next. It does not replace the strategy in `MASTER-PLAN-30-DAYS.md` or the procedures in `SOP.md`.

## 1. Session start — prevent dropped balls

1. Read `memory.md` for the current state.
2. Read this file for the decision tree.
3. Sweep `leads-tracker.md`, `product-lab.md`, `raw-notes.md`, and `performance-log.md`.
4. Tell Akaka only what is due today, then pick one action that moves the current gate.

Never send, publish, or make the primary diagnosis for Akaka. Coach Mode applies: Akaka attempts; AI critiques with **worked / fix / principle**; Akaka decides and acts.

## 2. Decision tree

```text
Gate 0 not verified? → use MASTER-PLAN §7 setup checklist only, then stop; production quotas are not due, and blank trackers are not misses.
Gate 0 verified? → continue to the branches below.
Follow-up due today? → use leads-tracker + SOP §14 outreach playbook → Akaka sends.
Active product trial / Day 3–4 observation? → use product-lab + delivery templates → draft evidence note.
No active product to study after Gate 0? → use the SOP prospecting rubric (§3) + outreach playbook (§14) → find and score candidates.
Writing or planning content? → start from a logged observation or documented investigation, then use `content-system.md` §5A + the ten territories + voice rules + Humanizer; Akaka attempts first and publishes only after review.
Founder wants a teardown or paid work? → use delivery templates + copy map.
Friday or end of week? → use performance log → identify the weakest pipeline stage and one operating change.
```

## 3. Daily rhythm (90–120 minutes total)

This rhythm applies after Gate 0. Before then, complete only the setup criteria in the Master Plan; do not mark production cadence as missed.

- **Find (20–30 min):** locate 10–15 candidates through public signals; score before studying.
- **Study (20–30 min):** inspect one to three strong products or public journeys; log evidence, never assumptions.
- **Engage (15 min):** leave 5–10 useful, unpitched founder comments.
- **Advance (15–30 min):** prepare a follow-up, evidence DM, teardown, or one content asset from a real observation.
- **Log (5 min):** record the next action and date. No open loop stays in Akaka's head.

## 4. Weekly rhythm

This rhythm applies after Gate 0. Before then, use the week for verified setup actions only.

- **Sunday:** set input commitments in `performance-log.md`; run the weekly interview (recent founder or customer conversations, surprises, decisions, wins and failures, opinion changes, methods used), then batch the next content ideas after Akaka writes hooks first. Weekly output is 5 to 8 candidate ideas only when source-backed: note missing material explicitly, dedupe against `content-post-bank.md` and the last 4 weeks of published topics, and route evidence into `raw-notes.md` and `insight-bank.md`. Never create a separate weekly-notes silo.
- **Friday:** update post and funnel data; name the weakest stage; choose one operational change for next week.
- **Monthly:** run one mock audit, DM, or pricing drill; log the lesson in `learning-log.md`.

## 5. File trigger map

| Need | Open |
|---|---|
| Strategy, ICP, offer, gates | `MASTER-PLAN-30-DAYS.md` |
| Exact process | `SOP.md` |
| Prospecting and engagement | `SOP.md` §3 (rubric) and §14 (outreach playbook) |
| A live prospect or follow-up | `leads-tracker.md` |
| Product observation or trial | `product-lab.md` |
| Pattern, line, number, or lesson to compound | `insight-bank.md` |
| Practice, recall, or mock drill | `learning-log.md` |
| Setting weekly goals or checking SOP drift | `performance-log.md` §7 (commitments) and §8 (drift) |
| Writing any content | `content-system.md` §2 (territories), §3 (series), §5A (format routing), then `voice-and-personality.md` and the Humanizer |
| End of month — what worked? | `performance-log.md` §4 (read-out) and §6 (season targets) |
| Voice or a personal story | `voice-and-personality.md`, then `content-post-bank.md` |
| Audit, scope, or client copy | `delivery-templates.md` and `copy-map.md` |

---

## 6. The day / week / month cadence — one table, one glance

> Akaka is his own ghostwriter, strategist, and publisher. This is the whole job on one page. Skills and AI agents assist; this table decides.

| Rhythm | What | Where it's recorded |
|---|---|---|
| **Every day (~90–120 min)** | ① Find 10–15 candidates (20–30 min) · ② Study 1–3 products or public journeys (20–30 min) · ③ Engage: 5–10 unpitched founder comments (15 min) · ④ Advance: prep 1 follow-up / DM / post from a real observation (15–30 min) · ⑤ Log next actions (5 min) | leads-tracker · product-lab · performance-log |
| **Every Sunday (~60 min)** | Weekly interview harvest (conversations, surprises, decisions, wins/failures, opinion changes), deduped to 5–8 source-backed candidates; batch next week's 3–4 posts from raw-notes/product-lab/insight-bank, Akaka writes rough hooks first, AI critiques with CPIO and §7 verdict, apply §7 gate below. Set weekly commitments. | performance-log §7 · raw-notes · insight-bank |
| **Every Friday (~30 min)** | Data review: post ledger + funnel chain → weakest stage → ONE operational change for next week. | performance-log §5, §10 |
| **Every month** | Run §4 month-end read-out (rank formats by median saves, set next month's mix). One mock drill (audit call / DM / pricing). | performance-log §4 · learning-log |

## 7. The per-post gate — the 7 points merged with the Four Tests

> **When it runs: once per post, at Step 5 (Edit and QA) of `content-system.md` §5A — before it is ever shown to Akaka for the publish decision. Not during drafting, not after.**

Run every post through these 9 checks. The first 7 are Christian's checklist; the last 2 are Akaka's Four Tests that it does not cover.

| # | Check | Question to ask | Kill if… |
|---|---|---|---|
| 1 | Curiosity gap | Does line 1 create an open loop the reader must close? | The post can be fully understood from line 1 alone |
| 2 | Authority anchor | Is every claim traceable to a named observation, source, or logged count? | Any claim floats without evidence |
| 3 | Slippery slide | Does every line earn the next one? | Any line could be deleted with nothing lost after it |
| 4 | Four-line rule | Are paragraphs ≤ 4 lines on mobile, formatting minimal? | A paragraph runs 5+ lines, or there are more than ~2 formatting devices |
| 5 | Dwell anchor | Is there something worth slowing down for (a table, a formula, a named framework)? | The post is skimmable in 3 seconds with nothing to stop on |
| 6 | Payoff contract | Does the close make the next post worth clicking (a real question, a promised follow-up)? | The close is "Thoughts?" or dead air |
| 7 | Read-aloud test | Read it out loud — does it sound like Akaka, not ChatGPT? | AI cadence, banned bridges, or lines Akaka would never say across a table |
| 8 | Only-me test | Is there one detail only Akaka could have written? | A competitor could post it word-for-word |
| 9 | Mechanism test | Does every claim answer HOW? | Any naked claim without a mechanism |

**Verdict routing:** **RETHINK** if checks 1, 2, 8, or 9 fail (packaging, angle, or source is wrong; fix upstream, do not polish sentences). **REVISE** if only line-level checks fail; name at most 3 highest-impact fixes. **PASS** only when all 9 checks pass. State the verdict with every reviewed draft.

Voice and line mechanics (hook window, density caps, banned bridges) still live in `voice-and-personality.md` §6 — read it before drafting, run this gate after.

## 8. The editorial mix and the funnel lens

> **Rule (revised Dec 13 2026):** Ship & Sell publishes across ten territories (`content-system.md` §2). Lifecycle is one of them. The monthly mix is a planning guide, never a weekly quota.

**Monthly editorial allocation:** product development and business models 25% · marketing, distribution and positioning 25% · technology and AI 15% · customer psychology and experience 15% · monetisation and pricing 10% · community and lifecycle 10%.

Within any territory, a piece can sit at any funnel level:

| Level | Purpose | What it looks like |
|---|---|---|
| **Top** (discover) | A take, prediction, founder story or broad opinion | One per week maximum |
| **Middle** (trust) | A practical investigation, framework, teardown or design exercise | The default. At least one investigation per week |
| **Bottom** (convert) | Proof, use cases, buying decisions | 0–1 per week. No invented case studies |

**Rules:**
- At least one **practical investigation** every week. This is the signature format, not an occasional experiment.
- At most one pure opinion piece per week.
- Do not force a lifecycle lesson into a piece from another territory. If the evidence does not connect, let the piece stand alone.
- A bottom-funnel post without evidence is banned. Public teardowns and self-built demos are the honest stand-in until clients exist.

## 9. Where teardown targets come from (the Find step, expanded)

Daily sources (20–30 min), every candidate logged in `leads-tracker.md` before any studying:

1. **X search, Latest tab** (Master Plan §5 strings): `"flat MRR" OR "stuck at" MRR lang:en -filter:replies` · `("free trial" OR trial) (conversion OR churn OR onboarding) -filter:replies` · `("roast my" OR "feedback on my") (landing OR onboarding) -filter:replies`
2. **Product Hunt** last-7-day launches — self-serve SaaS with visible signup
3. **r/SaaS and Indie Hackers** feedback / "roast my" threads — founders asking for exactly what Akaka sells
4. **Job-post lane** (`leads-tracker.md` job pipeline): companies posting lifecycle / product-marketing / growth roles — pitch the service with one verifiable product observation
5. **Qualify before studying:** the §2 YES/NO checklist; drop anyone failing 2+ items. Only 1–3 products get signed up per day.
