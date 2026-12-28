# Exported flows

Both flows, exported from Power Automate with **Export > Package (.zip)** and unzipped here. Solutions (and `pac solution export`) weren't available, because the Microsoft 365 Business Basic plan has no Dataverse.

| Folder | Flow |
|---|---|
| `EmailToTask/` | `Email to Task`: email in, one SharePoint task out, every email logged, alert on failure |
| `DailyHealthCheck/` | `Daily Health Check`: daily test email, alert if the main flow doesn't log it |

Each flow's logic is in `Microsoft.Flow/flows/<id>/definition.json`.

## Placeholders

This is a public copy. Private details were replaced:

| Placeholder | Stands for |
|---|---|
| `owner@contoso.onmicrosoft.com` | The flow owner's work address (alert and Teams recipient) |
| `contoso` | The Microsoft 365 tenant name, for example in `https://contoso.sharepoint.com/sites/SupportTrackerDemo` |
| `00000000-0000-0000-0000-00000000000N` | IDs (tenant, user, flows, SharePoint lists, connections). The same real ID always maps to the same placeholder, so references between files still match. |
| `Id::<inbox-folder-id>` | The mailbox's Inbox folder ID |

To import into your own tenant, zip a folder's contents back into a package and use **My flows > Import > Import Package (Legacy)**. Then pick your own connections, site and lists, and re-select the Inbox folder in the trigger.
