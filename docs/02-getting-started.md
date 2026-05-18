# Getting Started — Tester Day-1 Guide

Welcome to the Intants ERP master test plan. This document is your **first
stop** before opening the workbook. Read it end-to-end once — it saves you
hours of confusion later.

---

## Table of Contents

1. [What you received](#what-you-received)
2. [The three schools](#the-three-schools)
3. [Tester assignments](#tester-assignments)
4. [How login actually works](#how-login-actually-works)
5. [Your very first login](#your-very-first-login)
6. [Workbook tour](#workbook-tour)
7. [Day-1 checklist](#day-1-checklist)
8. [Communication channels](#communication-channels)

---

## What you received

| Item | Where | Purpose |
|---|---|---|
| `Intants-ERP-Master-Test-Plan.xlsx` | `qa-test-plan/output/` | The test cases — 1836 of them |
| `01-test-plan-design.md` | `qa-test-plan/docs/` | Methodology + 20-lens taxonomy + execution rules |
| `02-getting-started.md` | `qa-test-plan/docs/` | This file — your Day-1 guide |
| `03-persona-setup.md` | `qa-test-plan/docs/` | Step-by-step creation of each login |
| `04-execution-guide.md` | `qa-test-plan/docs/` | Suggested order + dependencies |
| `05-troubleshooting.md` | `qa-test-plan/docs/` | When things go wrong |
| Your assigned credentials | Sent separately by CEO | Phone number + initial OTP/PIN |
| Web app URL | Sent separately | e.g. `https://app.intants.in` |

---

## The three schools

You are NOT all testing the same tenant. There are three distinct schools
provisioned for this exercise. Knowing which one you're on matters for every
test case.

```mermaid
flowchart TD
    A["Intants ERP Platform"] --> B["School-A (empty)"]
    A --> C["School-B (empty)"]
    A --> D["School-C (seeded with AY 2024-25 demo data)"]

    B --> B1["Pre-seeded: 1 admin only"]
    B --> B2["Testers 1 + 2"]
    B --> B3["Use case: build school from zero"]

    C --> C1["Pre-seeded: 1 admin only"]
    C --> C2["Testers 3 + 4"]
    C --> C3["Use case: build school from zero (parallel comparison with A)"]

    D --> D1["Pre-seeded: 247 students, 24 staff, 1100 invoices, 62k attendance rows"]
    D --> D2["CEO / Product owner tests this"]
    D --> D3["Use case: data-heavy + historical scenarios"]
```

### Why two empty schools running in parallel?

If Tester 1 (School-A) reports **Pass** on a test but Tester 3 (School-B)
reports **Fail** on the same test — the bug is **environment-specific**
(perhaps a Redis cache issue, a stuck migration, dirty data). If BOTH testers
fail — it's a **real bug** in the code. Two independent runs give us this
signal cheaply.

---

## Tester assignments

| Tester | School | Primary focus | Modules covered |
|---|---|---|---|
| **Tester 1** | School-A | Onboarding + early academics | Auth, Academics (years/classes/sections/subjects), Students admit + lifecycle, Roles |
| **Tester 2** | School-A | Staff + permissions + day-to-day | Staff onboarding, Roles & Permissions, Attendance daily-mark, Homework, Leaves |
| **Tester 3** | School-B | Onboarding + exam cycle | Auth, Academics, Students, Exams (schedules/marks/hall tickets/report cards) |
| **Tester 4** | School-B | Finance + transport + library + reports | Finance, Payments, Transport, Library, Inventory, Communication, Reports |

Both empty-school pairs (Testers 1+2 on School-A, Testers 3+4 on School-B) run
the **same workbook IDs**. The Cross-school comparison happens at the
Pass/Fail level.

---

## How login actually works

This is the **most important section in this document**. Many testers will
hit a wall here if they don't read it.

### Three different login mechanisms

```mermaid
flowchart LR
    L["Web /login page"] --> A["Tab 1: Phone + OTP"]
    L --> B["Tab 2: Phone + PIN"]
    L --> C["Tab 3: Email + Password"]

    A --> A1["Used by: ALL staff personas<br/>(default + first-time login)"]
    A --> A2["Endpoint: POST /auth/send-otp<br/>then POST /auth/verify-otp"]

    B --> B1["Used by: returning users<br/>who already set a PIN"]
    B --> B2["Endpoint: POST /auth/login-with-pin"]

    C --> C1["Used by: ADMIN ONLY<br/>(fallback if OTP unavailable)"]
    C --> C2["Endpoint: POST /auth/admin-email-login"]

    style A fill:#dbf4dd
    style B fill:#dbeaf4
    style C fill:#f4ebdb
```

### Why Phone + OTP is default

When the admin onboards a new staff member (teacher, principal, accountant),
the backend writes `passwordHash: 'OTP_ONLY'` on that user. Translation: the
staff member has **no password yet**. Their entry point is always OTP on
their registered phone number.

After the first successful OTP login, the user can **set a 4-6 digit PIN** for
faster subsequent logins. PIN is a convenience layer over the same account —
not a separate account.

### Email + password is admin-only

The `admin-email-login` endpoint exists for the rare case where SMS isn't
delivering OTPs. Only users with the `admin` (or super-admin / principal /
owner) role can use this path. Teachers can't. Parents can't.

### Parent / Student / Driver login

**These three personas have NO web login at all.** They sign in only via the
mobile app:
- Parents → mobile via Phone + OTP (or Phone + PIN)
- Students → mobile via `POST /auth/student-login` (username + password)
- Drivers → mobile via Phone + OTP

The web test plan **does not include** test cases that require these
personas to log in. Don't try.

---

## Your very first login

You are **Tester 1** assigned to **School-A**. The CEO has shared a phone
number and an initial OTP/PIN. Do this:

```mermaid
sequenceDiagram
    actor T as Tester (you)
    participant W as Web app
    participant API as Backend
    participant SMS as MSG91 SMS

    T->>W: Open https://app.intants.in/login
    W-->>T: Login page renders
    Note over T,W: Tab "Phone + OTP" selected
    T->>W: Enter phone number (the one CEO gave you)
    T->>W: Click "Send OTP"
    W->>API: POST /auth/send-otp { phone }
    API->>SMS: Dispatch OTP to phone
    SMS->>T: 6-digit OTP delivered to your phone
    T->>W: Enter the 6-digit OTP
    T->>W: Click "Verify"
    W->>API: POST /auth/verify-otp { phone, otp }
    API-->>W: 200 OK + sets httpOnly cookies
    W-->>T: Redirect to /dashboard
    Note over T,W: You're now signed in as ADMIN of School-A
```

### What if you don't receive the OTP?

1. **Wait 30 seconds.** SMS can be delayed.
2. **Check your spam folder** if your phone has SMS spam filtering.
3. **Click "Resend OTP"** — you can request a fresh one after 30 seconds.
4. **Confirm the phone number is correct** — copy-paste, don't retype.
5. **If still nothing after 2 minutes** → ping the CEO on the agreed channel.
   They can issue a manual OTP override or use the `admin-email-login` path.

### After your first login

Set a PIN immediately so you don't have to wait for an OTP every time:

1. Click your name in the top-right header → **Profile**
2. Find the **PIN** section
3. Enter a 4-6 digit PIN (avoid `0000`, `1111`, `1234`)
4. Re-enter to confirm
5. Save

Now your next login can use Phone + PIN — instant, no SMS wait.

---

## Workbook tour

Open `Intants-ERP-Master-Test-Plan.xlsx`. You'll see 5 sheets at the bottom.
Here's what each one does:

```mermaid
flowchart TD
    WB["Intants-ERP-Master-Test-Plan.xlsx"] --> S1["Sheet 1: Cover"]
    WB --> S2["Sheet 2: Test Cases"]
    WB --> S3["Sheet 3: Bug Tracker"]
    WB --> S4["Sheet 4: Run Summary"]
    WB --> S5["Sheet 5: Coverage Matrix"]

    S1 --> S1A["Environment info, tester assignments,<br/>severity/priority definitions,<br/>execution rules"]

    S2 --> S2A["The 1836 test cases.<br/>Filter to your assigned modules.<br/>Fill Status + Actual Result + Bug ID."]

    S3 --> S3A["50 empty rows to log defects inline.<br/>One row per bug. Linked from Test Cases by Bug ID."]

    S4 --> S4A["AUTO-CALCULATED from Status column.<br/>Pass/Fail counts by module + priority.<br/>Pass-rate %."]

    S5 --> S5A["AUTO-CALCULATED grid of modules × personas.<br/>Shows where coverage is thick vs thin."]
```

### Sheet 2 — Test Cases — column-by-column

| Column | What you do |
|---|---|
| A — Test ID | Don't edit. Reference key. |
| B-M — Read-only context | Module, sub-module, title, persona, environment, preconditions, steps, expected result, priority, severity, type. **Don't edit any of these.** |
| N — Assigned Tester | Filled by your manager / CEO. Confirm your name is here. |
| **O — Status** | You fill: **Not run / Pass / Fail / Blocked / Skipped** |
| **P — Actual Result** | If Fail: describe exactly what you saw. If Pass: leave blank. |
| **Q — Bug ID** | If Fail: link to the Bug Tracker row ID. |
| **R — Date Tested** | When you ran the case. |
| **S — Browser / Device** | Chrome 119 / Edge 120 / Firefox 122 / etc. |
| **T — Notes** | Free text for context the developer might need. |

### Filter to your assignment

Don't try to run all 1836 cases. Filter Sheet 2 to your assigned modules:

```
1. Click cell B1 ("Module").
2. Data → Filter (Ctrl+Shift+L on Windows, Cmd+Shift+L on Mac).
3. Click the dropdown arrow on Module column.
4. Pick your modules (e.g. Tester 1 picks: Auth, Academics, Students, Roles).
5. Sort by Priority (P0 first).
```

You should now see ~400-600 rows, not 1836.

---

## Day-1 checklist

Print this. Tick as you go.

- [ ] Read this entire `02-getting-started.md`
- [ ] Read `01-test-plan-design.md` (especially section 6 — the 20-lens taxonomy)
- [ ] Read `03-persona-setup.md` — you'll need it within an hour of starting
- [ ] Read `05-troubleshooting.md` — bookmark for later
- [ ] Confirm with CEO: which school you're on (A, B, or C)
- [ ] Confirm with CEO: your phone number is registered
- [ ] Web URL works in your browser
- [ ] First login succeeds via Phone + OTP
- [ ] PIN set on your profile (so you don't wait for OTPs every login)
- [ ] Workbook opens cleanly; you can filter Sheet 2 to your modules
- [ ] Cover sheet read; tester assignments confirmed
- [ ] Bug Tracker sheet — note the column layout
- [ ] Run the FIRST test case (`TC-AUTH-001` — Login page loads without console errors)
- [ ] Verify Run Summary sheet auto-updates after you mark a Pass / Fail
- [ ] Confirm the communication channel (Slack? WhatsApp? Email?) with CEO

When all 13 boxes are ticked, you're ready for Day-2.

---

## Communication channels

| Channel | When to use |
|---|---|
| Direct message to CEO | Blocker — you literally cannot proceed. Escalate immediately. |
| Group chat with other 3 testers | "I see this — do you?" Cross-checks between empty schools. |
| Group chat with developer(s) | When you log a bug. Tag the dev who owns that module. |
| Bug Tracker sheet | Source of truth. Every bug goes here too, not just in chat. |

**Never** report a Fail only in chat without logging it in the Bug Tracker.
The chat will be lost in 48 hours. The workbook is permanent.

---

## What to do tomorrow (Day-2 preview)

Once you've completed Day-1 onboarding, your Day-2 work is:

1. Run all `TC-AUTH-*` cases assigned to you.
2. Move to academics setup cases (year, class, section, subjects) — these
   unlock everything else.
3. Once academics are set up, start onboarding the test personas you'll need
   (teacher, principal, etc.) — see `03-persona-setup.md` for the exact
   steps.

The next document — `03-persona-setup.md` — is the one you read NEXT.

---

## TL;DR

1. Three schools exist. You're assigned one. Confirm with CEO.
2. Login = Phone + OTP (then PIN after first login).
3. Only the **admin** account exists at start in empty schools. You ARE the admin.
4. To test "Teacher logs in" you must FIRST onboard a teacher — see `03-persona-setup.md`.
5. Filter the workbook to your assigned modules. Don't run all 1836.
6. Log every Fail in the Bug Tracker sheet. Chat is not durable.
