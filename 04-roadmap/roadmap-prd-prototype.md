# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## Roadmap

_Scored backlog, Now / Next / Later lanes, and the cut list. Clickable version: [roadmap.html](roadmap.html)._

**Anchors used for scoring:** Persona: Coordinator. Primary metric (M3): median time from reassignment sent to push delivered to the driver's device (proposed 90% reduction from a week-1 baseline). Guardrails: Assign Routes completion (71%), must not drop more than 3 points; route-change error rate, baseline to be measured. Team: 2 engineers, 1 designer, 1 CS lead; 4-week pilot with 3 accounts. Stated goal: cut compliance friction.

**Scoring rule:** Value 1–5, Effort 1–5. Quick Win = Value 4–5 and Effort 1–2. Major Project = Value 4–5 and Effort 3–5. Fill-In = Value 1–3 and Effort 1–2. Time Sinker = Value 1–3 and Effort 3–5.

### Scoring

| ID | Feature | Value | Effort | Quadrant | Bucket | Lane | Rationale |
|---|---|---|---|---|---|---|---|
| B1a | One-Click Compliance Checklist, v1 (measure compliance step time for the 3 pilot accounts; no form yet) | 4 | 3 | Major Project | 70 Core | Now | First shippable slice of B1. Largest measured compliance gap (14.6 vs 3.0 min; 48% reach). Serves the stated compliance goal; does not move the M3 primary metric |
| B1 | One-Click Compliance Checklist, full rollout (pre-filled form for the pilot accounts) | 4 | 3 | Major Project | 70 Core | Next | Builds the form once the v1 baseline shows the step time is worth fixing |
| B2 | Smart Daily Report Auto-Fill | 3 | 4 | Time Sinker | 10 Explore | Cut | Time Sinker. The daily report costs +7 min (M3), but the AI approach is unproven at Effort 4 and it is not on the primary metric |
| B3 | Shift Handoff Wizard | 3 | 3 | Time Sinker | 70 Core | Cut | Handoff costs ~6.8 min/day (M3), but it is not on the primary metric, and effort exceeds value |
| B4 | Mobile-First Coordinator Dashboard (core dispatch, compliance, handoff in 2 taps) | 4 | 4 | Major Project | 70 Core | Next | Protects the Assign Routes completion guardrail (71%); does not move the primary metric |
| B5 | Step Progress Indicator | 2 | 1 | Fill-In | 70 Core | Later | Helps visibility, but does not move the primary metric |
| B6 | Driver Alert Notifications | 5 | 2 | Quick Win | 70 Core | Now | Directly shortens push delivery (BUG-2044: 8–15 min with no push). The only item that moves the primary metric |
| B7 | Contextual AI ETA Display | 2 | 3 | Time Sinker | 70 Core | Cut | Time Sinker. Existing feature with low adoption (11% in the brief, 23% in M3, to be confirmed), and no link to the primary metric |
| B8 | Fleet Analytics Manager View | 2 | 4 | Time Sinker | 20 Adjacent | Cut | Manager and executive view, not the coordinator persona; no M2 evidence for coordinators |
| B9 | Compliance Audit Trail Export | 3 | 2 | Fill-In | 70 Core | Later | Serves regulatory audits, which the compliance-friction goal does not require in the pilot's first 4 weeks |
| B10 | In-App Coordinator Training | 2 | 2 | Fill-In | 70 Core | Later | Onboarding for new coordinators; the repo has no evidence of new-coordinator churn |

### Now

Team capacity this cycle: 2 engineers for 4 weeks. One major project (its first shippable slice) plus one quick win that moves the primary metric.

- **B6 · Driver Alert Notifications (quick win, primary metric).** Ships: push alerts on route changes to the 3 pilot drivers, in week 2. Done when: it is live for the 3 pilot accounts and the median push delivery time is reported against the baseline.
- **B1a · Compliance step-time measurement (major project, v1 slice).** Ships: the compliance step time logged for the 3 pilot accounts, in weeks 1–2, with no form yet. Done when: a baseline exists, so the B1 form can be scoped against it.
- **Enabling work (not a backlog item; one engineer, week 1).** Log server timestamps for reassignment sent and push delivered, plus route-change errors and Assign Routes completion, for the 3 pilot accounts. Done before B6 goes live, so the week-1 baseline exists.

**Milestones**

- **Milestone 1:** Week-1 baseline measured for reassignment-to-push-delivery time, route-change error rate, and Assign Routes completion, before B6 ships.
- **Milestone 2:** 4-week pilot with at least 100 measured reassignments. Go/no-go on the proposed 90% reduction.

### Next

- **B1 · One-Click Compliance Checklist (full rollout).** Scope: a pre-filled form for the 3 pilot accounts, once B1a's baseline shows the step time is worth fixing.
- **B4 · Mobile-First Coordinator Dashboard.** Scope: core dispatch, compliance, and handoff in 2 taps, to protect the Assign Routes completion guardrail.

### Later

- **B5 · Step Progress Indicator.** Outcome: coordinators can see where they are in the dispatch workflow. Request source: M2 journey map.
- **B9 · Compliance Audit Trail Export.** Outcome: one-click PDF for regulatory audits. Request source: Legal/CS (unverified).
- **B10 · In-App Coordinator Training.** Outcome: guided onboarding for new coordinators. Request source: CS (unverified).

### Cut List

| ID | Feature | Reason |
|---|---|---|
| B3 | Shift Handoff Wizard | Time Sinker (Value 3, Effort 3). Saves ~6.8 min/day, but not on the primary metric. The "no": no new handoff flow in this pilot |
| B2 | Smart Daily Report Auto-Fill | Time Sinker (Value 3, Effort 4). The daily report costs +7 min (M3), but the AI approach is unproven and not on the primary metric. The "no": no AI-generated reports this pilot |
| B7 | Contextual AI ETA Display | Time Sinker (Value 2, Effort 3). Existing feature with low adoption (11% in the brief, 23% in M3), and no link to the primary metric. The "no": no new AI features this pilot |
| B8 | Fleet Analytics Manager View | Time Sinker (Value 2, Effort 4). Built for managers and executives, not the coordinator persona. The "no": no executive dashboards this quarter |

### Now lane mix (70 / 20 / 10)

Now lane: **100 / 0 / 0** (B6 and B1a are both Core). No Adjacent or Explore item reaches Value 4–5, so the Explore slot stays empty.

Backlog mix (all 10 items): **80 Core / 10 Adjacent / 10 Explore**. Core: B1, B3, B4, B5, B6, B7, B9, B10. Adjacent: B8. Explore: B2, now cut this cycle. Core is above the 70% target.


## PRD snippets

_The key elements of your simplified PRD._

_____

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

_[screenshot or link to your prototype]_
