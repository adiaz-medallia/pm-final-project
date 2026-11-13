# RouteLogic Velocity: Expanded Scenario

> Supporting document. Extends `problem-hook.md` with the user research notes (UXR-01 to UXR-12) and bug reports (BUG-2031 to BUG-2090). Draft for review; not one of the graded deliverables.

## 1. Who is affected

| Persona | Evidence | What they need |
|---|---|---|
| **Driver** (primary frontline user) | UXR-01, 03, 05, 06, 08, 11, 12 | Fast, reliable core actions (Start Route, Mark Delivered) that work offline |
| **Dispatcher / fleet coordinator** | UXR-02, 09 | Changes reach drivers instantly; a dashboard they can trust |
| **Buyer** (ops / regional manager) | UXR-04, 10 | Adoption on the frontline; keep the powerful admin reporting |

Note: `problem-hook.md` centers the fleet coordinator. Most evidence comes from drivers, so decide whether the primary persona is the driver, the coordinator, or both.

## 2. Pain themes

| # | Theme | Evidence | Worst severity |
|---|---|---|---|
| A | **Core actions are buried and slow** (3 taps / 3 screens, features keep being added, nothing removed) | UXR-01, 04, 08, 11, 12; BUG-2055, 2079, 2090 | High |
| B | **Updates are slow and stale** (reassignments take 8-15 min to reach drivers, dashboard lags 20-60 min) | UXR-02, 09; BUG-2044, 2072 | Critical |
| C | **App is unreliable** (crashes lose the route, offline mode fails, photo upload fails ~35% silently) | UXR-03, 06, 07, 12; BUG-2031, 2050, 2061 | Critical |
| D | **Route optimization is not trusted** (ignores closures and loading docks, no saved overrides, GPS drift) | UXR-05; BUG-2068, 2085 | Medium |
| E | **Commercial risk** (power users love reporting, but frontline adoption is dragging renewals; largest accounts evaluating a leaner competitor) | UXR-04, 10 | n/a |

Bug severity mix: 2 Critical, 3 High, 3 Medium, 2 Low.

## 3. Moments of misery

- **Doorstep, in the rain:** Diego needs 3 taps across 3 screens to mark a stop delivered, so he texts the dispatcher instead (UXR-01, BUG-2055).
- **Route changed, driver not told:** the dispatcher reassigns a route and the driver does not see it for 8-15 minutes and drives the wrong way (UXR-02, BUG-2044).
- **App crash mid-route:** Elena loses her remaining stops and calls the office to have them read out, losing 20 minutes (UXR-03, BUG-2031).
- **No signal:** Priti on rural routes gets a blank stop list and screenshots her route every morning (UXR-06, BUG-2050).

## 4. Workarounds (what RouteLogic is losing to)

| Workaround | Why it exists | Source |
|---|---|---|
| Text / call the dispatcher | Marking delivered takes too many taps | UXR-01 |
| WhatsApp group as "the real system" | Reassignments arrive late in the app | UXR-02 |
| Paper manifest (5 of 7 drivers) | Fear the app dies | UXR-12 |
| Screenshot of route each morning | No offline stop list | UXR-06 |
| Retaking proof-of-delivery photos 3x | No upload confirmation | UXR-07, BUG-2061 |
| Manual overrides of optimized route | Optimizer lacks local knowledge | UXR-05 |

## 5. Refined problem framing

RouteLogic's problem is not only "too many features." Frontline users do not trust it for time-critical work for two reasons:

1. **Too much in the way:** the few actions used constantly (Start Route, Mark Delivered) are buried under features most users never touch (themes A).
2. **Too little reliability:** changes arrive late, the app can crash or go blank, and status data is stale (themes B, C).

Both push work onto WhatsApp, paper and phone calls, so RouteLogic becomes an after-the-fact record. Meanwhile the buyer's reason to renew (admin reporting) depends on accurate frontline data that those workarounds keep out of the system. This links the frontline pain directly to the renewal risk.

**Candidate hook (to refine):** Frontline drivers and dispatchers are moving time-critical work to WhatsApp, paper and phone calls because RouteLogic is slow to use and cannot be trusted; if we do not make the core actions fast and dependable, our largest accounts will switch to a leaner competitor.

## 6. Implications for Velocity (scope)

- **In scope for simplification (A):** single-tap Mark Delivered, Start Route on the home screen, configurable home screen, discoverable "report failed delivery."
- **Adjacent reliability work that may block adoption (B, C):** reassignment push notifications, offline stop-list cache, crash on 40+ stops, photo upload retry queue. Simplifying the UI will not win trust back if these remain.
- **Likely out of scope for now (D):** route optimization quality and GPS drift.
- **Keep untouched:** admin reporting, which the buyer values most.

## 7. Open questions

- Actual usage and adoption numbers (the notes only say adoption is "dragging").
- Which accounts are evaluating competitors, and their revenue share and renewal dates.
- How many users each bug affects (e.g. share of Android 12/13 drivers with 40+ stops).
- Whether dispatchers use any tools beyond WhatsApp (GPS tracker site, shared sheet) as written in `problem-hook.md`.
