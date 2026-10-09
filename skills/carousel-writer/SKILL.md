---
name: carousel-writer
description: |
  Engineers high-dwell, viral LinkedIn Document / Carousel (PDF) scripts.
  Use when Akaka or @creator needs a multi-slide visual swipe deck for LinkedIn or a detailed visual breakdown thread.
  Enforces slide-by-slide retention loops, maximum word counts per slide, and 4:5 portrait mobile formatting.
---

# CAROUSEL WRITER — Viral LinkedIn Document (PDF) Engine

## Core Philosophy
A LinkedIn carousel is **not** a regular text post with slide numbers. It is an uploaded **PDF Document** rendered as an interactive, visual swipe deck. 
LinkedIn’s algorithm ranks carousels among the highest-dwell formats on the platform because users spend 30–60 seconds swiping through 6–10 slides. High dwell time = massive distribution, bookmarks, and saves.

---

## 1. Physical Specifications (Design & Mobile Optimization)
- **Aspect Ratio:** Always **4:5 portrait (1080x1350 px)**. Portrait takes up 25% more vertical screen real estate on mobile devices than square (1080x1080 px).
- **Slide Count:** Strictly **6 to 10 slides**.
  - Less than 6 slides: Fails to generate algorithm dwell time.
  - More than 12 slides: Steep retention drop-off.
- **Word Count Limit:** **Maximum 25–40 words per slide**. Slides are visual billboards, not blog posts.
- **Font Hierarchy:** Headline = 36–44pt bold. Body = 22–26pt legible. High contrast (dark background with light text or clean minimal white/dark slate).
- **Export Format:** Multi-page **PDF Document**.

---

## 2. The 8-Slide Viral Architecture

Every high-performing B2B carousel follows this exact slide-by-slide blueprint:

### Slide 1: The Billboard (Cover / The Hook Slide)
* **Goal:** Stop the thumb within 1.7 seconds.
* **Layout:**
  - Giant bold headline (40pt+, max 6–8 words).
  - Clear subhead identifying the specific pain or transformation.
  - Visual element (a diagram snippet, stat callout, or clean icon).
  - Footer branding: `Akaka Favour · Lifecycle Marketing`.
  - Subtle swipe indicator (`Swipe →` or `[ 1 / 8 ]`).

### Slide 2: The Stakes / The Hidden Bleed
* **Goal:** Agitate the problem and make the reader say: *"This is happening to me right now."*
* **Content:** Name the real-world consequence (e.g. ad dollars wasted, signups dropping off at minute 3). Keep it under 30 words.

### Slide 3: The Root Cause (The Mechanism)
* **Goal:** Debunk the obvious myth and introduce the real mechanism.
* **Content:** *"Most founders think X is a pricing issue. In reality, it's a Time-To-Value lag."*

### Slides 4 to 6: The Actionable Steps (1 Idea Per Slide)
* **Rule:** One single concept per slide. Never stack two steps on one slide.
* **Format:**
  - Slide Header: `Step 01 / 03: [Action Name]`
  - 1 punchy bold takeaway.
  - 2 short bullet points explaining the exact implementation.

### Slide 7: The Diagnostic / The Cheat Sheet (Screenshot Slide)
* **Goal:** The ultimate "Save / Bookmark" trigger.
* **Content:** A high-density summary table, checklist, or comparison matrix that summarizes the entire deck in one clean visual. 

### Slide 8: The Clear CTA & Conversion Bridge
* **Goal:** Move the reader from passive consumer to conversation.
* **Content:**
  - One summary sentence.
  - The frictionless ask: *"Want me to audit your trial onboarding? Send me a DM with your signup link."*
  - "Repost to help a founder fix their onboarding."

---

## 3. The 4 Golden Rules of Carousel Retention

1. **The Continuity Loop (Visual & Text Bridges):**
   The last line of Slide N must tease Slide N+1 (e.g. *"Here is why:"* or *"Step 2 changes everything →"*). This forces the reader's thumb to swipe.
2. **Never Put Walls of Text on Slides:**
   If a slide has more than 40 words, split it into two slides or cut the fluff.
3. **No External Links in the Document:**
   LinkedIn distributes Document posts natively. Keep the CTA inside the document ("DM me") or place links in the post comments.
4. **Pair with a Short 3-Line Caption:**
   The accompanying text post when publishing the PDF should be ultra-short:
   - Line 1: The bold hook from Slide 1.
   - Line 2: The stakes.
   - Line 3: "Full breakdown in the slides below. Swipe through 👇"

---

## 4. Scripting Output Format

When generating a carousel script for Akaka, output in this exact markdown template:

```markdown
# CAROUSEL SCRIPT: [Topic Name]
Target Slides: [7-9 slides]
Primary Goal: [Saves / DMs / Shares]

---
### SLIDE 1 (COVER)
- [HEADLINE]: [Bold 6-8 words]
- [SUBHEAD]: [1 line of clear promise]
- [FOOTER]: Akaka Favour · Lifecycle Marketer
- [VISUAL NOTE]: [e.g. Minimalist dark background, large white typography, subtle swipe arrow]

---
### SLIDE 2 (THE STAKES)
- [HEADER]: The Reality
- [BODY]: [Max 30 words explaining the pain/leak]
- [TRANSITION]: Here is what is actually happening →

---
### SLIDES 3-N (THE MEAT)
- [HEADER]: Step [X]: [Action]
- [TAKEAWAY]: [One bold sentence]
- [DETAILS]:
  • [Bullet 1]
  • [Bullet 2]

---
### SLIDE [SUMMARY]: The Checklist
- [HEADER]: Save This Before You Ship
- [CHECKLIST]:
  [ ] [Item 1]
  [ ] [Item 2]
  [ ] [Item 3]

---
### SLIDE [FINAL]: Next Steps
- [HEADER]: Want this fixed?
- [BODY]: DM me your signup link for a private teardown of where your trial drops off.
- [FOOTER]: Repost ♻️ if this helped.
```
