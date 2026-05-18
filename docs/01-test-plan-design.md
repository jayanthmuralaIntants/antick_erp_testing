# Intants ERP — Master Test Plan Design

## 1. Purpose

This document explains how the Intants ERP master test plan was designed and
how testers should execute it. Read this before opening the workbook.

The goal is to verify the entire school-facing web application is production-
ready: every screen, every form, every permission combination, every edge
case, every cross-module interaction.

The mobile app, super-admin platform dashboard, and backend API tests are
out of scope for this plan (they have their own coverage).

## 2. Scope

### In scope
- The **school-facing web app** (`intants-web`). Every page reachable from
  `/login` onwards.
- Every persona that can sign in via web: **admin, principal, vice-principal,
  owner, coordinator, accountant, fee_collector, librarian, teacher,
  class_teacher, subject_teacher, staff, parent**.
- Every module: Auth, Academics (years/classes/sections/subjects/boards/
  streams/calendar/timetable), Admissions, Students, Staff, Guardians, Roles &
  Permissions, Attendance, Leaves, Exams (schedules / marks / grading / hall
  tickets / report cards / rechecks / seating / malpractice / question
  papers), Homework, Finance (fee structures / invoices / payments / advance
  deposits / concessions), Expenses & Budgets, Payroll, Transport, Library,
  Inventory, Communication (notifications / conversations), Notice Board,
  Certificates, Health, DPDP, AI Chat, Alumni, Reports & Analytics,
  Dashboard, Settings, Imports.
- Every cross-cutting concern: multi-tenant isolation, permission matrix,
  year-scoped reads, empty states, loading states, error states, validation
  boundaries, pagination, search, export.
- Every known regression bug (a "did this come back?" check).

### Out of scope
- Mobile app (`intants-mobile`).
- Super-admin platform dashboard (`intants-admin`).
- Backend API-only flows (tested via Jest in `intants-backend/test/`).
- Performance benchmarking, security pen-testing, accessibility audits —
  these are separate workstreams.

## 3. Test environments

You have **three tenants** provisioned for this exercise:

| Tenant | State | Tested by |
|---|---|---|
| **School-C** | Seeded with AY 2024-25 demo data (~247 students, 24 staff, 1100 invoices, 62k attendance rows, exams + marks) | CEO / product owner — for data-heavy scenarios that need pre-existing records |
| **School-A** | Empty + 1 admin account | Testers 1 & 2 |
| **School-B** | Empty + 1 admin account | Testers 3 & 4 |

Two empty schools running in parallel give us comparison data. If School-A
passes test X and School-B fails it, the bug is environment-specific, not
code. If both fail, it's a real defect.

Testers on School-A and School-B will build their school from zero — that
exercises onboarding flows (create academic year, classes, sections,
subjects, staff, students, fee structures, etc.) which the seeded school
can't validate.

## 4. Tester split

```
School-A (empty)                    School-B (empty)
├── Tester 1: Onboarding +          ├── Tester 3: Onboarding +
│              early academics                   exam cycle (after setup)
└── Tester 2: Staff + roles +       └── Tester 4: Finance + transport +
              permissions                          library + reports
```

Both pairs work the same workbook (same test IDs) but on different tenants.
A test is "complete" only when BOTH testers on the same case agree on
Pass / Fail. Disagreement = environment-specific bug to investigate.

## 5. Phasing

The 2000+ test cases are organised into four phases.

### Phase 1 — Critical Path (P0)
Modules that the school cannot function without:
- Auth, Sign-in, Sign-out, Sessions
- Students CRUD + lifecycle
- Staff CRUD + lifecycle
- Roles & Permissions
- Academic Year + Classes + Sections + Subjects
- Attendance (daily + reports)
- Exams (schedules + marks entry + hall tickets + report cards)
- Finance (fee structures + invoices + payments)
- Dashboard
- Reports & Analytics

**Target: ~500 cases. Must pass before Phase 2 starts.**

### Phase 2 — Full Operational (P0 + P1)
- Admissions full pipeline
- Homework, Leaves
- Library full cycle
- Transport (routes, vehicles, drivers, students, attendance)
- Payroll
- Communication (notifications, conversations, messaging)
- Notice Board
- Certificates
- Inventory

**Target: ~750 cases. Run while Phase 1 retest cycle is in flight.**

### Phase 3 — Journeys + Edge Cases (P1 + P2)
End-to-end user journeys that span multiple modules:
- Full admission journey (enquiry → confirmed admission → first attendance)
- Full academic year cycle (open year → operations → close year → promote)
- Full exam cycle (schedule → conduct → marks → results → publish)
- Full fee collection cycle (structure → invoice → payment → receipt →
  reconciliation)
- Multi-tenant isolation (data of School-A invisible from School-B)
- Cross-role access tests (parent sees child only, teacher sees own class
  only, etc.)
- Empty-state / no-data scenarios
- Validation boundary tests
- Concurrency tests (two users editing the same row)

**Target: ~500 cases.**

### Phase 4 — Polish (P2 + P3)
- Cross-browser (Chrome / Edge / Firefox)
- Responsive layout (1366×768 / 1920×1080 / iPad / iPhone)
- Settings, DPDP, AI Chat, Alumni
- Profile / account self-service
- Notification delivery
- Known-regression tests (library FK bug, lastLoginAt bug, hall-ticket
  timeout, blank report card, dashboard month filter, etc.)
- Performance (page-load < 3s on a 4G simulation, etc.)

**Target: ~250 cases.**

## 6. Test case structure

Every case follows this schema:

| Field | Required | Notes |
|---|---|---|
| Test ID | yes | `TC-MODULE-NNN` (e.g. `TC-AUTH-014`) |
| Module | yes | One of the 27 first-class modules |
| Sub-module | yes | The specific sub-area (e.g. "Login", "OTP", "Forgot Password") |
| Title | yes | One-line statement of what's verified |
| Persona | yes | Which user role executes — admin/teacher/parent/student/etc. |
| Environment | yes | `School-A (empty)` / `School-B (empty)` / `School-C (seeded)` / `All` |
| Preconditions | yes | What must be true before steps start |
| Steps | yes | Numbered, executable, copy-pasteable |
| Test Data | optional | Concrete input values (emails, phone numbers, amounts) |
| Expected Result | yes | Exact observable outcome |
| Priority | yes | P0 / P1 / P2 / P3 |
| Severity | yes | Critical / High / Medium / Low (if the test fails) |
| Type | yes | One of the 20 test types — see section 6.1 below |
| Assigned Tester | filled by manager | Which tester runs this |
| Status | filled by tester | Not run / Pass / Fail / Blocked / Skipped |
| Actual Result | filled on Fail | What the tester observed |
| Bug ID | filled on Fail | Linear/Jira ticket the bug was logged as |
| Date Tested | filled by tester | |
| Browser/Device | filled by tester | |
| Notes | filled by tester | Free text |

### 6.1 — Test type taxonomy (20 lenses)

Every test case is tagged with exactly ONE of these types. Each is a
different lens; a complete plan exercises every lens per module.

**Functional lenses**
- **Smoke** — "does it open?" sanity checks. Must pass before any other type runs.
- **Happy Path** — The standard successful flow a real user would follow.
- **Alternative Path** — A different VALID way to reach the same outcome (e.g. login via OTP vs password).
- **Integration** — A workflow that crosses module boundaries (promote students → attendance roster populated).

**Defensive lenses** (where most bugs live — 40-50% of all cases)
- **Negative** — Invalid input is rejected with a clear, actionable error.
- **Boundary** — Min / max / zero / empty / oversized values at every input boundary.
- **Validation** — Input format checks: regex, UUID format, phone digits, email shape, date ISO.
- **Concurrency** — Two users editing the same row at the same time.
- **Session** — Auth edge cases: token expiry mid-action, refresh, multi-tab.

**Security lenses**
- **Permission** — The RBAC matrix: each role × each action. Includes denied paths.
- **Isolation** — Multi-tenant + cross-role data scope. Parent of School-A cannot see School-B data.
- **Security** — XSS / CSRF / SQL injection light coverage. (Heavy pen-testing is a separate workstream.)

**Quality lenses**
- **Regression** — Specific known-bug check. Each previously-fixed bug gets a case so it can't come back silently.
- **UI/UX** — Visual, layout, responsive behaviour. Long names don't overflow; primary CTA above the fold.
- **Empty State** — Screens with zero data render gracefully with icon + message + CTA.
- **Loading State** — Skeletons / spinners appear during async; UI doesn't flash blank.
- **Error State** — Failed API calls render an error message + retry, not a broken layout.
- **Performance** — Page-load and interaction-response time bounds (e.g. dashboard < 3s on 4G).
- **Accessibility** — Keyboard-only navigation, screen reader labels, WCAG AA contrast.
- **Compatibility** — Cross-browser (Chrome / Edge / Firefox / Safari) + responsive viewport sizes.
- **Data Integrity** — Year-scoped reads, audit logs, finance CHECK constraints, historical class names.

### 6.2 — Derivation method (every case maps to real code)

No case is invented out of thin air. The workflow per module:

```
1. READ the actual screens (FE: features/<module>/components/*.tsx)
2. READ the actual API (BE: src/modules/<module>/*.controller.ts + *.service.ts)
3. READ the DTOs (validation decorators tell you what to test)
4. READ the schema (field types and constraints define boundary values)
5. For each form field, generate:
     1 happy-path case + 1-3 negative cases + 1 boundary case + 1 validation case
6. For each role that can see the screen, generate:
     1 permission-allowed case + 1 permission-denied case
7. For each cross-module read, generate:
     1 isolation case (no cross-tenant leak)
8. Three-state coverage per screen:
     1 empty-state case + 1 loading-state case + 1 error-state case
9. For each known-bug already fixed, generate:
     1 regression case anchored to the bug's symptom
```

If a case cannot be justified by pointing at a real file/line in the
codebase, it does not get written. No padding.

### 6.3 — Detail policy

### P0 / P1 cases get full detail:
- 4-8 numbered steps with concrete values
- Concrete test data (sample emails, exact amounts, real student names)
- Explicit expected outcomes (not "should work" — "table shows 3 rows
  matching `firstName='Aarav'`, `class='V-A'`")

### P2 / P3 cases get terse scenarios:
- 1-2 line scenario
- Tester improvises low-stakes details

This is intentional — detail where it matters; brevity where it doesn't.

## 7. Severity definitions

| Severity | Meaning | Examples |
|---|---|---|
| Critical | Production-down, data loss, security breach | Cross-tenant data leak; admin can't log in; payment captures but invoice doesn't update |
| High | Core workflow broken, no clean workaround | Hall ticket generation fails for an entire class; report card downloads blank |
| Medium | Feature degraded, workaround exists | Chart shows single dot instead of curve; toast message wrong |
| Low | Cosmetic | Button alignment off by 2px; "OK" should read "Save" |

## 8. Priority definitions

| Priority | When to run |
|---|---|
| P0 | Every test run. Smoke pass. |
| P1 | Every release candidate. |
| P2 | Weekly during testing phase. |
| P3 | One-shot pre-launch. |

## 9. Execution policy

- **No hand-waving.** "It should work" is not a Pass. Either the expected
  result was observed exactly, or it's a Fail.
- **One bug per Fail.** If a Fail reveals two bugs, log two tickets.
- **Blocked status** is for tests that cannot run because a prerequisite is
  itself broken — log the prerequisite bug, mark this as Blocked, move on.
- **Retest on every fix.** When a developer claims a fix, the original
  failing tester re-runs the case.
- **Don't skip the negative cases.** Half this plan is "what happens when
  things go wrong" — wrong password, malformed input, expired session,
  unauthorised access, missing data. These find more bugs than the happy
  paths.

## 10. Bug reporting

Every Fail must have:
- A reproducible step sequence
- Screenshot or screen-recording
- Browser console errors (open DevTools)
- Network tab response (status code + body for the failing API call)
- Expected vs actual side-by-side
- Severity + priority assigned

Without these, the developer cannot fix the bug — and the tester will be
asked to re-investigate, slowing the cycle.

## 11. Generated by

This workbook is produced by `scripts/generate-test-plan.ts` from
TypeScript case definitions in `cases/`. To regenerate after edits:
```
cd qa-test-plan
npx ts-node scripts/generate-test-plan.ts
```
This is a living document — case definitions get expanded over time. Always
regenerate before sharing.
