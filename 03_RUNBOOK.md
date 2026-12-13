# 03 — RUNBOOK: Step-by-Step Guide (2027–2028 Room Selection)

**How staff use this:** open a new chat in the Project, say the **Step ID** (for example "We're at P2-02"), and upload the files listed under **Required inputs**.

**How the assistant uses this:** for the step named, check every required input, check every blocking item against 07_DECISIONS_LOG.md, then produce only the listed outputs. If anything is missing or still open, stop and use the HUMAN INPUT NEEDED format.

Every step that touches students ends with a human sending something. The assistant never sends.

"Proposed" tasks come from Source A's "Proposed Internal Tasks" and are **not verified** (see 02_KNOWLEDGE_BASE.md).

---

## 2027–2028 key dates by step (Decisions Log D-006)

| Date (2027) | What happens | Steps |
|---|---|---|
| Not yet decided | Registration opens | P1-03 |
| Before spring break | Send the priority date reminder (spring break dates not yet recorded) | P2-01R |
| Mon Mar 15 | Priority date: accommodations, study abroad intent, housing exemptions. Falls during spring break; students can meet it in advance. | P2-01 |
| Before Thu Mar 25, 3:00 PM | Housing agreement reminders (date "X" not yet decided); registration-closing reminder (send date not yet decided) | P2-02, P2-03R |
| Thu Mar 25, 3:00 PM | All registration closes: housing agreement, configuration proposals, completed + ongoing semester review requests | P2-03 ends, P2-04 starts |
| Fri Mar 26 – Fri Apr 2 | Random draw order generated; draw order emails and configuration confirmations happen in this window (confirmation window not yet decided) | P3-01, P3-02 |
| By Mon Apr 5 | Selection start times announced | P3-03 |
| Before Tue Apr 6, 1:00 PM | Selection-day instructions and proxy reminder must reach students before the proxy form closes | P3-04 |
| Tue Apr 6, 1:00 PM | Proxy form closes | P3-05 |
| Wed Apr 7 | Selection Day | P4-01 to P4-03 |
| After Apr 7 | Reconciliation and final assignments | P5-01, P5-02 |
| Not yet decided | Dust settling period | P6-01, P6-02 |

The assistant uses these dates only as they appear in 07_DECISIONS_LOG.md. Anything marked "not yet decided" is blank there: stop and ask.

---

## Step index

| Step ID | Name | Phase | Template |
|---|---|---|---|
| NOW | What's next? (status and upcoming deadlines) | Any | — |
| S00 | Cycle setup check | Setup | — |
| P1-01 | Housing inventory checklist | 1 | — |
| P1-02 | Registration materials checklist | 1 | — |
| P1-03 | Registration-open announcement | 1 | T00 |
| P2-01 | Priority deadline tracking | 2 | — |
| P2-01R | Priority date reminder | 2 | T12 |
| P2-02 | Housing agreement reminder | 2 | T01 |
| P2-03 | Configuration submitted confirmation (sent automatically by Power Automate) | 2 | T02 |
| P2-03R | Registration closes soon reminder | 2 | T13 |
| P2-04 | Registration close review | 2 | — |
| P3-01 | Draw order and points emails | 3 | T03 |
| P3-02 | Confirm configurations (locked / void / rank update / new proposal) | 3 | T04, T05, T06, T07 |
| P3-03 | Pick times | 3 | T08 |
| P3-04 | Selection-day instructions and proxy reminder | 3 | T09 |
| P3-05 | Proxy roster | 3 | — |
| P4-01 | Selection-day setup and rosters | 4 | — |
| P4-02 | Selection-day running log | 4 | — |
| P4-03 | Regrouping and Remaining Triples record | 4 | — |
| P5-01 | Post-selection reconciliation | 5 | — |
| P5-02 | Final assignment confirmations | 5 | T10 |
| P6-01 | Dust settling notice | 6 | T11 |
| P6-02 | Dust settling request log | 6 | — |
| X-01 | Exception summary for the Director | Any | — |
| X-02 | Draft a Decisions Log entry | Any | — |

---

## NOW — What's next?
**When:** any time. Staff can start a chat with "NOW" or "What's next?". This is the step that keeps the cycle on track.
**Required inputs:** today's date (the assistant asks if it is not sure of it); 07_DECISIONS_LOG.md, including the Step progress table in section 7.
**Assistant outputs:**
- **Overdue:** steps whose date has passed but are not marked Done in section 7.
- **Due in the next 14 days:** each step, its date from the Decisions Log, and the files staff need to upload for it.
- **Blank dates or settings needed soon:** anything in sections 2–4 of the Decisions Log that a step in the next 30 days depends on.
- **Open questions needed soon:** open items that block a step in the next 30 days.
- A reminder to mark steps Done in section 7 and re-upload the Decisions Log.
**Blocking items:** none. The assistant uses only dates in the Decisions Log. If a step has no date, it says "date not decided" and does not guess one.
**Human checkpoints:** the assistant cannot send reminders on its own or see what staff did outside the chat. Staff put key dates in their own calendar and keep section 7 up to date.

---

## S00 — Cycle setup check
**When:** at the start of the cycle, and any time the Decisions Log is updated.
**Required inputs:** 07_DECISIONS_LOG.md (already in Project knowledge).
**Assistant outputs:**
- A table of every row in the Decisions Log's Cycle Dates (section 2), Selection Day schedule (section 3) and Communications settings (section 4) showing **Filled / Blank**, plus whether systems and file formats are still open (D-005, OPEN-G1).
- A count of open items in 06_OPEN_QUESTIONS.md, grouped by the phase they block, with the earliest-needed ones first.
**Blocking items:** none (this step reports gaps).
**Human checkpoints:** a staff member fills blanks in the Decisions Log and re-uploads it.

---

## P1-01 — Housing inventory checklist
**Source:** K3.1.
**Required inputs:** an inventory export or room list from the housing system (format TBD, [OPEN-G1]).
**Assistant outputs:**
- File check (rows, columns, duplicates, blanks).
- Counts by room type found in the file (standalone single, double, triple, 7-person suite, 8-person suite), using only the room-type values in the file. If the file's labels don't map clearly to these five types, ask.
- Proposed task checklist from K3.1, labelled "Proposed — not yet verified".
**Blocking items:** [MISSING PROCESS 1.1], 1.2, 1.3, 1.4, 1.5. The assistant must not decide which rooms are reserved, removed, or approved.
**Human checkpoints:** a person confirms which rooms are reserved for accommodations and which are removed; the final inventory is approved by [RESPONSIBLE: TBD — MISSING PROCESS 1.5].

## P1-02 — Registration materials checklist
**Source:** K3.2.
**Required inputs:** none required; optionally drafts of forms or the housing agreement.
**Assistant outputs:** the K3.2 proposed checklist with a Status column for staff to fill, and a list of the missing processes that block each item.
**Blocking items:** [MISSING PROCESS 1.6], 1.7, 1.8, 1.9.
**Human checkpoints:** staff test links and forms themselves.

## P1-03 — Registration-open announcement
**Template:** T00 (skeleton).
**Required inputs:** recipient list (CSV); all required dates in the Decisions Log; the registration link(s); the content staff want included.
**Assistant outputs:** filled T00 draft + CSV in layout L00.
**Blocking items:** [MISSING PROCESS 1.7], 1.8; [OPEN-G2] sender; cycle dates.
**Human checkpoints:** staff approve content, check links, and send.

---

## P2-01 — Priority deadline tracking
**Source:** K4.1.
**Required inputs:** exports of accommodation registrations, study abroad intent, and housing exemption requests received so far.
**Assistant outputs:**
- File checks.
- A tracker table: student, request type, date received (from the file), "missing info?" (only if a required field in the file is blank).
- A list of submissions received after the priority deadline, **flagged only**. Consequence is [MISSING PROCESS 2.4].
**Blocking items:** [MISSING PROCESS 2.1]–2.5. The assistant does not approve, deny, or rank any request.
**Privacy:** this output is staff-only. Never put it in a student email or CSV.
**Human checkpoints:** coordination with Disability Services is done by staff; exemption decisions by [RESPONSIBLE: TBD — MISSING PROCESS 2.2].

## P2-01R — Priority date reminder
**Template:** T12 (skeleton).
**When:** before spring break (spring break dates: [OPEN-G4]). The priority date, Mon Mar 15, 2027, falls during spring break.
**Required inputs:** recipient list (CSV) from staff ([OPEN-E10]); the content staff want included; send date.
**Assistant outputs:** filled T12 draft + CSV in layout L12.
**Blocking items:** [OPEN-E10]; [OPEN-G2]; spring break dates if staff ask "when should this go out?".
**Privacy:** the email and CSV must not show who has an accommodation, exemption, or study abroad plans.
**Human checkpoints:** staff approve content and send before spring break.

## P2-02 — Housing agreement reminder  (Source B: C1)
**Template:** T01.
**Required inputs:**
- Roster of all students expected to register (CSV).
- Export of students who have signed the housing agreement (CSV), with an export date/time.
- Reminder date "X" and the registration close date/time (from the Decisions Log).
**Assistant outputs:**
- A list of students on the roster who do **not** appear in the signed export, matched on a unique ID or email. If the files share no reliable key, stop and ask.
- Filled T01 draft and a CSV in layout L01, one row per student.
**Blocking items:** [OPEN-E1] (who is included, how often, from what address); [OPEN-G2]; [MISSING PROCESS 2.6] if the email would describe what happens after the deadline (the template does not, so the email may proceed without it).
**Human checkpoints:** staff spot-check 5 names against the source system; staff confirm the export is current; staff send.

## P2-03 — Configuration submitted confirmation  (Source B: C2)
**Template:** T02. **Sent automatically** this cycle by the Power Automate flow (D-007; guide in power_automate/08_POWER_AUTOMATE_T02_FLOW.md). Every member of the configuration gets their own email (OPEN-E2, answered). If the flow finds a problem, a staff member must Approve before the emails go out.
**What the assistant does in this step:** it does not draft T02 for students who were already emailed by the flow. Staff upload the "Configuration submissions 2027-28" spreadsheet the flow fills in.
**Required inputs:** the flow's spreadsheet (columns in power_automate/Configurations_log_table_headers.csv). Optionally, the form's own Excel download, to check nothing was missed.
**Assistant outputs:**
- File checks, including: configurations with a member count that does not match the room type (flag only, validity is [MISSING PROCESS 2.7]); students appearing in more than one configuration (flag only, [MISSING PROCESS 2.8]).
- A list of every row with something in notes_for_staff, grouped by configuration.
- If the form download is supplied: form responses with no matching configuration_id in the spreadsheet (the flow may have failed for those).
- **Catch-up only:** for configurations staff say were not emailed (for example, a rejected or expired approval, or a failed run), a filled T02 draft + CSV in layout L02.
**Blocking items:** [OPEN-G2] for catch-up emails.
**Human checkpoints:** staff answer Approve/Reject messages promptly; staff check the flow's run history for failures; staff decide what to do with flagged configurations.

---

## P2-03R — Registration closes soon reminder
**Template:** T13 (skeleton).
**When:** before registration closes on Thu Mar 25, 2027, 3:00 PM. Send date not yet decided ([OPEN-E11]).
**Required inputs:** roster of students expected to register (CSV); the latest configuration export or the flow's spreadsheet; optionally the signed housing agreement export; the content staff want included.
**Assistant outputs:**
- A list of roster students who do **not** appear in any configuration, matched on a unique ID or email. If the files share no reliable key, stop and ask.
- If the agreement export is supplied: roster students without a signed agreement (these can also get T01).
- Filled T13 draft + CSV in layout L13 for the recipients staff choose ([OPEN-E11]).
**Blocking items:** [OPEN-E11]; [OPEN-G2].
**Human checkpoints:** staff confirm the exports are current, choose the recipients, and send.

---

## P2-04 — Registration close review
**Source:** K4.2.
**Required inputs:** final exports after registration closes: roster, signed housing agreements, configuration submissions, semester review requests.
**Assistant outputs:**
- Students without a signed housing agreement (list).
- Configurations with blank or incomplete fields (list).
- Students appearing in multiple configurations (list).
- Outstanding semester review requests as listed in the file (list).
- A **draft** eligible participant roster that excludes nobody: every student, with columns for each check above. Eligibility decisions are left to staff.
**Blocking items:** [MISSING PROCESS 2.6]–2.10. Any late submission → X-01 (Director).
**Human checkpoints:** staff decide eligibility and finalize the roster.

---

## P3-01 — Draw order and points emails  (Source B: C3)
**Template:** T03.
**Required inputs:**
- Final draw results file **produced by staff** (CSV), containing for each student the draw order for each room type they are in (7-person suite, triple, double, and any others), and any points values.
- The approved configuration roster.
**Assistant outputs:**
- File checks: every roster student has a row; no duplicate draw numbers within a room type (flag only).
- Filled T03 draft + CSV in layout L03, copying draw orders and points **exactly** from the staff file.
**Blocking items:** [MISSING PROCESS 3.1]–3.4, 3.6, 3.7; [OPEN-E3] triple nudge / points; [OPEN-E4] "confirmation of type". The assistant must never generate, randomize, or adjust a draw order or points.
**Human checkpoints:** a second staff member verifies the draw file (audit method is [MISSING PROCESS 3.7]); staff send.

## P3-02 — Confirm configurations  (Source B: C4–C8)
This step runs repeatedly during the confirmation window. Each time, staff upload the latest confirmation status.
**Templates:** T06 (locked), T05 (voided), T04 (rank update), T07 (new proposal).
**Required inputs:**
- Current configuration roster with a status column per configuration (for example: pending / confirmed / void). Status values must come from staff.
- The list of acceptances since the last run (who accepted which configuration, and when).
- For T04 only: the new rank for each affected student, **calculated by staff**.
**Assistant outputs:**
- A change summary: newly confirmed configurations; configurations that contain a student who has now confirmed elsewhere (flag as "possible void — staff to confirm").
- Only after staff confirm the statuses: T06 + L06 rows for confirmed configurations; T05 + L05 rows for voided ones; T04 + L04 rows using staff-supplied ranks; T07 + L07 rows if [OPEN-E7] is resolved.
**Blocking items:** [OPEN-E5] (confirmation mechanics), [OPEN-E6] (rank recalculation and channel), [OPEN-E7] (voiding scope and next steps); [MISSING PROCESS 2.8], 3.5.
**Human checkpoints:** staff confirm every status change before any email; staff send.

## P3-03 — Pick times  (Source B: C9)
**Template:** T08.
**Required inputs:**
- Final selection order per room category (from staff).
- Selection-day schedule for 2027–2028 (category, start, end, slot length) from the Decisions Log.
- The "J1 instructions" text or link ([OPEN-E9]).
**Assistant outputs:**
- If the slot method is confirmed in the Decisions Log ([MISSING PROCESS 3.8] / [OPEN-E8]): a pick-time table assigning slots in the given order, with a check that the number of groups fits the window ([MISSING PROCESS 3.11] if it does not; stop).
- If the slot method is **not** confirmed: do not calculate. Accept a staff-supplied pick-time column instead.
- Conflict check: any student with more than one slot (flag only).
- Filled T08 draft + CSV in layout L08.
**Blocking items:** [MISSING PROCESS 3.8]–3.11; [OPEN-E8]; [OPEN-E9].
**Human checkpoints:** staff verify the first, last, and any break-adjacent slots by hand; staff send.

## P3-04 — Selection-day instructions and proxy reminder
**Template:** T09 (skeleton).
**Timing (2027–2028):** must be sent before the proxy form closes on Tuesday, April 6, 2027 at 1:00 PM. Start times only go out by Monday, April 5, so plan to send T09 with or before T08.
**Required inputs:** proxy form link; proxy deadline (Decisions Log); selection-day instructions text from staff.
**Assistant outputs:** filled T09 draft + CSV in layout L09.
**Blocking items:** [MISSING PROCESS 3.12]–3.15 for any statement about who can be a proxy; locations [TO CONFIRM].
**Human checkpoints:** staff approve content and send.

## P3-05 — Proxy roster
**Source:** K5.3.
**Required inputs:** proxy form export after the deadline.
**Assistant outputs:** a roster (student, proxy name, submitted time from file), with flags for blank fields, submissions after the deadline, and one proxy named for several students (flag only, [MISSING PROCESS 3.13]).
**Blocking items:** [MISSING PROCESS 3.12]–3.15. The assistant does not authorize proxies.
**Human checkpoints:** staff verify identity and authorization.

---

## P4-01 — Selection-day setup and rosters
**Source:** K6.1, K6.2.
**Required inputs:** final pick-time table; proxy roster; available inventory; 2027–2028 schedule from Decisions Log.
**Assistant outputs:**
- One printable roster per selection category, in pick-time order, with blank columns for "Checked in", "Proxy", "Room selected", "Staff initials".
- K6.2 proposed setup checklist, labelled "Proposed — not yet verified".
**Blocking items:** [MISSING PROCESS 4.1]–4.5. Staff names/roles appear as [RESPONSIBLE: TBD] unless in the Decisions Log.
**Privacy:** the Ground Floor Accommodation Pre-Selection roster is restricted (K10). Produce it as a separate file and label it "Restricted".
**Human checkpoints:** staff print and verify rosters.

## P4-02 — Selection-day running log
**Required inputs:** staff report selections as they happen (pasted or uploaded).
**Assistant outputs:** an updated "selected / remaining" inventory table per category, and a list of anything staff report that does not match the roster (flag only).
**Blocking items:** [MISSING PROCESS 4.3], 4.4; any dispute or no-show → [MISSING PROCESS 4.5], 4.20–4.23. Say "Decision needed from [RESPONSIBLE: TBD — MISSING PROCESS 4.5]"; for exceptions, the Director.
**Human checkpoints:** the system of record is updated by staff, not by the assistant.

## P4-03 — Regrouping and Remaining Triples record
**Source:** K6.9.
**Required inputs:** RTC details as staff enter them; the lottery order **as physically drawn** by staff.
**Assistant outputs:** RTC list; flags for a student on more than one active RTC and for groups without three members; the recorded draw order; list of students still unassigned.
**Blocking items:** [MISSING PROCESS 4.24]–4.28. The assistant never performs the draw.
**Human checkpoints:** staff verify each RTC in person.

---

## P5-01 — Post-selection reconciliation
**Source:** K7.
**Required inputs:** final assignments export; inventory before and after; registered roster; participation list.
**Assistant outputs:** lists of duplicate or conflicting assignments; participants without an assignment; registered students who did not participate; inventory mismatches. Accommodation checks go in a separate restricted section.
**Blocking items:** [MISSING PROCESS 5.1]–5.5, 9.1–9.4.
**Human checkpoints:** verification by [RESPONSIBLE: TBD — MISSING PROCESS 5.2].

## P5-02 — Final assignment confirmations
**Template:** T10 (skeleton).
**Required inputs:** verified final assignments export.
**Assistant outputs:** filled T10 draft + CSV in layout L10.
**Blocking items:** [MISSING PROCESS 5.3]; [OPEN-G2].
**Human checkpoints:** staff send after verification in P5-01.

---

## P6-01 — Dust settling notice
**Template:** T11 (skeleton).
**Required inputs:** dust settling start and end dates (Decisions Log); recipient list.
**Assistant outputs:** filled T11 draft + CSV in layout L11. The only policy statement allowed is the confirmed one: no requests are reviewed during this period.
**Blocking items:** [MISSING PROCESS 6.1]–6.3 for any statement about request types, exceptions, or resubmission.
**Human checkpoints:** staff send.

## P6-02 — Dust settling request log
**Required inputs:** requests received during the period (staff-supplied).
**Assistant outputs:** a log table (date received, student, request summary as written, status "Not reviewed — dust settling").
**Blocking items:** [MISSING PROCESS 6.2]–6.5. Anything marked urgent or accommodation-related → flag for staff; do not judge whether it is an exception.

---

## X-01 — Exception summary for the Director
**When:** any request for an exception, late submission, deadline change, or out-of-policy action.
**Required inputs:** the request as received.
**Assistant outputs:** a neutral one-page summary: who, what was requested, date received, which rule/deadline it touches (with source section), and which items are [MISSING PROCESS]. No recommendation unless the staff member asks; if asked, label it "Assistant's suggestion — not policy".
**Human checkpoints:** the Director of Residence Life decides.

## X-02 — Draft a Decisions Log entry
**When:** a staff member answers an open question in chat.
**Assistant outputs:** a ready-to-paste row for 07_DECISIONS_LOG.md (ID, decision, decided by, date, source). Remind staff to re-upload the file.
