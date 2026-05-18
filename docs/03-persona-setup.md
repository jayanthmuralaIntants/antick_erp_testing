# Persona Setup — How to Create Every Login You Need

When you start, the only account that exists in your empty school is the
**admin** (you). To test any other persona — teacher, principal,
accountant, librarian, etc. — you have to **onboard them first**. This
document explains how, step by step, for every persona.

---

## Table of Contents

1. [Why this matters](#why-this-matters)
2. [The auth model in plain words](#the-auth-model-in-plain-words)
3. [Persona mind map](#persona-mind-map)
4. [The onboarding pipeline](#the-onboarding-pipeline)
5. [Per-persona setup](#per-persona-setup)
   - [Principal](#principal)
   - [Vice Principal / Owner / Coordinator](#vice-principal--owner--coordinator)
   - [Accountant](#accountant)
   - [Fee Collector](#fee-collector)
   - [Librarian](#librarian)
   - [Teacher (Subject Teacher)](#teacher-subject-teacher)
   - [Class Teacher](#class-teacher)
   - [General Staff](#general-staff)
6. [The OTP flow in detail](#the-otp-flow-in-detail)
7. [The PIN flow in detail](#the-pin-flow-in-detail)
8. [Test phone numbers — coordination](#test-phone-numbers--coordination)
9. [Common mistakes](#common-mistakes)

---

## Why this matters

A test case like *"Teacher marks attendance for their section"* assumes a
teacher account exists. In your empty school, **no teacher exists yet**.
Trying to run that test without first onboarding the teacher will block
you immediately.

The right reading order is:

```
Admin (you) → onboards teacher → teacher signs in → teacher tests their flow
```

You have to be the **enabler** before you can be the **observer**.

---

## The auth model in plain words

```mermaid
flowchart TD
    Start["Web app /login page"] --> Q1{"Have you logged in here before?"}
    Q1 -- No --> OTP["Use Phone + OTP tab"]
    Q1 -- Yes & PIN set --> PIN["Use Phone + PIN tab (fast)"]
    Q1 -- Yes & no PIN --> OTP

    OTP --> OTP1["Enter phone number"]
    OTP1 --> OTP2["Click Send OTP"]
    OTP2 --> OTP3["6-digit OTP arrives via SMS"]
    OTP3 --> OTP4["Enter OTP, click Verify"]
    OTP4 --> OK["Signed in"]

    PIN --> PIN1["Enter phone number"]
    PIN1 --> PIN2["Enter your PIN"]
    PIN2 --> PIN3["Click Login"]
    PIN3 --> OK

    OK --> Profile["Optional: set PIN if not already<br/>(Profile → PIN section)"]
```

### Critical facts about the auth model

1. **No user is given a password during onboarding.** The backend writes
   `passwordHash: 'OTP_ONLY'`. The phone OTP IS the credential.
2. **PIN is set by the user themselves**, AFTER their first OTP login.
   The admin cannot set it for them.
3. **Email + password works ONLY for admin**, via `admin-email-login`.
   Teachers and other staff have no email-password path.
4. **Parents, students, drivers** sign in only on mobile — NOT web.

---

## Persona mind map

Every persona who can sign in to the WEB app, grouped by what they do:

```mermaid
mindmap
  root((Web app personas))
    Leadership
      admin
      principal
      vice_principal
      owner
      coordinator
    Finance
      accountant
      fee_collector
    Library
      librarian
    Teaching
      teacher
      subject_teacher
      class_teacher
    General
      staff
    Public
      unauthenticated
        (login page only)
```

**Not on web (mobile-only):** parent, student, driver.

---

## The onboarding pipeline

Every staff persona follows the same sequence. The admin is the actor.

```mermaid
flowchart LR
    A["Admin signs in"] --> B["Navigate to /staff"]
    B --> C["Click + Onboard Staff"]
    C --> D["Fill form: name, phone, email,<br/>designation, department, joining date,<br/>role(s) to assign"]
    D --> E["Submit"]
    E --> F["BE creates: GlobalUser + tenant User<br/>+ Staff + UserRole rows"]
    F --> G["passwordHash = 'OTP_ONLY'<br/>(no password set)"]
    G --> H["Welcome notification dispatched<br/>(SMS + push if registered)"]
    H --> I["Admin shares the phone number<br/>with the actual person"]
    I --> J["Person opens /login"]
    J --> K["Enters phone, gets OTP, signs in"]
    K --> L["Sets PIN for fast re-login (recommended)"]
```

For testers playing multiple personas, **you ARE the actual person** in
step (i)-(l). You use a different phone number per persona (or rotate the
same one — see [Test phone numbers](#test-phone-numbers--coordination)).

---

## Per-persona setup

For each role below: who they are, the prerequisites, the exact admin
steps to onboard them, and how they log in for the first time.

### Principal

**Who they are:** Top of the school hierarchy. Full-access. Can review +
approve leave / payroll / admissions. Sometimes also approves report cards.

**Prerequisites:** Academic year must exist (created by admin). No other
prereqs.

**Onboarding steps (admin does this):**

1. Navigate to `/staff`.
2. Click **+ Onboard Staff**.
3. Fill the form:
   - First name: e.g. `Test`
   - Last name: e.g. `Principal`
   - Phone: a real phone number you control (you'll receive the OTP here)
   - Email: optional but recommended for fallback
   - Designation: `Principal`
   - Department: leave blank or `Administration`
   - Date of joining: today
   - **Role(s)**: tick `principal`
4. Click **Submit**.
5. Confirm in `/staff` that the new row appears with role `principal`.

**First-time login (you, playing the principal):**

1. Sign OUT of the admin session (top-right user menu).
2. Click **Login** on the public landing page (or go to `/login`).
3. **Phone + OTP** tab — enter the principal's phone number.
4. **Send OTP**.
5. OTP arrives on your phone (same phone you used to onboard).
6. Enter the OTP → click **Verify**.
7. You're now signed in as the principal. Dashboard shows principal-scoped
   widgets (often identical to admin since principal is a full-access role).
8. (Optional) Set a PIN under Profile so subsequent logins skip the OTP.

**To switch back to admin:** sign out, sign back in with the admin's phone +
OTP. The cookies are persona-specific.

---

### Vice Principal / Owner / Coordinator

Same as principal. These are all **full-access** roles per the bootstrap
catalogue. Onboarding form is identical — just tick a different role.

**One difference:** the `owner` role typically maps to the **school founder /
board member** and has the highest precedence in the role-priority list (see
`src/core/constants/roles.enum.ts:ROLE_PRIORITY`). For testing, treat all
four (admin, principal, vice_principal, owner, coordinator) as
interchangeable full-access personas.

---

### Accountant

**Who they are:** Owns finance. Sees invoices, payments, refunds, expenses,
budgets, payroll. Cannot manage students or roles.

**Prerequisites:** Academic year + fee structures (created by admin).

**Onboarding steps:**

1. `/staff` → **+ Onboard**.
2. Form:
   - Name + phone (real phone)
   - Designation: `Accountant`
   - Department: `Finance`
   - Joining date: today
   - **Roles**: tick `accountant`
3. Submit.

**First login + verification:**

1. Sign out → sign in via Phone + OTP using accountant's phone.
2. Confirm sidebar shows: **Finance**, **Payments**, **Payroll**, **Reports**
   (finance-related), **Dashboard**.
3. Sidebar does NOT show: Settings → Roles, Platform, Staff editing.
4. Try clicking `/students` — should be **read-only** or **denied** depending
   on the role's exact permissions (verify in the test case).

---

### Fee Collector

**Who they are:** Subset of finance — only collects payments + prints
receipts. Cannot create invoices, cannot view full reports.

**Prerequisites:** Academic year + students + invoices (so there's something
to collect against).

**Onboarding steps:** Same as accountant, but role = `fee_collector`.

**First login:** Confirm sidebar shows only **Fees → Collect Payment** and
the Dashboard. NO access to expenses, budgets, payroll, advanced reports.

---

### Librarian

**Who they are:** Owns library — books, members, issues, returns, fines.
Cannot do anything outside library.

**Prerequisites:** None for onboarding. To test issue/return flows, students
must exist (so they can be library members).

**Onboarding steps:**

1. `/staff` → **+ Onboard**.
2. Designation: `Librarian` | Department: `Library` | Role: `librarian`.
3. Submit.

**First login:** Confirm sidebar shows **Library** with all sub-tabs (Books,
Members, Issues, Returns, Fines, Reports). NO sidebar items outside library
(no Finance, no Roles, no Staff).

---

### Teacher (Subject Teacher)

**Who they are:** Teaches one or more subjects in one or more sections.
Marks attendance for their classes, enters marks, assigns homework.

**Prerequisites — IMPORTANT:**
1. Academic year exists.
2. Classes + sections exist.
3. Subjects exist + mapped to classes.
4. Teacher must be assigned via `/academics/teacher-assignments` AFTER
   onboarding, or marks/attendance flows will return "you don't teach this
   section".

```mermaid
flowchart LR
    A1["Admin: create AY"] --> A2["Admin: create classes"]
    A2 --> A3["Admin: create sections"]
    A3 --> A4["Admin: create subjects"]
    A4 --> A5["Admin: map subjects to class"]
    A5 --> A6["Admin: onboard teacher (this step)"]
    A6 --> A7["Admin: assign teacher to (section, subject)<br/>via /academics/teacher-assignments"]
    A7 --> A8["Teacher signs in"]
    A8 --> A9["Teacher can now enter marks + mark attendance"]
```

**Onboarding steps:**

1. `/staff` → **+ Onboard**.
2. Designation: `Teacher` | Department: e.g. `Mathematics` | Role: `teacher`
   (or `subject_teacher`).
3. Submit.

**Teacher assignment step (separate, after onboarding):**

4. Navigate to `/academics/teacher-assignments` (or open the section detail
   page → Teachers tab — UI varies).
5. Pick: section, subject, teacher → assign.
6. Save.

**First login:**
1. Sign out → sign in via Phone + OTP using teacher's phone.
2. Confirm sidebar shows: Dashboard, **Attendance** (only their sections),
   **Exams** (only their schedules), **Homework**, **Leaves** (own), **Notice
   board** (read).
3. NOT visible: Staff, Finance, Roles, Settings → admin items.

**Common gotcha:** If you onboard the teacher but skip step 4-6 (assignment),
the teacher can sign in but every attendance / marks page will show "no
sections" / "no subjects". Always do BOTH onboarding AND assignment.

---

### Class Teacher

**Who they are:** Teacher who also owns a section. Marks daily attendance
for their section, approves student leaves, sees the full roster.

**Prerequisites:** Same as Teacher + the section to be the class teacher of.

**Onboarding steps:** Same as Teacher above, BUT additionally:

4. After teacher assignment (or instead of it, depending on UX), navigate
   to the section detail page → click **Assign Class Teacher** → pick the
   teacher you just onboarded.
5. The teacher now has `class_teacher` role automatically (per the
   tenant-bootstrap behaviour).

**First login:** Confirm Dashboard now shows their section as a primary card
("Class V-A — 28 students"). Attendance page defaults to that section.

---

### General Staff

**Who they are:** Catch-all for admin staff who aren't in any specific
category — receptionists, peons, transport staff, etc. Limited access —
mostly read-only.

**Onboarding steps:** Same form, role = `staff`.

**Permissions:** Very minimal. Sidebar shows Dashboard + their own profile.
Useful for negative testing ("staff cannot do X").

---

## The OTP flow in detail

```mermaid
sequenceDiagram
    actor User as Person logging in
    participant Web
    participant API as POST /auth/send-otp
    participant Redis
    participant SMS as MSG91 SMS
    participant Phone as User phone

    User->>Web: Enter phone, click Send OTP
    Web->>API: { phone: "+919..." }
    API->>API: Generate 6-digit OTP
    API->>Redis: Store hashed OTP, TTL 5 min
    API->>SMS: Dispatch SMS
    SMS->>Phone: "Your Intants OTP is 482093"
    API-->>Web: 200 OK { sent: true }
    Web-->>User: Show OTP input field

    User->>Phone: Read OTP
    User->>Web: Enter OTP, click Verify
    Web->>API: POST /auth/verify-otp { phone, otp }
    API->>Redis: Look up stored OTP
    API->>API: Compare (timing-safe)
    alt OTP matches
        API->>API: Issue JWT (15-min access + 30-day refresh)
        API-->>Web: 200 OK + httpOnly cookies
        Web-->>User: Redirect to /dashboard
    else OTP wrong / expired
        API-->>Web: 401 Invalid OTP
        Web-->>User: "Invalid or expired OTP — try again"
    end
```

### Rate limits

- `send-otp`: 5 requests per 5 minutes per phone.
- `verify-otp`: 5 attempts per 5 minutes per phone (throttled in code at
  `auth.controller.ts:86`).
- After 5 failed verify attempts, you wait 5 minutes before retrying.

### OTP TTL

OTPs expire **5 minutes** after they're sent. If you wait too long and try
to verify, you get "Invalid or expired OTP" — request a fresh one.

---

## The PIN flow in detail

PIN is a convenience layer for returning users. **It doesn't replace the
account — it's a faster login on a known phone.**

### Setting a PIN (first time)

1. After your first OTP login, click your name (top-right) → **Profile**.
2. Find the **PIN** section.
3. Enter a 4-6 digit PIN. **Avoid `0000`, `1111`, `1234`** — the system
   may reject obviously weak PINs.
4. Re-enter to confirm.
5. Save. Toast: "PIN set."

The PIN is hashed and stored against your user. You can change or reset it
later.

### Logging in with PIN

1. `/login` → **Phone + PIN** tab.
2. Enter phone + PIN → click Login.
3. Instant — no SMS wait.

### Forgot PIN

1. `/login` → "Forgot PIN?" link.
2. Enter phone.
3. OTP arrives on phone.
4. Enter OTP + new PIN.
5. New PIN saved.

### PIN security

- Stored hashed (bcrypt-equivalent).
- After 5 wrong PIN entries, the account is **locked for 30 minutes** —
  user can still use OTP to log in during the lock.
- PIN is per-user, per-phone. Changing the phone number resets the PIN.

---

## Test phone numbers — coordination

You're going to be onboarding multiple personas. Each one needs a phone
number to receive OTPs.

### Options for the testing team

**Option A — One physical phone, many personas (recommended for solo testers):**
- Use the same phone number for all personas.
- The BE accepts this — one phone can map to MANY GlobalUser→School mappings.
- BUT: at signin time the BE has to pick which persona to "switch to" — UI
  shows a school + role selector.
- Pros: zero hardware cost.
- Cons: signing out between personas can be tedious.

**Option B — Distinct test phones (recommended for the team of 4 testers):**
- The CEO provisions distinct test phone numbers, one per persona to be
  onboarded. e.g. `+919XXXXX0001` = admin, `+919XXXXX0002` = test principal,
  etc.
- Each tester gets a few numbers.
- Pros: clean separation. Sign-in is unambiguous.
- Cons: hardware coordination.

**Option C — TextNow / Twilio test number for cheap virtual numbers:**
- Useful if test numbers run out.
- The CEO sets these up centrally.

Confirm with the CEO **on Day 1** which scheme is in play before you onboard
anyone.

---

## Common mistakes

| Mistake | What goes wrong | Fix |
|---|---|---|
| Onboarded teacher but skipped teacher-assignment step | Teacher signs in, sees "No sections" everywhere | Go to `/academics/teacher-assignments` and assign them to (section, subject) |
| Used the same phone for admin AND teacher | Both onboard but signin ambiguous | UI shows "you have multiple roles — pick which to enter as" |
| Onboarded with email but no phone | Cannot send OTP — login broken | Edit user, add phone, retry |
| Forgot to set Date of Joining | Some lifecycle tests reference joining date | Edit user, set date, retry |
| Created class teacher BEFORE creating the section | Section dropdown empty in class-teacher assignment | Create section first, then assign |
| Tried "Email + Password" tab as a teacher | Endpoint rejects (admin-only path) | Use Phone + OTP instead |
| OTP expired before entering | 5-min TTL passed | Click "Resend OTP" — get a fresh one |
| Two testers using same phone simultaneously | Second tester's OTP overwrites first | Coordinate timing, or use separate phones |
| Onboarded with `staff` role expecting full access | Limited sidebar, can't do anything useful | Re-assign role to `teacher` or `accountant` etc. |
| Tried to sign in as parent on web | Web has no parent login — that's by design | Skip — parent tests aren't in the web workbook |

---

## TL;DR

1. Only **admin** exists in your empty school. You ARE the admin.
2. Every other persona must be onboarded by the admin: `/staff` → **+ Onboard**.
3. Onboarding writes `passwordHash: 'OTP_ONLY'` — they log in via Phone + OTP.
4. Teachers need an EXTRA step: assign them to (section, subject) via
   `/academics/teacher-assignments`.
5. Class teachers need a section assignment via the section detail page.
6. Set a PIN after first OTP login — saves time on subsequent logins.
7. Parents / students / drivers can't sign in on web — skip those flows.

Next: read `04-execution-guide.md` for the recommended sequence of test
cases — which to run first, what blocks what, and how to avoid wasting time
on tests whose prerequisites haven't been set up yet.
