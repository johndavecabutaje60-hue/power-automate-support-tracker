# Troubleshooting

One-page guide. The full guide is written in Phase 7.

## Problems found and fixed

| Problem | Cause | Fix |
|---|---|---|
| Phase 0: the Microsoft 365 admin center said the account doesn't have permission. | The browser was signed in with a personal Microsoft account on a Microsoft 365 Family plan. Home plans don't include SharePoint or business Power Automate, and personal accounts can no longer sign in to Power Automate cloud flows. | Signed up for a Microsoft 365 Business Basic trial, which creates a separate work account ending in `.onmicrosoft.com`. Use that account, in a private window if the personal account keeps signing in. Rechecked: the admin center, Power Automate, SharePoint and Teams all open with the work account. |
