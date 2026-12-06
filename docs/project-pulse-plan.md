# Project Pulse Implementation Plan

## Goal

Build a lightweight, polished static Project Pulse dashboard for contributors. The dashboard must show active projects, owners, statuses, recent activity, priority or risk, and contributor-friendly summaries through accessible project cards.

Required implementation files:

- `app/index.html`
- `app/styles.css`
- `app/project-data.json`
- `.vscode/launch.json`

The app must open through **Run Project Pulse Dashboard**, serve from `app/`, and load `index.html` rather than a directory listing.

## Responsibilities

### Orchestrator

- Coordinate Planner, Designer, and Coder through GitHub Copilot CLI.
- Enforce the phase order, file ownership, and dependency boundaries.
- Resolve conflicts between design decisions and implementation.
- Review the integrated dashboard and confirm launch behavior.
- Report validation results and remaining limitations.

### Planner

- Confirm requirements from `.github/project-pulse-brief.md`.
- Maintain this plan in `docs/project-pulse-plan.md`.
- Identify dependencies, parallel work, edge cases, and validation checks.
- Keep assignments explicit so Designer and Coder do not edit overlapping files unintentionally.

### Designer

- Define information hierarchy for the dashboard header, project summary, cards, badges, activity, and priority.
- Establish accessible color contrast, typography, spacing, focus states, and semantic structure.
- Design responsive behavior for narrow and wide screens.
- Implement or provide styling direction within the assigned `app/styles.css` scope.
- Ensure the first viewport clearly presents a Project Pulse dashboard rather than a plain document.

### Coder

- Implement the static dashboard within the assigned application and configuration files.
- Connect `app/index.html` to `app/styles.css` and `app/project-data.json`.
- Render visible project cards containing each project's name, owner, status, recent activity, priority, and summary.
- Create `.vscode/launch.json` as strict JSON when assigned.
- Use deterministic, explicit structure and handle data-loading or empty-data failures clearly.
- Validate JSON, markup references, and the runnable launch configuration before handoff.

## File Assignments

| File | Primary owner | Supporting responsibility |
| --- | --- | --- |
| `app/index.html` | Coder | Designer specifies semantic structure, hierarchy, accessibility, and card content |
| `app/styles.css` | Designer | Coder ensures selectors match the HTML structure and data-rendering behavior |
| `app/project-data.json` | Coder | Designer reviews whether the sample content supports readable status and priority presentation |
| `.vscode/launch.json` | Coder | Orchestrator verifies launch name, working directory, command, and URL |

The four required implementation files are the three files under `app/` plus `.vscode/launch.json`. `docs/project-pulse-plan.md` is the planning artifact and must be created before implementation.

## Phased Implementation

### Phase 1: Repository and requirements confirmation

**Owner:** Planner, coordinated by Orchestrator  
**Files:** Read-only inspection of `.github/project-pulse-brief.md`, `.github/agents/*.agent.md`, `.github/workflows/*.yml`, `.github/steps/*.md`, `scripts/validate-exercise.sh`, `.devcontainer/`, and `.vscode/tasks.json`.

1. Confirm that the repository currently provides the brief, custom agents, exercise workflows, and setup scripts but no learner-created dashboard files.
2. Confirm the static-app constraint: no package manager, framework, or build step is currently defined.
3. Confirm required fields and exact file paths from the brief.
4. Confirm deterministic grading requirements:
   - `Project Pulse` in `app/index.html`
   - `styles.css` and `project-data.json` references
   - `project-card` markup
   - `.dashboard` and `.project-card` CSS selectors
   - `border-radius` and `box-shadow`
   - top-level `projects` JSON array
   - `name`, `owner`, `status`, `recentActivity`, and `priority`
   - valid `.vscode/launch.json` containing `Run Project Pulse Dashboard` and `index.html`

**Dependency:** None.

### Phase 2: Finalize the implementation plan

**Owner:** Planner  
**File:** `docs/project-pulse-plan.md`

1. Record the goal, file assignments, agent responsibilities, dependencies, parallel work decisions, edge cases, and validation expectations.
2. State that the app is static and must run without a build or dependency-install step.
3. Identify the ordering constraint: HTML hooks and data shape must be agreed before final CSS and integration validation.
4. Identify the launch constraint: `.vscode/launch.json` must serve with `python3 -m http.server 5500`, use `app/` as its working directory, and open `http://localhost:%s/index.html`.

**Dependency:** Phase 1 requirements confirmation.

### Phase 3: Design the dashboard experience

**Owner:** Designer  
**Primary file:** `app/styles.css`  
**Design input for:** `app/index.html`

1. Define a semantic, contributor-focused layout:
   - page header with Project Pulse title and concise summary
   - dashboard container using `.dashboard`
   - responsive grid or flex layout for project cards
   - project card using `.project-card`
   - clear labels for owner, status, recent activity, priority, and summary
2. Establish polished visual treatment using rounded corners, shadows, spacing, readable typography, status badges, and priority indicators.
3. Include responsive rules for mobile and desktop widths.
4. Include accessible contrast, visible keyboard focus, readable badge text, and non-color-only status communication.
5. Keep selectors deterministic and aligned with the planned HTML class names.

**Dependency:** Phase 2 plan and agreed HTML structure.  
**Can run in parallel with:** Phase 4, provided the shared class names and data-field names are fixed first.

### Phase 4: Prepare the project data

**Owner:** Coder  
**Primary file:** `app/project-data.json`

1. Create valid JSON with a top-level `projects` array.
2. Include multiple representative projects so the dashboard demonstrates its card layout.
3. Give every project these fields:
   - `name`
   - `owner`
   - `status`
   - `recentActivity`
   - `priority`
4. Use readable, contributor-friendly values for status, activity, and priority.
5. Keep field names exact and consistent with the planned rendering logic.

**Dependency:** Phase 2 plan.  
**Can run in parallel with:** Phase 3 because the data file and stylesheet have separate ownership, but both must use the agreed field names and visual states.

### Phase 5: Implement the dashboard page

**Owner:** Coder  
**Primary file:** `app/index.html`

1. Create a complete static HTML document titled exactly `Project Pulse`.
2. Link `styles.css` and reference `project-data.json`.
3. Provide semantic headings, landmarks, labels, and a dashboard container.
4. Render visible project cards with the `project-card` class.
5. Display each project's name, owner, status, `recentActivity`, priority, and contributor-friendly summary.
6. Ensure the data-loading path works when served from the `app/` directory.
7. Provide a clear, accessible error or empty state if the JSON cannot be loaded or contains no projects.
8. Keep the markup compatible with Designer’s selectors and responsive layout.

**Dependency:** Phase 4 data shape and Phase 3 agreed design hooks.  
**Must run sequentially after:** The shared HTML/data contract is established.  
**May overlap with:** Final CSS refinement if the DOM hooks have already been agreed.

### Phase 6: Create the launch configuration

**Owner:** Coder  
**Primary file:** `.vscode/launch.json`

1. Create strict JSON with no comments.
2. Add a configuration named exactly `Run Project Pulse Dashboard`.
3. Use `python3 -m http.server 5500`.
4. Set `cwd` to `${workspaceFolder}/app`.
5. Configure `serverReadyAction` to open `http://localhost:%s/index.html`.
6. Ensure the browser opens the dashboard page and not the server directory listing.

**Dependency:** Phase 2 launch requirements.  
**Can run in parallel with:** Phases 3–5 because it has no source-file overlap.  
**Must be integrated before:** Final preview validation.

### Phase 7: Integrate and review

**Owner:** Orchestrator, with Designer and Coder  
**Files:** All four implementation files

1. Confirm that HTML class names match CSS selectors.
2. Confirm that JSON field names match the rendering code.
3. Confirm that status and priority presentation is readable and not dependent only on color.
4. Confirm that the launch configuration’s working directory and URL match the static file locations.
5. Resolve any overlap or inconsistencies without changing ownership boundaries unnecessarily.
6. Preserve the repository’s no-build, static-app approach.

**Dependency:** Phases 3–6 complete.

### Phase 8: Validate and hand off

**Owner:** Orchestrator  
**Files reviewed:** `docs/project-pulse-plan.md`, `app/index.html`, `app/styles.css`, `app/project-data.json`, `.vscode/launch.json`

1. Run automated syntax and content checks.
2. Launch **Run Project Pulse Dashboard** from VS Code.
3. Confirm the browser displays Project Pulse from `index.html`.
4. Confirm multiple project cards appear with status, recent activity, priority, owner, and name.
5. Confirm responsive layout and accessibility behavior through a visual review.
6. Record results and remaining limitations for `docs/final-handoff.md` in the later exercise phase.

**Dependency:** All implementation and integration work complete.

## Dependencies and Ordering

1. Repository requirements must be inspected before implementation.
2. `docs/project-pulse-plan.md` must exist before the build phase.
3. The JSON contract must be fixed before finalizing the rendering logic.
4. HTML hooks and the CSS design contract must be agreed before styling and integration are considered complete.
5. `app/index.html`, `app/styles.css`, and `app/project-data.json` must be integrated before launch testing.
6. `.vscode/launch.json` can be authored independently but must be validated against the final `app/` location.
7. Preview validation must occur only after all four required files exist.

## Parallel Work

The following work can run in parallel after Phase 2:

- Designer develops `app/styles.css` while Coder creates `app/project-data.json`.
- Coder creates `.vscode/launch.json` while Designer and Coder work on the app files.
- Planner can prepare validation checklists while implementation proceeds.

The following work must remain sequential:

- Requirements research before the plan.
- Plan creation before delegation.
- Data/schema agreement before final rendering.
- Shared HTML/CSS contract before final styling integration.
- App implementation before end-to-end preview.
- Integration review before final validation and handoff.

No two agents should edit the same file concurrently.

## Edge Cases and Risks

- Missing or malformed `app/project-data.json` should produce an understandable in-page error rather than an empty unexplained dashboard.
- An empty `projects` array should show an explicit empty state.
- Long project names, owner names, activity text, or summaries must wrap without breaking the card layout.
- Unknown status or priority values should remain readable and retain accessible text.
- The dashboard must remain usable at narrow viewport widths.
- Status and priority must not be communicated through color alone.
- Relative asset and data paths must work from `app/index.html` served by the configured Python server.
- `launch.json` must use strict JSON; comments or invalid trailing syntax will fail validation.
- Opening the server root rather than `/index.html` risks showing a directory listing.
- Port `5500` may already be occupied; report the conflict and stop the conflicting preview process before retrying.
- The static app must not introduce a dependency installation or build requirement absent from the repository.

## Validation Expectations

### File and syntax validation

- Confirm all four required files exist:
  - `app/index.html`
  - `app/styles.css`
  - `app/project-data.json`
  - `.vscode/launch.json`
- Run `python3 -m json.tool app/project-data.json`.
- Run `python3 -m json.tool .vscode/launch.json`.
- Confirm the HTML references `styles.css` and `project-data.json`.
- Confirm the CSS contains `.dashboard`, `.project-card`, `border-radius`, and `box-shadow`.
- Confirm the JSON contains a top-level `projects` array.
- Confirm every project contains `name`, `owner`, `status`, `recentActivity`, and `priority`.

### Content validation

- Confirm `app/index.html` contains the exact title text `Project Pulse`.
- Confirm visible cards use `project-card`.
- Confirm status, `recentActivity`, and priority values are rendered.
- Confirm the layout has readable spacing, clear badges, and responsive behavior.
- Confirm the page has semantic headings and accessible labels or equivalent text.

### Launch validation

- Confirm `.vscode/launch.json` is strict JSON.
- Confirm the configuration name is `Run Project Pulse Dashboard`.
- Confirm the server command is `python3 -m http.server 5500`.
- Confirm `cwd` is `${workspaceFolder}/app`.
- Confirm `serverReadyAction` opens `http://localhost:%s/index.html`.
- Run the configuration and verify the browser shows the Project Pulse UI, not a directory listing.
- Stop the preview server after testing.

### Repository workflow validation

- Ensure the plan includes all required paths and required keywords checked by `.github/workflows/2-step.yml`.
- Keep implementation outputs aligned with the checks in `.github/workflows/3-step.yml`.
- Do not modify the prebuilt agent definitions, exercise workflows, or setup scripts unless explicitly required by a later issue.
- Leave Git staging, commits, and pushes to the learner through GitHub Copilot CLI.
