# 02 — KNOWLEDGE BASE: Room Selection Facts (Olin College ResLife)

**Purpose:** This file holds only facts taken from two sources supplied by ResLife:
- **Source A:** "2026–2027 Room Selection — Internal Operations & Procedures Guide" (Working Draft — Internal Procedures Under Development).
- **Source B:** The ResLife student email flow (list of student communication steps).

Nothing in this file was added from outside those sources. Where a source is silent or unclear, the item is marked as open.

## How to read this file

| Marker | Meaning | Assistant behaviour |
|---|---|---|
| **[MISSING PROCESS x.x]** | Copied verbatim from Source A. Procedure not defined. | Unknown. Stop and ask if a step depends on it. |
| **[TO CONFIRM]** | Source A's convention for proposed steps that have not been verified. | Unknown until confirmed in the Decisions Log. |
| **Proposed Internal Tasks** | Source A lists these under the heading "Proposed Internal Tasks". By Source A's own convention they are proposed, not verified. Treat every one as **[TO CONFIRM]**. | List only as "Proposed — not yet verified". |
| **Confirmed** | Source A labels the item "Confirmed" or states it as a fixed fact (dates, schedule, a stated policy). | May be stated as fact **for the cycle it describes**. |
| **[OPEN-Ex]** | Added in this kit for a gap in the Source B email flow. Listed in 06_OPEN_QUESTIONS.md. | Unknown. Stop and ask. |
| **[OPEN-Gx]** | Added in this kit for a general gap (systems, dates, sender). Listed in 06_OPEN_QUESTIONS.md. | Unknown. Stop and ask. |

**Important about dates:** every date in Source A is for the **2026–2027** cycle (selection day Wednesday, April 8, 2026). The current cycle is **2027–2028**. 2026–2027 dates are kept here as a **historical reference only**. The final 2027–2028 dates (decided by ResLife on 2026-12-13, D-006) are copied into K2 and each phase below for convenience. The Cycle Dates table in 07_DECISIONS_LOG.md is still the authority; if the two ever differ, use the Decisions Log and flag the difference.

---

## K0. Fixed facts about this assistant's setup (confirmed by ResLife)

- K0.1 The cycle this assistant supports is **Academic Year 2027–2028 Room Selection**.
- K0.2 The tool is a Claude.ai Project used by ResLife staff.
- K0.3 The assistant **never sends emails**. It drafts emails and produces **mail-merge spreadsheets** for staff to send.
- K0.4 The **Director of Residence Life** decides exceptions.
- K0.5 Which systems and file formats are used (housing portal, forms, spreadsheets) is not yet known. **[OPEN-G1]**
- K0.6 The "configuration submitted" email (T02) is sent automatically by a Power Automate flow that staff set up, not by this assistant (D-007). The assistant still never sends anything.
- K0.7 Reminders are opt-in (D-012). If a staff member asks, the assistant writes a Claude scheduled task that gives that staff member a daily "what's pending" digest (runbook R00). It uses no connectors and reaches only the staff member who set it up, never students. The digest is built from the Decisions Log, so it is only as current as the copy it was made from (refresh with R01).

---

## K1. Process overview (Source A §1)

The process has six phases:
1. Pre-Registration Preparation
2. Registration & Configuration Review
3. Random Draw & Selection Scheduling
4. Selection Day Operations
5. Post-Selection Reconciliation
6. Dust Settling & Subsequent Housing Adjustments

Source A is intended for Residence Life staff and other campus partners responsible for housing assignments, accommodations, registration, group approvals, selection order, and student communication.

Source A status: "Draft — missing procedures must be resolved before this guide is used as the authoritative internal operations manual."

Room types named in Source A: standalone singles, doubles, triples, 7-person suites, 8-person suites.

**Conditional rooms (confirmed by ResLife, D-011):** some rooms are offered as standalone singles during Standalone Single Selection. If no one selects such a room there, it becomes a double and is part of the double inventory for Doubles Selection. Details are in K6.6. This is not in Source A; it comes from ResLife.

---

## K2. Timeline — 2026–2027 reference and final 2027–2028 dates

| Milestone | 2026–2027 date (reference only) | 2027–2028 date |
|---|---|---|
| Phase One ends | Before March 16, 2026 | Before Monday, March 15, 2027 |
| Priority deadline | Monday, March 16, 2026 | Monday, March 15, 2027 (during spring break; students can meet it in advance) |
| Registration closes | Thursday, March 26, 2026, 3:00 PM | Thursday, March 25, 2027, 3:00 PM |
| Phase Three window | March 27 – April 7, 2026 | March 26 – April 6, 2027 |
| Draw processing window | March 27 – April 3, 2026 | Friday, March 26 – Friday, April 2, 2027 |
| Selection start times announced by | Monday, April 6, 2026 | Monday, April 5, 2027 |
| Proxy form deadline | Tuesday, April 7, 2026, 1:00 PM | Tuesday, April 6, 2027, 1:00 PM |
| Selection Day | Wednesday, April 8, 2026 | Wednesday, April 7, 2027 |
| Post-selection reconciliation | Following April 8, 2026 | Following April 7, 2027 |
| Dust settling period | April 9 – May 18, 2026 | Not yet decided (Decisions Log) |

Not yet decided for 2027–2028: registration opens, housing agreement reminder date "X", configuration confirmation window, dust settling dates, and Selection Day times (K6.1). Do not work these out from the 2026–2027 dates.

---

## K3. Phase One — Pre-Registration Preparation (Source A §2)

2026–2027 timing (reference): before March 16, 2026.
2027–2028: before Monday, March 15, 2027.

### K3.1 Establish available housing inventory (§2.1)
Objective: determine which rooms and bed spaces are eligible for general room selection.

Proposed Internal Tasks **[TO CONFIRM]**:
- Obtain projected student housing occupancy for the cycle.
- Identify rooms unavailable for student selection.
- Identify rooms reserved for housing accommodations.
- Confirm availability of standalone singles, doubles, triples, 7-person suites, and 8-person suites.
- Verify room capacities and configurations.
- Reconcile available inventory against expected housing demand.
- Establish a finalized selection inventory.

Missing processes (verbatim):
- [MISSING PROCESS 1.1] How is the initial room inventory generated? Which housing system or report is used?
- [MISSING PROCESS 1.2] Who determines which rooms are reserved for accommodations, and when must those decisions be finalized?
- [MISSING PROCESS 1.3] What is the process for removing rooms from general selection due to facilities, staffing, or operational needs?
- [MISSING PROCESS 1.4] How are housing projections and expected occupancy calculated?
- [MISSING PROCESS 1.5] Who approves the final room inventory before registration opens?

Conditional rooms (D-011): the inventory has to show which rooms are conditional (single first, double if not selected), because they count toward singles and, possibly, doubles. How they are marked in the inventory file is **[OPEN-E13]**.

### K3.2 Prepare registration materials (§2.2)
Proposed Internal Tasks **[TO CONFIRM]**:
- Update the housing agreement.
- Prepare the room/suite configuration proposal process.
- Prepare the housing accommodation referral or registration process.
- Prepare study abroad intent collection.
- Prepare housing exemption request procedures.
- Prepare semester review request procedures.
- Confirm student-facing instructions and communications.
- Test registration links and forms.

Missing processes (verbatim):
- [MISSING PROCESS 1.6] What systems or forms collect each registration component?
- [MISSING PROCESS 1.7] How are students notified that registration is open, and who sends those communications?
- [MISSING PROCESS 1.8] What information must students submit to be considered fully registered?
- [MISSING PROCESS 1.9] What is the procedure for students who are studying abroad for one semester versus the full academic year?

---

## K4. Phase Two — Registration & Configuration Review (Source A §3)

### K4.1 Priority deadline (§3.1)
2026–2027 reference: Monday, March 16, 2026 (student-facing).
**2027–2028: Monday, March 15, 2027** (D-006). This date falls during spring break, but it is a due date that students can meet in advance.

The priority deadline applies to (confirmed):
- Housing accommodation registration
- Study abroad intent for the cycle. Declaring study abroad intent means the student will **not** take part in the housing selection process (D-009). Which year it refers to is still to confirm ([OPEN-G4]).
- Housing exemption requests

Proposed Internal Tasks **[TO CONFIRM]**:
- Monitor incoming submissions.
- Coordinate with Disability Services regarding accommodation requests.
- Track housing exemption requests.
- Track study abroad declarations.
- Identify submissions requiring additional information.
- Determine which requests affect the available room inventory.

Missing processes (verbatim):
- [MISSING PROCESS 2.1] Does the March 16 priority deadline determine processing priority, or does it affect eligibility for particular room types? *(March 15 in 2027–2028.)*
- [MISSING PROCESS 2.2] Who reviews and approves housing exemptions?
- [MISSING PROCESS 2.3] How does Residence Life receive accommodation approvals and translate them into room assignments or reserved inventory?
- [MISSING PROCESS 2.4] What happens when a request is submitted after the priority deadline?
- [MISSING PROCESS 2.5] How are conflicting accommodation needs and limited inventory resolved?

### K4.2 Registration closes (§3.2)
2026–2027 reference: Thursday, March 26, 2026 at 3:00 PM.
**2027–2028: Thursday, March 25, 2027 at 3:00 PM** (D-006).

All registration closes at the same deadline (confirmed). This includes:
- Signing the housing agreement
- Proposing room or suite configurations
- Submitting completed and ongoing semester review requests

Proposed Internal Tasks **[TO CONFIRM]**:
- Close or disable registration forms at the deadline time.
- Export registration responses.
- Generate a list of students without signed housing agreements.
- Review configuration proposals for completeness.
- Identify students appearing in multiple configurations.
- Review outstanding semester review requests.
- Establish a final eligible participant roster.

Missing processes (verbatim):
- [MISSING PROCESS 2.6] What is the process for students who fail to sign the housing agreement?
- [MISSING PROCESS 2.7] What criteria determine whether a proposed room or suite group is valid?
- [MISSING PROCESS 2.8] Can a student belong to multiple configurations simultaneously? What limitations apply?
- [MISSING PROCESS 2.9] What constitutes a completed versus ongoing semester review request, and how does either affect eligibility?
- [MISSING PROCESS 2.10] Who has authority to approve late submissions or make exceptions after registration closes?

> Partial answer known: ResLife has confirmed the **Director of Residence Life** decides exceptions (K0.4). Whether this also covers *late submissions after registration closes* under 2.10 is not separately confirmed — treat any late submission as an exception for the Director.

### K4.3 Anonymized group name on the configuration form (D-010)
Confirmed by ResLife: the configuration form has a field where the group picks its own **anonymized group name**. It is stored as `group_name` in the flow's spreadsheet and the mail-merge files.

What this kit does with it:
- The group's own members see it next to their names (T02, T05, T08).
- Anything other students can see (for example a shared rank list, if that is how live rank updates work, [OPEN-E6]) identifies a group **only** by its group_name, never by member names.
- The Power Automate flow flags a blank name and a name already used by another configuration (exact spelling). The assistant also flags duplicates that differ only in capital letters or spaces, and names that contain a member's name or look inappropriate. All of these are flags for staff, not decisions.

Still unknown **[OPEN-E12]**: whether names must be unique; what is not allowed; who checks names and what happens to a group whose name is rejected; whether a group keeps its name if its configuration is voided and it proposes a new one; where exactly the name is shown.

---

## K5. Phase Three — Random Draw & Selection Scheduling (Source A §4)

2026–2027 reference: March 27 – April 7, 2026.
2027–2028: March 26 – April 6, 2027.

### K5.1 Generate random draw order (§4.1)
2026–2027 processing window (reference): March 27 – April 3, 2026.
**2027–2028: random draw order generated Friday, March 26 – Friday, April 2, 2027** (D-006).

**Confirmed activities:**
- Generate random draw order.
- Approve roommate and suite groups.
- Process rolling waitlist approvals resulting from students declining membership in multiple groups.

Proposed Internal Tasks **[TO CONFIRM]**:
- Validate eligible students.
- Confirm any applicable selection priority rules.
- Generate and preserve the random draw results.
- Review configuration eligibility.
- Notify students or groups requiring action.
- Resolve conflicting group memberships.
- Approve eligible roommate and suite groups.
- Maintain a record of waitlist approvals and declines.
- Finalize selection order for each room category.

Missing processes (verbatim):
- [MISSING PROCESS 3.1] What software or method generates the random draw?
- [MISSING PROCESS 3.2] Are selection positions assigned to individuals, groups, or both?
- [MISSING PROCESS 3.3] How is a group's selection priority calculated when members have different draw positions?
- [MISSING PROCESS 3.4] Are there class-year, accommodation, or other priority adjustments?
- [MISSING PROCESS 3.5] How does the rolling group waitlist operate? How long does a student have to accept or decline?
- [MISSING PROCESS 3.6] How are approved groups and their draw positions recorded in the housing system?
- [MISSING PROCESS 3.7] What verification or audit procedure confirms that the draw was conducted correctly?

### K5.2 Announce selection start times (§4.2)
2026–2027 reference deadline: Monday, April 6, 2026.
**2027–2028: Monday, April 5, 2027** (D-006).

Proposed Internal Tasks **[TO CONFIRM]**:
- Convert approved selection order into time slots.
- Assign selection slots by room category.
- Verify that no participant has incompatible or conflicting slots.
- Publish individual or group selection times.
- Communicate selection-day instructions.
- Provide proxy instructions and deadline reminders.

Missing processes (verbatim):
- [MISSING PROCESS 3.8] How are time slots calculated and assigned?
- [MISSING PROCESS 3.9] How are students notified of their selection time?
- [MISSING PROCESS 3.10] What happens if a student identifies an error in their selection time?
- [MISSING PROCESS 3.11] What is the procedure when the number of eligible groups exceeds the available time slots?

### K5.3 Proxy form deadline (§4.3)
2026–2027 reference: Tuesday, April 7, 2026 at 1:00 PM.
**2027–2028: Tuesday, April 6, 2027 at 1:00 PM** (D-006).

Proposed Internal Tasks **[TO CONFIRM]**:
- Close proxy submissions at the deadline time.
- Review proxy forms for completeness.
- Confirm proxy authorization.
- Compile a proxy roster for selection-day staff.
- Make proxy information available at check-in.

Missing processes (verbatim):
- [MISSING PROCESS 3.12] Who may serve as a proxy?
- [MISSING PROCESS 3.13] Can one person serve as a proxy for multiple students or groups?
- [MISSING PROCESS 3.14] What happens if a student is absent and has not submitted a proxy form?
- [MISSING PROCESS 3.15] How is proxy identity and authorization verified?

---

## K6. Phase Four — Selection Day Operations (Source A §5)

2026–2027 reference: Wednesday, April 8, 2026.
**2027–2028: Wednesday, April 7, 2027** (D-006). Times for each category are not yet decided ([OPEN-E8]).

Location (2026–2027): the **Crescent Room** is identified for Remaining Triples and check-in. Other selection locations require confirmation **[TO CONFIRM]**. Whether the Crescent Room is used in 2027–2028 is **[TO CONFIRM]**.

### K6.1 Selection Day schedule (§5.1) — 2026–2027 reference

| Time | Selection activity | Slot duration |
|---|---|---|
| 11:00–11:30 AM | Ground Floor Accommodation Pre-Selection | 4 minutes |
| 12:00–12:30 PM | 8-Person Suites | 4 minutes |
| 12:30–1:30 PM | 7-Person Suites | 3 minutes |
| 2:00–3:15 PM | Standalone Singles | 4 minutes |
| 3:30–4:30 PM | Triples Preferred Pre-Selection | 3 minutes |
| 5:00–6:30 PM | Doubles Selection, Part One | 3 minutes |
| 6:30–7:00 PM | Dinner Break | — |
| 7:00–8:00 PM | Doubles Selection, Part Two | 3 minutes |
| 8:00–8:30 PM | Regrouping Period | — |
| 8:30–9:00 PM | Remaining Triples | Lottery |

Whether this schedule and these slot lengths carry over to 2027–2028 is **[OPEN-E8]**. The order of categories above is a confirmed fact for 2026–2027 only.

### K6.2 Selection Day setup (§5.2)
Proposed Internal Tasks **[TO CONFIRM]**:
- Prepare selection/check-in stations.
- Print or make available approved selection rosters.
- Prepare room availability displays.
- Verify access to the housing assignment system.
- Establish procedures for updating inventory after each selection.
- Prepare proxy authorization records.
- Assign staff to check-in, selection support, and inventory management.
- Prepare Remaining Triple Cards (RTCs).
- Establish a procedure for technical problems and disputes.

Missing processes (verbatim):
- [MISSING PROCESS 4.1] How many staff members are needed, and what are their assigned roles?
- [MISSING PROCESS 4.2] What equipment, supplies, and room setup are required?
- [MISSING PROCESS 4.3] How are rooms selected and recorded? Do students choose directly in a housing system, or do staff enter assignments?
- [MISSING PROCESS 4.4] How is room availability communicated and updated in real time?
- [MISSING PROCESS 4.5] Who makes final decisions on disputes or unexpected circumstances during selection?

### K6.3 Ground Floor Accommodation Pre-Selection (§5.3)
2026–2027: 11:00–11:30 AM, 4-minute slots.

Proposed Internal Tasks **[TO CONFIRM]**:
- Confirm eligible students with approved ground-floor housing accommodations.
- Identify eligible rooms.
- Verify accommodation requirements before assignment.
- Record selected assignments.
- Update remaining inventory.

Missing processes (verbatim):
- [MISSING PROCESS 4.6] How is selection order determined among students with ground-floor accommodations?
- [MISSING PROCESS 4.7] Can students with accommodations select rooms with roommates or suite groups?
- [MISSING PROCESS 4.8] What happens if the available inventory does not satisfy an approved accommodation?

### K6.4 Eight-Person Suite Selection (§5.4)
2026–2027: 12:00–12:30 PM, 4-minute slots.

Proposed Internal Tasks **[TO CONFIRM]**:
- Verify each group's approved eight-person configuration.
- Confirm the group is eligible to select.
- Record the selected suite and all individual bed assignments.
- Remove the selected suite from available inventory.

Missing processes (verbatim):
- [MISSING PROCESS 4.9] Must eight-person groups be completely filled to participate?
- [MISSING PROCESS 4.10] Can a group decline an eight-person suite and retain eligibility for another selection category?
- [MISSING PROCESS 4.11] What happens when no eligible eight-person suites remain?

### K6.5 Seven-Person Suite Selection (§5.5)
2026–2027: 12:30–1:30 PM, 3-minute slots.

Stated in Source A: "Follow the approved suite selection procedure, subject to any different eligibility or configuration rules."

Missing processes (verbatim):
- [MISSING PROCESS 4.12] Do seven-person groups follow the same eligibility, deferral, and assignment rules as eight-person groups?
- [MISSING PROCESS 4.13] How are partial suite configurations or unfilled suites handled?

### K6.6 Standalone Single Selection (§5.6)
2026–2027: 2:00–3:15 PM, 4-minute slots.

Stated rationale (confirmed): single selection occurs after suite selection to allow friends to coordinate their selections and intentionally build community.

**Conditional rooms (confirmed by ResLife, D-011):** some of the rooms offered in Standalone Single Selection are conditional. If no one selects a conditional room during single selection, it **becomes a double** and joins the double inventory for Doubles Selection. So the number of doubles is not final until single selection ends, which is why the proposed task "Communicate available doubles after single selection concludes" matters. Still unknown **[OPEN-E13]**: how conditional rooms are marked in the inventory; whether students are told in advance which singles are conditional; whether a room that becomes a double is open from the start of Doubles Part One; whether it can also be offered in Triples Preferred Pre-Selection (which comes before doubles); and how the change is recorded in the housing system.

Proposed Internal Tasks **[TO CONFIRM]**:
- Verify standalone single eligibility and draw order.
- Confirm which standalone singles are available for general selection.
- Record individual room selections.
- Update remaining room inventory.
- Communicate available doubles after single selection concludes.

Missing processes (verbatim):
- [MISSING PROCESS 4.14] Who is eligible for standalone single selection?
- [MISSING PROCESS 4.15] Can students participate in single selection while remaining part of a double or triple configuration?
- [MISSING PROCESS 4.16] What happens when all standalone singles are selected?

### K6.7 Triples Preferred Pre-Selection (§5.7)
2026–2027: 3:30–4:30 PM, 3-minute slots.

Stated in Source A: configured triple groups may select an available triple or defer to doubles if they have an eligible double configuration.

Proposed Internal Tasks **[TO CONFIRM]**:
- Verify triple configurations.
- Present available triple rooms.
- Record completed triple selections.
- Track groups deferring to double selection.
- Confirm the eligibility of deferred double configurations.

Missing processes (verbatim):
- [MISSING PROCESS 4.17] How does a triple group establish a secondary double configuration?
- [MISSING PROCESS 4.18] Does declining an available triple affect eligibility or priority for double selection?
- [MISSING PROCESS 4.19] How are draw positions handled when a triple group transitions to a double configuration?

### K6.8 Doubles Selection (§5.8)
2026–2027: Part One 5:00–6:30 PM; Dinner Break 6:30–7:00 PM; Part Two 7:00–8:00 PM; 3-minute slots.

Double inventory = the doubles plus any conditional rooms nobody selected in Standalone Single Selection (D-011, K6.6).

Proposed Internal Tasks **[TO CONFIRM]**:
- Verify eligible double configurations.
- Maintain the approved selection order.
- Record selected rooms and bed assignments.
- Update inventory after each selection.
- Identify groups unable to secure a double room.
- Provide instructions for the Remaining Triples process.

Missing processes (verbatim):
- [MISSING PROCESS 4.20] What happens when a group's selection time arrives but no double rooms remain?
- [MISSING PROCESS 4.21] Can students choose partially occupied rooms, or must they select fully open doubles?
- [MISSING PROCESS 4.22] How are no-shows, late arrivals, and missed time slots handled?
- [MISSING PROCESS 4.23] What is the process if a group cannot agree on a room during its assigned slot?

### K6.9 Regrouping & Remaining Triples (§5.9)
2026–2027: Regrouping 8:00–8:30 PM; Remaining Triples Selection 8:30–9:00 PM.

Stated in Source A:
- Students unable to select doubles may form triple groups during the regrouping period.
- Once formed, a group must submit a Remaining Triple Card (RTC) at the Crescent Room Selection Check-In Table.
- One group member or authorized proxy must arrive by 8:30 PM (2026–2027 time).
- Selection order is determined by randomly drawing RTCs from a bowl.

Proposed Internal Tasks **[TO CONFIRM]**:
- Distribute and collect RTCs.
- Verify that each submitted group has three eligible members.
- Check that students do not appear on multiple active RTCs.
- Confirm attendance or proxy authorization.
- Randomly draw RTCs to determine selection order.
- Record remaining triple assignments.
- Identify any students still unassigned after selection concludes.

Missing processes (verbatim):
- [MISSING PROCESS 4.24] What information is required on an RTC?
- [MISSING PROCESS 4.25] Can students who were not previously part of the same configuration form a new triple?
- [MISSING PROCESS 4.26] What happens if there are more triple groups than available triple rooms?
- [MISSING PROCESS 4.27] What happens to students who cannot form a triple?
- [MISSING PROCESS 4.28] Who handles any students remaining unassigned at the end of the evening?

> The assistant must never perform the RTC lottery draw itself. The draw is physical ("from a bowl"). The assistant may record the order staff report.

---

## K7. Phase Five — Post-Selection Reconciliation (Source A §6)

2026–2027 timing (reference): following April 8, 2026.
2027–2028: following Wednesday, April 7, 2027.

Proposed Internal Tasks **[TO CONFIRM]**:
- Verify all completed room assignments.
- Reconcile assignments against the housing inventory.
- Identify duplicate or conflicting assignments.
- Identify students who participated but remain unassigned.
- Identify students who registered but did not participate.
- Confirm that accommodation-related assignments are correctly recorded.
- Preserve selection results and relevant records.
- Prepare student assignment confirmations.
- Document issues requiring later review.

Missing processes (verbatim):
- [MISSING PROCESS 5.1] What is the authoritative system of record for final assignments?
- [MISSING PROCESS 5.2] Who verifies assignments after selection day?
- [MISSING PROCESS 5.3] When and how are students notified of their final assignments?
- [MISSING PROCESS 5.4] How are students without assignments managed?
- [MISSING PROCESS 5.5] What reports must be generated or retained for departmental records?

---

## K8. Phase Six — Dust Settling Period (Source A §7)

2026–2027 reference dates: April 9 – May 18, 2026.
2027–2028: not yet decided. Do not assume it starts April 8, 2027.

**Confirmed policy:** No requests are reviewed during this period.

Proposed Internal Tasks **[TO CONFIRM]**:
- Communicate the dust settling period to students.
- Maintain a record of requests received during the period, if applicable.
- Monitor assignment changes caused by withdrawals, leaves, or other enrollment changes.
- Prepare for the resumption of request reviews after the period ends.

Missing processes (verbatim):
- [MISSING PROCESS 6.1] What types of requests are prohibited from review during the dust settling period?
- [MISSING PROCESS 6.2] Are accommodation-related or emergency housing requests exceptions?
- [MISSING PROCESS 6.3] Are requests collected and queued during this period, or must students resubmit after May 18? *(May 18 was the 2026–2027 end date.)*
- [MISSING PROCESS 6.4] Who reviews requests after the dust settling period ends, and in what order?
- [MISSING PROCESS 6.5] How are housing vacancies created during the dust settling period managed?

---

## K9. Operational responsibilities (Source A §8)

Every function below is **TBD** in Source A (Responsible Person/Office: TBD; Backup: TBD). The only role ResLife has confirmed is that the **Director of Residence Life decides exceptions** (K0.4).

| Function | Responsible | Backup |
|---|---|---|
| Overall process oversight | TBD | TBD |
| Housing inventory management | TBD | TBD |
| Accommodation coordination | TBD | TBD |
| Housing exemption decisions | TBD | TBD |
| Study abroad coordination | TBD | TBD |
| Housing agreement tracking | TBD | TBD |
| Configuration approvals | TBD | TBD |
| Random draw generation | TBD | TBD |
| Selection time scheduling | TBD | TBD |
| Student communications | TBD | TBD |
| Proxy verification | TBD | TBD |
| Selection day check-in | TBD | TBD |
| Real-time assignment entry | TBD | TBD |
| Remaining Triple Card management | TBD | TBD |
| Final assignment reconciliation | TBD | TBD |
| Post-selection request review | TBD | TBD |

The assistant must not name a person or office for any TBD function. If an output needs one, use "[RESPONSIBLE: TBD]" and flag it.

---

## K10. Documentation & recordkeeping (Source A §9)

Records that should be identified and maintained (as stated):
- Registration and housing agreement records
- Approved configuration roster
- Random draw results
- Selection time assignments
- Proxy authorizations
- Accommodation-related assignment records, **with access appropriately restricted**
- Room inventory before and after selection
- Remaining Triple Cards and lottery order
- Final housing assignments
- Unassigned student tracking
- Exception and dispute records

Missing processes (verbatim):
- [MISSING PROCESS 9.1] Where are operational records stored?
- [MISSING PROCESS 9.2] Who has access to each record?
- [MISSING PROCESS 9.3] What retention and privacy requirements apply?
- [MISSING PROCESS 9.4] Which documents serve as the official record if multiple systems contain conflicting information?

---

## K11. Final process verification checklist (Source A §10)

Before Source A is considered complete, Residence Life should verify:
- All registration systems and deadlines
- All eligibility and group configuration rules
- Random draw methodology
- Selection time assignment procedures
- Proxy authorization requirements
- Staff assignments and selection-day logistics
- Procedures for students who cannot select a room
- Accommodation and exception handling
- Post-selection reconciliation
- Dust settling period restrictions
- Document ownership and recordkeeping

---

## K12. Student communication flow (Source B)

Source B lists these student-facing steps in this order. Wording in quotes is ResLife's own. Each step links to a template in 04_EMAIL_TEMPLATES.md.

| # | Process step (Source B) | Communication (Source B wording) | Template | Known | Open |
|---|---|---|---|---|---|
| C1 | Housing agreement | "Email bumping people who have not done their agreement by X date" | T01 | Reminder goes to students who have not completed the housing agreement by a date. | Who exactly is included, how often, from which address, and the date "X". **[OPEN-E1]** What happens after the deadline is [MISSING PROCESS 2.6]. |
| C2 | Submit configurations | "Email confirmation of configuration submitted – notification to parties" | T02 | When a configuration is submitted, every member is notified by their own email, sent automatically by the Power Automate flow (D-007). | Subject and next-step line still to approve **[OPEN-G5]**. Validity criteria are [MISSING PROCESS 2.7]. |
| C3 | Get your draw order and confirmation of type | "Email: Points stated including triple nudge" and "Your draw order for 7-person suite is X, your draw order for triple is, Y, your draw order for double is Z." | T03 | Students receive their draw order, stated separately for each room type, and a confirmation of type. The email states "points" and includes a "triple nudge". | What "points" are and how they are calculated; what the "triple nudge" is and how it adjusts points **[OPEN-E3]**; what "confirmation of type" means **[OPEN-E4]**; whether draw order is per person or per group [MISSING PROCESS 3.2], [MISSING PROCESS 3.3]; method [MISSING PROCESS 3.1]. |
| C4 | Confirm configurations | (step heading only) | T06 | Students/groups confirm a configuration. | Mechanics of confirming (first come, first served or otherwise), the deadline, and how confirmation is recorded. **[OPEN-E5]** |
| C5 | Confirm configurations — live update | "Live update: Hey, someone accepted a spot in a suite, your rank is now X" | T04 | When someone accepts a spot in a suite, other affected students are told their new rank. If this is a shared list, groups appear only by their anonymized group name (D-010). | How rank is recalculated; who is "affected"; whether the update is an email, a shared sheet, or something else. **[OPEN-E6]** Relates to [MISSING PROCESS 3.5]. |
| C6 | Confirm configurations — void | "Email: Hello, X person accepted a configuration in another group, X configuration is now null and void." | T05 | If a member accepts a configuration in another group, the configuration they left becomes null and void, and its members are told. | Whether all of a student's other configurations are voided at once; what members of a voided configuration can do next. **[OPEN-E7]** Relates to [MISSING PROCESS 2.8], [MISSING PROCESS 3.5]. |
| C7 | Confirm configurations — locked | "Automate email: Thank you for confirming your suite configuration with A, B, C, D, E, F, G people. Please do not submit any more configurations as this is confirmed and locked in!" | T06 | Confirmed suite configurations are told the configuration is confirmed and locked in, and that they must not submit more configurations. | "Automate" — in this kit, "automate" means the assistant produces the mail-merge file; it never sends (K0.3). Whether this applies to doubles and triples too. **[OPEN-E5]** |
| C8 | New branch: new configuration proposal | "New branch: New configuration proposal" | T07 | After a configuration is voided, there is a path to a new configuration proposal. | Who may propose, the deadline, and whether an email is sent. **[OPEN-E7]** |
| C9 | Pick times and selection | "Hi [group], your pick time for your X person suite is at X:XX via [J1 instructions]." | T08 | Each group is told its pick time for its suite. "[group]" is the anonymized group name chosen on the form (D-010). | How pick times are calculated [MISSING PROCESS 3.8] and **[OPEN-E8]**; what "J1 instructions" refers to **[OPEN-E9]**; whether the same email is used for singles, triples, doubles [MISSING PROCESS 3.9]. |

### Communications mentioned in Source A but not in Source B
Source A mentions these communications; no wording is given, so the templates are skeletons requiring staff-supplied content:
- Notify students that registration is open — [MISSING PROCESS 1.7] (template T00)
- Communicate selection-day instructions; proxy instructions and deadline reminders — §4.2 (template T09)
- Prepare student assignment confirmations — §6, [MISSING PROCESS 5.3] (template T10)
- Communicate the dust settling period to students — §7 (template T11)

Added by ResLife (D-008), not in either source: a priority date reminder (T12) and a registration closes soon reminder (T13). Both are skeletons; staff supply the body.

### Sender, sign-off, tone, and privacy
- Sender name, reply-to address, and sign-off: unknown. **[OPEN-G2]**
- Tone and privacy rules: not supplied by ResLife. **[OPEN-G3]** Until answered, the assistant follows the privacy rule in its instructions (no accommodation, disability, exemption, study abroad, or semester-review information in student-facing group communications), which follows from Source A §9: accommodation-related records have access appropriately restricted.
