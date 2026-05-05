# Module Contracts: ADR Tracker

**Feature Branch**: `001-adr-tracker`  
**Phase**: 1 — Design & Contracts  
**Created**: 2026-05-05

This project exposes no external HTTP API or public library surface. The contracts here document the internal interface between the three ES modules so they can be built, tested, and replaced independently.

---

## Contract 1: `js/adr.js` — ADR Business Logic Module

### Exported Interface

#### `createAdr(title, description, status?)`

Creates a new validated ADR record.

**Inputs**

| Parameter | Type | Required | Default |
|---|---|---|---|
| `title` | `string` | Yes | — |
| `description` | `string` | Yes | — |
| `status` | `"Proposed" \| "Accepted" \| "Deprecated"` | No | `"Proposed"` |

**Output on success**

```json
{
  "id": "<UUID v4 string>",
  "title": "<trimmed string, 1–200 chars>",
  "status": "<one of: Proposed, Accepted, Deprecated>",
  "description": "<trimmed string, 1–2000 chars>",
  "createdAt": "<ISO 8601 UTC timestamp>"
}
```

**Output on validation failure**

Throws an `Error` with a message array encoded as JSON, e.g.:  
`Error: ["Title is required", "Description must not exceed 2000 characters"]`

**Guarantees**
- The returned object is a new plain object; no mutation of input arguments.
- `id` is unique (UUID v4 from `crypto.randomUUID()`).
- `createdAt` is set at call time; caller cannot override it.

---

#### `setAdrStatus(adr, newStatus)`

Returns a new ADR record with an updated status.

**Inputs**

| Parameter | Type | Required |
|---|---|---|
| `adr` | `AdrRecord` | Yes |
| `newStatus` | `"Proposed" \| "Accepted" \| "Deprecated"` | Yes |

**Output on success**: New `AdrRecord` object with `status` set to `newStatus`. All other fields are copied unchanged.

**Output on validation failure**: Throws `Error: "Invalid status: <value>"` if `newStatus` is not in the allowed enum.

**Guarantees**
- Original `adr` object is never mutated.
- If `newStatus === adr.status`, a new object is still returned (idempotent, no error).

---

#### `validateAdr(fields)`

Pure validation check without side effects.

**Inputs**: `{ title: string, description: string, status?: string }`

**Output**: `null` if valid; `string[]` (non-empty array of error messages) if invalid.

---

## Contract 2: `js/storage.js` — Persistence Adapter Module

### Storage Key

```
localStorage key: "adr-tracker-records"
localStorage value: JSON-serialized AdrRecord[]
```

### Exported Interface

#### `loadAdrs()`

**Returns**: `AdrRecord[]` sorted descending by `createdAt` (newest first). Returns `[]` if key absent or JSON is unparseable (graceful degradation).

**Side effects**: None (read-only).

---

#### `saveAdrs(records)`

**Input**: `AdrRecord[]` — the complete, replacement collection.

**Side effects**: Writes serialized JSON to `localStorage["adr-tracker-records"]`. Overwrites any previous value.

**Error behaviour**: If `JSON.stringify` throws (should never happen with plain objects), logs to console and does not write (silent failure to prevent data corruption).

---

#### `addAdr(record)`

**Input**: Single `AdrRecord` (already validated by `createAdr`).

**Behaviour**: Calls `loadAdrs()`, appends `record`, calls `saveAdrs(updatedList)`.

---

#### `updateAdrStatus(id, newStatus)`

**Inputs**:  
- `id`: `string` — the UUID of the record to update  
- `newStatus`: `"Proposed" | "Accepted" | "Deprecated"`

**Behaviour**: Calls `loadAdrs()`, finds record by `id`, calls `setAdrStatus(record, newStatus)` from `adr.js`, replaces the record in the array, calls `saveAdrs(updatedList)`.

**Error behaviour**: If no record with `id` is found, throws `Error: "ADR not found: <id>"`.

---

## Contract 3: `js/app.js` — UI and Routing Module (consumer, not exported)

`app.js` is not imported by any other module. It consumes `storage.js` and `adr.js`. The following documents its expected DOM contract (the HTML structure it binds to).

### Required DOM Elements

| Element `id` | Type | Purpose |
|---|---|---|
| `view-list` | `section` | Container for the ADR list view |
| `view-detail` | `section` | Container for the ADR detail view |
| `btn-new-adr` | `button` | Opens the create form / navigates to new ADR screen |
| `form-create-adr` | `form` | Create ADR form |
| `input-title` | `input[type=text]` | ADR title input |
| `input-description` | `textarea` | ADR description input |
| `select-status-create` | `select` | Status picker on create form |
| `list-adrs` | `ul` or `div` | List container; populated by `app.js` at render time |
| `empty-state` | `p` or `div` | Empty state message; hidden when ADRs exist |
| `detail-title` | `element` | Displays full title in detail view |
| `detail-status` | `select` | Status selector in detail view; changing value triggers status update |
| `detail-description` | `element` | Displays full description in detail view |
| `btn-back` | `button` | Returns user to list view |
| `form-errors` | `div` | Displays validation error messages; hidden when no errors |

### View Routing Contract

- Only one of `view-list` or `view-detail` is visible at a time (the hidden one has CSS `display: none`).
- Navigation is handled exclusively by `app.js` toggling visibility; no `window.location` changes (single-page, no hash routing required).

---

## AdrRecord Type Reference

```typescript
// TypeScript-style reference only — not used in implementation
interface AdrRecord {
  id: string;          // UUID v4
  title: string;       // 1–200 chars, trimmed
  status: "Proposed" | "Accepted" | "Deprecated";
  description: string; // 1–2000 chars, trimmed
  createdAt: string;   // ISO 8601 UTC
}
```
