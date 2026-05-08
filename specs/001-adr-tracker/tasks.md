# Tasks: ADR Tracker

**Input**: Design documents from `/specs/001-adr-tracker/`
**Prerequisites**: plan.md ✅ spec.md ✅ research.md ✅ data-model.md ✅ contracts/module-contracts.md ✅ quickstart.md ✅

## Format: `[ID] [P?] [Story?] Description`

- **[P]**: Can run in parallel (different files, no dependencies on incomplete tasks)
- **[Story]**: Which user story this task belongs to (US1, US2, US3, US4)
- Exact file paths included in all task descriptions

---

## Phase 1: Setup (Project Structure)

**Purpose**: Create project directory structure and scaffold all entry-point files so subsequent phases have files to write into.

- [ ] T001 Create project directory structure at repo root: css/, js/, tests/
- [ ] T002 [P] Scaffold index.html — HTML5 shell with three hidden section elements (id="view-list", id="view-detail", id="view-create"), module script tag importing js/app.js at index.html
- [ ] T003 [P] Create css/styles.css — CSS reset, base typography, body layout, and section-visibility utility class (.hidden { display: none }) at css/styles.css

**Checkpoint**: Open index.html in browser — blank page loads without console errors, three sections present in DOM

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Implement the two pure JS modules and their tests. These are shared by all four user stories and must be complete and verified before any UI work begins.

**⚠️ CRITICAL**: No user story implementation can begin until this phase is complete and tests pass.

- [ ] T004 Implement js/adr.js — export createAdr(title, description, status?), setAdrStatus(adr, newStatus), validateAdr(fields); enforce validation rules VR-001 through VR-005; use crypto.randomUUID() for id; insert textContent-safe plain objects only; never mutate inputs at js/adr.js
- [ ] T005 [P] Implement js/storage.js — export loadAdrs(), saveAdrs(records), addAdr(record), updateAdrStatus(id, newStatus); use localStorage key "adr-tracker-records"; wrap JSON.parse in try/catch returning [] on failure; sort by createdAt descending in loadAdrs() at js/storage.js
- [ ] T006 [P] Write tests/test-adr.js — unit tests for createAdr() (valid input, missing title, missing description, whitespace-only fields, all three status values, default status), setAdrStatus() (valid transitions, invalid status throws, same-status no-op returns new object), validateAdr() at tests/test-adr.js
- [ ] T007 [P] Write tests/test-storage.js — unit tests for loadAdrs() (absent key returns [], corrupted JSON returns [], sorts newest first), addAdr() (appends and persists), updateAdrStatus() (updates correct record, unknown id is no-op); use in-memory localStorage mock (replace localStorage.getItem/setItem with closured Map) at tests/test-storage.js
- [ ] T008 Implement tests/test.html — zero-dependency in-browser test runner; dynamically imports test-adr.js and test-storage.js as ES modules; renders pass/fail counts and failure details to the page; no external dependencies at tests/test.html
- [ ] T009 Scaffold js/app.js — ES module imports of adr.js and storage.js; currentView state variable; showView(viewId) function that hides all sections and shows the target one; DOMContentLoaded entry point at js/app.js

**Checkpoint**: Open tests/test.html in Chrome/Edge — all adr.js and storage.js unit tests pass with 0 failures

---

## Phase 3: User Story 1 — Create a New ADR (Priority: P1) 🎯 MVP

**Goal**: Users can fill in a create form with title, status, and description, submit it, and immediately see the new ADR in the main list.

**Independent Test**: Open index.html, click "New ADR", fill in a valid title and description, submit — the ADR appears at the top of the list. Then attempt to submit with an empty title — validation error appears, no ADR is created.

### Implementation for User Story 1

- [ ] T010 [US1] Add create-form HTML inside #view-create in index.html — title input (maxlength="200"), description textarea (maxlength="2000"), status select with Proposed/Accepted/Deprecated options (default Proposed), submit button "Save ADR", error-message container div at index.html
- [ ] T011 [US1] Implement showCreateForm() in js/app.js — resets form fields, clears error messages, calls showView('view-create') at js/app.js
- [ ] T012 [US1] Implement handleCreateFormSubmit(event) in js/app.js — reads form values, calls createAdr(), on validation error displays messages in error container using textContent (never innerHTML), on success calls addAdr() then renderListView() at js/app.js
- [ ] T013 [US1] Wire "New ADR" button click to showCreateForm() and form submit event to handleCreateFormSubmit() in DOMContentLoaded block in js/app.js
- [ ] T014 [US1] Style create form in css/styles.css — form layout, label/input pairs, textarea size, select appearance, submit button, error message styling (red text)

**Checkpoint**: User Story 1 fully functional — create ADRs with valid data, see validation errors for empty/whitespace-only fields, new ADR appears in list immediately

---

## Phase 4: User Story 2 — View All ADRs on the Main Page (Priority: P1)

**Goal**: The main page lists all ADRs with title and status visible; shows an empty-state prompt when no ADRs exist; ADRs appear in reverse-chronological order.

**Independent Test**: Open index.html after creating 3 ADRs — all 3 appear in newest-first order with title and status visible. Clear localStorage and reload — empty-state message appears.

### Implementation for User Story 2

- [ ] T015 [US2] Add list view HTML inside #view-list in index.html — page header with "ADR Tracker" title and "New ADR" button, empty-state div (id="empty-state") with call-to-action text, ADR cards container (id="adr-list") at index.html
- [ ] T016 [US2] Implement renderListView() in js/app.js — calls loadAdrs(), toggles #empty-state visibility, clears #adr-list, creates one card element per ADR via cloneNode or createElement (never innerHTML), sets title and status text via textContent, calls showView('view-list') at js/app.js
- [ ] T017 [US2] Call renderListView() in the DOMContentLoaded entry point as the initial view in js/app.js
- [ ] T018 [US2] Style ADR card list in css/styles.css — card container, card border/padding/hover, title text size, status badge (pill shape), reverse-chronological visual flow, empty-state message centered with muted color

**Checkpoint**: User Story 2 fully functional — list shows all ADRs newest-first, empty state appears when no ADRs exist

---

## Phase 5: User Story 3 — View ADR Details (Priority: P2)

**Goal**: Clicking an ADR in the list navigates to a detail view showing full title, status, and complete description. A back button returns to the list.

**Independent Test**: Click any ADR card — detail view appears with complete title, status, and description text. Click "← Back" — list view returns intact.

### Implementation for User Story 3

- [ ] T019 [US3] Add detail view HTML inside #view-detail in index.html — back button "← Back", h1 for title (id="detail-title"), status display span (id="detail-status"), description paragraph (id="detail-description") at index.html
- [ ] T020 [US3] Implement renderDetailView(id) in js/app.js — calls loadAdrs(), finds record by id, sets #detail-title, #detail-status, #detail-description via textContent, calls showView('view-detail') at js/app.js
- [ ] T021 [US3] Wire ADR card click handlers inside renderListView() in js/app.js — each card gets a click listener calling renderDetailView(adr.id); use data-id attribute on the card element
- [ ] T022 [US3] Wire back button click to renderListView() in DOMContentLoaded in js/app.js
- [ ] T023 [US3] Style detail view in css/styles.css — back button as link-style, title prominence, status badge, description block with readable line-height and max-width

**Checkpoint**: User Story 3 fully functional — clicking any ADR card shows full detail, back button returns to list, all text rendered via textContent (XSS-safe)

---

## Phase 6: User Story 4 — Change ADR Status (Priority: P2)

**Goal**: From the detail view, users can change the status via a dropdown; the change is persisted immediately without a page refresh; the updated status is visible in the list when navigating back.

**Independent Test**: Open an ADR detail view, change status from "Proposed" to "Accepted" — status display updates immediately. Click back, then re-open the same ADR — status is still "Accepted". Reload browser — status persists.

### Implementation for User Story 4

- [ ] T024 [US4] Add status selector select element to #view-detail in index.html — id="detail-status-select", options Proposed/Accepted/Deprecated, placed below the status display at index.html
- [ ] T025 [US4] Implement populateStatusSelector(currentStatus) in js/app.js — sets #detail-status-select value to currentStatus; called inside renderDetailView() after rendering fields at js/app.js
- [ ] T026 [US4] Implement handleStatusChange(id, event) in js/app.js — reads event.target.value, calls updateAdrStatus(id, newStatus), calls renderDetailView(id) to refresh displayed status at js/app.js
- [ ] T027 [US4] Wire #detail-status-select change event to handleStatusChange(currentAdrId, event) in DOMContentLoaded in js/app.js; track currentAdrId in module-level variable set inside renderDetailView() at js/app.js
- [ ] T028 [US4] Style status selector in css/styles.css — inline with status label, consistent with card status badge styling

**Checkpoint**: User Story 4 fully functional — status changes persist immediately, reflected in both detail view and list view on back navigation, confirmed after browser reload

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Hardening, visual polish, and final verification across all user stories.

- [ ] T029 [P] Apply status color coding to all status badges in css/styles.css — Proposed: blue (#2563eb), Accepted: green (#16a34a), Deprecated: gray (#6b7280); update both list card badges and detail view status display
- [ ] T030 [P] Audit js/app.js for any innerHTML usage — confirm all user-provided strings (title, description, status) are inserted exclusively via textContent; fix any violations
- [ ] T031 [P] Validate localStorage graceful degradation in js/storage.js — confirm loadAdrs() returns [] when key is absent or JSON is corrupted; confirm no uncaught exceptions bubble to app.js
- [ ] T032 Run all quickstart.md acceptance scenarios end-to-end in Chrome — create ADR, view list, click through to detail, change status, reload and verify persistence; confirm no console errors

**Checkpoint**: All acceptance scenarios pass; no console errors; XSS audit clean; status colors applied consistently

---

## Phase 8: Test Fixes

**Purpose**: Fix any failing unit tests in tests/test.html so that all tests pass with 0 failures.

- [ ] T033 Open tests/test.html logic, identify all failing tests, read the corresponding source files (js/adr.js, js/storage.js), and fix the failures — either by correcting the implementation to match the spec or by correcting incorrect test expectations; confirm all tests pass with 0 failures

**Checkpoint**: Open tests/test.html in browser — all tests pass, 0 failures

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies — start immediately
- **Foundational (Phase 2)**: Depends on Phase 1 complete — **BLOCKS all user stories**
- **US1 (Phase 3)**: Depends on Phase 2 complete — can start immediately after
- **US2 (Phase 4)**: Depends on Phase 2 complete — can start in parallel with US1 if staffed
- **US3 (Phase 5)**: Depends on Phase 2 complete and US2 (renderListView must exist for click wiring)
- **US4 (Phase 6)**: Depends on Phase 5 complete (detail view must exist)
- **Polish (Phase 7)**: Depends on all user story phases complete

### User Story Dependencies

- **US1 (P1)**: Independent after Phase 2 — create form, adr.js, storage.js
- **US2 (P1)**: Independent after Phase 2 — list rendering, storage.js
- **US3 (P2)**: Soft dependency on US2 (list must exist to click through); renderDetailView() itself is independent
- **US4 (P2)**: Hard dependency on US3 (detail view must exist)

### Within Each Phase

- In Phase 2: T004 (adr.js) then T006 (test-adr.js) → T008 (test runner) and T009 (app.js) can start after T004+T005 complete
- In Phase 3: T010 (HTML) → T011, T012 (js) → T013 (wire) → T014 (CSS) — implement in order
- In Phases 4–6: HTML additions [P] can overlap; js logic sequential within story

---

## Parallel Opportunities

### Phase 2 Parallel Execution

```
T004 Implement js/adr.js
T005 Implement js/storage.js       ← parallel with T004 (different file)
T006 Write tests/test-adr.js       ← parallel with T005 (different file, after T004 contract known)
T007 Write tests/test-storage.js   ← parallel with T006 (different file, after T005 contract known)
T008 Create tests/test.html        ← after T006 + T007
T009 Scaffold js/app.js            ← parallel with T008 (different file)
```

### Phase 3 + Phase 4 Parallel (if two developers)

```
Developer A: T010–T014 (User Story 1 — create form)
Developer B: T015–T018 (User Story 2 — list view)
```

### Phase 7 Parallel Tasks

```
T029 Status color coding in css/styles.css
T030 XSS audit of js/app.js          ← parallel (read-only review)
T031 localStorage degradation check   ← parallel (different file)
T032 Quickstart end-to-end            ← after T029–T031
```

---

## Implementation Strategy

### MVP First (User Story 1 + 2 Only)

1. Complete Phase 1: Setup (create files)
2. Complete Phase 2: Foundational (adr.js + storage.js + tests — **critical blocker**)
3. Complete Phase 3: User Story 1 (create ADR)
4. Complete Phase 4: User Story 2 (list view)
5. **STOP and VALIDATE**: Open index.html — create ADRs, see them listed newest-first
6. Demo as MVP — basic decision log is usable

### Incremental Delivery

1. Setup + Foundational → All modules verified ✅
2. + US1 → Can record decisions → **Demo as minimal viable tool**
3. + US2 → Can see all decisions at a glance → **Demo as readable registry**
4. + US3 → Can read full decision context → **Demo as complete reference**
5. + US4 → Can update decision lifecycle → **Demo as fully managed tracker**

---

---

## Notes

- **No build step**: All files are loaded via `file://` in Chrome/Edge; ES modules work natively
- **XSS rule**: Never use `innerHTML` for user-provided content; always `textContent`
- **Storage key**: Always `"adr-tracker-records"` — changing this breaks existing data
- **Test runner**: `tests/test.html` must be opened in Chrome/Edge (Firefox may block ES module imports under `file://`)
- **Immutability**: `setAdrStatus()` and `createAdr()` return new objects; never mutate originals
- Commit after each phase checkpoint passes
