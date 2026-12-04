# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## Roadmap

_Scored backlog, Now / Next / Later lanes, and the cut list. Clickable version: [roadmap.html](roadmap.html)._

**Anchors used for scoring:** Persona: Coordinator. Primary metric (M3): compliance logging completion rate, 48% → ≥65%; secondary, median time to log compliance checks, 14.6 → ≤7.3 min. Guardrails: audit pass rate must not drop (baseline before the pilot); Assign Routes completion (71%) must not drop more than 3 points (proposed). Team: 2 engineers, 1 designer, 1 CS lead; 4-week pilot with 3 accounts. Stated goal: cut compliance friction.

**Scoring rule:** Value 1–5, Effort 1–5. Quick Win = Value 4–5 and Effort 1–2. Major Project = Value 4–5 and Effort 3–5. Fill-In = Value 1–3 and Effort 1–2. Time Sinker = Value 1–3 and Effort 3–5.

### Scoring

| ID | Feature | Value | Effort | Quadrant | Bucket | Lane | Rationale |
|---|---|---|---|---|---|---|---|
| B1a | One-Click Compliance Checklist, v1 (single screen, pre-filled from data already in RouteLogic) | 5 | 3 | Major Project | 70 Core | Now | Targets the 14.6-min step and the 48% completion directly (M3). First shippable slice of B1 |
| B1b | Compliance checks filtered to regional-fleet checks only (config change) | 4 | 1 | Quick Win | 70 Core | Now | Removes checks built for global shipping (assumption to validate in the pilot). Moves completion and step time with low effort |
| B1 | One-Click Compliance Checklist, full rollout (all coordinators) | 4 | 3 | Major Project | 70 Core | Next | Built after v1 shows the flow reaches the ≥65% target in the pilot. Keeps the full manager suite |
| B2 | Smart Daily Report Auto-Fill | 3 | 4 | Time Sinker | 10 Explore | Cut | AI approach unproven at Effort 4. Reporting is used by only 8% of coordinators (M3) and is not on the primary metric |
| B3 | Shift Handoff Wizard | 3 | 3 | Time Sinker | 70 Core | Cut | Saves ~6.8 min/day (backlog), but it is not compliance, and effort exceeds value for this pilot |
| B4 | Mobile-First Coordinator Dashboard | 3 | 5 | Time Sinker | 20 Adjacent | Cut | New channel with no coordinator evidence for mobile use. Effort 5 for a 4-week pilot |
| B5 | Step Progress Indicator | 3 | 1 | Fill-In | 70 Core | Later | Cheap, and it may help the 23-point drop after Assign Routes, but it does not move the primary metric by itself |
| B6 | Driver Alert Notifications | 3 | 2 | Fill-In | 70 Core | Later | Addresses the reassignment friction (BUG-2044), but M3 moves reassignment push and board lag to the next cycle, after instrumentation |
| B7 | Contextual AI ETA Display | 2 | 3 | Time Sinker | 70 Core | Cut | Existing feature with low adoption (11% in the brief, 23% in M3). No link to compliance |
| B8 | Fleet Analytics Manager View | 2 | 4 | Time Sinker | 20 Adjacent | Cut | Built for managers and executives, not the coordinator persona |
| B9 | Compliance Audit Trail Export | 3 | 2 | Fill-In | 20 Adjacent | Later | Adds an export for regulators. It does not shorten logging, so it does not move completion. Audit pass rate is a guardrail, not a target |
| B10 | In-App Coordinator Training | 2 | 2 | Fill-In | 70 Core | Later | Onboarding for new coordinators. The repo has no evidence of new-coordinator drop-off |

### Now

Team capacity this cycle: 2 engineers for 4 weeks. One major project (its first shippable slice) plus one quick win that moves the primary metric.

- **B1b · Applicable-checks filter (quick win).** Ships: the compliance screen shows only regional-fleet checks, to the 3 pilot accounts, in week 1. Done when: all 3 accounts use it, and the compliance step time is reported against the 14.6-min baseline.
- **B1a · One-Click Compliance Checklist v1 (major project, first slice).** Ships: a single-screen compliance form pre-filled from data already in RouteLogic, to the 3 pilot accounts, in week 3. Done when: at least 50 compliance logs are measured by the end of week 4 (the M3 decision threshold).
- **Enabling work (not a backlog item; CS lead and designer, week 1).** Capture the pre-pilot baselines for the guardrails: audit pass rate, and Assign Routes completion (71%). Done before B1b goes live, so the pilot can be judged against them.

**Milestones**

- **Milestone 1:** Baselines captured for compliance completion (48%), compliance step time (14.6 min), audit pass rate, and Assign Routes completion (71%).
- **Milestone 2:** End of the 4-week pilot. Scale if completion reaches ≥65% and guardrails hold. Kill rules are in [hypothesis-and-metrics.md](../03-analytics/hypothesis-and-metrics.md).

### Next

- **B1 · One-Click Compliance Checklist, full rollout.** Scope: extend the pre-filled form to all coordinators once v1 reaches ≥65% completion in the pilot. The manager compliance suite stays available.

### Later

- **B5 · Step Progress Indicator.** Outcome: coordinators can see where they are in the dispatch workflow. Request source: M2 journey map and M3 drop-off data.
- **B6 · Driver Alert Notifications.** Outcome: drivers are alerted to route changes, so reassignments reach them without a WhatsApp message. Request source: M2 moment of misery (BUG-2044). Next cycle, after instrumentation.
- **B9 · Compliance Audit Trail Export.** Outcome: one-click PDF for regulatory audits. Request source: not recorded in the repo; confirm with the CS lead.
- **B10 · In-App Coordinator Training.** Outcome: guided onboarding for new coordinators. Request source: not recorded in the repo; confirm with the CS lead.

### Cut List

| ID | Feature | Reason |
|---|---|---|
| B2 | Smart Daily Report Auto-Fill | Time Sinker (Value 3, Effort 4). The AI approach is unproven, and reporting is used by 8% of coordinators. The "no": no AI-generated reports this pilot |
| B3 | Shift Handoff Wizard | Time Sinker (Value 3, Effort 3). Saves ~6.8 min/day, but it is not compliance and Effort 3 outweighs the value for this pilot. The "no": no new handoff flow this pilot |
| B4 | Mobile-First Coordinator Dashboard | Time Sinker (Value 3, Effort 5). New channel with no coordinator evidence for mobile. The "no": no new channel this quarter |
| B7 | Contextual AI ETA Display | Time Sinker (Value 2, Effort 3). Low adoption and no link to compliance. The "no": no new AI features this pilot |
| B8 | Fleet Analytics Manager View | Time Sinker (Value 2, Effort 4). Built for managers, not the coordinator persona. The "no": no executive dashboards this quarter |

### Now lane mix (70 / 20 / 10)

Now lane: **100 / 0 / 0** (B1a and B1b are both Core). Now holds one major project and one quick win, and neither an Adjacent nor an Explore item reaches Value 4–5, so the 20 and 10 slots stay empty.

Backlog mix (10 backlog items, counting B1 once): **60 / 30 / 10** (Core 6, Adjacent 3, Explore 1). Core is below the 70% target and Adjacent is above the 20% target because B4, B8, and B9 are Adjacent. The Adjacent items are all Cut or Later.

## PRD snippets

**Driver Alert Notifications (B6)** · Author: Me · Status: Draft · Target: High-Fidelity Prototype

### 1. The big picture

**Vision:** When a coordinator reassigns a route, the driver knows before they drive the wrong way.

**Press release.** RouteLogic now pushes a reassignment to the driver's phone the moment the coordinator sends it, even when the app is closed or the phone is locked. Today a reassignment takes 8–15 minutes to reach the driver, and drivers act on stale routes. Coordinators have been running the fleet in a WhatsApp group because of it.

Coordinators keep the reassignment in RouteLogic as the record of what the driver was told. Each pilot team can see, in the same screen, whether the push was delivered and how long it took. The pilot measures whether that median falls from its week-1 baseline.

**Success metrics**
- **Primary:** median time from reassignment sent to push delivered to the driver's device. Baseline measured in week 1 of the pilot; proposed target a 90% reduction.
- **Guardrail:** Assign Routes completion (71%) must not drop more than 3 points (below 68%).

### 2. The details

**User stories**

1. **As a coordinator**, I want my reassignment pushed to the driver the moment I send it, **so that** the driver doesn't drive the wrong way for 10–15 minutes.
   - *Acceptance:* the push is sent on the send action with no batching. The server records a sent timestamp and a delivered timestamp for each push.
2. **As a driver** with the app closed or my phone locked, I want the reassignment to reach my lock screen, **so that** I see the change without opening RouteLogic.
   - *Acceptance:* the push is delivered and shown on the lock screen with the app closed.
3. **As a driver** who gets a reassignment (Should), I want the alert to name what changed, **so that** I can act without calling the coordinator.
   - *Acceptance:* the push text names the number of stops changed. The text is filled from route data only, with no free-text generation.

**Screens to build (exactly 3)**

1. **Entry point: coordinator reassign sheet (Assign Routes).** Elements: driver picker (required), route summary (stops added and removed), "Send reassignment" primary button, "Cancel" secondary button.
2. **Feature core: driver device.** Elements: lock-screen push banner ("Route changed: 3 stops reassigned"), "Open route" action, in-app changed-stops list, "Acknowledge" button (Should).
3. **Success/confirmation: coordinator status.** Elements: delivery status per driver (Sent → Delivered, with timestamps), the elapsed time from send to delivery, and a "Not delivered: call driver" state.

**Functional requirements (measurable)**

1. Every reassignment send triggers one push to the assigned driver's device within 5 seconds of the send action (proposed target). No batching or scheduled digest.
2. The push is delivered with the driver's app closed or phone locked.
3. The server records a sent timestamp and a delivered timestamp for every push, so the primary metric can be computed.
4. The route change is saved even if the push fails. A failed push never blocks the reassignment.
5. Each reassignment sends exactly one push. A retry does not create a duplicate for the same send.

**Smart behaviors (If → Then)**

| Situation | Outcome |
|---|---|
| Coordinator sends a reassignment, driver's app is open | Push is still sent. The in-app changed-stops list updates. |
| Driver's phone is locked or the app is closed | Push appears on the lock screen. Delivered timestamp is recorded. |
| Driver's device is offline at send time | Push is queued by the provider. Coordinator sees "Pending," not a silent failure. |
| Push is still undelivered 10 minutes after send (proposed timeout) | Coordinator sees "Not delivered: call driver." The failure is counted in the reported failure share, not dropped from the metric. |
| Push provider returns a failure | Route change is saved. Coordinator sees "Not delivered: call driver." |
| Coordinator tries to send with no driver selected | Send is blocked, and the driver picker is highlighted. |

**Technical constraints (what not to build)**
- No external APIs beyond the push provider already in use.
- No login, and no new account or permission flow for drivers.
- Prototype: `useState` only, with no network calls.
- No compliance-flag alerts and no new driver accept/decline flow in this build.

### 3. The logistics

**Features out (from Won't have)**
- Compliance-flag alerts (B6's second trigger).
- Dashboard status lag (BUG-2072).
- Platforms the pilot accounts don't use (confirm the device mix).

**Edge cases**
- **Driver has not allowed notifications.** The coordinator sees "Not deliverable: call driver." No silent failure.
- **Push delivered, driver ignores it.** The primary metric still counts it as delivered. The Should acknowledgment is the check on this.
- **Wrong driver selected.** The reassign sheet shows the driver name and route before sending. Send is blocked with no driver.
- **Safety guard (no AI in this feature).** Push copy is templated from route data. The driver never receives generated text.

**Decision log (scope-protecting choices)**
1. **Push on every reassignment, with no batching.** Batching would recreate the 8–15 minute delay this feature exists to remove.
2. **Delivery counts as the metric; acknowledgment stays Should.** That keeps the primary metric measurable in week 1 without waiting for driver behavior.

**Evals (three targets)**
1. **Primary:** median time from send to push delivered falls 90% from the week-1 baseline (proposed).
2. **Guardrail:** Assign Routes completion stays at or above 68% (71% minus 3 points).
3. **Safety trigger:** zero reassignments saved without a driver named. Any occurrence is a blocker.

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

Clickable prototype: [prototype.html](prototype.html). It demonstrates the core fix: a reassignment sent from the coordinator's sheet reaches the driver's lock screen at once, compared with the 10–15 minute delay today. The timer is a demo clock, not a measurement.
