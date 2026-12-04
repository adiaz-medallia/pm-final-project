# PRD & Prototype Sprint

> **Module 4 · Lab 2.** Repo file `04-roadmap/prd-and-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 2 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It deepens the top feature from your `roadmap-prd-prototype.md` and feeds the **Roadmap, PRD & Prototype** slide of your Module 6 deck.

## Responses

- **The "Now" feature I'm scoping (name + one-line core description):** One-Click Compliance Checklist, v1 (B1a). A coordinator logs compliance checks on one pre-filled screen right after assigning routes, for regional fleets only.
- **My finalized Must-Haves:** (1) One-tap entry from the Assign Routes step (B5 progress indicator), where the 71% → 48% drop happens. (2) Only regional-fleet checks are shown. (3) Every check RouteLogic holds data for is pre-filled. (4) "Confirm All" is enabled only when every check is on screen; each check can be flagged as an exception. (5) A check with no data shows "needs input" and blocks submit; nothing is auto-filled. (6) Submit writes the same audit record as today. (7) Each log records open time, submit time and completion status. My overrides of the AI: I gated its one-tap "confirm all pre-filled values" behind every check being visible, added the "needs input" rule as a Must, and moved time-and-completion logging from Should to Must, because both metrics depend on it.
- **What I demoted:** I narrowed the AI's "one-tap confirm of pre-filled values" Must: as written it allowed blind approval, which risks the audit pass rate, so confirmation now requires every check on screen. Save draft stays Should: it protects work in progress, but neither metric depends on it. Manager suite changes, audit PDF export (B9), reassignment alerts (B6) and AI-generated check content stay Won't: none shortens the coordinator's logging step.
- **One thing my PRD makes explicit that a vague brief would have missed:** Simplify, don't remove. Compliance is regulatory, so the flow changes what is shown and pre-filled, and no required check is dropped. The audit pass rate guardrail depends on this.
- **Where the prototype revealed a gap:** The PRD treated every empty check as missing data. The prototype showed that some checks (pre-trip inspection, cargo documents) are coordinator-only by design: RouteLogic will never hold them. I added a separate smart behavior: they are shown empty, required and labelled "Coordinator confirms", never pre-filled, so the "needs input" warning stays meaningful for real data gaps.
- **My shareable prototype URL:** https://adiaz-medallia.github.io/pm-final-project/04-roadmap/prototype.html

## Notes for review

- The check names in the prototype are illustrative. The real regional-fleet check list comes from the account configuration and is confirmed with the CS lead before the pilot.
- The timer in the prototype is a demo clock, not a measurement. The primary metric (completion, 48% → ≥65%) and the secondary metric (median time, 14.6 → ≤7.3 min) are measured in the pilot, not in this prototype.
