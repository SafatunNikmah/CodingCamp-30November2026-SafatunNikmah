# Implementation Plan: Todo Life Dashboard

## Overview

Implement a single-page, no-build, no-dependency personal productivity dashboard in vanilla JavaScript (ES modules). The plan follows a bottom-up order: shared infrastructure first, then each widget, then integration, then testing.

---

## Tasks

- [x] 1. Set up project structure and dev tooling
  - Create the directory layout: `index.html`, `css/styles.css`, `js/app.js`, `js/greeting.js`, `js/timer.js`, `js/todoList.js`, `js/quickLinks.js`, `js/storage.js`
  - Add `package.json` with `vitest` and `fast-check` as devDependencies (`npm init -y && npm install --save-dev vitest fast-check`)
  - Add a `vitest.config.js` (or inline config in `package.json`) with `environment: 'jsdom'` for DOM testing
  - _Requirements: 6.1, 6.2, 6.3_

- [~] 2. Implement `storage.js` — the shared persistence layer
  - [~] 2.1 Write `storage.js` with exported constants `TASKS_KEY` and `LINKS_KEY`, and exported functions `save(key, data)` and `load(key, fallback)`
    - Probe `localStorage` availability at module load with a write/delete test inside `try/catch`; if unavailable set `storageAvailable = false` and dispatch the `storage-unavailable` custom DOM event
    - `save`: serialize to JSON, write to `localStorage[key]`; on failure set flag and dispatch `storage-unavailable`
    - `load`: read and `JSON.parse` from `localStorage[key]`; return `fallback` on missing key or parse error
    - _Requirements: 5.1, 5.2, 5.3, 5.4_

  - [~] 2.2 Write unit tests for `storage.js` in `js/storage.test.js`
    - Test `load` returns fallback when key is absent
    - Test `load` returns fallback on corrupted JSON
    - Test `save` writes parsable JSON that `load` can read back
    - Test `storage-unavailable` event dispatched when `localStorage` throws
   

  - [ ]* 2.3 Write property test for localStorage round-trip (Property 9 — tasks partial coverage)
    - **Property 9: Mutating operations keep localStorage in sync with in-memory state (storage layer)**
    - **Validates: Requirements 3.9, 4.7**

- [~] 3. Implement `greeting.js` — time and date widget
  - [~] 3.1 Write `greeting.js` with an exported `init()` function and pure helper functions `getGreeting(hour)` and `formatTime(date)`
    - `getGreeting(hour)`: hour 5–11 → "Good Morning", 12–17 → "Good Afternoon", 18–23 / 0–4 → "Good Evening"
    - `formatTime(date)`: returns zero-padded `HH:MM` string
    - `init()`: renders current time, date, and greeting into `#greeting-widget`; schedules `setInterval(render, 60_000)` aligned to the next minute via an initial `setTimeout`
    - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5_

  - [ ]* 3.2 Write property tests for `greeting.js` in `js/greeting.test.js`
    - **Property 1: Greeting maps every valid hour to exactly one greeting**
    - **Validates: Requirements 1.3, 1.4, 1.5**
    - **Property 2: Time formatting produces valid HH:MM strings**
    - **Validates: Requirements 1.1**

- [~] 4. Implement `timer.js` — Pomodoro focus timer
  - [~] 4.1 Write `timer.js` with exported `init()` and internal `start()`, `stop()`, `reset()` functions
    - Maintain `state = { remaining: 1500, running: false }`
    - `start()`: set `running = true`, launch `setInterval` ticking every 1 s; on each tick decrement `remaining`; when `remaining === 0` call `stop()` and fire `alert()` to signal session end
    - `stop()`: clear interval, set `running = false`, retain `remaining`
    - `reset()`: clear any active interval, set `remaining = 1500`, set `running = false`
    - Export pure helper `formatCountdown(seconds)` returning `MM:SS` string
    - Disable Start button while `running === true`; disable Stop button while `running === false`
    - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7, 2.8_

  - [ ]* 4.2 Write unit tests for `timer.js` in `js/timer.test.js`
    - Timer initializes to 1500 s (Requirement 2.1)
    - `start()` sets `running = true` (Requirement 2.2)
    - Countdown reaching 0 stops timer and triggers notification (Requirement 2.6)
    - Start button disabled while running; Stop button disabled while paused (Requirements 2.7, 2.8)
    - `reset()` while running clears interval before resetting (edge case)
    - _Requirements: 2.1, 2.2, 2.6, 2.7, 2.8_

  - [ ]* 4.3 Write property tests for `timer.js` in `js/timer.test.js`
    - **Property 3: Timer display formatting is correct for all valid remaining values**
    - **Validates: Requirements 2.3**
    - **Property 4: Stop preserves remaining time for any elapsed duration**
    - **Validates: Requirements 2.4**
    - **Property 5: Reset restores initial state from any timer state**
    - **Validates: Requirements 2.5**

- [ ] 5. Checkpoint — verify greeting and timer work in isolation
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 6. Implement `todoList.js` — task management widget
  - [ ] 6.1 Write `todoList.js` with exported `init()` and internal `addTask(text)`, `toggleTask(id)`, `editTask(id, newText)`, `deleteTask(id)`, `renderList()` functions
    - State: module-scoped array of `{ id, text, completed }` objects; IDs generated with `crypto.randomUUID()`
    - `addTask`: trim input; reject (show `<p class="validation-error">Task description cannot be empty.</p>`) if empty after trim; append task, call `save`, call `renderList`
    - `toggleTask`: flip `completed`, call `save`, call `renderList`; apply strikethrough styling to completed tasks
    - `editTask`: replace task text with inline editable field pre-filled with current text; on confirm, trim value, reject with "Task text cannot be empty." if empty; update text, call `save`, call `renderList`
    - `deleteTask`: filter out by `id`, call `save`, call `renderList`
    - `init`: call `load(TASKS_KEY, [])`, assign to state, call `renderList`
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5, 3.6, 3.7, 3.8, 3.9, 3.10_

  - [ ]* 6.2 Write unit tests for `todoList.js` in `js/todoList.test.js`
    - Edit mode pre-fills input with current task text (Requirement 3.5)
    - Delete removes the task from the list (Requirement 3.8)
    - Empty add input shows validation message (Requirement 3.3)
    - Empty edit value retains original text (Requirement 3.7)
    - _Requirements: 3.3, 3.5, 3.7, 3.8_

  - [ ]* 6.3 Write property tests for `todoList.js` in `js/todoList.test.js`
    - **Property 6: Adding a valid task grows the list by exactly one**
    - **Validates: Requirements 3.2**
    - **Property 7: Whitespace inputs are rejected and leave state unchanged (addTask + editTask)**
    - **Validates: Requirements 3.3, 3.7**
    - **Property 8: Toggle completion is an involution**
    - **Validates: Requirements 3.4**
    - **Property 9: Mutating operations keep localStorage in sync — task operations**
    - **Validates: Requirements 3.9**
    - **Property 10: localStorage round-trip restores full task state**
    - **Validates: Requirements 3.10**

- [ ] 7. Implement `quickLinks.js` — quick-links launcher widget
  - [ ] 7.1 Write `quickLinks.js` with exported `init()` and internal `addLink(label, url)`, `deleteLink(id)`, `renderLinks()` functions
    - State: module-scoped array of `{ id, label, url }` objects; IDs via `crypto.randomUUID()`
    - `addLink`: validate label non-empty (after trim) → "Label is required."; validate url non-empty → "URL is required."; validate url starts with `http://` or `https://` → "URL must start with http:// or https://."; append link, call `save`, call `renderLinks`
    - `deleteLink`: filter out by `id`, call `save`, call `renderLinks`
    - Each rendered link button calls `window.open(url, '_blank', 'noopener,noreferrer')`
    - `init`: call `load(LINKS_KEY, [])`, assign to state, call `renderLinks`
    - _Requirements: 4.1, 4.2, 4.3, 4.4, 4.5, 4.6, 4.7, 4.8_

  - [ ]* 7.2 Write unit tests for `quickLinks.js` in `js/quickLinks.test.js`
    - Link click calls `window.open` with correct URL and `_blank` target (Requirement 4.5)
    - Empty label shows "Label is required." (Requirement 4.3)
    - Empty URL shows "URL is required." (Requirement 4.3)
    - Invalid URL scheme shows format message (Requirement 4.4)
    - _Requirements: 4.3, 4.4, 4.5_

  - [ ]* 7.3 Write property tests for `quickLinks.js` in `js/quickLinks.test.js`
    - **Property 11: addLink rejects any input with an invalid label or URL**
    - **Validates: Requirements 4.3, 4.4**
    - **Property 9: Mutating operations keep localStorage in sync — link operations**
    - **Validates: Requirements 4.7**
    - **Property 10: localStorage round-trip restores full links state**
    - **Validates: Requirements 4.8**

- [ ] 8. Checkpoint — verify todoList and quickLinks modules pass all tests
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 9. Build `index.html` and `css/styles.css` — layout and markup
  - [ ] 9.1 Write `index.html` with the four widget containers (`#greeting-widget`, `#timer-widget`, `#todo-widget`, `#quick-links-widget`), a `<div id="storage-warning">` banner (hidden by default), and `<script type="module" src="js/app.js">` as the sole script tag
    - Include all required DOM elements for each widget's buttons, inputs, display nodes, and validation error placeholders as expected by the JS modules
    - _Requirements: 6.1, 6.3_

  - [ ] 9.2 Write `css/styles.css` with a responsive grid/flex layout
    - All four widgets visible and usable at viewport widths ≥ 320 px with no horizontal scrolling
    - Apply strikethrough style to completed tasks (`.completed` class or `[data-completed="true"]`)
    - Style the `#storage-warning` banner as a dismissible notice
    - _Requirements: 6.4_

- [ ] 10. Wire everything together in `app.js`
  - [ ] 10.1 Write `app.js`: import and call `initGreeting`, `initTimer`, `initTodoList`, `initQuickLinks` inside a `DOMContentLoaded` listener; listen for the `storage-unavailable` event and reveal the `#storage-warning` banner when fired
    - _Requirements: 5.3, 6.1_

  - [ ]* 10.2 Write an integration smoke test in `js/app.test.js`
    - Simulate a full page load with jsdom: verify all four widget containers are populated after `DOMContentLoaded`
    - Simulate `storage-unavailable` event and verify `#storage-warning` becomes visible
    - _Requirements: 5.3_

- [ ] 11. Final checkpoint — full test suite green
  - Ensure all tests pass (`npx vitest --run`), ask the user if questions arise.

---

## Notes

- Tasks marked with `*` are optional and can be skipped for a faster MVP.
- Each task references specific requirements for traceability.
- Pure helper functions (`getGreeting`, `formatTime`, `formatCountdown`) MUST be exported so property-based tests can invoke them directly without DOM setup.
- Vitest runs with `--environment jsdom`; `localStorage` and `window` are available in tests through jsdom's implementation.
- Run the test suite with `npx vitest --run` (single-pass); do NOT use watch mode in automated contexts.
- The app contains no network-fetched resources — all assets are local files, so the 2-second load budget (Requirement 6.5) is met by design.

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["1"] },
    { "id": 1, "tasks": ["2.1"] },
    { "id": 2, "tasks": ["2.2", "2.3", "3.1"] },
    { "id": 3, "tasks": ["3.2", "4.1"] },
    { "id": 4, "tasks": ["4.2", "4.3"] },
    { "id": 5, "tasks": ["5"] },
    { "id": 6, "tasks": ["6.1", "7.1"] },
    { "id": 7, "tasks": ["6.2", "6.3", "7.2", "7.3"] },
    { "id": 8, "tasks": ["8"] },
    { "id": 9, "tasks": ["9.1", "9.2"] },
    { "id": 10, "tasks": ["10.1"] },
    { "id": 11, "tasks": ["10.2"] },
    { "id": 12, "tasks": ["11"] }
  ]
}
```
