# Troubleshooting

One-page guide for whoever looks after the Support Request Tracker. For the problems found while it was being built, see [build-issues.md](build-issues.md).

## When something goes wrong

| Problem | Check first |
|---|---|
| No task was created | Does the subject contain `REQ-` and exactly 4 digits, such as `[REQ-1001]`? Is the `Email to Task` flow **On**? Look in the `RequestLog` list: the email may be logged as Needs review or Duplicate. |
| Alert received (`ALERT: Support tracker failed`) | Click **Open the failed run** in the alert, then find the step marked in red. The failure is also logged in `RequestLog` as Failed. |
| Connection error | In Power Automate, go to **Data > Connections**, fix or reconnect the connection, then open the failed run and click **Resubmit**. |
| "Did not respond" alert (`ALERT: Support tracker did not respond`) | Is `Email to Task` **On**? Is its Outlook connection working? Check its run history for the `[REQ-0000] Health check` email. |
| `ALERT: Health check flow failed` | The health check itself broke. Open `Daily Health Check` > run history, and find the step marked in red. |
| A real request was logged as Duplicate | Was the request number reused by mistake? Ask the sender to resend with a new number. |
| Two tasks with the same number | This shouldn't be possible: the `RequestNumber` column must have **Enforce unique values** on. Check the column settings. |

## Who owns what

| Item | Owner in this demo |
|---|---|
| `Email to Task` and `Daily Health Check` flows | The demo work account that built them |
| Outlook, SharePoint and Teams connections | The same account. The flows run as this account. |
| Alerts and Teams messages | Sent to the same account's mailbox and Teams chat |
| `Support Tracker Demo` site and its lists | The same account, as site owner. The site is private. |

## Handing it over

1. **Add a co-owner to each flow:** open the flow > **Edit** next to **Owners** > add the person. Co-owners can edit the flow, see its runs and fix connections.
2. **Add them to the site:** `Support Tracker Demo` > **Settings > Site permissions**, and add them as an owner or member.
3. **Change who gets alerts:** edit the **To** box in `Send alert`, `Send no response alert` and `Send health check alert`, and the Teams **Recipient** in both Teams steps.
4. **Before the old owner's account is removed,** have the new owner create their own connections and switch each step to them. Otherwise the flows stop when the account goes.

**In a real company,** don't run this on a personal account. Use a shared mailbox for incoming requests, and a company-owned account to own the flows, connections and alerts, so nothing breaks when one person leaves.
