# Data Model: ADR Tracker

**Feature Branch**: `001-adr-tracker`  
**Phase**: 1 — Design & Contracts  
**Created**: 2026-05-05  
**Storage**: `localStorage` (key: `"adr-tracker-records"`)

---

## Entity: ADR (Architecture Decision Record)

### Fields

| Field | Type | Required | Constraints | Source |
|---|---|---|---|---|
| `id` | `string` (UUID v4) | Yes | Immutable after creation; generated via `crypto.randomUUID()` | Auto-generated |
| `title` | `string` | Yes | Non-empty after trimming; max 200 characters | User input |
| `status` | `string` (enum) | Yes | One of: `"Proposed"`, `"Accepted"`, `"Deprecated"` | User input; default `"Proposed"` |
| `description` | `string` | Yes | Non-empty after trimming; max 2000 characters | User input |
| `createdAt` | `string` (ISO 8601) | Yes | Immutable after creation; set to `new Date().toISOString()` at record creation | Auto-generated |

### Validation Rules

| Rule | Field | Detail |
|---|---|---|
| VR-001 | `title` | Must not be empty or whitespace-only after `.trim()` |
| VR-002 | `title` | Must be ≤ 200 characters after `.trim()` |
| VR-003 | `description` | Must not be empty or whitespace-only after `.trim()` |
| VR-004 | `description` | Must be ≤ 2000 characters after `.trim()` |
| VR-005 | `status` | Must be one of the three allowed enum values; rejected otherwise |

Validation is enforced in `js/adr.js` at the `createAdr()` function boundary. Status changes are validated via `setAdrStatus()`.

### State Transitions

```
Proposed ──► Accepted
Proposed ──► Deprecated
Accepted ──► Deprecated
Deprecated ──► Accepted
```

All transitions between any two distinct statuses are permitted; there are no terminal states. Attempting to set the current status again is a no-op (no error, no change recorded).

---

## Storage Schema

The entire collection is stored as a single JSON array under the localStorage key `"adr-tracker-records"`.

### localStorage Key

```
"adr-tracker-records"
```

### Value (JSON array)

```json
[
  {
    "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "title": "Use localStorage for client-side persistence",
    "status": "Accepted",
    "description": "We need the app to persist data across sessions without a server. localStorage provides JSON-serializable storage natively in all modern browsers with no dependencies.",
    "createdAt": "2026-05-05T12:00:00.000Z"
  }
]
```

### Ordering

Records are stored in insertion order. The UI layer sorts them in **reverse-chronological order** (descending `createdAt`) at read time — the storage layer does not enforce order.

### Absence of Key

When `"adr-tracker-records"` does not exist in localStorage (first visit or cleared storage), the storage adapter returns an empty array `[]` and renders the empty-state UI.

---

## Module Responsibilities

### `js/adr.js` — Pure functions, no side effects

| Function | Signature | Returns | Description |
|---|---|---|---|
| `createAdr(title, description, status?)` | `(string, string, string?) → AdrRecord \| ValidationError` | New ADR record object or throws | Validates inputs, generates `id` and `createdAt`, returns immutable record |
| `setAdrStatus(adr, newStatus)` | `(AdrRecord, string) → AdrRecord` | New record with updated status | Returns a new object; does not mutate the original |
| `validateAdr(fields)` | `(object) → string[] \| null` | Array of error messages or null | Pure validation check; reusable for both create and update |

### `js/storage.js` — localStorage adapter

| Function | Signature | Returns | Description |
|---|---|---|---|
| `loadAdrs()` | `() → AdrRecord[]` | Sorted array (newest first) | Reads from localStorage, parses JSON, sorts by `createdAt` desc |
| `saveAdrs(records)` | `(AdrRecord[]) → void` | — | Serializes to JSON, writes to localStorage |
| `addAdr(record)` | `(AdrRecord) → void` | — | Appends new record to existing list and saves |
| `updateAdrStatus(id, newStatus)` | `(string, string) → void` | — | Finds record by id, applies `setAdrStatus`, saves full list |

### `js/app.js` — DOM and routing

| Responsibility | Detail |
|---|---|
| View routing | Toggles between `#view-list` and `#view-detail` sections |
| List rendering | Reads `loadAdrs()`, renders ADR cards using DOM API (no innerHTML interpolation) |
| Detail rendering | Reads single ADR from loaded list by id; renders fields via `textContent` |
| Create form | Binds submit event; calls `createAdr()`, then `addAdr()`, then re-renders list |
| Status change | Binds status selector change event; calls `updateAdrStatus()`, re-renders detail |
| Empty state | Checks list length; shows empty-state message when `loadAdrs()` returns `[]` |

---

## Security Notes (from research Decision 3)

- All user-provided strings (`title`, `description`) are inserted into the DOM via `.textContent` exclusively.
- No `innerHTML` interpolation of dynamic content anywhere in `app.js`.
- Status values are always drawn from a fixed whitelist (enforced in `adr.js`), never rendered raw from localStorage.
