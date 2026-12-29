# Project Pulse final handoff

## Summary

The Project Pulse dashboard is a small static app. There is no build step and it has no
dependencies. It reads `projects` from app/project-data.json and shows one card per project with
the name, owner, a status badge, recent activity and priority. A summary strip above the cards
counts projects by status and shows how many are high priority. The app also has loading, empty
and error states, plus a message if someone opens the page directly with `file://`. It runs from
the VS Code launch configuration "Run Project Pulse Dashboard". Automated validation passed for
all dashboard checks. Two `scripts/validate-exercise.sh` failures are expected and don't affect
the dashboard (details below).

## Agent roles

| Agent | Role | What it delivered |
|---|---|---|
| Orchestrator | Coordinated the team and handed out work with explicit file scopes. Didn't write the files itself. | Phasing (contract → parallel build → integration → validation), this review and handoff |
| Planner | Wrote the implementation plan | `docs/project-pulse-plan.md` |
| Designer | Owns visual design and accessibility styling | app/styles.css |
| Coder | Owns markup, rendering, data and the run configuration | app/index.html, app/project-data.json, .vscode/launch.json |

The team is defined in `docs/agent-team.md` and `.github/agents/`.

## Files delivered

- app/index.html: page structure with title `Project Pulse` and an inline script that fetches
  `project-data.json` and renders `.project-card` elements. It builds the page with
  `textContent`/`createElement` and doesn't use `innerHTML` with data.
- app/styles.css: design tokens, a `.dashboard` grid, `.project-card` cards (`border-radius`,
  `box-shadow`), status and priority badges that use a glyph and a text label as well as color,
  `:focus-visible`, and media queries (600px, 1024px, max-width 599px, reduced motion, forced
  colors, print).
- app/project-data.json: a top-level `projects` array with 6 sample projects. Together they cover
  every status (on-track, at-risk, blocked, complete) and every priority (high, medium, low).
- .vscode/launch.json: the "Run Project Pulse Dashboard" configuration. It runs
  `python3 -m http.server 5500` with `cwd` `${workspaceFolder}/app` and opens
  `http://localhost:%s/index.html`.

## How to run

1. In VS Code, open **Run and Debug**.
2. Select **Run Project Pulse Dashboard** and start it (F5).
3. The terminal shows `Serving HTTP on ... port 5500`, and the browser opens
   `http://localhost:5500/index.html`. In Codespaces, if the browser doesn't open, use the
   **Ports** panel to open port 5500.

## Dashboard validation

These checks were run on 2026-12-29 against commit `0c8ae2b`.

| Check | Command / method | Result |
|---|---|---|
| Data JSON | `python3 -m json.tool app/project-data.json` | PASS (exit 0) |
| Launch JSON | `python3 -m json.tool .vscode/launch.json` | PASS (exit 0) |
| launch.json has no comments | Python scan for `//` and `/*` | PASS. The only `//` is inside the `http://localhost` URL. |
| Launch name / command / cwd / uriFormat | Python `json.load` with exact comparisons | PASS. There is exactly 1 config named "Run Project Pulse Dashboard". The command is `python3 -m http.server 5500`, `cwd` is `${workspaceFolder}/app` and `uriFormat` is `http://localhost:%s/index.html`. |
| Exact title | `grep -c '<title>Project Pulse</title>' app/index.html` | PASS (1) |
| index.html keyphrases (Step 3) | `grep -iF`: Project Pulse, styles.css, project-data.json, project-card, status, recentActivity, priority | PASS (7/7) |
| styles.css keyphrases (Step 3) | `grep -iF`: .dashboard, .project-card, border-radius, box-shadow | PASS (4/4) |
| Media queries | `grep -n '@media' app/styles.css` | PASS (6 media queries) |
| Data keyphrases (Step 3) | `grep -iF`: projects, name, owner, status, recentActivity, priority | PASS (6/6) |
| Data fields per project | Python check that each project has a non-empty `name`, `owner`, `status`, `recentActivity` and `priority` | PASS (6 projects, none missing) |
| launch.json keyphrases (Step 3) | `grep -iF`: Run Project Pulse Dashboard, index.html | PASS (2/2) |
| Step 1 checks on `docs/agent-team.md` | file exists + keyphrases (agent names, models, .github/agents, Project Pulse) | PASS (all) |
| Step 2 checks on `docs/project-pulse-plan.md` | keyphrases (agents, 4 file paths, dependencies, parallel, validation) | PASS (all) |
| HTTP serving | `python3 -m http.server <free port>` from `app/`, then `curl` | PASS. `/index.html` returned 200 text/html, `/styles.css` 200 text/css and `/project-data.json` 200 application/json. `/` returned 200 text/html with `<title>Project Pulse</title>` and no "Directory listing". The server was stopped afterwards. |
| Headless render | jsdom 24 in `/tmp`, served over HTTP | PASS. There were 6 `.project-card` elements for 6 projects. Each card had a status badge, recent activity and priority, with no "unknown" badges. The summary showed total 6, on-track 2, at-risk 2, blocked 1, complete 1, high-priority 3. The loading message was hidden, with 0 console errors and 0 warnings. |
| Exercise script | `bash scripts/validate-exercise.sh` | 110 PASS, 2 FAIL (expected, see below) |

Limits of the headless render: jsdom doesn't have `fetch`, so the test passed Node's `fetch` to the
page. jsdom also doesn't calculate layout, so the CSS was checked only with grep, not visually.
The graceful-failure scenarios from plan §7 weren't run: missing JSON, invalid JSON, an empty
array, a missing field and opening the page with `file://`.

## Known issues and deviations

1. **Card heading level differs from the plan.** Card names are `<h3>`, under the `<h2>`
   "Projects" heading. The plan (§4 and §7) says each card should have an `<h2>`. The `<h3>`
   gives a correct heading hierarchy (h1 → h2 → h3), so the recommended fix is to update the plan
   rather than the code.
2. **`scripts/validate-exercise.sh` has 2 failures. Both are expected and don't affect the dashboard.**
   - "Learner answer files are tracked in the template": this check is for the clean template
     repo. It fails by design once a learner commits their work. It will also list
     `docs/final-handoff.md` after that file is committed.
   - "README explains Project Pulse story": the exercise's "Start exercise" commit (`2ec4e7f`)
     replaced `README.md` with the personalized exercise README. That README doesn't contain
     "Project Pulse". This doesn't come from the dashboard work.
3. **Minor formatting issue in `docs/agent-team.md`.** The agent definitions are pasted one after
   another. Each has its own YAML front matter and is introduced by a bare path line (for example
   `.github/agents/planner.agent.md`). As a result, the file doesn't render cleanly as Markdown.
   The content checks still pass.
4. **Minor:** the skip link targets `#main`, but `<main>` doesn't have `tabindex="-1"`. Some
   browsers may scroll to it without moving keyboard focus.
5. **Environment risk (already in the plan):** port 5500 may already be in use, for example by
   Live Server. Also, `openExternally` in Codespaces needs port forwarding to work.

## Next steps for handoff

| Next step | Owner |
|---|---|
| Start "Run Project Pulse Dashboard" in VS Code and confirm that the browser opens the dashboard and not a directory listing | Learner (manual) |
| Check responsive layout at 320, 375, 768, 1024 and 1440px: no horizontal scroll, and 1 → 2 → auto-fill columns | Designer, with the learner checking in a real browser |
| Run Lighthouse and axe accessibility audits (target ≥ 90). Check contrast, Tab order and the visible focus ring. | Designer |
| Manually check the graceful-failure scenarios from plan §7, then restore the data | Coder |
| Change the plan from "`<h2>` per card" to `<h3>` (issue 1) | Planner |
| Optionally add `tabindex="-1"` to `<main>` (issue 4) and clean up the formatting of `docs/agent-team.md` (issue 3) | Coder; Orchestrator for agent-team.md |
| Review this handoff, then stage, commit and push `docs/final-handoff.md` through Copilot CLI | Learner |
