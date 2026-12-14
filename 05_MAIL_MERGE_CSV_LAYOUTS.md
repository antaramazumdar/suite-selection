# 05 — MAIL-MERGE CSV LAYOUTS

**Rules for the assistant**
- One row per recipient (one email address per row).
- Use exactly these columns, in this order, with this header row. UTF-8, comma-separated, values containing commas wrapped in double quotes.
- Column names match the `{{merge_fields}}` in 04_EMAIL_TEMPLATES.md so a mail-merge tool can map them directly.
- Copy values from uploaded files exactly. Never calculate, guess, or "clean up" a value. If a required cell would be blank, leave it blank and list the row under "Rows needing attention".
- The last column of every layout is `notes_for_staff` and is **for staff only**: it must be removed or ignored before sending and must never be merged into an email.
- Which mail-merge tool ResLife uses is not yet known ([OPEN-G1]). If staff say the tool needs different column names (for example "Email Address"), rename headers only, keep the order, and record the change in the Decisions Log.
- Never add accommodation, disability, exemption, study-abroad, or semester-review columns.

Common columns: `email`, `first_name`, `last_name`, `student_id` (if the source file has one; otherwise leave the column empty).

| Layout | Template | Columns (in order) | Row = |
|---|---|---|---|
| L00 | T00 Registration open | `email,first_name,last_name,student_id,notes_for_staff` | each student to notify |
| L01 | T01 Agreement reminder | `email,first_name,last_name,student_id,notes_for_staff` | each student without a signed agreement |
| L02 | T02 Configuration submitted | `email,first_name,last_name,student_id,configuration_id,group_name,room_type,member_names,notes_for_staff` | each member of each submitted configuration |
| L03 | T03 Draw order and points | `email,first_name,last_name,student_id,draw_7_person_suite,draw_triple,draw_double,points,notes_for_staff` | each student in the draw file |
| L04 | T04 Rank update | `email,first_name,last_name,student_id,room_type,new_rank,notes_for_staff` | each affected student (rank supplied by staff) |
| L05 | T05 Configuration void | `email,first_name,last_name,student_id,configuration_id,group_name,room_type,accepting_member_name,notes_for_staff` | each remaining member of each voided configuration |
| L06 | T06 Configuration locked | `email,first_name,last_name,student_id,configuration_id,group_name,room_type,member_names,notes_for_staff` | each member of each confirmed configuration |
| L07 | T07 New proposal | `email,first_name,last_name,student_id,notes_for_staff` | each student invited to propose |
| L08 | T08 Pick time | `email,first_name,last_name,student_id,group_name,group_size,room_type,pick_time,notes_for_staff` | each member of each group (same pick time on every member's row) |
| L09 | T09 Selection-day / proxy | `email,first_name,last_name,student_id,notes_for_staff` | each participating student |
| L10 | T10 Final assignment | `email,first_name,last_name,student_id,building,room_number,notes_for_staff` | each assigned student |
| L11 | T11 Dust settling | `email,first_name,last_name,student_id,notes_for_staff` | each student to notify |
| L12 | T12 Priority date reminder | `email,first_name,last_name,student_id,notes_for_staff` | each student on the staff-supplied recipient list |
| L13 | T13 Registration closes soon | `email,first_name,last_name,student_id,notes_for_staff` | each student on the recipient list (see P2-03R) |

### Field definitions
- `configuration_id` — the ID from the configuration submission export. If the export has none, ask staff; do not invent one.
- `room_type` — exactly as written in the source file.
- `member_names` — all members of the configuration, "First Last" separated by ", ", in the order they appear in the source file. Includes the recipient.
- `draw_*`, `points`, `new_rank`, `pick_time` — copied exactly from the staff-supplied file.
- `group_name` — the anonymized name the group chose on the configuration form (D-010), copied exactly from the flow's spreadsheet or the approved configuration roster. Never make one up, shorten it, or "fix" it. If it is blank, or two configurations share it (ignoring capital letters and spaces), leave it as is and list the rows under "Rows needing attention" ([OPEN-E12]). Standalone singles have no configuration, so they may have no group_name: ask staff what T08 should say for them ([MISSING PROCESS 3.9]).
- `group_size` — member count from the source file.
- `accepting_member_name` — the member who accepted a configuration elsewhere, as named in the staff-supplied acceptance list.

### Not a mail-merge layout: the Power Automate log
`power_automate/Configurations_log_table_headers.csv` is the column list for the spreadsheet the automatic T02 flow writes to. It starts with the L02 columns (including `group_name`) and adds `submitted_at` and `submitted_by` at the end. It is a record for staff, not a mail-merge file, so the "notes_for_staff is last" rule does not apply to it. Never use it as a merge source without removing `notes_for_staff`, `submitted_at` and `submitted_by`.

### Header-only starter files
The folder `csv_headers/` in this kit holds one empty CSV per layout with the header row only.
