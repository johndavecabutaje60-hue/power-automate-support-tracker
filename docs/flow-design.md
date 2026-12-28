# Flow design

## `Email to Task`

Automated cloud flow, built under **My flows**. Solutions aren't available: the Business Basic plan has no Dataverse, so Phase 5 uses the **Export > Package (.zip)** fallback.

### Connections

| Connector | Used for | Connection name |
|---|---|---|
| Office 365 Outlook | Trigger | `Outlook - Support Tracker` (authentication type: Office 365) |
| SharePoint | Get items, Create item | Work account sign-in |
| Microsoft Teams | Flow bot chat messages | Work account sign-in |

### Trigger: When a new email arrives (V3)

| Setting | Value |
|---|---|
| Folder | Inbox |
| Subject Filter | `REQ` |
| Include Attachments | No (default) |
| Concurrency control | On, degree of parallelism 1 |

### Steps

```text
When a new email arrives (V3)
└─ Try (Scope)
   ├─ SafeSubject      (Compose)
   ├─ Candidate        (Compose)
   ├─ RequestNumber    (Compose)
   ├─ IsValid          (Compose)
   ├─ RunLinkTry       (Compose)
   └─ Valid number     (Condition: outputs('IsValid') is equal to true)
      ├─ True
      │  ├─ Get items  (SharePoint, SupportTasks, Top Count 1)
      │  └─ IsNew      (Condition: empty(...) is equal to true)
      │     ├─ True
      │     │  ├─ Create task     (SharePoint Create item, SupportTasks)
      │     │  ├─ Log created     (SharePoint Create item, RequestLog)
      │     │  └─ Notify created  (Teams, Flow bot chat)
      │     └─ False
      │        └─ Log duplicate   (SharePoint Create item, RequestLog)
      └─ False
         ├─ Log needs review      (SharePoint Create item, RequestLog)
         └─ Notify needs review   (Teams, Flow bot chat)
```

Step names can't contain `? < > % & \ /`. That's why the condition is `Valid number`, not `Valid number?`.

### Expressions

Every formula is entered with **fx** (the expression window), never pasted straight into a box. A working formula shows as a coloured token.

| Step | Expression |
|---|---|
| SafeSubject | `concat(toUpper(coalesce(triggerOutputs()?['body/subject'], '')), ' REQ-???? ')` |
| Candidate | `substring(outputs('SafeSubject'), indexOf(outputs('SafeSubject'), 'REQ-'), 9)` |
| RequestNumber | `substring(outputs('Candidate'), 0, 8)` |
| IsValid | `and(isInt(concat('1', substring(outputs('Candidate'), 4, 4), '1')), not(isInt(substring(outputs('Candidate'), 8, 1))))` |
| RunLinkTry | `concat('https://make.powerautomate.com/environments/', workflow()?['tags']?['environmentName'], '/flows/', workflow()?['tags']?['logicAppName'], '/runs/', workflow()?['run']?['name'])` |
| Get items, Filter Query | `RequestNumber eq '` + RequestNumber Outputs + `'` |
| IsNew, left side | `empty(outputs('Get_items')?['body/value'])` |
| Create task, DueDate | `formatDateTime(addDays(utcNow(), 3), 'yyyy-MM-dd')` |

`true` on the right side of both conditions is entered with **fx**, so it's the true/false value, not the word "true".

### Values written

**Create task (SupportTasks)**

| Column | Value |
|---|---|
| Title | Subject |
| RequestNumber | RequestNumber Outputs (the Compose step, not a field from Get items, which would add a For each loop) |
| SenderEmail | From |
| ReceivedAt | Received Time |
| DueDate | Expression above |
| TaskStatus | New |
| MessageId | Internet Message Id |

**RequestLog rows**

| Step | Title | RequestNumber | Outcome | RunLink |
|---|---|---|---|---|
| Log created | `Task created` | RequestNumber Outputs | Created | RunLinkTry Outputs |
| Log duplicate | `Duplicate, no new task` | RequestNumber Outputs | Duplicate | RunLinkTry Outputs |
| Log needs review | `Check the subject line` | (empty) | Needs review | RunLinkTry Outputs |

**Teams messages (Flow bot, chat with the flow owner)**

| Step | Message |
|---|---|
| Notify created | `New task created: ` + RequestNumber Outputs + ` - ` + Create task's Link to item |
| Notify needs review | `An email needs review. Check the request log.` |

### Catch scope (Phase 3)

Runs after **Try** only when Try **has failed** or **has timed out** (not "is successful").

```text
Catch (Scope)
├─ FailedSteps   (Filter array)
├─ RunLink       (Compose)
├─ Send alert    (Office 365 Outlook, Send an email V2)
├─ Log failed    (SharePoint Create item, RequestLog)
└─ Terminate     (Status: Failed)
```

| Step | Setting |
|---|---|
| FailedSteps | From: `result('Try')`. Filter: `item()?['status']` is equal to `Failed` |
| RunLink | Same expression as RunLinkTry |
| Send alert | To: the flow owner's work address. Subject: `ALERT: Support tracker failed` (must never contain "REQ"). Body (fx): `concat('Time: ', utcNow(), '<br>Failed step: ', first(body('FailedSteps'))?['name'], '<br>Run link: <a href="', outputs('RunLink'), '">Open the failed run</a>')` |
| Log failed | Title `Flow failed`, Outcome `Failed`, RunLink = RunLink Outputs. Run after: is successful, has failed, has timed out |
| Terminate | Status Failed. Run after: all four options |

`result('Try')` only lists the top-level steps in Try. A failure deep inside a condition is reported as the condition's name (for example `Valid_Number`). The run link shows the exact step.

The run link format was checked on a real alert: it opens the failed run.

### Health check exception (Phase 4)

Under IsNew → True, **Notify created** sits inside a condition, `Not health check`: RequestNumber Outputs **is not equal to** `REQ-0000`. The daily health check email still gets logged, but it doesn't post in Teams.

## `Daily Health Check`

Scheduled cloud flow, built under **My flows**. It was started as an automated flow with the trigger skipped, then given a Recurrence trigger, because the Create page didn't offer "Scheduled cloud flow".

```text
Recurrence (every 1 day)
├─ StartTime     (Compose: utcNow(), entered with fx)
├─ Try (Scope)
│  ├─ Send test email   (Outlook, to the monitored inbox, subject [REQ-0000] Health check)
│  ├─ Delay             (60 minutes)
│  ├─ Get items         (SharePoint, RequestLog)
│  └─ Nothing logged    (Condition: empty(outputs('Get_items')?['body/value']) is equal to true)
│     ├─ True
│     │  └─ Send no response alert  (subject: ALERT: Support tracker did not respond)
│     └─ False (nothing: the main flow answered)
└─ Catch (Scope, runs after Try has failed or timed out)
   ├─ Send health check alert  (subject: ALERT: Health check flow failed)
   └─ Terminate                (Status: Failed)
```

| Step | Setting |
|---|---|
| Get items, Filter Query | `RequestNumber eq 'REQ-0000' and Created ge '` + StartTime Outputs + `'` |
| Delay | 60 minutes in normal use. It was set to 5 minutes only while running test 7, then set back. |

The first run creates one `REQ-0000` task (Created). Every later run is logged as Duplicate, which also proves duplicate blocking still works.

`[REQ-0000] Health check` is the only email this project sends with "REQ" in the subject. Every alert subject starts with `ALERT:` and never contains "REQ", so alerts can't start the main flow.
