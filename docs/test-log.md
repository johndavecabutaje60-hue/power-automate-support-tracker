# Test log

Results are recorded only after a test has actually been run. Evidence is a screenshot file in `docs/screenshots/` or a note on what was checked.

| # | Test | Expected result | Result | Evidence |
|---|---|---|---|---|
| 1 | Send `[REQ-1001] Printer not working` | One task, logged as Created | Passed (27 Dec 2026, after fixes) | User checked: one REQ-1001 task in SupportTasks, one Created row in RequestLog, Teams message with the task link. The first run logged Needs review because of a bug, now fixed. See troubleshooting. |
| 2 | Send the same email again | Still one task, logged as Duplicate | Passed (27 Dec 2026) | User checked: still one REQ-1001 task, new Duplicate row in RequestLog. |
| 3 | Reply with `RE: [REQ-1001] Printer not working` | Still one task, logged as Duplicate | Passed (27 Dec 2026) | User checked: still one REQ-1001 task, another Duplicate row in RequestLog. |
| 4 | Send `REQ help please` | No task, logged as Needs review | Passed (27 Dec 2026) | User checked: no new task, Needs review row in RequestLog, Teams "needs review" message. |
| 5 | Send `[REQ-12345] Too many digits` | No task, logged as Needs review | Passed (27 Dec 2026) | User checked: no new task (no REQ-1234 either), Needs review row in RequestLog. |
| 6 | In the create task step, temporarily enter `DoesNotExist` as the list name, then send `[REQ-1002] Forced failure` | Alert received, run shows Failed, no task | Passed (28 Dec 2026) | User checked: alert email arrived with time, failed step (`Valid_Number`) and run link; the link opened the failed run; run history shows Failed; no REQ-1002 task; Failed row in RequestLog. The alert's lines ran together and the link wasn't clickable, fixed afterwards. |
| 7 | Turn off `Email to Task` and run the health check | "Did not respond" alert received | Passed (28 Dec 2026) | User received "ALERT: Support tracker did not respond" ([screenshot](screenshots/alert-did-not-respond.png)). The health check's Delay was set to 5 minutes for testing. Healthy check first (main flow on): REQ-0000 task created, Created row logged, no Teams message, no alert, run Succeeded. |
| 8 | Quickly send two emails with `[REQ-1003]` | Exactly one task | Passed (28 Dec 2026) | Two `[REQ-1003] Wifi down` emails sent back to back. User checked: exactly one REQ-1003 task, one Created and one Duplicate row in RequestLog. |
| 9 | Open the lists with an account that has no access | Access denied | Passed (28 Dec 2026) | Made-up test user "Test Outsider" (Business Basic licence, not a site member) opened the SupportTasks list address in a private window. SharePoint refused access ("You need access. You don't have access to this item."), checked twice. Screenshot: [test9-access-denied.png](screenshots/test9-access-denied.png) |

After tests 6 and 7, restore the correct list, turn the flow back on and repeat test 1 with a new number.

## Retests

| After | Test | Result | Evidence |
|---|---|---|---|
| Test 6 | Repeat test 1 with `[REQ-1004] Laptop won't start` | Passed (28 Dec 2026), on the second try | First try failed: SenderEmail had "Enforce unique values" on by mistake, so a second task from the same sender was refused. The Catch scope handled it as designed: alert sent, run marked Failed. After turning the setting off, the run was resubmitted: one REQ-1004 task, Created row in RequestLog, Teams message. |
| Test 7 | Turned `Email to Task` back on, then repeated test 1 with `[REQ-1005] Monitor flickering` | Passed (28 Dec 2026) | User checked: one REQ-1005 task, Created row in RequestLog, Teams message. |
| Phase 5 fixes | Repeated tests 1 and 4 with `[REQ-1006] Keyboard not working` and `REQ need help` | Passed (28 Dec 2026) | User checked: one REQ-1006 task, Teams message for REQ-1006 (run showed Not health check = True, Notify created succeeded), RunLink values in RequestLog now start with `https://`. Not yet seen in a real run: the `ALERT: ` subject and the `Failed` outcome spelling, which only appear when the flow fails. |

## Report accuracy check (Phase 8)

| Check | Expected result | Result | Evidence |
|---|---|---|---|
| Flow-created tasks in SupportTasks compared with Created rows in RequestLog | The two numbers are equal | Passed (29 Dec 2026) | The Power BI report showed Flow-created tasks **6** and Created log rows **6**. Also shown: Created 6, Duplicate 6, Needs review 4, failed 2; Open tasks 6, Overdue 0, Completed 0. Screenshot: [power-bi-report.png](screenshots/power-bi-report.png). Details in [power-bi.md](power-bi.md). |
