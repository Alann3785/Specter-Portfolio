![Specter Investigation](specter.svg)

# A workspace for blockchain research

I’m **Alan Nguyen**. I built Specter to organize research across multiple blockchains. I’ve used it to manage **10 projects** in one place.

I used to keep a browser full of tabs open just to remember where I’d left off. With Specter, I can open a project, see what’s changed since my last visit and pick up my notes alongside the records they refer to.

![Illustrative Specter dashboard with sample projects, a review inbox and a calendar. All names and counts are fictional.](workflow.svg)

## How I use it

- **Projects** keep notes, records and review history together. I can archive a project without losing the work.
- **The inbox** collects updates for review. I decide what to save, and Specter remembers those decisions across sessions.
- **The calendar** keeps important dates alongside the projects they belong to.

## Building Specter

I built the first version in **one week** with Codex. I used JavaScript for the interface, Node.js for background processing and SQLite for persistent storage.

One design challenge was making sure a refresh never undid a decision I’d already made. For example, if I dismiss an item in one project and then restart the app, that item should stay dismissed there. The same record in a different project should keep its own review history.

I tested that behavior as part of a local run of **19 passing checks** across four backend test suites. The checks covered data processing, record matching, project isolation and saved review decisions.

---

Specter is a read-only research tool. It can’t sign transactions or place trades. This portfolio uses illustrative data. The application code and research records are private.
