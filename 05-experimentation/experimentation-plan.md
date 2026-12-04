# A/B Experiment Brief, RouteLogic (B2B)

## Parameters
| Parameter | Decision |
|---|---|
| Feature under test | B1a one-click compliance checklist v1: single screen compliance log, regional-fleet checks only, pre-filled from data already in RouteLogic |
| Persona | Fleet Coordinator, who assigns routes and logs compliance checks in the daily dispatch workflow |
| Expected outcome | Coordinators complete compliance logging inside RouteLogic right after assigning routes, instead of finishing late, off-platform or never |
| Primary success metric | Share of coordinator-days on which the compliance log is completed in RouteLogic the same day (unit: coordinator-day, randomized by coordinator). Secondary: share submitted within 15 min of route assignment (baseline measured in week 1) and median step time (14.6 → ≤7.3 min) |
| Baseline rate | 48% (M3 funnel; median step time 12.6min vs a 3min benchmark) |
| Guardrail metric | Audit pass rate for the pilot accounts |
| Guardrail boundary | Non-inferiority: the 95% CI lower bound of the difference in audit pass rate (variant − control) must stay above −2 pts. Monitored: pre-fill override rate and exception rate, with bands set before launch |
| Second guardrail | Assign routes completion must stay > 68% (71%-3pt); catches disruption upstream of the compliance step |
| Minimum Detectable Effect | +17pts (48% -> 65%) |
| Sample size per arm | ~133 coordinator-days per arm (48% → 65%, 80% power, α = 0.05). Days from the same coordinator are correlated, so I add margin and aim for ≥190. Lifts below +17 pts are not detectable with this sample; they fall under Iterate |
| Traffic split | 50/50 |
| Test duration | 28 days, starting once B5 is live for both arms (week 2) and B1a v1 is ready; fixed read date at day 28, no interim peeking. Extend 2 weeks if the sample is not reached |
| Significance threshold | p < 0.05 |

## Control vs. Variant
- **Control (A):** Today's compliance step: a multi-screen form built for global shipping, with checks that do not apply to regional fleets and nothing pre-filled. Coordinators reach it right after assigning routes, and the funnel drops from 71% to 48% at this step; the median step time is 14.6 min vs. a 3-min benchmark. The rest finish it late, off-platform or never.
- **Variant (B):** The variant is the full redesigned compliance screen, tested as one bundle; results are not attributed to any single element. 
B1a, from the M4 PRD: a single compliance screen showing only regional-fleet checks. Checks RouteLogic holds data for are pre-filled with a source label. "Confirm All" is enabled only when every check is on screen, and any check can be flagged as an exception with a reason. A check with no data shows "needs input"; coordinator-only checks (pre-trip inspection, cargo documents) show "Coordinator confirms". Both block submit until filled; nothing is auto-filled. Submit writes the same audit record as today and logs open and submit time.
- **Held constant (isolation check):** Identical in both arms: the B5 progress indicator, Assign Routes and the optimizer, the dispatch board, driver app and notifications, the manager compliance suite, the audit record format, open/submit time logging (runs in both arms), app version, and the pilot accounts. Changed in the variant only: the screen layout, the check set shown (global-only checks hidden), pre-fill, Confirm All gating, exception flags, and the "needs input" / "Coordinator confirms" states. Audit-required checks are the same in both arms

## Hypothesis
> I believe that B1a one-click compliance checklist v1: single screen compliance log, regional-fleet checks only, pre-filled from data already in RouteLogic for Fleet Coordinator, who assigns routes and logs compliance checks in the daily dispatch workflow will result in Coordinators complete compliance logging inside RouteLogic right after assigning routes, instead of finishing late, off-platform or never, as measured by a +17pts (48% -> 65%) change in Share of coordinator-days on which the compliance log is completed in RouteLogic the same day (unit: coordinator-day, randomized by coordinator). Secondary: share submitted within 15 min of route assignment (baseline measured in week 1) and median step time (14.6 → ≤7.3 min) within 28 days, starting once B5 is live for both arms (week 2) and B1a v1 is ready; fixed read date at day 28, no interim peeking. Extend 2 weeks if the sample is not reached. We will protect Audit pass rate for the pilot accounts throughout the test.

## Shipping criteria
> We will **ship** if Share of coordinator-days on which the compliance log is completed in RouteLogic the same day (unit: coordinator-day, randomized by coordinator). Secondary: share submitted within 15 min of route assignment (baseline measured in week 1) and median step time (14.6 → ≤7.3 min) improves by ≥ +17pts (48% -> 65%) at p < 0.05 and Audit pass rate for the pilot accounts does not reach Non-inferiority: the 95% CI lower bound of the difference in audit pass rate (variant − control) must stay above −2 pts. Monitored: pre-fill override rate and exception rate, with bands set before launch after 28 days, starting once B5 is live for both arms (week 2) and B1a v1 is ready; fixed read date at day 28, no interim peeking. Extend 2 weeks if the sample is not reached.
> We will **iterate** if direction is positive but lift is below the MDE.
> We will **kill** if the primary metric shows no improvement or moves negatively.
> The read date is fixed at the end of 28 days, starting once B5 is live for both arms (week 2) and B1a v1 is ready; fixed read date at day 28, no interim peeking. Extend 2 weeks if the sample is not reached, no results reviewed before this date.
