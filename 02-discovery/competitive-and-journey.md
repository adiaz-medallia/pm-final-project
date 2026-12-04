# Competitive Analysis & Journey Map (Module 2)

## Responses
- **Role, who are you solving for? (the specific user segment or profile):** A Fleet Coordinator at a mid-size 3PL who coordinates routes and driver assignments in real time, often on the night shift.
- **Goal, what is this user ultimately trying to achieve?:** Reassign stops and see an accurate picture of the fleet, so drivers go to the right place the first time.
- **Friction, the main barrier (moment of misery) stopping them from succeeding:** They reassign a route and the driver doesn’t see it for 10–15 minutes, by which point they’ve “driven the wrong way.” Driver status on their dashboard lags up to an hour, showing delivered stops as “in progress.” Their words: “I can’t trust the board,” and “We keep a WhatsApp group as the real system.” So they run live operations in WhatsApp, and RouteLogic becomes an after-the-fact record.
- **External tools, the outside platforms or tools the user is forced to use:** WhatsApp
- **The process, the 3 to 5 manual steps the user takes to get the job done:**
  1. Decide the reassignment in RouteLogic. They change the route in the platform.
  2. Tell the driver outside the platform. Because there’s no push notification and propagation takes 8–15 minutes, they post to the WhatsApp group.
  3. Get confirmation and status by message. Drivers text them instead of using the app, for example to say a stop is delivered.
  4. Ignore the board for live decisions. Their dashboard shows delivered stops as “in progress” for up to an hour, so they rely on WhatsApp.
  5. Back-fill RouteLogic later, or never.
- **Core frustration, the exact moment the process feels most “broken”:** Right after they reassign a route in RouteLogic. The system gives no signal that the driver knows, so they have no choice but to go to WhatsApp.
- **The evidence, a specific quote or behavior from the research that proves this:** "I reassign a route and the driver doesn't see it for ten, fifteen minutes. By then they've driven the wrong way. We keep a WhatsApp group as the real system."
- **Your journey map, a shareable link, or the map file you committed (e.g. journey-map.html):** https://github.com/adiaz-medallia/pm-final-project/blob/main/02-discovery/journey-map.md

## Future state and competitive advantages
- **Future-state journey:** four stages (Reassign, Notify, Execute, Verify) with user action, internal state, and pain point for each. Full detail in [journey-map.md](journey-map.md).
- **Competitive advantage 1, one source of truth:** every reassignment and status lives in one timestamped record, replacing the WhatsApp group and back-filling.
- **Competitive advantage 2, faster propagation:** push delivery replaces the 8–15 minute wait that makes drivers go the wrong way.
- **Competitive advantage 3, less work per change:** one action replaces the message, the confirmation, and the back-fill, and admin reporting fills in as a byproduct.
