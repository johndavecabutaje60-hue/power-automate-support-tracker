# Support Request Tracker

A Microsoft Power Automate project that turns support emails into SharePoint tasks, with no duplicates, no silent failures and a daily self-check.

> Sample project using fictional data. It has not been used with real clients or health information.

## The problem

Support requests arrive by email. Tracking them by hand means tasks get missed, the same request gets entered twice when someone resends or replies, and when an automation breaks, nobody notices until a customer chases.

## What it does

- **One email, one task.** An email with a request number like `[REQ-1001] Printer not working` creates one task in a SharePoint list, with its sender, received time, a due date 3 days out and status New.
- **Duplicates never make a second task.** A resent email or a reply (`RE: [REQ-1001] …`) is logged as a Duplicate instead.
- **Bad subjects are flagged.** `REQ help please` or `[REQ-12345]` (too many digits) creates no task. It's logged as Needs review, and the team gets a Teams message.
- **Every email is logged.** A `RequestLog` list records each email's outcome (Created, Duplicate, Needs review or Failed) with a link to the exact flow run.
- **Failures always raise an alert.** If any step breaks, an alert email names the failed step and links to the run, the failure is logged, and the run is marked Failed.
- **A daily health check.** A second flow emails a test request every day. If the main flow doesn't log it within 60 minutes, an alert goes out.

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

Built with Office 365 Outlook, SharePoint Online, Microsoft Teams and Power Automate cloud flows, on a Microsoft 365 Business Basic plan. It uses standard connectors only, with no premium licence.

## How errors, duplicates and access are handled

**Duplicates are blocked twice.**
1. The flow searches `SupportTasks` for the request number before creating anything.
2. The `RequestNumber` column itself has **Enforce unique values** on, so SharePoint refuses a repeat even if the flow's check were ever bypassed. The run then fails loudly with an alert, which is safer than a second task.

The flow also handles one email at a time (concurrency limit 1), so two copies arriving together can't both pass the check.

**Errors use a Try / Catch pattern.** All the work happens inside a `Try` scope. A `Catch` scope runs only if `Try` fails or times out. It sends the alert, writes a Failed row to the log and ends the run as **Failed**, so run history never shows a handled failure as a success. Alert emails never contain "REQ" in the subject, so an alert can't trigger the flow again. The alert body leaves out the original email's content.

**A flow that never starts can't send its own alert.** That's what the daily health check covers.

**Access.** The SharePoint site is private: only its members can open the lists. A test account outside the site was refused ("You need access").

## Test results

All 9 planned tests passed, with fixes retested along the way. Full details are in [docs/test-log.md](docs/test-log.md).

| # | Test | Result |
|---|---|---|
| 1 | `[REQ-1001] Printer not working` creates one task, logged Created | Passed |
| 2 | The same email again: still one task, logged Duplicate | Passed |
| 3 | A reply, `RE: [REQ-1001] …`: still one task, logged Duplicate | Passed |
| 4 | `REQ help please`: no task, logged Needs review | Passed |
| 5 | `[REQ-12345] Too many digits`: no task, logged Needs review | Passed |
| 6 | Forced failure: alert received, run shows Failed, no task | Passed |
| 7 | Main flow off: health check sends "did not respond" alert | Passed |
| 8 | Two `[REQ-1003]` emails sent back to back: exactly one task | Passed |
| 9 | An account without access opens the lists: access refused | Passed ([screenshot](docs/screenshots/test9-access-denied.png)) |

Every problem found while building is written up with its cause and fix in [docs/build-issues.md](docs/build-issues.md). That includes five mistakes the tests missed, which were caught by reading the exported flow definition.

## Screenshots

Email addresses, message IDs and run links (which contain tenant IDs) are hidden.

**The main flow, `Email to Task`**, from the trigger down to the Catch scope:

![Email to Task flow steps](docs/screenshots/email-to-task-steps.png)

**The daily health check:**

![Daily Health Check flow steps](docs/screenshots/daily-health-check-steps.png)

**SupportTasks**, one task per request number:

![SupportTasks list](docs/screenshots/supporttasks-list.png)

**RequestLog**, every email with its outcome. The oldest rows predate a fix and show the outcome in lowercase.

![RequestLog list](docs/screenshots/requestlog-list.png)

**An alert**, from test 7 with the main flow turned off:

![Did not respond alert](docs/screenshots/alert-did-not-respond.png)

## What's in this repository

| Path | Contents |
|---|---|
| [docs/flow-design.md](docs/flow-design.md) | Every step and expression of both flows |
| [docs/list-schema.md](docs/list-schema.md) | The two SharePoint lists and their columns |
| [docs/test-log.md](docs/test-log.md) | Test results and retests |
| [docs/troubleshooting.md](docs/troubleshooting.md) | One-page guide: what to check, who owns what, how to hand it over |
| [docs/build-issues.md](docs/build-issues.md) | Problems found while building, and the lessons learned |
| [src/flows/](src/flows/) | Both flows as exported packages, with private details replaced by placeholders |

## Known limits

- Emails without `REQ` in the subject are ignored in this demo. A real setup would use a dedicated shared mailbox with no subject filter, so every email is logged.
- If the whole Microsoft 365 account or Power Automate is down, neither flow can send an alert.
- Depending on the licence, a flow that doesn't run for 90 days may be turned off. The daily health check keeps it active.
- The flows are owned by one demo account. A real deployment should use a company-owned account and a shared mailbox (see [troubleshooting](docs/troubleshooting.md#handing-it-over)).
- This project shows careful data handling. It does **not** make a system HIPAA compliant.
