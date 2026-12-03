# Design Document

## Overview

The Todo Life Dashboard is a single-page web application that provides four widgets in one browser tab: a time-aware greeting, a Pomodoro focus timer, a to-do list, and a quick-links launcher. The application runs entirely in the browser with no backend, no build step, and no runtime dependencies beyond the browser's own APIs. All data is persisted through the `localStorage` API.

The architecture follows a **module-per-widget** pattern implemented in vanilla JavaScript using ES module syntax (`<script type="module">`). Each widget owns its own state, renders its own DOM, and communicates with a shared `StorageService`. A thin `app.js` entry point bootstraps all modules on `DOMContentLoaded`.

---

## Architecture

```mermaid
graph TD
    HTML[index.html] --> APP[app.js — bootstrap]
    APP --> GW[greeting.js]
    APP --> TM[timer.js]
    APP --> TL[todoList.js]
    APP --> QL[quickLinks.js]
    GW --> DOM
    TM --> DOM
    TL --> DOM
    QL --> DOM
    TL --> SS[storage.js]
    QL --> SS
    SS --> LS[(localStorage)]
```

**Data flow:**
- On page load, `app.js` calls `init()` on each module.
- Each module queries the DOM for its own container element and renders into it.
- Write operations (add / edit / delete / toggle) update in-memory state, re-render the affected widget, then call `StorageService.save()`.
- On reload, each module calls `StorageService.load()` to restore persisted state before first render.

**No shared mutable state between modules.** Each module holds its own state object; modules do not read each other's state.

---

## Components and Interfaces

### File Structure

```
index.html
css/
  styles.css
js/
  app.js
  greeting.js
  timer.js
  todoList.js
  quickLinks.js
  storage.js
```

### app.js

```js
// Entry point — bootstraps all modules
import { init as initGreeting } from './greeting.js';
import { init as initTimer }    from './timer.js';
import { init as initTodoList } from './todoList.js';
import { init as initQuickLinks } from './quickLinks.js';

document.addEventListener('DOMContentLoaded', () => {
  initGreeting();
  initTimer();
  initTodoList();
  initQuickLinks();
});
```

### greeting.js

**Public interface:**
- `init()` — queries `#greeting-widget`, starts the clock tick.

**Responsibilities:**
- Reads `new Date()` on each tick.
- Derives greeting from local hour:
  - 05–11 → "Good Morning"
  - 12–17 → "Good Afternoon"
  - 18–04 → "Good Evening"
- Updates `#time-display` and `#date-display` DOM nodes.
- Schedules re-render via `setInterval(render, 60_000)` aligned to the next minute boundary using an initial `setTimeout`.

### timer.js

**Public interface:**
- `init()` — queries `#timer-widget`, renders initial state.

**Responsibilities:**
- Maintains `state = { remaining: 1500, running: false }`.
- `start()` — sets `running = true`, launches `setInterval` with 1-second ticks.
- `stop()` — clears the interval, sets `running = false`, retains `remaining`.
- `reset()` — clears the interval, resets `remaining` to 1500, sets `running = false`.
- On each tick, decrements `remaining`; when it reaches 0, calls `stop()` and fires `alert()` / `Notification` to signal session end.
- Controls disable logic: Start disabled while `running === true`; Stop disabled while `running === false`.

### todoList.js

**Public interface:**
- `init()` — queries `#todo-widget`, loads from storage, renders.

**State shape:**
```js
// Array of task objects held in module scope
[
  { id: string,  text: string, completed: boolean }
]
```

**Responsibilities:**
- `addTask(text)` — validates non-empty (after trim), appends new task object, saves, renders.
- `toggleTask(id)` — flips `completed`, saves, renders.
- `editTask(id, newText)` — validates non-empty (after trim), updates `text`, saves, renders.
- `deleteTask(id)` — removes by `id`, saves, renders.
- `renderList()` — full DOM replacement of `#todo-list` element from current state array.

Task IDs are generated with `crypto.randomUUID()` (supported in all target browsers without flags since 2021).

### quickLinks.js

**Public interface:**
- `init()` — queries `#quick-links-widget`, loads from storage, renders.

**State shape:**
```js
// Array of link objects held in module scope
[
  { id: string, label: string, url: string }
]
```

**Responsibilities:**
- `addLink(label, url)` — validates label non-empty, URL non-empty, URL begins with `http://` or `https://`; appends new link, saves, renders.
- `deleteLink(id)` — removes by `id`, saves, renders.
- `renderLinks()` — full DOM replacement of `#links-panel` from current state.
- Each rendered link button opens `url` via `window.open(url, '_blank', 'noopener,noreferrer')`.

### storage.js

**Public interface:**
```js
export function save(key, data) { ... }
export function load(key, fallback = []) { ... }
```

**Constants (exported):**
```js
export const TASKS_KEY = 'todo_life_tasks';
export const LINKS_KEY = 'todo_life_links';
```

**Responsibilities:**
- `save(key, data)` — serializes `data` to JSON and writes to `localStorage[key]`. Wraps in try/catch; on failure, sets a module-level `storageAvailable = false` flag and dispatches a custom `storage-unavailable` DOM event.
- `load(key, fallback)` — reads and parses `localStorage[key]`. Returns `fallback` on parse error or if the key is absent.
- On module initialization, probes `localStorage` availability with a write/delete test; if unavailable, dispatches `storage-unavailable` immediately so `app.js` can render the warning banner.

---

## Data Models

### Task

| Field       | Type    | Description                              | Constraints                    |
|-------------|---------|------------------------------------------|--------------------------------|
| `id`        | string  | UUID generated at creation               | Non-empty, unique within array |
| `text`      | string  | Human-readable task description          | Non-empty after trim           |
| `completed` | boolean | Whether the task has been marked done    | —                              |

**localStorage representation:**
```json
[
  { "id": "uuid-v4", "text": "Write the design doc", "completed": false }
]
```
Stored under key `todo_life_tasks`.

### Link

| Field   | Type   | Description                   | Constraints                                |
|---------|--------|-------------------------------|--------------------------------------------|
| `id`    | string | UUID generated at creation    | Non-empty, unique within array             |
| `label` | string | Display label for the button  | Non-empty after trim                       |
| `url`   | string | Destination URL               | Non-empty, starts with `http://` or `https://` |

**localStorage representation:**
```json
[
  { "id": "uuid-v4", "label": "GitHub", "url": "https://github.com" }
]
```
Stored under key `todo_life_links`.

### Timer State (in-memory only — not persisted)

| Field       | Type    | Description                          |
|-------------|---------|--------------------------------------|
| `remaining` | number  | Seconds left in the current session  |
| `running`   | boolean | Whether the interval is active       |

---


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Greeting maps every valid hour to exactly one greeting

*For any* integer hour in [0, 23], `getGreeting(hour)` SHALL return exactly one of "Good Morning", "Good Afternoon", or "Good Evening", and the returned value SHALL match the range the hour falls in (05–11 → Morning, 12–17 → Afternoon, 18–04 → Evening).

**Validates: Requirements 1.3, 1.4, 1.5**

### Property 2: Time formatting produces valid HH:MM strings

*For any* `Date` object, `formatTime(date)` SHALL return a string that matches the pattern `\d{2}:\d{2}` where the two-digit hour equals `date.getHours()` and the two-digit minute equals `date.getMinutes()`, with zero-padding applied to single-digit values.

**Validates: Requirements 1.1**

### Property 3: Timer display formatting is correct for all valid remaining values

*For any* integer `seconds` in [0, 1500], `formatCountdown(seconds)` SHALL return a string in `MM:SS` format where `MM = Math.floor(seconds / 60)` zero-padded to two digits and `SS = seconds % 60` zero-padded to two digits.

**Validates: Requirements 2.3**

### Property 4: Stop preserves remaining time for any elapsed duration

*For any* elapsed tick count T in [1, 1499], after starting the timer and advancing T seconds then calling `stop()`, the timer state SHALL satisfy `remaining === 1500 - T` and `running === false`.

**Validates: Requirements 2.4**

### Property 5: Reset restores initial state from any timer state

*For any* timer state (any value of `remaining` in [0, 1500] and any value of `running`), calling `reset()` SHALL produce `remaining === 1500` and `running === false`.

**Validates: Requirements 2.5**

### Property 6: Adding a valid task grows the list by exactly one

*For any* non-empty string `text` (after trimming) and any existing task array, calling `addTask(text)` SHALL increase the task array length by exactly 1, and the new task SHALL have `text` equal to the trimmed input and `completed` equal to `false`.

**Validates: Requirements 3.2**

### Property 7: Whitespace inputs are rejected and leave state unchanged

*For any* string composed entirely of whitespace characters, calling `addTask(text)` or `editTask(id, text)` SHALL leave the task array completely unchanged.

**Validates: Requirements 3.3, 3.7**

### Property 8: Toggle completion is an involution (double-toggle round trip)

*For any* task with any `completed` state, calling `toggleTask(id)` twice in succession SHALL return `completed` to its original value and the rest of the task object (id, text) SHALL remain unchanged.

**Validates: Requirements 3.4**

### Property 9: Mutating operations keep localStorage in sync with in-memory state

*For any* task array and any single mutating operation (add, edit, toggle, delete), after the operation completes, `JSON.parse(localStorage.getItem('todo_life_tasks'))` SHALL deep-equal the resulting in-memory task array.

*For any* links array and any single mutating operation (add, delete), after the operation completes, `JSON.parse(localStorage.getItem('todo_life_links'))` SHALL deep-equal the resulting in-memory links array.

**Validates: Requirements 3.9, 4.7**

### Property 10: LocalStorage round-trip restores full state

*For any* array of valid task objects stored under `todo_life_tasks` in `localStorage`, calling `todoList.init()` SHALL produce an in-memory state that deep-equals the stored array.

*For any* array of valid link objects stored under `todo_life_links` in `localStorage`, calling `quickLinks.init()` SHALL produce an in-memory state that deep-equals the stored array.

**Validates: Requirements 3.10, 4.8**

### Property 11: addLink rejects any input with an invalid label or URL

*For any* `(label, url)` pair where `label.trim() === ''`, or `url.trim() === ''`, or `url` does not begin with `http://` or `https://`, calling `addLink(label, url)` SHALL leave the links array completely unchanged.

**Validates: Requirements 4.3, 4.4**

---

## Error Handling

### LocalStorage unavailability

`storage.js` probes `localStorage` availability at module load time by attempting a write/delete test inside a `try/catch`. If the probe fails, it sets `storageAvailable = false` and dispatches the custom DOM event `storage-unavailable`. `app.js` listens for this event and renders a persistent warning banner at the top of the page ("Data persistence is unavailable in this browser session. Your changes will not be saved.").

Subsequent calls to `save()` are silently skipped when `storageAvailable === false`. Calls to `load()` return the `fallback` argument, so all widgets initialize with empty state rather than crashing.

### Input validation errors

Each module handles validation inline and surfaces errors via a small `<p class="validation-error">` element adjacent to the relevant input. The error message is cleared on the next successful submission or when the input changes. No global error bus is used.

| Trigger | Message |
|---|---|
| Add task with empty input | "Task description cannot be empty." |
| Edit task with empty value | "Task text cannot be empty." |
| Add link with empty label | "Label is required." |
| Add link with empty URL | "URL is required." |
| Add link with invalid URL scheme | "URL must start with http:// or https://." |

### Timer edge cases

- If `reset()` is called while the timer is running, the in-flight `setInterval` is cleared before state is reset, preventing ghost ticks.
- The countdown tick callback checks `remaining > 0` before decrementing to avoid underflow.

### JSON parse errors in LocalStorage

If `localStorage` contains a corrupted value under a known key, `load()` catches the `JSON.parse` exception and returns the `fallback` value (empty array), allowing the app to start cleanly.

---

## Testing Strategy

### Framework and tooling

The application uses no build tools, so testing also avoids a build step. Tests run with **Vitest** (zero-config, ESM-native, browser-compatible) using `--run` for single-pass CI execution. Property-based tests use **fast-check** as the PBT library.

```
npm init -y
npm install --save-dev vitest fast-check
```

Tests live alongside source files:

```
js/
  greeting.test.js
  timer.test.js
  todoList.test.js
  quickLinks.test.js
  storage.test.js
```

### Unit tests (example-based)

Unit tests cover specific examples, error paths, and UI state transitions that are not naturally expressed as properties:

- Timer initializes to 1500 seconds (Requirement 2.1)
- Start sets `running = true` (Requirement 2.2)
- Countdown reaching 0 stops the timer and triggers notification (Requirement 2.6)
- Start button disabled while running; Stop button disabled while paused (Requirements 2.7, 2.8)
- Edit mode pre-fills input with current task text (Requirement 3.5)
- Delete removes the task (Requirement 3.8)
- Link click calls `window.open` with correct arguments (Requirement 4.5)
- Consistent storage keys used for writes (Requirements 5.1, 5.2)
- LocalStorage unavailable → empty state + warning banner (Requirement 5.3)

### Property-based tests

Each property from the Correctness Properties section is implemented as a single property-based test using **fast-check**, configured to run a minimum of **100 iterations** per property.

Each test is tagged with a comment in the following format:

```js
// Feature: todo-life-dashboard, Property N: <property_text>
```

| Test file | Properties covered |
|---|---|
| `greeting.test.js` | Property 1, Property 2 |
| `timer.test.js` | Property 3, Property 4, Property 5 |
| `todoList.test.js` | Property 6, Property 7 (addTask), Property 8, Property 9 (tasks), Property 10 (tasks) |
| `quickLinks.test.js` | Property 7 (editTask), Property 9 (links), Property 10 (links), Property 11 |

### Integration and manual tests

- **Browser compatibility matrix**: manually verify in Chrome, Firefox, and Edge (Requirement 6.2).
- **Responsive layout**: manually verify at viewport widths 320px, 768px, 1200px (Requirement 6.4).
- **Load time**: verify via browser DevTools Network panel that all assets load within 2 seconds on a standard connection (Requirement 6.5).
- **LocalStorage persistence**: manual smoke test — add tasks and links, close and reopen the tab, verify data is restored (Requirements 3.10, 4.8).

### Running tests

```bash
# Single-pass (CI / local verification)
npx vitest --run

# Watch mode (development only — run manually in terminal)
npx vitest
```
