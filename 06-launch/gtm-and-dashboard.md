# GTM Strategy & Success Dashboard

> **Module 6 · ★ Deliverable 6.** Repo file `06-launch/gtm-and-dashboard.md` — part of your submission.
> Do the lab in the **Module 6 · Exercise Guide** (linked from the Module 6 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **GTM Strategy & Success Dashboard** slide of your Module 6 final deck.

## Go-to-market summary

| Field | Value |
|---|---|
| Feature | One-click compliance checklist (B1a in the pilot): a single pre-filled compliance screen for regional fleet coordinators |
| Goal | Engagement |
| Launch tier | M, Targeted |

### Goal & Audience
- **Goal:** Engagement. Coordinators already use RouteLogic daily, but only 48% complete compliance logging inside the platform. The win is deeper adoption of a step they already have to do, not new users. Completion inside the platform is also what keeps admin reporting accurate for the buyer, which ties engagement to renewal.
- **Target audience:** Primarily fleet coordinators at existing regional-fleet accounts, starting with the 3 pilot accounts and then all coordinators. Secondary: ops and regional managers (buyers), who need to see that audit quality holds, starting with the enterprise account that is testing a competitor.

### Launch Tier
- **M, Targeted:** existing customers, an in-product change to one workflow step, no new pricing, no press value. Reach is all coordinators. The risk of silence is real for one account: the enterprise customer evaluating a simpler competitor needs to hear about it directly. Targeted comms cover that; multichannel would over-invest.

### Channels
1. **Owned, in-app:** progress indicator (B5) and a one-time in-product prompt on the compliance step ("compliance now takes one screen"), shown to coordinators the first time they reach it after rollout.
2. **Owned, CS-led rollout:** CS lead runs a 15-min walkthrough with each account's coordinators and a results review with ops managers, starting with the enterprise account at risk.
3. **Earned, customer proof:** pilot results (completion and time, with audit pass rate held) shared as a short customer story, used by CS and Sales in renewal conversations.

### Enablement & Assets
CS: walkthrough script, and an FAQ on what changed in compliance and why audit records are unchanged. Sales: one-page pilot results for renewals. Support: briefing on the "needs input" and "Coordinator confirms" states and how exceptions work. Assets: in-app copy, a 2-min demo video, release notes.

### Ownership, Budget & Timeline
- **Ownership & budget:** PM (me): launch plan, go/no-go, and post-launch metrics. CS lead: account walkthroughs and the enterprise account conversation. Design lead: in-app prompt and demo video. Eng lead: feature flag rollout and metric instrumentation. Support lead: team briefing. No extra budget; the only asset gap is the demo video, covered by the Design team.
- **Timeline:**
  - **Phase 1, beta (weeks 1–7):** build in weeks 1–3, then a 28-day A/B test in the 3 pilot accounts from the week-3 release, with a fixed read at week 7. Go/no-go only if the M5 read is Ship.
  - **Phase 2, launch (weeks 8–9):** feature flag ramps to all coordinators (25% → 100%, pausing if a guardrail moves), CS walkthroughs, in-app prompt live, enterprise account briefed first.
  - **Phase 3, post-launch (weeks 10–13):** weekly metric review, customer story published, decision at week 13.

## Success dashboard

| KPI | Baseline | Target | Measurement window |
|---|---|---|---|
| Compliance logging completion inside RouteLogic (all coordinators) | 48% | ≥65% | Within 28 days (4 weeks) of full rollout |
| Median compliance step time | 14.6 min | ≤7.3 min | Within 28 days (4 weeks) of full rollout |
| Active coordinators using the new flow weekly | New flow (no baseline) | ≥80% of active coordinators | Weekly, by week 4 |
| Audit pass rate (guardrail) | Pre-pilot baseline | Non-inferior (−2 pts) | Weekly, throughout |
| Exception and override rates (watch) | Set before launch | Within pre-set bands | Weekly, throughout |

- **Bad signal to watch for:** coordinators open the new screen but completion stays near 48%, or exception and override rates spike. The flow is faster but not trusted.
- **Likely post-launch decision:**
  - **Double down** if completion holds ≥65% at scale and audit pass rate holds. Trigger: move reassignment (B6) to Now, after instrumentation.
  - **Iterate** if completion lands at 55–65%.
  - **Kill or pivot** if completion is below 55% at the 28-day read, following the M5 kill rule.
