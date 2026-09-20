# Website project guidelines

This website is an independent Git repository. Use an isolated worktree for edits; never switch the shared main checkout to another branch. Commit only intended changes, merge back with --ff-only, and remove temporary worktrees when complete. Preserve unrelated changes.

The shared BMAD dashboard implementation lives at `/Users/mac98jones/Documents/SideHustles/Projects/tools/bmad-dashboard`. Its workspace collection registry is `/Users/mac98jones/Documents/SideHustles/.bmad-workspaces.json`.

Create new tickets by writing `specs/<ticket-id>/idea.md` and running the dashboard's validated importer/reconciliation. Never hand-edit `ticket.json`, checkpoint histories or dashboard snapshots. The first checkpoint is manual idea approval; creating a ticket does not approve or execute it. Durable ticket artifacts are tracked in this repository; `.bmad-dashboard` and `.dashboard-staging` are ignored.

Publication is a separate action. Do not push, deploy, change DNS, or update live pages merely because a release ticket exists. Follow the ticket's dependencies and explicit release instructions. KeepTrack's new website must not launch before the unlimited free library ships. Do not infer postal addresses, prices, screenshots, or legal facts.
