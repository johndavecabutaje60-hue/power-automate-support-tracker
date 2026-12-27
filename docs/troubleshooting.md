# Troubleshooting

One-page guide. The full guide is written in Phase 7.

## Problems found and fixed

| Problem | Cause | Fix |
|---|---|---|
| Phase 0: the Microsoft 365 admin center said the account doesn't have permission. | The browser was signed in with a personal Microsoft account on a Microsoft 365 Family plan. Home plans don't include SharePoint or business Power Automate, and personal accounts can no longer sign in to Power Automate cloud flows. | Signed up for a Microsoft 365 Business Basic trial, which creates a separate work account ending in `.onmicrosoft.com`. Use that account, in a private window if the personal account keeps signing in. Rechecked: the admin center, Power Automate, SharePoint and Teams all open with the work account. |
| Phase 1: no "+ Create site" button on the SharePoint start page. | SharePoint's newer layout (Discover, Publish, Build in the left bar) moved site creation. | Click **Build**, then the **Site** card. Or, as an admin, use the SharePoint admin center: **Sites > Active sites > + Create**. |
| Phase 1: the new task form said "You can't leave this blank" under SenderEmail. | SenderEmail had been set to required by mistake when the column was created. Only RequestNumber should be required. | Column header > **Column settings > Edit > More options**, turn off **Require that this column contains information**, then save. Rechecked: only RequestNumber shows a red \*. |
| Phase 2: test email created nothing. The designer showed "Flow save failed … InvalidWorkflowRunActionName … invalid characters '?'". | The condition was named `Valid number?`. Step names can't contain `? < > % & \ /`, so every save after that failed, and the live flow was an old version. | Renamed it to `Valid number`, then saved. Always check for a red error bar after clicking Save. |
| Phase 2: a valid subject (`[REQ-1001] …`) was logged as Needs review. | The formulas were pasted straight into the Compose **Inputs** box as plain text, so the step output was the formula's text, not its result. The run showed the formula itself under Outputs. | Clear Inputs, click **fx**, paste the formula into the expression window, then **Add**. A working formula shows as a coloured token, not plain text. |
| Phase 2: run succeeded, but no task was created. The run showed a **For each** with nothing run inside. | In Create task, RequestNumber was picked from **Get items** (a list), so the designer wrapped Create task in a For each loop. Get items found nothing, so the loop ran zero times. | Use **Outputs** under the RequestNumber Compose step (purple icon), not a field from Get items (teal SharePoint icon). Moved Create task out of the loop and deleted the empty For each. |
