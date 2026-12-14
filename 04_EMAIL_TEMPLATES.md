# 04 — EMAIL TEMPLATES (2027–2028 Room Selection)

**Rules for the assistant**
- Fill `{{merge_fields}}` only. Do not change any other wording.
- **Core lines** (marked ▶) carry the message from ResLife's email flow. In T03, T05, T06 and T08 they are ResLife's own wording, changed only to turn "X / Y / Z" into merge fields. In T01, T02 and T04 the flow only describes the email, so the ▶ line is proposed wording [TO CONFIRM] until ResLife approves it in the Decisions Log.
- **Subjects** are proposed and marked [TO CONFIRM] until ResLife approves them in the Decisions Log.
- `{{SENDER_NAME}}`, `{{SIGNOFF}}`, and `{{REPLY_TO}}` come from the Decisions Log ([OPEN-G2]). If blank, stop and ask.
- Lines in `[[double square brackets]]` are content that staff must supply. The assistant must not write that content itself.
- Every draft shown to staff starts with: **Draft for staff review. Not sent.**
- Per-recipient fields go in the mail-merge CSV (05_MAIL_MERGE_CSV_LAYOUTS.md). Constant fields (sender, dates, links) are filled into the template text before sending.
- Never include accommodation, disability, exemption, study abroad, or semester-review information.
- `{{group_name}}` is the anonymized name the group chose on the configuration form (D-010). In an email to the group's own members it can appear next to their names. In anything other students can see (for example a shared rank or pick-time list), identify groups **only** by `{{group_name}}`, never by member names.

**Date fields for 2027–2028** (from the Decisions Log, D-006). Use exactly these strings:

| Field | Value |
|---|---|
| `{{REGISTRATION_CLOSE_DATETIME}}` | Thursday, March 25, 2027 at 3:00 PM |
| `{{AGREEMENT_DEADLINE}}` | Thursday, March 25, 2027 at 3:00 PM (the housing agreement closes with all registration) |
| `{{PRIORITY_DEADLINE}}` | Monday, March 15, 2027 |
| `{{SELECTION_DATE}}` | Wednesday, April 7, 2027 |
| `{{PROXY_DEADLINE}}` | Tuesday, April 6, 2027 at 1:00 PM |
| `{{DUST_SETTLING_START}}`, `{{DUST_SETTLING_END}}` | Not yet decided. Stop and ask. |

**Status key:** READY = can be used once its blocking items are resolved in the Decisions Log. SKELETON = staff must supply body content first.

---

## T00 — Registration is open  (SKELETON · Source A §2.2, [MISSING PROCESS 1.7])
**Layout:** L00 · **Runbook:** P1-03
**Subject:** [TO CONFIRM] 2027–2028 Room Selection registration is open

```
Hi {{first_name}},

[[Staff-supplied announcement content. Must not be written by the assistant.]]

Registration closes {{REGISTRATION_CLOSE_DATETIME}}.

{{SIGNOFF}}
{{SENDER_NAME}}
```

---

## T01 — Housing agreement reminder  (READY · Source B C1)
**Layout:** L01 · **Runbook:** P2-02 · **Blocking:** [OPEN-E1], [OPEN-G2]
**Subject:** [TO CONFIRM] Reminder: complete your 2027–2028 housing agreement

```
Hi {{first_name}},

▶ Our records show you have not yet completed your 2027–2028 housing agreement. Please complete it by {{AGREEMENT_DEADLINE}}.

[[Optional: staff-supplied link to the housing agreement]]

{{SIGNOFF}}
{{SENDER_NAME}}
```

---

## T02 — Configuration submitted  (READY · Source B C2)
**Layout:** L02 · **Runbook:** P2-03 · **Blocking:** [OPEN-E2], [OPEN-G2]
**Subject:** [TO CONFIRM] Your room configuration was submitted

```
Hi {{first_name}},

▶ A {{room_type}} configuration that includes you has been submitted. The members of this configuration are: {{member_names}}.

▶ Your group's name: {{group_name}}

[[Optional: staff-supplied next-step text. Must not state validity rules (MISSING PROCESS 2.7).]]

{{SIGNOFF}}
{{SENDER_NAME}}
```
Note: the group name line was added with the form's group name field (D-010). It is proposed wording [TO CONFIRM] like the rest of T02 (OPEN-G5). The Power Automate flow sends exactly this text.

---

## T03 — Your draw order and points  (READY once draw file supplied · Source B C3)
**Layout:** L03 · **Runbook:** P3-01 · **Blocking:** [OPEN-E3], [OPEN-E4], [MISSING PROCESS 3.1]–3.4
**Subject:** [TO CONFIRM] Your 2027–2028 room selection draw order

```
Hi {{first_name}},

▶ Your draw order for 7-person suite is {{draw_7_person_suite}}, your draw order for triple is {{draw_triple}}, your draw order for double is {{draw_double}}.

▶ Points: {{points}}  [[Points explanation including the triple nudge — staff must supply; see OPEN-E3.]]

[[Confirmation of type — staff must supply; see OPEN-E4.]]

{{SIGNOFF}}
{{SENDER_NAME}}
```
Notes: If a student has no draw order for a room type, the CSV cell is blank and staff must decide how that sentence reads (the assistant must flag it, not rewrite it). Whether 8-person suites and singles also get a draw order is not stated in Source B; ask.

---

## T04 — Live rank update  (READY once rank method known · Source B C5)
**Layout:** L04 · **Runbook:** P3-02 · **Blocking:** [OPEN-E6]
**Subject:** [TO CONFIRM] Update: your rank has changed

```
Hi {{first_name}},

▶ Someone accepted a spot in a suite. Your rank for {{room_type}} is now {{new_rank}}.

{{SIGNOFF}}
{{SENDER_NAME}}
```
Note: Source B calls this a "live update". If ResLife decides it is a shared sheet rather than an email ([OPEN-E6]), this template is not used.

---

## T05 — Configuration void  (READY once voiding rule known · Source B C6)
**Layout:** L05 · **Runbook:** P3-02 · **Blocking:** [OPEN-E7]
**Subject:** [TO CONFIRM] Your {{room_type}} configuration is no longer active

```
Hi {{first_name}},

▶ {{accepting_member_name}} accepted a configuration in another group, so your {{room_type}} configuration "{{group_name}}" ({{configuration_id}}) is now null and void.

[[Next steps / new configuration proposal instructions — staff must supply; see OPEN-E7 and T07.]]

{{SIGNOFF}}
{{SENDER_NAME}}
```

---

## T06 — Configuration confirmed and locked  (READY · Source B C7)
**Layout:** L06 · **Runbook:** P3-02 · **Blocking:** [OPEN-E5]
**Subject:** [TO CONFIRM] Your suite configuration is confirmed

```
Hi {{first_name}},

▶ Thank you for confirming your suite configuration with {{member_names}}. Please do not submit any more configurations as this is confirmed and locked in!

{{SIGNOFF}}
{{SENDER_NAME}}
```

---

## T07 — New configuration proposal  (SKELETON · Source B C8)
**Layout:** L07 · **Runbook:** P3-02 · **Blocking:** [OPEN-E7]
**Subject:** [TO CONFIRM] Submit a new configuration proposal

```
Hi {{first_name}},

[[Staff-supplied instructions for submitting a new configuration proposal, including any deadline. Must not be written by the assistant.]]

{{SIGNOFF}}
{{SENDER_NAME}}
```

---

## T08 — Pick time  (READY once pick times supplied · Source B C9)
**Layout:** L08 · **Runbook:** P3-03 · **Blocking:** [OPEN-E8], [OPEN-E9], [MISSING PROCESS 3.8], 3.9
**Subject:** [TO CONFIRM] Your room selection pick time

```
Hi {{group_name}},

▶ Your pick time for your {{group_size}}-person suite is at {{pick_time}} on {{SELECTION_DATE}} via {{J1_INSTRUCTIONS}}.

{{SIGNOFF}}
{{SENDER_NAME}}
```
Note: Source B's wording is for suites. For singles, triples, and doubles, staff must confirm whether this template is reused or adapted ([MISSING PROCESS 3.9]). `{{group_name}}` is the anonymized name the group chose on the configuration form (D-010); a standalone single has no group, so ask staff what the greeting should be for singles.

---

## T09 — Selection-day instructions and proxy reminder  (SKELETON · Source A §4.2–4.3)
**Layout:** L09 · **Runbook:** P3-04 · **Blocking:** [MISSING PROCESS 3.12]–3.15
**Subject:** [TO CONFIRM] Room selection day instructions and proxy form deadline

```
Hi {{first_name}},

Room selection is on {{SELECTION_DATE}}. If you need a proxy, submit the proxy form by {{PROXY_DEADLINE}}: {{PROXY_FORM_LINK}}

[[Staff-supplied selection-day instructions. Must not state proxy eligibility rules unless confirmed in the Decisions Log.]]

{{SIGNOFF}}
{{SENDER_NAME}}
```

---

## T10 — Final assignment confirmation  (SKELETON · Source A §6, [MISSING PROCESS 5.3])
**Layout:** L10 · **Runbook:** P5-02
**Subject:** [TO CONFIRM] Your 2027–2028 room assignment

```
Hi {{first_name}},

Your 2027–2028 room assignment is {{building}} {{room_number}}.

[[Staff-supplied content. Must not be written by the assistant.]]

{{SIGNOFF}}
{{SENDER_NAME}}
```

---

## T11 — Dust settling period  (SKELETON · Source A §7)
**Layout:** L11 · **Runbook:** P6-01 · **Blocking:** [MISSING PROCESS 6.1]–6.3 for any added content
**Subject:** [TO CONFIRM] Housing requests: dust settling period

```
Hi {{first_name}},

Room selection is complete. From {{DUST_SETTLING_START}} to {{DUST_SETTLING_END}}, no housing requests will be reviewed.

[[Staff-supplied content on what happens to requests and after the period. Must not be written by the assistant.]]

{{SIGNOFF}}
{{SENDER_NAME}}
```

---

## T12 — Priority date reminder  (SKELETON · added by ResLife 2026-12-13, D-008)
**Layout:** L12 · **Runbook:** P2-01R · **Blocking:** [OPEN-E10], [OPEN-G2]
**Subject:** [TO CONFIRM] Reminder: housing priority date is {{PRIORITY_DEADLINE}}
**Timing:** must go out before spring break, because the priority date falls during spring break. Spring break dates are not yet in the Decisions Log ([OPEN-G4]).

```
Hi {{first_name}},

The housing priority date is {{PRIORITY_DEADLINE}}. It falls during spring break, so please submit anything you need before you leave.

[[Staff-supplied content: what is due by the priority date and where to submit it. Must not be written by the assistant.]]

{{SIGNOFF}}
{{SENDER_NAME}}
```
Note: this is a group reminder. It must not say which student has an accommodation, an exemption, or study abroad plans.

---

## T13 — Registration closes soon  (SKELETON · added by ResLife 2026-12-13, D-008)
**Layout:** L13 · **Runbook:** P2-03R · **Blocking:** [OPEN-E11], [OPEN-G2]
**Subject:** [TO CONFIRM] Room selection registration closes {{REGISTRATION_CLOSE_DATETIME}}

```
Hi {{first_name}},

Room selection registration closes {{REGISTRATION_CLOSE_DATETIME}}.

[[Staff-supplied content: what students still need to complete (for example, the housing agreement or a configuration proposal) and where. Must not be written by the assistant.]]

{{SIGNOFF}}
{{SENDER_NAME}}
```

