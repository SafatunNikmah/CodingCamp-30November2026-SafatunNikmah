# Requirements Document

## Introduction

The Todo Life Dashboard is a single-page web application that serves as a personal productivity hub. It runs entirely in the browser with no backend server, using HTML, CSS, and Vanilla JavaScript. All user data persists via the browser's Local Storage API. The dashboard provides four core features: a time-aware greeting, a Pomodoro-style focus timer, a to-do list, and a quick-links launcher. The app must work in modern browsers (Chrome, Firefox, Edge) and can be used as a standalone web page or packaged as a browser extension.

## Glossary

- **Dashboard**: The single-page application that hosts all four feature widgets.
- **Greeting_Widget**: The UI component that displays the current time, date, and a time-of-day greeting message.
- **Timer**: The Pomodoro-style focus countdown timer component.
- **Todo_List**: The UI component that manages the user's task entries.
- **Task**: A single to-do item with a text description and a completion state.
- **Quick_Links**: The UI component that stores and displays user-defined website shortcuts.
- **Link**: A single quick-link entry consisting of a label and a URL.
- **Local_Storage**: The browser's `localStorage` API used to persist all user data client-side.
- **Session**: A single uninterrupted countdown period initiated by starting the Timer.

---

## Requirements

### Requirement 1: Time and Date Greeting

**User Story:** As a user, I want to see the current time, date, and a contextual greeting when I open the dashboard, so that I have immediate temporal context without leaving the page.

#### Acceptance Criteria

1. THE Greeting_Widget SHALL display the current time in HH:MM format, updated every minute.
2. THE Greeting_Widget SHALL display the current date in a human-readable format (e.g., Monday, 30 November 2026).
3. WHEN the local hour is between 05:00 and 11:59, THE Greeting_Widget SHALL display the greeting "Good Morning".
4. WHEN the local hour is between 12:00 and 17:59, THE Greeting_Widget SHALL display the greeting "Good Afternoon".
5. WHEN the local hour is between 18:00 and 04:59, THE Greeting_Widget SHALL display the greeting "Good Evening".

---

### Requirement 2: Focus Timer

**User Story:** As a user, I want a 25-minute countdown timer with Start, Stop, and Reset controls, so that I can structure focused work sessions using the Pomodoro technique.

#### Acceptance Criteria

1. THE Timer SHALL initialize with a countdown value of 25 minutes (1500 seconds) when the Dashboard first loads.
2. WHEN the user activates the Start control, THE Timer SHALL begin counting down in one-second intervals.
3. WHILE the Timer is counting down, THE Timer SHALL display the remaining time in MM:SS format.
4. WHEN the user activates the Stop control, THE Timer SHALL pause the countdown and retain the current remaining time.
5. WHEN the user activates the Reset control, THE Timer SHALL stop any active countdown and restore the display to 25:00.
6. WHEN the countdown reaches 00:00, THE Timer SHALL stop automatically and notify the user that the session has ended.
7. WHILE the Timer is counting down, THE Timer SHALL disable the Start control to prevent duplicate sessions.
8. WHILE the Timer is paused or reset, THE Timer SHALL disable the Stop control.

---

### Requirement 3: To-Do List

**User Story:** As a user, I want to add, edit, complete, and delete tasks that persist across browser sessions, so that I can track my work without losing data on page reload.

#### Acceptance Criteria

1. THE Todo_List SHALL provide an input field and an Add control that creates a new Task when submitted.
2. WHEN the user submits the Add control with a non-empty input, THE Todo_List SHALL append the new Task to the list and clear the input field.
3. IF the user submits the Add control with an empty input, THEN THE Todo_List SHALL reject the submission and display an inline validation message.
4. WHEN the user activates the complete control on a Task, THE Todo_List SHALL toggle the Task's completion state and apply a visual distinction (e.g., strikethrough) to completed Tasks.
5. WHEN the user activates the edit control on a Task, THE Todo_List SHALL replace the Task's display text with an editable field pre-filled with the current text.
6. WHEN the user confirms an edit with a non-empty value, THE Todo_List SHALL update the Task text and return to display mode.
7. IF the user confirms an edit with an empty value, THEN THE Todo_List SHALL reject the edit and retain the original Task text.
8. WHEN the user activates the delete control on a Task, THE Todo_List SHALL remove the Task from the list permanently.
9. WHEN any Task is added, edited, completed, or deleted, THE Todo_List SHALL write the updated task array to Local_Storage.
10. WHEN the Dashboard loads, THE Todo_List SHALL read the task array from Local_Storage and render all previously saved Tasks.

---

### Requirement 4: Quick Links

**User Story:** As a user, I want to save favorite website URLs as labeled buttons that persist across sessions, so that I can open frequently visited sites with a single click.

#### Acceptance Criteria

1. THE Quick_Links component SHALL provide input fields for a label and a URL, and an Add control to create a new Link.
2. WHEN the user submits the Add control with both a non-empty label and a valid URL, THE Quick_Links component SHALL add the new Link as a clickable button in the links panel.
3. IF the user submits the Add control with an empty label or an empty URL, THEN THE Quick_Links component SHALL reject the submission and display an inline validation message identifying the missing field.
4. IF the user submits the Add control with a value in the URL field that does not begin with "http://" or "https://", THEN THE Quick_Links component SHALL reject the submission and display an inline validation message stating the URL format requirement.
5. WHEN the user clicks a Link button, THE Quick_Links component SHALL open the associated URL in a new browser tab.
6. WHEN the user activates the delete control on a Link, THE Quick_Links component SHALL remove the Link from the panel permanently.
7. WHEN any Link is added or deleted, THE Quick_Links component SHALL write the updated links array to Local_Storage.
8. WHEN the Dashboard loads, THE Quick_Links component SHALL read the links array from Local_Storage and render all previously saved Links.

---

### Requirement 5: Data Persistence and Storage

**User Story:** As a user, I want all my tasks and quick links to survive page reloads and browser restarts, so that I never lose my data unexpectedly.

#### Acceptance Criteria

1. THE Dashboard SHALL store the task array under a consistent, dedicated key in Local_Storage (e.g., `todo_life_tasks`).
2. THE Dashboard SHALL store the links array under a consistent, dedicated key in Local_Storage (e.g., `todo_life_links`).
3. IF Local_Storage is unavailable or read access fails, THEN THE Dashboard SHALL render with empty task and link arrays and display a warning message indicating that data persistence is unavailable.
4. THE Dashboard SHALL write to Local_Storage synchronously after every user action that modifies tasks or links, so that no confirmed change is lost.

---

### Requirement 6: Layout, File Structure, and Browser Compatibility

**User Story:** As a developer and user, I want the application to follow a clean file structure and work reliably across modern browsers, so that the codebase is maintainable and the app is accessible everywhere.

#### Acceptance Criteria

1. THE Dashboard SHALL be implemented in exactly one HTML file, one CSS file located inside a `css/` directory, and one JavaScript file located inside a `js/` directory.
2. THE Dashboard SHALL function correctly in the latest stable versions of Chrome, Firefox, and Edge without requiring any build step, package manager, or server.
3. THE Dashboard SHALL use only browser-native APIs; THE Dashboard SHALL NOT depend on any external JavaScript framework, library, or CSS framework loaded at runtime.
4. WHILE rendered on a viewport width of 320px or greater, THE Dashboard SHALL present all four widgets in a readable and usable layout without horizontal scrolling.
5. THE Dashboard SHALL load and display all four widgets within 2 seconds on a standard broadband connection, as the app contains no network-fetched resources beyond the initial page load.
