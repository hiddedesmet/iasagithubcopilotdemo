# Research: ADR Tracker

**Feature Branch**: `001-adr-tracker`  
**Phase**: 0 — Outline & Research  
**Created**: 2026-05-05

All NEEDS CLARIFICATION items from the Technical Context were resolved here before Phase 1 design began.

---

## Decision 1: Data Persistence Strategy

**Question**: The user input says "local JSON file as the data store". In a static HTML app opened via `file://` without a server, the browser cannot write to arbitrary local files via standard Web APIs. What is the correct interpretation?

**Decision**: Use `localStorage` (browser-native key-value store) as the persistence layer, serializing the ADR collection as a JSON string. This is the idiomatic and universally supported approach for a no-server, no-build, open-in-browser web app.

**Rationale**:
- `localStorage` data persists across browser sessions (satisfies FR-014).
- No server required; works under the `file://` protocol.
- Data is stored and retrieved as JSON strings — functionally equivalent to "local JSON file" from the application's perspective.
- The File System Access API can write to real files but has uneven browser support (not available in Firefox as of 2026), requires user gesture for each file pick, and adds unnecessary complexity for a small team tool.
- A pre-seeded `data/initial.json` (read-only) is not a viable write store under `file://` because Fetch API is blocked on `file://` origins in most browsers.

**Alternatives considered**:
- **File System Access API (showSaveFilePicker)**: Rejected — Firefox unsupported, UX friction (user must pick file on every save), not suitable for automatic persistence.
- **IndexedDB**: Rejected — Overcomplicated API for the small data volume (tens to low hundreds of ADRs); no benefit over localStorage at this scale.
- **In-memory only (no persistence)**: Rejected — Violates FR-014 (persist across sessions).

---

## Decision 2: In-Browser Testing Approach

**Question**: The constitution mandates 80% line coverage and automated tests (Principle III). No build step and no npm means no Jest/Vitest. What testing approach satisfies the gate?

**Decision**: Use a dedicated `tests/test.html` file with a hand-rolled, zero-dependency in-browser test runner. Business logic modules (`storage.js`, `adr.js`) are imported as ES modules. Tests run by opening `tests/test.html` in a browser; pass/fail counts are shown inline.

**Rationale**:
- Requires no npm, no Node, no build step.
- ES module `import` works on `file://` in Chrome and Edge (with `--allow-file-access-from-files` or by serving from localhost for Firefox); for the demo this is acceptable.
- Covers unit tests for storage adapter and ADR logic (the testable business logic units).
- UI rendering logic in `app.js` is tested via acceptance scenario walkthroughs documented in `quickstart.md`.

**Alternatives considered**:
- **Jest/Vitest via CDN**: Rejected — requires a module bundler or complex CDN shim; violates no-external-dependencies constraint.
- **No tests**: Rejected — violates Constitution Principle III (mandatory test coverage).

---

## Decision 3: XSS Prevention Strategy

**Question**: Users enter free-text titles and descriptions that are rendered into the DOM. How is XSS prevented without a sanitization library?

**Decision**: All user-provided strings are inserted into the DOM exclusively via `textContent` (never `innerHTML`). Where HTML structure is needed around dynamic content (e.g., list items), a template element is cloned and its text nodes are set via `textContent`.

**Rationale**:
- `textContent` assignment is inherently XSS-safe — the browser treats the value as a text node, never as markup.
- No external sanitizer library needed, respecting the no-dependencies constraint.
- Eliminates the entire class of stored XSS vulnerabilities that would arise from `innerHTML` interpolation.

**Alternatives considered**:
- **DOMPurify via CDN**: Rejected — external dependency; overkill given the `textContent`-only approach.
- **Template literals in `innerHTML`**: Rejected — introduces XSS risk; any user string in an interpolated innerHTML is dangerous.

---

## Decision 4: CSS Approach

**Question**: Should styles be inline in `index.html`, in a separate `css/styles.css`, or via a CDN framework (e.g., Tailwind Play CDN)?

**Decision**: Styles are placed in a separate `css/styles.css` file, linked from `index.html`. No CDN framework. Hand-written minimal CSS only.

**Rationale**:
- Keeps `index.html` focused on structure; styles in a dedicated file improve maintainability.
- Satisfies the no-external-dependencies constraint (no CDN).
- A small internal CSS file is fully sufficient for a simple CRUD tracker UI.

**Alternatives considered**:
- **Inline `<style>` in index.html**: Acceptable but harder to maintain as the stylesheet grows.
- **Tailwind via Play CDN**: Rejected — external dependency (CDN fetch); violates constraints; blocked under `file://` offline.

---

## Decision 5: JavaScript Module Structure

**Question**: Should the app be a single monolithic `<script>` in `index.html` or split into ES modules?

**Decision**: Split into three ES modules loaded via `<script type="module">`:
- `js/storage.js` — localStorage adapter (serialize/deserialize ADR list)
- `js/adr.js` — ADR creation, validation, and status-update logic (pure functions)
- `js/app.js` — DOM event wiring, rendering, navigation between list and detail views

**Rationale**:
- Testability: `storage.js` and `adr.js` can be imported and unit-tested in `tests/test.html` without touching the DOM.
- Separation of concerns: storage, business logic, and UI are clearly bounded.
- ES modules work natively in all modern browsers without a build step.
- Three small files are well within the 400-line guidance per file.

**Alternatives considered**:
- **Single script tag in index.html**: Simpler but untestable in isolation; violates separation of concerns and makes 80% coverage impractical.
- **AMD/RequireJS**: Rejected — legacy approach; ES modules are the standard.

---

## Decision 6: Unique ID Generation for ADRs

**Question**: How are ADR records uniquely identified without a database sequence?

**Decision**: Use `crypto.randomUUID()` (Web Crypto API, available in all modern browsers, no import needed).

**Rationale**:
- Zero dependencies.
- Collision probability is negligible (UUID v4).
- Available natively in all target browsers.

**Alternatives considered**:
- **Date.now() as ID**: Rejected — not collision-safe if two ADRs are created in rapid succession.
- **Sequential counter in localStorage**: Rejected — adds state management complexity for minimal benefit.

---

## Summary of Resolved NEEDS CLARIFICATION Items

| Item | Resolution |
|---|---|
| Data store implementation under `file://` | localStorage with JSON serialization |
| Test framework without npm/build | In-browser test.html with ES module imports |
| XSS prevention without a library | `textContent`-only DOM insertion |
| CSS approach | Separate `css/styles.css`, no CDN |
| JS module strategy | Three ES modules (`storage.js`, `adr.js`, `app.js`) |
| Unique ID generation | `crypto.randomUUID()` |
