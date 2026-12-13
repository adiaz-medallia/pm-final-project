# Experimentation Plan

## Overview

A pilot A/B test of the B1a one-click compliance checklist in the three pilot accounts. It checks whether a single, pre-filled compliance screen for regional fleets moves Fleet Coordinators to log compliance in RouteLogic the same day they assign routes, instead of finishing late, off-platform or never, before any wider rollout.

## What you're testing

| Element | Detail |
|---|---|
| Hypothesis under test | B1a One-Click Compliance Checklist will increase the share of coordinator-days with the compliance log completed the same day, from 48% to ≥65% (+17 pts) within 28 days, without reducing audit pass rate or Assign Routes completion (see Hypothesis) |
| Experiment design (A/B, etc.) | A/B, 50/50 split, randomized by coordinator within the 3 pilot accounts, via feature flag |
| Primary metric | Share of coordinator-days on which the compliance log is completed in RouteLogic the same day |
| Guardrail metric | Audit pass rate for the pilot accounts (non-inferiority, −2 pts); Assign Routes via Optimizer completion (≥68%) |
| Decision rule (ship / kill / pivot) | Ship, iterate, investigate or kill, as defined in Shipping criteria. Iterate covers the pivot path: split the bundle and test pre-fill alone |

## Parameters
| Parameter | Decision |
|---|---|
| Feature under test | B1a one-click compliance checklist v1: single screen compliance log, regional-fleet checks only, pre-filled from data already in RouteLogic |
| Persona | Fleet Coordinator, who assigns routes and logs compliance checks in the daily dispatch workflow |
| Expected outcome | Coordinators complete compliance logging inside RouteLogic right after assigning routes, instead of finishing late, off-platform or never |
| Primary success metric | Share of coordinator-days on which the compliance log is completed in RouteLogic the same day (unit: coordinator-day, randomized by coordinator). Secondary: share submitted within 15 min of route assignment (baseline measured in week 1) and median step time (14.6 → ≤7.3 min) |
| Baseline rate | 48% (M3 funnel; median step time 14.6 min vs. a 3 min benchmark) |
| Guardrail metric | Audit pass rate for the pilot accounts |
| Guardrail boundary | Non-inferiority: the 95% CI lower bound of the difference in audit pass rate (variant − control) must stay above −2 pts. Monitored: pre-fill override rate and exception rate, with bands set before launch |
| Second guardrail | Assign Routes via Optimizer completion (M3 funnel step, baseline 71%) must stay ≥68% (−3 pts); catches disruption upstream of the compliance step |
| Minimum Detectable Effect | +17pts (48% -> 65%) |
| Sample size per arm | ~133 coordinator-days per arm unclustered (48% → 65%, 80% power, α = 0.05). Clustered design (assumption): ~20 workdays per coordinator, ICC 0.05 (assumed, no source yet), design effect = 1 + (20 − 1) × 0.05 = 1.95, so ~260 coordinator-days per arm. Coordinator count (confirmed assumption, 2026-12-11): ~10 eligible coordinators per pilot account (30 total, 15 per arm × 20 workdays = ~300 per arm). If fewer, extend the test or accept a directional read. Lifts below +17 pts are not detectable; they fall under Iterate. |
| Traffic split | 50/50, randomized by coordinator within the 3 pilot accounts, via feature flag |
| Test duration | 28 days, starting at the week-3 release, once B5 is live in both arms and B1a v1 is ready (per the roadmap); fixed read date at day 28, no interim peeking. Extend 2 weeks if the sample is not reached |
| Significance threshold | p < 0.05 |

## Control vs. Variant
- **Control (A):** Today's compliance step: a multi-screen form built for global shipping, with checks that do not apply to regional fleets and nothing pre-filled. Coordinators reach it right after assigning routes, and the funnel drops from 71% to 48% at this step; the median step time is 14.6 min vs. a 3-min benchmark. The rest finish it late, off-platform or never.
- **Variant (B):** The variant is the full redesigned compliance screen, tested as one bundle; results are not attributed to any single element. B1a, from the M4 PRD: a single compliance screen showing only regional-fleet checks. Checks RouteLogic holds data for are pre-filled with a source label. "Confirm All" is enabled only when every check is on screen, and any check can be flagged as an exception with a reason. A check with no data shows "needs input"; coordinator-only checks (pre-trip inspection, cargo documents) show "Coordinator confirms". Both block submit until filled; nothing is auto-filled. Submit writes the same audit record as today and logs open and submit time.
- **Held constant (isolation check):** Identical in both arms: the B5 progress indicator, Assign Routes and the optimizer, the dispatch board, driver app and notifications, the manager compliance suite, the audit record format, open/submit time logging (runs in both arms), app version, and the pilot accounts. Changed in the variant only: the screen layout, the check set shown (global-only checks hidden), pre-fill, Confirm All gating, exception flags, and the "needs input" / "Coordinator confirms" states. The audit-required checks are the regional-fleet checks, and they are the same in both arms; the variant only hides global-only checks.

## Hypothesis
We believe that the B1a One-Click Compliance Checklist for Fleet Coordinators will result in more of them completing compliance logging inside RouteLogic right after assigning routes, as measured by a +17-pt change (48% → ≥65%) in the share of coordinator-days with the compliance log completed the same day, within 28 days. We will protect audit pass rate (non-inferiority, −2 pts) and Assign Routes completion (≥68%) throughout the test.

## Shipping criteria
We will ship if same-day completion reaches ≥65% (+17 pts) at p < 0.05, audit pass rate is non-inferior (95% CI lower bound of the difference above −2 pts), Assign Routes completion stays ≥68%, and median step time is ≤7.3 min.

We will iterate if the lift is positive but below +17 pts, or the CI spans zero: extend 2 weeks, or split the bundle and test pre-fill alone next.

We will investigate if completion improves but a guardrail fails, override or exception rates leave their pre-set bands, or one pilot account moves the opposite way.

We will kill if completion shows no improvement or moves negatively, and log the learning.

The read date is fixed at day 28 after launch (launch at the week-3 release, once B5 is live in both arms and B1a v1 is ready). No results are reviewed before then.

## Findings & decision _(after running it)_

Not yet run. Fill in after the day-28 read date:

- **Results vs. shipping criteria:** primary metric and CI, audit pass rate CI, Assign Routes completion, median step time, override and exception rates
- **Decision:** ship / iterate / investigate / kill, with the criterion that triggered it
- **Learning:** what to change in the next iteration
