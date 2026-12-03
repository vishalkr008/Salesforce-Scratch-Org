# Salesforce Scratch Org Expiry Monitoring

A single-file GitHub Actions workflow that reads scratch-org records from a Salesforce Dev Hub and sends expiry reminders at **7, 3 and 1 days** before expiration.

## What is included

- `.github/workflows/salesforce-scratch-org-expiry-monitor.yml` — the complete workflow. No Salesforce source files are changed.
- `docs/LOCAL-SETUP-MAC.md` — Mac local preflight and safe validation.
- `docs/GITHUB-LIVE-DEPLOYMENT.md` — GitHub repository, Environment and deployment steps.
- `docs/SALESFORCE-AND-GMAIL-SETUP.md` — Salesforce Dev Hub and Gmail SMTP preparation.
- `docs/TESTING-TROUBLESHOOTING.md` — test plan and common errors.

## How it works

1. GitHub Actions runs daily at `03:30 UTC` (09:00 Asia/Kolkata) or by manual dispatch.
2. Salesforce CLI authenticates to the Dev Hub and queries `ScratchOrgInfo` with the Tooling API.
3. The developer is identified from `CreatedBy.Name` and `CreatedBy.Email`, not `SignupEmail`.
4. The workflow calculates remaining days using the `Asia/Kolkata` calendar date.
5. Active records exactly 7, 3 or 1 days from expiry are emailed to the creator and Salesforce Admin using Gmail SMTP STARTTLS.
6. A table is written to the GitHub Actions run summary.

## Required GitHub Environment

Create an Environment named `salesforce-monitoring` and add these **Environment secrets**:

| Secret | Description |
|---|---|
| `SF_DEV_HUB_AUTH_URL` | Salesforce CLI SFDX auth URL for the dedicated Dev Hub integration user |
| `GMAIL_USERNAME` | Company Google Workspace mailbox used as sender |
| `GMAIL_APP_PASSWORD` | App Password for that mailbox (not the normal account password) |
| `SALESFORCE_ADMIN_EMAIL` | Salesforce Admin notification address |

Never commit these values, place them in a `.env` file, or paste them into chat/issues/logs.

## Important operating notes

- Manual dispatch defaults to report-only mode. Set `send_notifications` to `true` only when you intentionally want to send eligible emails.
- Scheduled runs send emails automatically.
- The workflow checks `ScratchOrgInfo` records created in the last 31 days. Confirm this query scope against your company's Dev Hub retention and scratch-org policy before production rollout.
- The workflow does not maintain a persistent sent-mail ledger. A second manual run with notifications enabled can resend an alert for an org still at the same threshold.
- This is a deployable starting implementation, not a claim that it has been tested against your company's Salesforce org or Google Workspace. Validate in a non-production Dev Hub first, then obtain company security/admin approval.
- GitHub-hosted scheduled runs can be delayed by platform load; 09:00 IST is the configured target, not a guaranteed exact delivery time.

## Quick start

1. Extract this ZIP.
2. Follow `docs/LOCAL-SETUP-MAC.md` for local preflight.
3. Follow `docs/SALESFORCE-AND-GMAIL-SETUP.md` to prepare dedicated service credentials.
4. Copy the `.github` folder into the root of the target GitHub repository (or upload the workflow at the exact path).
5. Follow `docs/GITHUB-LIVE-DEPLOYMENT.md` to create the Environment, add secrets and enable Actions.
6. Run a manual report-only test before enabling scheduled notifications.

## License / company use

Review and apply your company's internal security, credential rotation, data-retention and acceptable-use policies before production use.
