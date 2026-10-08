# THE AUTOMATED PIPELINE PLAYBOOK (Phone-Ready)

> **STATUS: ACTIVE**
> This file defines the **Zero-Memory Pipeline**. You do NOT need to memorize or manually invoke 40+ skills. 
> You trigger **one subagent or master command**, and the system automatically orchestrates the underlying GitHub skills.

---

## 1. Skill vs. Subagent: The Clear Distinction

| Concept | What It Is | Real-Life Analogy | Location in Workspace |
| :--- | :--- | :--- | :--- |
| **SKILL (`SKILL.md`)** | A specialized **tool or textbook**. A set of strict formulas, banned words, heuristics, and benchmarks for ONE specific task (e.g. humanizing AI copy, calculating churn, engineering LinkedIn hooks). | The wrench or surgical instrument. | `skills/marketingskills/`, `skills/humanizer/`, `skills/linkedin-skills/` |
| **SUBAGENT (`.md`)** | An autonomous **worker / specialist**. It has a specific role, knows when to use tools, and chains multiple skills together to deliver a finished business asset. | The trained mechanic or surgical specialist. | `.opencode/agents/` (`@scout`, `@auditor`, `@outreach`, `@creator`) |

---

## 2. The 4 Subagents in Your Business

```
   ┌────────────────────────────────────────────────────────┐
   │                    AKAKA (ON PHONE)                    │
   │               Uses 4 Simple Pipeline Commands          │
   └────────────────────────────────────────────────────────┘
         │                   │                 │
         ▼                   ▼                 ▼
   [@scout]             [@auditor]        [@outreach]
   Qualifies Leads      Finds The Leak    Drafts Cold DM
         │                   │                 │
         └─────────┬─────────┴─────────────────┘
                   │
                   ▼
              [@creator]
    Turns Observations into LinkedIn/X Posts
```

### 1. `@scout` (Lead Finder & Qualification)
* **What it does:** Scores SaaS candidates (0–10) using your ICP checklist.
* **Skills it calls automatically:** `marketingskills/prospecting`, `SOP` scoring rubric.
* **Your Phone Trigger:** `pipeline:qualify <Product URL or Founder Twitter>`

### 2. `@auditor` (Diagnostic & Teardown Specialist)
* **What it does:** Classifies the SaaS Type (Usage, Seat, Dev, etc.), spots the primary leak, and calculates the monthly Leak Math bleed.
* **Skills it calls automatically:** `marketingskills/cro`, `marketingskills/onboarding`, `marketingskills/churn-prevention`, `copy-map` SaaS types.
* **Your Phone Trigger:** `pipeline:audit <Product Name> <Notes on what happened>`

### 3. `@outreach` (Cold DM & Pitch Drafter)
* **What it does:** Takes audit findings and writes an un-copy-pasteable, non-salesy 4-line evidence DM + follow-up.
* **Skills it calls automatically:** `marketingskills/cold-email`, `humanizer` (strips robotic AI tells).
* **Your Phone Trigger:** `pipeline:outreach <Founder Name> <Product> <Leak observed>`

### 4. `@creator` (Content & Personal Brand Engine)
* **What it does:** Takes any thought, lesson, or audit observation and turns it into a humanized LinkedIn or X post.
* **Skills it calls automatically:** `linkedin-skills/hook-extractor`, `linkedin-skills/post-writer`, `marketingskills/copywriting`, `humanizer`.
* **Your Phone Trigger:** `pipeline:content <Raw thought, opinion, or observation>`

---

## 3. How to Run This from Your Phone (Step-by-Step)

When connected to OpenCode via OpenChamber or SSH on your phone, you just use the shortcuts:

### Scenario A: You see an interesting SaaS founder on X
1. You type: `pipeline:qualify https://exampleapp.com`
2. `@scout` returns: Score (8/10), qualified, explains why.
3. You sign up on your phone with your burner Gmail.

### Scenario B: Day 3 after testing the app
1. You type: `pipeline:audit ExampleApp Onboarding asked for team invite before I even saw a dashboard`
2. `@auditor` returns: The complete 1-page Teardown + Leak Math.
3. You type: `pipeline:outreach Marc ExampleApp Activation gap at step 2`
4. `@outreach` returns: The exact 4-line LinkedIn/X DM ready to paste.

### Scenario C: You want to post on LinkedIn/X today
1. You type: `pipeline:content Why asking for a team invite on Day 1 kills seat-based SaaS`
2. `@creator` runs the hook formulas $\rightarrow$ formats the body with whitespace $\rightarrow$ strips AI buzzwords with `humanizer` $\rightarrow$ outputs the final post ready to paste into LinkedIn or Buffer.
