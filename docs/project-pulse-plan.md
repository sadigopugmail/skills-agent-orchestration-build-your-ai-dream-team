# Project Pulse implementation plan

## Goal

Build Mona's lightweight **Project Pulse** static dashboard for contributors. The
dashboard should make it easy to understand which projects are active, who owns
them, their current status, recent activity, priority or risk, and a short
contributor-friendly summary. It should open directly as a polished,
accessible frontend rather than as a directory listing.

The implementation will use the existing four-agent workflow:

- **Orchestrator** coordinates the phases, keeps file ownership explicit, and
  integrates and verifies the result.
- **Planner** (this plan) identifies the implementation sequence, dependencies,
  risks, and validation expectations.
- **Designer** defines the information hierarchy, interaction flow,
  accessibility, responsive behavior, and visual direction.
- **Coder** implements the static files, launch support, data rendering, and
  deterministic behavior within the assigned scope.

## File assignments

| File | Owner | Assignment |
| --- | --- | --- |
| `docs/project-pulse-plan.md` | Planner (author) / Orchestrator (coordination and approval) | Planner authors and maintains the plan; the Orchestrator coordinates review and approval. Record the goal, phases, ownership, dependencies, parallel work decisions, edge cases, and validation expectations. No other agent writes this file. |
| `app/index.html` | Coder, guided by Designer | Create the semantic Project Pulse page, including the exact `Project Pulse` title, dashboard structure, project-card container, accessible labels, and references to `styles.css` and `project-data.json`. |
| `app/styles.css` | Coder (implementation owner, Phase 2) | Implement the Designer-approved polished responsive visual system, including the `.dashboard` and `.project-card` hooks, readable spacing, status and priority treatments, `border-radius`, `box-shadow`, focus states, and mobile layouts. |
| `app/project-data.json` | Coder | Provide deterministic fixture data under a top-level `projects` array. Every project must include `name`, `owner`, `status`, `recentActivity`, and `priority`; include contributor-friendly summaries where the UI needs them. |
| `.vscode/launch.json` | Coder | Create strict JSON containing the deterministic `Run Project Pulse Dashboard` configuration: `type: node-terminal`, `command: python3 -m http.server 4173`, `cwd: ${workspaceFolder}/app`, and browser URL `http://127.0.0.1:4173/index.html`, so the browser displays the dashboard rather than a directory listing. |

No agent should modify another agent's assigned file without an explicit
handoff from the Orchestrator. The Designer may provide direction for
`app/index.html` and `app/project-data.json`, but the Coder owns their
implementation.

## Ordered implementation phases

### Phase 1: Confirm requirements and design direction

**Owner:** Orchestrator with Planner and Designer  
**Files:** No implementation files; use the brief, agent definitions, and this
plan.

1. Confirm the required dashboard content and the static-app constraint.
2. Designer defines the information hierarchy: title and summary area, project
   cards, status and priority badges, owner, recent activity, and summary.
3. Designer specifies semantic HTML, keyboard/focus behavior, color contrast,
   responsive breakpoints, and readable loading/error states.
4. Orchestrator confirms that the implementation scopes below do not overlap.
5. The Designer documents the styling handoff in this phase. That handoff is
   the prerequisite for the Coder's Phase 2 CSS implementation.

### Phase 2: Prepare independent foundations (parallel)

**Owners and files:**

- Designer: visual decisions and hooks for `app/styles.css`; Coder is the sole
  implementation owner of that file in Phase 2.
- Coder: `app/project-data.json`.
- Coder: `.vscode/launch.json`.
- Coder: `app/styles.css`, using the Designer's handoff.

These tasks can run in **parallel** because the stylesheet, fixture data, and
launch configuration are separate files and do not require the completed HTML.

The data task must establish a stable `projects` array with representative
active projects and values for all required fields. The launch task must use
strict JSON, the required launch name, an `app/` working directory, port
`4173`, and an `index.html` browser target. It runs
`python3 -m http.server 4173` with `type: node-terminal` and uses
`serverReadyAction` to open `http://127.0.0.1:4173/index.html`. No alternate
launch mechanism is supported. The Designer's Phase 1 styling handoff is the
prerequisite for the Coder's Phase 2 CSS implementation and must be applied
consistently.

### Phase 3: Implement the page and connect the foundations (sequential)

**Owner:** Coder  
**File:** `app/index.html`

After the data shape and design direction are available, implement the page.
Use semantic landmarks and headings, load the stylesheet, and load the
project data deterministically. Because `fetch` requires HTTP serving, direct
`file://` opening is not a supported data-loading path. Render project cards
with the project name, owner, status, recent activity, priority, and summary.
Every valid render must contain `.dashboard` and one `.project-card` per
project. The empty-data state must still render the `.dashboard` container and
include a clear, visible message. Include a visible data-error state, including
fetch failure, so the app is not silently blank.

This phase must follow Phase 2 because the HTML renderer depends on the JSON
field names and the visual structure depends on the Designer's hierarchy and
styles.

### Phase 4: Integrated review and validation (sequential)

**Owner:** Orchestrator, with Coder and Designer  
**Files:** All assigned implementation files

Review the integrated dashboard, resolve only issues within the responsible
file scope, and verify that the launch configuration opens the rendered
frontend. The Orchestrator should report blockers instead of introducing
unplanned overlapping edits.

## Dependencies and decisions

1. `app/project-data.json` defines the content contract consumed by
   `app/index.html`; its top-level `projects` array and field names must be
   agreed before data rendering is finalized.
2. `app/index.html` depends on `app/styles.css` for the polished dashboard
   presentation and on `app/project-data.json` for project cards.
3. `app/styles.css` depends on the semantic class and state hooks selected for
   the HTML, especially `.dashboard` and `.project-card`; the Designer should
   provide those hooks before the Coder finishes the markup.
4. `.vscode/launch.json` depends on the final app location but is otherwise
   independent of the page implementation. It must still be checked after
   integration to ensure its `cwd` and `index.html` target are correct.
5. The static app should avoid unnecessary frameworks, build steps, network
   services, or nondeterministic data. Relative asset paths must work when the
   server runs from `app/`; `fetch` requires that HTTP-serving launch path.
6. Work is parallel only where file scopes and data dependencies are
   independent (Phase 2). Design decisions, page wiring, integrated review,
   and launch verification are sequential.
7. Use `status: planned | active | blocked | complete` and
   `priority: low | medium | high | critical`. The Coder validates these
   values and shows the visible data-error state for invalid values.

## Designer responsibilities

- Establish a clear contributor-first information hierarchy and visual
  grouping.
- Define the polished dashboard layout, project-card anatomy, status badges,
  priority/risk cues, spacing, typography, color use, borders, shadows, and
  responsive behavior.
- Ensure the first viewport clearly communicates that this is Project Pulse,
  not a bare HTML page.
- Specify semantic structure, accessible names, heading order, keyboard focus
  visibility, non-color status communication, and sufficient contrast.
- Provide deterministic CSS hooks, including `.dashboard` and
  `.project-card`, for implementation and validation.
- Provide the styling handoff in Phase 1; do not edit `app/styles.css`.
- Review the integrated result for readability, responsive layout, and
  accessible interaction states without taking ownership of Coder's files.

## Coder responsibilities

- Implement `app/index.html`, `app/styles.css`, `app/project-data.json`, and
  `.vscode/launch.json` within the assigned file scope; Coder is the sole
  implementation owner of `app/styles.css`.
- Connect the page to `styles.css` and `project-data.json` using stable
  relative paths.
- Render all required project fields and contributor-friendly summaries from
  the top-level `projects` array.
- Treat `summary` as optional and render `No summary provided.` when it is
  absent or blank. Validate required fields and controlled status and priority
  vocabularies.
- Implement deterministic loading, empty-data, and data-error behavior.
- Keep the `.dashboard` container rendered in the empty-data state.
- Use `fetch` through HTTP serving and show a visible error state when fetch
  or data validation fails.
- Create strict JSON for the `Run Project Pulse Dashboard` launch
  configuration, with `cwd` set to `${workspaceFolder}/app` and `index.html`
  opened at `http://127.0.0.1:4173/index.html` after running
  `python3 -m http.server 4173`; use VS Code `node-terminal` with
  `serverReadyAction` as the only supported launch mechanism.
- Apply the Designer's structure and styling guidance without replacing the
  design with a plain page.
- Validate the files locally and report any browser or integration issue to
  the Orchestrator.

## Edge cases and risks

- Empty, malformed, or unavailable JSON must produce a visible, useful state.
- Empty data must still render the `.dashboard` container.
- Missing optional summary text must use `No summary provided.`; required
  fields must have a clear validation failure.
- Unknown status or priority values must fail validation and show the visible
  data-error state.
- Status and priority must remain understandable without color alone.
- Long project names, owner names, activity text, and summaries must wrap
  without overflowing cards.
- The layout must remain usable on narrow screens and at increased text size.
- Relative paths must work with the launch configuration's `app/` working
  directory; avoid accidentally opening a directory listing.
- The launch file must remain valid strict JSON: no comments or trailing
  commas.
- Fixture data should be deterministic so screenshots and checks are
  repeatable.
- Agents do not stage, commit, or push; git operations remain under learner
  control.

## Validation expectations

### Static checks

- Confirm these files exist:
  `app/index.html`, `app/styles.css`, `app/project-data.json`, and
  `.vscode/launch.json`.
- Confirm `app/index.html` contains the exact title text `Project Pulse` and
  references both `styles.css` and `project-data.json`.
- Confirm `app/styles.css` contains `.dashboard`, `.project-card`,
  `border-radius`, `box-shadow`, a visible `:focus` or `:focus-visible` rule,
  and a responsive `@media` rule.
- Parse `app/project-data.json` as JSON; confirm it has a top-level `projects`
  array and that each project has `name`, `owner`, `status`, `recentActivity`,
  and `priority`, with controlled status/priority values. Summaries may be
  absent because the UI fallback is defined.
- Parse `.vscode/launch.json` as strict JSON; confirm it includes
  `Run Project Pulse Dashboard`, `type: node-terminal`, command
  `python3 -m http.server 4173`, port `4173`, `${workspaceFolder}/app`, and
  browser URL `http://127.0.0.1:4173/index.html`.
- Inspect the rendered DOM with valid fixture data and confirm it contains a
  `.dashboard` and one `.project-card` per project, with required fields and
  the summary fallback where applicable.

### Runtime and UX checks

- Start the app using **Run Project Pulse Dashboard** and confirm the browser
  opens `app/index.html`, not a directory listing.
- Confirm the first view visibly shows the Project Pulse dashboard and multiple
  project cards populated from the JSON data.
- Confirm names, owners, statuses, recent activity, priorities, and summaries
  are readable and correctly mapped.
- Test keyboard navigation and visible focus, heading/landmark structure,
  contrast, non-color status cues, and a narrow responsive viewport.
- Test the empty or failed-data path and confirm it shows an understandable
  visible message, including a failed fetch.
- Test keyboard focus visibility on interactive elements and a narrow viewport
  media breakpoint, including wrapping and no horizontal overflow.
- Perform a final Orchestrator review to ensure all files work together and
  that no unassigned files were changed.

## Deferred decisions

- Future timestamps are explicitly deferred and are not part of the current
  deterministic fixture contract.
- Future filters are explicitly deferred and are not part of the current
  dashboard interaction scope.

## Completion criteria

The plan is complete when the four required implementation files are present,
the dashboard is polished and accessible, the data contract is satisfied, and
**Run Project Pulse Dashboard** reliably opens the Project Pulse UI from
`app/index.html`. The Orchestrator should hand off the validated result with
the Designer's UX contribution, the Coder's implementation summary, the
validation performed, and any remaining risk clearly stated.
