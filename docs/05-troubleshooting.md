# Troubleshooting Guide — When Things Go Wrong

This is your reference when test execution hits a snag. It covers the most
common failures, how to log bugs that developers can actually fix, and how
to decide when to escalate.

---

## Table of Contents

1. [The decision flowchart](#the-decision-flowchart)
2. [Common gotchas](#common-gotchas)
3. [Bug-logging template](#bug-logging-template)
4. [What makes a fix-able bug report](#what-makes-a-fix-able-bug-report)
5. [Severity + priority — pick correctly](#severity--priority--pick-correctly)
6. [Escalation ladder](#escalation-ladder)
7. [When tests disagree across schools](#when-tests-disagree-across-schools)
8. [Retest after fix protocol](#retest-after-fix-protocol)
9. [End-of-cycle sign-off](#end-of-cycle-sign-off)

---

## The decision flowchart

When ANY test produces an unexpected result, use this flowchart:

```mermaid
flowchart TD
    Start["Test ran. Result unexpected."] --> Q1{"Is the page broken /<br/>blank / 500 error?"}
    Q1 -- Yes --> S1["1. Open DevTools Console.<br/>2. Open Network tab.<br/>3. Note the failing request URL + status code."]
    S1 --> Q2{"Is the error a real bug<br/>or did you skip a prerequisite?"}

    Q1 -- No --> Q1a{"Does the result differ<br/>from Expected Result column?"}
    Q1a -- No --> P["PASS — fill Status: Pass<br/>and move on"]
    Q1a -- Yes --> Q2

    Q2 -- Real bug --> B1["Mark Status: FAIL<br/>Fill Actual Result<br/>Log bug in Bug Tracker"]
    Q2 -- Skipped prereq --> R1["Go back, run prereq test,<br/>then re-run this case"]

    B1 --> Q3{"Cross-school tester confirms<br/>the same Fail?"}
    Q3 -- Not yet --> Q3a["Ping parallel-school tester"]
    Q3a --> Q3b{"They reproduce?"}
    Q3b -- Yes --> B2["Real bug — confirmed.<br/>Bug Tracker severity = High or Critical"]
    Q3b -- No --> B3["Environment-specific bug.<br/>Severity = Medium<br/>Note: 'Only reproduces on School-{X}'"]

    Q3 -- Yes --> B2

    B2 --> Q4{"Is the bug blocking other tests?"}
    Q4 -- Yes --> E1["ESCALATE to CEO immediately"]
    Q4 -- No --> N["Continue testing other cases"]

    style P fill:#dbf4dd
    style B1 fill:#f4d7d7
    style B2 fill:#f4d7d7
    style E1 fill:#f4b8b8
    style R1 fill:#f4ebdb
```

---

## Common gotchas

These come up across testers. Skim them once — when you hit one, you'll
recognise it.

### Authentication & sessions

| Symptom | Likely cause | Fix |
|---|---|---|
| "Invalid OTP" even though I just got it | OTP TTL expired (5 min) | Request fresh OTP. Don't retype old one. |
| OTP never arrived | SMS provider delay OR wrong phone format | Wait 30s; click Resend; verify phone format is `+91XXXXXXXXXX` (no spaces) |
| Get logged out after ~15 minutes of work | Access token expired, refresh failed | Sign in again. Log a bug if it happens repeatedly. |
| "Account locked for 30 minutes" | 5+ wrong PIN attempts | Use OTP instead — PIN-lock doesn't affect OTP path |
| Multi-tab session expired in one tab only | Cookie cleared in one window | Refresh the affected tab — cookies sync |
| Signed in but sidebar shows wrong modules | Role assignment incomplete or stale Redis cache | Log out + log in again (cache clears). If still wrong, log bug. |

### Onboarding & setup

| Symptom | Likely cause | Fix |
|---|---|---|
| "Teacher" sidebar shows no sections | Teacher onboarded but not assigned via `/academics/teacher-assignments` | Go assign them. See `03-persona-setup.md` Teacher section. |
| Cannot pick a class while admitting student | No classes exist OR no sections under classes | Create class + section first. |
| "Subject not found" when creating exam schedule | Subject not mapped to class | Map subjects to class via `/academics/classes/{id}` → Manage Subjects |
| Fee structure dropdown empty | No fee structure for selected class | Create one first. |
| Cannot pick a payment for refund | Invoice was not paid yet, or already fully refunded | Pick a different one or pay first. |
| "Year frozen" 423 error | Trying to write to a frozen academic year | Either unfreeze (admin action) OR pick a different year |
| "School suspended" 403 | Subscription expired / school deactivated | Escalate to CEO immediately — entire school is non-functional |

### UI / rendering

| Symptom | Likely cause | Fix |
|---|---|---|
| Page renders blank, no errors | Wrong URL OR cache issue | Hard reload (Ctrl+Shift+R). If still blank, DevTools Console. |
| Console error: "Cannot find module" | Stale FE build (dev server didn't pick up change) | Refresh; if persists, dev needs to restart |
| Toast says "Saved" but data doesn't appear | Cache invalidation didn't fire | Refresh page. Log bug if reproducible. |
| Chart shows single dot / blank | Date range outside data window | Pick a year/range that has data. See dashboard month filter regression cases. |
| Table empty when you expect rows | Filter is too tight OR no data exists | Clear filters; verify data is there |
| PDF downloads blank | Backend template issue OR wrong examId | See `TC-EXAM-018` regression context. |

### Network / API

| Symptom | Likely cause | Fix |
|---|---|---|
| Network tab shows 401 on every API call | Session expired | Sign in again |
| 403 on a page you should have access to | Role missing the right permission | Check Settings → Roles, confirm permission matrix |
| 408 Request Timeout on bulk operation | Sync path took too long | If hall ticket gen → expected (async kicks in for >25 students). Refresh ticket list. |
| 500 Internal Server Error | Real server bug | Log with full network response body. Critical severity. |
| 429 Too Many Requests | Rate-limited | Wait 60 seconds, retry. Log if persistent. |
| 423 Locked | Trying to write to frozen year | See "Year frozen" gotcha above |

---

## Bug-logging template

When you mark a case as Fail, you MUST also log the bug in the Bug Tracker
sheet (Sheet 3 of the workbook). Use this template:

```
─────────────────────────────────────────────────────────────────────
Bug ID:           BUG-2026-XXXXXX  (sequential — pick next available)
Linked Test ID:   TC-XXX-NNN       (from the failing test)
Title:            One-sentence summary, action-verb first
                  Example: "Hall ticket bulk gen times out for 30-student class"
Module:           Auth / Students / Exams / etc. (match Test Case module)
Reporter:         Your name
Date:             YYYY-MM-DD
Severity:         Critical / High / Medium / Low (see definitions below)
Priority:         P0 / P1 / P2 / P3
Browser/Device:   Chrome 121 / Edge 122 / Firefox 123 / Safari 17 etc.
                  Include OS: Chrome 121 on Windows 11

Steps to reproduce:
  1. Open /exams
  2. Click "Generate hall tickets" on FA1 Sep 2026
  3. Wait for response

Expected (from test case):
  Within 2 seconds, response shows "queued: 30" and a toast appears.

Actual:
  After 30 seconds, browser shows 408 timeout. No toast.
  Refreshing the page shows the tickets WERE generated but with NO pdfUrl.

Screenshot/Recording link:
  {paste link to Google Drive / Slack / screenshot tool}

Console errors:
  (Paste from DevTools console)
  > POST /api/v1/exams/hall-tickets/generate/abc-123 408 (Timeout)
  > Error: Request took too long to process

Network response (status + body):
  Status: 408
  Body: { "code": "REQUEST_TIMEOUT", "message": "Request took too long..." }

Status: Open (will become Closed after dev fixes + retest)
Assignee: {dev who owns this module}
Notes: Reproduces 5/5 times. Sample exam ID: e376d863-...
─────────────────────────────────────────────────────────────────────
```

---

## What makes a fix-able bug report

A developer needs ALL of these to fix a bug:
1. **Exact reproduction steps** — copy-paste, not "I clicked around"
2. **Test data** — which student, which exam, which class
3. **Browser console output** — full error stack
4. **Network response** — status code + body for the failing API call
5. **Screenshot or screen-recording** — visual evidence
6. **Expected vs actual side-by-side**
7. **Reproducibility** — "happens every time" vs "happened once"
8. **Browser + OS** — Chrome 121 on Windows 11 (not just "Chrome")

Missing any of these → dev pings you back asking → cycle time doubles. Get
it right on the first log.

### Anti-patterns (don't do this)

- ❌ "It doesn't work"
- ❌ "Something broke"
- ❌ "I think it's a bug"
- ❌ "The screen looks weird"
- ❌ Logging in Slack only, not Bug Tracker
- ❌ Vague: "Try generating hall tickets, it fails"

### Patterns that work

- ✅ "Hall ticket bulk gen for `exam_id=e376d8…` (30 students in class V-A) returns 408 after 30s. Steps: 1, 2, 3..."
- ✅ "After admin signs in, sidebar shows Finance but clicking returns 403. Network: GET /finance/invoices → 403. Console: 'No permission'. /me/permissions shows finance bit missing."

---

## Severity + priority — pick correctly

Severity and priority confuse testers. They're different things.

### Severity = how bad the bug is

| Severity | Meaning | Examples |
|---|---|---|
| **Critical** | Production-down. Data loss. Security breach. | Cross-tenant data leak. Admin cannot log in. Payment captures but invoice doesn't update. |
| **High** | Core workflow broken. No clean workaround. | Hall ticket gen fails for entire class. Report card downloads blank. |
| **Medium** | Feature degraded. Workaround exists. | Chart shows single dot. Toast message wrong. PDF formatting off. |
| **Low** | Cosmetic. | Button alignment off by 2px. Footer text typo. |

### Priority = how soon to fix

| Priority | Run frequency | Examples |
|---|---|---|
| **P0** | Every test cycle. Smoke. | Login, payment, attendance, dashboard load. |
| **P1** | Every release candidate. | Most CRUD flows. |
| **P2** | Weekly during testing. | Edge cases, less-common scenarios. |
| **P3** | One-shot pre-launch. | A/B variations, nice-to-haves. |

**Common confusion:** "Low severity + P0 priority" is valid — a cosmetic bug
on the login page (which is a P0 smoke surface) needs fixing before launch
even though it's not critical.

---

## Escalation ladder

When and to whom you escalate:

```mermaid
flowchart TD
    Issue["Issue encountered"] --> Q1{"Is it blocking your<br/>current test execution?"}
    Q1 -- No --> Log["Log in Bug Tracker.<br/>Continue testing."]
    Q1 -- Yes --> Q2{"Can you skip to another<br/>test that's runnable?"}
    Q2 -- Yes --> Skip["Mark blocked test.<br/>Move to runnable one.<br/>Log Bug Tracker."]
    Q2 -- No --> Q3{"Is the issue Auth /<br/>environment / database?"}

    Q3 -- Yes --> E1["L1: Ping CEO immediately<br/>(may need infra restart)"]
    Q3 -- No --> Q4{"Has it been > 30 min<br/>and no team response?"}
    Q4 -- Yes --> E2["L2: Ping CEO + escalate to dev"]
    Q4 -- No --> Chat["Ping group chat with<br/>Bug Tracker link"]

    style E1 fill:#f4b8b8
    style E2 fill:#f4b8b8
```

### Who to ping

- **Tester group chat**: cross-check signals, "are you seeing this?"
- **Developer Slack channel + Bug Tracker**: most defect reports
- **CEO direct message**: Critical issues, infra-level problems, anything
  blocking the testing entirely

### What to send when escalating

```
🚨 BLOCKER — Tester {name} on School-{X}

What I tried:    {one sentence}
What happened:   {one sentence}
Bug Tracker:     {BUG-2026-XXXX link}
What I need:     {specific action, e.g. "DB reset for School-A"}
Blocking:        {how many other test cases are now blocked}
```

---

## When tests disagree across schools

Two empty schools = comparison data. When Tester 1 (School-A) and Tester 3
(School-B) get different results for the same test ID, here's what to do:

```mermaid
flowchart TD
    D["Tester 1 reports Pass<br/>Tester 3 reports Fail<br/>SAME test ID"] --> A1["Both testers cross-verify:<br/>did they run the exact same steps?"]
    A1 --> Q1{"Steps identical?"}
    Q1 -- No --> A2["Re-run with matching steps"]
    A1 -- Yes --> Q2{"Pre-existing data identical?"}
    Q2 -- No --> A3["Identify data drift.<br/>Note: 'Environment-specific'<br/>severity = Medium"]
    Q2 -- Yes --> A4["REAL environment-specific bug.<br/>Severity = High.<br/>Bug Tracker note: 'Reproduces on School-{X} only'"]

    A2 --> Q3{"Same result now?"}
    Q3 -- Yes --> A5["False alarm — close"]
    Q3 -- No --> Q2

    style A4 fill:#f4d7d7
```

---

## Retest after fix protocol

When a developer says "fixed", here's the retest workflow:

1. **Read the fix description** in the bug ticket — what changed?
2. **Identify any related test cases** beyond the one you originally failed.
   A fix often impacts neighbouring code.
3. **Re-deploy verification** — confirm dev pushed the fix to your test env.
4. **Run the original failing test**.
5. If Pass:
   - Update Status: Pass.
   - Update Date Tested.
   - Add note: "Retested after fix on YYYY-MM-DD".
   - Close bug ticket.
6. If still Fail:
   - Update Status: Fail (re-fail).
   - Add note: "Still failing after attempted fix on YYYY-MM-DD".
   - Re-open bug ticket. Provide new console + network output (the bug may
     have changed shape).
7. **Run 3-5 related cases** that might have been affected by the fix —
   look for unintended side-effects.

---

## End-of-cycle sign-off

When the testing window closes (end of week 4 / 5 / 6):

### Tester checklist

- [ ] Every assigned test case has a final Status (Pass / Fail / Blocked / Skipped — no "Not run")
- [ ] Every Fail has a Bug Tracker entry
- [ ] Every Blocked has a note explaining what's blocking it
- [ ] Every Skipped has a note explaining why it was skipped
- [ ] The Run Summary sheet auto-counts match your manual count
- [ ] All open bugs you logged have an Assignee
- [ ] All P0 / P1 bugs are CLOSED or marked "Won't fix this cycle" with explanation

### CEO/PM sign-off checklist

- [ ] P0 cases: 100% Pass rate (any Fail = block release)
- [ ] P1 cases: ≥ 95% Pass rate
- [ ] P2 cases: ≥ 85% Pass rate
- [ ] All Critical-severity bugs: closed
- [ ] All High-severity bugs: closed or accepted with workaround
- [ ] All Medium-severity bugs: triaged for next cycle
- [ ] Regression cases (the ~150 cases anchored to past bugs): 100% Pass

If sign-off criteria not met → another test cycle is required.

---

## Quick reference cheat sheet

Print this. Pin it.

| Situation | What to do |
|---|---|
| Test passes | Status = Pass. Date. Next test. |
| Test fails | Status = Fail. Actual Result. Bug ID. Console + Network. Screenshot. |
| Can't run prerequisite missing | Status = Blocked. Note "Waiting on TC-XXX-YYY". |
| Feature not enabled on subscription | Status = Skipped. Note "Module disabled in subscription". |
| Cross-school disagrees | Cross-verify steps. If genuine, severity High, note env-specific. |
| Total system down | Status all = Blocked. Direct message CEO. |
| OTP not arriving | Wait 30s, resend, verify phone format, after 2 min ping CEO. |
| 423 Year Frozen | Pick a different year OR unfreeze (admin). |
| 403 on a permission you should have | Sign out + in (cache). Then check Settings → Roles matrix. |
| 500 server error | Capture network body. Critical severity. |

---

## TL;DR

1. Test fails → log bug WITH console + network + screenshot + steps in Bug Tracker.
2. Severity = how bad. Priority = how urgent. They're different.
3. Cross-check with parallel-school tester before declaring real bug.
4. Blocked is a valid status. Don't fake Pass.
5. P0 bugs need 100% Pass for sign-off. No exceptions.
6. Retest immediately after dev claims fix; check related cases too.

These 4 docs (01-05) plus the workbook are the entire test plan. If you've
read them in order, you're ready to test.
