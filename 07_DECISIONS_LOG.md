# 07 — DECISIONS LOG (2027–2028 Room Selection)

**This is the highest-authority file in the Project.** Only ResLife staff edit it. After any change, re-upload it to the Project knowledge so the assistant sees it.

The assistant treats a blank cell as unknown and will stop and ask.

## 1. Confirmed setup (from ResLife, December 2026)

| ID | Decision | Decided by | Date |
|---|---|---|---|
| D-001 | Cycle supported: Academic Year 2027–2028. | ResLife | 2026-12-01 |
| D-002 | Tool: Claude.ai Project. | ResLife | 2026-12-01 |
| D-003 | The assistant never sends emails; it drafts emails and produces mail-merge spreadsheets for staff to send. | ResLife | 2026-12-01 |
| D-004 | Exceptions are decided by the Director of Residence Life. | ResLife | 2026-12-01 |
| D-005 | Systems and file formats: to be decided later (OPEN-G1). | ResLife | 2026-12-01 |
| D-006 | Final 2027–2028 room selection dates (spring 2027) confirmed as shown in Section 2: priority date Mon Mar 15; all registration closes Thu Mar 25, 3:00 PM; random draw order generated Mar 26 – Apr 2; selection start times announced Mon Apr 5; proxy form closes Tue Apr 6, 1:00 PM; Selection Day Wed Apr 7. All 2027. | ResLife project lead | 2026-12-13 |
| D-007 | The "configuration submitted" email (T02) is sent automatically this cycle by the Power Automate flow (power_automate/08_POWER_AUTOMATE_T02_FLOW.md). Every member gets their own email. If the flow flags a problem, a staff member must approve before emails go out. The assistant itself still never sends. | ResLife project lead | 2026-12-13 |
| D-008 | Add two reminder emails: a priority date reminder before spring break (T12) and a registration closes soon reminder before Mar 25 (T13). Both are skeletons; staff write the body. | ResLife project lead | 2026-12-13 |
| D-009 | Study abroad intent means the student will not take part in the housing selection process. (Which year it refers to is still to confirm.) | ResLife project lead | 2026-12-13 |
| D-010 | The configuration form has a field where the group picks its own anonymized group name (`group_name`). It is logged by the Power Automate flow, shown in T02, T05 and T08, and is the only way a group is identified in anything other students can see. Naming rules are still open (OPEN-E12). | ResLife project lead | 2026-12-14 |
| D-011 | Some rooms are conditional: offered as a standalone single in Standalone Single Selection; if no one selects one there, it becomes a double for Doubles Selection. Details still open (OPEN-E13). | ResLife project lead | 2026-12-14 |
| D-012 | Reminders are opt-in. A staff member who wants them gets a daily "what's pending" digest as a Claude scheduled task (runbook R00/R01). No connectors; nothing is sent to students. | ResLife project lead | 2026-12-14 |

## 2. Cycle dates — 2027–2028 (fill in; leave blank if not decided)

| Milestone | 2027–2028 date / time | 2026–2027 reference |
|---|---|---|
| Registration opens |  | not stated in guide |
| Priority deadline (accommodations, study abroad intent, exemptions) | Mon Mar 15, 2027. Falls during spring break; it is a due date students can meet in advance. (D-006) | Mon Mar 16, 2026 |
| Housing agreement reminder date ("X") |  | not stated |
| Registration closes (agreement, configurations, semester review) | Thu Mar 25, 2027, 3:00 PM. Last day to sign the housing agreement, propose configurations (room or suite groups), and submit completed + ongoing semester review requests. (D-006) | Thu Mar 26, 2026, 3:00 PM |
| Draw processing window | Fri Mar 26 – Fri Apr 2, 2027 (random draw order generated) (D-006) | Mar 27 – Apr 3, 2026 |
| Configuration confirmation window |  | not stated |
| Selection start times announced by | Mon Apr 5, 2027 (D-006) | Mon Apr 6, 2026 |
| Proxy form deadline | Tue Apr 6, 2027, 1:00 PM (D-006) | Tue Apr 7, 2026, 1:00 PM |
| Selection Day | Wed Apr 7, 2027 (D-006) | Wed Apr 8, 2026 |
| Dust settling period start |  | Thu Apr 9, 2026 |
| Dust settling period end |  | Mon May 18, 2026 |

Still blank (not in the final date list): registration opens, housing agreement reminder date "X", configuration confirmation window, dust settling start and end. Spring break dates are also not recorded; they matter because the priority date falls inside spring break.

To confirm: the final date list says "study abroad intent for all of 2026-2027". This cycle is 2027–2028, so this is read as study abroad intent for 2027–2028 until ResLife confirms. (Study abroad intent means the student will not take part in housing selection, D-009.)

## 3. Selection Day schedule — 2027–2028 (fill in; see OPEN-E8)

| Category | Start | End | Slot length | Location |
|---|---|---|---|---|
| Ground Floor Accommodation Pre-Selection |  |  |  |  |
| 8-Person Suites |  |  |  |  |
| 7-Person Suites |  |  |  |  |
| Standalone Singles |  |  |  |  |
| Triples Preferred Pre-Selection |  |  |  |  |
| Doubles Selection, Part One |  |  |  |  |
| Dinner Break |  |  | — |  |
| Doubles Selection, Part Two |  |  |  |  |
| Regrouping Period |  |  | — |  |
| Remaining Triples |  |  | Lottery |  |

Pick-time method confirmed? (yes/no + rule): 

## 4. Communications settings

| Setting | Value |
|---|---|
| SENDER_NAME |  |
| REPLY_TO |  |
| SIGNOFF |  |
| J1_INSTRUCTIONS (text or link) |  |
| Registration link(s) |  |
| PROXY_FORM_LINK |  |
| Approved subject lines (or "use proposed") |  |
| Approved T01 / T02 / T04 wording (or "use proposed") |  |

## 5. Responsibility matrix (from guide §8)

| Function | Responsible | Backup |
|---|---|---|
| Overall process oversight |  |  |
| Housing inventory management |  |  |
| Accommodation coordination |  |  |
| Housing exemption decisions |  |  |
| Study abroad coordination |  |  |
| Housing agreement tracking |  |  |
| Configuration approvals |  |  |
| Random draw generation |  |  |
| Selection time scheduling |  |  |
| Student communications |  |  |
| Proxy verification |  |  |
| Selection day check-in |  |  |
| Real-time assignment entry |  |  |
| Remaining Triple Card management |  |  |
| Final assignment reconciliation |  |  |
| Post-selection request review |  |  |
| Exceptions | Director of Residence Life |  |

## 6. Answers to open questions

Add one row per answer. Use the ID from 06_OPEN_QUESTIONS.md.

| ID answered | Answer | Decided by | Date |
|---|---|---|---|
| OPEN-E2 | Every member gets the confirmation, sent automatically by the Power Automate flow (D-007). | ResLife project lead | 2026-12-13 |
| OPEN-G4 (partly) | Final 2027–2028 dates recorded in Section 2 (D-006). Still open: registration opens, reminder date "X", configuration confirmation window, dust settling dates, Selection Day times (Section 3). | ResLife project lead | 2026-12-13 |
|  |  |  |  |

## 7. Step progress (staff update this as each step is finished)

The assistant uses this table for the NOW step to tell you what is overdue and what is coming up. Mark a step Done with the date, then re-upload this file.

| Step | Name | Status (Not started / In progress / Done) | Date done | Notes |
|---|---|---|---|---|
| S00 | Cycle setup check |  |  |  |
| R00 | Daily reminders set up (optional; write "Not wanted" if declined) |  |  |  |
| P1-01 | Housing inventory checklist |  |  |  |
| P1-02 | Registration materials checklist |  |  |  |
| P1-03 | Registration-open announcement |  |  |  |
| P2-01 | Priority deadline tracking |  |  |  |
| P2-01R | Priority date reminder |  |  |  |
| P2-02 | Housing agreement reminder |  |  |  |
| P2-03 | Configuration submitted confirmation (flow set up and tested) |  |  |  |
| P2-03R | Registration closes soon reminder |  |  |  |
| P2-04 | Registration close review |  |  |  |
| P3-01 | Draw order and points emails |  |  |  |
| P3-02 | Confirm configurations |  |  |  |
| P3-03 | Pick times |  |  |  |
| P3-04 | Selection-day instructions and proxy reminder |  |  |  |
| P3-05 | Proxy roster |  |  |  |
| P4-01 | Selection-day setup and rosters |  |  |  |
| P4-02 | Selection-day running log |  |  |  |
| P4-03 | Regrouping and Remaining Triples record |  |  |  |
| P5-01 | Post-selection reconciliation |  |  |  |
| P5-02 | Final assignment confirmations |  |  |  |
| P6-01 | Dust settling notice |  |  |  |
| P6-02 | Dust settling request log |  |  |  |
