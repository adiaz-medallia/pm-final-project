# Future-State Journey Map: Dispatcher (Module 2)

**Persona:** A dispatcher at a mid-size 3PL who coordinates routes and driver assignments in real time, often on the night shift.
**Goal:** Reassign stops and see an accurate picture of the fleet, so drivers go to the right place the first time.

```
 1 See the board  ->  2 Reassign  ->  3 Driver notified  ->  4 Status flows back
```

1. **See the live board**
   - **User Action:** Opens board, spots a late stop -> trusts it without checking WhatsApp.
   - **Internal State:** Confident, in control.
   - **Pain Point Addressed:** "I can't trust the board"; status lags up to an hour (BUG-2072).
2. **Reassign the stop**
   - **User Action:** Picks stop, new driver, confirms -> done in seconds, no side message.
   - **Internal State:** Focused, fast.
   - **Pain Point Addressed:** Core jobs buried under legacy menus (BUG-2079).
3. **Driver is notified**
   - **User Action:** Sees "received" on the board -> no wrong turns, no side messages.
   - **Internal State:** Reassured, certain.
   - **Pain Point Addressed:** Reassignments take 8-15 min, no push (BUG-2044).
4. **Status flows back**
   - **User Action:** Watches delivery update live -> no back-filling afterward.
   - **Internal State:** Trusting; RouteLogic is the real system.
   - **Pain Point Addressed:** WhatsApp as "the real system"; RouteLogic is an after-the-fact record (UXR-02).

## Competitive advantages over the manual workaround
1. **One system of record:** no double entry -> reporting built on live, accurate data.
2. **Acknowledged, route-linked changes:** reassignments tied to the route -> no lost chat messages.
3. **Speed plus depth in one tool:** advanced features stay available -> chat and paper offer neither.

> Stages 3 and 4 depend on fixing sync (BUG-2044, BUG-2072), not only on simplifying the UI.
