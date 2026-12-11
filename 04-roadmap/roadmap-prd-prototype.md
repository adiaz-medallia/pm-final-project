# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## Roadmap

_Scored backlog, Now / Next / Later lanes, and the cut list. Clickable version: [roadmap.html](roadmap.html)._

**Anchors used for scoring:** Persona: Coordinator. Primary metric (M3): compliance logging completion rate, 48% → ≥65%; secondary, median time to log compliance checks, 14.6 → ≤7.3 min. Guardrails: audit pass rate must not drop (baseline before the pilot); Assign Routes completion (71%) must not drop more than 3 points (proposed). Team: 2 engineers, 1 designer, 1 CS lead; pilot with 3 accounts, released week 3, read at week 7. Stated goal: cut compliance friction.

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

Team capacity this cycle: 2 engineers for the build (weeks 1–3). One major project (B1a, built in two slices and released once) plus one quick win (B5). The pilot runs weeks 3–7, with the read at week 7.

- **B1a · One-Click Compliance Checklist v1 (major project, two build slices, one release).**
  - *Slice 1, week 1: applicable-checks filter.* Internal checkpoint, not released to pilot accounts. Done when: the regional-fleet filter passes QA in the build.
  - *Slice 2, week 3: pre-filled single screen, and the release.* The full B1a v1 ships to the 3 pilot accounts at the end of week 3. This is the variant tested in M5, and the test starts at release. Done when: all 3 accounts can use it and the step time is reported against the 14.6-min baseline.
  - *Measured on:* compliance completion, and time within the step (screen open to submission).
  - *Week-7 read gate:* the day-28 read after the week-3 release, under the M5 shipping criteria. Sample: the M5 rule applies (about 260 coordinator-days per arm, assumption), with at least 50 compliance logs as the directional floor. Pass = completion ≥65%, and audit pass rate for the pilot accounts non-inferior to the pre-pilot baseline (−2 pts). Otherwise apply the M5 iterate, investigate or kill rules.
- **B5 · Step Progress Indicator (quick win).** Ships: the dispatch workflow shows where the coordinator is, including the Assign Routes → Log Compliance Checks step, to the 3 pilot accounts, in week 2. Done when: all 3 accounts see it, and the 23-point drop (71% → 48%) is reported against the pilot baseline. Measured on: step-entry rate, Assign Routes → Log Compliance Checks (71% → 48%).
- **Enabling work (not a backlog item; CS lead and designer, week 1).** Capture the pre-pilot baselines for the guardrails: audit pass rate, and Assign Routes completion (71%). Done before the B1a release in week 3, so the pilot can be judged against them.

**Milestones**

- **Milestone 1:** Baselines captured for compliance completion (48%), compliance step time (14.6 min), audit pass rate, and Assign Routes completion (71%).
- **Milestone 2:** Day-28 read at week 7 (pilot runs weeks 3–7). Scale if completion reaches ≥65% and guardrails hold. Kill rules are in [hypothesis-and-metrics.md](../03-analytics/hypothesis-and-metrics.md).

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

**One-Click Compliance Checklist v1 (B1a)** · Author: Me · Status: Draft · Target: High-Fidelity Prototype

### 1. The big picture

**Vision:** Coordinators finish compliance logging right after they assign routes, in ≤7.3 minutes instead of 14.6, with every required check confirmed and nothing filled in by guesswork.

**Press release.** After assigning routes, a coordinator now opens the compliance checklist from the Assign Routes step. Checks that RouteLogic already holds data for are pre-filled from route data, and only the regional-fleet checks are shown. The coordinator confirms the list in one action once every check is on screen. Today the log takes 14.6 minutes against a 3-minute benchmark, only 48% of coordinators reach it, and the rest finish it late, off-platform, or never. The drop from 71% at Assign Routes to 48% at the compliance step is the biggest loss in the workflow.

Nothing is skipped or invented. A check with no data in RouteLogic shows "needs input" and blocks submit until the coordinator enters a value. A check the coordinator cannot confirm can be flagged as an exception with a reason. Each log writes the same audit record as today, so the audit pass rate holds at its pre-pilot baseline.

**Success metrics**
- **Primary:** compliance logging completion rate (share of coordinators who reach Log Compliance Checks in the daily workflow): 48% → ≥65%.
- **Secondary:** median time from opening the checklist to submitting it: 14.6 → ≤7.3 min.
- **Guardrail:** audit pass rate must not drop from its pre-pilot baseline. Assign Routes completion (71%) must stay at or above 68%.

### 2. The details

**User stories**
1. **As a coordinator** who has just assigned routes, I want to confirm the pre-filled checks in one action, **so that** I finish the step in ≤7.3 minutes instead of 14.6.
   - *Acceptance:* "Confirm All" is enabled only when every check is visible on screen. One action confirms all pre-filled checks. Open-to-submit time is recorded for every log.
2. **As a coordinator** on a regional fleet, I want to see only the checks that apply to my fleet and flag any check I cannot confirm, **so that** I don't work through global-shipping checks and an exception is recorded, not hidden.
   - *Acceptance:* the list shows regional-fleet checks only. Each check has a "Flag as exception" control. A flagged check is listed as an exception on the confirmation screen.
3. **As a coordinator** when RouteLogic has no data for a check, I want to be told it needs input, **so that** no log is submitted with a value I didn't enter or RouteLogic didn't hold.
   - *Acceptance:* a check with no data shows "needs input" and blocks submit. Nothing is auto-filled. The field must be entered by the coordinator.

**Screens to build (exactly 3)**
1. **Entry point: Assign Routes completion with progress indicator.** Elements: progress indicator showing Assign Routes complete and "Log compliance checks" as the next step, the day's route count, and a "Log compliance checks" button.
2. **Feature core: compliance checklist (single screen).** Elements: the regional-fleet check list; per check, the pre-filled value or a "needs input" tag, a source label (Should), and a "Flag as exception" control with a reason field (Should); a required-field indicator; "Confirm All," disabled until every check is on screen; "Save draft" (Should); "Submit log," blocked while any required check is unresolved.
3. **Success/confirmation: submitted log.** Elements: "Logged" confirmation, time taken (open to submit), log ID, exceptions listed with their reasons, and daily workflow status "Compliance: complete."

**Functional requirements (measurable)**
1. "Log compliance checks" is reachable from the Assign Routes completion screen in one tap.
2. Every check RouteLogic holds data for is pre-filled on open. The check list shows only regional-fleet checks for each account, set by configuration, not in the app.
3. "Confirm All" is enabled only when every check is visible on screen. It confirms all pre-filled checks in one action. A check cannot be confirmed without being seen.
4. Any check with no data in RouteLogic shows "needs input." Submit is blocked until the coordinator enters a value. RouteLogic never auto-fills or infers a missing value.
5. Submit is blocked while any required check is unconfirmed or needs input. A check flagged as an exception counts as resolved. A successful submit writes the same audit record and fields as today, and lists each exception with its reason. A flagged exception keeps its source value and is never silently overwritten.
6. Each log records the time the checklist opened, the time of submission, and its completion status, so completion (48% → ≥65%) and median time (14.6 → ≤7.3 min) can be computed.

**Smart behaviors (If → Then)**

| Situation | Outcome |
|---|---|
| Check has data from route assignment | Pre-filled with its value. Confirmed by "Confirm All" or left as an exception. |
| Check has no data in RouteLogic | "Needs input." Submit blocked. Nothing auto-filled. |
| Check is coordinator-only by design (pre-trip inspection, cargo documents) | Shown empty, required, labelled "Coordinator confirms." Never pre-filled, and not counted as missing data. |
| Coordinator hasn't scrolled to every check | "Confirm All" stays disabled, with the hint "Scroll to see every check." |
| Coordinator flags a check as an exception | The check is listed as an exception on the confirmation screen, with its reason if given (Should). |
| Coordinator leaves before submitting | Draft kept (Should). The daily workflow shows "Compliance: draft." |
| Submit fails on the server | Nothing partial is written. Draft kept. "Not saved: try again." |
| Account is a manager account | Full compliance suite, unchanged. |

**Technical constraints (what not to build)**
- No external APIs. No login, and no new account or permission flow.
- No AI-generated or inferred check values, and no AI-written text.
- Prototype: `useState` only, with no network calls.
- No in-app editing of the check list. The regional-fleet list is set by configuration.
- No offline mode.

### 3. The logistics

**Features out (from Won't have)**
- Reassignment push and driver alerts (B6). Later, after reassignment instrumentation.
- Changes to the manager compliance suite.
- Compliance audit trail PDF export (B9).
- AI-generated check content or AI-drafted reports (B2).
- In-app editing of the check list.
- Offline mode, and crash and reliability fixes (BUG-2031, 2050, 2061).
- New login or permission flows.
- In-app coordinator training (B10).

**Edge cases**
- **Pre-filled value is wrong.** The coordinator flags the check as an exception with a reason. The source value is kept, not overwritten.
- **Data missing for a required check.** "Needs input," and submit is blocked until the coordinator enters a value. A missing value cannot be flagged as an exception, so it cannot be submitted empty.
- **Coordinator taps "Confirm All" before every check is visible.** The control is disabled. Nothing is confirmed.
- **Server fails at submit.** No partial log is written. The draft is kept, and the coordinator sees "Not saved: try again."
- **Safety and hallucination guard.** Every value on screen comes from a RouteLogic record. A missing value is "needs input," never filled from a guess, a default, or a generated value.

**Decision log (scope-protecting choices)**
1. **"Confirm All" requires every check on screen, and no check is confirmed blind.** This protects the audit pass rate guardrail. The cost is a few seconds of scrolling against the ≤7.3-min target, which the pilot measures.
2. **Missing data blocks submit and is never auto-filled.** A log with an invented value is a regulatory failure. The cost is extra time on the rare missing-data case. The pilot measures how often that happens.

**Evals (three targets)**
1. **Time-on-task and completion:** median time from open to submit falls from 14.6 to ≤7.3 min, and completion rises from 48% to ≥65%, over the 28-day test (weeks 3–7, at least 50 logs measured).
2. **Accuracy and guardrails:** audit pass rate does not fall below its pre-pilot baseline. Assign Routes completion stays at or above 68% (71% minus 3 points).
3. **Safety trigger:** zero logs submitted with a required check that was auto-filled, unconfirmed, or missing. Any occurrence is a blocker.

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

Prototype: `04-roadmap/prototype.html`. It demonstrates the B1a core flow from Assign Routes: "Confirm All" is enabled only after every check is on screen, a check with no data shows "needs input" and blocks submit, and a flagged exception is submitted with its reason.
