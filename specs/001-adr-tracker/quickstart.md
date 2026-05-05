# Quickstart: ADR Tracker

**Feature Branch**: `001-adr-tracker`  
**Phase**: 1 — Design & Contracts  
**Created**: 2026-05-05

## Prerequisites

- A modern desktop browser (Chrome 89+, Firefox 89+, Edge 89+, or Safari 15+).
- No Node.js, npm, or server required.

## Running the Application

1. Clone or download this repository.
2. Open `index.html` directly in your browser:
   - Double-click `index.html` in Finder / File Explorer, **or**
   - Drag `index.html` onto an open browser window.
3. The ADR Tracker loads. Your ADRs are saved automatically in the browser's localStorage.

> **Note for Firefox users**: ES module imports may be blocked under the `file://` protocol. If the page appears blank, either open it via a simple local server (`python3 -m http.server 8080`) or use Chrome/Edge.

## Running Tests

1. Open `tests/test.html` directly in Chrome or Edge.
2. The test runner executes all unit tests and prints pass/fail counts in the browser.

> Firefox `file://` note applies here too. For Firefox, serve the project folder locally.

## Project Layout

```
index.html               # Entry point — open this in a browser
css/
  styles.css             # Application styles
js/
  adr.js                 # ADR business logic (pure functions)
  storage.js             # localStorage adapter
  app.js                 # DOM wiring, rendering, view routing
tests/
  test.html              # In-browser test runner
  test-adr.js            # Unit tests for adr.js
  test-storage.js        # Unit tests for storage.js
specs/
  001-adr-tracker/       # Feature design artifacts (not part of the app)
```

## Using the App

### Create an ADR

1. Click **"New ADR"** on the main page.
2. Enter a **title** (required, max 200 characters).
3. Enter a **description** explaining the decision and its rationale (required, max 2000 characters).
4. Select an initial **status** (defaults to "Proposed").
5. Click **"Save ADR"**.
6. The new ADR appears at the top of the list.

### View an ADR

1. Click any ADR card on the main page.
2. The full title, status, and description are displayed.

### Change an ADR's Status

1. Open an ADR detail view by clicking it on the main page.
2. Use the **status selector** to choose a new status.
3. The change is saved immediately — no save button required.
4. Click **"← Back"** to return to the list. The updated status is reflected in the card.

## Data Persistence

ADRs are stored in your browser's `localStorage`. They persist across page reloads and new browser sessions. Clearing the browser's site data will erase all ADRs — there is no server-side backup in this version.

## Limitations (v1 Scope)

- ADR titles and descriptions cannot be edited after creation — only status can be changed.
- There is no delete or archive functionality.
- No search, filter, or sort controls (ADRs are always shown newest-first).
- No authentication — anyone with access to the browser can create or update ADRs.
- Data is stored per-browser; ADRs are not shared across devices or team members.
