# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## Roadmap

_Scored backlog, Now / Next / Later lanes, and the cut list. Clickable version: [roadmap.html](roadmap.html)._

**Anchors used for scoring:** Persona: Coordinator. Primary metric (M3): median time from reassignment sent to push delivered to the driver's device (proposed 90% reduction from a week-1 baseline). Guardrails: Assign Routes completion (71%), must not drop more than 3 points; route-change error rate, baseline to be measured. Team: 2 engineers, 1 designer, 1 CS lead; 4-week pilot with 3 accounts.

**Scoring rule:** Value 1–5, Effort 1–5. Quick Win = Value 4–5 and Effort 1–2. Major Project = Value 4–5 and Effort 3–5. Fill-In = Value 1–3 and Effort 1–2. Time Sinker = Value 1–3 and Effort 3–5.

### Scoring

| ID | Feature | Value | Effort | Quadrant | Bucket | Lane | Rationale |
|---|---|---|---|---|---|---|---|
| B1a | One-Click Compliance Checklist (v1, pre-filled form for the 3 pilot accounts) | 4 | 3 | Major Project | 70 Core | Now | Largest measured coordinator gap (14.6 vs 3.0 min; 48% reach the step). v1 is the first shippable slice of B1 |
| B1 | One-Click Compliance Checklist (full rollout) | 4 | 3 | Major Project | 70 Core | Next | Full rollout once v1 shows the step time falling |
| B2 | Smart Daily Report Auto-Fill | 3 | 4 | Time Sinker | 10 Explore | Cut | AI-generated reports are unproven, and the daily report step (+7 min) is not in the M2 evidence |
| B3 | Shift Handoff Wizard | 3 | 3 | Time Sinker | 70 Core | Cut | Saves ~6.8 min/day, but it is not on the primary metric or the compliance goal, and effort is higher than value |
| B4 | Mobile-First Coordinator Dashboard | 4 | 4 | Major Project | 70 Core | Next | Protects the Assign Routes completion guardrail (71%); Core Dispatch CSAT is already 4.1, so this follows the Now work |
| B5 | Step Progress Indicator | 2 | 1 | Fill-In | 70 Core | Later | Helps visibility, but does not move the primary metric; a distraction this quarter |
| B6 | Driver Alert Notifications | 5 | 2 | Quick Win | 70 Core | Now | Directly shortens push delivery time (BUG-2044: 8–15 min with no push). This is the primary metric |
| B7 | Contextual AI ETA Display | 2 | 3 | Time Sinker | 10 Explore | Cut | Predictive ETA adoption is low, and it has no link to the metric or the persona's friction |
| B8 | Fleet Analytics Manager View | 2 | 4 | Time Sinker | 20 Adjacent | Cut | Serves managers and executives, not the coordinator persona; no M2 evidence |
| B9 | Compliance Audit Trail Export | 3 | 2 | Fill-In | 70 Core | Later | Supports the audit pass-rate guardrail, but the pilot does not need it in its first 4 weeks |
| B10 | In-App Coordinator Training | 2 | 2 | Fill-In | 20 Adjacent | Later | Onboarding for new coordinators; the repo has no evidence of new-coordinator churn |

### Now

Team capacity this cycle: one major project (its first shippable version) plus one quick win that moves the primary metric.

- **B6 · Driver Alert Notifications (quick win, primary metric).** Ships: push alerts on route changes to pilot drivers, in week 2, after the week-1 delivery-time baseline is recorded. Done when: it is live for the 3 pilot accounts and the median push delivery time is reported against the baseline.
- **B1a · One-Click Compliance Checklist, v1 (major project, first shippable version).** Ships: a pre-filled compliance form for the 3 pilot accounts, in week 2. Done when: it is live for those accounts and the compliance step time is logged for the rest of the pilot.

**Milestones**

- **Milestone 1:** Week-1 baseline measured for reassignment-to-push-delivery time, before B6 ships.
- **Milestone 2:** 4-week pilot with at least 100 measured reassignments. Go/no-go on the proposed 90% reduction.

### Next

- **B1 · One-Click Compliance Checklist (full rollout).** Scope: extend the v1 form to all coordinators in the pilot accounts, once v1 shows the step time falling.
- **B4 · Mobile-First Coordinator Dashboard.** Scope: core dispatch, compliance and handoff in 2 taps, to protect the Assign Routes completion guardrail.

### Later

- **B5 · Step Progress Indicator.** Outcome: coordinators can see where they are in the dispatch workflow. Request source: M2 journey map.
- **B9 · Compliance Audit Trail Export.** Outcome: one-click PDF for regulatory audits, supporting the audit pass-rate guardrail. Request source: Legal/CS.
- **B10 · In-App Coordinator Training.** Outcome: guided onboarding for new coordinators. Request source: CS.

### Cut List

| ID | Feature | Reason |
|---|---|---|
| B2 | Smart Daily Report Auto-Fill | Unproven AI capability, Value 3 at Effort 4; the daily report step is not in the M2 evidence |
| B3 | Shift Handoff Wizard | Value 3 at Effort 3; saves time, but not on the primary metric or the compliance goal this quarter. Re-score next cycle |
| B7 | Contextual AI ETA Display | Value 2; no link to the metric or the persona's friction |
| B8 | Fleet Analytics Manager View | Value 2; for managers and executives, not the coordinator persona |

### Now lane mix (70 / 20 / 10)

Target: 70 Core / 20 Adjacent / 10 Explore. Actual Now lane: **100 / 0 / 0** (B6 and B1a are both Core). No Adjacent or Explore item in the backlog reaches Value 4 or 5, so the 10% explore slot stays empty. The Now lane is two items, sized to the team.

## PRD snippets

_The key elements of your simplified PRD._

- **Problem:** Reassignments take 8–15 minutes to reach drivers, with no push notification, so coordinators keep running the fleet on WhatsApp (M2, UXR-02, BUG-2044).
- **Goal:** Coordinators send and track reassignments in RouteLogic instead of WhatsApp. Primary metric: median time from reassignment sent to push delivered to the driver's device (a proxy for the driver seeing it), a proposed 90% reduction from baseline.
- **Users:** Fleet coordinator (M2 persona, M3 Step 3); driver (receives the reassignment).
- **Scope (Now):** Push notification on reassignment, with delivery timestamps recorded. Driver acknowledgment is Should, not in the primary metric.
- **Out of scope (this release):** Dashboard status lag (BUG-2072), compliance logging, offline and crash reliability (BUG-2031, 2050, 2061), and Shift Scheduling, whose function is not documented in the repo.
- **Guardrails:** Assign Routes completion (71%), must not drop more than 3 points. Route-change error rate must not rise; baseline to be measured before the pilot.
- **Decision rule:** Scale if the median time hits the proposed target and guardrails hold. Pivot if the median improves but misses the target. Kill if the median does not improve, or Assign Routes completion drops more than 3 points.

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

Clickable concept: [reassignment-flow.html](prototype/reassignment-flow.html). It shows three screens: the coordinator sends a reassignment, the driver gets a push and acknowledges, and the coordinator's board shows the acknowledgment. The timer is a demo clock, not a measurement. The prototype is not built on the real product, so it tests the flow, not the engineering fix.
