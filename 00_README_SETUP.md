# ResLife Room Selection Project Kit (2027–2028) — Setup

This kit sets up a Claude.ai Project that ResLife staff use at each step of Room Selection. Staff open a chat, say which step they're at (for example "P2-02"), and upload that step's files. The assistant drafts emails and mail-merge CSVs, checks data, and builds checklists and rosters. It never sends anything and stops to ask whenever a rule is unknown.

## Files

| File | Where it goes | What it is |
|---|---|---|
| 01_PROJECT_INSTRUCTIONS.md | Paste into the Project's **Instructions** field | The strict rules the assistant follows |
| 02_KNOWLEDGE_BASE.md | Upload to **Project knowledge** | Facts only, from the procedures guide and the email flow |
| 03_RUNBOOK.md | Upload to **Project knowledge** | Each step: inputs, outputs, blockers, human checkpoints |
| 04_EMAIL_TEMPLATES.md | Upload to **Project knowledge** | Email templates with merge fields |
| 05_MAIL_MERGE_CSV_LAYOUTS.md | Upload to **Project knowledge** | CSV column layouts for each template |
| 06_OPEN_QUESTIONS.md | Upload to **Project knowledge** | Everything still unknown |
| 07_DECISIONS_LOG.md | Upload to **Project knowledge** (re-upload after each edit) | Dates, sender details, and staff-confirmed answers |
| csv_headers/ | Keep for staff use (optional upload) | Header-only CSV files for each layout |
| power_automate/ | Keep for staff use (do not upload) | Step-by-step guide for the automatic "configuration submitted" email (T02), the spreadsheet column titles, and a technical copy of the flow |

## Setup steps

1. Create a new Claude.ai Project, for example "ResLife Room Selection 2027–28".
2. Paste the text below the line in 01_PROJECT_INSTRUCTIONS.md into the Project Instructions.
3. Upload files 02–07 as Project knowledge.
4. Fill in what is still blank in 07_DECISIONS_LOG.md: the remaining dates (the main 2027 dates are already in), the Selection Day schedule, sender name, reply-to and sign-off, and the J1 instructions. Re-upload it.
5. Start a chat and type **"S00"**. The assistant lists every blank that still needs filling.
6. **Optional: turn on daily reminders.** At the end of S00 the assistant asks if you want them (or type **"R00"** any time). Say yes and answer three quick questions. It writes a Claude scheduled task for you: click **Schedule** if the app offers it, or go to **Scheduled → New task → Set up manually** and paste it in. Each day you get a short "what's pending" digest in the **Scheduled** section of the Claude app, without opening a chat. No connectors are used and nothing goes to students. Scheduled tasks need a paid Claude plan. Putting the key dates in your own calendar is still a good backup.

## Day-to-day use

- **"What's next?"** Start a chat with **"NOW"** any time. The assistant lists what is overdue, what is due in the next two weeks, and which files to have ready.
- **Doing a step:** say the step ID (for example "P2-02") and upload the files it asks for. You get the email draft and the mail-merge spreadsheet back, ready for you to check and send.
- **After each step:** mark it Done in section 7 of the Decisions Log and re-upload the file, so "NOW" stays accurate. If you use daily reminders, type **"R01"** to refresh them so they stop listing finished steps.

## How the gaps get closed

The assistant treats every [MISSING PROCESS], [TO CONFIRM], and [OPEN] item as unknown. When staff answer one, add the answer to section 6 of 07_DECISIONS_LOG.md and re-upload it. An answer typed into a chat only applies to that chat. Step X-02 drafts the log entry for you.
