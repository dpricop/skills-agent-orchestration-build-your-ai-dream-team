# Project Pulse final handoff

## Summary

Project Pulse is a static dashboard that renders project cards from JSON. It was built by the agent team described in `docs/agent-team.md` and planned in `docs/project-pulse-plan.md`.

| Agent | Role in this project |
|---|---|
| Orchestrator | Coordinated the work and delegated by file scope. |
| Planner | Produced the implementation plan in `docs/project-pulse-plan.md`. |
| Designer | Defined the visual direction and styling in `app/styles.css`. |
| Coder | Implemented `app/index.html`, `app/project-data.json`, and the launch configuration. |

## Deliverables

- `app/index.html`: fetches `project-data.json`, renders cards, escapes HTML, and handles fetch errors and empty data.
- `app/styles.css`: responsive grid, card, status and priority styles.
- `app/project-data.json`: five sample projects with `name`, `owner`, `status`, `recentActivity` and `priority`.
- `.vscode/launch.json`: launch configuration named "Run Project Pulse Dashboard".

## Run instructions

In VS Code, open Run and Debug and select "Run Project Pulse Dashboard" (defined in `.vscode/launch.json`). It runs `python3 -m http.server 5500` from `app/` in a terminal. When the server is ready, it opens `http://localhost:%s/index.html` with the port filled in, which shows the dashboard and not a directory listing.

## Results of validation

The first review was a static review of the files. After it, both failing checks were fixed. The fixes were checked by validating `.vscode/launch.json` as JSON, re-running `scripts/validate-exercise.sh` (all Step 3 and Step 4 checks pass), and confirming that a local server returns `index.html`. The dashboard has not yet been checked visually in a browser.

| Check | Result |
|---|---|
| `app/project-data.json` is well-formed, and all five projects have the fields the page reads | Pass |
| `app/index.html` loads the JSON, renders cards, and has error and empty states | Pass |
| `app/index.html` escapes user data, so there is no XSS risk from the JSON | Pass |
| `app/index.html` links `styles.css`, and `project-data.json` is fetched by relative path | Pass |
| `app/styles.css` has the responsive grid, which applies to `.dashboard` and `.project-card` | Pass |
| Class names in `app/index.html` match the selectors in `app/styles.css` | Pass (fixed) |
| `.vscode/launch.json` uses a valid debug configuration | Pass (fixed) |

### Issues found

1. **Class mismatch between HTML and CSS (fixed).** `app/index.html` emits `.project-card-header`, `.project-card-content`, `.project-field`, `.field-label`, `.field-value`, `.status` with `.status-*`, and `.priority` with `.priority-*`. `app/styles.css` styles `.project-status.status-*`, `.project-priority.priority-*`, `.project-owner` and `.recent-activity`. As a result, the colored status and priority badges, owner styling and activity footer do not appear. Only the grid, card shell and `.project-name` were styled. Resolution: the card markup in `app/index.html` now uses the stylesheet's classes: `.project-name`, `.project-owner`, `.project-meta`, `.project-status.status-*`, `.project-priority.priority-*` and `.recent-activity`. Every status and priority value in `app/project-data.json` has a matching style. The field labels are now visually hidden with `.sr-only`, so screen readers still announce them.
2. **Launch configuration did not run as written (fixed).** `.vscode/launch.json` uses `"type": "python"` with a `command` property. That property is not part of the Python debug schema, so VS Code may reject or ignore it. Resolution: it is now a `node-terminal` configuration. It runs `python3 -m http.server 5500` with `cwd` set to `app/`. Its `serverReadyAction` reads the port from the "Serving HTTP" output and opens `http://localhost:%s/index.html`.
3. **Minor.** The dark-mode block in `app/styles.css` is commented out. `app/styles.css` also uses px font sizes in places and does not follow the project CSS conventions of variables and BEM. The project data has no `description` field, although the plan's example includes one.

## Next steps for handoff

1. Run "Run Project Pulse Dashboard" from `.vscode/launch.json`, and confirm that the dashboard opens with styled status and priority badges.
2. Check the layout in a browser at desktop and mobile widths, and ask the Designer to review the badge appearance.
3. Optionally, address the minor items in issue 3.
4. Git operations (stage, commit, push) are left to the learner.
