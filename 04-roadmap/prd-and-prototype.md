# PRD & Prototype Sprint

> **Module 4 · Lab 2.** Repo file `04-roadmap/prd-and-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 2 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It deepens the top feature from your `roadmap-prd-prototype.md` and feeds the **Roadmap, PRD & Prototype** slide of your Module 6 deck.

## Responses

- **The "Now" feature I'm scoping (name + one-line core description):** Driver Alert Notifications (B6). A coordinator's reassignment is pushed to the driver's device the moment it's sent, including when the app is closed or the phone is locked.
- **My finalized Must-Haves (after overriding the AI):** (1) The push fires immediately when a coordinator sends a reassignment, with no batching. (2) The push reaches the driver when the app is closed or the phone is locked.
- **What I demoted from Must → Should/Won't, and why:** The alert naming what changed, driver acknowledgment, and retry on failed delivery. Removing any of them still lets the driver see the change, which is what the primary metric measures.
- **One thing my PRD makes explicit that a vague brief would have missed:** The decision rule. It sets the scale, pivot, and kill thresholds.
- **Where the prototype revealed a gap in my PRD logic (what I updated):** Add a timeout rule. The PRD said an offline driver's push is "queued by the provider" and the coordinator sees "Pending," but it never said how long "Pending" lasts or when it becomes "Not delivered." I added a 10-minute timeout (proposed) to the PRD's Smart Behaviors.
- **My shareable prototype URL:** https://github.com/adiaz-medallia/pm-final-project/blob/main/04-roadmap/prototype.html
