<!--
SYNC IMPACT REPORT
Version change: [UNINITIALIZED] → 1.0.0
Modified principles: All new — first ratification
Added sections:
  - Core Principles (I–V)
  - Quality Gates
  - Development Workflow
  - Governance
Removed sections: None (previously all placeholder tokens)
Templates requiring updates:
  - .specify/templates/plan-template.md ✅ Constitution Check section aligns with 5-gate model
  - .specify/templates/spec-template.md ✅ Spec Traceability principle enforces existing user-story structure
  - .specify/templates/tasks-template.md ✅ Test tasks and US-story annotations required by Principles II & III
Follow-up TODOs: None — all placeholders resolved
-->

# IASA GitHub Copilot Demo Constitution

## Core Principles

### I. Architecture-First Decision Making

Every feature or change MUST begin with a documented design rationale or architectural
decision record (ADR) before any implementation starts. No new component, data store,
external dependency, or cross-cutting concern may be introduced without a prior
architecture review captured in `plan.md`. All `NEEDS CLARIFICATION` fields in the
Technical Context section of `plan.md` MUST be resolved before any coding task begins.

**Non-negotiables**:
- No new external dependency without documented justification in the plan.
- Data model changes require schema and migration design before coding.
- Multi-service interactions MUST be captured in a contract before implementation.
- The Constitution Check in `plan.md` MUST be completed before Phase 0 research and
  re-verified after Phase 1 design.

**Rationale**: Architecture decisions are the most expensive to reverse. Establishing
design intent upfront prevents cascading rework and aligns implementation with system
quality attributes from the start.

### II. Spec Traceability

Every task in `tasks.md` MUST trace back to a user story or requirement in `spec.md`.
Tasks without a `[Story: USn]` annotation are invalid and MUST be linked or removed
before the task list is executed. Acceptance scenarios in `spec.md` are the authoritative
source of truth; implementation MUST satisfy each one.

**Non-negotiables**:
- Every task ID MUST reference its user story (e.g., `[US1]`, `[US2]`).
- Changes to requirements during implementation MUST be reflected back in `spec.md`
  before the corresponding tasks are marked complete.
- A feature is not done until all linked acceptance scenarios pass automated tests.
- Orphaned tasks discovered during implementation MUST be escalated, not silently removed.

**Rationale**: Without traceability, features drift from intent. Spec traceability
enforces a closed feedback loop between what was agreed, what was built, and what
was verified.

### III. Mandatory Test Coverage (NON-NEGOTIABLE)

Testing is mandatory. Every user story MUST have corresponding automated tests. The
Red-Green-Refactor cycle MUST be followed: tests are written and confirmed to fail
before the implementation that satisfies them is written.

**Non-negotiables**:
- Minimum 80% line coverage across all production code modules.
- Unit tests MUST exist for all business logic and utility functions.
- Integration tests MUST cover all external boundaries (APIs, databases, third-party
  services).
- No task touching business logic may be marked complete without passing tests.
- Test tasks in `tasks.md` carry equal priority to the implementation tasks of the
  same user story.
- Code MUST NOT be submitted unless the test suite passes.

**Rationale**: Untested code is undocumented behavior. Mandatory coverage enforces
correctness, enables safe refactoring, and prevents production regressions.

### IV. Security by Design

Security controls MUST be embedded at design time, not retrofitted after implementation.
Every feature touching authentication, authorization, user input, data persistence, or
external communication MUST include a completed OWASP-based security review checklist
before the plan is approved and implementation begins.

**Non-negotiables**:
- No secrets, credentials, or API keys may be hardcoded in source code.
- All user input crossing a system boundary MUST be validated and sanitized.
- Parameterized queries MUST be used for all database interactions.
- HTTPS/TLS MUST be enforced on all external communication channels.
- The security checklist MUST be attached to `plan.md` before implementation begins.
- Any exposed secret MUST trigger immediate rotation and a codebase-wide audit.

**Rationale**: Security vulnerabilities introduced at design are orders of magnitude
cheaper to fix than those discovered in production. Security is a first-class quality
attribute, not an afterthought.

### V. Human Approval Gates Before Irreversible Operations

Any operation that is difficult or impossible to reverse — including production
deployments, database migrations, schema drops, secret rotations, force-pushes,
and permanent data deletions — MUST require explicit human approval before execution.
Agents MUST pause, present a clear summary of the action, its scope, and its impact,
and receive approval before proceeding.

**Non-negotiables**:
- Agents MUST NOT autonomously execute destructive operations (e.g., `DROP TABLE`,
  `git push --force`, `rm -rf`, production deploys, secret rotation).
- Every approval event MUST be logged: who approved, what was approved, and when.
- A rollback plan MUST be documented before any irreversible operation is presented
  for approval.
- Approval gates apply equally to human contributors and AI agents.

**Rationale**: Irreversible actions carry asymmetric risk. A brief approval pause costs
seconds; recovering from an unapproved destructive operation may cost days or be
impossible.

## Quality Gates

All features MUST pass the following gates in order before merging to the main branch:

1. **Architecture Gate** — Technical Context in `plan.md` fully resolved; design rationale
   or ADR documented; Constitution Check completed.
2. **Spec Gate** — All user stories have acceptance scenarios; all tasks are traced to a
   user story in `spec.md`.
3. **Security Gate** — OWASP checklist completed; no hardcoded secrets; input validation
   confirmed; HTTPS enforced where applicable.
4. **Test Gate** — 80%+ line coverage; all acceptance scenarios have passing automated
   tests; integration tests green.
5. **Approval Gate** — Any irreversible operations identified, rollback plan documented,
   and explicit human approval obtained and logged.

Skipping or short-circuiting a gate requires a documented exception with explicit
justification recorded in the feature's `plan.md`.

## Development Workflow

Contributors and AI agents MUST follow this sequence for every feature:

1. **Specify** — Create or update `spec.md` with prioritized user stories and acceptance
   scenarios.
2. **Clarify** — Resolve all ambiguities before planning begins.
3. **Plan** — Produce `plan.md` with resolved Technical Context, Constitution Check,
   and completed security review checklist.
4. **Generate Tasks** — Produce `tasks.md` with full spec traceability and test tasks
   written first (Red step).
5. **Implement** — Execute tasks following Red-Green-Refactor; no production code without
   a failing test first.
6. **Approval Gate** — Obtain explicit human approval for any irreversible operations
   before executing them.
7. **Merge** — After all five Quality Gates pass.

## Governance

This constitution supersedes all other development practices and guidelines for this
project. Any conflict between this constitution and another document resolves in favor
of this constitution.

**Amendment Procedure**:
- Amendments MUST be proposed as a pull request modifying this file.
- The proposer MUST increment the version per semantic versioning rules.
- A brief rationale MUST accompany the PR description.
- `LAST_AMENDED_DATE` MUST be updated to the ratification date of the amendment.

**Versioning Policy**:
- MAJOR: Removal or backward-incompatible redefinition of an existing principle.
- MINOR: Addition of a new principle or substantial expansion of guidance.
- PATCH: Clarifications, wording improvements, or non-semantic refinements.

**Compliance Review**: Every PR description MUST confirm compliance with this
constitution. The Constitution Check section in `plan.md` documents this review
per feature.

**Version**: 1.0.0 | **Ratified**: 2026-05-05 | **Last Amended**: 2026-05-05
