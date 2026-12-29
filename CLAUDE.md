# Support Request Tracker

A Power Automate sample project by John Dave Cabutaje.

**Goal:** One Outlook email creates one SharePoint task. A duplicate never creates a second task. A failed run always sends an alert.

**Status:** Phases 0 to 7 done (both flows built under My flows, since Solutions aren't available; exported as packages into src/flows with private details replaced; all 9 tests passed; README, troubleshooting guide and redacted screenshots done; screen recording skipped). Phase 8 (Power BI) done on 29 December 2026: report built in Power BI Desktop, accuracy check passed (6 flow-created tasks, 6 Created log rows); the .pbix stays off GitHub because it holds real list data. Pushed to GitHub (public) on 28 December 2026 as power-automate-support-tracker, with a README cover page, description and topics. Update this line as phases are finished.

---

## Rules for Claude Code

1. Work one phase at a time. Stop at each **Done when** check and ask me to confirm it.
2. Use fictional data only. Never use real client, health or personal information.
3. Never invent test results, screenshots or run links. Leave a test as `Not run` until I report the result.
4. Never ask for or store passwords, tokens or connection secrets. I sign in myself.
5. Explain each step in plain English. I know n8n but I'm new to Power Automate, so compare the two when it helps.
6. The Power Automate designer is where the flows are first built. Don't write flow JSON from scratch. Edit exported JSON only when I ask, after a Git commit.
7. If a Microsoft screen or command doesn't match this file, check Microsoft Learn before guessing.
8. Ask before pushing to GitHub, importing a solution or deleting anything.

## What happens where

| Work | Where |
|---|---|
| Documentation, test log, version history, exported flow code | VS Code |
| SharePoint lists | Browser |
| Building flows and signing in to connections | Browser, at make.powerautomate.com |
| Exporting flows into this folder | VS Code terminal, with the `pac` command |

---

## How it works

```mermaid
flowchart TD
    A[Email arrives with REQ in the subject] --> B{Valid request number?}
    B -- No --> C[Log: Needs review, notify the team]
    B -- Yes --> D{Task already exists?}
    D -- Yes --> E[Log: Duplicate, no new task]
    D -- No --> F[Create one SharePoint task]
    F --> G[Log: Created, notify Teams]
    B -. a step fails .-> X[Email alert, log: Failed, mark the run as Failed]
    D -. a step fails .-> X
    F -. a step fails .-> X
```

**Request number format:** `REQ-` followed by exactly 4 digits, such as `[REQ-1001] Printer not working`.

**What counts as a duplicate:** any email with a request number that already has a task. This includes resent emails and replies. Duplicates are logged, so nothing disappears silently.

---

## Phase 0: Accounts and tools

- [x] Microsoft 365 **work or business account** with Outlook, SharePoint, Teams and Power Automate. A personal Outlook.com account isn't enough.
- [ ] If using a trial, write down the renewal date and price: `Microsoft 365 Business Basic trial, ends 21 January 2027, price after trial: ________`
- [x] VS Code extension: **Power Platform Tools** (this installs the `pac` command)
- [ ] Restart VS Code, then run `pac help` in its terminal
- [x] Run `git init` in this folder

Create this structure:

```text
support-request-tracker/
  CLAUDE.md                  this file
  README.md                  project summary for clients
  .gitignore
  docs/
    list-schema.md           SharePoint columns
    flow-design.md           every step and expression
    test-log.md              test results
    troubleshooting.md       one-page guide
    screenshots/
  src/solution/              unpacked flow code
  exports/                   zip files, not committed
```

`.gitignore` must contain:

```text
exports/
.env
*.zip
```

**Done when:** I can open Power Automate, SharePoint and Teams with the same account, and `pac help` works.

---

## Phase 1: SharePoint lists

Create a **private** SharePoint team site named `Support Tracker Demo`. Type column names without spaces at first, because SharePoint keeps the original name internally.

### List 1: `SupportTasks`

| Column | Type | Settings |
|---|---|---|
| Title | Single line of text | Already exists |
| RequestNumber | Single line of text | Required, **Enforce unique values: Yes** |
| SenderEmail | Single line of text | |
| ReceivedAt | Date and time | Include time |
| DueDate | Date and time | Date only |
| TaskStatus | Choice | New, In progress, Done. Default: New |
| MessageId | Multiple lines of text | Plain text, used for tracing only |

### List 2: `RequestLog`

| Column | Type | Settings |
|---|---|---|
| Title | Single line of text | Already exists |
| RequestNumber | Single line of text | **Not** unique |
| Outcome | Choice | Created, Duplicate, Needs review, Failed |
| RunLink | Multiple lines of text | Plain text |

**Access:** Only site owners and the support group can open these lists. Check with a second account if one is available.

**Done when:** I add two test tasks by hand with the same RequestNumber and SharePoint rejects the second. Delete the test tasks afterwards.

---

## Phase 2: Main flow

Create a solution named `SupportRequestTracker`, then add an automated cloud flow named `Email to Task`.

If **Solutions** isn't available in the environment, build the flow under **My flows** and use the fallback in Phase 5.

### Trigger

**Office 365 Outlook: When a new email arrives (V3)**

- Folder: Inbox
- Subject Filter: `REQ`
- Include Attachments: No
- Settings > Concurrency Control: On, limit **1**, so emails are handled one at a time

> **Don't trigger on a folder that emails are moved into.** The trigger uses the received time, so it can skip an email moved in after a newer one.

> **Prevent alert loops.** No email this project sends may contain the letters `REQ` in its subject, in any case. That includes the word "request". The only exception is the health check email in Phase 4.

### Scope: `Try`

**1. Compose `SafeSubject`** (always leaves something to read, even with no number)

```text
concat(toUpper(coalesce(triggerOutputs()?['body/subject'], '')), ' REQ-???? ')
```

**2. Compose `Candidate`** (the first `REQ-` plus the next 5 characters)

```text
substring(outputs('SafeSubject'), indexOf(outputs('SafeSubject'), 'REQ-'), 9)
```

**3. Compose `RequestNumber`**

```text
substring(outputs('Candidate'), 0, 8)
```

**4. Compose `IsValid`** (4 digits, and no fifth digit, so `REQ-12345` isn't cut down to `REQ-1234`)

```text
and(isInt(concat('1', substring(outputs('Candidate'), 4, 4), '1')), not(isInt(substring(outputs('Candidate'), 8, 1))))
```

The extra `1` on each side makes sure all 4 characters are digits. Without it, text such as `-123` could count as a number.

**5. Condition: `IsValid` is equal to `true`** (enter `true` as an expression)

**If no:**
- Create item in `RequestLog`: Title `Check the subject line`, Outcome `Needs review`, RunLink
- Post in Teams: "An email needs review. Check the request log."

**If yes:**
- **Get items** from `SupportTasks`, Top Count `1`, Filter Query:

```text
RequestNumber eq '@{outputs('RequestNumber')}'
```

- **Condition `IsNew`:** this expression is equal to `true`

```text
empty(outputs('Get_items')?['body/value'])
```

- **IsNew, if yes:** create the task, add a `Created` row to `RequestLog`, then post the request number and task link in Teams.
- **IsNew, if no:** add a `Duplicate` row to `RequestLog`. Don't create a task.

Task values:

| Column | Value |
|---|---|
| Title | Email subject |
| RequestNumber | `outputs('RequestNumber')` |
| SenderEmail | From |
| ReceivedAt | Received Time |
| DueDate | `formatDateTime(addDays(utcNow(), 3), 'yyyy-MM-dd')` |
| TaskStatus | New |
| MessageId | Internet Message Id |

### Why duplicates are blocked twice

1. The flow looks for an existing task first.
2. The SharePoint column refuses a repeated number, even if the flow check goes wrong.

If the second protection is ever needed, the run fails and sends an alert. That is safer than creating a second task.

**Done when:** Tests 1 to 5 in Phase 6 pass.

---

## Phase 3: Failure alerts

Add a scope named `Catch` after `Try`. In **Configure run after**, select only **has failed** and **has timed out**.

**1. Filter array `FailedSteps`**

- From: `result('Try')`
- Condition: `item()?['status']` is equal to `Failed`

`result()` only lists the top-level steps in the scope. If the failure is inside a condition, use the run link to find the exact step.

**2. Compose `RunLink`**

```text
concat('https://make.powerautomate.com/environments/', workflow()?['tags']?['environmentName'], '/flows/', workflow()?['tags']?['logicAppName'], '/runs/', workflow()?['run']?['name'])
```

Click the link in a real alert. If it doesn't open the run, inspect the output of `workflow()` and correct the path. For the log rows inside `Try`, add the same Compose there as `RunLinkTry`.

**3. Send an email (V2)** before any other action

- Subject: `ALERT: Support tracker failed`
- Body: time, failed step name and run link. **Don't include the original email's subject or body.**

**4. Create item in `RequestLog`** with Outcome `Failed`

- Configure run after: is successful, has failed, has timed out

**5. Terminate** with status `Failed`

- Configure run after: is successful, has failed, has timed out, is skipped
- Without this step, a handled failure would show as a successful run.

**Done when:** Test 6 passes and the run history shows **Failed**.

---

## Phase 4: Daily health check

A flow that never starts can't send its own alert. This second flow tests the whole process every day.

Create a scheduled flow named `Daily Health Check`:

1. Recurrence: once a day
2. Compose `StartTime`: `utcNow()`
3. Send an email to the monitored inbox with the subject `[REQ-0000] Health check`
4. Delay: 60 minutes, because the email trigger can occasionally be late
5. Get items from `RequestLog`, Filter Query:

```text
RequestNumber eq 'REQ-0000' and Created ge '@{outputs('StartTime')}'
```

6. If nothing is found, send an email with the subject `ALERT: Support tracker did not respond`

The first run creates one `REQ-0000` task. Every later run should be logged as `Duplicate`, which also proves duplicate blocking still works. In the main flow, don't post Teams messages for `REQ-0000`.

Add a `Catch` scope here too, so a broken health check also sends an alert.

**Known limit:** if the whole account or Power Automate is down, neither flow can send an alert.

**Done when:** Test 7 passes.

---

## Phase 5: Bring the flows into VS Code

Get the environment URL from the Power Platform admin center, then run these from the project folder:

```powershell
pac auth create --environment "https://YOUR-ORG.crm.dynamics.com"
```

```powershell
pac solution export --name SupportRequestTracker --path exports/SupportRequestTracker.zip --overwrite
```

```powershell
pac solution unpack --zipfile exports/SupportRequestTracker.zip --folder src/solution --packagetype Unmanaged
```

The flow definitions appear as JSON files in the unpacked solution's `Workflows` folder.

**Fallback without Solutions:** open the flow in the browser, choose **Export > Package (.zip)** and unzip it into `src/`.

**Before publishing to GitHub,** search the exported files for email addresses, site URLs, tenant names and IDs. Replace them with placeholders in the public copy.

**Done when:** the exported code is committed and contains no private information.

---

## Phase 6: Tests

Copy this table into `docs/test-log.md` and record real results.

| # | Test | Expected result | Result | Evidence |
|---|---|---|---|---|
| 1 | Send `[REQ-1001] Printer not working` | One task, logged as Created | Not run | |
| 2 | Send the same email again | Still one task, logged as Duplicate | Not run | |
| 3 | Reply with `RE: [REQ-1001] Printer not working` | Still one task, logged as Duplicate | Not run | |
| 4 | Send `REQ help please` | No task, logged as Needs review | Not run | |
| 5 | Send `[REQ-12345] Too many digits` | No task, logged as Needs review | Not run | |
| 6 | In the create task step, temporarily enter `DoesNotExist` as the list name, then send `[REQ-1002] Forced failure` | Alert received, run shows Failed, no task | Not run | |
| 7 | Turn off `Email to Task` and run the health check | "Did not respond" alert received | Not run | |
| 8 | Quickly send two emails with `[REQ-1003]` | Exactly one task | Not run | |
| 9 | Open the lists with an account that has no access | Access denied | Not run | |

After tests 6 and 7, restore the correct list, turn the flow back on and repeat test 1 with a new number.

**Done when:** every test has a real result, and failures are fixed and tested again.

---

## Phase 7: Documentation and proof

**`docs/troubleshooting.md`** must fit on one page and cover:

| Problem | Check first |
|---|---|
| No task was created | Does the subject contain `REQ-` and 4 digits? Is the flow on? Check `RequestLog`. |
| Alert received | Open the run link and find the step marked in red. |
| Connection error | Reconnect the account under Connections, then resubmit the run. |
| "Did not respond" alert | Is `Email to Task` on? Is the mailbox connection working? |
| Real request logged as Duplicate | Was the number reused by mistake? Ask the sender for a new number. |

Also include who owns the flows, who receives alerts and how to transfer ownership. In a real company, use a shared mailbox and a company-owned account, not a personal one.

**`README.md`** must include:
- The problem and what the project does
- The flow diagram
- How errors, duplicates and access are handled
- Test results
- This note: "Sample project using fictional data. It has not been used with real clients or health information."

**Proof to collect:** screenshots of both flows, both lists, an alert and the test log, plus a 2-minute screen recording. Hide email addresses and tenant names.

---

## Phase 8: Power BI report (optional)

Connect Power BI Desktop to both lists and show:
- Open, overdue and completed tasks
- Emails by outcome: Created, Duplicate, Needs review, Failed

**Accuracy check:** the number of `Created` rows in `RequestLog` should equal the number of flow-created tasks in `SupportTasks`. Show both numbers on the report, and investigate any difference.

---

## Known limits

- Emails without `REQ` in the subject are ignored in this demo. A real setup should use a dedicated shared mailbox with no subject filter, so every email is logged.
- A flow that isn't triggered for 90 days might be turned off, depending on the license. The daily health check helps prevent this.
- This project shows careful data handling. It does **not** make a system HIPAA compliant.

## References

- [When a new email arrives: known limits](https://learn.microsoft.com/en-us/connectors/office365/)
- [Power Automate error handling](https://learn.microsoft.com/en-us/power-automate/guidance/coding-guidelines/error-handling)
- [Power Platform Tools for VS Code](https://learn.microsoft.com/en-us/power-platform/developer/howto/install-vs-code-extension)
- [`pac solution` commands](https://learn.microsoft.com/en-us/power-platform/developer/cli/reference/solution)
- [Power Automate limits](https://learn.microsoft.com/en-us/power-automate/limits-and-config)
- [Power Apps Developer Plan changes](https://learn.microsoft.com/en-us/power-platform/developer/plan)

---

## First prompt to use in Claude Code

> Read CLAUDE.md. Start with Phase 0. Check which tools are already installed, create the folder structure, and tell me the first thing I need to do in the browser. Stop when Phase 0 is done.
