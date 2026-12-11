# fore! docs

Live demo: https://nwangemann.github.io/fore/

## Quick start

1. Node 22.13+, 24.3+ or 26+ on PATH.
2. `npm install`
3. `npm run web` opens the dashboard at http://localhost:8081. `npm run ios` builds for the iOS simulator (untested).
4. `npm run check` runs before every commit (pre-commit hook) and in CI.
5. `npm run test:e2e` runs the end-to-end smoke test. First run: `npx playwright install --only-shell chromium`.

CI runs `check` and `e2e` on every push and pull request; green pushes to `main` deploy the live demo to GitHub Pages ([ADR 12](adr/0012-github-pages-demo.md)).

`check` also reads the root README and fails on development detail there (commands like these, CI, release steps, agent files): that belongs in this file.

## Index

- [Architecture](architecture.md): folders, data flow, features, testing and CI
- [Decisions](adr/): twelve short ADRs
- [Standards](standards.md), including accessibility
- [Data sources](data-sources.md) and [dependencies](dependencies.md)
- [How fore! was built with an AI agent](ai-workflow.md)
