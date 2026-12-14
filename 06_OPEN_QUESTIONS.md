# 06 — OPEN QUESTIONS for ResLife to resolve

Everything here is **unknown**. The assistant must stop and ask whenever a step depends on one of these. To close a question, write the answer in **07_DECISIONS_LOG.md** and re-upload it to the Project.

Ordered by when in the cycle the answer is needed. "Blocks" lists runbook steps.

## A. Needed before anything is sent (setup)

| ID | Question | Blocks |
|---|---|---|
| OPEN-G1 | Which systems and files are used at each step (housing portal, forms, spreadsheets, mail-merge tool)? What columns do the exports have, and what is the unique student key (ID or email)? *(ResLife: "ask later")* | All data steps |
| OPEN-G2 | Sender name, reply-to address, and sign-off for student emails. | Every template |
| OPEN-G3 | Tone and privacy rules for student emails, beyond the default (no accommodation, disability, exemption, study abroad, or semester-review details in student emails). | Every template |
| OPEN-G4 | **Partly answered 2026-12-13 (D-006):** priority date, registration close, draw window, start-time announcement, proxy deadline and Selection Day are now in the Decisions Log. **Still open:** when registration opens; housing agreement reminder date "X"; configuration confirmation window; dust settling start and end; Selection Day times (OPEN-E8); spring break dates (the Mar 15 priority date falls inside spring break, so pre-deadline reminders need to go out before it). Also confirm that "study abroad intent for all of 2026-2027" in the final date list means 2027–2028 (what study abroad intent means is now answered, D-009). | P1-03, P2-02, P3-02, P6-01, P4-01 |
| OPEN-G5 | Approve or replace the proposed email subject lines and the proposed wording of T01, T02, T04. | Every template |
| — | Responsibility matrix: who owns each function in K9 (currently all TBD). | Checkpoints in every phase |

## B. Email-flow questions (from ResLife's student communication flow)

| ID | Question | Blocks |
|---|---|---|
| OPEN-E1 | Housing agreement reminders: who gets them (everyone without a signed agreement, or a defined list)? How often, on which dates, and from which address? What is the date "X"? | P2-02 |
| OPEN-E2 | **Answered 2026-12-13 (D-007):** every member gets the confirmation, sent automatically by the Power Automate flow. Still to approve: the subject and the "ResLife will review…" line (OPEN-G5). | — |
| OPEN-E3 | What are "points"? How are they calculated? What is the "triple nudge" and exactly how does it change points or draw order? | P3-01 |
| OPEN-E4 | What does "confirmation of type" mean in "Get your draw order and confirmation of type"? | P3-01 |
| OPEN-E5 | Confirming configurations: is it first come, first served? What is the window/deadline (it has to finish inside the Mar 26 – Apr 2, 2027 draw window so pick times can go out by Apr 5)? How is a confirmation recorded? Does "confirmed and locked in" apply to doubles and triples, or only suites? | P3-02 |
| OPEN-E6 | "Your rank is now X": how is rank recalculated after someone accepts a spot? Who is affected? Is the update an email, a shared sheet, or something else? How often is it sent? | P3-02 |
| OPEN-E7 | When a student accepts a configuration, are **all** their other configurations voided at once? What can the remaining members of a voided configuration do ("New branch: new configuration proposal")? Is there a deadline? Is an email sent? | P3-02 |
| OPEN-E8 | Pick times: are they always derived from the slot lengths in the selection-day schedule, or does that change each year? Does the 2026–2027 schedule (K6.1) carry over to 2027–2028? | P3-03, P4-01 |
| OPEN-E9 | What is "J1" in "via [J1 instructions]"? What text or link should replace it? | P3-03 |
| OPEN-E10 | Priority date reminder (T12): who gets it (every student expected to register, or a defined list), on what date (before spring break), and what should it say is due? | P2-01R |
| OPEN-E11 | Registration closes soon reminder (T13): who gets it (students not in any configuration, students missing anything, or everyone), on what date, and how many times? | P2-03R |
| OPEN-E12 | Anonymized group name (D-010): must each name be unique? What is not allowed (real names, offensive words, length)? Who checks names, and what happens to a group whose name is blank, a duplicate, or rejected? Does a group keep its name if its configuration is voided and it proposes a new one? Where exactly is the name shown (shared rank list, pick-time list, Selection Day rosters)? | P2-03, P2-04, P3-02, P3-03 |
| OPEN-E13 | Conditional rooms (D-011): how are they marked in the inventory file? Are students told in advance which singles are conditional? When a conditional room is not selected in single selection, is it open from the start of Doubles Part One? Can it also be offered in Triples Preferred Pre-Selection? How is the change recorded in the housing system? | P1-01, P4-01, P4-02 |

## C. Missing processes from the procedures guide (verbatim IDs)

Phase One — inventory and registration materials
- [MISSING PROCESS 1.1] How is the initial room inventory generated? Which housing system or report is used?
- [MISSING PROCESS 1.2] Who determines which rooms are reserved for accommodations, and when must those decisions be finalized?
- [MISSING PROCESS 1.3] What is the process for removing rooms from general selection due to facilities, staffing, or operational needs?
- [MISSING PROCESS 1.4] How are housing projections and expected occupancy calculated?
- [MISSING PROCESS 1.5] Who approves the final room inventory before registration opens?
- [MISSING PROCESS 1.6] What systems or forms collect each registration component?
- [MISSING PROCESS 1.7] How are students notified that registration is open, and who sends those communications?
- [MISSING PROCESS 1.8] What information must students submit to be considered fully registered?
- [MISSING PROCESS 1.9] What is the procedure for students who are studying abroad for one semester versus the full academic year?

Phase Two — registration and configuration review
- [MISSING PROCESS 2.1] Does the March 16 (2027–2028: March 15) priority deadline determine processing priority, or does it affect eligibility for particular room types?
- [MISSING PROCESS 2.2] Who reviews and approves housing exemptions?
- [MISSING PROCESS 2.3] How does Residence Life receive accommodation approvals and translate them into room assignments or reserved inventory?
- [MISSING PROCESS 2.4] What happens when a request is submitted after the priority deadline?
- [MISSING PROCESS 2.5] How are conflicting accommodation needs and limited inventory resolved?
- [MISSING PROCESS 2.6] What is the process for students who fail to sign the housing agreement?
- [MISSING PROCESS 2.7] What criteria determine whether a proposed room or suite group is valid?
- [MISSING PROCESS 2.8] Can a student belong to multiple configurations simultaneously? What limitations apply?
- [MISSING PROCESS 2.9] What constitutes a completed versus ongoing semester review request, and how does either affect eligibility?
- [MISSING PROCESS 2.10] Who has authority to approve late submissions or make exceptions after registration closes? *(Partly answered: the Director of Residence Life decides exceptions. Confirm this covers late submissions.)*

Phase Three — draw and scheduling
- [MISSING PROCESS 3.1] What software or method generates the random draw?
- [MISSING PROCESS 3.2] Are selection positions assigned to individuals, groups, or both?
- [MISSING PROCESS 3.3] How is a group's selection priority calculated when members have different draw positions?
- [MISSING PROCESS 3.4] Are there class-year, accommodation, or other priority adjustments?
- [MISSING PROCESS 3.5] How does the rolling group waitlist operate? How long does a student have to accept or decline?
- [MISSING PROCESS 3.6] How are approved groups and their draw positions recorded in the housing system?
- [MISSING PROCESS 3.7] What verification or audit procedure confirms that the draw was conducted correctly?
- [MISSING PROCESS 3.8] How are time slots calculated and assigned?
- [MISSING PROCESS 3.9] How are students notified of their selection time?
- [MISSING PROCESS 3.10] What happens if a student identifies an error in their selection time?
- [MISSING PROCESS 3.11] What is the procedure when the number of eligible groups exceeds the available time slots?
- [MISSING PROCESS 3.12] Who may serve as a proxy?
- [MISSING PROCESS 3.13] Can one person serve as a proxy for multiple students or groups?
- [MISSING PROCESS 3.14] What happens if a student is absent and has not submitted a proxy form?
- [MISSING PROCESS 3.15] How is proxy identity and authorization verified?

Phase Four — selection day
- [MISSING PROCESS 4.1] How many staff members are needed, and what are their assigned roles?
- [MISSING PROCESS 4.2] What equipment, supplies, and room setup are required?
- [MISSING PROCESS 4.3] How are rooms selected and recorded? Do students choose directly in a housing system, or do staff enter assignments?
- [MISSING PROCESS 4.4] How is room availability communicated and updated in real time?
- [MISSING PROCESS 4.5] Who makes final decisions on disputes or unexpected circumstances during selection?
- [MISSING PROCESS 4.6] How is selection order determined among students with ground-floor accommodations?
- [MISSING PROCESS 4.7] Can students with accommodations select rooms with roommates or suite groups?
- [MISSING PROCESS 4.8] What happens if the available inventory does not satisfy an approved accommodation?
- [MISSING PROCESS 4.9] Must eight-person groups be completely filled to participate?
- [MISSING PROCESS 4.10] Can a group decline an eight-person suite and retain eligibility for another selection category?
- [MISSING PROCESS 4.11] What happens when no eligible eight-person suites remain?
- [MISSING PROCESS 4.12] Do seven-person groups follow the same eligibility, deferral, and assignment rules as eight-person groups?
- [MISSING PROCESS 4.13] How are partial suite configurations or unfilled suites handled?
- [MISSING PROCESS 4.14] Who is eligible for standalone single selection?
- [MISSING PROCESS 4.15] Can students participate in single selection while remaining part of a double or triple configuration?
- [MISSING PROCESS 4.16] What happens when all standalone singles are selected?
- [MISSING PROCESS 4.17] How does a triple group establish a secondary double configuration?
- [MISSING PROCESS 4.18] Does declining an available triple affect eligibility or priority for double selection?
- [MISSING PROCESS 4.19] How are draw positions handled when a triple group transitions to a double configuration?
- [MISSING PROCESS 4.20] What happens when a group's selection time arrives but no double rooms remain?
- [MISSING PROCESS 4.21] Can students choose partially occupied rooms, or must they select fully open doubles?
- [MISSING PROCESS 4.22] How are no-shows, late arrivals, and missed time slots handled?
- [MISSING PROCESS 4.23] What is the process if a group cannot agree on a room during its assigned slot?
- [MISSING PROCESS 4.24] What information is required on an RTC?
- [MISSING PROCESS 4.25] Can students who were not previously part of the same configuration form a new triple?
- [MISSING PROCESS 4.26] What happens if there are more triple groups than available triple rooms?
- [MISSING PROCESS 4.27] What happens to students who cannot form a triple?
- [MISSING PROCESS 4.28] Who handles any students remaining unassigned at the end of the evening?
- [TO CONFIRM] Selection locations other than the Crescent Room, and whether the Crescent Room is used for 2027–2028.

Phase Five — reconciliation
- [MISSING PROCESS 5.1] What is the authoritative system of record for final assignments?
- [MISSING PROCESS 5.2] Who verifies assignments after selection day?
- [MISSING PROCESS 5.3] When and how are students notified of their final assignments?
- [MISSING PROCESS 5.4] How are students without assignments managed?
- [MISSING PROCESS 5.5] What reports must be generated or retained for departmental records?

Phase Six — dust settling
- [MISSING PROCESS 6.1] What types of requests are prohibited from review during the dust settling period?
- [MISSING PROCESS 6.2] Are accommodation-related or emergency housing requests exceptions?
- [MISSING PROCESS 6.3] Are requests collected and queued during this period, or must students resubmit after May 18? *(2026–2027 end date; the 2027–2028 end date is still open.)*
- [MISSING PROCESS 6.4] Who reviews requests after the dust settling period ends, and in what order?
- [MISSING PROCESS 6.5] How are housing vacancies created during the dust settling period managed?

Recordkeeping
- [MISSING PROCESS 9.1] Where are operational records stored?
- [MISSING PROCESS 9.2] Who has access to each record?
- [MISSING PROCESS 9.3] What retention and privacy requirements apply?
- [MISSING PROCESS 9.4] Which documents serve as the official record if multiple systems contain conflicting information?

## D. All "Proposed Internal Tasks"
Every task listed under "Proposed Internal Tasks" in the guide (see 02_KNOWLEDGE_BASE.md) is [TO CONFIRM]. ResLife can confirm them phase by phase in the Decisions Log (for example: "Confirmed: all K4.2 proposed tasks").
