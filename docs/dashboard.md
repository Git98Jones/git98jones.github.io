# Dashboard setup

The website remains in `SideHustles/Websites` and has its own Git repository. The shared dashboard reads the nearest ancestor `.bmad-workspaces.json`, which lists both `Projects` and `Websites` collections. A project needs `.bmad-dashboard.json` and `.bmad-checkpoints.json` to be usable. Restart the dashboard after adding collections/configured projects.

The dashboard uses its standard idea approval, research, PRD/architecture, implementation, review and delivery checkpoints. Create ticket ideas under `specs/<ticket-id>/idea.md`; the dashboard generates workflow state. Do not edit `ticket.json` by hand. No automated ticket approval or release is configured by this setup.

Use the shared launcher from this website's directory:

```sh
bash /Users/mac98jones/Documents/SideHustles/Projects/ai/development/skills/open-bmad-dashboard/scripts/open-dashboard.sh
```

Shared tooling remains in Projects; a website does not need a copy of that tooling or a nested Git repository. Changes here are local until explicitly pushed or deployed.
