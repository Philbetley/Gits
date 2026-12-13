# Project Pulse implementation plan

## Goal

Build a lightweight static dashboard that helps Mona's contributors see which
projects are active, who owns them, their status, recent activity, priority or
risk, and a short contributor-friendly summary. Keep the app dependency-free
and runnable from the VS Code **Run Project Pulse Dashboard** configuration.

## Ordered phases and file assignments

1. **Planner and Orchestrator — agree on the contract.** Read
   `.github/project-pulse-brief.md`, confirm the data shape and HTML/CSS hooks,
   and communicate the decisions to Designer and Coder before they work in
   parallel.
2. **Designer — visual and accessibility direction.** Own
   `app/styles.css`. Define the responsive dashboard layout, readable
   typography and spacing, project-card presentation, status and priority
   treatments, and visible keyboard-focus states. Coordinate the class hooks
   with Coder; do not edit the implementation or data files.
3. **Coder — static app and preview configuration.** Own
   `app/index.html`, `app/project-data.json`, and `.vscode/launch.json`.
   Implement the dashboard structure, load and render project data into
   project cards, and create the launch configuration.
4. **Orchestrator — integrate and validate.** Check that the markup, styles,
   data, and launch configuration work together; report validation results and
   any remaining limitations.

## Data and interface contract

- `app/project-data.json` has a top-level `projects` array. Each project
  includes `name`, `owner`, `status`, `recentActivity`, and `priority`.
- Include a short `summary` for each project so the dashboard meets the
  contributor-summary requirement in the brief.
- Use clear, consistent status and priority labels. Show their text in the UI;
  color may reinforce, but must not be the only way to distinguish them.
- `app/index.html` uses the agreed dashboard and project-card hooks, references
  `styles.css` and `project-data.json`, and displays the required project
  information.
- Keep the page usable on narrow screens and with keyboard navigation.

## Dependencies and parallel work

- Planning and agreeing on the data schema and CSS hooks must happen first.
- Once that contract is agreed, Designer can work on `app/styles.css` in
  parallel with Coder's work on `app/index.html` and
  `app/project-data.json`. Keep the file ownership non-overlapping and resolve
  any hook or schema changes with both agents.
- Coder's `.vscode/launch.json` work depends on the specified preview
  approach: use `python3 -m http.server 5500`, set `cwd` to
  `${workspaceFolder}/app`, and open
  `http://localhost:%s/index.html` with `serverReadyAction`. This serves the
  app directory and opens the dashboard rather than a directory listing.
- Integration and validation follow both implementation tracks.

## Edge cases and risks

- Handle a missing, invalid, or unavailable project-data file with a clear
  visible error rather than an empty or misleading dashboard.
- Handle an empty `projects` array with a useful empty state.
- Keep status and priority understandable without color and ensure content
  remains readable at small viewport widths.
- The brief does not provide real project records; use clearly representative
  sample data rather than implying it is live team data.

## Validation expectations

- Confirm the JSON parses and each project has the required fields and a
  contributor-friendly summary.
- Confirm the page loads the JSON and renders multiple project cards showing
  name, owner, status, recent activity, priority, and summary.
- Check the missing/invalid-data and empty-project states.
- Inspect the responsive layout and keyboard focus; verify status and priority
  remain readable without color.
- Validate `.vscode/launch.json` as strict JSON. Run **Run Project Pulse
  Dashboard** and confirm it serves from `app/` and opens `index.html`, not a
  directory listing.
