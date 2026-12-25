# Project Pulse final handoff

Project Pulse is a static, responsive dashboard for Mona's team. It shows each project's name, owner, status badge, recent activity, priority, and a short summary for contributors, along with overview counts. It was built with GitHub Copilot CLI in a Codespace by a team of custom agents and committed in `b9f0c18` ("Build the Project Pulse dashboard").

## Agent contributions

| Agent | Contribution |
| --- | --- |
| Orchestrator | Coordinated the team and did not write application code. Froze the shared data, markup, class-name, and launch contracts first. Then ran the Designer and Coder tracks in parallel on non-overlapping files and finished with sequential integration validation. |
| Planner | Wrote the implementation plan in `docs/project-pulse-plan.md`: phases, file assignments, shared contracts, edge cases, and validation expectations. |
| Designer | Owned `app/styles.css`: visual hierarchy, cards, status and priority badges, responsive layout, focus, reduced-motion, and forced-colors support. Reviewed the rendered dashboard screenshot during integration. |
| Coder | Owned `app/index.html` (semantic markup and inline rendering and error-handling script), `app/project-data.json` (sample data), and `.vscode/launch.json` (run configuration). |

The team roster is in `docs/agent-team.md`.

## Deliverables

- `app/index.html`: page markup plus an inline script. The script fetches `project-data.json`, checks the data, and builds the cards with `textContent`, so project text is never inserted as HTML. It also shows loading, empty, and error states.
- `app/styles.css`: the dashboard's visual design and responsive layout.
- `app/project-data.json`: six sample projects that cover every status and priority.
- `.vscode/launch.json`: the **Run Project Pulse Dashboard** launch configuration.

## How to run

1. Open **Run and Debug** in VS Code, select **Run Project Pulse Dashboard**, and start it.
2. The configuration runs `python3 -m http.server 5500` with `cwd` set to `${workspaceFolder}/app`, so it serves the `app/` folder.
3. When the server prints its ready message, `serverReadyAction` opens `http://localhost:%s/index.html` (the `%s` becomes `5500`). This opens the dashboard, not a folder listing.
4. If the browser does not open automatically in Codespaces, go to the **Ports** tab, open the forwarded port `5500`, and add `/index.html` to the URL if needed.
5. If port 5500 is already in use, the server will not start. Find out what is using the port. If it is an earlier Project Pulse server, use it as is. Otherwise, stop that process yourself (only if it is safe to stop), then launch again. Opening `index.html` directly through `file://` shows a message saying a server is required.

## How to update project data

Edit `app/project-data.json`. The file must be strict JSON with a top-level `projects` array. Each project has these fields:

- `name`, `owner`, `recentActivity`: text values.
- `status`: one of `On Track`, `At Risk`, `Blocked`, or `Completed`.
- `priority`: one of `High`, `Medium`, or `Low`.
- `summary`: optional text.

Unknown status or priority values still display, with neutral styling. Missing fields display fallback text. Entries that are not objects are skipped, and the page reports how many were skipped. Projects marked `Completed` are not counted as active. Save the file, reload the page, and check it with `python3 -m json.tool app/project-data.json`.

## Integration validation results

These checks were run against the committed files. Before running them, `git diff b9f0c18 -- app .vscode/launch.json` returned no differences.

- `python3 -m json.tool` succeeded for `app/project-data.json` and `.vscode/launch.json`.
- An existing `python3 -m http.server 5500` process was already using port 5500, serving from `app/`. It was used without being stopped. `curl` plus `cmp` confirmed it served `index.html`, `styles.css`, and `project-data.json` byte-identical to the files in `app/`.
- A headless Playwright Chromium validation script (`check.cjs`, kept in the Copilot CLI session files rather than this repository) produced:

  ```text
  PASS: titles, JSON, JS syntax, launch configuration, visible cards/fields, 320–1280px layouts, badge contrast, no browser errors
  PASS: empty
  PASS: missing fields
  PASS: unknown values and plain text
  PASS: invalid entries
  PASS: wrong shape
  PASS: malformed JSON
  PASS: HTTP failure
  ```

  The script checked the following:
  - The page title and heading.
  - The launch configuration fields, including that the `serverReadyAction` pattern matches Python's "Serving HTTP" message.
  - One visible card per project, each with all required fields.
  - No horizontal overflow at 320, 375, 768, and 1280px widths.
  - A contrast ratio of at least 4.5 for every badge.
  - No page errors.
  - Simulated responses for empty, missing-field, unknown-value, HTML-like text, invalid-entry, wrong-shape, malformed-JSON, and HTTP 404 data.
- A browser check of the overview counts returned 6 total, 5 active, 1 at risk, and 1 blocked, which matches the sample data.
- `git diff --check` passed, and `.vscode/tasks.json` is unchanged.

## Known limitations

- The repository has no test suite. The checks above are static checks plus a headless browser script kept outside the repository.
- The VS Code **Run and Debug** button and the `serverReadyAction` automatic browser opening were not tested directly. The launch configuration's values and its pattern match were checked, and the same server command was tested over HTTP.
- Accessibility checks covered semantic structure, badge contrast, and responsive reflow. A full screen-reader audit was not done.
- The dashboard reads a local static JSON file. It has no live data source, editing interface, or authentication.

## Notes for handoff

- The application files and launch configuration are committed in `b9f0c18`. This handoff document has not been committed. The learner decides whether to stage and commit it.
- Recommended next steps: run **Run Project Pulse Dashboard** once in the Codespace to confirm the browser opens automatically, and do a quick screen-reader review if accessibility needs to be confirmed.
- Keep changes within these file ownership boundaries: styling in `app/styles.css`, and markup, data, and behavior in `app/index.html` and `app/project-data.json`.
