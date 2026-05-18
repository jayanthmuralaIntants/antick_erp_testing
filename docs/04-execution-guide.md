# Execution Guide — What Order to Run the Tests

You have 1836 cases assigned across 4 testers + 2 empty schools. Running
them in random order wastes hours because **tests depend on each other** —
some cases set up the data others rely on. This document tells you the
sequence that minimises blocked tests.

---

## Table of Contents

1. [The dependency principle](#the-dependency-principle)
2. [School setup mind map](#school-setup-mind-map)
3. [Phase-by-phase execution timeline](#phase-by-phase-execution-timeline)
4. [The full dependency graph](#the-full-dependency-graph)
5. [Per-tester daily plan](#per-tester-daily-plan)
6. [Prerequisite-aware checklist](#prerequisite-aware-checklist)
7. [How to handle blocked tests](#how-to-handle-blocked-tests)
8. [End-of-day routine](#end-of-day-routine)

---

## The dependency principle

A test case has a **prerequisite** when it can only run after another test
case has succeeded. Examples:

| This test | Requires (prerequisite) |
|---|---|
| `TC-ATT-001` — Teacher marks attendance | `TC-STU-002` (student admitted) + teacher onboarded + teacher assigned to section |
| `TC-EXAM-005` — Teacher enters marks | Exam schedule exists + students enrolled + teacher assigned to subject |
| `TC-FIN-005` — Cash payment captures invoice | Invoice exists (which needs student + fee structure) |
| `TC-LIB-007` — Issue book to student | Book + member + student all exist |

**Rule of thumb:** if a test case mentions "Sign in as <persona>", confirm
that persona has been onboarded (see `03-persona-setup.md`). If it mentions
a class / section / student / invoice / etc., confirm that entity exists.

---

## School setup mind map

This is what your empty school needs before most tests become runnable.
The arrows show "depends on".

```mermaid
mindmap
  root((Empty school<br/>= 1 admin only))
    Step 1: Foundations
      Academic Year
        Term breakdown
        Calendar
        Working days
      Branding
        School logo
        School profile
    Step 2: Structure
      Classes
        Numeric order
      Sections under classes
        Class teachers slot empty
      Subjects
        Subject codes
      Class-Subject mappings
        Max marks
        Passing marks
      Boards mapping
      Streams (XI, XII)
    Step 3: People
      Staff
        Teachers
        Principal
        Accountant
        Fee collector
        Librarian
      Students + Guardians
        Admission flow
        Parent created auto
      Class teacher assignment
    Step 4: Operations
      Attendance
        Daily mark
        Reports
      Exams
        Schedules
        Marks
        Hall tickets
        Report cards
      Finance
        Fee structures
        Invoices
        Payments
      Library
        Books
        Members
        Issue/return
      Transport
        Routes
        Vehicles
        Drivers
        Student assignment
      Homework
        Assign
        Submit
        Grade
      Communication
        Templates
        Send announcement
    Step 5: Reports + Polish
      Dashboard
      Reports & Analytics
      Audit logs
      Settings deep dive
```

You **cannot** start at "Operations" — you have to climb the tree from
Foundations → Structure → People → Operations → Reports.

---

## Phase-by-phase execution timeline

```mermaid
gantt
    title 4-Week Web Test Execution Plan
    dateFormat YYYY-MM-DD
    axisFormat %b %d

    section Week 1 — Foundations
    Auth + Login flows (all testers)        :a1, 2026-06-01, 1d
    Academic Year + Calendar setup          :a2, after a1, 1d
    Classes + Sections + Subjects           :a3, after a2, 2d
    Roles & Permissions baseline            :a4, after a1, 2d
    Settings (branding, working days)       :a5, after a1, 1d

    section Week 2 — People + Day-to-day
    Staff onboarding (all personas)         :b1, after a3, 2d
    Students + Guardians + Admissions       :b2, after a3, 3d
    Attendance daily mark                   :b3, after b1, 2d
    Homework + Leaves                       :b4, after b1, 3d
    Communication baseline                  :b5, after b1, 2d

    section Week 3 — Operations
    Exams full cycle                        :c1, after b2, 4d
    Finance (fee structures + invoices + payments) :c2, after b2, 3d
    Transport setup + attendance            :c3, after b1, 3d
    Library books + members + issue/return  :c4, after b1, 3d
    Inventory + Notice board + Certificates :c5, after b1, 3d

    section Week 4 — Reports + Polish + Integration
    Dashboard + Reports & Analytics         :d1, after c2, 2d
    Payroll cycle                           :d2, after c2, 2d
    Cross-module Journeys (end-to-end)      :d3, after d1, 3d
    Isolation + Security matrix             :d4, after d3, 2d
    Cross-browser + Responsive + A11y       :d5, 2026-06-25, 3d
    Bug retest + sign-off                   :d6, after d5, 2d
```

This is a **4-week plan**. Realistically, expect 5-6 weeks with bug cycles.

---

## The full dependency graph

This is the master diagram. Print it. Pin it next to your monitor.

```mermaid
flowchart TD
    L["Login as admin<br/>(Day-1 first thing)"] --> AY["Create Academic Year<br/>TC-ACAD-001"]
    AY --> CAL["Generate Calendar + Holidays<br/>TC-ACAD-015"]
    AY --> CLS["Create Classes<br/>TC-ACAD-006"]
    CLS --> SEC["Create Sections<br/>TC-ACAD-008"]
    CLS --> SUB["Create Subjects<br/>TC-ACAD-010"]
    SUB --> CSM["Map Subjects to Class<br/>TC-ACAD-012"]
    CLS --> BRD["Optional: Board mappings<br/>TC-ACAD-013"]
    CLS --> STR["Optional: Streams (XI/XII)<br/>TC-ACAD-014"]

    SEC --> STAFF["Onboard Staff<br/>(teacher / principal / accountant / etc.)<br/>TC-STAFF-002"]
    STAFF --> ROLE["Verify role assignment<br/>TC-ROLE-002"]

    CSM --> TA["Assign Teacher to (section, subject)<br/>(/academics/teacher-assignments)"]
    SEC --> CT["Assign Class Teacher<br/>TC-STAFF-014"]

    SEC --> STU["Admit Students<br/>TC-STU-002"]
    STU --> GUARD["Add Guardians<br/>(auto on admit; EXT-STU-005 to add second)"]

    CT --> ATT["Daily Attendance Mark<br/>TC-ATT-001"]
    TA --> ATT

    CSM --> EX["Create Exam + Schedules<br/>TC-EXAM-001 / 002"]
    EX --> EXP["Publish Exam<br/>TC-EXAM-004"]
    EXP --> HT["Generate Hall Tickets<br/>TC-EXAM-013"]
    EXP --> MK["Enter Marks<br/>TC-EXAM-005"]
    MK --> LCK["Lock Marks<br/>TC-EXAM-008"]
    LCK --> RC["Generate Report Cards<br/>TC-EXAM-019"]
    RC --> RCP["Publish Report Cards<br/>TC-EXAM-020"]

    STU --> FS["Create Fee Structure<br/>TC-FIN-001"]
    FS --> INV["Generate Invoices<br/>TC-FIN-003"]
    INV --> PAY["Record Payment<br/>TC-FIN-005"]

    STAFF --> LIB["Onboard Librarian"]
    LIB --> BK["Add Books<br/>TC-LIB-002"]
    BK --> LM["Register Library Members<br/>TC-LIB-005"]
    STU --> LM
    LM --> ISS["Issue Books<br/>TC-LIB-007"]
    ISS --> RET["Return Books / Fines<br/>TC-LIB-013"]

    STU --> TRP["Transport: Vehicles + Drivers + Routes<br/>TC-TRP-002 / 006 / 008"]
    TRP --> TRA["Assign Student to Route<br/>TC-TRP-010"]

    STAFF --> PR["Payroll: Components + Structures<br/>TC-PAY-002 / 003"]
    PR --> RUN["Generate Payroll Run<br/>TC-PAY-005"]
    RUN --> APV["Approve + Payslip<br/>TC-PAY-011 / 013"]

    %% End-to-end + reports run AFTER the operations layer
    PAY --> RPT["Reports + Dashboard validation<br/>TC-DASH-001 etc."]
    ATT --> RPT
    RC --> RPT
    APV --> RPT
```

The diagram is dense — that's the point. Most tests sit downstream of
**3-4 setup steps**. Skip those and you'll be blocked instantly.

---

## Per-tester daily plan

### Tester 1 (School-A — Onboarding + Academics)

**Day 1 (morning):** Day-1 checklist from `02-getting-started.md`.

**Day 1 (afternoon) — Foundations:**
1. `TC-AUTH-001` to `TC-AUTH-061` — login flows (skip parent/student/driver cases).
2. `TC-ACAD-001` — create academic year 2026-27.
3. `TC-ACAD-006` to `TC-ACAD-008` — create at least 3 classes + 1 section per class.
4. `TC-ACAD-010` to `TC-ACAD-012` — create subjects + map to classes.

**Day 2 — Structure complete:**
5. `TC-ACAD-013` to `TC-ACAD-016` — boards / streams / calendar / timetable.
6. `TC-ROLE-001` to `TC-ROLE-040` — roles & permissions (using just the admin
   account, no need for other personas yet for most cases).

**Day 3-5:** Run the deepening cases for Academics + Roles. Then move into
Students with admission test cases.

### Tester 2 (School-A — Staff + Permissions + Daily Ops)

**Day 1:** Day-1 checklist + login flow.

**Day 1 afternoon — Staff onboarding:**
1. Once Tester 1 has created class/section/subject, you can onboard staff.
2. `TC-STAFF-001` to `TC-STAFF-015` — base staff onboarding flows.
3. Onboard: 1 principal, 1 accountant, 1 librarian, 2 teachers.
4. Sign in as each (using their phone OTP) — confirm sidebar permissions.

**Day 2-3:**
5. `TC-STAFF-016` to `TC-STAFF-065` — deepening staff cases.
6. `TC-ROLE-041` to `TC-ROLE-070` — escalation + system-role + assignment.
7. Once teachers are assigned to sections (Tester 1 should have done this),
   start attendance daily-mark: `TC-ATT-001` to `TC-ATT-060`.

**Day 4-5:** Homework + Leaves. These need the teacher + section setup
already in place.

### Tester 3 (School-B — Onboarding + Exam cycle)

Same as Tester 1 + Tester 2's School-A flow, but on **School-B**. Two
testers, two empty schools, same workbook IDs. Cross-compare results with
Testers 1+2 at end of each day.

**After foundations (Day 2-3):** start the Exam pipeline.
1. `TC-EXAM-001` — create exam.
2. `TC-EXAM-002` — add schedules per subject.
3. `TC-EXAM-004` — publish.
4. `TC-EXAM-013` — generate hall tickets (this tests the >25-student async path).
5. `TC-EXAM-005` — enter marks (need students admitted first; coordinate with Tester 4 of School-B).
6. `TC-EXAM-008` — lock marks.
7. `TC-EXAM-019` to `TC-EXAM-022` — report cards.

### Tester 4 (School-B — Finance + Transport + Library + Reports)

**Day 1:** Day-1 checklist.

**Day 2-3:** Finance setup (depends on Tester 3 having admitted students):
1. `TC-FIN-001` — create fee structure.
2. `TC-FIN-003` — generate invoices.
3. `TC-FIN-005` — record cash payments.
4. `TC-FIN-018` — online payment (Razorpay test mode).

**Day 4-7:** Transport, Library, Inventory, Communication.

**Day 8-10:** Reports + Dashboard validation (all upstream data should be
flowing by now).

---

## Prerequisite-aware checklist

Use this checklist as a "is this test ready to run" gate:

```mermaid
flowchart TD
    T["Picked a test case to run"] --> Q1{"Does it mention<br/>Sign in as <persona>?"}
    Q1 -- Yes --> Q1a{"Is that persona onboarded<br/>+ assigned (if teacher)?"}
    Q1a -- No --> X1["BLOCKED — onboard the persona first<br/>(see 03-persona-setup.md)"]
    Q1a -- Yes --> Q2

    Q1 -- No --> Q2{"Does it mention a class /<br/>section / subject?"}
    Q2 -- Yes --> Q2a{"Does that entity exist?"}
    Q2a -- No --> X2["BLOCKED — create entity first"]
    Q2a -- Yes --> Q3
    Q2 -- No --> Q3

    Q3{"Does it mention a student?"}
    Q3 -- Yes --> Q3a{"Is at least 1 student<br/>admitted in the right year/class?"}
    Q3a -- No --> X3["BLOCKED — admit student first"]
    Q3a -- Yes --> Q4
    Q3 -- No --> Q4

    Q4{"Does it mention an invoice /<br/>fee structure / payment?"}
    Q4 -- Yes --> Q4a{"Is fee structure created<br/>+ invoice generated?"}
    Q4a -- No --> X4["BLOCKED — create fee structure first"]
    Q4a -- Yes --> R["READY TO RUN"]
    Q4 -- No --> R

    style X1 fill:#f4d7d7
    style X2 fill:#f4d7d7
    style X3 fill:#f4d7d7
    style X4 fill:#f4d7d7
    style R fill:#dbf4dd
```

Apply this gate to every test case. If you hit a blocker, follow the **How to
handle blocked tests** section below.

---

## How to handle blocked tests

When a test is blocked because its prerequisites aren't met:

```mermaid
flowchart TD
    B["Test is BLOCKED"] --> A1{"Is the prerequisite<br/>another test case?"}
    A1 -- Yes --> A2{"Has that test case<br/>passed yet?"}
    A2 -- Yes --> A3["Run the test"]
    A2 -- No --> A4{"Is the prerequisite test<br/>assigned to YOU?"}
    A4 -- Yes --> A5["Run the prerequisite first.<br/>Mark this one as 'Blocked'<br/>with note: 'Waiting on TC-XXX-YYY'"]
    A4 -- No --> A6["Ping the responsible tester.<br/>Mark this one as 'Blocked'<br/>with note: 'Waiting on Tester N to run TC-XXX-YYY'"]
    A1 -- No --> A7{"Is the prerequisite a<br/>setup step (eg. CEO must<br/>provision a number)?"}
    A7 -- Yes --> A8["Mark as 'Blocked' with note:<br/>'Need provisioning from CEO'<br/>Move to next test"]
    A7 -- No --> A9["Read 05-troubleshooting.md"]
```

**Important:** Marking as "Blocked" is FINE — it's a valid status. Don't
fake a Pass to avoid the awkwardness. Block what's blocked; move on.

---

## End-of-day routine

Every day before signing off:

1. **Save the workbook** (Ctrl+S). Verify it actually saved.
2. **Send a status update** to the group chat:
   ```
   Day N — Tester {your name} — School {A/B}
   Cases run today: {N}
   Pass: {X}    Fail: {Y}    Blocked: {Z}
   Top 3 bugs logged: {Bug IDs}
   Tomorrow plan: {Module(s)}
   Need from team: {anything blocking you}
   ```
3. **Cross-check the Run Summary sheet** — auto-rolling counts should
   match what you ran.
4. **Confirm with the parallel-school tester** if any tests passed for them
   that you failed on (environment-specific bug signal).
5. **Note any blockers** in tomorrow's plan so you can unblock first thing
   in the morning.

---

## TL;DR

1. Run tests in **dependency order**: Foundations → Structure → People → Operations → Reports.
2. The dependency graph above is your map. Print it.
3. Before running ANY test, check the prerequisite-aware checklist.
4. Blocked is a valid status — don't fake Pass to avoid awkwardness.
5. Cross-check daily with the parallel-school tester.
6. The 4-week timeline is aggressive — 5-6 weeks is realistic with bug cycles.

Next: `05-troubleshooting.md` — your reference when something goes wrong
during execution.
