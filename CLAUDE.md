# fore!

@AGENTS.md

- Any change to `src/core`, features, dependencies or standards must update the matching doc in the same change.
- Significant decisions get an ADR in `docs/adr`.
- `src/core` stays free of React and Expo imports.
- Run `npm run check` before declaring work done.
- Keep testing minimal: this is a personal dashboard. `npm run check` plus a look in the web preview is usually enough. Add tests only where mistakes are likely and hard to see.

## Session routine

The routine and the plan layout come from the maintainer's workspace guidance, which is kept outside this repository and loads automatically in their sessions. Only what is particular to this project is listed.

- Check command: `npm run check`. Dev skill: `fore-dev`.
- Plan: `dev/backlog/README.md`, then only the file for the task at hand. Its "State" section is the project state, and "Next step" in the index is the **Next** line. New ideas go in the backlog.
- Touch only the files the step lists.

Project docs (architecture, ADRs, README) are committed; backlogs, reviews and other process notes go in `dev/`.
