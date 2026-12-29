# Project Pulse — Implementation Plan

## 1. Overview / goals

Project Pulse is a lightweight static dashboard (requirements: `.github/project-pulse-brief.md`).
Users: contributors on Mona's team who need a quick read on which projects are active, who owns
them, current status, recent activity, and priority/risk.

Main features:
- Exact page title / heading "Project Pulse".
- A responsive grid of project cards (`.project-card`) inside a `.dashboard` container.
- Each card shows: name, owner, status (badge), recentActivity, priority (visually distinct).
- A summary strip (counts by status, high-priority count) as a contributor-friendly overview.
- Clear loading, empty, and error states.
- Runs from the VS Code launch config **Run Project Pulse Dashboard**, which serves `app/` and
  opens `index.html` (not a directory listing).

Out of scope: build tools, frameworks, backend, external dependencies.

## 2. File assignments

| File | Purpose | Owner |
|---|---|---|
| `app/index.html` | Semantic page structure (header/main/footer landmarks), title "Project Pulse", `<link>` to `styles.css`, and an **inline `<script>`** that fetches `project-data.json` and renders `.project-card` elements plus loading/empty/error states | Coder |
| `app/styles.css` | Visual design: layout (`.dashboard` grid), `.project-card` with `border-radius`/`box-shadow`, status and priority badges, typography, color tokens, focus styles, responsive breakpoints, reduced-motion | Designer |
| `app/project-data.json` | Sample data: top-level `projects` array; each item has `name`, `owner`, `status`, `recentActivity`, `priority` (+ optional fields) | Coder |
| `.vscode/launch.json` | Strict JSON (no comments) launch config "Run Project Pulse Dashboard": runs `python3 -m http.server 5500` with `cwd` `${workspaceFolder}/app`; `serverReadyAction` opens `http://localhost:%s/index.html` | Coder |
| `docs/project-pulse-plan.md` | This plan | Planner |

Why inline JS: the Step 3 check searches `app/index.html` for `project-card`, `status`,
`recentActivity`, `priority`, and `project-data.json`. Inline rendering code keeps all of these
in that file. Do not create a separate `app.js`.

## 3. Designer responsibilities

Owns: `app/styles.css` (plus the class/markup contract in Phase 0, as reviewer/co-author).

- **Visual direction:** polished, calm "status board" look; a light neutral background with white
  cards; must clearly read as a dashboard on first view, not a bare page.
- **Layout:** header with title and summary strip; `.dashboard` CSS grid
  (`repeat(auto-fill, minmax(280px, 1fr))`); generous gap and padding.
- **Cards:** `.project-card` with `border-radius`, `box-shadow`, clear hierarchy
  (name > owner > activity), and badges aligned consistently.
- **Color & typography:** system font stack; defined type scale; CSS custom properties for colors.
  Status badges (`.status-badge--on-track`, `--at-risk`, `--blocked`, `--complete`) and priority
  (`.priority--high`, `--medium`, `--low`) must **not rely on color alone**: always include the
  text label, optionally an icon or border.
- **Accessibility:** all text/badge pairs ≥ 4.5:1 contrast (≥ 3:1 for large text/UI parts);
  visible `:focus-visible` outline on focusable elements; `prefers-reduced-motion` respected;
  styles for `.visually-hidden`.
- **Responsive:** one column at < 600px, two columns at 600–1023px, auto-fill at ≥ 1024px; no
  horizontal scroll at 320px; summary strip wraps.
- **State styling:** `.state-message`, `.state-message--error`, `.state-message--empty`,
  `.state-message--loading`.

## 4. Coder responsibilities

Owns: `app/index.html`, `app/project-data.json`, `.vscode/launch.json`.

- **Data schema** (`app/project-data.json`):
  ```json
  { "projects": [ {
      "name": "string (required)",
      "owner": "string (required)",
      "status": "on-track | at-risk | blocked | complete (required)",
      "recentActivity": "string (required, short sentence)",
      "priority": "high | medium | low (required)",
      "summary": "string (optional, contributor-friendly)",
      "updated": "YYYY-MM-DD (optional)"
  } ] }
  ```
  Provide 5–6 sample projects covering every status and priority value.
- **Markup:** `<header>`, `<main>` containing `<section class="dashboard" aria-labelledby=…>`,
  `<footer>`; `<h1>Project Pulse</h1>`; each card is an `<article class="project-card">` with an
  `<h2>` name; a status region with `aria-live="polite"` for loading/error messages.
- **Loading & rendering:** `fetch('project-data.json')`; check `response.ok`; parse; confirm
  `projects` is an array; build cards with `textContent` / `createElement` (no `innerHTML` with
  data, to avoid injection); map status/priority to the agreed modifier classes; show a fallback
  for unknown values (e.g. "Unknown" with a neutral class).
- **Error & empty states:** network/HTTP failure, invalid JSON, missing `projects`, empty array,
  and a project missing required fields (render with "—" placeholders and log `console.warn`;
  don't crash the page). Detect `file://` opens and explain that the page must be served (e.g. via
  the launch config).
- **Launch config** (`.vscode/launch.json`), strict JSON:
  ```json
  { "version": "0.2.0", "configurations": [ {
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
  } ] }
  ```

## 5. Dependencies

```
Phase 0 contract (data schema + class/markup contract)
   ├──> project-data.json (Coder)          ──┐
   ├──> index.html rendering (Coder)        ─┼──> Phase 2 integration ──> Phase 3 validation
   └──> styles.css (Designer)               ─┘
.vscode/launch.json (Coder) ── independent ─────────────────────────────> Phase 3 validation
```

- Rendering code depends on the **data schema** (field names and enum values).
- Styling depends on the **HTML class/structure contract** (`.dashboard`, `.project-card`,
  badge modifiers, state classes), not on finished HTML.
- Status/priority badge colors depend on the agreed enum values.
- Launch config depends only on the file layout (`app/index.html` existing to be meaningful).
- Validation depends on all four files.

## 6. Parallel work decisions (phases)

**Phase 0 — Contract (sequential, first).** Orchestrator locks in the schema (§4) and class
contract (§3/§4) from this plan; the Designer confirms the class names. No files are written. Must
come first because both tracks rely on it; changing names later would cause rework in two files.

**Phase 1 — Build (parallel).**
- Track A — Designer: `app/styles.css`.
- Track B — Coder: `app/project-data.json`, `app/index.html`, `.vscode/launch.json`.

These can safely run in **parallel** because the file scopes **don't overlap** (Designer touches
only `styles.css`; Coder never touches `styles.css`), and the only shared dependency (the
contract) was settled in Phase 0. Within Track B, the Coder writes `project-data.json` before the
rendering script (data dependency), and can write `launch.json` at any point.

**Phase 2 — Integration (sequential).** Coder adjusts markup/classes in `index.html` only if the
Designer reports a gap, or the Designer adjusts `styles.css` if the markup differs. Only one agent
edits at a time, because changes in one file must match the other.

**Phase 3 — Validation (sequential, last).** Needs the finished, integrated output.

## 7. Validation expectations

- `python3 -m json.tool app/project-data.json` and `python3 -m json.tool .vscode/launch.json`
  both succeed (no comments, no trailing commas).
- Keyphrase checks: `app/index.html` contains `Project Pulse`, `styles.css`,
  `project-data.json`, `project-card`, `status`, `recentActivity`, `priority`;
  `app/styles.css` contains `.dashboard`, `.project-card`, `border-radius`, `box-shadow`;
  `.vscode/launch.json` contains `Run Project Pulse Dashboard` and `index.html`.
- Run **Run Project Pulse Dashboard** in VS Code: the server starts on port 5500 and the browser
  opens `/index.html` showing the dashboard (not a directory listing).
- DevTools console has no errors; the number of cards matches the number of entries in `projects`;
  every field is visible; badges show the correct label/class.
- Responsive: check at 320, 375, 768, 1024, and 1440px widths; no horizontal scroll; the column
  count changes as specified.
- Accessibility: contrast ≥ 4.5:1 for text and badges (DevTools/axe/Lighthouse); keyboard Tab
  order is logical and `:focus-visible` is visible; `header`/`main`/`footer` landmarks are present;
  one `h1`, an `h2` per card; status is not conveyed by color alone; Lighthouse accessibility score
  ≥ 90.
- Graceful failure (test temporarily, then restore the data): rename or remove the JSON → error
  message; invalid JSON → error message; `"projects": []` → empty state; a project missing `owner` →
  card renders with a placeholder and no crash; open `index.html` via `file://` → message telling
  the user to serve the page.
- `bash scripts/validate-exercise.sh` still passes the checks that don't depend on learner files.

## 8. Risks / open questions

- **Separate JS file would break the Step 3 checks** — keep the script inline (decided above).
- **`python3 -m http.server` output buffering**: the "Serving HTTP…" line could be delayed if
  stdout isn't a terminal. `node-terminal` uses a real terminal so this should be fine; fallback:
  `python3 -u -m http.server 5500`. (The step prompt specifies the exact command; stick with it
  unless the browser fails to open.)
- **Port 5500 already in use** (e.g. Live Server extension) — the launch fails; stop the other
  process. Open question: is a configurable port wanted? Assumed no.
- **Codespaces**: `openExternally` on localhost relies on automatic port forwarding; if the browser
  doesn't open, use the Ports panel.
- **Status enum**: the brief doesn't define status values; this plan assumes
  on-track/at-risk/blocked/complete. Open question for the learner/Orchestrator.
- **"Priority or risk"**: modeled as one `priority` field (high/medium/low); a separate `risk`
  field is optional and not planned.
- Sample data is fictional; no real names or data.
