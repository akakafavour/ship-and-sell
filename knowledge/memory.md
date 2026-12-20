# Memory — Daily State

> **STATUS: ACTIVE** — Read every session.

> ⚠️ **HOW TO READ THIS FILE:** everything below is an append-only history. Entries dated before Sep 24 2026 describe the **old "Revenue System Strategist" positioning, the old offer ladder, the Beehiiv newsletter era, and the old file names**. All of that is superseded. The only current identity is in `positioning-and-offer.md`, the only current pricing in `MASTER-PLAN-30-DAYS.md` §4, and the only current file map in `AGENTS.md` §4. **Never quote a pre-H5 entry as a current fact.** If a statement here contradicts those three files, those three files win.


**Last updated:** Sat Dec 13 2026 (session H22 - LinkedIn OS audit fixes applied: flagship removed, bank rebuilt to 12 LinkedIn-first prompts, CPIO plus verdicts, weekly interview, small-sample rule; section 10 left alone by Akaka)

## What happened Dec 8 — session H18 (GitHub skill research: proven only, updates applied, gate fixed)
- **Akaka's directives:** find proven skills on GitHub and replace the two unproven customs; update the owned packs to their newest versions; add skills for X and Instagram growth, copywriting that teaches, and trend awareness ("I do not keep up with trends"); drop the public-speaking idea ("I want to expand to opportunities" — trend/research skills cover that); fix the gate so the hiring-post service pitch lane can quote paid work.
- **Updates applied (repo `skills/` replaced with newest upstream; global mirrors refreshed):** humanizer 3.1.0 → **4.0.0** (blader/humanizer, 78,060★, MIT) · marketingskills 2.11.20 → **2.14.47** (coreyhaines31/marketingskills, 65,015★, MIT) — all 15 installed modules updated (e.g. copywriting 2.1.0→2.3.6, prospecting 1.2.0→1.8.0) and `reverse-engineer-marketing` added globally · linkedin-skills 1.1.19 → **1.1.32** (sergebulaev/linkedin-skills, 6,470★, MIT) — all 11 modules updated.
- **Customs replaced (global; vendor copies kept here as authored reference):** `virality-patterns` and `carousel-writer` removed from the global set; proven equivalents installed: `viral-hooks`, `storytelling`, `anti-ai-writing`, `dumbify` (artemnovitckii/content-skills, 203★, MIT) and `hook-writer-sms`, `carousel-writer-sms`, `content-strategy-sms`, `platform-strategy-sms` (blacktwist/social-media-skills, 703★, MIT). References updated in `.opencode/agents/creator.md`, `knowledge/content-system.md` §5, and `AGENTS.md` §5.
- **New packs installed globally (ZCode `~/.zcode/skills/`, now 69 skills):** `x-agent-skill` 11 modules (Jakeschincariol, 142★) and `instagram-agent-skill` 13 modules (12,569★) — MIT, no API keys, no auto-posting ("these skills write, you post"), built-in never-fabricate rules (`{{your number}}` placeholders), research skills that rank by outlier multiple against the account's own median and ban scraping; 8 book frameworks (wondelai/skills, 3,127★): made-to-stick, contagious, influence-psychology, storybrand-messaging, obviously-awesome, hundred-million-offers, improve-retention, mom-test; `personal-brand` (arnabbagxd/Brand-building-skills, 967★). LinkedIn stays on sergebulaev's pack (more current than the Jakeschincariol LinkedIn pack; both were considered).
- **Gate fix (Akaka's "fix" ruling):** the hiring-post service-pitch lane is now exempt from the Gate 1 quote rule. Written into `MASTER-PLAN-30-DAYS.md` §7 (the exemption clause + Gate 2 note) and §10, `SOP.md` §14 + §15, `delivery-templates.md` §5, `.opencode/agents/outreach.md`, `knowledge/leads-tracker.md` (job-pipeline status chain `found → pitched → reply → call → proposal → offer → dead`), and both global agent mirrors (`outreach`, `product-marketing`). Rules: live linked role post, one verifiable product observation, no invented results, Akaka sets every price, one follow-up then dead. The founder cold-outreach gate is unchanged.
- **Trends (Akaka's "I don't keep up" point):** the proven engine is `last30days-skill` (mvanhorn, 81,939★, MIT) — researches any topic across Reddit, X, YouTube, TikTok, HN, arXiv and more for the last 30 days. **Not installed yet:** it is a Python+Rust application (920 files) and this machine has no Python. Reddit/HN/arXiv/Techmeme work free without keys; X/TikTok/Instagram sources need API keys. Awaiting Akaka's decision on installing Python, then it can be set up. Until then, the `ig-viral`/`x-viral` research skills cover "what's working right now" manually (they are browser-reading, not scraping, by design).
- **Safety scan:** clean across all seven new/reviewed packs — no credentials, no network calls, no code-execution tricks, no instruction-override wording in any instruction or code file (the Instagram research skill's optional yt-dlp fallback for public YouTube Shorts was reviewed and is a documented, legitimate second corpus).
- **Teaching:** `learning-log.md` already contains the teaching system (concept of the week, recall questions, attempts & feedback, mock drills, "can now do" list, and the wrote-myself vs AI-drafted ratio). The new craft skills plug into it as source frameworks when Akaka starts the teaching phase he described.
- **Public speaking:** dropped per Akaka.
- **Not done:** no posting, no outreach, no profile changes, no git commit (H16–H18 edits uncommitted in the local clone).

**Last updated:** Mon Dec 8 2026 (session H17 — skills and agents installed globally; this folder is now Ship & Sell only; two lanes recorded)

## What happened Dec 8 — session H17 (global install, workspace split, Xweblaunch named, lanes recorded)
- **Akaka's directive:** install the skills and agents globally and set everything up so that the only remaining setup step is the social media profiles.
- **Global install:** skills from `skills/` were installed to `~/.zcode/skills/` so they load in every ZCode workspace: carousel-writer, humanizer, virality-patterns, 11 of the 12 linkedin modules (linkedin-employee-advocacy skipped: it is built for company teams and Akaka is solo), and 15 marketingskills modules picked for this business (prospecting, cold-email, copywriting, copy-editing, onboarding, churn-prevention, signup, emails, cro, pricing, product-marketing, customer-research, offers, marketing-psychology, referrals). The other 35 marketingskills modules stay vendored in `skills/` and were not installed globally.
- **Agents:** the 5 agents were installed to `~/.zcode/agents/` in ZCode frontmatter, with the corrected identity, repo-relative knowledge paths, skills referenced by their global names, and Bash/Edit/Write/Agent disallowed so "never sends, never publishes" holds at the tool level. The copies in `.opencode/agents/` remain the source; the global copies are mirrors. Edit here first.
- **Identity corrections applied to the agent files (repo and global):** all five now say Product & Growth Strategist with lifecycle marketing as the specialty; `creator.md` private-lane guard matches the H16 revision; `outreach.md` dangling `knowledge/outreach-playbook.md` reference repointed to `SOP.md` §14–15; `product-marketing.md` cadence line corrected (it said 1 post/day; the Master Plan says 3–4 posts/week from real evidence); `scout.md` states that location is never a scoring factor.
- **Workspace split (Akaka's directive):** this folder is Ship & Sell only. The agency now lives in its own sibling folder, `agency/`, outside this repo, holding its reference card and the December web design offer. The combined two-business summary file was split and removed. Laptop funding notes were dropped from this folder.
- **Xweblaunch:** the agency is called Xweblaunch (Akaka's usage). The H16 note calling that name "retired" was a misreading and is withdrawn.
- **System-level rulings (prose, no file churn; fold into the plan at Akaka's refinement pass):**
  1. **Distribution:** LinkedIn primary (outreach and editorial), X secondary (conversations and repurposed posts), Instagram tertiary (carousels repurposed from LinkedIn investigations, after LinkedIn is running). One investigation adapted per platform, never three content businesses.
  2. **Hiring-post service pitch lane:** when a company posts a product marketing, lifecycle, or growth role, Akaka may pitch the service instead of applying (his example shape: a $90K/yr role pitched as a ~$3K/month engagement). Rows go in the job pipeline in `leads-tracker.md`, labelled as service pitches. Price and scope are set per pitch by Akaka. **Open question for Akaka:** the Master Plan gates paid quotes behind Gate 1 (3 free teardowns delivered); whether this lane may quote before Gate 1 is his decision and is not yet made.
  3. **Agency wall:** personal profiles carry Ship & Sell only. Web design is pitched privately (WhatsApp, email, DMs), never on the personal feed. A SaaS or digital-product founder who needs a website is a Ship & Sell engagement; every other website is Xweblaunch.
- **Akaka's working instruction:** do not rush. Nothing is posted, sent, or changed on a live profile until Akaka finishes setup and says go. Akaka will direct the content, targeting, writing, and pitching refinement.
- **Not done this session:** no content published, no outreach sent, no profile changed, no git commit. All repo edits from H16 and H17 are uncommitted in the local clone.

**Last updated:** Mon Dec 8 2026 (session H16 — identity harmonized to Product & Growth Strategist; builder lane permitted; POST 16 removed; geography opened; USD ladder confirmed)

## What happened Dec 8 — session H16 (identity corrected to the evolved direction; business split formalized)
- **Akaka's decisions (Dec 8 2026):** ① adopt the §4 USD price ladder as-is ($0×3 teardowns → $500 → $1,500 → $2,500 → retainer) — no ₦ experiment pricing, pricing debate closed; ② public identity harmonized — headline `Product & Growth Strategist | Building Digital Products, Product Research, Positioning & Growth Systems | Ship & Sell`, with lifecycle marketing / activation / retention kept as searchable specialty keywords everywhere; ③ ICP geography opened — any region or country, the only filters are ICP fit and ability to pay the ladder; ④ business split formalized — Ship & Sell is the active personal-brand business; the web agency ("Xweblaunch" name retired by Akaka, new name pending) is a separate light lane run by the two friends while Ship & Sell is the focus: website work for SaaS/product founders routes to Ship & Sell, all other websites to the agency; agency menu and starters recorded in the workspace master file; ⑤ nothing publishes until Akaka finishes setup (skills/tools/profiles).
- **Identity edits applied:** AGENTS.md §1 + Rules 10–11, README.md, MASTER-PLAN §1 ruling (supersedes Sep 24 ruling) + §2 geography ruling, positioning-and-offer.md Identity + profile spec (re-opened by this revision — headline/banner/X bio updated), voice-and-personality.md §1 identity line, delivery-templates.md signature.
- **Builder lane un-banned:** AGENTS Rule 11 and MASTER-PLAN §9 revised — documenting real Ship & Sell build progress is now a permitted editorial lane (the brand is "the business behind the product"); struggle-porn, follower-count vanity, and invented anecdotes stay private; Zero Fabrication still governs everything. The phrase "building in public" remains banned as a cliché label (voice §2) — show the work without the label.
- **POST 16 removed** from `content-post-bank.md` (it was a prohibited draft built on the old ban).
- **Deleted: nothing else.** memory.md stays append-only; historical entries untouched. Content engine (content-system angles, post-bank drafts, insight-bank labels) intentionally NOT rewritten yet — Akaka will direct that refinement pass after setup.
- **Next:** Akaka completes setup (skills/tools/profiles). LinkedIn profile update will be applied via browser with Akaka's approval (Coach Mode). No content published and no outreach sent this session.


## What happened Oct 30 — session H15 (learn content writing/strategy/branding/LinkedIn/X — done)
- **Akaka's directive:** go and learn content writing, strategy, branding, LinkedIn and X content.
- **Three study agents mined the installed corpora** (linkedin-skills 14 files, marketingskills 15 files, humanizer full SKILL.md) + a 2026 web check (postiv.ai 360Brew analysis, Hootsuite brand-voice guide — web confirmed corpus: saves > likes, dwell top-3 signal, comment quality over volume; brand-voice web results were generic, our files are stronger).
- **Codified as `voice-and-personality.md` §6 "LINE CRAFT — the learned ruleset"** (single home; `content-system.md` §4 now points to it). Highest-value rules: never open with a question (invert into the number, question goes to close: −34% vs +3%); number-first line 1 with odd precision; "How I" beats "How to" 2–3×; flat failure in first 3 lines; ONE contrast + ONE triple per post max; every abstract line pays with a specific within two lines; banned bridges are deleted not rephrased ("leverage→harness is not a fix"); no manufactured sentence-length seesaws; flat uncomfortable facts carry vulnerability (announced candor is an AI tell); state ≠ milestone lane confirmed with max 1/week; specific experience-anchored questions +20–40% vs "Thoughts?"; punchline turn = shares, question = comments; Humanizer scored per paragraph (3+ markers = rewrite paragraph); saves ~5× a like, links in body −40–60%, X first-8-words specific claim.
- **Contradictions found in the corpora (resolved in §6):** em-dash zero-ban (Akaka's H11 lock) vs vendor cap (~1/100 words) — Akaka's rule stands, noted for the record; fragment stacks praised in one vendored file vs banned in the stricter/later ai-tells file — stricter wins; "Agree?"-style CTAs both banned and used in vendored templates — real-question rule governs.
- **No new files created** (Akaka's standing rule). Log only; trackers untouched.

**Last updated:** Thu Oct 30 2026 (session H14 — CV rebalanced away from content/social keywords; job lane priority rule)

## What happened Oct 30 — session H14 (CV sells lifecycle, not content)
- **Akaka's observation:** the system over-focuses on content writing/strategy for platforms, brand, and voice building. Most actionable instance: the CV's skills row was 6/14 content-social-brand keywords (Content Strategy, B2B Content Writing, Social Media Marketing, Brand Voice Development…), which reads as "content writer" to a lifecycle/CRM hiring manager.
- **CV fixed:** skills row renamed "Lifecycle & Growth" and rebuilt: Customer Journey Mapping · Lifecycle Marketing · Email Marketing · Onboarding & Activation · Retention Marketing · Marketing Automation · Behavioral Trigger Campaigns · Audience Segmentation · A/B Testing · CRO · Funnel Analysis · CRM Marketing. Copy row trimmed to lifecycle-first (Email Sequences, Onboarding Copy, In-App Microcopy lead; Long-Form/Blog/Newsletter/SEO dropped). Publishing bullet reframed as "turns logged product studies into content" (no voice/brand framing).
- **Priority rule added to leads-tracker job section:** until an offer lands, application hours come before content production hours; content engine is standby IP; teardowns of hiring companies do the selling, posts do not.
- **System-level ruling (prose, no file churn):** the content machinery (content-system, post bank, voice file) stays as Ship & Sell reference IP and is NOT the active lane during the job hunt. The active loop is: role → JD tailoring → application → teardown sample. `akaka-favour-cv.pdf` still needs re-export from Word.

**Last updated:** Thu Oct 30 2026 (session H13 — file-count reduction 22 → 17; CV honesty fix; jobs section added to leads-tracker)

## What happened Oct 30 — session H13 (consolidation: fewer files, CV repaired, jobs pipeline placed)
- **Akaka's directive:** no new files, fewer files, fix the CV, don't stop. The `jobs-tracker.md` suggestion was deliberately NOT created as a new file — the job-hunt pipeline lives as a section inside `leads-tracker.md`.
- **Five files merged into their hosts (22 → 17 operating files):**
  - `weekly-scoreboard.md` → `performance-log.md` (now "Commitments, Ledger & Pipeline": §6 season targets, §7 weekly commitments, §8 SOP drift, §9 independence check, §10 Friday commitments review, §11 blank template; the scoreboard-only outcome row "teardowns → paid ≥ 1 in 3" preserved in §2).
  - `profile-optimization.md` → `positioning-and-offer.md` ("Profile setup" section; archives by marking the section ARCHIVED).
  - `outreach-playbook.md` → `SOP.md` §14 (evidence paths, sequence, message structures, boundaries).
  - `PIPELINE-PLAYBOOK.md` → `SOP.md` §15 (agent operating sequence, roles, pipeline: commands, gates, boundary). AGENTS §3 hierarchy updated accordingly.
  - `lead-magnet-revenue-leak-checklist.md` → `delivery-templates.md` §7 (client-facing one-pager + build notes).
- **All live cross-references updated:** AGENTS §3/§4 (17-file map), OPERATING-LOOP decision tree + trigger table, SOP §7, performance-log internal pointers, leads-tracker rules line. Known residue (agents untouched per Akaka's earlier instruction): `.opencode/agents/outreach.md` still names `knowledge/outreach-playbook.md` — harmless, it also reads `SOP.md`, which now owns that content.
- **CV fixed in place (`akaka-favour-cv.docx`), zero fabrication enforced:** summary rewritten to the honest spec-work frame (no implied paying clients; "planned and executed content strategies" → "built a complete content system"); founder bullets now claim only what exists (5-Leak framework + logged signup studies, 30-asset copy inventory, delivery system, content system — the "manage full client workflow" bullet is gone); the 10-title "ROLES I AM APPLYING FOR" section deleted from the CV (three target lanes live in `leads-tracker.md`'s job section instead); Figma removed from Tools (Akaka doesn't use it — memory session E); GitHub handle added to the contact line. **`akaka-favour-cv.pdf` is now STALE — re-export it from Word after reviewing the docx.**
- **Job-hunt rules stored in leads-tracker:** three lanes in fit order (lifecycle/email/CRM at SaaS + dev-tools → growth/PMM associate at startups → content at dev-tools); no generic applications (JD-tailored CV + 3-block letter before `tailored` status); teardown-of-the-hiring-company attached to lifecycle applications when public evidence supports it; weekly chain review found → applied → replies → screens → interviews.

**Last updated:** Thu Oct 30 2026 (session H12 — full workspace audit + cleanup)

## What happened Oct 30 — session H12 (full audit, dedup + dangling-ref repair; skills/agents left untouched per Akaka)
- **Audit ran read-only first:** 91 exact-duplicate files found, ALL inside `skills/linkedin-skills/.codex-marketplace/` (a self-mirror generated by that package's own sync script — vendored, not ours). Zero duplicate files in `knowledge/`. AI-jargon scan of own files clean; only formatting artifacts (LaTeX `$\ge$` / `$\rightarrow$`) turned up. Mid-audit, commit d06644f (H11) deleted `archive/` and the two superseded guides.
- **Dangling references repaired:** AGENTS.md §4 intro + README no longer claim the deleted guides exist; OPERATING-LOOP file-trigger row updated; lead-magnet build-note and profile-optimization no longer point at the deleted `archive/` (profile file now archives via its own STATUS line).
- **SOP repaired:** verbatim duplicated volume-ruling paragraph removed from the §13 tail; §6 now points at MASTER-PLAN §11 (was the wrong §7); watchlist row now states the SOP rubric is the authority that agent-file copies must match.
- **performance-log de-duplicated vs weekly-scoreboard:** retitled "Performance Log — Content & Pipeline Ledger", scoped to measurement only; both duplicate commitment tables replaced with a pointer to weekly-scoreboard §2; ledger format column realigned to content-system §4A format names (was: Waterfall/Listicle/Tool/Photo — vocabulary from a dead system); Friday ritual split (data half §5 here, commitments half in scoreboard §6); LaTeX artifacts cleaned.
- **Contradiction guards added (knowledge side only):** content-system §3 now explicitly kills the old "post daily at 9:00 AM" cadence still printed in `skills/virality-patterns/SKILL.md` and `.opencode/agents/product-marketing.md`; positioning-and-offer free-teardown line aligned to the "testimonial never owed" ruling in MASTER-PLAN Gate 1; content-post-bank story prompt 1 (empty dashboard) marked ❌ REJECTED, matching voice prompt #2, with voice §3 declared the governing story bank.
- **Pattern accumulator consolidated:** the 3 counted patterns migrated from raw-notes §2 → `insight-bank.md` §1, now the single home (welcome-email-as-login-receipt ×5 · day-3 trial silence ×4 · hidden-limits ×3, first seen Sep 2026). Older references to the "raw-notes accumulator" (e.g. H9) mean insight-bank §1 from now on.
- **Annotated, not deleted (append-only):** the old "Pending actions" section below is stamped HISTORICAL — it still instructs the dead Revenue-Systems-Strategist identity, Beehiiv setup, and Newsletter #1, and must never be executed. learning-log Money-Path row now notes its section refs point at the pre-H5 master file. leads-tracker "daily lead engine" wording updated to the SOP sweep.
- **CV location update:** the CV now lives at the repo root (`akaka-favour-cv.pdf` / `akaka-favour-cv.docx`, untracked) — this supersedes the H10 absolute path below.
- **Left untouched per Akaka (known residue in skills/agents):** virality-patterns still prints "post daily at 9AM" ×3 and contains fabricated hook examples (creator.md's guard covers those); product-marketing.md still says 1 post/day at 9:00 AM; scout.md watchlist says 30 days (SOP's 2 weeks rules) and has LaTeX artifacts; carousel-writer hardcodes a teardown CTA without the slot/gate check. Fix all of these in a dedicated skills/agents pass when Akaka says go.

**Last updated:** Fri Oct 30 2026 (session H11 — Modular resonance lenses codified into OS)

## What happened Oct 30 — session H11 (Brand voice & modular resonance lenses codified)
- **Akaka corrected the voice framing:** Do **not** hardcode specific creator names or imitate individual personalities. The goal is modularity and flexibility: extract the underlying structural methods and mechanics (rhetorical tension, perspective contrast, behavioral cause-and-effect) while keeping the voice authentically Akaka's own.
- **Baked into `knowledge/voice-and-personality.md` (§5) & `skills/virality-patterns/SKILL.md` as modular approaches:**
  1. *Lens 1 (The Noise vs. Reality Callout):* Loud advice/impressions contrasted with quiet, unglamorous retention and onboarding realities.
  2. *Lens 2 (The Honest Builder Paradox):* Outsider simplicity vs. insider execution friction; humility and craft respect.
  3. *Lens 3 (The Behavioral Reframe):* Reversing timeline assumptions on lagging metrics (e.g., churn decided at initial drop-off, not renewal).
- **Core safeguards locked:** Zero em-dashes (`—`), zero unprompted location drops, zero robotic AI filler words, punchy lines, fully open to exploring and mixing new narrative styles freely.

**Last updated:** Wed Oct 29 2026 (session H10 — LinkedIn About + URL applied via browser; CV drafted)

## What happened Oct 29 — session H10 (LinkedIn applied live; CV created)
- **Browser subagent (H10) applied two LinkedIn changes automatically:**
  1. About section fully updated and saved — exact approved copy live at linkedin.com/in/akakafavour.
  2. Custom URL changed from default hash (akaka-favour-490188291) to `akakafavour`. Profile now at https://www.linkedin.com/in/akakafavour/
- **Profile-optimization.md criteria 1 and 2 now met** (headline + URL + About updated). Still pending: banner upload (manual), verify badge (manual), Skills pin (manual), X banner + category fix.
- **CV drafted** at `C:\Users\Owner\.gemini\antigravity\brain\203d849e-8435-4d9a-a6c7-9e5dfbf5c519\akaka-favour-cv.md` — covers Lifecycle Marketer identity, Ship & Sell, Vartex Architects, full-stack skills, and project portfolio. Placeholders: email, exact Vartex dates, portfolio URL.

**Last updated:** Mon Oct 26 2026 (session H9 — live-profile audit vs identity lock)

## What happened Oct 26 — session H9 (profile audit + rewrites delivered)
- Audited live profiles from screenshots (LinkedIn, X, Instagram) against the identity lock: **every platform still carries the dead "Revenue Strategist / Revenue Systems Strategist" identity + dev references** — LinkedIn headline + banner, X bio + banner + pinned (Jul 14 "systems problem"), IG name/bio. None of the four completion criteria in `profile-optimization.md` met. Full before→after rewrites delivered in chat (prescribed copy from `profile-optimization.md` as base).
- **Akaka's corrections applied:** (1) **NO location in profile copy** — "Port Harcourt" line stripped from the About draft ("am remote"); daily-life PH observations may still fuel POSTS per AGENTS rule 4, but profiles stay location-free. (2) Pinned-post draft built on voice-prompt #2 (30-second drop-off) **REJECTED as fabricated** — "lies." `voice-and-personality.md` updated: #2 rejected, #3 narrative flagged unverified (accumulator ×5 count is the only usable signal).
- **Pinned rebuilt from real logged signal:** `raw-notes.md` accumulator "welcome email acts merely as login receipt" seen ×5 (Sep 2026) — count-faithful draft ending with the "happy to look" invitation. Second real post candidate logged Sep 11: marketing tool demanding card details before any UI value.
- Pending from H9 (Akaka's clicks): apply LinkedIn headline/About/banner, X bio/banner/pinned, IG bio; claim custom URL `linkedin.com/in/akakafavour`; verify badge; Featured = 5-Leaks checklist PDF (asset exists, marked client-facing). Scoreboard action: profiles applied = the session's real action.

**Last updated:** Sun Oct 11 2026 (session H8 — launch-readiness workflow alignment)

## What happened Sep 24 — session H5 (identity + pricing + content system + git)
- **Identity LOCKED (final, never reopens):** Akaka is publicly a **lifecycle marketer**. "Revenue strategist" dead — nobody searches it. One-liner everywhere: "I help SaaS and startup founders turn signups into retained, paying users — through lifecycle marketing." The 5 Leaks = private diagnostic engine only.
- **Offer ladder REBUILT (replaces $300 founding / $500 Review / $1.5-3K range):** 3 free audits (first 3 ONLY, then door closes — the cap is the scarcity) → $500 audit flat → $1,500 fix flat (placement-mapped copy, 50% upfront, 7 days) → $2,500 implementation flat → retainer/bigger builds negotiated (internal guidance $500-1,500/mo). Full-ladder client = $4,500. $50 tripwire tier considered and REJECTED. Conversion rule: 3 free audits + zero fix-conversations = fix the leak-math page, not the price; founding discount = contingency only if first 10 paid asks stall on price specifically.
- **Leak math codified** (SOP §4, delivery-templates §2): every audit's final page quantifies monthly bleed (signups × [benchmark − actual] conversion × price × retention) so $1,500 reads cheap. Friction reducers: 50/50 split, fixed deliverable list, honest no-guarantee line, market anchor on hesitation.
- **Pillar 4 (builder's diary) made PRIVATE** — learned and used, never posted. Three pillars re-weighted: Teaching 45 / Lab 35 / Neglected truths 20. Opinions about the CRAFT = weekly flavor across all three (opinions about journey = banned).
- **TTV ruling:** teachable + diagnostic framework — TTV isn't one number, it's defined by SaaS type. **SaaS type system created** (copy-map PART 0): usage-based / seat-based / service-replacement / dev tools / prosumer → each with activation event (= their TTV), first leak to check, sequence shape. Doubles as recurring 5-week carousel series.
- **Placement-mapped copy = delivery standard** (copy-map + QA checklist): every deliverable annotated with where it lives (screen/section/empty state/tooltip). Never a floating doc.
- **Created `content-system.md`** (THE content authority; supersedes viral-content-writing-guide + micro-copy-content-system, both added to DEFERRED list): 17-angle topic bank, 90-day engine (LinkedIn 9am daily, X 2-3 repurposes, IG at day 30-45, Sunday batch, 30/60/90 double-down reviews), four tests (scroll/only-me/mechanism/out-loud), daily rep loop + deconstruction habit, scheduler = Buffer free now → Postiz self-hosted on the VPS later.
- Client-zero concept affirmed: Akaka applies his own services to himself — as private learning, not public content.
- Honest probability framing given: ~90% odds ≥1 free-audit client in 30 days of real execution; 60-80% paid within 90; failure mode = execution collapse, not market.
- **Git initialized + pushed** to private GitHub repo (akakafavour/ship-and-sell) — commit-and-push after file updates from now on, so history + revert exists.
- AWS VPS provisioning started (browser): sign-in page opened at eu-north-1; Akaka to log in himself, then AI provisions t3.small Ubuntu + full stack (runbook in vps-setup-runbook.md).

**Last updated:** Wed Sep 24 2026 (session H4 — "go": gate ladder + scenario board + compounding systems live)

## What happened Sep 24 — session H4 (Akaka's corrections applied + systems built)
- Akaka's corrections from the simulation feedback: (1) ZERO dev references anywhere in the business (dev-client outreach line killed too); (2) the ladder is MILESTONE-gated, never time-based; (3) warm-contact outreach largely dead — none of his contacts own SaaS/digital businesses (one-line "know anyone building software?" text to dev clients optional only — now de-emphasized per dev rule); (4) posts must sound human (lowercase, one idea, one true specific, opinion you'd say out loud — AI-cadence ban).
- **MASTER-PLAN §7 rewritten as the GATE LADDER:** GATE 0 setup → GATE 1 proof (3 teardowns + 3 testimonials + a "what would it cost?") → GATE 2 first money (2 paid $300 fixes + day-30 numbers) → GATE 3 founding rate dies ($500 standard) → GATE 4 build tier opens (client-pull) → GATE 5 recurring floor (2 retainers); gates 6-10 in §11. Weekly rhythm kept as engine default, not schedule. Stuck = the gate tells you what's broken.
- **SOP additions:** §12 client scenario board (6 scenarios: conversion/$300 fix, onboarding/free teardown, retention/$500 review + honest-decline branch, greenfield/$1.5-3K copy build, implementation-only add-on, poor-fit decline); §13 compounding systems description.
- **Created `insight-bank.md`:** 4 sections — Patterns (with seen-× counters, increment-don't-duplicate rule) · Problems→Fixes · Lines that worked · Numbers. Minimum one entry per teardown/client/week. Long-game: "across N clients, X moved Y."
- **Created `performance-log.md`:** post ledger (verdict: double/kill) · lead source attribution (X search / PH / community / inbound / referral — shift hours to producers after ~30 leads) · conversion chain (found→DM'd→replied→call→proposal→paid; weakest stage auto-picks next week's project) · 4-question weekly ritual.
- **AGENTS.md updated:** authority list now includes copy-map.md; sweep now includes insight-bank + performance-log (Friday ritual).
- Standing offer from H4 chat: Gmail MCP connection path (Google official MCP server; burner Gmail only) → then daily inbox automation; sending stays Akaka's clicks.

**Last updated:** Wed Sep 24 2026 (session H3 — Manus folder audit executed; consolidation pass DONE)

## What happened Sep 24 — session H3 (Manus 6/10 audit → cleanup pass executed)
- Akaka relayed Manus's folder audit (6/10: "two competing businesses in one folder") + asked to persist the offer/positioning/pillars/proof/leads/email-map/$10M content into files + asked about Gmail MCP for automation.
- **AGENTS.md rewritten:** authority order (MASTER-PLAN-30-DAYS.md → SOP.md → delivery-templates.md → memory/protocol/trackers) + DEFERRED list + privacy hard rule + updated one-line business description + updated offer ladder. Newsletter-era description removed.
- **DEFERRED headers added (nothing deleted):** SHIP_AND_SELL_MASTER_FILE_v2.md, system-flow.md, restart-plan.md, week-1-plan.md, beehiiv-setup.md; linkedin-profile-optimization.md marked PARTIALLY DEFERRED (mechanics usable, copy outdated → use master plan §1 public line). copy-drafts/ + copy-newsletter/ flagged in AGENTS.md list.
- **MASTER-PLAN additions:** §9 content pillars (4, weighted), §10 first-3-proof-clients mechanics, §11 long $10M ladder, §12 decision rule (renumbered); offer table gained "Lifecycle Copy Build" variant row (from-scratch builds for SaaS with no lifecycle messaging, same fixed-journey rule).
- **SOP additions:** §9 lead temperature model (cold/warm/hot), §10 email taxonomy as audit checklist (lifecycle/behavioral/plan-tier/revenue-ops/win-back), §11 automation map (AI-automatable vs Akaka-only; sending + the-leak judgment never automated).
- **Created `knowledge/delivery-templates.md`:** intake questions, private teardown template, $300 Trial Activation Fix proposal + objection responses, warm/cold/hot scripts, delivery+QA checklist, testimonial/day-30 follow-up protocol.
- **Gmail MCP ruling:** none configured in this environment today. Google now offers an OFFICIAL Gmail MCP server (developers.google.com/workspace/gmail/api/guides/configure-mcp-server) + open-source Gmail AutoAuth MCP exists. Path: Akaka connects one to ZCode (MCP settings) with the BURNER signup Gmail only → then a daily scheduled automation can sweep the inbox, group emails per prospect folder, and surface "day-3/4 DMs due" lists. Sending stays Akaka's clicks regardless (protocol). Prompt-injection caveat noted: burner account, nothing personal in it.

**Last updated:** Wed Sep 24 2026 (session H2 — SOP created; offer/scale questions answered)

## What happened Sep 24 — session H2 (offers, scaling, operations)
- Akaka asked the full strategy stack: funnel/marketing scope, AARRR↔5-Leaks correlation, SOP-ready file, lead magnet/list (future), prospect folders + scoring, Gmail MCP for inbox watching, DM volume (50-60/wk), intake→delivery process, brand architecture (personal vs agency account), sales learning, virality, success definitions.
- **Created `knowledge/SOP.md` — day-one operations companion to MASTER-PLAN-30-DAYS.md.** Contains: marketing/funnel scope ruling (funnel mapping + LP sections in scope; ads/branding/deliverability out); AARRR-as-intake-questions / 5-Leaks-as-report-structure mapping (public framework stays 5 Leaks); prospect folder system (4 files per product) + 10-point scoring rubric (7+ study now, 5-6 watchlist, <5 drop); email capture ruling (NO Gmail MCP exists in this environment — paste/forward method recommended, IMAP app-password option flagged with security caveat); full intake→delivery process (Tally/Google Form intake → 3 baseline questions → 20-min call → same-day proposal → 50% upfront → day-5 delivery → testimonial same day → day-30 check-in → case-file log); copy/sales learning plan (coach mode hooks, daily email rewrite, subject-line bank, objection log, mock drill before first call); brand architecture ruling: ONE personal account, no agency accounts now; lead magnet + Beehiiv relaunch deferred until first 2-3 paid clients; success definitions per tier (client) + milestone ladder (business).
- **DM volume corrected: 30-40 personalized DMs/week (5-8 per weekday), NOT the 50-60 Akaka proposed** — un-copy-pasteable rule + phone reality; a swapped-name DM is worse than none.
- Virality reframed: profile conversion path (DM → bio → pinned data post → teardown offer → intake form) matters more than going viral.

**Last updated:** Wed Sep 24 2026 (session H — master plan created, plan debates CLOSED)

## What happened Sep 24 — session H
- Akaka was stuck in a loop: 4 different AI plans (workspace KB, Manus briefs, Claude mega-conversation, Downloads `ship-and-sell-battle-plan.md`) each with its own opinions. Session G's memory edit was rejected by Akaka (no files that turn); this session he explicitly asked for a merged master plan.
- **Created `knowledge/MASTER-PLAN-30-DAYS.md` — THE ONLY ACTIVE PLAN.** It merges all four sources and rules on the conflicts: narrow wedge over broad 5-leak audit; public line = "I help SaaS founders with existing revenue turn more signups into activated, paying customers…" (existing-revenue wording per Manus — targets $5K-50K MRR founders, answers his "signup to first payment sounds like broke founders" worry); offer ladder = 3 free private teardowns → $300 founding Trial Activation Fix (×2) → $500 Review → $1.5-3K fix → implementation add-on on request → retainer later; newsletter PAUSED; phone-realistic pipeline = research 10-15/day, deep-study only 1-3 products/day, 4-file folder per product (Manus's 11-file version too heavy), DM on day 3-4, evidence-first message structure; privacy rules codified (no public identifiable teardowns without permission — safe categories: anonymized patterns, aggregated data, self-built demos, permission-based case studies).
- **AARRR ruling:** internal study model only. Mapping: Acquisition↔1, Activation↔3 Onboarding, Retention↔4, Revenue↔2 Conversion, Referral↔5. The real 5-leak framework (1 Acquisition → 2 Conversion → 3 Onboarding → 4 Retention → 5 Referral) stays the only public/IP version.
- **Decision rule codified in the plan:** ground truth (trackers) > claims; unverifiable AI stats = experiments not facts; where 2+ AIs converge, that's the answer — then stop asking and execute.
- Ground truth unchanged: Week 1 never executed; leads-tracker, raw-notes, scoreboard still empty. Master plan Weeks 1-4 assigned (Sep 24 → Oct 23). Week 1 of plan: profiles, payment route, 20 warm messages, 2 private teardowns, 30+ founders logged.

**Last updated:** Tue Sep 23 2026 (session G — Claude + Manus conversation review)

## What happened Sep 23 — session G (two external AI briefs read + synthesized)
- Akaka pasted two external conversations for review: **Claude** (a "vibecoder translation" content business — turn engineering courses/repos into moment-based content, skills, checklists for non-engineer AI builders; plus a multiple-agencies/Hormozi-scaling discussion) and **Manus** (a full Ship & Sell pivot handoff brief).
- **Manus brief highlights:** PAUSE the newsletter as primary; narrow positioning to "I find where SaaS trials go cold and fix the path from signup to payment"; ICP $5K-50K MRR; 6-stage revenue journey (Acquisition, Conversion, Activation, Retention, Revenue, Referral); 7-day private per-product observation folders; new ladder (free mini-teardown ×3 → $150-300 Trial Activation Fix beta → $500 diagnostic → $1-3K lifecycle copy build → implementation → retainer); 50% upfront; privacy rules for teardowns; 30-day plan; 12-file folder restructure.
- Synthesis delivered in chat: agreements (narrow > broad, first client > followers, no overclaiming, service funds everything), collisions (newsletter central vs paused; 5-leak vs 6-stage framework — AGENTS.md "never corrupted variants" rule needs a deliberate decision either way; pricing ladder; content philosophy: talking-game 50-replies ramp vs Manus's "5-10 comments, optimize for conversations not followers"), and the identity stack now live (X bio = Full-stack Developer, portfolio site = build-first proof layer, Master File = Revenue Systems Strategist, Manus = activation fixer).
- **Ground truth recorded:** Week 1 (Sep 11-17) never executed — raw-notes blanks unfilled, scoreboard empty, leads-tracker empty. Portfolio website work happened instead (sessions E/F). Zero decision made yet on the Manus pivot — awaiting Akaka's calls. NO files changed in this session beyond memory.md.

## Beehiiv phase outcome
- Publication EXISTS and is configured: name "Ship & Sell", description set, timezone WAT, Newsroom template, subdomain changed to **shipandsell.beehiiv.com** (live URL). Landing page copy, fonts, and welcome email NOT done — **Akaka took over the newsletter setup to do it himself** (full DIY guide handed over in chat Sep 16).
- **Launch decision: website launches WITHOUT the newsletter** — Ship & Sell line removed from About card; re-add + wire the link when his newsletter is live.

## Official links wired into the website (commit f761f70)
- X: https://x.com/AkakaFavour · GitHub: https://github.com/akakafavour (NEW account; old Akakaui retired) · LinkedIn: https://www.linkedin.com/in/akaka-favour-490188291/
- LinkedIn headline updated by Akaka (added Full-Stack Developer), X bio trimmed + occupation fixed (Copywriter → Full-stack developer).

## Still needed before push/deploy
- Contact form choice: **recommended Formspree** (Akaka creates form at formspree.com, pastes the form ID; I swap the endpoint — removes Resend dependency). Alternative: keep current form (works today via mailto fallback) + RESEND_API_KEY env var on Vercel.
- Official email address for footer/contact email row (currently placeholder hello@akaka-favour.com) — or launch with the email row removed.
- Then: push to akakafavour/akaka-portfolio → Vercel deploy → OG image (still unbuilt).

## What happened Sep 16 — session F (GitHub repo + deploy prep)
- **New GitHub account: akakafavour** (gh CLI active; old account Akakaui also connected but inactive — user switched accounts).
- **Created public repo: https://github.com/akakafavour/akaka-portfolio** — local git `origin` switched from Akakaui/akaka-site to the new repo. **NO PUSH YET (user's explicit plan):** first run the other phases (Beehiiv, X, LinkedIn, Resend key, official email/links), then update the website's social links + form email + Ship & Sell link, THEN push and deploy.
- **Portfolio code state:** clean, all rounds committed locally (latest 60f54ac). Contact form verified end-to-end: POST /api/contact works; falls back to mailto until RESEND_API_KEY is set. Vercel deploy env vars needed: RESEND_API_KEY, CONTACT_TO_EMAIL.
- **Waiting on Akaka:** official email address, Resend API key, official X + LinkedIn handles/links (he said handles exist; site currently uses @AkakaFavour + github.com/Akakaui as placeholders).

## What happened Sep 15 — session E (portfolio website redesign rounds 1+2)
- **Positioning locked (two-layer):** portfolio site = proof layer (build-first, any client); Ship & Sell = authority layer (X/LinkedIn/newsletter). Site must NOT lean revenue-system. Ship & Sell classified: NOT marketing — it's the revenue layer between the build and the money (marketing = Leak 1 only).
- **Portfolio repo found at `C:\Users\Owner\Documents\portfolio website`** (one level up from the ship-and-sell folder; the subfolder there is empty). Next.js 15 + Tailwind v4 + framer-motion + GSAP. No deploy exists yet.
- **Round 1 (commit 4ed452b):** metallic headings system, slider interaction, services v12, neutral SVG pipeline illustrations replacing dev-focused PNGs, "From idea to live. Then better." annotation, workshop marquee real tool logos (GA, Search Console, Resend in; Figma OUT — Akaka doesn't use it), case page domain label removed.
- **Round 2 (commit ca0861d):** before/after hero = scroll-driven wipe (entry shows ONLY dated site, smoothly wipes to redesign on scroll, no handle/divider), BloomHarbor mocks themed dark+light via .bh-site CSS vars, metallic = solid black in light / chrome in dark (gold banned by Akaka), services v13 = full ticket anatomy (punched stub, rotated case number, dashed tear line, barcode, READY hover stamp) with de-website copy (sites, tools, apps, automations, AI agent tooling), process copy de-website-focused (builds, "Better builds."), pipeline scrub smoothed, Vartex PROBLEM/FIX/RESULT placeholder block removed, Résumé link removed from header (resume plan dropped for now).
- **Akaka's standing rules for the site:** real material only; copy stays his unless he asks; light mode text = black; every element must work in BOTH themes + mobile 390px.
- **NEXT PHASES:** (1) deploy to Vercel + OG share image (old spec text still says "Port Harcourt" — rebuild with current copy) + real email for footer placeholder; (2) Beehiiv setup — Akaka logs in, design landing page + welcome sequence, export Revenue Leak Checklist PDF; Ship & Sell link goes into site after; (3) X + LinkedIn bio/featured alignment pointing at the deployed site; (4) back to daily engine.

## What happened Sep 12 — session D (talking-game skill + X/LinkedIn growth plan)
- User ambition set: very active on X (goal: ~50 replies/day, 5-10 posts/day), wants viral growth, believes LinkedIn is shadow-banned, wants MORE personality (daily small wins/problems/observations, incl. meta-topics like "building a brand in 2026, pages with no personality/no connection/desperate energy") and daily posting on both platforms.
- **Created the talking-game skill** (C:\Users\Owner\.zcode\skills\talking-game\SKILL.md — loads in any session): 3 lanes (Teaching ~50% / Observation ~25% / Builder's Diary ~25%), intentionality gate (lane + anchor + intended feeling, or don't post), Builder's Diary formula (win/problem/noticed + OPINION + question), X ramp (W1: 2 posts + 15-20 replies → W2-3: 3 posts + 30-40 replies → W4+: 3-5 posts + 50 replies, 70/30 rule, reply to 5-20x-size accounts), LinkedIn playbook (no links in body — first comment only, engage before posting, ≤10 connects/day), voice enforcement, quality gates.
- **LinkedIn "shadow ban" reframe delivered:** 22-80 impressions on 65 followers is normal math, not suppression. Fix = network growth + consistency + no links in post body. Suppression = sudden cliff in last-10-posts chart, not low plateau.
- Research-backed (sources in chat): X consensus = 3-5 quality posts + 15-30 replies/day for new accounts, 100+ replies = diminishing returns; LinkedIn suppression triggers = external links in body, automation, >10 invites/day.
- weekly-scoreboard.md Week 1 targets updated: LinkedIn 5/wk, X originals 14/wk, replies 15-20/day ramp.
- User's personality insight codified as the Builder's Diary lane — his own words: "we create content for the sake of creating content, no connection, pages feel desperate, no opinion" — now an enforced formula.

## What happened Sep 11 — session C5 (dry run created → deleted after reading — DONE)
- week-1-dry-run.md created at user's explicit request (read-once confidence simulation of the full first week, built on the REAL 5 leaks and 100% real material), **read by Akaka and DELETED same day per plan.** It no longer exists — do not look for it. The real plan remains week-1-plan.md.
- Money-path lesson taught (logged in learning-log.md as Concept 1): Ship & Sell = trust machine; product is the service ladder (free audits → $500 → builds → retainer); newsletter monetizes at ~2K subs; first client chain = comment → conversation → free audit → offer; viral = wrong audience, 15-20 replies/day = right engine. Explain-back trace assigned (stranger posts "stuck at $4K MRR" → what happens next).

## What happened Sep 11 — session C4 (scope reset: platforms, skills, file weight)
- User pushback: scheduler setup felt unrequested (it mapped to his earlier "scheduled task and stuff" ask — engine kept for now, deletion offered). User feedback: the knowledge base feels TOO BIG. Agreed framing: Akaka's daily view = 4 files max (raw-notes, scoreboard, week plan, memory); everything else is AI reading material. Consolidation pass offered but not done (user rule: no deleting files).
- Platform decision given: LinkedIn + X ONLY until the system runs 30 days; Threads = free crosspost of micro-copy later; Instagram + Facebook = no until there's proof. Fiverr = no (wrong positioning, races to bottom); Upwork/Contra = optional later for reps + early cashflow, never for pricing.
- Custom skills plan (build ONE per week after Week 1, not now — no bloat): (1) akaka-voice — the human pass/de-AI edit protocol, (2) client-closing — discovery → audit → $500 pitch → objections, wired to mock drills, (3) video-to-content — YouTube transcript → framework → posts. Skills live as small load-on-demand files.
- Thought-leadership goals mapped to existing system: craft = learning-log + coach mode; gigs/closing = client-closing skill + mock drills; YouTube insights = video-to-content skill; thought leadership = Connection Ladder + consistent frameworks.

## What happened Sep 11 — session C3 (file order + session survival + daily engine automation)
- **Created AGENTS.md (workspace root)** — the session bootstrap. Any NEW chat in this folder auto-loads it: read memory.md + protocol first, run the sweep, hard rules (append-only memory, coach mode, no fabrication, real 5-leak framework). This is what makes "nothing lost in new sessions" real.
- **Rewrote system-flow.md (v3)** — the canonical ORDER of all 23 files in 6 groups: Session Core (0-2) → Live Trackers (3-7) → Content Engine (8-13) → Setup Runbooks (14-17) → Reference (18-21) → Archive (22). Includes the session loop diagram, IF/THEN map, and the cadence table.
- **Created the Ship & Sell daily engine automation** (runs every day 8:00 AM, id automation-5383f47a-c02e-49cc-b478-36663df82a08) with 3 modes built in: normal daily loop Mon-Sat, Friday = review ritual (scoreboard + 3 questions + ratio), Sunday = weekly batch (next week's goals + full content batch + newsletter prep). Platform limit: one automation per session — solved by folding all rituals into one cron instead of three.
- Personality mix codified in the engine: Sunday batch MUST include 1 personal story post + 1 reflective build-in-public line — the page never becomes all-work-no-life.
- Browser status unchanged: no browser tool in this environment yet; posting/replies stay Akaka's clicks, AI preps everything; FYP training routine handed over (see chat).

## What happened Sep 11 — session C2 (simulation DELETED + honest Week 1 plan + scoreboard tool)
- **week-1-simulation.md DELETED** (user confirmed). Replaced with week-1-plan.md — the honest version: real 5-leak ladder, no fabricated stories, coach mode (✍️ Akaka's hook attempt before every AI draft), mapped to real dates Thu Sep 11 → Wed Sep 17, defers setup checkboxes to restart-plan.md. Includes the X reply formula (good vs bad example) and the FEEL-QUESTION BANK (5 rotating questions AI asks to mine Akaka's real day for personality).
- **Created weekly-scoreboard.md (ACTIVE)** — the weekly goal tool: process goals (commitments, hit-or-miss) vs outcome goals (feedback, steering only) split; Week 1 targets prefilled; 3-question Friday review; blank template for every future week; season targets kept separate so they never become weekly pressure.
- Browser automation (LinkedIn search) NOT executable this session — control-browser skill loaded but the required Node REPL tool isn't present in the environment. Fallback: gave Akaka the exact copy-paste LinkedIn/X searches (from Master §17) to run manually, 2 minutes.
- Product lab queue set: #1 Beehiiv (assigned, signup doubles as study), then user picks #2: Kit (free to 10k subs, famous onboarding emails) or Senja (free forever, testimonial tool = "The Mine" lever in product form). Plausible has NO free plan — 30-day trial only, noted for later.
- REMINDER: ONE session at a time. Read this file FIRST, append only.

## What happened Sep 11 — session C1 (simulation file rejected, references scrubbed)
- **User REJECTED week-1-simulation.md.** On review it was dangerous: teaches a WRONG 5-leak version (dropped Conversion + Referral, invented "connection gap" as Leak 5), fabricates client work ("I audited a SaaS founder's funnel last week" — never happened, violates voice rules), invents a fake backstory ("three years in development" — real story is copywriting → revenue systems), and pushes the ghostwriter model the user explicitly rejected. All references removed from this file. The file itself stays on disk ONLY until the user says delete — **NO session may use it or follow it.**
- Product lab specimen candidates researched: #1 = Beehiiv (assigned), #2 = user's pick of Kit (formerly ConvertKit — free to 10k subs, famous onboarding emails) or Senja (free forever, testimonial tool — literally "The Mine" lever in product form)
- LinkedIn founder-post search via browser attempted this session (see session notes below)
- REMINDER: ONE session at a time — session A kept creating files mid-merge again (simulation file, duplicate table row). Future sessions: read this file FIRST, append only.

## What happened Sep 11 — session B (coach mode upgrade — end-to-end partnership + merge)
- User directive: partner end-to-end (content, replies, comments, clients, leads, product signups, brand) AND teach — ask questions, quiz, make sure Akaka knows what he's doing, not just do it for him. Track everything so nothing is forgotten.
- ai-partnership-protocol.md upgraded to v2: COACH MODE (Akaka attempts first → AI critiques → AI's version only for comparison; explain-it-back rule; weekly concept curriculum W1–W8; monthly mock drills — mock audit call, mock DM, mock teardown), THE FORGETTING-KILLER (session-start sweep across all trackers — follow-ups due, trials expiring, new lab emails), PRODUCT LAB workflow, dependency ratio (watched in learning-log.md)
- Created product-lab.md (ACTIVE) — product signups + onboarding email logs + landing-page analysis checklist (Akaka attempts first) + outputs rule: every product studied must produce content, a lead, or a lesson
- Created learning-log.md (ACTIVE) — concept lessons, session-opening recall questions, attempts & feedback, mock drills, "can now do" list, dependency ratio
- leads-tracker.md upgraded: Next Action + When columns — every follow-up surfaces at session start, nothing forgotten
- Fixed stale voice rule in positioning-and-offer.md ("never say revenue system verbatim" contradicted the live tagline; real rule: always attach it to a specific leak, connection, or mechanism)
- Merged with session A's work: protocol COLD START now defers to restart-plan.md as the Day 1–7 spine; fixed the newsletter-day contradiction (welcome emails said Tuesday, cadence table says Friday → all aligned to Friday)
- NEW HARD RULE added to protocol: ONE AI SESSION AT A TIME — parallel sessions overwrote each other's memory entries today. Any session touching memory.md APPENDS, never rewrites.
- NEXT: intake rep 1 (Sep 11 late) = all three answers blank — normal first-rep recall failure, recorded in learning-log.md. Scaffolds in place: 5-leak journey-chain taught, Beehiiv assigned as lab specimen #1 (signup chore doubles as the study), fill-in-the-blank bullets in raw-notes.md. Next session: 3 filled blanks + Beehiiv first-10-minutes observation + recognition quiz (3 scenarios → leaks) → then Week 1 batch.

## What happened Sep 11 — session A (LinkedIn audit + restart plan + execution files)
- LinkedIn profile audit completed: 65 followers, 63 connections, 18 profile views, 2 post impressions (7d)
- Education: Imo State University (user corrected — was listed as University of Nigeria, Nsukka)
- Company: Vartex Architects (correct — user worked there)
- Profile gaps identified: no Experience section visible, skills list includes "Copywriting" (should be Revenue Systems), no Featured section, no branded banner
- Posts getting 22-80 impressions with near-zero engagement — content is good but distribution is weak
- Created restart-plan.md (ACTIVE) — Day 1-7 execution plan with weekly cadence and metrics
- Created first-linkedin-post.md (ACTIVE) — ready to copy-paste, the "5 revenue leaks" post
- Created beehiiv-setup.md (ACTIVE) — step-by-step newsletter setup guide
- Created lead-magnet-revenue-leak-checklist.md (ACTIVE) — free downloadable checklist for LinkedIn/Beehiiv CTAs
- Created linkedin-profile-optimization.md (ACTIVE) — step-by-step guide for all manual LinkedIn edits
- User confirmed: start from zero, assume nothing is built
- User deferred X Premium purchase (NGN 3,800/mo) — will do it themselves
- copy-newsletter/ still frozen — user hasn't addressed Name TBD + AI position decision
- NEXT SESSION: User should have LinkedIn profile optimized + Beehiiv set up, then we write Newsletter #1

## What happened Sep 10 (full KB audit + X profile audit + research + fixes)
- Read all 15 files across both folders (knowledge/ + copy-newsletter/)
- Audited live X profile (@AkakaFavour): 62 followers, bio says "Copywriter" (should be Revenue System Strategist), pinned post weak, posting gaps since Aug 14
- LinkedIn browser login needed — not yet audited
- Researched 2026 best practices: narrow positioning wins (4.6x conversion), weekly newsletter cadence beats daily, comments > likes (15x weight), LinkedIn newsletter auto-invites = huge growth lever
- Fixed 6 conflicts across files:
  - positioning-and-offer.md: aligned content pillars to Master §4, fixed tagline to match
  - micro-copy-content-system.md: fixed duplicate VOICE RULES header
  - system-flow.md: rewrote reading order to match ACTIVE/REFERENCE split (Master File is step 2 now, not voice)
  - content-calendar.md: aligned posting days to Master §9 (Tue/Wed/Thu/Sat on LinkedIn)
  - memory.md: updated today

## What happened Aug 22 (KB audit + cleanup)
- Ran full audit of 11 knowledge base files — found massive overlap between master file and extracted files
- Added STATUS headers to all 11 files: 6 ACTIVE, 4 REFERENCE, 1 ARCHIVE
- Fixed price contradiction: $500 (not TBD)
- User confirmed: do NOT delete any files, just label them
- User confirmed: Nigerian Lens voice trait is LIMITING — REMOVED

## What happened Aug 19 (positioning + foundation + personal brand session)
- Deep conversation about positioning, voice, content pillars
- Finalized positioning: Revenue System Strategist — SaaS marketing that connects to revenue
- One-liner: I help SaaS founders turn marketing into revenue.
- Ship and Sell tagline: Where marketing meets money.
- Ship and Sell is newsletter AND case study — you build it, document the marketing, show results
- Established voice rules: no revenue system verbatim, no building in public, no age mentions, no just figuring it out, no disclaimers, no marketing stops at the signup
- Content pillars defined (see positioning-and-offer.md)
- Personal brand research COMPLETED: analyzed Hormozi, Patel, Welsh, Bloom, Bush, Koe, Flynn, Abdaal, Fridman, African creators
- Created personality framework: 4 voice traits (Builder-Documenter, Honest Student, Systems Thinker, Generous Curator)
- Created content-calendar.md, outreach-playbook.md, personal-stories.md (base), system-flow.md
- Updated voice-and-personality.md and positioning-and-offer.md
- User feedback: do not broadcast I have not done a paid audit — Ship and Sell IS the proof
- User wants: personal stories not related to services but on-brand (life content)

## Previous session state (Mon Aug 17 — knowledge base recovery)
- Found missing knowledge base files — copied to /home/ubuntu/knowledge/

## Previous session state (Sat Aug 15 — copy newsletter venture)
- Building a NEW standalone business: FREE AI-native copywriting newsletter for beginner copywriters.
- Model (v3, locked): FREE newsletter, Mon-Fri, 50 days.
- Monetization: partnerships (rev-share) + digital products + sponsorships + affiliates. NOT coaching.
- SEPARATE from Ship and Sell. Lives in /home/ubuntu/copy-newsletter/.

## Pending actions

> ⚠️ **HISTORICAL (Aug–Sep 2026, pre-H5).** Every item below predates the identity lock and the current gate ladder. Do NOT execute any of it — the current identity, prices, and gates are in `positioning-and-offer.md`, `MASTER-PLAN-30-DAYS.md` §4/§7, and `AGENTS.md` §4. Kept for history only; the live next actions are the H9/H10/H12 entries at the top of this file.

1. **Today (Akaka):** Follow linkedin-profile-optimization.md — add Experience, Education, fix skills, add banner, Featured section, Creator Mode, pin checklist post
2. **Today (Akaka):** Create the Revenue Leak Checklist PDF using lead-magnet-revenue-leak-checklist.md (Canva or Google Docs)
3. **Today (Akaka):** Set up Beehiiv account + landing page (see beehiiv-setup.md)
4. **Today (Akaka):** Fix X bio — remove "Copywriter", add "Revenue Systems Strategist"
5. **Today (Akaka):** Reply to 15-20 X posts in SaaS space
6. **Today (Akaka):** Comment on 5-10 SaaS founder posts on LinkedIn
7. **Next session (Akaka):** bring the 3 filled-in blanks in raw-notes.md + what Beehiiv's onboarding did in the first 10 minutes — AI runs the recognition quiz (3 scenarios → 5 leaks)
8. **Next session:** Write Newsletter #1 for Beehiiv + LinkedIn newsletter
9. Fix X pinned post — replace with best framework post (Connection Map or 5-Leak intro)
10. X posting cadence + comment counts — covered by the daily loop in ai-partnership-protocol.md; run it
11. ~~Clarify positioning~~ DONE — builder/observer, not marketing teacher
12. ~~Fix KB conflicts~~ DONE — pillars, tagline, teardown rule, flow order, typos
13. ~~Audit LinkedIn profile~~ DONE — gaps identified, fixes listed in linkedin-profile-optimization.md
14. ~~Lead magnet draft~~ DONE by session A — lead-magnet-revenue-leak-checklist.md exists; Akaka still exports the PDF (pending item 2)

## Pipeline / leads
- Old lead files (Nigeria_Leads_Full.md, SaaS_Founder_Leads.md, etc.) referenced the old Linux machine — NOT in this folder. Presumed lost.
- The pipeline now lives in leads-tracker.md — filled fresh via the daily lead engine (protocol). Do not wait for the old files.

## Knowledge base files (23 total — 18 Active, 4 Reference, 1 Archive)
| # | File | Status | Purpose |
|---|------|--------|---------|
| 1 | memory.md | ACTIVE | Current state, what happened, what is next |
| 2 | ai-partnership-protocol.md | ACTIVE | Operating agreement v2 — coach mode, forgetting-killer sweep, daily/weekly loops, lead engine, milestones |
| 3 | SHIP_AND_SELL_MASTER_FILE_v2.md | ACTIVE | Master brand file — source of truth (positioning, ICP, hooks, offers, scripts) |
| 4 | viral-content-writing-guide.md | ACTIVE | LinkedIn/X post structure rules |
| 5 | micro-copy-content-system.md | ACTIVE | X short-form formats + Connection Map bank |
| 6 | personal-stories.md | ACTIVE | 36 story ideas across 8 categories + rotation guide |
| 7 | system-flow.md | ACTIVE | Session startup reading order (memory → protocol → Master → writing rules → stories → reference) |
| 8 | leads-tracker.md | ACTIVE | Founder outreach pipeline — Next Action + When dates, surfaced every session |
| 9 | raw-notes.md | ACTIVE | Daily 3-bullet capture — the personality engine + personal swipe file |
| 10 | product-lab.md | ACTIVE | Product signups, onboarding email logs, landing page analyses — learning + content + leads |
| 11 | learning-log.md | ACTIVE | Coach mode record — concepts, quizzes, attempts, mock drills, dependency ratio |
| 12 | restart-plan.md | ACTIVE | Day 1-7 execution spine (Beehiiv → profiles → first posts → Newsletter #1 → review) |
| 13 | first-linkedin-post.md | ACTIVE | Ready-to-post LinkedIn content (5 revenue leaks / connections) |
| 14 | beehiiv-setup.md | ACTIVE | Step-by-step newsletter setup guide |
| 15 | lead-magnet-revenue-leak-checklist.md | ACTIVE | Free downloadable checklist for LinkedIn/Beehiiv CTAs |
| 16 | linkedin-profile-optimization.md | ACTIVE | Step-by-step guide for all manual LinkedIn edits |
| 17 | week-1-plan.md | ACTIVE | The honest Week 1 content plan (real 5 leaks, coach mode, real dates) |
| 18 | weekly-scoreboard.md | ACTIVE | Weekly goal tool — process vs outcome goals, Friday review, reusable template |
| 19 | voice-and-personality.md | REFERENCE | How to sound — read only when working on voice |
| 20 | positioning-and-offer.md | REFERENCE | ICP, 5-leak framework, offers — read only when reworking |
| 21 | content-calendar.md | REFERENCE | Weekly rhythm, post structures |
| 22 | outreach-playbook.md | REFERENCE | Where to find founders, DM templates |
| 23 | personal-brand-research.md | ARCHIVE | One-time creator research (contains outdated advice — do not follow) |

**REJECTED — do not use, do not follow:** `week-1-simulation.md` (wrong 5-leak version, fabricated audit claim, invented backstory, ghostwriter model). Still on disk awaiting user's deletion confirmation.

## H6: October 8-9, 2026 - The Pipeline & Virality System
**The Situation:**
Akaka moved from purely manual/newsletter-driven plans to a 4-subagent pipeline strategy. The strategy is now focused on finding leaks in SaaS trials and closing clients using the 5 Leaks Framework. 
Newsletter is deferred. We've built an agency-scale operating system.

**Decisions Made:**
1. **The Pipeline Playbook:** Installed 4 subagents (@creator, @scout, @auditor, @outreach) in .opencode/agents/.
2. **Skills Library:** Cloned and installed marketingskills, humanizer, and linkedin-skills. Cloned custom irality-patterns skill for B2B resonance.
3. **Product Marketing Context:** Created .opencode/agents/product-marketing.md to feed the marketingskills tools the correct ICP, voice, and 5-leak framework automatically without asking.
4. **Git Sync:** Initialized git, committed all assets, and pushed to kakafavour/ship-and-sell on GitHub. All assets also synced to local ~/.config/opencode/.
5. **Content Engine:** Created knowledge/content-post-bank.md with 17 action-triggering posts and a 90-day topic list.
6. **Rule Update:** AGENTS.md and MASTER-PLAN-30-DAYS.md are the ultimate authorities. Old files (like SHIP_AND_SELL_MASTER_FILE_v2.md and eehiiv-setup.md) are DEFERRED.

**Next Action:**
Begin executing the daily pipeline. Connect to the VPS, clone the repo, and start feeding @scout and @creator with daily inputs. Watch YouTube videos and extract new rules to skills/virality-patterns/SKILL.md.

## H7: October 11, 2026 — Pre-launch clarification and offer/gate reconciliation
- Akaka confirmed Ship & Sell has **not launched yet**. Empty leads, product-lab, and performance trackers are expected pre-launch; do not report them as missed activity or infer any follow-up is overdue from blank rows.
- The active price ladder is the one in `MASTER-PLAN-30-DAYS.md` §4: first 3 free private teardowns, then $500 Audit, $1,500 Fix, $2,500 Implementation on request, and retainer/larger builds scoped per client. No $300 founding offer.
- Updated the Master Plan and SOP to make the gates match that ladder and to state that the first-client sprint begins when Gate 0 is verified and outreach starts. Older entries above remain historical and are not current instructions.

## H8: October 11, 2026 — Launch-readiness content and outreach alignment
- Akaka asked whether the workspace was free of stale instructions and whether the content-to-DM workflow would work without errors. The accurate answer: previously it was not aligned; known conflicts below were corrected. Do not promise an error-free launch.
- Marked the old micro-copy and viral-writing guides as superseded; the active workflow is `content-system.md` §4A. Content now routes evidence → supported angle → format → Akaka's rough hook → critique/comparison → Humanizer plus independent fact/privacy/identity QA → Akaka's publish decision. Log only after publication.
- Aligned outreach around firsthand trial, public-source, and warm-referral evidence paths. Akaka attempts the DM first; AI critiques and humanizes without changing facts; Akaka sends. Public evidence is not a full teardown. Akaka owns the primary leak diagnosis.
- Reconciled posting, study, and DM targets with the Master Plan and marked production quotas as not due before Gate 0/launch. Updated `product-lab.md` to clean UTF-8 and preserve an explicit empty pre-launch state.
- Added guards for unsupported skill examples, draft-bank stories, gate-ineligible CTAs, testimonial/publication-permission separation, and unsupported revenue guarantees. No content or outreach was sent or published in this session.
- Gate 0 has not been verified, and the workflow has not yet been smoke-tested with a real observation plus Akaka's first hook/DM attempt. Before treating it as launch-ready, complete Gate 0 and test the sequence on real inputs; the blank pre-launch trackers remain expected.

- Final consistency pass aligned the public-signal path across SOP, outreach playbook, agent, and pipeline: comment first; DM only after a conversation starts or the founder explicitly requests it. The firsthand trial path remains separate. Old content guides remain physically present but marked superseded; story prompts and draft-bank claims require source verification.

**Last updated:** Wed Dec 12 2026 (session H19 — LinkedIn headline + Experience applied to the Dec 8 identity; Christian ghostwriter scripts analysed)

## What happened Dec 12 — session H19 (LinkedIn fixes applied live; funnel-mix framework extracted)
- **Akaka's directive:** read the four Christian (ghostwriter) scripts, apply the Dec 8 identity to the live LinkedIn profile, and extract what is usable for Ship & Sell.
- **Live profile changes applied via Chrome (verified on the page after saving):**
  1. Headline: `Lifecycle Marketer | I help bootstrapped SaaS founders...` → `Product & Growth Strategist | Building Digital Products, Product Research, Positioning & Growth Systems | Ship & Sell` (exact copy from positioning-and-offer.md). Completion criterion 1 partially met.
  2. Ship & Sell Experience entry: title `Founder & Lifecycle Marketer` → `Founder`; Highlights rewritten to product & growth research + lifecycle audits + placement-mapped copy + retention journeys (identity-aligned, no fabricated results). Dates/skills untouched. LinkedIn's auto "new position" announcement post was SKIPPED, not published.
  3. About reviewed and left as-is: the Oct 29 About already carries the public line, lifecycle/activation/retention keywords, and a DM CTA — matches the identity section; no churn.
- **Still pending from the profile setup (Akaka's manual clicks):** banner upload (file upload unsupported by the browser bridge), verify badge, Featured section, X bio/pinned alignment, criterion 4 (one real post after setup).
- **Scripts analysis (4 Christian scripts):** the reusable core is ① research-before-writing (his call transcripts ≈ Akaka's product-lab trials, currently empty — the real bottleneck), ② the 7-point per-post checklist (curiosity gap, authority anchor, slippery slide, four-line rule, dwell anchor, payoff contract, read-aloud test — overlaps voice-and-personality §6 and the Four Tests; adopt as a pre-publish gate, not new doctrine), ③ the funnel-mix diagnostic (top: takes/opinions, middle: frameworks, bottom: case studies — current drafts are ~all middle; bottom needs evidence Akaka does not have yet, so named public teardowns stand in), ④ write-for-one-person (map to the ICP card in MASTER-PLAN §). Skipped: transcript scraping/Appify tooling, unverifiable authority claims ("50+ founders"), symptom-openers recycled as templates. Empirical data point from the live profile: 6 posts, 32–121 impressions, 0–3 reactions — consistent with small-network math, not suppression.
- **Not done:** no posting, no DMs, no repo content-engine rewrites (Akaka directs that pass). H16–H19 edits remain uncommitted.

**Last updated:** Sat Dec 13 2026 (session H20 — publication reset: product, technology and business building; lifecycle demoted to territory ten)

## What happened Dec 13 — session H20 (publication identity reset; ten territories; bank rebuilt)
- **Akaka's ruling:** Ship & Sell is **not** a lifecycle marketing publication. It is a **product, technology and business-building publication**. Lifecycle marketing is one of ten subjects, not the lens through which every subject is explained. The correction had to happen before publishing.
- **Diagnosis that triggered it:** a term count across `knowledge/` showed the lifecycle cluster outnumbering product/growth terms roughly 5:1 in SOP, Master Plan, delivery templates and copy-map. The old post bank was not even lifecycle; it was generic SaaS-metrics commentary with unsourced numbers, so it could never satisfy the no-signal rule.
- **Ten territories adopted:** 01 product thinking and development · 02 business models and economics · 03 branding and positioning · 04 distribution and discoverability · 05 monetisation and pricing · 06 customer psychology and experience · 07 technology and AI · 08 marketing, sales and conversion · 09 community and customer-led growth · 10 customer retention and lifecycle.
- **Editorial mix adopted:** product/business models 25% · marketing/distribution/positioning 25% · technology/AI 15% · customer psychology 15% · monetisation/pricing 10% · community/lifecycle 10%.
- **Five series adopted:** Build the Business · The Business Behind the Product · Let's Design This · The Changing Economics · Distribution Is a Product Decision. Flagship: **Building a Developer Productivity Tool** (fictional SaaS, clearly labelled, assumptions separated from verified research, parts buildable as demos).
- **Signature format adopted:** the **practical investigation** (level 3), with generic commentary explicitly demoted and every piece labelling observed fact / public source / assumption / hypothetical.
- **Files changed:** `content-system.md` rewritten (identity, territories, series, mix, investigation format, format routing renumbered to §5A); `content-post-bank.md` rebuilt around the 50 ideas across the ten territories plus the flagship; `MASTER-PLAN-30-DAYS.md` §9 replaced (three pillars → ten territories + business bridge); `AGENTS.md` §1 publication bullet, §3 hierarchy, §4 map, Rule 6 pointer, Rule 10 identity lock, Rule 12 signal definition; `positioning-and-offer.md` publication/service split; `voice-and-personality.md` two-voices table and surface decision; `OPERATING-LOOP.md` §8 editorial mix; `performance-log.md` format list; `README.md`.
- **What did NOT change:** the $4 price ladder, the gates (0–5), the ICP, the 5 Leaks and their order, the delivery templates, the copy-map, the coaching rule, zero fabrication, and the ban on publishing or sending autonomously.
- **Business bridge recorded:** the publication broadens, the paid offer stays lifecycle-led until a broader offer is proven. A pricing or AI post may run without a lifecycle lesson or a sales CTA.
- **Open decisions:** ① whether Ship & Sell gets its own LinkedIn page / newsletter surface or stays a labelled series on the personal profile (recommendation: one surface for 30 days); ② whether the LinkedIn headline needs a sync pass to the publication language.
- **Not done:** nothing published, no outreach, no DMs, no git commit. H16–H20 edits remain uncommitted.

## What happened Dec 13 - session H21 (H20 verification pass; three contradictions fixed)
- **Purpose:** H20 ended on a quota error before it could verify or report. This pass checked the H20 rewrite rather than adding new doctrine.
- **Reference check (clean):** every active `content-system.md` pointer resolves. §1 = publication identity, §2 = ten territories, §5A = format routing. The old §4A survives only inside historical memory entries, which stay as history.
- **Post bank check (clean):** 50 numbered ideas across exactly 10 territory sections, and the A-J headings match the §2 territory order one for one.
- **§2 table check (clean):** 3 columns, 10 rows, renders without a stray pipe.
- **Fixed ①** `voice-and-personality.md` §1 marked the Ship & Sell surface "open" while `SOP.md` §6 already rules one account. The voice note now records the ruling instead of contradicting it; review trigger is 30 days of the first series.
- **Fixed ②** `voice-and-personality.md` §3 still pointed the welcome-email pattern at the retired "raw-notes accumulator". Repointed to `insight-bank.md` §1, per the H12 migration.
- **Fixed ③** `AGENTS.md` §3 item 5 still described `content-system.md` as a "90-day engine". The file no longer contains a 90-day angle map, so the description now names cadence and the virality patterns instead.
- **Fabrication question, answered:** the "5 tools in one week, 4 identical" anecdote is already tagged NARRATIVE UNVERIFIED (Oct 26 2026) in `voice-and-personality.md` §3 and must not be narrated. Only the counted pattern is usable: "welcome email acts merely as login receipt", counted x5 in `insight-bank.md` §1. The retired post bank was the surface where that story could have leaked; it is gone.
- **Open decision ② closed as moot:** the live LinkedIn headline is already `Product & Growth Strategist | Building Digital Products, Product Research, Positioning & Growth Systems | Ship & Sell`. It carries no lifecycle-only framing, so no sync pass is needed unless Akaka wants the publication words in it.
- **Flagged, not changed:** `content-system.md` §10 "Honest probability" still states unsourced numbers (5-15% vs 0.5-2% DM reply rates; ~90% odds of one free-audit client in 30 days; 60-80% odds of a paid client in 90 days). They are planning forecasts, not published claims, but they sit badly beside Rule 12. Akaka decides whether to keep, source or cut them.
- **Not done:** no commit, nothing published, no outreach, no DMs. H16-H21 edits remain uncommitted.

## What happened Dec 13 - session H22 (LinkedIn OS audit fixes applied; flagship removed; section 10 left alone by Akaka)
- **Purpose:** apply the Hattip LinkedIn OS audit fixes Akaka approved. `content-system.md` section 10 "Honest probability" was explicitly left unchanged by Akaka ("let this be"). Interview answers a-e remain Akaka's to give; nothing below invents them.
- **Flagship removed:** `content-system.md` section 2 flagship paragraph replaced with a no-flagship ruling; the Build the Business series deleted (five series become four) in `content-system.md` section 3, `AGENTS.md` sections 3 and 4, `README.md`, and `MASTER-PLAN-30-DAYS.md` section 9. Historical H20 entries above stay as history.
- **Post bank rebuilt:** `content-post-bank.md` replaced with 12 LinkedIn-first prompts rerun with LinkedIn OS (no flagship, no fictional developer tool). Only idea 1 (raw-notes 2026-09-11) is ready-to-source-interview; 11 are source-needed. LinkedIn content funnel (TOF/MOF/BOF) is labelled separate from the 5 Leaks client funnel.
- **CPIO and verdicts added:** `.opencode/agents/creator.md` step 3a requires a CPIO plan with media choice before drafting; step 7 gives RETHINK / REVISE / PASS verdicts. `OPERATING-LOOP.md` section 7 now routes RETHINK (checks 1, 2, 8, 9 fail: fix upstream, do not polish), REVISE (line-level only, max 3 fixes), PASS (all 9 pass).
- **Weekly interview added:** `OPERATING-LOOP.md` sections 4 and 6 now run a Sunday weekly interview producing 5 to 8 source-backed candidates, deduped against the bank and last 4 weeks, evidence routed to `raw-notes.md` and `insight-bank.md` with no separate weekly-notes silo.
- **Small-sample rule added:** `performance-log.md` section 1 now requires sample size beside every read, directional lessons only while counts are low, and no causal or conversion claims that are unmeasured.
- **Not done:** section 10 numbers unchanged by Akaka's ruling; ZCode skill copy untouched (OpenCode copy fixed separately); no confirmed onboarding or strategy artefact yet; interview questions a-e still open; Gate 0 still unverified; nothing published, sent, or committed. H16-H22 edits remain uncommitted.
