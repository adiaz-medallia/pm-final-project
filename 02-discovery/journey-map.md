# Future-State Journey Map: Fleet Coordinator (Module 2)

**Persona:** A Fleet Coordinator who coordinates routes and driver assignments in real time, often on the night shift.
**Goal:** Reassign stops and see an accurate picture of the fleet, so drivers go to the right place the first time.

```
 1 Reassign  ->  2 Notify  ->  3 Execute  ->  4 Verify
```

1. **Reassign**
   - **User Action:** Reassigns a stop from the live board.
   - **Internal State:** Confident the change landed.
   - **Pain Point Addressed:** Driver doesn't see the change for 10–15 minutes (BUG-2044).
   - Reassign a stop from the live board -> No screen switching to change routes.
   - Confirm the change with one tap -> Know the reassignment is sent.
2. **Notify**
   - **User Action:** Driver receives a push alert and acknowledges the stop in the app.
   - **Internal State:** Calm, because the change is confirmed.
   - **Pain Point Addressed:** No proof the driver got the change, so the coordinator texts them.
   - Driver receives push alert instantly -> Drivers stop driving the wrong way.
   - Driver taps acknowledge on the stop -> Coordinator sees the change landed.
3. **Execute**
   - **User Action:** Driver marks the stop delivered in one tap.
   - **Internal State:** Tracking progress live without chasing anyone.
   - **Pain Point Addressed:** Three taps across three screens (UXR-01), and delivered stops stuck at "in progress" for up to an hour (BUG-2072).
   - Driver marks delivered in one tap -> Board shows completed stops within seconds.
   - Failed photo uploads retry automatically -> No stalled stops or repeat photos.
4. **Verify**
   - **User Action:** Coordinator reads one live board view.
   - **Internal State:** Trusts the board, with WhatsApp kept only for exceptions.
   - **Pain Point Addressed:** "I can't trust the board"; WhatsApp as "the real system" and RouteLogic as an after-the-fact record (UXR-02).
   - Coordinator reads one live board -> Stops checking WhatsApp to verify status.
   - Every change logs automatically -> Admin reports reflect real frontline activity.

## Competitive advantages over the manual workaround
1. **One source of truth:** every reassignment and status lives in one timestamped record -> no WhatsApp scroll or back-filling.
2. **Faster propagation:** push delivery replaces the 8–15 minute wait -> fewer drivers going the wrong way.
3. **Less work per change:** one action replaces the message, the confirmation, and the back-fill -> admin reporting fills in as a byproduct.

> Stages 2 and 3 depend on fixing sync (BUG-2044, BUG-2072), not only on simplifying the UI. The improvement targets are proposed and not yet measured; the pilot metric is in [hypothesis-and-metrics.md](../03-analytics/hypothesis-and-metrics.md).
