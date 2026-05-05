# Feature Specification: ADR Tracker

**Feature Branch**: `001-adr-tracker`  
**Created**: 2026-05-05  
**Status**: Draft  
**Input**: User description: "Build a simple Architecture Decision Record tracker. Users can create a new ADR with a title, status (Proposed, Accepted, Deprecated), and a short description of the decision and its rationale. All ADRs are listed on the main page. Users can click an ADR to view its details and change its status. No login required."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Create a New ADR (Priority: P1)

A user wants to record an architectural decision they have made or are proposing. They open the ADR tracker, fill in the decision title, select its initial status, write a short description of the decision and its rationale, and submit the form. The new ADR immediately appears in the list on the main page.

**Why this priority**: This is the core value of the system — without the ability to create ADRs, nothing else is useful. It is the foundation of every other workflow.

**Independent Test**: Can be tested by submitting the create form with valid inputs and verifying the ADR appears on the main page listing. Delivers immediate value as a record-keeping tool.

**Acceptance Scenarios**:

1. **Given** the main page is open, **When** the user clicks "New ADR" and fills in a title, selects "Proposed" status, and provides a description, **Then** the ADR is saved and appears in the main list with its title and status visible.
2. **Given** the create form is open, **When** the user attempts to submit without providing a title, **Then** the form displays a validation error and the ADR is not saved.
3. **Given** the create form is open, **When** the user attempts to submit without providing a description, **Then** the form displays a validation error and the ADR is not saved.
4. **Given** the create form is open, **When** the user selects any of the three statuses (Proposed, Accepted, Deprecated), **Then** the selected status is saved correctly.

---

### User Story 2 - View All ADRs on the Main Page (Priority: P1)

A user opens the application and immediately sees a list of all existing ADRs. Each entry in the list shows the title and current status at a glance, allowing the team to understand the current state of architectural decisions without navigating away.

**Why this priority**: The main page listing provides immediate visibility into the decision landscape. It is the entry point into all other interactions and delivers standalone value as a decision registry.

**Independent Test**: Can be tested by creating several ADRs and verifying all are visible on the main page with their titles and statuses. Delivers value as a team-facing decision index.

**Acceptance Scenarios**:

1. **Given** one or more ADRs have been created, **When** a user opens the main page, **Then** all ADRs are listed with their title and status visible.
2. **Given** no ADRs exist, **When** a user opens the main page, **Then** an empty-state message is shown prompting the user to create the first ADR.
3. **Given** multiple ADRs exist, **When** the main page loads, **Then** ADRs are displayed in reverse-chronological order (newest first).

---

### User Story 3 - View ADR Details (Priority: P2)

A user wants to read the full description and rationale of an architectural decision. They click on an ADR in the main list and are taken to a detail view that shows the full title, current status, description, and rationale.

**Why this priority**: Clicking through to details exposes the full decision context. It depends on the list view (P1) but delivers additional value by making the full record accessible.

**Independent Test**: Can be tested by clicking any ADR in the list and verifying the detail view shows all fields correctly. Delivers value as a complete record reference.

**Acceptance Scenarios**:

1. **Given** ADRs exist on the main page, **When** the user clicks on any ADR, **Then** they are taken to a detail view showing the full title, status, and complete description.
2. **Given** the detail view is open, **When** the user navigates back, **Then** they return to the main ADR list.

---

### User Story 4 - Change ADR Status (Priority: P2)

A user is viewing an ADR's detail page and wants to update its status — for example, moving it from "Proposed" to "Accepted" after a team decision, or marking it as "Deprecated" when it is superseded. They select a new status from the available options and the change is saved immediately.

**Why this priority**: Status changes reflect the lifecycle of architectural decisions and are central to the tracker's ongoing usefulness. Depends on the detail view (User Story 3).

**Independent Test**: Can be tested by opening an ADR detail view, changing the status, and reloading to confirm the change persisted. Delivers value as the status lifecycle management mechanism.

**Acceptance Scenarios**:

1. **Given** the detail view is open, **When** the user changes the status from "Proposed" to "Accepted" and confirms, **Then** the status is saved and reflected immediately in the detail view.
2. **Given** the detail view is open, **When** the user changes the status and navigates back to the main list, **Then** the updated status is visible in the ADR's list entry.
3. **Given** the detail view is open, **When** the user selects the current status (no change), **Then** no error occurs and the status remains unchanged.

---

### Edge Cases

- What happens when there are no ADRs in the system? (empty state with prompt to create first ADR)
- What happens when a user submits the create form with only whitespace in required fields?
- What if two users change the status of the same ADR at the same time? (last write wins; no conflict resolution required for v1)
- How long can a title be? (assumed reasonable limit, e.g., 200 characters)
- How long can a description be? (assumed reasonable limit suitable for a short summary)

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Users MUST be able to create a new ADR by providing a title, status, and description
- **FR-002**: The title field MUST be required and non-empty for ADR creation to succeed
- **FR-003**: The description field MUST be required and non-empty for ADR creation to succeed
- **FR-004**: ADR status MUST be one of exactly three values: Proposed, Accepted, Deprecated
- **FR-005**: The default status when creating a new ADR MUST be "Proposed"
- **FR-006**: The main page MUST display a list of all ADRs, showing each ADR's title and current status
- **FR-007**: The main page MUST show an empty-state message when no ADRs exist
- **FR-008**: ADRs MUST be displayed in reverse-chronological order (most recently created first) on the main page
- **FR-009**: Users MUST be able to click any ADR in the list to navigate to its detail view
- **FR-010**: The detail view MUST display the full title, current status, and complete description of the ADR
- **FR-011**: Users MUST be able to change the status of an ADR from its detail view
- **FR-012**: Status changes MUST be persisted immediately and reflected without requiring a manual page refresh
- **FR-013**: No authentication or login MUST be required to access any part of the application
- **FR-014**: ADRs MUST persist across browser sessions (data is not lost on page reload or revisit)

### Key Entities

- **ADR (Architecture Decision Record)**: Represents a recorded architectural decision. Key attributes: unique identifier, title (short human-readable label), status (Proposed | Accepted | Deprecated), description (free-text explanation of the decision and its rationale), creation timestamp
- **Status**: An enumeration of three lifecycle states (Proposed, Accepted, Deprecated) that reflects the current standing of an architectural decision within the team

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A user can create a complete ADR from the blank form in under 2 minutes
- **SC-002**: All ADRs created in a session are visible on the main page without any additional user action
- **SC-003**: A status change made on the detail view is reflected in the main list within the same session without a manual refresh
- **SC-004**: ADRs created in one browser session remain accessible when the page is revisited in a new session
- **SC-005**: Users can navigate from the main list to an ADR detail view and back in a single click each direction
- **SC-006**: The main page accurately reflects the current status of every ADR at all times

## Assumptions

- The application is single-team / single-organisation; no multi-tenancy or per-user isolation is required
- ADR titles and descriptions cannot be edited after creation; only the status can be changed post-creation
- There is no delete or archive functionality in this version
- The application targets desktop browsers; mobile optimisation is a stretch goal, not a requirement for v1
- A reasonable character limit applies to titles (≤ 200 characters) and descriptions (≤ 2000 characters) to prevent abuse without requiring authentication
- No search, filter, or sort controls are needed beyond the default reverse-chronological order for v1
- No external integrations (e.g., GitHub, Jira) are required for v1
- A single shared data store is acceptable; no per-user scoping is needed since login is out of scope
