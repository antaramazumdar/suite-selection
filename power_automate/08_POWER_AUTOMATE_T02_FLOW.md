# How to set up the automatic "configuration submitted" email

This guide walks you through building an automatic email in **Power Automate** (Microsoft's tool for making things happen on their own). Once it's set up, every time a group submits the room configuration form, each person in the group gets an email confirming it.

You don't need any coding experience. You'll click through menus, copy and paste some text, and pick things from lists. Plan on about 45 minutes, done in one sitting.

---

## What it will do

Every time someone submits the form, it will:

1. **Read the answers:** the room type, the group's chosen anonymized name, plus each member's name and email.
2. **Look for problems** that staff check for today:
   - the number of people doesn't fit the room (for example, 2 people for a triple)
   - a student is already in another group
   - the same email is typed twice in one group
   - the group name is blank, or another group already used the same name
3. **Write each member into a spreadsheet**, one row per student, so you have a running record of every group.
4. **Send the emails:**
   - **No problems found:** each member gets their own confirmation email right away.
   - **A problem found:** the emails wait. A staff member gets a message in Outlook or Teams with an **Approve** and a **Reject** button. Approve sends the emails. Reject sends nothing, and staff follow up with the group themselves.

It only points out problems. It never decides whether a group is allowed. That's still up to staff.

---

## What the students will get

> **Subject:** Your room configuration was submitted
>
> Hi Jordan,
>
> A triple configuration that includes you has been submitted. The members of this configuration are: Jordan Lee, Sam Patel, Alex Kim.
>
> Your group's name: Blue Herons
>
> ResLife will review this configuration before it is confirmed. You do not need to do anything right now.
>
> *[your sign-off]*
> *[your name or office name]*

The second and third paragraphs are the T02 wording from the templates file. ResLife still needs to approve it, along with the subject, the group name line, and the "ResLife will review…" line (Open Question G5). You can change the subject and that line in step 2.

---

## Before you start: decide three things

You can leave these as placeholders and fill them in later, but nothing will be sent until you do.

| What | Example |
|---|---|
| The email address the messages come **from** | reslife@olin.edu |
| The name and sign-off at the bottom | "Best, / Residence Life" |
| Who gets the Approve/Reject message for problem groups | a staff member's email |

Use the same sender name and sign-off as section 4 of the Decisions Log, so these emails match the ones the Project drafts. Replies go to the inbox the email is sent from.

If the emails will come from a **shared inbox** (like reslife@), you need permission to send from it. Your IT team can set this up. Ask them for "Send As permission on the shared mailbox".

---

## A few things you'll see in Power Automate

- **Step:** each box in your flow. You add a step with the **+** button between boxes.
- **The lightning-bolt list:** when you click into a box, a small lightning-bolt icon appears. Click it to see a list of your form's answers (like "Member 1 email") and pick one. Power Automate calls this list **Dynamic content**.
- **The *fx* button:** this is for pasting formulas. Click into a box, click **fx**, paste the formula from this guide, then click **Add**. Paste formulas exactly as written.
- **Renaming a step:** click the step's title at the top of its box and type a new name. **Rename every step to the exact name in bold in this guide.** The formulas look for steps by name. If a name is wrong, the formula won't work.

---

## Part 1: Make the spreadsheet (5 minutes)

This is where every submission gets recorded.

1. In OneDrive or your team's SharePoint, create a new Excel file called **Configuration submissions 2027-28**.
2. Open `Configurations_log_table_headers.csv` from this folder, copy its single row, and paste it into row 1 of the spreadsheet. You'll get 11 column titles, starting with **email** and ending with **submitted_by**.
3. Select those 11 cells, then click **Insert → Table**. Tick **My table has headers** and click **OK**.
4. Click inside the table. On the **Table Design** tab, change **Table Name** (top left) to **Configurations**.
5. Save and close.

*Already made the spreadsheet with 10 columns?* Click in the table, right-click the **room_type** column title, choose **Insert → Table Columns to the Left**, and name the new column **group_name**. Then make the changes marked "group name" in steps 5, 7, 8, 9 and 10 below.

**On the form itself:** add a short-answer question such as *"Choose a name for your group. It will be used instead of your names on any list other students can see, so don't include anyone's real name."* and turn on **Required**.

---

## Part 2: Build the flow

Go to **make.powerautomate.com** and sign in with your Olin account. Click **Create → Automated cloud flow**. Name it **Configuration submitted email**, search for and pick **When a new response is submitted** (Microsoft Forms), and click **Create**.

### Step 1: Pick your form
In the first box, choose your room configuration form from the **Form Id** list.

*If your form doesn't appear:* it may belong to a group. Open the form for editing, copy the part of the web address after `FormId=`, and paste it into the box.

### Step 2: Your settings
This box holds everything you might want to change later, all in one place.

Click **+** → search for **Compose** → add it, and rename it **Settings**. In the **Inputs** box, paste the text below, then replace the parts in CAPITALS:

```json
{
  "SHARED_MAILBOX": "REPLACE_SHARED_MAILBOX@olin.edu",
  "SENDER_NAME": "REPLACE_SENDER_NAME",
  "SIGNOFF": "REPLACE_SIGNOFF",
  "STAFF_REVIEWER": "REPLACE_STAFF_EMAIL@olin.edu",
  "SUBJECT": "Your room configuration was submitted",
  "NEXT_STEP_TEXT": "ResLife will review this configuration before it is confirmed. You do not need to do anything right now."
}
```
Keep the quote marks and commas exactly as they are. Only change the words between the quotes.

### Step 3: Get the form answers
Add a step: **Get response details** (Microsoft Forms). Rename it **Get response details**.
- **Form Id:** the same form as step 1.
- **Response Id:** click the lightning bolt and pick **Response Id**.

### Step 4: Two blank lists the flow fills in as it runs
Add a step: **Initialize variable**. Fill in:
- Rename the step to: **Init already in another**
- Name: `AlreadyInAnother`
- Type: **Array**
- Value: `[]`

Add another **Initialize variable**:
- Rename the step to: **Init send student email**
- Name: `SendStudentEmail`
- Type: **Boolean**
- Value: `true`

(The first keeps a list of students already in another group. The second is an on/off switch for sending the emails.)

### Step 5: Pull out the group's details
Add three **Compose** steps, one after another:

**A. Rename to Configuration ID.** In Inputs, use the lightning bolt to pick **Response Id**. This number matches the "ID" column in the form's own Excel download.

**B. Rename to Room type.** In Inputs, use the lightning bolt to pick your **room type** question.

**B2. Rename to Group name.** In Inputs, use the lightning bolt to pick your **group name** question.

**C. Rename to All members.** In Inputs, paste this:

```json
[
  { "name": "", "email": "" },
  { "name": "", "email": "" },
  { "name": "", "email": "" },
  { "name": "", "email": "" },
  { "name": "", "email": "" },
  { "name": "", "email": "" },
  { "name": "", "email": "" },
  { "name": "", "email": "" }
]
```
There are 8 lines, one per member slot on the form. On each line, put your cursor **between the two empty quote marks** and use the lightning bolt to insert the matching answer: Member 1's name on line 1 after `"name":`, Member 1's email on line 1 after `"email":`, and so on down to Member 8.

### Step 6: Tidy up the member list
These steps throw away empty member slots (a double only fills 2 of the 8) and prepare the names for the email.

**A. Add a Select step** (under "Data Operation") and rename it **Select members**.
- **From:** click **fx** and paste `outputs('All_members')`
- **Map:** you'll see two columns, a name on the left and a value on the right. Fill in four rows. Type the left side. For the right side, click **fx** and paste:

| Left side (type it) | Right side (paste with fx) |
|---|---|
| `name` | `trim(coalesce(item()?['name'], ''))` |
| `email` | `toLower(trim(coalesce(item()?['email'], '')))` |
| `first_name` | `first(split(trim(coalesce(item()?['name'], '')), ' '))` |
| `last_name` | `if(contains(trim(coalesce(item()?['name'], '')), ' '), trim(substring(trim(item()?['name']), indexOf(trim(item()?['name']), ' '))), '')` |

**B. Add a Filter array step** (under "Data Operation") and rename it **Filled members**.
- **From:** click **fx** and paste `body('Select_members')`
- Click **Edit in advanced mode** and replace whatever is there with:
  `@not(equals(item()?['email'], ''))`

**C. Add a Select step** and rename it **Names only**.
- **From:** click **fx** and paste `body('Filled_members')`
- Click the small switch on the right of **Map** so it becomes a single box. Click **fx** and paste `item()?['name']`

**D. Add a Select step** and rename it **Emails only**.
- **From:** click **fx** and paste `body('Filled_members')`
- Switch **Map** to a single box again. Click **fx** and paste `item()?['email']`

**E. Add a Compose step** and rename it **Member names**.
- **Inputs:** click **fx** and paste `join(body('Names_only'), ', ')`
- This makes the line "Jordan Lee, Sam Patel, Alex Kim" used in the email.

### Step 7: Look for problems

**A. Add a Compose step** and rename it **Room sizes**. In Inputs, paste:
```json
{ "double": 2, "triple": 3, "7-person suite": 7, "8-person suite": 8 }
```
This tells the flow how many people fit each room type. Capital letters don't matter. If a choice on your form is spelled differently (for example "7 Person Suite"), change it here to match, in lowercase.

**B. Add a Compose step** and rename it **Expected size**. Click **fx** and paste:
`outputs('Room_sizes')?[toLower(outputs('Room_type'))]`

**C. Add a Compose step** and rename it **Member count**. Click **fx** and paste:
`length(body('Filled_members'))`

**D. Check whether anyone is already in another group.**
Add an **Apply to each** step (under "Control") and rename it **Check each member**. This repeats the steps inside it once for each student.
- In the top box, click **fx** and paste `body('Filled_members')`
- Open the step's **Settings**, turn **Concurrency control** on, and set it to **1**. That makes it go one student at a time.

Inside this box, add two steps:

1. **List rows present in a table** (Excel Online (Business)). Rename it **List rows for this email**.
   - Pick the spreadsheet from Part 1 and the table **Configurations**.
   - Open **Advanced parameters** and turn on **Filter Query**. Type `email eq ''`, put your cursor between the two quote marks, click **fx**, and paste:
     `replace(items('Check_each_member')?['email'], '''', '''''')`
   - (In plain words, this says "find rows where the email matches this student".)

2. **Condition** (under "Control"). Rename it **If already listed**.
   - Left box: click **fx** and paste `length(body('List_rows_for_this_email')?['value'])`
   - Middle: choose **is greater than**
   - Right box: type `0`
   - In the **True** side, add:
     - a **Select** step renamed **Other config ids**. In **From**, click **fx** and paste `body('List_rows_for_this_email')?['value']`. Switch **Map** to a single box, click **fx**, and paste `item()?['configuration_id']`
     - an **Append to array variable** step. Name: `AlreadyInAnother`. In **Value**, click **fx** and paste:
       `concat(items('Check_each_member')?['name'], ' (', items('Check_each_member')?['email'], ') also in configuration ', join(body('Other_config_ids'), ', '))`
   - Leave the **False** side empty.

**E. Check whether another group already used this group name.** Below the "Check each member" box (not inside it), add two steps:

1. **List rows present in a table** (Excel Online (Business)). Rename it **List rows with this group name**.
   - Pick the same spreadsheet and the table **Configurations**.
   - Open **Advanced parameters** and turn on **Filter Query**. Type `group_name eq ''`, put your cursor between the two quote marks, click **fx**, and paste:
     `replace(outputs('Group_name'), '''', '''''')`
2. **Select** step renamed **Same name config ids**. In **From**, click **fx** and paste `body('List_rows_with_this_group_name')?['value']`. Switch **Map** to a single box, click **fx**, and paste `item()?['configuration_id']`

This matches the exact spelling. A name that differs only in capital letters or spacing ("Blue Herons" and "blue herons") can slip past it; the assistant catches those when staff upload the spreadsheet in runbook step P2-03. If the same group submits the form a second time, its own earlier rows will show up here too, which is fine: staff see the flag and approve.

**F. Write down any problems found.** Below those, add a **Compose** step and rename it **Notes for staff**. Click **fx** and paste all of this:
```
trim(concat(
  if(equals(outputs('Expected_size'), outputs('Member_count')), '', concat('Member count ', string(outputs('Member_count')), ' does not match room type "', outputs('Room_type'), '" (expected ', coalesce(string(outputs('Expected_size')), 'unknown'), '). ')),
  if(less(length(union(body('Emails_only'), body('Emails_only'))), length(body('Emails_only'))), 'The same email is listed twice in this configuration. ', ''),
  if(greater(length(variables('AlreadyInAnother')), 0), concat('Already in another configuration: ', join(variables('AlreadyInAnother'), '; '), '. '), ''),
  if(equals(outputs('Group_name'), ''), 'No group name was given. ', if(greater(length(body('List_rows_with_this_group_name')?['value']), 0), concat('Group name "', outputs('Group_name'), '" is already used by configuration ', join(union(body('Same_name_config_ids'), body('Same_name_config_ids')), ', '), '. '), ''))
))
```
If everything looks fine, this comes out blank. If not, it holds a short note like *"Member count 2 does not match room type "triple" (expected 3)."*

### Step 8: Record each member in the spreadsheet
Add an **Apply to each** step and rename it **Log each member**. In the top box, click **fx** and paste `body('Filled_members')`.

Inside it, add **Add a row into a table** (Excel Online (Business)). Pick the same spreadsheet and the **Configurations** table. Boxes appear for each column. Fill them in like this:

| Column | What to put in it |
|---|---|
| email | **fx**: `items('Log_each_member')?['email']` |
| first_name | **fx**: `items('Log_each_member')?['first_name']` |
| last_name | **fx**: `items('Log_each_member')?['last_name']` |
| student_id | leave empty |
| configuration_id | **fx**: `outputs('Configuration_ID')` |
| group_name | **fx**: `outputs('Group_name')` |
| room_type | **fx**: `outputs('Room_type')` |
| member_names | **fx**: `outputs('Member_names')` |
| notes_for_staff | **fx**: `outputs('Notes_for_staff')` |
| submitted_at | lightning bolt: **Submission time** |
| submitted_by | lightning bolt: **Responders' Email** |

### Step 9: Ask staff first if there's a problem
Below the "Log each member" box, add a **Condition** step and rename it **If flagged**.
- Left box: click **fx** and paste `outputs('Notes_for_staff')`
- Middle: choose **is not equal to**
- Right box: leave empty

In the **True** side, add:

1. **Start and wait for an approval** (Approvals). Choose **Approve/Reject – First to respond**. Leave the step's name as it is.
   - **Title:** type `Configuration ` and then use **fx** to insert `outputs('Configuration_ID')`, then type ` needs review before students are emailed`
   - **Assigned to:** **fx**: `outputs('Settings')?['STAFF_REVIEWER']`
   - **Details:** type the labels and insert each answer with **fx**:
     - `Group name:` then `outputs('Group_name')`
     - `Room type:` then `outputs('Room_type')`
     - `Members:` then `outputs('Member_names')`
     - `Problems found:` then `outputs('Notes_for_staff')`
     - finish with the line: `Approve = email every member now. Reject = send nothing; follow up yourself.`
2. **Set variable.** Name: `SendStudentEmail`. In **Value**, click **fx** and paste:
   `equals(body('Start_and_wait_for_an_approval')?['outcome'], 'Approve')`

Leave the **False** side empty.

### Step 10: Send the emails
Below "If flagged", add a **Condition** step and rename it **If send student email**.
- Left box: **fx**: `variables('SendStudentEmail')`
- Middle: **is equal to**
- Right box: **fx**: `true`

In the **True** side, add an **Apply to each** step renamed **Email each member**. In its top box, click **fx** and paste `body('Filled_members')`.

Inside it, add **Send an email from a shared mailbox (V2)** (Office 365 Outlook):
- **Original Mailbox Address:** **fx**: `outputs('Settings')?['SHARED_MAILBOX']`
- **To:** **fx**: `items('Email_each_member')?['email']`
- **Subject:** **fx**: `outputs('Settings')?['SUBJECT']`
- **Body:** click the **</>** button on the body box to switch to code mode, then paste:
```html
<p>Hi @{items('Email_each_member')?['first_name']},</p>
<p>A @{outputs('Room_type')} configuration that includes you has been submitted. The members of this configuration are: @{outputs('Member_names')}.</p>
<p>Your group's name: @{outputs('Group_name')}</p>
<p>@{outputs('Settings')?['NEXT_STEP_TEXT']}</p>
<p>@{outputs('Settings')?['SIGNOFF']}<br>@{outputs('Settings')?['SENDER_NAME']}</p>
```

*Sending from your own address instead of a shared inbox?* Use **Send an email (V2)** instead. It has the same boxes, minus the mailbox one.

Each student gets their own email, so nobody sees the others' email addresses.

Click **Save** (top right).

---

## Part 3: Try it out before students use it

1. In the **Settings** box (step 2), put **your own** email as SHARED_MAILBOX and as STAFF_REVIEWER for now.
2. Fill out the form three times, using your own email for every member:
   - **Test 1:** a double with 2 people. You should get 2 emails, and 2 new spreadsheet rows with nothing in notes_for_staff.
   - **Test 2:** a triple with only 2 people. You should get an Approve/Reject message saying the count doesn't match.
   - **Test 3:** a double that includes someone from Test 1. You should get an Approve/Reject message saying they're already in another group.
   - **Test 4:** a new double (fresh emails, for example with +test4 added before the @ if your mail system allows it) that reuses the group name from Test 1. You should get an Approve/Reject message saying the group name is already used.
3. To see what happened, go to **My flows** and click the flow. The **Run history** list shows each run. A green tick means it worked. A red X means a step failed: click it to see which step, and check that step's name and pasted text against this guide.
4. Delete the test rows from the spreadsheet, put the real addresses back in **Settings**, and save.

---

## Good to know

- **It flags problems but doesn't decide them.** Rules for groups of the wrong size, and for students in two groups, haven't been settled yet (Open Questions 2.7 and 2.8). Rules for group names (must they be unique, what counts as acceptable, what happens if one isn't) are Open Question E12. The flow does not judge whether a name is appropriate; staff do.
- **Rare miss:** if two groups that share a student submit within a few seconds of each other, the "already in another group" check can miss it. The check staff do when registration closes (runbook step P2-04) will still catch it.
- **Approval time limit:** an Approve/Reject message expires after 30 days. If nobody answers by then, no email is sent, and staff can email that group themselves.
- **Privacy:** the email only includes the room type, the group name and the members' names, and it only goes to the group's own members. Nothing about accommodations, exemptions or study abroad.
- **For the Decisions Log:**
  - Done (D-007): every member gets the confirmation, and the email is sent automatically, with staff approval when there's a problem.
  - Fill in the sender name, sign-off and reply address (G2), and approve the subject line and the "ResLife will review…" line (G5).

---

## Optional changes

**One email to the whole group instead of one each.** Replace the "Email each member" box with one **Send an email** step. In **To**, use **fx**: `join(body('Emails_only'), ';')`, and start the email with "Hi everyone,". It's simpler, but everyone sees each other's addresses, and it changes the approved T02 wording slightly.

**Reusing it next year.** Once it works, go to **My flows**, click **…** next to it, choose **Export → Package (.zip)**, and keep the file. You can import it next cycle instead of rebuilding.

---

## Files in this folder

- **08_POWER_AUTOMATE_T02_FLOW.md**: this guide.
- **Configurations_log_table_headers.csv**: the column titles for the spreadsheet in Part 1.
- **T02_configuration_submitted_flow_definition.json**: a technical copy of the finished flow, for whoever helps you if something goes wrong. You don't need to open it.
