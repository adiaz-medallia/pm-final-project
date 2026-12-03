# PRD & Prototype Sprint

> **Module 4 · Lab 2.** Repo file `04-roadmap/prd-and-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 2 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It deepens the top feature from your `roadmap-prd-prototype.md` and feeds the **Roadmap, PRD & Prototype** slide of your Module 6 deck.

## Responses

- **The "Now" feature I'm scoping (name + one-line core description):** Reassignment push notification with delivery tracking: when a coordinator reassigns a stop, the driver gets a push notification, and the time it takes to reach the driver's device is recorded.
- **My finalized Must-Haves (after overriding the AI):** Draft, not yet confirmed by you: (1) push notification to the driver on reassignment; (2) the time from sent to push delivered is recorded, so the M3 primary metric can be measured. Should: driver acknowledgment that returns to the coordinator's board. Each is tied to BUG-2044 and the M3 metric.
- **What I demoted from Must → Should/Won't, and why:** Not yet decided. Candidates to demote: anything beyond the three Must-Haves. Compliance logging and dashboard status lag (BUG-2072) are Won't for this release, because the sync bet is the Now item.
- **One thing my PRD makes explicit that a vague brief would have missed:** The acknowledgment loop. A push alone does not prove the driver saw the change, and the coordinator's board needs that proof to stop using WhatsApp for confirmation.
- **Where the prototype revealed a gap in my PRD logic (what I updated):** Not yet tested with users. The clickable concept (`04-roadmap/prototype/reassignment-flow.html`) shows the flow, but it has not been tested with coordinators or drivers.
- **My shareable prototype URL:** `04-roadmap/prototype/reassignment-flow.html` (repo file; not hosted)

## Open items for you

- Confirm or change the three Must-Haves. They are a draft built from BUG-2044 and the M3 metric, not from interviews.
- Confirm the proposed 90% reduction target after the week-1 baseline. It is not in the data.
- Test the prototype with at least one coordinator and one driver, then record one PRD change from it and fill the last two answers.
