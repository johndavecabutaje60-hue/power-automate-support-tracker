# SharePoint list schema

## Site

| Setting | Value |
|---|---|
| Name | `Support Tracker Demo` |
| Type | Team site, Standard team template (creates a Microsoft 365 group) |
| Address | `https://<tenant>.sharepoint.com/sites/SupportTrackerDemo` |
| Privacy | Private: only members can access the site |
| Members | Owner only, for now |

Column names were typed without spaces, so each column's internal name matches its display name. The flow refers to columns by their internal names, such as `RequestNumber eq '...'` in a filter query.

In the current SharePoint menu, "Single line of text" is called **Text**.

## List 1: `SupportTasks`

One row per real support request.

| Column | Type | Required | Unique | Other settings |
|---|---|---|---|---|
| Title | Text | No | No | Built-in column |
| RequestNumber | Text | **Yes** | **Yes** | Indexed, because unique values need an index. No default value. |
| SenderEmail | Text | No | No | |
| ReceivedAt | Date and time | No | No | Include time: on |
| DueDate | Date and time | No | No | Include time: off (date only) |
| TaskStatus | Choice | No | No | Choices: New, In progress, Done. Default: New |
| MessageId | Multiple lines of text | No | No | Enhanced rich text: off (plain text). Used for tracing only. |

## List 2: `RequestLog`

One row per email the flow handles, whatever the outcome.

| Column | Type | Required | Unique | Other settings |
|---|---|---|---|---|
| Title | Text | No | No | Built-in column |
| RequestNumber | Text | No | **No** | Must allow repeats: a duplicate email is logged with the same number. |
| Outcome | Choice | No | No | Choices: Created, Duplicate, Needs review, Failed. No default. |
| RunLink | Multiple lines of text | No | No | Enhanced rich text: off (plain text) |

## Duplicate protection check

Checked by hand: a task with RequestNumber `REQ-9999` saved, and a second task with the same number was refused with "This value already exists in the list". The test task was then deleted.
