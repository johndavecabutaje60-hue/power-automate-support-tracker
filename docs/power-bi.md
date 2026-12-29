# Power BI report

A one-page report in Power BI Desktop that reads the two SharePoint lists and shows how the tracker is doing.

![Power BI report](screenshots/power-bi-report.png)

## What it shows

| Visual | What it answers |
|---|---|
| Three cards: **Open tasks**, **Overdue tasks**, **Completed tasks** | How much work is waiting, late or done |
| Bar chart: **Emails by Outcome** | How every email was handled: Created, Duplicate, Needs review or Failed |
| Two cards: **Created log rows**, **Flow-created tasks** | The accuracy check (below) |

## Accuracy check

Every task the flow creates should have exactly one `Created` row in RequestLog. The report shows both numbers side by side.

**Result on 29 December 2026: passed.** Flow-created tasks: **6**. Created log rows: **6**.

The other numbers on that day also match the test history:

| Number | Value | Where it comes from |
|---|---:|---|
| Created | 6 | REQ-1001, REQ-0000 (health check), REQ-1003, REQ-1004, REQ-1005, REQ-1006 |
| Duplicate | 6 | Tests 2, 3 and 8, plus the daily health check emails, which are logged as Duplicate by design |
| Needs review | 4 | Tests 4 and 5, the Phase 5 retest (`REQ need help`), and the first test 1 run, which hit a formula bug |
| failed | 2 | Test 6, and the REQ-1004 run that hit the SenderEmail setting |
| Open tasks | 6 | All six tasks are still New |
| Overdue / Completed | 0 / 0 | Tasks are due 3 days after arrival, and none was marked Done |

The two Failed rows were logged before the outcome spelling was fixed in Phase 5, so they're stored as `failed` in lowercase. Power BI compares text without regard to case, so they still count as Failed, but the chart label shows the lowercase spelling.

## How it connects

1. Power BI Desktop (free, from the Microsoft Store): **Get data > More > SharePoint Online list**.
2. Site URL: `https://<your-tenant>.sharepoint.com/sites/SupportTrackerDemo`
3. Implementation **2.0**, View mode **Default**, so only the columns shown in each list come through.
4. Sign in with **Microsoft account** (the work account).
5. In the Navigator, tick **only** `SupportTasks` and `RequestLog`. Ticking the whole site also selects hidden system lists, which SharePoint refuses to serve (see [build issues](build-issues.md)).

The report is refreshed by hand with **Home > Refresh**. It hasn't been published to the Power BI service.

## Measures

The calculations, exactly as entered. `+ 0` makes a card show 0 instead of an empty value when nothing matches.

| Measure | Table | Formula |
|---|---|---|
| Emails | RequestLog | `COUNTROWS(RequestLog)` |
| Open tasks | SupportTasks | `CALCULATE(COUNTROWS(SupportTasks), SupportTasks[TaskStatus] <> "Done")` |
| Completed tasks | SupportTasks | `CALCULATE(COUNTROWS(SupportTasks), SupportTasks[TaskStatus] = "Done") + 0` |
| Overdue tasks | SupportTasks | `CALCULATE(COUNTROWS(SupportTasks), SupportTasks[TaskStatus] <> "Done", NOT ISBLANK(SupportTasks[DueDate]), SupportTasks[DueDate] < TODAY()) + 0` |
| Flow-created tasks | SupportTasks | `CALCULATE(COUNTROWS(SupportTasks), SupportTasks[MessageId] <> "")` |
| Created log rows | RequestLog | `CALCULATE(COUNTROWS(RequestLog), RequestLog[Outcome] = "Created")` |
| Difference | RequestLog | `[Flow-created tasks] - [Created log rows]` (built, not placed on the page) |

**Flow-created tasks** counts tasks with a MessageId, the ID of the email that created them. The flow always fills it in, and a task typed in by hand wouldn't have one.

## Why the report file isn't in this repository

The `.pbix` file stores a copy of the list data, including real sender addresses, and the site address with the tenant name. It's kept on the builder's PC only, and `.gitignore` blocks `*.pbix` and `*.pbit` files. The screenshot above is the public record.
