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
| B1a | One-Click Compliance Checklist, v1 (slice 1 week 1: applicable-checks filter; slice 2 week 3: pre-filled single screen) | 5 | 3 | Major Project | 70 Core | Now | Targets the 14.6-min step and the 48% completion directly (M3). First shippable version of B1, shipped in two slices |
| B1 | One-Click Compliance Checklist, full rollout (all coordinators) | 4 | 3 | Major Project | 70 Core | Next | Built after v1 shows the flow reaches the ≥65% target in the pilot. Keeps the full manager suite |
| B2 | Smart Daily Report Auto-Fill | 3 | 4 | Time Sinker | 10 Explore | Later | Daily Report step: 18% completion and 9.7 min vs a 3-min benchmark (M3). AI approach unproven at Effort 4, and not on the primary metric |
| B3 | Shift Handoff Wizard | 3 | 3 | Time Sinker | 70 Core | Later | Saves ~6.8 min/day (backlog). Not compliance, and Effort 3 outweighs value for this pilot |
| B4 | Mobile-First Coordinator Dashboard | 3 | 5 | Time Sinker | 20 Adjacent | Cut | New channel with no coordinator evidence for mobile use. Effort 5 for a 4-week pilot |
| B5 | Step Progress Indicator | 4 | 1 | Quick Win | 70 Core | Now | Targets the 23-point drop after Assign Routes (71% → 48%), which the primary metric measures |
| B6 | Driver Alert Notifications | 3 | 2 | Fill-In | 70 Core | Later | Addresses reassignment friction (BUG-2044). Next cycle, after reassignment instrumentation, per the M3 hypothesis |
| B7 | Contextual AI ETA Display | 2 | 3 | Time Sinker | 70 Core | Cut | Existing feature with low adoption (11% drivers, 23% coordinators, both M3). No link to compliance |
| B8 | Fleet Analytics Manager View | 2 | 4 | Time Sinker | 20 Adjacent | Cut | Built for managers and executives, not the coordinator persona |
| B9 | Compliance Audit Trail Export | 3 | 2 | Fill-In | 20 Adjacent | Later | Adds an export for regulators. It does not shorten logging, so it does not move completion. Audit pass rate is a guardrail, not a target |
| B10 | In-App Coordinator Training | 2 | 2 | Fill-In | 70 Core | Later | Onboarding for new coordinators. The repo has no evidence of new-coordinator drop-off |

### Now

Team capacity this cycle: 2 engineers for 4 weeks. One major project (B1a, shipped in two slices) plus one quick win (B5).

- **B1a · One-Click Compliance Checklist v1 (major project, two slices).**
  - *Slice 1, week 1: applicable-checks filter.* Ships: the compliance screen shows only regional-fleet checks, to the 3 pilot accounts. Done when: all 3 accounts use it, and the step time is reported against the 14.6-min baseline.
  - *Slice 2, week 3: pre-filled single screen.* Ships: a single-screen compliance form pre-filled from data already in RouteLogic, to the 3 pilot accounts.
  - *Measured on:* compliance completion, and time within the step (screen open to submission).
  - *Week-4 pilot gate:* at least 50 compliance logs measured (directional sample). Pass = completion ≥65% and audit pass rate for the pilot accounts not below the pre-pilot baseline, compared in weeks 3 and 4. Otherwise apply the M3 pivot/kill rules.
- **B5 · Step Progress Indicator (quick win).** Ships: the dispatch workflow shows where the coordinator is, including the Assign Routes → Log Compliance Checks step, to the 3 pilot accounts, in week 2. Done when: all 3 accounts see it, and the 23-point drop (71% → 48%) is reported against the pilot baseline. Measured on: step-entry rate, Assign Routes → Log Compliance Checks (71% → 48%).
- **Enabling work (not a backlog item; CS lead and designer, week 1).** Capture the pre-pilot baselines for the guardrails: audit pass rate, and Assign Routes completion (71%). Done before the B1a filter goes live, so the pilot can be judged against them.

**Milestones**

- **Milestone 1:** Baselines captured for compliance completion (48%), compliance step time (14.6 min), audit pass rate, and Assign Routes completion (71%).
- **Milestone 2:** End of the 4-week pilot. Scale if completion reaches ≥65% and guardrails hold. Kill rules are in [hypothesis-and-metrics.md](../03-analytics/hypothesis-and-metrics.md).

### Next

- **B1 · One-Click Compliance Checklist, full rollout.** Scope: extend the pre-filled form to all coordinators once v1 reaches ≥65% completion in the pilot. The manager compliance suite stays available.

### Later

- **B2 · Smart Daily Report Auto-Fill (explore).** Outcome: coordinators review and submit an AI-drafted daily report in one click. Request source: M3 Daily Report step (18% completion, 9.7 min vs a 3-min benchmark).
- **B3 · Shift Handoff Wizard.** Outcome: a guided handoff flow that saves ~6.8 min/day. Request source: backlog (B3); the handoff step in the M3 persona goal.
- **B6 · Driver Alert Notifications.** Outcome: drivers are alerted to route changes, so reassignments reach them without a WhatsApp message. Request source: M2 moment of misery (BUG-2044). Next cycle, after reassignment instrumentation.
- **B9 · Compliance Audit Trail Export.** Outcome: one-click PDF for regulatory audits. Request source: Legal/CS.
- **B10 · In-App Coordinator Training.** Outcome: guided onboarding for new coordinators. Request source: CS.

### Cut List

| ID | Feature | Reason |
|---|---|---|
| B4 | Mobile-First Coordinator Dashboard | Time Sinker (Value 3, Effort 5). New channel with no coordinator evidence for mobile. The "no": no new channel this quarter |
| B7 | Contextual AI ETA Display | Time Sinker (Value 2, Effort 3). Low adoption (11% drivers, 23% coordinators, both M3) and no link to compliance. The "no": no new AI features this pilot |
| B8 | Fleet Analytics Manager View | Time Sinker (Value 2, Effort 4). Built for managers, not the coordinator persona. The "no": no executive dashboards this quarter |

### Now lane mix (70 / 20 / 10)

Now lane: **100 / 0 / 0** (B1a and B5 are both Core). Now holds one major project and one quick win. No Adjacent or Explore item reaches Value 4–5, so the 20 and 10 slots stay empty.

Backlog mix (all 10 scored items, Cut included): **60 / 30 / 10** (Core 6: B1, B3, B5, B6, B7, B10; Adjacent 3: B4, B8, B9; Explore 1: B2). Core is below the 70% target and Adjacent is above the 20% target.

### Roadmap mix (Now + Next + Later, Cut excluded)

Seven items, Cut excluded: B1 (counted once, covering B1a in Now and the full rollout in Next), B5 (Now), and B2, B3, B6, B9, B10 (Later).

- Core 5 (B1, B3, B5, B6, B10), Adjacent 1 (B9), Explore 1 (B2): **~71 / 14 / 14**.

## PRD snippets

**One-Click Compliance Checklist, v1 (B1a)** · Author: Me · Status: Draft · Target: Pilot prototype (3 accounts, 4 weeks)

### 1. The big picture

**Vision:** Coordinators log compliance checks in RouteLogic as part of the daily workflow, right after they assign routes, in a fraction of today's time, and nobody skips it.

**Press release.** Coordinators now complete compliance logging on one pre-filled screen, right after assigning routes. Today the step takes 14.6 minutes and only 48% of coordinators reach it in the platform; the rest finish it late, off-platform, or never. The simplified flow pre-fills what RouteLogic already knows, shows only the checks that apply to regional fleets, and keeps every required check and audit field. Managers keep the full compliance suite.

**Problem.** Logging compliance checks takes coordinators nearly 5x the 3-minute benchmark. Of the coordinators who assign routes (71%), 23 points drop before they log compliance (48%). The step is the largest gap in the coordinator workflow and the largest driver of the 31 minutes per day lost to workarounds.

**Success metrics**
- **Primary:** compliance logging completion rate (share of coordinators who reach Log Compliance Checks in the daily workflow). 48% → ≥65% (target from the M3 hypothesis).
- **Secondary:** median time to log compliance checks. 14.6 → ≤7.3 min.
- **Guardrail 1:** audit pass rate must not drop. Baseline is measured before the pilot. Compliance is simplified, not removed, because it is regulatory.
- **Guardrail 2:** Assign Routes completion (71%) must not drop more than 3 points (below 68%). This tolerance is proposed.

### 2. The details

**User stories**
1. **As a coordinator**, I want to log compliance checks on one pre-filled screen right after I assign routes, **so that** I finish the daily workflow in RouteLogic instead of leaving for WhatsApp or a paper form.
   - *Acceptance:* the screen opens from the Assign Routes completion step with no re-entry of route, driver, or vehicle data that RouteLogic already holds.
2. **As a coordinator**, I want to see only the checks that apply to my regional fleet, **so that** I don't work through checks built for global shipping.
   - *Acceptance:* the check list shows the regional-fleet checks only. The full list stays available to managers.
3. **As a manager**, I want the audit record to hold the same required fields as today, **so that** the audit pass rate does not drop.
   - *Acceptance:* every submitted log has every required check and audit field. A log that is missing one cannot be submitted.

**Screens to build (exactly 3)**
1. **Entry point: Assign Routes completion.** Elements: a "Log compliance checks" action shown once routes are assigned, and the route count for the day.
2. **Core: pre-filled compliance checklist (single screen).** Elements: pre-filled fields with their source, the regional-fleet check list, the required-field indicator, and a "Save draft" action.
3. **Confirmation: submitted log.** Elements: a confirmation with the time taken, the completed status shown on the daily workflow, and the log ID for audit.

**Functional requirements (measurable)**
1. Every check that RouteLogic can fill from existing data is pre-filled on the first load of the screen. Pre-filled fields are visibly marked as filled and can be edited.
2. The screen shows only regional-fleet checks for coordinator accounts. The check list is configured per account, so it can be changed without a release.
3. A submitted log cannot be saved with a required check empty.
4. The server records the time the screen opened and the time of submission, so the secondary metric (median time) can be computed.
5. A completed log is written to the same audit record as today. Audit pass rate is measured on those records.
6. The screen reads the current route state at submission, so the pre-filled values match the routes the coordinator assigned that day.

**Smart behaviors (If → Then)**

| Situation | Outcome |
|---|---|
| A check can be pre-filled from existing data | Pre-filled and marked as filled. The coordinator confirms or edits it. |
| A check cannot be pre-filled | The field is empty and required. The coordinator enters it. |
| The coordinator leaves the screen before submitting | The draft is saved. The daily workflow shows "Compliance: draft." |
| The coordinator submits with a required check empty | Submit is blocked, and the empty check is highlighted. |
| The coordinator's account is a manager account | The full compliance suite is shown, unchanged. |
| Submit fails on the server | The draft is kept, and the coordinator sees "Not saved: try again." No partial log is written. |

**Technical constraints (what not to build)**
- No change to the manager compliance suite in this build.
- No new AI-generated compliance content. Pre-filled values come from data RouteLogic already holds.
- No new login, account, or permission flow.
- Prototype: `useState` only, with no network calls.
- Not in this build: reassignment push to drivers (B6, BUG-2044), board lag (BUG-2072), offline or crash reliability (BUG-2031, 2050, 2061), audit PDF export (B9).

### 3. The logistics

**Features out (from Won't have)**
- Driver alerts and reassignment push (B6). Next cycle, after instrumentation.
- Compliance audit trail export (B9).
- Full redesign of the manager compliance suite.

**Edge cases**
- **A pre-filled value is wrong.** The coordinator edits it. The edit is recorded in the audit record.
- **Regional-fleet check list is wrong for an account.** The list is configured per account. It is changed by configuration, not a code change, and that change is logged.
- **Coordinator has no routes assigned yet.** The screen is not offered, so there is nothing to submit.

**Decision log (scope-protecting choices)**
1. **Simplify, don't remove.** Compliance is regulatory. The flow changes what is shown and pre-filled. It does not drop required checks.
2. **Regional-fleet checks only, for coordinators.** This is the stated assumption from M3 (checks built for global shipping), and the pilot validates it. The pivot rule covers the case where it is wrong.
3. **Reassignment push is out of this build.** It is a real friction (BUG-2044), but it does not move the compliance metric. It is the next bet, after instrumentation.

**Evals (four targets)**
1. **Primary:** compliance completion rises from 48% to ≥65% in the pilot.
2. **Secondary:** median time to log compliance checks falls from 14.6 to ≤7.3 min.
3. **Guardrail:** audit pass rate does not drop from its pre-pilot baseline. Assign Routes completion stays at or above 68%.
4. **Safety trigger:** zero logs submitted with a required check empty. Any occurrence is a blocker.

**Decision window (from the M3 hypothesis)**
4-week pilot with at least 50 compliance logs measured (proposed threshold). Scale if completion reaches ≥65% and both guardrails hold. Pivot if completion or time improves but misses target (revisit which checks are shown and what is pre-filled). Kill if completion does not improve, or if audit pass rate or Assign Routes completion drops beyond tolerance. If fewer than 50 logs are measured in 4 weeks, extend by 2 weeks. If the minimum is still not reached, treat low usage as a negative signal and kill.

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

The clickable prototype [prototype.html](prototype.html) still shows the reassignment push from the earlier draft. It needs a rebuild to show the compliance checklist described above before it is linked as the prototype for this PRD.
