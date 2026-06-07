# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

MyScheduleOrange (週間スケジュール表) is a **client-only weekly schedule app** — plain HTML/CSS/vanilla-JS ES Modules with **no build step, no dependencies, and no backend**. All data lives in the browser's `localStorage`. It is deployed as static files on GitHub Pages with `index.html` as the entry point.

The UI is in Japanese; user-facing strings, labels, and the spec docs are written in Japanese. Match this convention when adding UI text.

## Running & testing

There is no build, lint, or automated test suite. Everything is manual:

```bash
npx serve .        # serve locally, then open the printed URL
```

Do **not** open `index.html` via `file://` — ES Modules trigger CORS errors there. Always serve over HTTP.

Testing is manual and browser-based. `docs/test.md` is the authoritative test plan (TC-01 … TC-21) and includes a **regression checklist** (section 4) that must be re-verified after any functional change. When you change behavior, update the relevant TC and the checklist.

## Architecture

Single-page app driven by one HTML shell (`index.html`) and seven ES Modules in `js/`. The dependency flow is layered — lower layers never import upward:

- **`config.js`** — constants only (no imports). Timeline geometry (`PX_PER_MIN`, `START_MIN`=6:00, `END_MIN`=22:00), `INTERVALS` `[15,30,60,120]`, zoom bounds, `STORE_KEY`/`SEED_KEY`, and `DEFAULT_CATS`.
- **`utils.js`** — pure helpers: date (`getMondayOf`, `dateToStr`/`strToDate`, `addDays`), time↔minute↔pixel conversions (`minToY`/`yToMin`, `snapMin`, `clamp`), and color derivation (`generateCatColors`).
- **`store.js`** — the single mutable `state` object plus `loadData`/`saveData` (localStorage) and `seedSample`. **`state` is a shared singleton imported by every UI module**; mutate it then call `saveData()`.
- **`schedule.js`** — builds the grid scaffolding (header, time axis, day columns). `rebuildAll(onColClick)` is the full re-layout entry point.
- **`events.js`** — the bulk of the logic: event-block DOM creation/rendering (`renderCol`/`renderAll`), delete, **resize drag**, **move drag** (ghost element), the add/edit **modal**, and **recurrence generation/editing**.
- **`categories.js`** — category CRUD modal, dynamic per-category CSS injection (`applyCategoriesToCSS`), and the legend.
- **`main.js`** — entry point (loaded via `<script type="module">`). Wires all DOM event listeners and runs the init sequence. **All `addEventListener` wiring lives here**, not in the feature modules — feature modules export handler functions that `main.js` connects.

### Key data shapes

`state` is persisted whole to `localStorage` under key `schedule_v5` (bump both `STORE_KEY` and `SEED_KEY` together if the shape changes incompatibly). An **event** is `{ id, date:'YYYY-MM-DD', startMin, endMin, name, category }`; recurring instances additionally carry `recurringId`, `recurType`, `recurWeekdays`, `recurEndDate`, `recurStartDate`. Times are stored as **minutes since midnight**, not strings.

### Concepts that span files

- **Recurrence is materialized, not virtual.** `generateRecurringEvents` (events.js) expands a series into one concrete event object per occurrence, all sharing a `recurringId` (`'recur_<timestamp>'`). There is no on-the-fly recurrence expansion at render time. Editing or deleting a series means finding/rewriting all events with the matching `recurringId`. Detaching a single instance (single-scope edit, or any drag-move) deletes its recurrence fields so it becomes a standalone event — see `handleModalSave` cases A/B/C and `onMoveUp`.

- **Zoom uses CSS `zoom`, so all pointer math must divide by `state.zoomLevel`.** `getBoundingClientRect()` returns post-zoom viewport coordinates; to map a click/drag back to a time you convert `(clientY - rect.top) / zoomLevel` before `yToMin`. This correction appears in `onColClick` (main.js), `onResizeMove`, and `onMoveMove`. Any new pointer interaction must apply it or it will be wrong at non-100% zoom.

- **`recentlyResized` guards against phantom adds.** A column `click` fires the add-modal, but resize/move drags end with a click. After a drag, `recentlyResized` is set for 50ms so `onColClick` ignores the trailing click. Preserve this when touching drag end handlers.

- **Render granularity.** Prefer `renderCol(dateStr)` (re-renders one day's events) over `renderAll`/`rebuildAll` for localized changes. `rebuildAll` is for structural changes (week/view-mode/interval switches).

- **Category colors are derived and injected.** Only `accent` is authored; `bg`/`border`/`color` are computed by `generateCatColors`. `applyCategoriesToCSS` writes a `<style id="dynamic-cat-css">` block keyed by category `id`, so event blocks just get `class="event-block {category-id}"`. Deleting a category reassigns orphaned events to the first category.

## Documentation

`docs/` holds detailed Japanese specs that are kept in sync with the code — consult and update them when changing behavior:
- `requirements.md` — requirements & user stories (US-xx), glossary.
- `functional.md` — module-by-module API tables, data model, and algorithm pseudocode (recurrence, zoom coordinate transforms, color generation).
- `test.md` — manual test cases and regression checklist.

## Conventions

- Vanilla ES Modules only — do not introduce a bundler, framework, package manager dependency, or TypeScript without explicit direction; the no-build, offline-capable, static-hosting constraint is a core requirement.
- After mutating `state`, call `saveData()` so changes persist across reloads.
- Add DOM event listeners in `main.js`; export the handler from the feature module.
