# PRD & Prototype Sprint

> **Module 4 · Lab 2.** Repo file `04-roadmap/prd-and-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 2 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It deepens the top feature from your `roadmap-prd-prototype.md` and feeds the **Roadmap, PRD & Prototype** slide of your Module 6 deck.

## Responses

- **The "Now" feature I'm scoping (name + one-line core description):** One-Click Compliance Checklist, v1 (B1a). A coordinator logs compliance checks on one pre-filled screen right after assigning routes, for regional fleets only.
- **My finalized Must-Haves (after overriding the AI):** (1) Every check RouteLogic can fill from existing data is pre-filled. (2) A log cannot be submitted with a required check empty. (3) The audit record keeps every required check and audit field that the current flow writes.
- **What I demoted from Must → Should/Won't, and why:** Demoted to Won't: the manager compliance suite redesign, and audit PDF export (B9). Neither shortens the coordinator's logging step, which is the primary metric. The "Save draft" action is Should. It protects against losing work, but the pilot metric does not depend on it.
- **One thing my PRD makes explicit that a vague brief would have missed:** Simplify, don't remove. Compliance is regulatory, so the flow changes what is shown and pre-filled, and no required check is dropped. The audit pass rate guardrail depends on this.
- **Where the prototype revealed a gap in my PRD logic (what I updated):** The PRD assumed every check can be pre-filled. The prototype shows some checks (cargo documents, pre-trip inspection) can only be confirmed by the coordinator. I added a smart behavior for checks that cannot be pre-filled: the field stays empty and required, and submit is blocked until it is filled.
- **My shareable prototype URL:** https://github.com/adiaz-medallia/pm-final-project/blob/m4-prd-compliance-rebuild/04-roadmap/prototype.html

## Notes for review

- The check names in the prototype are illustrative. The real regional-fleet check list comes from the account configuration and is confirmed with the CS lead before the pilot.
- The timer in the prototype is a demo clock, not a measurement. The primary metric (completion, 48% → ≥65%) and the secondary metric (median time, 14.6 → ≤7.3 min) are measured in the pilot, not in this prototype.
- Shareable URL points to the PR branch until PR #21 is merged. Update it to `main` after the merge.
