# Project Pulse implementation plan

Prepared by the Planner for Mona's Project Pulse dashboard, with work coordinated through GitHub Copilot CLI in a Codespace. This document is a plan, not an implementation.

## Goal and repository context

Build a polished, responsive static dashboard showing project names, owners, status badges, recent activity, priorities, and short contributor-friendly summaries.

The Planner inspected `.github/project-pulse-brief.md`, the four custom agent definitions, the exercise steps and workflows, `.vscode/tasks.json`, `.devcontainer/devcontainer.json`, and `scripts/validate-exercise.sh`.

- `app/` is currently empty. Use plain HTML, CSS, and vanilla JavaScript with an inline script; no framework or new package dependencies are needed.
- Add `.vscode/launch.json` beside the existing `.vscode/tasks.json`, which must remain unchanged.
- There is no existing application test suite or build system. Use static checks and browser validation.
- `scripts/validate-exercise.sh` validates the exercise template and rejects tracked learner deliverables; it is not the dashboard validation command.

## Responsibilities and file assignments

| Agent | Assigned files | Responsibilities |
| --- | --- | --- |
| Planner | `docs/project-pulse-plan.md` (saved by the coordinating assistant) | Research context, define implementation phases, dependencies, contracts, edge cases, and validation expectations. Does not implement application code. |
| Orchestrator | Coordination and read-only integration review | Freeze shared contracts, give specialists explicit file scopes, manage dependencies, verify the integrated result, and report blockers and outcomes. |
| Designer | `app/styles.css` | Own visual design, information hierarchy, accessibility, responsive layout, project cards, status badges, priority treatment, and styling for loading, error, and empty states. |
| Coder | `app/index.html`, `app/project-data.json`, `.vscode/launch.json` | Own semantic markup, data, rendering logic, error handling, and runnable-app configuration; validate implementation behavior. |

Designer may recommend markup changes, but Coder applies them. Coder must not edit Designer's stylesheet. No agent stages, commits, or pushes without a learner request.

## Shared contracts: agree before implementation

### Project data

`app/project-data.json` is strict JSON with a top-level `projects` array. Each project has:

| Field | Expected value |
| --- | --- |
| `name` | Project name |
| `owner` | Owner name |
| `status` | `On Track`, `At Risk`, `Blocked`, or `Completed` |
| `recentActivity` | Short activity description |
| `priority` | `High`, `Medium`, or `Low` |
| `summary` | Optional contributor-friendly summary |

Include five or six sample projects covering every status and priority. Rendering must tolerate missing fields and unknown status or priority values. Active-project counts exclude `Completed` projects.

### Markup and styling

- `app/index.html` has `lang="en"`, charset and viewport metadata, a `Project Pulse` title and h1, and a relative link to `styles.css`.
- Use a semantic main container with `.dashboard`, header classes `.dashboard__header`, `.dashboard__title`, and `.dashboard__subtitle`, and an optional `.dashboard__overview` containing `.overview-stat`, `.overview-stat__value`, and `.overview-stat__label`.
- Use `.dashboard__message` with `--loading`, `--error`, and `--empty` modifiers for state messages. Provide an appropriate live region and a JavaScript-disabled message.
- Render a `.project-grid` list containing `.project-grid__item` elements and `.project-card` articles. Each card has an h2 with a unique ID, `.project-card__header`, `.project-card__name`, optional `.project-card__summary`, and `.project-card__details` with `.project-card__detail` label/value pairs.
- Status labels use `.status-badge` and modifiers `--on-track`, `--at-risk`, `--blocked`, `--completed`, or `--unknown`.
- Priorities use `.priority-badge` and `.project-card` modifiers `--high`, `--medium`, `--low`, or `--unknown` for badges, and `--priority-high`, `--priority-medium`, `--priority-low`, or `--priority-unknown` for cards.
- Badges display text as well as color. Designer and Coder receive the same class names and data keys before parallel work begins.

### Run configuration

Coder creates `.vscode/launch.json` as strict JSON without comments or trailing commas:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Run Project Pulse Dashboard",
      "type": "node-terminal",
      "request": "launch",
      "command": "python3 -m http.server 5500",
      "cwd": "${workspaceFolder}/app",
      "serverReadyAction": {
        "action": "openExternally",
        "pattern": "Serving HTTP on .* port ([0-9]+)",
        "uriFormat": "http://localhost:%s/index.html"
      }
    }
  ]
}
```

This uses VS Code's built-in terminal debugger to serve `app/` and open `index.html`, not a directory listing. Verify automatic browser opening in the Codespace rather than assuming it works.

## Ordered phases and dependencies

### Phase 1: Freeze the contracts (sequential)

Orchestrator confirms the data shape, class names, state behavior, and launch configuration above. Designer may review the contract without editing application files. Resolve any contract changes before either implementation track starts.

**Exit condition:** Both specialists have identical contracts and explicit, non-overlapping file assignments.

### Phase 2A: Designer implementation

Create `app/styles.css` only:

- Establish consistent colors, spacing, typography, rounded corners, and shadows using CSS custom properties.
- Style `.dashboard`, `.project-card`, the responsive grid, overview, labels, and all status and priority variants.
- Use clear priority accents and readable badges with WCAG AA text contrast; do not rely on color alone.
- Support narrow and wide screens, wrapping overview content and long card text without horizontal overflow.
- Include visible focus styles where applicable and respect `prefers-reduced-motion`.
- Report design decisions, tradeoffs, and validation recommendations.

### Phase 2B: Coder implementation

Create only `app/project-data.json`, `app/index.html`, and `.vscode/launch.json`, in that order:

1. Write sample data matching the agreed schema.
2. Build semantic markup and an inline script that fetches `project-data.json`, checks HTTP success, parses JSON, and verifies `projects` is an array.
3. Render one card per project using DOM creation and `textContent`, not data interpolation into `innerHTML`. Display `name`, `owner`, `status`, `recentActivity`, `priority`, and optional `summary`.
4. Populate overview counts and handle loading, empty, error, missing-field, and unknown-value states.
5. Add the agreed launch configuration without changing `.vscode/tasks.json`.
6. Validate assigned files and report what changed and what was checked.

### Parallel work decisions

Phase 2A and Phase 2B may run **in parallel only after Phase 1**. Their file scopes do not overlap, and both implement a frozen contract rather than depending on the other's unfinished output. HTML depends on CSS and data at runtime, but writing the stylesheet and renderer has no cross-agent output dependency once the contract is fixed.

Inside Coder's track, data precedes the renderer, and launch validation waits for `index.html`. Integration depends on both tracks finishing.

Never run overlapping edits or contract changes in parallel. If shared classes or data keys must change, pause the parallel phase, revise the contract, then apply dependent changes sequentially.

### Phase 3: Integration and validation (sequential)

1. Orchestrator checks JSON, file requirements, and markup/CSS contract consistency after both tracks finish.
2. Designer reviews the rendered dashboard at narrow and wide widths and makes stylesheet-only fixes.
3. Coder applies any requested markup, data, behavior, or launch fixes after Designer's review.
4. Repeat affected validation after fixes and report the integrated result. Any shared-contract revision happens before dependent edits.

The later exercise handoff can document agent contributions and validation in `docs/final-handoff.md`; creating that file is outside this planning request.

## Edge cases

| Case | Expected behavior |
| --- | --- |
| Failed fetch, HTTP error, malformed JSON, or invalid top-level shape | Show an informative styled error instead of a blank dashboard. |
| Empty `projects` array | Show an empty-state message and zero overview counts. |
| Missing fields or invalid project entries | Handle safely without crashing the entire dashboard; use readable fallback text where appropriate. |
| Unknown status or priority | Display a readable label with the neutral `--unknown` styling. |
| Long or HTML-like data | Wrap long content and render HTML-like strings as plain text. |
| JavaScript disabled or page opened through `file://` | Explain the JavaScript/server requirement; use the launch configuration for normal operation. |
| Small screens, keyboard navigation, reduced-motion preference | Preserve readability, logical headings, appropriate focus visibility, and usable layout. |
| Port 5500 unavailable | Report the conflict; do not stop unrelated processes. Resolve it before launch validation. |

## Validation expectations

### Static checks

- Run `python3 -m json.tool app/project-data.json` and `python3 -m json.tool .vscode/launch.json`.
- Verify the data schema and required fields; ensure sample data exercises every agreed badge variant.
- Check `app/index.html` references `styles.css` and `project-data.json`, includes `Project Pulse` and `.project-card` rendering, and displays status, recent activity, and priority.
- Check `app/styles.css` includes `.dashboard`, `.project-card`, `border-radius`, `box-shadow`, responsive rules, and all emitted state/badge modifiers.
- Check launch configuration name, command, `cwd`, `serverReadyAction`, and explicit `/index.html` URL.
- Confirm `.vscode/tasks.json` remains unchanged and run `git diff --check`.

### Runtime and visual checks

- Select **Run Project Pulse Dashboard** in VS Code Run and Debug. Confirm the server is responsive and the browser opens the dashboard's `/index.html`, not a directory listing. Verify Codespaces port forwarding as needed.
- Confirm the stylesheet and JSON load successfully, there are no application console errors, card count matches project count, and overview counts are correct.
- Check all card fields and badge variants, readable contrast, and text labels independent of color.
- Review approximately 375px, 768px, and 1280px widths for reflow and no horizontal scrolling.
- Check semantic heading order, state announcements, and keyboard focus where interactive controls exist.
- Exercise empty, malformed, missing-file, missing-field, and unknown-value cases using temporary fixtures or local edits; restore the intended data and code afterward.
- Stop any validation server started for the check. Do not claim automated application tests or browser checks that were not actually run.

## Assumptions and open questions

Use invented sample projects, the status and priority vocabulary above, and free-text recent activity. Include optional summaries because the brief asks for contributor-friendly context. No external API, authentication, framework, or separate JavaScript file is planned.

Confirm whether Mona needs a different status vocabulary, a separate risk field, or dated activity before implementation if those requirements emerge. They do not block this initial static dashboard plan. Python availability and automatic `serverReadyAction` browser opening remain runtime validation items.
